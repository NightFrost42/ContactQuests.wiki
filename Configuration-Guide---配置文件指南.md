# Configuration Guide

[English](#english-config) · [中文](#中文配置)

---

<a id="english-config"></a>

## General Configuration

> **Applies to:** ContactQuests `2.1.6-1.21.1` (Minecraft `1.21.1` / NeoForge)

- **General TOML**: `config/contactquests/contactquests-common.toml` (NeoForge COMMON config; all keys are under `[general]`, not root `common.toml` or `server.toml`).
- **NPC Interaction JSON**: `config/contactquests/npc_config.json` (see [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide)).
- **Postcard Choice Templates JSON**: `config/contactquests/choice_templates.json` (server-only).
- **AI NPC Config JSON**: `config/contactquests/npc_llm.json` (server-only, disabled by default).
- **Tick Timing**: At 20 TPS, `20 ticks ≈ 1s` and `10 ticks ≈ 0.5s` (actual wall-clock time varies with server TPS).

### Default General Config (`contactquests-common.toml`)

```toml
[general]
enable_delivery_time = true
auto_fill_speed = 1
retry_interval = 10
default_target_addressee = "QuestNPC"
```

### General Options

| Option | Type | Default / Range | Description |
| --- | --- | --- | --- |
| `enable_delivery_time` | Boolean | `true` | Enables this mod's NPC delivery countdown (including AI NPCs). `false` skips that countdown, without controlling all Contact mail or guaranteeing instant mailbox arrival. |
| `auto_fill_speed` | Integer | `1` (`0..100`) | Client postcard auto-fill interval in ticks per character (`0` fills immediately; `2` is slower than `1`). |
| `retry_interval` | Integer | `10` (`1..12000`) | Ticks before retrying a failed delivery (default `≈ 0.5s`). |
| `default_target_addressee` | String | `"QuestNPC"` | Default recipient for new mail tasks and default sender for new rewards; changing it does not modify existing tasks or rewards. |

### Choice Templates (`config/contactquests/choice_templates.json`)

Used by **Postcard Choice Rewards** (`contactquests:parcel_choice`) on the server side to generate choice postcard letters. When a reward leaves `template_group` as `"default"`, the server automatically checks the requesting player's client locale (`en_us` / `en_*` vs. fallback `"default"` Chinese templates).

```json
{
  "default": [
    {
      "id": "warm_greeting",
      "weight": 10,
      "text": "{recipient}，展信安好：\n托付的「{quest}」已顺利办妥，请放心。\n这回谢礼想要{reward}，得空劳烦寄来，多谢！\n—— {player}"
    }
  ],
  "en_us": [
    {
      "id": "friendly_card",
      "weight": 10,
      "text": "Dear {recipient},\n\"{quest}\" is all taken care of!\nI'd love to go with {reward} whenever you can mail it over.\nThanks, {player}"
    }
  ]
}
```

- **Schema limits**: `1..128` groups (`[a-z0-9_./:-]{1,128}`), `1..128` unique-`id` entries per group, non-negative `weight` (positive sum required), non-blank `text` up to `1500` chars (filled result `<= 2000` chars).
- **Allowed placeholders**: `{recipient}`, `{player}`, `{quest}`, `{task_goal}`, `{reward}`. Invalid schemas keep the previously loaded templates and log a warning.

### AI NPC Config Overview (`config/contactquests/npc_llm.json`)

Server-only configuration (never synced to clients). Holds `enabled` (`false` by default), `providers` (transport, endpoint, `apiKeyEnv` server environment variable name, `model`, `reasoning`, `timeoutSeconds`, `maxTokens`, `tools`), and `npcs`. Full schema and security notes are documented in [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide).

### Delay, Retry & Reloading

- **Rewards**: Countdown is `0` when `is_ender = true` or `enable_delivery_time = false`. Otherwise it uses the sender NPC's `deliveryTime` (integer ticks, default `0`; KubeJS NPC config overrides JSON when present, and `0` adds no extra countdown). Server processing, team mailbox binding, and mailbox space are still required; failed deliveries retry at `retry_interval`.
- **Mail Tasks & AI NPCs**: When `enable_delivery_time = true` and `deliveryTime > 0`, normal mail (including incoming mail to AI NPCs) waits the configured duration (`0` adds no extra timer). Incoming Ender parcels and Ender postcards skip the NPC countdown; red packets have no separate Ender task item.
- **Loading & `/reload`**:
  - `contactquests-common.toml`: Managed by NeoForge config loading.
  - `choice_templates.json` and `npc_llm.json`: Loaded on mod setup and automatically reloaded on `/reload` (together with task recipient indices and KubeJS event hooks).
  - `npc_config.json`: Loaded during initialization (`NpcConfigManager`); restart the server to pick up manual edits (or adjust delays dynamically via KubeJS). Note there is no separate `/contactquests reload` subcommand.

**Related Pages**: [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide) | [Commands & Permissions](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#english-guide) | [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide)

---

<a id="中文配置"></a>

## 通用配置说明

> **适用版本：** ContactQuests `2.1.6-1.21.1`（Minecraft `1.21.1` / NeoForge）

- **通用 TOML**：`config/contactquests/contactquests-common.toml`（NeoForge COMMON 配置，所有键位于 `[general]` 下，不是根目录 `common.toml` 或 `server.toml`）。
- **NPC 交互 JSON**：`config/contactquests/npc_config.json`（详见[NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)）。
- **自选奖励信件模板 JSON**：`config/contactquests/choice_templates.json`（仅服务端读取）。
- **AI NPC 配置 JSON**：`config/contactquests/npc_llm.json`（仅服务端读取，默认关闭）。
- **Tick 换算**：按 20 TPS 计算，`20 ticks ≈ 1 秒`，`10 ticks ≈ 0.5 秒`（实际耗时随服务器 TPS 改变）。

### 默认通用配置（`contactquests-common.toml`）

```toml
[general]
enable_delivery_time = true
auto_fill_speed = 1
retry_interval = 10
default_target_addressee = "QuestNPC"
```

### 通用配置项说明

| 配置项 | 类型 | 默认值 / 范围 | 说明 |
| --- | --- | --- | --- |
| `enable_delivery_time` | Boolean | `true` | 是否启用本模组 NPC 配送倒计时（含 AI NPC）。设为 `false` 仅跳过本模组倒计时，不控制全游戏所有 Contact 邮件，也不保证邮箱立刻到账。 |
| `auto_fill_speed` | Integer | `1`（`0..100`） | 明信片自动填字的每字 tick 间隔（`0` 立即填入，`2` 比 `1` 更慢）。 |
| `retry_interval` | Integer | `10`（`1..12000`） | 配送失败后的重试间隔 tick 数（默认约 `0.5 秒`）。 |
| `default_target_addressee` | String | `"QuestNPC"` | 新任务的默认收件人、新奖励的默认发件人；修改它不会改变旧任务或旧奖励。 |

### 自选奖励信件模板（`config/contactquests/choice_templates.json`）

供服务端在玩家领取**明信片选择奖励（`contactquests:parcel_choice`）**时生成请求信件内容。当奖励的 `template_group` 保持 `"default"` 时，服务端会按玩家客户端语言自动切换 `en_us`（英文）或 `"default"`（中文）模板组：

```json
{
  "default": [
    {
      "id": "warm_greeting",
      "weight": 10,
      "text": "{recipient}，展信安好：\n托付的「{quest}」已顺利办妥，请放心。\n这回谢礼想要{reward}，得空劳烦寄来，多谢！\n—— {player}"
    }
  ],
  "en_us": [
    {
      "id": "friendly_card",
      "weight": 10,
      "text": "Dear {recipient},\n\"{quest}\" is all taken care of!\nI'd love to go with {reward} whenever you can mail it over.\nThanks, {player}"
    }
  ]
}
```

- **校验限制**：`1..128` 个分组（`[a-z0-9_./:-]{1,128}`），每组 `1..128` 条且组内 `id` 唯一，`weight >= 0`（单组总权重须大于 `0`），`text` 非空且不超过 `1500` 字（替换后总长不超过 `2000` 字）。
- **可用变量**：`{recipient}`、`{player}`、`{quest}`、`{task_goal}`、`{reward}`。格式不合法时会记录警告并沿用旧配置。

### AI NPC 配置概览（`config/contactquests/npc_llm.json`）

仅在服务端读取（API 密钥环境变量名与完整配置绝不下发给客户端）。包含总开关 `enabled`（默认 `false`）、`providers` 与 `npcs`；完整字段与安全规范见 [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)。

### 延迟、重试与热重载

- **奖励配送**：`is_ender = true` 或 `enable_delivery_time = false` 时倒计时为 `0`；否则使用发件人 NPC 的 `deliveryTime`（整数 tick，默认 `0`；存在 KubeJS NPC 配置时优先其时间，否则读取 JSON，为 `0` 时无额外计时）。服务器处理、队伍邮箱绑定与邮箱空间依然必要，失败会按 `retry_interval` 重试。
- **任务寄入与 AI NPC**：`enable_delivery_time = true` 且 `deliveryTime > 0` 时普通邮件（含寄给 AI NPC 的来信）按配置计时（为 `0` 时无额外计时）。任务寄入的末影包裹（Ender parcel）与末影明信片（Ender postcard）跳过 NPC 倒计时；红包没有独立的末影任务物品。
- **加载与 `/reload` 重载机制**：
  - `contactquests-common.toml`：由 NeoForge 配置系统加载。
  - `choice_templates.json` 与 `npc_llm.json`：随 `/reload`（服务端数据包重载）同步刷新生效，并会一同刷新任务索引、占位符和 KubeJS 注册回调。
  - `npc_config.json`：在模组初始化时从硬盘加载，修改后请重启服务器生效（或通过 KubeJS 脚本动态覆盖配置）；本模组不额外注册 `/contactquests reload` 子命令。

**相关页面**: [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置) | [命令与权限](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#中文指南) | [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南)
