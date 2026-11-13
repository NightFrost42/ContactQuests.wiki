# NPC Interaction Config

[English](#english-guide) · [中文](#中文配置)

<a id="english-guide"></a>

## English Guide

`config/contactquests/npc_config.json` configures per-NPC delivery time and mismatched-item handling for **ContactQuests 2.1.5-1.21.1** (Minecraft 1.21.1 NeoForge). The root object maps each **NPC name** (the quest addressee and reward sender name; no in-world NPC entity is required) to its settings.

Rules apply only to mail entering the mod's NPC processing path—not arbitrary mail. In 2.1.5, this normally requires an address matching an active (startable and uncompleted) quest for the player's current team.

### Configuration Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `deliveryTime` | Int | `0` | Delivery delay in ticks (`20` ticks ≈ `1` second at 20 TPS) when `enable_delivery_time = true` in [Configuration Guide](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#english-config). Skipped for Ender mail or when disabled; overridden by [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide) if set. |
| `errorSolve` | List | 1 default rule | Rule list (defaults to one default rule entry, not `[]`). On valid, non-empty mismatched items, the trigger count for that player and NPC name increments by `1`, and the rule with the **largest `count` where `count <= trigger count`** is selected. |

### `errorSolve` Rule Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `count` | Int | `1` | Minimum trigger count required to match this rule (`count <= trigger count`). |
| `returnType` | String | `"NOW"` | Case-sensitive strategy: `"NOW"`, `"Save"`, `"WithReward"`, or `"Discard"`. |
| `styleType` | String | `"Random"` | Reply style source: `"Random"` (random available style), `"Specific"` (chosen message's `style`), or `"Same"` (this rule's `style`). |
| `style` | String | `"default"` | Style ID used when `styleType` is `"Same"` (for example, `"contact:default"`). |
| `isAllEnder` | Boolean | `false` | Combined with the chosen message's `isEnder` via `isAllEnder \|\| message.isEnder` (`true` overrides `false`) for both the rule's returned items and reply letter. |
| `message` | List | 1 default entry | Weighted candidate replies (defaults to one default message entry, not `[]`). |

### `returnType` Strategies

| Value | Behavior |
| --- | --- |
| `"NOW"` | Schedules only the current mismatched items and a reply letter for return (does not clear previously stored items). |
| `"Save"` | Appends the current items to storage for that player and NPC name and sends a reply letter. |
| `"WithReward"` | On mismatch, stores current items and sends a reply (same as `"Save"`). Stored items are returned and cleared (without an extra reply) only when the **same player** claims a mail reward from the **same sender name** and the mod **generates and distributes item rewards**—not after items are already in the mailbox. At distribution time, it checks whether `(accumulated count + 1)` selects a `"WithReward"` rule; non-item rewards are not guaranteed to trigger this. |
| `"Discard"` | Discards the current unmatched items and sends a reply (items are not dropped in the world). Does not clear previously stored items. |

### `message` Fields & Placeholders

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | String | `"Hello World!"` | Reply text; supports `\n` line breaks. If placeholder resolution fails for a candidate, another valid candidate is re-selected (falls back to `"Error: No valid message"` if all fail). |
| `style` | String | `"default"` | Style ID used when `styleType` is `"Specific"` (recommended: `"contact:default"`). |
| `isEnder` | Boolean | `false` | Marks this message as Ender mail (evaluated as `isAllEnder \|\| isEnder` for returned items and reply delivery). |
| `weight` | Int | `1` | Selection weight (falls back to uniform random if total valid weight `<= 0`). |

Built-in NPC reply placeholders:

- `<trigger_count>` / `<triggerCount>`: current trigger count.
- `<item_1_name>`, `<item_1_count>`: item stack name and count (1-indexed).
- `<total_amount>` / `<total_count>`: total item quantity.
- `<total_types>`: number of item stacks in storage/context (not guaranteed to be unique item types).
- `<player_name>` is not included by default; extend via [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide) if needed.

### Example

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
          {"text": "Stored (<total_amount> items). Handled by reward-return rules."}
        ]
      },
      {
        "count": 8,
        "returnType": "Discard",
        "styleType": "Same",
        "style": "contact:default",
        "isAllEnder": true,
        "message": [
          {"text": "Unmatched items discarded (trigger #<trigger_count>)."}
        ]
      }
    ]
  }
}
```

### Notes

- **Per-player tracking**: Error counts and stored items are tracked separately per player and NPC name (not shared across a team), while reward and return mail still delivers to the current team's mailbox.
- **Ender delivery**: Marking mail as Ender via `isAllEnder` or `isEnder` skips the delivery countdown, but still requires a valid mailbox binding and available space.
- **`WithReward` checks `count + 1`**: In the example above, at `4` triggers, `4 + 1 = 5` selects `"WithReward"` on the next item reward from `QuestNPC`; at `7` triggers, `7 + 1 = 8` selects `"Discard"` instead.
- **No matching rule & reloading**: If no rule has `count <= trigger count`, valid items are still stored without a reply (start with `count: 1`). Public 2.1.5 has no reload command—restart the server after editing; see [Commands & Permissions](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#english-guide).

---

<a id="中文配置"></a>

## 中文配置

`config/contactquests/npc_config.json` 用于为 **ContactQuests 2.1.5-1.21.1**（Minecraft 1.21.1 NeoForge）配置各 NPC 的配送时间与寄错物品处理规则。根节点以 **NPC 名称**（任务收件人与奖励发件人名称，无需世界内实体 NPC）为键映射对应配置。

仅进入模组 NPC 处理路径的邮件会触发本配置。在 2.1.5 中，通常需要目标地址匹配当前队伍可开始且未完成的任务。

### 主配置字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `deliveryTime` | Int | `0` | 配送耗时（Tick，20 TPS 下 `20` Tick ≈ `1` 秒）。在 [配置文件指南](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#中文配置) 开启 `enable_delivery_time` 时生效；末影邮件或全局关闭耗时将跳过倒计时，若 [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南) 设置了配送时间则优先使用脚本值。 |
| `errorSolve` | List | 1 条默认规则 | 规则列表（默认包含 1 条默认规则，而非 `[]`）。收到有效且非空的未匹配物品时，按玩家和 NPC 名称分别记录的触发次数 `+ 1`，并选择满足 `count <= 当前触发次数` 且 **`count` 最大** 的规则。 |

### `errorSolve` 规则字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `count` | Int | `1` | 生效所需的最小触发次数（`count <= 触发次数`）。 |
| `returnType` | String | `"NOW"` | 物品处理策略（区分大小写）：`"NOW"`、`"Save"`、`"WithReward"` 或 `"Discard"`。 |
| `styleType` | String | `"Random"` | 回信样式来源：`"Random"`（可用样式随机）、`"Specific"`（选中消息的 `style`）或 `"Same"`（本规则的 `style`）。 |
| `style` | String | `"default"` | 当 `styleType` 为 `"Same"` 时使用的样式 ID（如 `"contact:default"`）。 |
| `isAllEnder` | Boolean | `false` | 与选中消息的 `isEnder` 按 `isAllEnder \|\| message.isEnder` 组合（`true` 会覆盖消息中的 `false`），共同作用于该规则的退回物品与回信配送。 |
| `message` | List | 1 条默认消息 | 按权重抽取的候选回信列表（默认包含 1 条默认消息，而非 `[]`）。 |

### `returnType` 物品处理策略

| 取值 | 处理行为 |
| --- | --- |
| `"NOW"` | 仅将本次未匹配物品连同一封回信安排退回（不清空此前已暂存的物品）。 |
| `"Save"` | 将本次物品追加到该玩家与该 NPC 的暂存列表，并发送一封回信。 |
| `"WithReward"` | 寄错时同 `"Save"` 先暂存并回信。仅当**同一玩家**领取**同名发件人**邮件奖励、且模组**生成并分发物品奖励**时（并非物品已收到邮箱后才触发），才检查“累计次数 `+ 1`”是否选中 `"WithReward"` 规则；命中则一并寄回并清空暂存（不再附带新回信）。非物品奖励不保证触发。 |
| `"Discard"` | 丢弃本次未匹配物品并发送回信（不会在世界里掉落物品）；不会清空此前已暂存的物品。 |

### `message` 消息字段与内置变量

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | String | `"Hello World!"` | 回信正文，支持 `\n` 换行。占位符解析失败的候选会被剔除并重选；全部失败则发送 `"Error: No valid message"`。 |
| `style` | String | `"default"` | 当 `styleType` 为 `"Specific"` 时使用的样式 ID（建议填 `"contact:default"`）。 |
| `isEnder` | Boolean | `false` | 标记该消息为末影邮件（按 `isAllEnder \|\| isEnder` 作用于退回物品与回信配送）。 |
| `weight` | Int | `1` | 抽取权重（有效候选总权重 `<= 0` 时回退为均匀随机）。 |

内置 NPC 回信占位符：

- `<trigger_count>` / `<triggerCount>`：当前触发次数。
- `<item_1_name>`、`<item_1_count>`：物品堆名称与数量（`item` 变量从 `1` 开始计数）。
- `<total_amount>` / `<total_count>`：物品总数量。
- `<total_types>`：暂存或上下文中的物品堆数量（不保证去重）。
- 默认不含 `<player_name>`；如需扩展请通过 [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南) 实现。

### 配置示例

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
          {"text": "已暂存（共 <total_amount> 个物品），按奖励返还规则处理。"}
        ]
      },
      {
        "count": 8,
        "returnType": "Discard",
        "styleType": "Same",
        "style": "contact:default",
        "isAllEnder": true,
        "message": [
          {"text": "本次未匹配物品已丢弃（第 <trigger_count> 次触发）。"}
        ]
      }
    ]
  }
}
```

### 注意事项

- **按玩家独立记录**：错误次数与暂存物品按玩家和 NPC 名称分别记录，不与队伍共享；奖励和退回邮件仍投递到当前队伍绑定的邮箱。
- **末影配送**：通过 `isAllEnder` 或 `isEnder` 启用末影配送会跳过倒计时，但仍需有效邮箱绑定与可用空间。
- **`WithReward` 按“次数 + 1”判定**：以上述示例为例，累计 `4` 次时下一次领取 `QuestNPC` 物品奖励会按 `4 + 1 = 5` 命中 `"WithReward"` 返还暂存；若已达 `7` 次，则 `7 + 1 = 8` 会命中 `"Discard"`。
- **未命中规则与重载**：无规则满足 `count <= 触发次数` 时仍会暂存有效物品但不发回信（建议以 `count: 1` 起步）。公开版 2.1.5 无重载命令，改后请重启服务端；可用命令见 [命令与权限](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#中文指南)。
