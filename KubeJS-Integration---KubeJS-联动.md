# KubeJS Integration

[English Guide](#english-guide) | [中文指南](#中文指南)

---

<a id="english-guide"></a>

## English Guide

Applies to ContactQuests `2.1.5-1.21.1` (Minecraft `1.21.1` NeoForge). KubeJS integration is optional.

### Script Setup & Object IDs

* **Script location**: Place scripts in `kubejs/server_scripts/` (for example, `kubejs/server_scripts/contactquests.js`).
* **Global object & events**: `ContactQuests` is bound globally—do **not** use `Java.loadClass`. Two custom events are provided: `ContactEvents.mailReceived` and `ContactEvents.registerReplacers`.
* **Startup / world setup**: Use `ServerEvents.loaded` with `event.server.overworld()` when registering scripted NPCs or applying saved quest edits.
* **Object IDs**: In the FTB Quests editor, right-click the **specific Quest, Task, or Reward** you want to edit and copy its ID. Pass the ID as a **hex string** (e.g., `"5A3B1C2D3E4F0001"`) to avoid JavaScript integer precision loss (`parseId` tries hex first, then decimal).

### Quick-Start Example: Handling Incoming NPC Mail

```javascript
ServerEvents.loaded(event => {
  const level = event.server.overworld()
  // Register an NPC recipient reachable from the Postbox (0-tick delay, autocomplete enabled)
  ContactQuests.setNpcConfig(level, 'QuestMail', 0, true)
})

ContactEvents.mailReceived(event => {
  if (String(event.recipient) !== 'QuestMail') return
  if (event.items.size() === 0) return

  var card = event.items.get(0)
  if (String(event.getMailType(card)) !== 'postcard') return
  if (!String(event.getPostcardText(card)).includes('hello')) return

  // Take over handling and skip default task matching / leftover logic
  event.intercept()

  var reward = ContactQuests.createRedPacket(
    'QuestMail',
    'Thanks',
    Item.of('minecraft:diamond', 1)
  )
  ContactQuests.sendMail(event.player, 'QuestMail', reward, true)
})
```

* Set `autoFill` to `true` for standalone scripted NPCs so the Postbox target list can select and route to them; `autoFill: false` only hides autocomplete entries, does not act as permission control, and does not guarantee a script-only NPC enters the Postbox routing path.
* This is a minimal demo: sending another matching postcard grants the reward again, and it does not automatically complete a quest task.

### API Reference

#### 1. Event: `ContactEvents.mailReceived`

Fires on the mod's Postbox NPC handling path (not for arbitrary player-to-player mail). Normal NPC mail fires this event before default task matching and leftover handling—even if a quest delivery countdown is configured. Only mail entering the delayed KubeJS NPC branch is queued first and triggers the event when the timer expires (whether a delay actually occurs also depends on delivery toggle settings and Ender mail status). If the sender is offline when a delayed queue entry expires, the entry is removed without firing the event.

| Member | Type | Description |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | Player who sent the mail. |
| `event.recipient` | `String` | Target NPC recipient name. |
| `event.items` | `List<ItemStack>` | Mail items passed to the handler (see notes below). |
| `event.isPostcard` | `boolean` | `true` if the mail is a postcard. |
| `event.getMailType(stack)` | `String` | Returns `'postcard'`, `'red_packet'`, `'parcel'`, or `'unknown'`. |
| `event.getContainerContents(stack)` | `List<ItemStack>` | Returns items inside a parcel or red packet stack. |
| `event.getPostcardText(stack)` | `String` | Returns the text of a postcard. |
| `event.getPostcardStyle(stack)` | `String` | Returns the style ID of a postcard. |
| `event.getRedPacketBlessing(stack)` | `String` | Returns the blessing text of a red packet. |
| `event.intercept()` | `void` | Skips default task matching and leftover/NPC handling so your script takes over. |

* **`event.items` contents**: For parcels/letters, `items` is a Java `List<ItemStack>` holding the **unpacked inner items** rather than the outer parcel (`getMailType(event.items.get(0))` returning `'unknown'` is expected). For postcards/red packets, `items` contains the mail item itself. Always check `event.items.size() === 0` before calling `event.items.get(0)`.
* **`intercept()` consumption**: Calling `event.intercept()` does **not** cancel item removal from the Postbox—attachments are still consumed. Your script is responsible for returning items or giving rewards.

#### 2. Task & Reward Editing (`ContactQuests`)

* **Global** methods modify the currently loaded FTB Quests files. **Saved** methods store overrides in the current world only without changing shared quest configs.
* Targets must already exist (cannot create quests or chapters). Returns `true` if modified, or usually `false` if unchanged or not found.
* Pass `null` for nullable fields to keep existing values, and pass **all** positional arguments explicitly in JS rather than relying on Kotlin defaults.
* Pass integers for `count` and `randomBonus`: internally, task `count` is converted to `Long`, while reward `count` and `randomBonus` are converted to `Int` (decimals are truncated).

| Global Method | Saved Method (Current World) | Parameter Notes |
| --- | --- | --- |
| `editParcelTask(id, item, count, target)` | `editParcelTaskSaved(level, id, item, count, target)` | `id`: Task ID; `item: ItemStack?`, `count: Number?`, `target: String?` |
| `editRedPacketTask(id, item, count, blessing, target)` | `editRedPacketTaskSaved(level, id, item, count, blessing, target)` | `id`: Task ID; `item: ItemStack?`, `count: Number?`, `blessing/target: String?` |
| `editPostcardTask(id, style, text, target)` | `editPostcardTaskSaved(level, id, style, text, target)` | `id`: Task ID; `style/text/target: String?` |
| `editParcelReward(id, item, count, randomBonus, target)` | `editParcelRewardSaved(level, id, item, count, randomBonus, target)` | `id`: Reward ID; `item: ItemStack?`, `count/randomBonus: Number?`, `target: String?` |
| `editRedPacketReward(id, item, count, blessing, randomBonus, target)` | `editRedPacketRewardSaved(level, id, item, count, blessing, randomBonus, target)` | `id`: Reward ID; `item: ItemStack?`, `count/randomBonus: Number?`, `blessing/target: String?` |
| `editPostcardReward(id, style, text, sender)` | `editPostcardRewardSaved(level, id, style, text, sender)` | `id`: Reward ID; `style/text/sender: String?` |

#### 3. Quest Text Overrides (`ContactQuests`)

| Global Method | Saved Method (Current World) | Parameter Notes |
| --- | --- | --- |
| `editQuestTitle(id, title, locale)` | `editQuestTitleSaved(level, id, title, locale)` | `id`: Quest ID; `title: String?` |
| `editQuestSubtitle(id, subtitle, locale)` | `editQuestSubtitleSaved(level, id, subtitle, locale)` | `id`: Quest ID; `subtitle: String?` |
| `editQuestDescription(id, lines, locale)` | `editQuestDescriptionSaved(level, id, lines, locale)` | `id`: Quest ID; `lines: List<String>?` |
| — | `resetQuestTextSaved(level, id, locale)` | Clears saved title, subtitle, and description overrides for `locale` |

* `locale` is a language key (defaults to `"zh_cn"`, though passing `"en_us"` or `"zh_cn"` explicitly is recommended).
* Saved description arrays from JS may not apply immediately in memory in all cases; after making Saved text edits (such as `editQuestTitleSaved`), rejoin the world to verify display and persistence.

#### 4. Team & Quest State (`ContactQuests`)

| Method | Description |
| --- | --- |
| `getData(player)` | Returns `TeamData` for `player` (may error if the player has no team). |
| `forceQuest(team, id)` / `unforceQuest(team, id)` | Force-unlocks a quest or removes forced state for `team` (Quest ID). |
| `blockQuest(team, id)` / `unblockQuest(team, id)` | Blocks or unblocks quest availability for `team`. |
| `resetQuestState(team, id)` | Clears both forced and blocked states for `team`. |
| `addTag(team, tag)` / `removeTag(team, tag)` | Adds or removes a string tag on `team`. |
| `hasTag(team, tag)` / `getTags(team)` | Returns `boolean` or the team's tag collection. |

These state methods affect quest eligibility/dependency checks for the target team; they do not complete quests or claim rewards, and are not guaranteed to override all FTB Quests visibility conditions.

#### 5. NPC Config, Stash & Mail Sending (`ContactQuests`)

| Method | Description |
| --- | --- |
| `setNpcConfig(level, name, deliveryTime, autoFill)` | Registers or updates a per-world scripted NPC (`deliveryTime` in ticks). `autoFill` only controls Postbox address autocomplete, not permissions. |
| `updateNpcDeliveryTime(level, name, ticks)` | Updates delivery delay in ticks for a scripted NPC. |
| `updateNpcAutoFill(level, name, autoFill)` | Updates address autocomplete visibility for a scripted NPC. |
| `removeNpcConfig(level, name)` / `clearNpcConfigs(level)` | Removes one or all per-world scripted NPC configs. |
| `setTriggerCount(player, npcName, count)` | Sets the player's trigger count for an NPC. |
| `getNpcStash(player, npcName)` | Returns the player's `List<ItemStack>` stash for that NPC. |
| `setNpcStash(player, npcName, items)` | Replaces the player's NPC stash (`items: List<ItemStack>`). |
| `addToNpcStash(player, npcName, items)` | Appends items to the player's NPC stash without incrementing trigger count or sending a reply. |
| `clearNpcStash(player, npcName)` | Clears the player's stash for that NPC. |
| `sendMail(player, sender, item, isEnder)` | Sends one `ItemStack` to the **mailbox bound to `player`'s current team** via reward delivery (grouped by sender/`isEnder`, may merge or split). |
| `sendParcel(player, sender, items, isEnder)` | Sends `List<ItemStack>` to the player's current team mailbox with the same delivery, grouping, and splitting behavior. |
| `createRedPacket(sender, blessing, item)` | Creates a red packet `ItemStack` without sending it. |
| `createPostcard(sender, text, unlockTags, style, isEnder)` | Creates a postcard `ItemStack` without sending it. Right-clicking it in the main hand grants `unlockTags` (`List<String>`) to the player's current team. |

`isEnder = true` skips the delivery countdown, but still requires server processing, a valid bound team mailbox, and available space (failed deliveries retry), so it does not guarantee instant delivery.

#### 6. Event: `ContactEvents.registerReplacers`

| Method | Description |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | Registers a dynamic placeholder for postcard task matching. |
| `event.registerRedPacketTask(key, (player, team) => string)` | Registers a dynamic placeholder for red packet task matching. |
| `event.registerPostcardReward((text, player) => string)` | Processes postcard reward text before sending. |
| `event.registerRedPacketReward((text, player) => string)` | Processes red packet reward blessing text before sending. |
| `event.registerNpcReply((text, context) => string \| null)` | Processes NPC reply text (`context` has `player`, `name`, `triggerCount`, `itemStacks`). Returning `null` invalidates that candidate so another is chosen. |

Built-in task placeholders include `<player_name>`, `<team_name>`, and `<team_size>`. For built-in NPC placeholders, see [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide).

```javascript
ContactEvents.registerReplacers(event => {
  // Demo custom task placeholder: matches the player's profile name
  event.registerPostcardTask('<author>', (player, team) => {
    return String(player.getGameProfile().getName())
  })

  // Demo reward replacer: fills a custom <author> token in postcard rewards
  event.registerPostcardReward((text, player) => {
    return String(text).replace('<author>', String(player.getGameProfile().getName()))
  })
})
```

### Related Pages

* [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide)
* [Advanced Quest Logic](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#english-guide)
* [Tasks & Rewards Mechanics](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#english-guide)

---

<a id="中文指南"></a>

## 中文指南

适用于 ContactQuests `2.1.5-1.21.1`（Minecraft `1.21.1` NeoForge），KubeJS 为可选联动依赖。

### 脚本位置与对象 ID 获取

* **脚本目录**：将脚本放在 `kubejs/server_scripts/` 下（例如 `kubejs/server_scripts/contactquests.js`）。
* **全局对象与事件**：全局对象 `ContactQuests` 已自动绑定，**不需要** `Java.loadClass`。模组提供两个事件：`ContactEvents.mailReceived` 与 `ContactEvents.registerReplacers`。
* **初始化与加载时修改**：可通过 `ServerEvents.loaded` 配合 `event.server.overworld()` 注册世界级 NPC 或修改已有对象。
* **对象 ID**：在 FTB Quests 编辑器中右键你要操作的 **Task、Reward 或 Quest** 复制其 ID（操作哪个对象就传哪个对象的 ID）。建议使用十六进制字符串（例如 `"5A3B1C2D3E4F0001"`）避免 JS 大整数精度丢失（`parseId` 会先按十六进制解析，再尝试十进制）。

### 起步示例：处理发往 NPC 的邮件

```javascript
ServerEvents.loaded(event => {
  const level = event.server.overworld()
  // 注册可在邮筒选择的 NPC 收件人（0 tick 延迟，开启地址补全）
  ContactQuests.setNpcConfig(level, 'QuestMail', 0, true)
})

ContactEvents.mailReceived(event => {
  if (String(event.recipient) !== 'QuestMail') return
  if (event.items.size() === 0) return

  var card = event.items.get(0)
  if (String(event.getMailType(card)) !== 'postcard') return
  if (!String(event.getPostcardText(card)).includes('hello')) return

  // 脚本接管处理，跳过默认任务匹配与余物逻辑
  event.intercept()

  var reward = ContactQuests.createRedPacket(
    'QuestMail',
    '感谢来信',
    Item.of('minecraft:diamond', 1)
  )
  ContactQuests.sendMail(event.player, 'QuestMail', reward, true)
})
```

* 仅通过脚本注册的独立 NPC 建议将 `autoFill` 设为 `true`，确保邮筒可选择并路由到该收件人；`autoFill: false` 仅隐藏补全项，不构成权限控制，也无法保证独立脚本 NPC 进入邮筒接收路径。
* 上述代码仅作演示：重复寄出同条件明信片会重复发放奖励，不会防刷，也不会自动完成某个 Task。

### API 参考

#### 1. 事件：`ContactEvents.mailReceived`

该事件触发于本模组从 Postbox 邮筒发往 NPC 的处理路径，**并非**所有任意玩家之间的邮件。普通 NPC 入件即使配置了任务配送倒计时，也会在该路径上先触发事件，再执行默认任务匹配与余物逻辑；只有走延迟 KubeJS NPC 分支的入件才会先进入队列、并在到期时派发事件（是否实际产生延迟还会受配送开关和 Ender 邮件状态影响）。若延迟队列到期时发件玩家离线，该队列项会被移除且不触发事件。

| 属性/方法 | 类型 | 说明 |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | 发件玩家。 |
| `event.recipient` | `String` | NPC 收件名称。 |
| `event.items` | `List<ItemStack>` | 传入事件的物品列表（见下方说明）。 |
| `event.isPostcard` | `boolean` | 是否为明信片。 |
| `event.getMailType(stack)` | `String` | 返回物品类型：`'postcard'`、`'red_packet'`、`'parcel'` 或 `'unknown'`。 |
| `event.getContainerContents(stack)` | `List<ItemStack>` | 获取包裹或红包容器内的物品列表。 |
| `event.getPostcardText(stack)` | `String` | 获取明信片正文内容。 |
| `event.getPostcardStyle(stack)` | `String` | 获取明信片样式 ID。 |
| `event.getRedPacketBlessing(stack)` | `String` | 获取红包祝福语。 |
| `event.intercept()` | `void` | 标记为脚本接管，跳过默认任务匹配与余物/NPC 处理逻辑。 |

* **`event.items` 的内容差异**：`event.items` 为 Java `List<ItemStack>`。对于包裹/信件（Parcel/Letter），`items` 是**解包后的内部物品列表**，而不是外层包裹本身（因此对普通内部物品调用 `getMailType(event.items.get(0))` 返回 `'unknown'` 属于正常现象）。对于明信片/红包，列表中包含该邮件物品本身。调用 `event.items.get(0)` 前请先检查 `event.items.size() === 0`。
* **`intercept()` 的物品消耗**：`event.intercept()` 不会免费退回邮筒里的物品——发件附件仍会从邮筒消耗/移除，需由脚本负责发放回报或返还物品。

#### 2. 任务与奖励修改（`ContactQuests`）

* **Global（无 `Saved` 后缀）**方法修改当前加载的 FTB 任务文件；**Saved** 方法仅写入当前世界的 overrides，不会改动共享任务配置。
* 只能修改已存在的 Task 或 Reward，不能创建 Quest 或 Chapter。发生修改返回 `true`，无变化或找不到目标通常返回 `false`。
* 可空字段可传 `null` 保留原值；JS 跨 Java 调用请**显式传入所有位置参数**，不要依赖 Kotlin 默认参数。
* `count` 与 `randomBonus` 建议传入整数：内部会将任务 `count` 转为 `Long`，将奖励 `count` 与 `randomBonus` 转为 `Int`，传入小数会被截断。

| Global 方法 | Saved 方法（仅当前世界） | 参数说明 |
| --- | --- | --- |
| `editParcelTask(id, item, count, target)` | `editParcelTaskSaved(level, id, item, count, target)` | `id` 为 Task ID；`item: ItemStack?`、`count: Number?`、`target: String?` |
| `editRedPacketTask(id, item, count, blessing, target)` | `editRedPacketTaskSaved(level, id, item, count, blessing, target)` | `id` 为 Task ID；`item: ItemStack?`、`count: Number?`、`blessing/target: String?` |
| `editPostcardTask(id, style, text, target)` | `editPostcardTaskSaved(level, id, style, text, target)` | `id` 为 Task ID；`style/text/target: String?` |
| `editParcelReward(id, item, count, randomBonus, target)` | `editParcelRewardSaved(level, id, item, count, randomBonus, target)` | `id` 为 Reward ID；`item: ItemStack?`、`count/randomBonus: Number?`、`target: String?` |
| `editRedPacketReward(id, item, count, blessing, randomBonus, target)` | `editRedPacketRewardSaved(level, id, item, count, blessing, randomBonus, target)` | `id` 为 Reward ID；`item: ItemStack?`、`count/randomBonus: Number?`、`blessing/target: String?` |
| `editPostcardReward(id, style, text, sender)` | `editPostcardRewardSaved(level, id, style, text, sender)` | `id` 为 Reward ID；`style/text/sender: String?` |

#### 3. 任务文本覆盖（`ContactQuests`）

| Global 方法 | Saved 方法（仅当前世界） | 参数说明 |
| --- | --- | --- |
| `editQuestTitle(id, title, locale)` | `editQuestTitleSaved(level, id, title, locale)` | `id` 为 Quest ID；`title: String?` |
| `editQuestSubtitle(id, subtitle, locale)` | `editQuestSubtitleSaved(level, id, subtitle, locale)` | `id` 为 Quest ID；`subtitle: String?` |
| `editQuestDescription(id, lines, locale)` | `editQuestDescriptionSaved(level, id, lines, locale)` | `id` 为 Quest ID；`lines: List<String>?` |
| — | `resetQuestTextSaved(level, id, locale)` | 清除指定 `locale` 下该任务的 Saved 标题/副标题/描述覆盖 |

* `locale` 为语言键（内部默认值为 `"zh_cn"`，建议脚本中明确传入 `"en_us"` 或 `"zh_cn"`）。
* 公开版中 `editQuestDescriptionSaved` 对任意 JS 数组的即时内存刷新存在差异，不能保证每次立即生效；使用 Saved 文本修改（例如 `editQuestTitleSaved`）后建议重进世界核对显示与持久化效果。

#### 4. 队伍与任务状态（`ContactQuests`）

| 方法 | 说明 |
| --- | --- |
| `getData(player)` | 获取玩家所属队伍的 `TeamData`（玩家没有队伍时可能报错）。 |
| `forceQuest(team, id)` / `unforceQuest(team, id)` | 为指定队伍强制解锁任务或取消强制解锁（`id` 为 Quest ID）。 |
| `blockQuest(team, id)` / `unblockQuest(team, id)` | 为指定队伍锁定任务或取消锁定。 |
| `resetQuestState(team, id)` | 重置该队伍下此任务的强制解锁与锁定状态。 |
| `addTag(team, tag)` / `removeTag(team, tag)` | 为队伍添加或移除标签。 |
| `hasTag(team, tag)` / `getTags(team)` | 判断队伍是否拥有标签（返回 `boolean`）或获取全部标签。 |

上述状态方法仅作用于指定队伍的任务可开始/前置判断，不会完成任务或领取奖励，也不保证覆盖所有 FTB Quests 可见性条件。

#### 5. NPC 配置、暂存与邮件发送（`ContactQuests`）

| 方法 | 说明 |
| --- | --- |
| `setNpcConfig(level, name, deliveryTime, autoFill)` | 注册或更新当前世界的脚本 NPC（`deliveryTime` 单位为 tick）。`autoFill` 仅控制邮筒地址补全。 |
| `updateNpcDeliveryTime(level, name, ticks)` | 更新指定脚本 NPC 的派送延迟（tick）。 |
| `updateNpcAutoFill(level, name, autoFill)` | 更新指定脚本 NPC 的地址补全开关。 |
| `removeNpcConfig(level, name)` / `clearNpcConfigs(level)` | 移除单个或清空当前世界的脚本 NPC 配置。 |
| `setTriggerCount(player, npcName, count)` | 设置玩家在指定 NPC 处的触发计数。 |
| `getNpcStash(player, npcName)` | 获取玩家在该 NPC 处的暂存物品列表（`List<ItemStack>`）。 |
| `setNpcStash(player, npcName, items)` | 覆盖设置玩家在该 NPC 处的暂存物品（`items: List<ItemStack>`）。 |
| `addToNpcStash(player, npcName, items)` | 向暂存追加物品，不会增加触发计数，也不会触发 NPC 回信。 |
| `clearNpcStash(player, npcName)` | 清空玩家在该 NPC 处的暂存物品。 |
| `sendMail(player, sender, item, isEnder)` | 通过奖励配送向 **`player` 当前队伍绑定的 Mailbox** 发送单个物品（按发件人与 `isEnder` 分组，可能合包或拆包）。 |
| `sendParcel(player, sender, items, isEnder)` | 向玩家当前队伍绑定的 Mailbox 发送多个物品（`List<ItemStack>`），遵循相同的分组与合包/拆包机制。 |
| `createRedPacket(sender, blessing, item)` | 创建红包 `ItemStack`，不会自动发送。 |
| `createPostcard(sender, text, unlockTags, style, isEnder)` | 创建明信片 `ItemStack`，不会自动发送；玩家主手右键使用后会将 `unlockTags`（`List<String>`）添加到当前队伍。 |

`isEnder = true` 会跳过派送倒计时，但仍需服务器处理、有效的队伍绑定邮箱以及可用空间，配送失败时会重试，因此不保证瞬间到账。

#### 6. 事件：`ContactEvents.registerReplacers`

| 方法 | 说明 |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | 注册明信片任务匹配使用的动态占位符。 |
| `event.registerRedPacketTask(key, (player, team) => string)` | 注册红包任务匹配使用的动态占位符。 |
| `event.registerPostcardReward((text, player) => string)` | 在发送前处理明信片奖励文本。 |
| `event.registerRedPacketReward((text, player) => string)` | 在发送前处理红包奖励祝福语文本。 |
| `event.registerNpcReply((text, context) => string \| null)` | 处理 NPC 回信文本（`context` 包含 `player`、`name`、`triggerCount`、`itemStacks`）。返回 `null` 表示该候选文本无效并改选其他候选。 |

默认内置任务占位符包括 `<player_name>`、`<team_name>`、`<team_size>`；NPC 内置占位符见 [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)。

```javascript
ContactEvents.registerReplacers(event => {
  // 演示自定义任务占位符：匹配玩家资料名
  event.registerPostcardTask('<author>', (player, team) => {
    return String(player.getGameProfile().getName())
  })

  // 演示奖励替换器：替换明信片奖励文本中的自定义 <author> 标记
  event.registerPostcardReward((text, player) => {
    return String(text).replace('<author>', String(player.getGameProfile().getName()))
  })
})
```

### 相关页面

* [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)
* [进阶任务逻辑](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#中文指南)
* [任务与奖励机制详解](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#中文指南)
