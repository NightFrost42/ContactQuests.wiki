# Configuration Guide

[English](#english-config) · [中文](#中文配置)

---

<a id="english-config"></a>

## General Configuration

> **Applies to:** ContactQuests `2.1.5-1.21.1` (Minecraft `1.21.1` / NeoForge)

- **Config File**: `config/contactquests/contactquests-common.toml` (NeoForge COMMON config; all keys are under `[general]`, not root `common.toml` or `server.toml`).
- **NPC JSON**: `config/contactquests/npc_config.json`
- **Tick Timing**: At 20 TPS, `20 ticks ≈ 1s` and `10 ticks ≈ 0.5s` (actual wall-clock time varies with server TPS).

### Default Config

```toml
[general]
enable_delivery_time = true
auto_fill_speed = 1
retry_interval = 10
default_target_addressee = "QuestNPC"
```

### Options

| Option | Type | Default / Range | Description |
| --- | --- | --- | --- |
| `enable_delivery_time` | Boolean | `true` | Enables this mod's NPC delivery countdown. `false` skips that countdown, without controlling all Contact mail or guaranteeing instant mailbox arrival. |
| `auto_fill_speed` | Integer | `1` (`0..100`) | Client postcard auto-fill interval in ticks per character (`0` fills immediately; `2` is slower than `1`). |
| `retry_interval` | Integer | `10` (`1..12000`) | Ticks before retrying a failed delivery (default `≈ 0.5s`). |
| `default_target_addressee` | String | `"QuestNPC"` | Default recipient for new mail tasks and default sender for new rewards; changing it does not modify existing tasks or rewards. |

### Delay, Retry & Loading

- **Rewards**: Countdown is `0` when `is_ender = true` or `enable_delivery_time = false`. Otherwise it uses the sender NPC's `deliveryTime` (integer ticks, default `0`; KubeJS NPC config overrides JSON when present, and `0` adds no extra countdown). Server processing, team mailbox binding, and mailbox space are still required; failed deliveries retry at `retry_interval`.
- **Mail Tasks**: When `enable_delivery_time = true` and `deliveryTime > 0`, normal mail waits the configured duration (`0` adds no extra timer). Incoming Ender parcels and Ender postcards skip the NPC countdown; red packets have no separate Ender task item.
- **Loading**: `contactquests-common.toml` is loaded by NeoForge's config system; restart the instance to confirm edits take effect. `npc_config.json` is loaded on initialization / internal reload—admins can simply restart the server. `2.1.5-1.21.1` has no `/contactquests reload` command.

**Related Pages**: [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide) | [Commands & Permissions](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#english-guide) | [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide)

---

<a id="中文配置"></a>

## 通用配置说明

> **适用版本：** ContactQuests `2.1.5-1.21.1`（Minecraft `1.21.1` / NeoForge）

- **配置文件**: `config/contactquests/contactquests-common.toml`（NeoForge COMMON 配置，所有键位于 `[general]` 下，不是根目录 `common.toml` 或 `server.toml`）。
- **NPC JSON**: `config/contactquests/npc_config.json`
- **Tick 换算**: 按 20 TPS 计算，`20 ticks ≈ 1 秒`，`10 ticks ≈ 0.5 秒`（实际耗时随服务器 TPS 改变）。

### 默认配置

```toml
[general]
enable_delivery_time = true
auto_fill_speed = 1
retry_interval = 10
default_target_addressee = "QuestNPC"
```

### 配置项说明

| 配置项 | 类型 | 默认值 / 范围 | 说明 |
| --- | --- | --- | --- |
| `enable_delivery_time` | Boolean | `true` | 是否启用本模组 NPC 配送倒计时。设为 `false` 仅跳过本模组倒计时，不控制全游戏所有 Contact 邮件，也不保证邮箱立刻到账。 |
| `auto_fill_speed` | Integer | `1`（`0..100`） | 明信片自动填字的每字 tick 间隔（`0` 立即填入，`2` 比 `1` 更慢）。 |
| `retry_interval` | Integer | `10`（`1..12000`） | 配送失败后的重试间隔 tick 数（默认约 `0.5 秒`）。 |
| `default_target_addressee` | String | `"QuestNPC"` | 新任务的默认收件人、新奖励的默认发件人；修改它不会改变旧任务或旧奖励。 |

### 延迟、重试与加载

- **奖励配送**: `is_ender = true` 或 `enable_delivery_time = false` 时倒计时为 `0`；否则使用发件人 NPC 的 `deliveryTime`（整数 tick，默认 `0`；存在 KubeJS NPC 配置时优先其时间，否则读取 JSON，为 `0` 时无额外计时）。服务器处理、队伍邮箱绑定与邮箱空间依然必要，失败会按 `retry_interval` 重试。
- **任务寄入**: `enable_delivery_time = true` 且 `deliveryTime > 0` 时普通邮件按配置计时（为 `0` 时无额外计时）。任务寄入的末影包裹（Ender parcel）与末影明信片（Ender postcard）跳过 NPC 倒计时；红包没有独立的末影任务物品。
- **加载机制**: TOML 由 NeoForge 配置机制加载，修改后重启实例确认生效；NPC JSON 由初始化/内部重载加载，管理员重启服务器即可。`2.1.5-1.21.1` 没有注册 `/contactquests reload` 命令。

**相关页面**: [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置) | [命令与权限](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#中文指南) | [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南)
