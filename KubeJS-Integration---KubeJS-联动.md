# KubeJS Integration / KubeJS 联动

<div align="center">

[**[ 🇺🇸 English Guide ]**](#english-guide) | [**[ 🇨🇳 中文指南 ]**](#中文指南)

</div>

---

<a id="english-guide"></a>

## 🇺🇸 English Guide

ContactQuests exposes a global object `ContactQuests` for use in KubeJS scripts (Server Scripts). You do **not** need to use `Java.loadClass`.

### 🆔 Getting Quest IDs

Most methods require a `quest_id`. You can obtain this by **Right-Clicking** a quest in the FTB Quests editor and selecting **Copy ID**. The ID is usually a Hex String (e.g., `"5A3B1C"`).

### 📜 Event: Mail Received

**Event ID:** `ContactEvents.mailReceived`
Fired when a player attempts to send mail via a Mailbox.

| Method | Return Type | Description |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | The player sending the mail. |
| `event.recipient` | `String` | The name of the target NPC/Player. |
| `event.items` | `List<ItemStack>` | List of items being sent. |
| `event.isPostcard` | `boolean` | True if the mail is a postcard. |
| `event.getMailType(stack)` | `String` | Returns the type of the item: `'postcard'`, `'red_packet'`, `'parcel'`, or `'unknown'`. |
| `event.getContainerContents(stack)` | `List<ItemStack>` | Gets items inside a package/red packet. |
| `event.getPostcardText(stack)` | `String` | Gets the text content of a postcard. |
| `event.getPostcardStyle(stack)` | `String` | Gets the style ID of a postcard. |
| `event.getRedPacketBlessing(stack)` | `String` | Gets the blessing text of a red packet. |
| `event.intercept()` | `void` | **Stops the mail process.** The mail is NOT sent, tasks are NOT checked, and NPC logic is NOT triggered. Useful for custom handling. |

### 🛠️ API Reference

**Object:** `ContactQuests`

#### 1. Quest Modification (Tasks & Rewards)

* **Global Edit**: Permanently changes config files.
* **Saved Edit**: Overrides data for the current world only.
* **Note**: The `locale` parameter is required for all versions, but strictly effective only in **1.21.1+**. In 1.20.1, it acts as a placeholder.

| Method | Description |
| --- | --- |
| `editParcelTask(id: String, item: ItemStack, count: Number, target: String)` | Global edit for Parcel Task. |
| `editParcelTaskSaved(level: Level, id: String, item: ItemStack, count: Number, target: String)` | Saved edit for Parcel Task. |
| `editRedPacketTask(id: String, item: ItemStack, count: Number, blessing: String, target: String)` | Global edit for Red Packet Task. |
| `editRedPacketTaskSaved(level: Level, id: String, item: ItemStack, count: Number, blessing: String, target: String)` | Saved edit for Red Packet Task. |
| `editPostcardTask(id: String, style: String, text: String, target: String)` | Global edit for Postcard Task. |
| `editPostcardTaskSaved(level: Level, id: String, style: String, text: String, target: String)` | Saved edit for Postcard Task. |
| `editParcelReward(id: String, item: ItemStack, count: Number, randomBonus: Number, target: String)` | Global edit for Parcel Reward. |
| `editParcelRewardSaved(level: Level, id: String, item: ItemStack, count: Number, randomBonus: Number, target: String)` | Saved edit for Parcel Reward. |
| `editRedPacketReward(id: String, item: ItemStack, count: Number, blessing: String, randomBonus: Number, target: String)` | Global edit for Red Packet Reward. |
| `editRedPacketRewardSaved(level: Level, id: String, item: ItemStack, count: Number, blessing: String, randomBonus: Number, target: String)` | Saved edit for Red Packet Reward. |
| `editPostcardReward(id: String, style: String, text: String, sender: String)` | Global edit for Postcard Reward. |
| `editPostcardRewardSaved(level: Level, id: String, style: String, text: String, sender: String)` | Saved edit for Postcard Reward. |

#### 2. Text Overrides

Dynamically change quest text.

| Method | Description |
| --- | --- |
| `editQuestTitle(id: String, title: String, locale: String)` | Global title edit. |
| `editQuestTitleSaved(level: Level, id: String, title: String, locale: String)` | Saved title override. |
| `editQuestSubtitle(id: String, subtitle: String, locale: String)` | Global subtitle edit. |
| `editQuestSubtitleSaved(level: Level, id: String, subtitle: String, locale: String)` | Saved subtitle override. |
| `editQuestDescription(id: String, lines: List<String>, locale: String)` | Global description edit. |
| `editQuestDescriptionSaved(level: Level, id: String, lines: List<String>, locale: String)` | Saved description override. |
| `resetQuestTextSaved(level: Level, id: String, locale: String)` | Removes all saved text overrides for a quest. |

#### 3. Quest State & Logic

Manage quest progress and availability for specific teams.

| Method | Description |
| --- | --- |
| `forceQuest(team: TeamData, id: String)` | **Force Unlock**: Makes a quest available/visible even if dependencies are not met. |
| `unforceQuest(team: TeamData, id: String)` | Cancels the "Force Unlock" state. |
| `blockQuest(team: TeamData, id: String)` | **Force Lock**: Makes a quest unavailable even if dependencies are met. |
| `unblockQuest(team: TeamData, id: String)` | Cancels the "Force Lock" state. |
| `resetQuestState(team: TeamData, id: String)` | Resets both Forced and Blocked states to default. |
| `getData(player: Player)` | Helper to get `TeamData` for a player. |

#### 4. NPC & Logistics

| Method | Description |
| --- | --- |
| `setNpcConfig(level: Level, name: String, deliveryTime: Number, autoFill: boolean)` | `autoFill`: If **false**, the address bar won't auto-complete this NPC's name (Useful for Hidden NPCs). |
| `setTriggerCount(player: Player, npcName: String, count: Number)` | Sets the "error/annoyance" count for an NPC interaction. |
| `sendMail(player: Player, sender: String, item: ItemStack, isEnder: boolean)` | Sends a single item to a player's mailbox. |
| `sendParcel(player: Player, sender: String, items: List<ItemStack>, isEnder: boolean)` | Sends multiple items as a parcel. |

#### 5. Custom Text Replacers (Placeholders)

**Event ID:** `ContactEvents.registerReplacers`
Allows you to define custom placeholders (e.g., `<my_score>`) that are dynamically replaced with real data when a player submits a task or receives a reward.

| Method | Description |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | Defines a placeholder for **Postcard Tasks**. Used to validate if the player wrote the correct dynamic value. |
| `event.registerRedPacketTask(key, (player, team) => string)` | Defines a placeholder for **Red Packet Tasks**. |
| `event.registerPostcardReward((text, player) => string)` | Registers a global processor for **Postcard Rewards**. It runs on the reward text before sending. |
| `event.registerRedPacketReward((text, player) => string)` | **(1.21.1+ Only)** Registers a global processor for **Red Packet Rewards**. <br><br>⚠️ *Not available in 1.20.1 due to mod limitations.* |
| `event.registerNpcReply((text, context) => string)` | Process text for NPC error replies defined in `npc_config.json`. |

**Example Script:**

```javascript
ContactEvents.registerReplacers(event => {
    // Task Placeholder:
    // If the quest requires text "I am level <lvl>", and the player is Level 30,
    // they must write "I am level 30" to complete the task.
    event.registerPostcardTask("<lvl>", (player, team) => {
        return player.xpLevel.toFixed(0)
    })

    // Reward Replacer:
    // Replaces placeholders in the reward config before sending mail to player
    event.registerPostcardReward((text, player) => {
        if (text.includes("<server_time>")) {
            return text.replace("<server_time>", new Date().toLocaleTimeString())
        }
        return text
    })
})

```

---

<a id="中文指南"></a>

## 🇨🇳 中文指南

ContactQuests 在 KubeJS (服务端脚本) 中注册了一个全局对象 `ContactQuests`。你可以直接使用它，**不需要** `Java.loadClass`。

### 🆔 获取任务 ID (Quest ID)

大多数方法都需要 `quest_id` 参数。你可以通过在 FTB Quests 编辑器中 **右键点击** 任务并选择 **复制 ID (Copy ID)** 来获取。ID 通常是一串十六进制字符（例如 `"5A3B1C"`）。

### 📜 事件：收到邮件 (Mail Received)

**事件 ID:** `ContactEvents.mailReceived`
当玩家尝试通过邮筒寄出物品时触发。

| 方法/属性 | 类型 | 说明 |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | 发送邮件的玩家。 |
| `event.recipient` | `String` | 收件人名称 (NPC 或玩家名)。 |
| `event.items` | `List<ItemStack>` | 正在发送的物品列表。 |
| `event.isPostcard` | `boolean` | 如果是明信片则为 true。 |
| `event.getMailType(stack)` | `String` | 获取物品类型，返回：`'postcard'`, `'red_packet'`, `'parcel'`, 或 `'unknown'`。 |
| `event.getContainerContents(stack)` | `List<ItemStack>` | 获取包裹或红包内部的物品列表。 |
| `event.getPostcardText(stack)` | `String` | 获取明信片上的文字内容。 |
| `event.getPostcardStyle(stack)` | `String` | 获取明信片的样式 ID。 |
| `event.getRedPacketBlessing(stack)` | `String` | 获取红包上的祝福语。 |
| `event.intercept()` | `void` | **拦截邮件**。调用后邮件**不会**被发送，任务**不会**被检测，NPC 逻辑也**不会**触发。用于自定义处理逻辑。 |

### 🛠️ API 参考手册

**全局对象:** `ContactQuests`

#### 1. 任务与奖励修改

* **全局修改 (Global)**：直接修改配置文件，永久生效，影响所有存档。
* **存档修改 (Saved)**：仅将修改保存在当前世界数据中，重启服务器后依然有效，但不改变配置文件。
* **版本注意**：`locale` (语言) 参数在所有函数中都是必须的（为了兼容性），但仅在 **1.21.1+** 版本中真正生效。在 1.20.1 版本中，请填入任意字符串（如 "zh_cn"）占位即可。

| 方法名 (Method) | 说明 |
| --- | --- |
| `editParcelTask(id: String, item: ItemStack, count: Number, target: String)` | 全局修改邮递任务。 |
| `editParcelTaskSaved(level: Level, id: String, item: ItemStack, count: Number, target: String)` | 存档修改邮递任务。 |
| `editRedPacketTask(id: String, item: ItemStack, count: Number, blessing: String, target: String)` | 全局修改红包任务。 |
| `editRedPacketTaskSaved(level: Level, id: String, item: ItemStack, count: Number, blessing: String, target: String)` | 存档修改红包任务。 |
| `editPostcardTask(id: String, style: String, text: String, target: String)` | 全局修改明信片任务。 |
| `editPostcardTaskSaved(level: Level, id: String, style: String, text: String, target: String)` | 存档修改明信片任务。 |
| `editParcelReward(id: String, item: ItemStack, count: Number, randomBonus: Number, target: String)` | 全局修改包裹奖励。 |
| `editParcelRewardSaved(level: Level, id: String, item: ItemStack, count: Number, randomBonus: Number, target: String)` | 存档修改包裹奖励。 |
| `editRedPacketReward(id: String, item: ItemStack, count: Number, blessing: String, randomBonus: Number, target: String)` | 全局修改红包奖励。 |
| `editRedPacketRewardSaved(level: Level, id: String, item: ItemStack, count: Number, blessing: String, randomBonus: Number, target: String)` | 存档修改红包奖励。 |
| `editPostcardReward(id: String, style: String, text: String, sender: String)` | 全局修改明信片奖励。 |
| `editPostcardRewardSaved(level: Level, id: String, style: String, text: String, sender: String)` | 存档修改明信片奖励。 |

#### 2. 文本与描述覆盖 (Text Overrides)

动态修改任务显示的文本。

| 方法名 (Method) | 说明 |
| --- | --- |
| `editQuestTitle(id: String, title: String, locale: String)` | 全局修改标题。 |
| `editQuestTitleSaved(level: Level, id: String, title: String, locale: String)` | 存档修改标题。 |
| `editQuestSubtitle(id: String, subtitle: String, locale: String)` | 全局修改副标题。 |
| `editQuestSubtitleSaved(level: Level, id: String, subtitle: String, locale: String)` | 存档修改副标题。 |
| `editQuestDescription(id: String, lines: List<String>, locale: String)` | 全局修改描述。 |
| `editQuestDescriptionSaved(level: Level, id: String, lines: List<String>, locale: String)` | 存档修改描述。 |
| `resetQuestTextSaved(level: Level, id: String, locale: String)` | 清除该任务的所有存档级文本修改，恢复默认。 |

#### 3. 任务状态管理 (State & Logic)

针对特定队伍 (Team) 强制控制任务状态。

| 方法名 (Method) | 说明 |
| --- | --- |
| `forceQuest(team: TeamData, id: String)` | **强制解锁**：使任务变为可见/可完成状态，无视前置任务是否完成。 |
| `unforceQuest(team: TeamData, id: String)` | 取消强制解锁状态。 |
| `blockQuest(team: TeamData, id: String)` | **强制锁定**：使任务变为不可用/锁定状态，即使前置任务已完成。 |
| `unblockQuest(team: TeamData, id: String)` | 取消强制锁定状态。 |
| `resetQuestState(team: TeamData, id: String)` | 重置任务状态（同时取消强制解锁和强制锁定）。 |
| `getData(player: Player)` | 辅助方法：获取玩家的 `TeamData` 对象。 |

#### 4. NPC 与物流管理

| 方法名 (Method) | 说明 |
| --- | --- |
| `setNpcConfig(level: Level, name: String, deliveryTime: Number, autoFill: boolean)` | `autoFill`: 设为 **false** 时，在邮筒地址栏输入该 NPC 名字**不会自动补全**（可用于制作隐藏 NPC）。 |
| `setTriggerCount(player: Player, npcName: String, count: Number)` | 设置玩家在某 NPC 处的“错误/厌烦”计数（触发 NPC 特殊回复）。 |
| `sendMail(player: Player, sender: String, item: ItemStack, isEnder: boolean)` | 向玩家邮箱发送单个物品。 |
| `sendParcel(player: Player, sender: String, items: List<ItemStack>, isEnder: boolean)` | 向玩家发送包含多个物品的包裹。 |

### 📝 脚本示例 (Script Example)

```javascript
// Server Scripts
ServerEvents.loaded(event => {
    let level = event.server.overworld()
    
    // 存档修改示例：修改任务 "1A2B3C" 的描述
    // 注意：1.20.1 版本中 locale 参数无效但必须填写
    ContactQuests.editQuestDescriptionSaved(
        level, 
        "1A2B3C", 
        ["世界事件已触发！", "NPC 已经离开了这里。"], 
        "zh_cn"
    )
})

ContactEvents.mailReceived(event => {
    // 检查是否是寄给 "HiddenBoss" 的明信片
    if (event.recipient === "HiddenBoss" && event.getMailType(event.items[0]) === 'postcard') {
        let text = event.getPostcardText(event.items[0])
        
        if (text.includes("芝麻开门")) {
            // 拦截邮件，不让它按常规逻辑发送
            event.intercept()
            
            // 给予玩家奖励
            event.player.tell("你发现了隐藏的秘密！")
            let reward = ContactQuests.createRedPacket("GM", "恭喜", Item.of("minecraft:diamond", 10))
            ContactQuests.sendMail(event.player, "Server", reward, true)
            
            // 强制解锁隐藏任务线
            let teamData = ContactQuests.getData(event.player)
            ContactQuests.forceQuest(teamData, "9F8E7D")
        }
    }
})

```

#### 5. 自定义文本替换 (占位符注册)

**事件 ID:** `ContactEvents.registerReplacers`
允许你注册自定义占位符（例如 `<my_score>`）。当玩家提交任务或领取奖励时，这些占位符会被动态替换为实际数据。

| 方法名 (Method) | 说明 |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | 为 **明信片任务** 定义占位符。用于检测玩家是否填写了正确的动态数值。 |
| `event.registerRedPacketTask(key, (player, team) => string)` | 为 **红包任务** 定义占位符。 |
| `event.registerPostcardReward((text, player) => string)` | 为 **明信片奖励** 注册全局文本处理器。在奖励发放前处理文本。 |
| `event.registerRedPacketReward((text, player) => string)` | **(仅限 1.21.1+)** 为 **红包奖励** 注册全局文本处理器。<br><br>⚠️ *由于 Contact 模组限制，1.20.1 版本不支持此功能。* |
| `event.registerNpcReply((text, context) => string)` | 处理 `npc_config.json` 中定义的 NPC 回信文本。 |

**脚本示例:**

```javascript
ContactEvents.registerReplacers(event => {
    // 任务占位符 (Task):
    // 如果任务要求文本为 "我现在的等级是 <lvl>"，而玩家是 30 级，
    // 玩家必须在明信片上写 "我现在的等级是 30" 才能完成任务。
    event.registerPostcardTask("<lvl>", (player, team) => {
        return player.xpLevel.toFixed(0)
    })

    // 奖励替换器 (Reward):
    // 在向玩家发送奖励邮件前，处理配置中的文本
    event.registerPostcardReward((text, player) => {
        if (text.includes("<server_time>")) {
            return text.replace("<server_time>", new Date().toLocaleTimeString())
        }
        return text
    })
})

```