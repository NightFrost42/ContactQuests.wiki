# Tasks & Rewards Mechanics / 任务与奖励机制详解

<div align="center">

[**[ 🇺🇸 English Guide ]**](#-english-guide) | [**[ 🇨🇳 中文指南 ]**](#-中文指南)

</div>

---

<a id="english-guide"></a>

## 🇺🇸 English Guide

ContactQuests expands FTB Quests with logistics-based tasks and rewards. Instead of simply detecting items in your inventory, these tasks require physical interaction with the mail system.

### 📋 New Task Types

These tasks require you to package items and mail them to a specific NPC via a Mailbox.

#### 1. 📦 Parcel Task

**Goal:** Send specific items wrapped in a parcel to an NPC.

* **Target NPC**: The name of the recipient (e.g., "QuestNPC").
* **Item Requirement**: The specific item and quantity needed.
* **NBT Matching**: Supports `Match Data Components` settings (Ignore, Fuzzy, or Strict) to ensure players send exactly the right version of an item.

#### 2. 📨 Postcard Task

**Goal:** Send a postcard with specific style or content.

* **Style Requirement**: You can enforce a specific visual style (e.g., "Creeper Style") or allow any style.
* **Content Requirement**: The postcard must contain specific text.
* *Matching Logic*: The text on the submitted postcard must **contain** the text configured in the task.
* *Placeholders*: You can use placeholders like `<player_name>` in the required text. The task will auto-resolve these to check if the player wrote the correct name.



#### 3. 🧧 Red Packet Task

**Goal:** Send a Red Packet containing items/currency and a specific blessing.

* **Blessing**: The Red Packet must have a specific blessing (e.g., "Happy New Year").
* **Inner Item**: Checks what is *inside* the Red Packet (supports NBT matching).

---

### 🎁 New Reward Types

Rewards in ContactQuests are delivered as physical mail to the player's bound mailbox.

#### Common Reward Settings

All ContactQuests rewards share these advanced features:

* **Sender Name**: Customizes who the package comes from.
* **Ender Mail**: If enabled, the mail uses the "Ender" channel (instant delivery, ignores distance/dimension).
* **👥 Team Reward Multiplier**:
* *Logic*: `Reward Count = Configured Count × Team Size × Multiplier`.
* Useful for ensuring every member of a large team gets enough items from a single reward package.


* **🔓 Unlock Tags**:
* Reward items (currently best supported on **Postcards**) can carry hidden tags.
* When a player **reads/opens** the item, these tags are added to their data, potentially unlocking new quests or hidden stages.



#### Reward Categories

| Icon | Type | Description |
| --- | --- | --- |
| 📦 | **Parcel Reward** | Sends a standard parcel containing specific items. <br><br>Supports `Random Bonus` (e.g., "Give 1 Apple + 0~3 Random Extra"). |
| 🎲 | **Random Reward Parcel** | Links to a standard **Reward Table**. <br><br>Picks items randomly based on weights and wraps them in a parcel. |
| 📚 | **All Table Parcel** | Links to a **Reward Table**. <br><br>Ignores weights and gives **ALL** items listed in that table in a single shipment. |
| 📨 | **Postcard Reward** | Sends a postcard with custom text and style. |
| 🧧 | **Red Packet Reward** | Sends a Red Packet with a blessing and items inside. |

---

### 📝 Placeholders Support

You can use the following placeholders in **Postcard/Red Packet Tasks** (for matching requirements) and **Rewards** (for generating personalized text).

| Placeholder | Description | Example Output |
| --- | --- | --- |
| `<player_name>` | The name of the player interacting with the quest. | `Steve` |
| `<team_name>` | The name of the player's FTB Team. | `Steve's Party` |
| `<team_size>` | The number of members in the team. | `3` |

---

<a id="中文指南"></a>

## 🇨🇳 中文指南

ContactQuests 为 FTB Quests 扩展了基于物流体系的任务和奖励。这些任务不再是简单的“检测背包物品”，而是要求玩家通过真实的邮件系统进行交互。

### 📋 新增任务类型 (Tasks)

所有此类任务都需要玩家将物品打包，并通过邮筒寄送给指定的 NPC。

#### 1. 📦 邮递任务 (Parcel Task)

**目标**：将指定物品打包并寄给 NPC。

* **收件人 (Target NPC)**：指定 NPC 的名字（例如 "QuestNPC"）。
* **物品需求**：设置需要的物品和数量。
* **NBT 匹配**：支持 `数据组件匹配 (Match Data Components)` 设置（忽略、模糊或严格），可用于强制要求提交特定附魔或属性的物品。

#### 2. 📨 明信片任务 (Postcard Task)

**目标**：寄送一张具有特定样式或内容的明信片。

* **样式需求**：可以强制要求明信片的视觉样式（如“苦力怕样式”），也可以设为任意。
* **内容需求**：明信片必须包含特定的文字内容。
* *匹配逻辑*：玩家提交的明信片内容必须**包含**任务配置中的文本。
* *动态匹配*：支持在配置中使用 `<player_name>` 等占位符。任务会自动解析这些变量，以检查玩家是否按要求写了（例如）自己的名字。



#### 3. 🧧 红包任务 (Red Packet Task)

**目标**：寄送一个包含特定物品/货币和祝福语的红包。

* **祝福语**：红包上必须写有指定的祝福语（如“恭喜发财”）。
* **内部物品**：检查红包**内部**包裹的物品是否符合要求（同样支持 NBT 匹配）。

---

### 🎁 新增奖励类型 (Rewards)

ContactQuests 的奖励将以实体邮件的形式投递到玩家绑定的邮箱中。

#### 通用奖励设置

所有 ContactQuests 类型的奖励都拥有以下高级属性：

* **发件人名称**：自定义包裹上显示的来源名字。
* **末影邮件 (Ender Mail)**：开启后，邮件将通过“末影渠道”发送（瞬间送达，无视距离和维度限制）。
* **👥 团队人数倍率 (Team Multiplier)**：
* *计算公式*：`最终奖励数量 = 设定数量 × 团队人数 × 倍率系数`。
* *用途*：确保多人队伍在领取同一个任务奖励时，每个成员都能分到足够的物资。


* **🔓 解锁标签 (Unlock Tags)**：
* 奖励物品（目前在 **明信片** 上测试最稳定）可以携带隐藏的 Tag 数据。
* 当玩家**阅读或拆开**这些物品时，相应的 Tag 会被添加到玩家数据中。这可以配合 KubeJS 或任务的前置条件，用来解锁隐藏任务线。



#### 奖励分类详解

| 图标 | 类型 | 说明 |
| --- | --- | --- |
| 📦 | **包裹奖励 (Parcel)** | 发送一个包含指定物品的普通包裹。<br><br>支持设置 `随机额外数量 (Random Bonus)`（例如：给 1 个苹果 + 0~3 个随机额外苹果）。 |
| 🎲 | **随机奖励包裹 (Random)** | 关联一个标准的 **奖励表 (Reward Table)**。<br><br>根据权重**随机抽取**奖励表中的物品，并打包发送。 |
| 📚 | **全表奖励包裹 (All Table)** | 关联一个标准的 **奖励表 (Reward Table)**。<br><br>无视权重，直接将表中的**所有**物品打包在一次物流中发送给玩家。 |
| 📨 | **明信片奖励 (Postcard)** | 发送一张带有自定义内容和样式的明信片。 |
| 🧧 | **红包奖励 (Red Packet)** | 发送一个包含祝福语和内部物品的红包。 |

---

### 📝 占位符支持 (Placeholders)

你可以在 **明信片/红包任务**（用于内容匹配检测）以及 **明信片/红包奖励**（用于生成个性化文本）中使用以下占位符：

| 占位符 | 说明 | 输出示例 |
| --- | --- | --- |
| `<player_name>` | 交互任务的玩家名称。 | `Steve` |
| `<team_name>` | 玩家所属 FTB 队伍的名称。 | `Steve's Party` |
| `<team_size>` | 该队伍当前的成员数量。 | `3` |