# NPC Interaction Config

[English](#english-guide) · [中文](#中文配置)

<a id="english-guide"></a>

## English Guide

For **ContactQuests 2.1.6-1.21.1** (Minecraft 1.21.1 NeoForge), NPC mail behavior is configured in two server-side JSON files:

1. **`config/contactquests/npc_config.json`** — Standard rule-based per-NPC delivery time, mismatched-item handling, and reply letters.
2. **`config/contactquests/npc_llm.json`** — Optional OpenAI-compatible AI NPC correspondence and dynamic quest publishing (disabled by default).

Rules apply only to mail entering the mod's NPC processing path—not arbitrary player-to-player mail. Typically this requires a recipient matching an active quest, a KubeJS NPC config, or an enabled AI NPC.

### Part 1: Standard NPC Rules (`config/contactquests/npc_config.json`)

The root object maps each **NPC name** (the quest addressee and reward sender name; no in-world NPC entity is required) to its settings.

#### Configuration Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `deliveryTime` | Int | `0` | Delivery delay in ticks (`20` ticks ≈ `1` second at 20 TPS) when `enable_delivery_time = true` in [Configuration Guide](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#english-config). Applies to normal mail to this NPC (including AI NPCs) unless Ender or overridden by [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide). |
| `errorSolve` | List | 1 default rule | Rule list (defaults to one default rule entry, not `[]`). On valid, non-empty mismatched items, the trigger count for that player and NPC name increments by `1`, and the rule with the **largest `count` where `count <= trigger count`** is selected. |

#### `errorSolve` Rule Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `count` | Int | `1` | Minimum trigger count required to match this rule (`count <= trigger count`). |
| `returnType` | String | `"NOW"` | Case-sensitive strategy: `"NOW"`, `"Save"`, `"WithReward"`, or `"Discard"`. |
| `styleType` | String | `"Random"` | Reply style source: `"Random"` (random available style), `"Specific"` (chosen message's `style`), or `"Same"` (inherits the incoming postcard's style if present, falling back to this rule's `style`). |
| `style` | String | `"default"` | Fallback style ID used when `styleType` is `"Same"` and no incoming postcard style was captured (for example, `"contact:default"`). |
| `isAllEnder` | Boolean | `false` | Combined with the chosen message's `isEnder` via `isAllEnder \|\| message.isEnder` (`true` overrides `false`) for both returned items and reply letter. |
| `message` | List | 1 default entry | Weighted candidate replies (defaults to one default message entry, not `[]`). |

#### `returnType` Strategies

| Value | Behavior |
| --- | --- |
| `"NOW"` | Increments trigger count and immediately schedules the current mismatched items plus a reply letter for return (does not clear previously stored items). |
| `"Save"` | Increments trigger count, appends the current items to storage for that player and NPC name, and sends a reply letter. |
| `"WithReward"` | On mismatch, increments trigger count and **silently escrows** the current items and incoming postcard style without sending an immediate reply. When the **same player** later claims a reward from the **same sender name** (including non-item table rewards), if the player's current trigger count matches a `"WithReward"` rule, the escrowed items are mailed back together with a reply letter and cleared. |
| `"Discard"` | Increments trigger count, discards the current unmatched items (without dropping in world or clearing prior storage), and sends a reply letter with current-batch item placeholders intact. |

#### `message` Fields & Placeholders

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | String | `"Hello World!"` | Reply text; supports `\n` line breaks. If placeholder resolution fails for a candidate, another valid candidate is re-selected (falls back to `"Error: No valid message"` if all fail). |
| `style` | String | `"default"` | Style ID used when `styleType` is `"Specific"` (recommended: `"contact:default"`). |
| `isEnder` | Boolean | `false` | Marks this message as Ender mail (evaluated as `isAllEnder \|\| isEnder`). |
| `weight` | Int | `1` | Selection weight (falls back to uniform random if total valid weight `<= 0`). |

Built-in NPC reply placeholders:

- `<trigger_count>` / `<triggerCount>`: current trigger count.
- `<item_1_name>`, `<item_1_count>`: item stack name and count (1-indexed).
- `<total_amount>` / `<total_count>`: total item quantity.
- `<total_types>`: number of item stacks in storage/context.
- Custom variables (including player-specific text) can be registered with `event.registerNpcReply` via [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide).

#### Standard Example

```json
{
  "QuestNPC": {
    "deliveryTime": 600,
    "errorSolve": [
      {
        "count": 1,
        "returnType": "NOW",
        "styleType": "Random",
        "message": [
          {"text": "Wrong item: <item_1_name> x<item_1_count>.\nScheduled for return (count: <trigger_count>).", "weight": 3},
          {"text": "No active quest needs this. Scheduled for return."}
        ]
      },
      {
        "count": 3,
        "returnType": "Save",
        "styleType": "Specific",
        "message": [
          {"text": "Stored for now. Stacks: <total_types>, total: <total_amount>.", "style": "contact:default"}
        ]
      },
      {
        "count": 5,
        "returnType": "WithReward",
        "styleType": "Same",
        "style": "contact:default",
        "message": [
          {"text": "Here are the items you sent earlier (<total_amount> total), along with your reward!"}
        ]
      },
      {
        "count": 8,
        "returnType": "Discard",
        "styleType": "Same",
        "style": "contact:default",
        "isAllEnder": true,
        "message": [
          {"text": "Unmatched <item_1_name> x<item_1_count> discarded (trigger #<trigger_count>)."}
        ]
      }
    ]
  }
}
```

---

### Part 2: Optional AI NPC Config (`config/contactquests/npc_llm.json`)

Server-only configuration (`enabled: false` by default). An enabled AI NPC completely handles non-task mail addressed to it and never falls back to `npc_config.json` `errorSolve` messages even if the API call temporarily fails (mail stays safely queued for automatic retry).

#### Security & Network Rules

- **Credentials**: Store only the **server environment variable name** in `apiKeyEnv` (e.g., `"OPENAI_API_KEY"`), never a raw key in JSON. Configs and keys are never synced to clients.
- **Endpoints**: For `"openai_compatible"`, only `https://...` or loopback HTTP (`http://localhost`, `http://127.0.0.1`, `http://[::1]`) URLs without query strings, fragments, or embedded credentials are accepted (`/chat/completions` is appended if omitted).

#### Top-Level, `providers` & `npcs` Fields

| Section | Field | Default / Constraint | Description |
| --- | --- | --- | --- |
| Root | `enabled` | `false` | Global enable toggle for AI NPCs. |
| Provider | `transport` | `"mock"` | `"mock"` (offline test responder) or `"openai_compatible"`. |
| Provider | `endpoint` | `""` | Base or `/chat/completions` URL for `"openai_compatible"`. |
| Provider | `apiKeyEnv` | `""` | Server environment variable name holding the Bearer token (optional for local no-auth gateways). |
| Provider | `model` / `reasoning` | `"fixed-mock"` / `"default"` | Default model name (`1..128`) and reasoning effort (`default`, `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`). |
| Provider | `timeoutSeconds` / `maxTokens` | `30` (`1..180`) / `1024` (`64..8192`) | HTTP timeout and max completion tokens. |
| Provider | `tools` | `[]` | Allowed tools for this provider: `"get_quest"`, `"publish_quest"`. Effective NPC tools are the intersection of `provider.tools` and `npc.tools`. |
| NPC | `enabled` / `provider` | `false` / `"mock"` | Per-NPC enable toggle and provider key. |
| NPC | `persona` | `"You are a helpful quest NPC."` | System persona prompt (`1..8192` chars). |
| NPC | `scope` | `"player"` | `"player"` (private per player) or `"team"` (shared per FTB Team; multi-member teams require `"team"` for `publish_quest`). |
| NPC | `historyTurns` | `12` (`1..64`) | Conversation turns retained per conversation. |
| NPC | `tools` / `chapterId` | `[]` / `""` | Enabled tools; `chapterId` (16-hex ID) is required when `"publish_quest"` is granted. |
| NPC | `questPrefix` / `maxPublishedQuests` | `"npc"` / `16` (`0..128`) | Stable key prefix and max quests published per conversation. |
| NPC | `cooldownTicks` | `40` (`0..12000`) | Minimum ticks between consecutive AI turns for that conversation. |
| NPC | `autoFill` | `false` | When `false`, hides the NPC from Postbox autocomplete until an unlocked/completed quest references them or a conversation has started (players who already know the name can still type it manually). |

#### AI Mail Behavior & Dispositions

- **Multi-postcard pagination**: Long AI replies are automatically split across consecutive Contact postcards (`ContactQuestsNpcLetter` fragments) within rendering bounds and Contact's 1024-character limit without dropping words.
- **Item dispositions (`mail_policy`)**: The AI decides `keep` (retain up to 256 stacks in NPC memory), `return` (return current + kept items), `withReward` (escrow items until the player claims a reward from this NPC), or `discard`.
- **Delivery delay**: Incoming mail to AI NPCs honors `deliveryTime` from `npc_config.json` / KubeJS when `enable_delivery_time = true` (Ender mail skips delay).

#### AI NPC Example (`npc_llm.json`)

```json
{
  "enabled": true,
  "providers": {
    "local_openai": {
      "transport": "openai_compatible",
      "endpoint": "https://api.example.com/v1",
      "apiKeyEnv": "CONTACTQUESTS_LLM_KEY",
      "model": "gpt-4o-mini",
      "reasoning": "low",
      "timeoutSeconds": 45,
      "maxTokens": 1024,
      "tools": ["get_quest", "publish_quest"]
    }
  },
  "npcs": {
    "Scholar Lin": {
      "enabled": true,
      "provider": "local_openai",
      "persona": "You are Scholar Lin, a warm cartographer studying ancient ruins.",
      "scope": "team",
      "historyTurns": 12,
      "tools": ["get_quest", "publish_quest"],
      "chapterId": "1234567890ABCDEF",
      "questPrefix": "scholar",
      "maxPublishedQuests": 8,
      "cooldownTicks": 40,
      "autoFill": true
    }
  }
}
```

### Notes

- **Per-player vs. AI scope**: Standard `npc_config.json` counters and stored items are tracked separately per player and NPC name; AI NPCs can choose `"player"` or `"team"` scope. Rewards and returns always go to the team's bound Mailbox.
- **Reloading**: Run `/reload` to reload `npc_llm.json` and KubeJS NPC settings cleanly; restart the server after editing `npc_config.json`. See [Commands & Permissions](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#english-guide).

---

<a id="中文配置"></a>

## 中文配置

在 **ContactQuests 2.1.6-1.21.1**（Minecraft 1.21.1 NeoForge）中，NPC 的邮件交互可以通过两份仅服务端生效的 JSON 文件配置：

1. **`config/contactquests/npc_config.json`** — 常规规则配置（配送耗时、寄错物品阶梯处理与回信模板）。
2. **`config/contactquests/npc_llm.json`** — 可选 AI NPC 配置（OpenAI 兼容大模型书信往来与对话动态发任务，默认关闭）。

只有进入模组 NPC 处理路径的邮件才会触发这些规则，并非玩家之间互寄的任意邮件。通常需要目标名称匹配当前可参与任务、KubeJS 脚本 NPC，或已启用的 AI NPC。

### 第一部分：常规 NPC 规则（`config/contactquests/npc_config.json`）

根节点是一个以 **NPC 名称**（任务的收件人及奖励的发件人名称，不要求世界中有实体 NPC）为键、配置对象为值的 JSON Map。

#### 主配置字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `deliveryTime` | Int | `0` | 配送耗时（Tick，20 TPS 下 `20` Tick ≈ `1` 秒）。在 [配置文件指南](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#中文配置) 开启 `enable_delivery_time` 时对发往该 NPC 的普通邮件（含 AI NPC）生效；末影邮件跳过倒计时；若 [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南) 覆盖了耗时则以脚本为准。 |
| `errorSolve` | List | 1 条默认规则 | 规则列表（默认包含 1 条默认规则，而非 `[]`）。收到有效且非空的未匹配物品时，按玩家与 NPC 独立记录的触发次数 `+ 1`，并选择满足 `count <= 当前触发次数` 且 **`count` 最大** 的规则。 |

#### `errorSolve` 规则字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `count` | Int | `1` | 生效所需的最小触发次数（`count <= 触发次数`）。 |
| `returnType` | String | `"NOW"` | 物品处理策略（区分大小写）：`"NOW"`、`"Save"`、`"WithReward"` 或 `"Discard"`。 |
| `styleType` | String | `"Random"` | 回信样式来源：`"Random"`（可用样式随机）、`"Specific"`（选中消息的 `style`）或 `"Same"`（优先沿用玩家来信明信片的样式，若来信无样式则回退到本规则的 `style`）。 |
| `style` | String | `"default"` | 当 `styleType` 为 `"Same"` 且未记录到来信明信片样式时使用的兜底样式 ID（如 `"contact:default"`）。 |
| `isAllEnder` | Boolean | `false` | 与选中消息的 `isEnder` 按 `isAllEnder \|\| message.isEnder` 组合（`true` 覆盖 `false`），作用于退回物品与回信配送。 |
| `message` | List | 1 条默认消息 | 按权重抽取的候选回信列表（默认包含 1 条默认消息，而非 `[]`）。 |

#### `returnType` 物品处理策略

| 取值 | 处理行为 |
| --- | --- |
| `"NOW"` | 触发次数 `+ 1`，立刻将本次未匹配物品连同一封回信安排退回（不清空此前暂存物品）。 |
| `"Save"` | 触发次数 `+ 1`，将本次物品追加到该玩家在该 NPC 处的暂存列表，并发送一封回信。 |
| `"WithReward"` | 寄错时触发次数 `+ 1`，并将物品与来信明信片样式**静默托管**（当时不额外回信）。仅当**同一玩家**后续领取**同名发件人**奖励（包含奖励表中的非物品奖励生效时），系统按当前实际触发次数校验命中 `"WithReward"` 规则后，才将托管物品与回信一并寄回并清空暂存。 |
| `"Discard"` | 触发次数 `+ 1`，丢弃本次未匹配物品并发送回信（保留当次物品供回信占位符读取，不在世界掉落，也不清空此前暂存）。 |

#### `message` 消息字段与内置变量

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | String | `"Hello World!"` | 回信正文，支持 `\n` 换行。占位符解析失败的候选会被剔除并重选；全部失败则发送 `"Error: No valid message"`。 |
| `style` | String | `"default"` | 当 `styleType` 为 `"Specific"` 时使用的样式 ID（建议填 `"contact:default"`）。 |
| `isEnder` | Boolean | `false` | 标记该消息为末影邮件（按 `isAllEnder \|\| isEnder` 生效）。 |
| `weight` | Int | `1` | 抽取权重（有效候选总权重 `<= 0` 时回退为均匀随机）。 |

内置 NPC 回信占位符：

- `<trigger_count>` / `<triggerCount>`：当前触发次数。
- `<item_1_name>`、`<item_1_count>`：物品堆名称与数量（从 `1` 开始编号）。
- `<total_amount>` / `<total_count>`：物品总数量。
- `<total_types>`：暂存或上下文中的物品堆数量。
- 如需自定义变量或动态玩家名，可通过 [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南) 中的 `event.registerNpcReply` 注册。

#### 常规规则配置示例

```json
{
  "QuestNPC": {
    "deliveryTime": 600,
    "errorSolve": [
      {
        "count": 1,
        "returnType": "NOW",
        "styleType": "Random",
        "message": [
          {"text": "物品不匹配：<item_1_name> x<item_1_count>。\n已安排退回（累计第 <trigger_count> 次）。", "weight": 3},
          {"text": "当前任务不需要此物品，已安排退回。"}
        ]
      },
      {
        "count": 3,
        "returnType": "Save",
        "styleType": "Specific",
        "message": [
          {"text": "已暂存。当前堆数：<total_types>，总数：<total_amount>。", "style": "contact:default"}
        ]
      },
      {
        "count": 5,
        "returnType": "WithReward",
        "styleType": "Same",
        "style": "contact:default",
        "message": [
          {"text": "此前寄错的 <total_amount> 件物品已随谢礼一并寄回！"}
        ]
      },
      {
        "count": 8,
        "returnType": "Discard",
        "styleType": "Same",
        "style": "contact:default",
        "isAllEnder": true,
        "message": [
          {"text": "本次未匹配物品 <item_1_name> x<item_1_count> 已清理（第 <trigger_count> 次）。"}
        ]
      }
    ]
  }
}
```

---

### 第二部分：可选 AI NPC 书信配置（`config/contactquests/npc_llm.json`）

仅服务端读取，默认总开关 `enabled` 为 `false`。当某个 AI NPC 启用后，发往该收件人（任务消耗后的剩余物品或日常自由寄信）均由 AI 对话路径全权接管——即使接口一时连接失败，也不会回退到 `npc_config.json` 的 `errorSolve` 模板文案，而是保留队列自动重试。

#### 安全与传输校验规则

- **密钥隔离**：`apiKeyEnv` 只保存**服务端操作系统环境变量名**（例如 `"OPENAI_API_KEY"`），绝不在配置文件写入明文密钥，配置也绝不下发给客户端。
- **地址校验**：`"openai_compatible"` 仅允许 `https://...` 或本机回环 `http://localhost` / `http://127.0.0.1` / `http://[::1]`（禁止携带 query、fragment 或 URL 内嵌账号密码；末尾未带 `/chat/completions` 会自动补齐）。

#### 配置结构字段说明

| 所属层级 | 字段 | 默认值 / 范围 | 说明 |
| --- | --- | --- | --- |
| 根节点 | `enabled` | `false` | AI NPC 总开关。 |
| `providers` | `transport` | `"mock"` | `"mock"`（本地固定模拟响应）或 `"openai_compatible"`。 |
| `providers` | `endpoint` | `""` | OpenAI 兼容接口地址。 |
| `providers` | `apiKeyEnv` | `""` | 存放 Bearer API Key 的服务端环境变量名（本地无鉴权网关可留空）。 |
| `providers` | `model` / `reasoning` | `"fixed-mock"` / `"default"` | 默认模型名（`1..128` 字符）与思考强度（`default`/`none`/`minimal`/`low`/`medium`/`high`/`xhigh`/`max`）。 |
| `providers` | `timeoutSeconds` / `maxTokens` | `30`（`1..180`）/ `1024`（`64..8192`） | 请求超时秒数与单轮最大生成 Token 数。 |
| `providers` | `tools` | `[]` | 提供商层允许开放的工具白名单，支持 `"get_quest"`、`"publish_quest"`（NPC 最终可用工具取 `provider.tools` 与 `npc.tools` 的交集）。 |
| `npcs` | `enabled` / `provider` | `false` / `"mock"` | 单个 NPC 开关与所绑定的 provider 键名。 |
| `npcs` | `persona` | `"You are a helpful quest NPC."` | 人设系统提示词（`1..8192` 字符）。 |
| `npcs` | `scope` | `"player"` | 对话作用域：`"player"`（按玩家隔离）或 `"team"`（全队共享；多人团队由 NPC 发任务时须为 `"team"`）。 |
| `npcs` | `historyTurns` | `12`（`1..64`） | 上下文保留的最近对话轮数。 |
| `npcs` | `tools` / `chapterId` | `[]` / `""` | 启用的工具列表；开放 `"publish_quest"` 时必填 16 位十六进制 `chapterId`。 |
| `npcs` | `questPrefix` / `maxPublishedQuests` | `"npc"` / `16`（`0..128`） | 发布任务的键名前缀与单对话最多可发布的任务数量上限。 |
| `npcs` | `cooldownTicks` | `40`（`0..12000`） | 该对话连续轮次之间的最小间隔 tick。 |
| `npcs` | `autoFill` | `false` | 设为 `false` 时，邮筒地址联想不会提前暴露未解锁的 AI NPC（直到关联任务已解锁/已完成或对话已开启；知道名字的玩家仍可手输直寄）。 |

#### AI 书信、分页与附件托管行为

- **长回信自动分页**：AI 回信超过单张明信片渲染高度或 Contact 1024 字符限制时，会按完整码点边界自动拆分为连续多张明信片（写入 `ContactQuestsNpcLetter` 内部标签防重叠）陆续送达。
- **附件处置决策（`mail_policy`）**：支持 `keep`（暂存进 NPC 记忆，最多 256 堆）、`return`（退回当次及暂存物品）、`withReward`（暂存托管，待玩家下次领取该 NPC 奖励时随奖励一并寄回）、`discard`（丢弃当次附件）。
- **尊重物流延迟**：当全局 `enable_delivery_time = true` 时，非末影来信仍遵守该 NPC 在 `npc_config.json` 或 KubeJS 中配置的 `deliveryTime`。

#### AI NPC 配置示例（`npc_llm.json`）

```json
{
  "enabled": true,
  "providers": {
    "local_openai": {
      "transport": "openai_compatible",
      "endpoint": "https://api.example.com/v1",
      "apiKeyEnv": "CONTACTQUESTS_LLM_KEY",
      "model": "gpt-4o-mini",
      "reasoning": "low",
      "timeoutSeconds": 45,
      "maxTokens": 1024,
      "tools": ["get_quest", "publish_quest"]
    }
  },
  "npcs": {
    "Scholar Lin": {
      "enabled": true,
      "provider": "local_openai",
      "persona": "你是正在研究古代遗迹的学者林，回信语气温和克制，像一位真正的旅伴。",
      "scope": "team",
      "historyTurns": 12,
      "tools": ["get_quest", "publish_quest"],
      "chapterId": "1234567890ABCDEF",
      "questPrefix": "scholar",
      "maxPublishedQuests": 8,
      "cooldownTicks": 40,
      "autoFill": true
    }
  }
}
```

### 注意事项

- **数据隔离与投递**：`npc_config.json` 的计数与暂存按玩家与 NPC 独立记录；AI NPC 可按 `scope` 设为按玩家或按队伍共享；所有奖励与退回邮件均投递到当前队伍绑定的邮箱。
- **重载方式**：修改 `npc_llm.json` 后可通过 `/reload` 热重载；修改 `npc_config.json` 请重启服务器以加载。可用管理命令见 [命令与权限](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#中文指南)。
