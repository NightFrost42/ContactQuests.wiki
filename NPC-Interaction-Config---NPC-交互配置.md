# NPC Interaction Config / NPC 交互配置

<div align="center">

[**[ 🇺🇸 English Guide ]**](#english-guide) | [**[ 🇨🇳 中文配置 ]**](#中文配置)

</div>

---

<a id="english-guide"></a>

## 🇺🇸 English Guide

**File Path**: `config/contactquests/npc_config.json`

This file defines how specific NPCs behave, particularly regarding **Logistics Speed** and **Error Handling**.

When a player sends an item to an NPC that is **Wrong** (doesn't match the task) or **Extra** (task already completed), the mod intercepts the item and triggers the logic defined here based on the number of times the player has made mistakes.

### 📄 JSON Structure

The root object is a Map where the **Key** is the **NPC Name** and the **Value** is the configuration object.

```json
{
  "QuestNPC": {
    "deliveryTime": 1200,
    "errorSolve": [ ... ]
  }
}

```

### ⚙️ Main Fields

| Field | Type | Description |
| --- | --- | --- |
| **deliveryTime** | Int | **Delivery Delay** (Ticks).<br><br>If `enable_delivery_time` is true in the common config, this value determines how long mail takes to reach this specific NPC. |
| **errorSolve** | List | A list of interaction rules. The system selects the rule with the **highest `count**` that is less than or equal to the player's current error count. |

### 🧩 Interaction Logic (ErrorSolve)

Each entry in the `errorSolve` list controls the NPC's reaction at a specific stage of "annoyance" or interaction.

| Field | Type | Description |
| --- | --- | --- |
| **count** | Int | **Trigger Threshold**.<br><br>This rule activates when `Current_Error_Count >= count`. |
| **returnType** | String | **Reaction Strategy**. (See table below) |
| **styleType** | String | **Postcard Style Strategy**.<br><br>• `"Random"`: Pick a random available style.<br><br>• `"Specific"`: Use the style defined in the `message` object.<br><br>• `"Same"`: Force the style defined in the `style` field below. |
| **style** | String | **Forced Style ID**.<br><br>Required only if `styleType` is `"Same"`. (e.g., `contact:creeper`) |
| **isAllEnder** | Boolean | **Force Ender Mail**.<br><br>If `true`, all replies from this rule use Ender Mail (instant delivery), ignoring message settings. |
| **message** | List | A list of potential replies. The system picks one based on **Weight**. |

#### ↩️ Return Types (Critical)

These values (Case-Sensitive) determine what happens to the items the player sent.

| Value | Behavior | Item Status |
| --- | --- | --- |
| `"NOW"` | **Immediate Return**.<br><br>The NPC rejects the package. The item is returned immediately with a reply letter. | ↩️ Returned Instantly |
| `"Save"` | **Confiscate & Store**.<br><br>The NPC accepts the item but **does not return it yet**. It is stored in the NPC's data. The player only receives a reply letter. | 📥 Held by NPC |
| `"WithReward"` | **Return with Quest Reward**.<br><br>The NPC stores the current item. **ALL** items currently held by this NPC (including those from previous `"Save"` states) will be packaged together and returned **ONLY when the player claims a Quest Reward** via the UI.<br><br>⚠️ **Note**: Sending the item triggers a letter, but **NO items are returned at this moment**! | 🎁 Returned Later (On Claim) |
| `"Discard"` | **Delete**.<br><br>The NPC is angry. The item is destroyed and **never returned**. | 🗑️ Destroyed |

### 💬 Message Data

The `message` list allows you to define multiple potential replies with weighted randomness.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| **text** | String | `"Hello World!"` | The content of the reply letter. Supports `\n`. |
| **style** | String | `"default"` | Specific style ID (used if `styleType` is `"Specific"`). |
| **isEnder** | Boolean | `false` | Whether this specific message uses Ender Mail. |
| **weight** | Int | `1` | **Random Weight**. Higher values make this message more likely to be chosen. |

---

### 📝 Configuration Example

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
          { "text": "Wrong item! Take it back.", "weight": 10 },
          { "text": "I don't need this.", "weight": 1 }
        ]
      },
      {
        "count": 5,
        "returnType": "Save",
        "styleType": "Specific",
        "message": [
          {
            "text": "I'll keep this for now. I might give it back later.",
            "style": "contact:creeper"
          }
        ]
      },
      {
        "count": 10,
        "returnType": "WithReward",
        "styleType": "Same",
        "style": "contact:default",
        "message": [
          { "text": "Thanks for your persistence! I'll include all your 'gifts' in your next quest reward package." }
        ]
      }
    ]
  }
}

```

---

<a id="中文配置"></a>

## 🇨🇳 中文配置指南

**文件位置**: `config/contactquests/npc_config.json`

此文件用于定义特定 NPC 的行为，特别是 **物流耗时** 和 **错误处理逻辑**。

当玩家向 NPC 发送了 **错误物品** (不匹配任务需求) 或 **多余物品** (任务已完成) 时，模组会拦截该物品，并根据玩家累计的错误次数触发此处定义的逻辑。

### 📄 JSON 数据结构

根对象是一个 Map，键 (Key) 是 **NPC 名字**，值 (Value) 是该 NPC 的配置对象。

```json
{
  "QuestNPC": {
    "deliveryTime": 1200,
    "errorSolve": [ ... ]
  }
}

```

### ⚙️ 主要字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| **deliveryTime** | Int | **物流延迟** (Tick)。<br><br>如果通用配置中开启了 `enable_delivery_time`，此数值决定了邮件寄给该 NPC 需要多久。 |
| **errorSolve** | List | 交互规则列表。系统会选择 **`count` 值最大** 且小于等于玩家当前错误次数的那一条规则。 |

### 🧩 交互逻辑 (ErrorSolve)

`errorSolve` 列表中的每一项控制 NPC 在特定“厌烦”阶段的反应。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| **count** | Int | **触发阈值**。<br><br>当 `当前错误次数 >= count` 时，此规则生效。 |
| **returnType** | String | **物品处理策略**。(详见下方表格) |
| **styleType** | String | **明信片样式策略**。<br><br>• `"Random"`: 从所有可用样式中随机选择。<br><br>• `"Specific"`: 使用 `message` 对象中定义的样式。<br><br>• `"Same"`: 强制使用下方 `style` 字段定义的样式。 |
| **style** | String | **强制样式 ID**。<br><br>仅当 `styleType` 为 `"Same"` 时必填。(例如 `contact:creeper`) |
| **isAllEnder** | Boolean | **强制末影邮件**。<br><br>如果为 `true`，此规则下的所有回信都强制走末影渠道（秒送达），无视 message 中的设置。 |
| **message** | List | 回信列表。系统会根据 **权重 (Weight)** 随机抽取一条。 |

#### ↩️ 物品处理策略 (关键)

这些值 (区分大小写) 决定了玩家寄出的物品会被如何处理。

| 值 (Value) | 行为描述 | 物品去向 |
| --- | --- | --- |
| `"NOW"` | **立即退回**。<br><br>NPC 拒收包裹。物品会随回信立即退还给玩家。 | ↩️ 立即退回 |
| `"Save"` | **没收并暂存**。<br><br>NPC 收下物品，但**暂时不退还**。物品被存储在 NPC 的数据中。玩家只会收到一封回信。 | 📥 NPC 暂存 |
| `"WithReward"` | **随奖励返还**。<br><br>NPC 再次暂存本次物品。**所有**被该 NPC 暂存的物品（包括之前 `"Save"` 阶段存下的）将在玩家 **在界面上领取任务奖励 (Claim Reward)** 时被打包一并返还。<br><br>⚠️ **注意**：触发此状态时 NPC 会回信，但**物品不会在此时立即退回**！必须领取任务奖励才会触发返还。 | 🎁 稍后返还 (领取奖励时) |
| `"Discard"` | **销毁**。<br><br>NPC 很生气。物品被直接销毁，**永远不会退还**。 | 🗑️ 已销毁 |

### 💬 消息数据 (Message)

`message` 列表允许你定义多条可能的回信，并支持权重随机。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| **text** | String | `"Hello World!"` | 回信的文字内容。支持 `\n` 换行。 |
| **style** | String | `"default"` | 特定样式 ID (当 `styleType` 为 `"Specific"` 时使用)。 |
| **isEnder** | Boolean | `false` | 该条消息是否单独启用末影邮件。 |
| **weight** | Int | `1` | **随机权重**。数值越大，该条消息被选中的概率越高。 |

---

### 📝 配置示例 (Configuration Example)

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
          { "text": "你寄错东西了，拿回去吧。", "weight": 10 },
          { "text": "我不需要这个。", "weight": 1 }
        ]
      },
      {
        "count": 5,
        "returnType": "Save",
        "styleType": "Specific",
        "message": [
          {
            "text": "这东西我先帮你收着，也许以后会还给你。",
            "style": "contact:creeper"
          }
        ]
      },
      {
        "count": 10,
        "returnType": "WithReward",
        "styleType": "Same",
        "style": "contact:default",
        "message": [
          { "text": "看在你这么执着的份上，之前暂存的东西我会放在下次的任务奖励里一起寄给你。" }
        ]
      }
    ]
  }
}

```