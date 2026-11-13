# Tasks & Rewards Mechanics

[English Guide](#english-guide) · [中文指南](#中文指南)

---

<a id="english-guide"></a>

## English Guide

> **Version: 2.1.5-1.21.1 · Minecraft 1.21.1 / NeoForge**

ContactQuests links FTB Quests with physical mail: **Postboxes** send task mail, while **Mailboxes** handle team binding and reward delivery. Configured NPC recipients are name strings only and do not require an NPC entity in the world.

### Task Types

All three task types require mailing via a Postbox to the configured NPC recipient name, with required quantity set by `count` in the quest editor.

| Task Type | Matching & Requirement Rules |
| --- | --- |
| **Parcel Task** | Checks the configured item, required `count`, and FTB `Match Data Components` mode (ignore, fuzzy, or strict). |
| **Postcard Task** | Supports optional `postcard_style` and `postcard_text` (empty = unrestricted). Text uses a **contains** check after placeholder resolution, `\n` newline conversion, and trimming. |
| **Red Packet Task** | Checks the **first item** inside the Red Packet container for item/component rules (no special currency API). If `blessing` is non-empty, submitted text must **exactly equal** the configured text after placeholder resolution, `\n` newline conversion, and trimming; extra leading or trailing spaces in the submission can prevent a match. Empty `blessing` is unrestricted. |

### Reward Types

Mail rewards are delivered to the team's bound Mailbox. Linked reward tables handle item and non-item entries separately.

| Reward Type | Generation & Delivery Behavior |
| --- | --- |
| **Parcel Reward** | Sends the configured item (`count` plus an inclusive `0..random_bonus` roll). |
| **Red Packet Reward** | Sends a Red Packet holding the configured item (with `0..random_bonus`) and blessing text. |
| **Postcard Reward** | Sends a postcard with configured style and text; fixed at **1** card in `2.1.5-1.21.1` and unaffected by team multipliers. |
| **Random Table Parcel** | Draws **one** entry by weight from a Reward Table. Item entries are mailed normally; non-item entries execute directly in their own form without packing into a parcel or requiring another click. |
| **All Table Parcel** | Processes **all** entries in a Reward Table without weighted selection. Item entries are mailed normally; non-item entries execute directly in their own form without packing into a parcel or requiring another click. |

### Common Mechanics & Settings

- **Sender & Ender (`target_addressee`, `is_ender`)**: `target_addressee` sets the sender name (matching that sender's delivery config), and `is_ender` marks whether the reward uses Ender mail. Task submissions also distinguish normal vs. Ender Parcel/Postcard mail.

- **Delivery Countdown & Retries**: Rewards skip the NPC countdown only when `is_ender=true` or global `enable_delivery_time=false`; otherwise they use that sender's `deliveryTime`. Ender Parcel/Postcard task submissions also skip the countdown. Because server processing, a valid Mailbox binding, and free space are still required (failures trigger retries), skipping the countdown does not guarantee instant arrival. See [Configuration Guide](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#english-config).

- **Team Multiplier (`is_team_reward`, `team_reward_multiplier`)**: Defaults are `is_team_reward=false` and `team_reward_multiplier=1.0`. When enabled and a team is found, item rewards that compute quantity apply:
  `int((base_count + random_bonus_roll) × team_size × team_reward_multiplier)` — positive decimals truncate without rounding (e.g., `3 × 3 × 0.5 = 4.5 → 4`). If disabled or no team is found, the original count is kept. Postcard rewards stay `1`, Red Packet multipliers apply to the inner item, and non-item table entries are unaffected.

- **Unlock Tags (`unlock_tags`)**: Written to the `ContactQuestsUnlockTags` string list inside `custom_data` on the actually distributed reward item (for normal Parcel rewards, the **inner** item rather than the outer wrapper). Right-clicking with a tagged item in the **main hand** unlocks those tags for the player's **current team**; other quest prerequisites still apply. See [Advanced Quest Logic](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#english-guide).

### Supported Placeholders

Available in Postcard/Red Packet task matching text and corresponding reward text:

| Placeholder | Description | Example |
| --- | --- | --- |
| `<player_name>` | Name of the interacting player | `Steve` |
| `<team_name>` | Name of the player's FTB Team | `Steve's Party` |
| `<team_size>` | Current member count in the team | `3` |

---

<a id="中文指南"></a>

## 中文指南

> **适用版本：2.1.5-1.21.1 · Minecraft 1.21.1 / NeoForge**

ContactQuests 将 FTB Quests 与实体邮件物流结合：**邮筒**负责寄出任务邮件，**邮箱**负责绑定队伍与接收奖励。任务中配置的 NPC 仅表示收件人名称，不要求世界中存在实体 NPC。

### 任务类型

三类任务均需通过邮筒向指定的 NPC 收件人名称寄件，实际要求数量以任务编辑器中的 `count` 字段为准。

| 任务类型 | 校验与匹配规则 |
| --- | --- |
| **包裹任务** | 检查指定物品、所需 `count` 数量与组件匹配模式（忽略、模糊或严格）。 |
| **明信片任务** | 可配置 `postcard_style` 与 `postcard_text`（留空则不限）；文本经占位符解析、`\n` 换行转换并去除首尾空白后，按**包含**方式匹配。 |
| **红包任务** | 检查红包容器内**第一项**物品与组件设置（不接入特殊货币接口）。`blessing` 非空时，提交文本须与配置文本经占位符解析、`\n` 换行转换并去除首尾空白后的结果**完全相等**，提交时多余的首尾空白也可能导致不匹配；留空则不限。 |

### 奖励类型

邮件奖励发往队伍绑定的邮箱；关联奖励表时，物品条目与非物品条目按下方规则分别发放。

| 奖励类型 | 生成与发放规则 |
| --- | --- |
| **包裹奖励** | 发放指定物品，数量为 `count` 加上 `0..random_bonus`（含两端）的随机加量。 |
| **红包奖励** | 发放包含指定物品（同样支持 `0..random_bonus`）与祝福语的红包。 |
| **明信片奖励** | 发放指定样式与正文的明信片；公开版固定为 **1** 张，不受队伍人数倍率影响。 |
| **随机奖励表包裹** | 按权重从奖励表抽取**一项**。物品条目通过邮件发放；非物品条目按自身形式直接发放，不会装入包裹，也无需玩家另行点击领取。 |
| **全奖励表包裹** | 处理奖励表中的**所有**条目（不按权重抽取）。物品条目通过邮件发放；非物品条目按自身形式直接发放，不会装入包裹，也无需玩家另行点击领取。 |

### 通用配置与机制

- **发件人与末影设置（`target_addressee`、`is_ender`）**：`target_addressee` 配置发件人名称并对应其配送配置，`is_ender` 决定奖励是否使用末影邮件。任务入件的包裹与明信片同样区分普通与末影渠道。

- **配送倒计时与重试**：仅当奖励设置 `is_ender=true` 或全局 `enable_delivery_time=false` 时跳过 NPC 倒计时，否则使用对应发件人的 `deliveryTime`；任务入件的末影包裹或明信片也会跳过倒计时。由于仍依赖服务器处理、有效邮箱绑定与邮箱空位（失败会触发重试），跳过倒计时并不等于即时到账。详见[配置文件指南](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#中文配置)。

- **队伍人数倍率（`is_team_reward`、`team_reward_multiplier`）**：`is_team_reward` 默认为 `false`，`team_reward_multiplier` 默认为 `1.0`。启用且找到队伍后，参与数量计算的物品奖励按以下公式计算：
  `int((基础数量 + 本次随机加量) × 队伍人数 × 系数)` — 正数直接截断小数而不四舍五入（例如 `3 × 3 × 0.5 = 4.5 → 4`）。未启用或无队伍时保留原数量；明信片固定为 `1` 张，红包倍率作用于内部物品，非物品奖励表条目不受此倍率影响。

- **解锁标签（`unlock_tags`）**：标签写入实际分发奖励物品 `custom_data` 下的 `ContactQuestsUnlockTags` 字符串列表（普通包裹奖励写入**内部物品**而非外包装）。玩家仅在**主手右键**使用携带标签的物品时，才为**当前队伍**解锁对应标签，且任务其他前置条件仍需满足。详见[进阶任务逻辑](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#中文指南)。

### 支持的占位符

可用于明信片、红包任务的匹配文本及对应奖励文本：

| 占位符 | 说明 | 示例 |
| --- | --- | --- |
| `<player_name>` | 当前交互玩家名称 | `Steve` |
| `<team_name>` | 玩家所属 FTB 队伍名称 | `Steve's Party` |
| `<team_size>` | 该队伍当前成员数量 | `3` |
