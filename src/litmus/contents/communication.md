# litmus server与litmus engine之间的通信

注：本篇写于2026.12.19，后续通信方式可能有更新，希望我会记起来补上。

litmus server是一个很薄的服务端，其主要工作是高效地将消息发给engine，高效地将engine发送的指令作用到对应的bot。需要传递的信息主要包括两方面，一是各种指令、bot信息和服务自己的metadata，比如操作bot如何移动、bot的状态、通信的鉴权和协议规则；二是地图数据。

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
