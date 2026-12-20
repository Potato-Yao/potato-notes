# litmus server与litmus engine之间的通信

注：本篇写于2026.12.19，后续通信方式可能有更新，希望我会记起来补上。

litmus server是一个很薄的服务端，其主要工作是高效地将消息发给engine，高效地将engine发送的指令作用到对应的bot。需要传递的信息主要包括两方面，一是各种指令、实体的信息、bot信息和服务自己的metadata，比如操作bot如何移动、bot的状态、通信的鉴权和协议规则；二是地图数据。

## 常规信息传递

为了避免serialize和deserialize的开销，我采用RPC协议直接传递binary frame。目前版本是用流式UDS实现通信了，后续为了分布式设计，会加入gPRC或TCP。

目前存在的通信内容有：

engine to server:

| Opcode | 消息类型 | 通信方式 | Protobuf 内容 | 用途 |
| --- | --- | --- | --- | --- |
| `0x0001` | `AUTH_REQ` | RPC（响应 `AUTH_OK`） | `AuthRequest`：`protocol_version`、`token`、`supports_lz4`、`client_name`、`supports_shm` | 鉴权并协商是否启用 SHM |
| `0x0005` | `TICK_CONTROL_REQ` | RPC（响应 `TICK_CONTROL_RESP`） | `TickControlRequest`：`mode`（`REALTIME`/`FROZEN`/`STEP`）、`step_ticks` | 控制服务器 tick 暂停/步进/恢复 |
| `0x0010` | `BOT_SPAWN` | RPC | `BotSpawnRequest`：名称、维度、坐标、朝向、游戏模式、是否飞行 | 生成 Carpet fake player |
| `0x0011` | `BOT_DESPAWN` | RPC | `BotDespawnRequest`：`bot_id`、`reason` | 移除 bot |
| `0x0012` | `BOT_LIST` | RPC | `BotListRequest`（空） | 查询当前所有 bot 摘要 |
| `0x0013` | `SET_OBS_PROFILE` | RPC | `ObservationProfile`：`bot_id`、`tick_stride`、`chunk_radius`、`entity_radius`、`include_light`、`include_inventory`、`include_raycast`、`semantic_mask_only` | 设置某个 bot 的观测订阅参数 |
| `0x0020` | `BOT_ACTION_FRAME` | Fire-and-forget | `BotActionFrame`：移动（`forward`/`strafe`/`sneak`/`sprint`/`jump`）、视角（`yaw`/`pitch`/相对）、左右键模式（`attack_mode`/`use_mode`）、离散动作列表（切快捷栏、丢物品、换手、上下坐骑、点容器、关容器、聊天、执行命令、重生、停止所有动作） | 下发 bot 本 tick 的操作指令 |

server to engine:

| Opcode | 消息类型 | 方式 | Protobuf 内容 | 用途 |
| --- | --- | --- | --- | --- |
| `0x0002` | `AUTH_OK` | 响应 | `AuthResponse`：服务端/MC 版本、目标 TPS、维度列表、`palette_hash`、`ShmArenaInfo`（SHM 文件路径、大小、偏移、槽位数、stride） | 鉴权成功，告知 SHM 入口与维度 ID 映射 |
| `0x0003` | `ERROR` | 响应 | `ErrorPayload`：`code`、`message` | 协议/鉴权/业务错误 |
| `0x0004` | `SERVER_SHUTDOWN` | Push | `ServerShutdown`：`reason` | 通知服务器即将关闭 |
| `0x0006` | `TICK_CONTROL_RESP` | 响应 | `TickControlResponse`：`frozen`、`remaining_steps`、`current_tick` | 返回 tick 控制结果 |
| `0x0010`~`0x0013` | 同名响应 | 响应 | `BotSpawnResponse` / `BotDespawnResponse` / `BotListResponse` / `SetObservationProfileResponse` | 对应生命周期/订阅 RPC 的结果 |

## 地图信息共享

我们需要将所有bot临近的（实际是以bot玩家为中心的一定半径内的全部已加载chunk）chunk内的所有地图信息，包括每个方块的坐标、方块自身属性、每个方块的光照情况等返回给engine，这是极大的信息量。我们可以通过另开一条UDS，以binary frame来传递地图信息，UDS的throughput理论上能满足我们的需求。但是接收方需要进行额外的方块映射等计算，另外还需要考虑信息的版本号之类的问题。此外，按照这样的设计，server端本就需要复制一遍加载的section的方块信息，传递给engine后engine还需要再开辟内存复制一遍。或许以后进行分布式改造时这时不得不选择的方案，但是现在我们可以认为server和engine都跑在一台linux里。因此我选择了直接使用shared memory（SHM）进行地图信息的传递，实现engine端零拷贝。

那么这块SHM的memory layout怎么设计？engine获取地图信息，是为了给bot生成视觉和世界交互。在实际游戏中，我们需要处理的世界往往只是以自己为圆心，向上向下各延伸一定距离的一个圆柱体。因此我们不必要每次都加载、计算一整个chunk，而是仅仅处理一些section（section尺寸为$16\times 16\times 16$，一个chunk按照垂直方向分为若干个section）即可。因此SHM储存的基本单位也应该是section。

考虑到section会有极高的更新频率，我认为这是一个重write的需求，因此初版memory layout的设计主要借鉴了LSM tree的思想，设计成了一个环形、append-only的数据结构。简单来说，它有若干个slot，每个加载的section占据一个slot。无论是加载新的section，还是已加载的section更新时，它都直接写入新的slot。写入位置由

```java
int slot = (int) (writeSeq & slotMask);
```

得到。因此这实际是一个环形的，当全部slot都写过后，它会从头开始，覆盖掉原有的数据。

另外，上面所说的都是section内部block的信息，section和slot本身也有一些metadata需要储存，如这个section的坐标$(dim_id, chunk_x, section_y, chunk_z)$、slot是否在写等。显然的，这些信息比section内数据要查询地更频繁。因此为了提升cache locality，我将slot metadata和slot data分成两个slot进行存储。

slot meta:

```text
+0   gen             u64  (AtomicU64, seqlock: 0=空闲, 奇数=写入/已卸载, 偶数>0=存活)
+8   dim_id          u32
+12  chunk_x         i32
+16  section_y       i32
+20  chunk_z         i32
+24  flags           u32  (bit0=EMPTY, bit1=HAS_LIGHT, bit2=UNMAPPED)
+28  non_empty_count u16
+30..64 reserved     34 B (补齐到 64B cache line)
```

slot data:

```
[0 .. 4096)      semantic masks   ([u8; 4096])
[4096 .. 12288)  block state IDs  ([u16; 4096] LE)
[12288 .. 14336) sky light        ([u8; 2048] 4-bit nibbles)
[14336 .. 16384) block light      ([u8; 2048] 4-bit nibbles)
```

最终SHM的memory layout是：

```
0                                                      totalBytes
├─────────────┬──────────────────────┬──────────────────────────┤
│ ArenaHeader │ SlotMeta[slotCount]  │ SlotData[slotCount]      │
│  4,096 B    │ slotCount * 64 B     │ slotCount * 16,384 B     │
└─────────────┴──────────────────────┴──────────────────────────┘
              ▲                      ▲
        metaOffset = 4096      dataOffset = alignUp(4096 + slotCount*64, 4096)
```

不过，很多时候读地图信息只是为了计算视觉用来寻路，即知道面前有什么方块能走、什么不能走即可。这里需要大量的计算，如果能在CPU缓存中进行是最好的。

我服务器的CPU是R9 9950X，L3有64MB，将所有slot都加载进去是不可能的，何况x86并不允许explictly把数据搬到CPU缓存里。因此可以看到slot data最开始是u8的`semantic masks`，就是用来存方块的最基本的属性的。这样对寻路算法非常缓存友好。

| Bit | 常量名 | 值 | 服务端计算规则（WorldDeltaCollector.java） |
| --- | --- | --- | --- |
| — | `NONE` | `0x00` | `state.isAir()` |
| `bit 0` | `SOLID` | `1 << 0` (`0x01`) | `mat.isSolid() \|\| mat.blocksMotion()` |
| `bit 1` | `LIQUID` | `1 << 1` (`0x02`) | `mat.isLiquid() \|\| !state.getFluidState().isEmpty()` |
| `bit 2` | `CLIMBABLE` | `1 << 2` (`0x04`) | `state.is(BlockTags.CLIMBABLE)` |
| `bit 3` | `HAZARDOUS` | `1 << 3` (`0x08`) | `mat == Material.LAVA \|\| mat == Material.FIRE \|\| mat == Material.CACTUS` |
| `bit 4` | `INTERACTABLE` | `1 << 4` (`0x10`) | 方块 `descriptionId` 包含 `chest` / `door` / `furnace` / `crafting_table` / `lever` / `button` |
