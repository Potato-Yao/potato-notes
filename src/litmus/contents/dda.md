# DDA

DDA算法用来生成视觉。它的基本原理就是从bot的一点出发，向其视野范围发出若干条射线，记录射线最先碰到的方块或者记住它在一定范围内啥都没碰到。由于算法和优化都比较常规，这里直接给出氦基米的总结。

`litmus-engine` 的 DDA 实现在 `dda.rs`，核心是 **3D Amanatides-Woo 体素步进算法**，围绕“零拷贝直读 SHM、消灭热路径 `HashMap`、跳过空区块段、零堆分配”做了整套工程优化。

---

## 1. 核心算法实现（Amanatides-Woo 3D DDA）

主函数是 `cast_ray_with_visitor`：

1. **防御性检查**：校验 `origin`、`dir`、`max_dist` 都是有限值且 `max_dist >= 0`。
2. **初始化（`init_axis`）**：
   - 起点体素坐标：`x = ox.floor() as i32`（`y`, `z` 同理）。
   - 对每条轴预计算三元组 `(step, t_max, t_delta)`：
     - `d > 0`：`step = 1`，`inv_d = 1/d`，`t_max = ((coord + 1) - o) * inv_d`，`t_delta = inv_d`
     - `d < 0`：`step = -1`，`inv_d = 1/(-d)`，`t_max = (o - coord) * inv_d`，`t_delta = inv_d`
     - `d == 0`：`step = 0`，`t_max = t_delta = +∞`
3. **主循环**：
   - 计算当前体素所属 `16×16×16` section：`sx = x >> 4, sy = y >> 4, sz = z >> 4`。
   - 查到体素语义掩码 `mask` 后测试 `(mask.bits() & hit_bits) != 0`；命中才读 `state_id` 并返回 `RayHit`。
   - 未命中则比较 `t_max_x`、`t_max_y`、`t_max_z`，选最小值那条轴推进 1 格：
     - 更新 `t = t_max_axis`（若 `t > max_dist` 直接返回 `miss`）
     - `coord += step_axis`、`t_max_axis += t_delta_axis`
     - 记录进入面 `BlockFace`（例如 `step_x > 0` 进入的是方块 `NegX` 面）

---

## 2. 源码里的 8 个关键优化

### ① 栈上 `9×9` `LocalChunkGrid` 快照（热路径零 `HashMap`）
150-L207)：每帧扫描前按 bot 所在区块抓一个半径 4 chunk（64 格最大视距）的固定数组 `[Option<&ChunkColumn>; 81]`。
- 整个 7,200 条射线（`120×60`）扫描期间**零 `HashMap` 查找**，只做 `chunks[lz * 9 + lx]` 直接寻址。
- 越界判断用无符号合并：`let lx = sx.wrapping_sub(self.cx_min) as u32; if lx >= 9 { ... }`（一次比较同时挡住负数和超界）。

### ② 射线内 Section 指针缓存
循环外维护 `cur_sx / cur_sy / cur_sz / cur_view`：
- 只有跨 section 边界（约 **6.25%** 的步进）才会重新调用 `grid.section(...)`。
- 其余约 **93.75%** 的步进直接复用缓存好的 `ShmSectionView`，直接读内存。

### ③ 两级 O(1) 空段跳跃（Empty-Section Skipping）
- **判定层**：`SectionSlot::Empty`（全空气）、`Unloaded`，或者已映射但 `view.is_empty()`（`SlotMeta.non_empty_count == 0`），都会返回 `LocalSection::Empty`。
- **跳跃层**：
  - 调用 `section_exit_t` 直接算出射出该 `16×16×16` 盒子的最小距离 `t_exit`，**一步跳过最多 16~28 格空气**，不用一格一格走。
  - 非推进轴用 `.clamp(s * 16, s * 16 + 15)` 防止浮点误差跑偏到相邻 section。
  - 跳跃后调用 `voxel_exit_t` **重新计算三轴 `t_max`**，避免长距离累加误差。

### ④ SoA 冷热分离读取
- **热路径**（步进每一格）：只调用 `view.semantic_mask_at(idx)` 从紧凑的 `MasksPlane` 读 **1 字节**。
- **冷路径**（**仅 `hit == true` 时执行一次**）：才调用 `view.state_id_at(idx)` 去读 `StateIdsPlane`。

### ⑤ 零拷贝直读 SHM
所有体素读取都直接走 `ShmSectionView` 上的 `AtomicU8`/`AtomicU16` relaxed load，不拷贝任何区块数据。

### ⑥ `RayVisitor` 零成本抽象
主循环支持泛型 `V: RayVisitor`：
- `cast_ray` 和 `scan_retina` 传入零大小类型 `NoopVisitor`，编译器单态化后所有回调会被**完全优化成 0 条指令**。
- 需要记录迷雾探索（`FogOfWar`）时传入真实 visitor，复用同一份 DDA 主循环，不产生两份实现也不增加默认开销。

### ⑦ SoA 射线缓冲与预分配 `HitGrid`（每帧零堆分配）
`scan_retina_with_visitor`复用外部传入的：
- `WorldRayBuffer`（按 `dx[]` / `dy[]` / `dz[]` 分开存，顺序访问友好）
- 行优先 `HitGrid`（直接覆盖写）

预热一次之后，每帧扫描**零堆内存分配**。

### ⑧ 数值与位运算细节
- `init_axis` 预计算 `d.recip()`，后续全用乘法和加法。
- 区块坐标 `x >> 4`、段内偏移 `x & 15`、YZX 下标 `((y & 15) << 8) | ((z & 15) << 4) | (x & 15)` 全是位运算。
