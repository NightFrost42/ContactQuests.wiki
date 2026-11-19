# KubeJS Integration

[English Guide](#english-guide) | [中文指南](#中文指南)

---

<a id="english-guide"></a>

## English Guide

Applies to ContactQuests `2.1.6-1.21.1` (Minecraft `1.21.1` NeoForge). KubeJS integration is optional—the mod runs standalone without KubeJS installed.

### Script Setup & Object IDs

* **Script location**: Place scripts in `kubejs/server_scripts/` (for example, `kubejs/server_scripts/contactquests.js`).
* **Global object & events**: `ContactQuests` is bound globally—do **not** use `Java.loadClass`. Five server events live on `ContactEvents`: `mailReceived`, `registerReplacers`, `tagUnlocked`, `mutexChanged`, and `scriptBlockChanged`.
* **Startup / world setup**: Use `ServerEvents.loaded` with `event.server.overworld()` when registering scripted NPCs or building persistent quest graphs.
* **Object IDs**: Pass IDs as **full 16-char hexadecimal strings** (`String(obj.codeString)`, e.g., `"60A3B1C2D3E40001"`) to avoid JS double-precision loss (`parseId` tries hex first, then decimal). Persistent graph creation functions also accept lowercase **stable string keys** (e.g., `"pack:chapter/intro"`) so repeated calls are idempotent and return the same FTB object ID.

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

### API Reference

#### 1. Event: `ContactEvents.mailReceived`

Fires on the mod's Postbox NPC handling path (not for arbitrary player-to-player mail). Normal NPC mail fires this event before default task matching and leftover handling—even if a quest delivery countdown is configured. Mail entering the delayed KubeJS NPC branch is queued first and fires the event when the timer expires (if the sender is offline at expiry, the queue entry is removed without firing).

| Member | Type | Description |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | Player who sent the mail. |
| `event.recipient` | `String` | Target NPC recipient name. |
| `event.items` | `List<ItemStack>` | Unpacked items for parcels, or the mail item itself for postcards/red packets. Check `size() === 0` first. |
| `event.isPostcard` | `boolean` | `true` if the mail is a postcard. |
| `event.getMailType(stack)` | `String` | Returns `'postcard'`, `'red_packet'`, `'parcel'`, or `'unknown'`. |
| `event.getContainerContents(stack)` | `List<ItemStack>` | Returns items inside a parcel or red packet stack. |
| `event.getPostcardText(stack)` | `String` | Returns the text of a postcard. |
| `event.getPostcardStyle(stack)` | `String` | Returns the style ID of a postcard. |
| `event.getRedPacketBlessing(stack)` | `String` | Returns the blessing text of a red packet. |
| `event.intercept()` | `void` | Consumes attachments and skips default task matching / leftover handling so your script takes over. |

#### 2. Persistent Quest Graph CRUD (`ContactQuests`)

Create, query, update, move, and delete real persistent FTB Quests objects on the server thread (saved immediately to disk and synced to online clients). Creation methods take a lowercase **stable key** (`[a-z0-9][a-z0-9_./:-]{0,127}`): if an object with that key's derived ID already exists, `createChapter` / `createQuest` returns it idempotently without overwriting edits. Invalid or cyclic updates reject atomically.

| Category | Methods & Parameters | Notes |
| --- | --- | --- |
| **Create / Publish** | `createChapter(level, key, titleOrOptions)`<br>`createQuest(level, chapterId, key, titleOrOptions)`<br>`publishQuest(level, chapterId, key, options, tasks, rewards)` | `publishQuest` atomically creates a quest together with child `tasks` & `rewards` arrays (`[{type, data}]`, including inline `table_data` for table/choice rewards). |
| **Query & List** | `getChapter(level, id)` / `listChapters(level)`<br>`getQuest(level, id)` / `listQuests(level, chapterId)`<br>`getTask(level, id)` / `listTasks(level, questId)`<br>`getReward(level, id)` / `listRewards(level, questId)` | Accepts full hex string IDs (`String(obj.codeString)`). Returns `null` if not found. |
| **Update & Move** | `updateChapter(level, id, options)`<br>`updateQuest(level, id, options)`<br>`moveQuest(level, id, targetChapterId)` | Updates omitted fields keep their existing values; empty arrays (`[]`) explicitly clear lists like `tags` or `requiredTags`. Rejects dependency cycles atomically. |
| **Add / Edit / Delete Children** | `addTask(level, questId, key, type, data)` / `updateTask(level, id, nbt)` / `deleteTask(level, id)`<br>`addReward(level, questId, key, type, data)` / `updateReward(level, id, nbt)` / `deleteReward(level, id)`<br>`deleteQuest(level, id)` / `deleteChapter(level, id)` | Deleting a quest/chapter cleans up dangling dependency/mutex references. `updateTask`/`updateReward` also clear conflicting per-world SavedData overrides on the changed fields. |

**Supported Chapter/Quest Option Keys** include:
- **Chapter**: `title`, `subtitle` (array of strings), `locale`, `icon`, `tags`, `customId`, `x`/`order`, `progressionMode` (`"LINEAR"`/`"FLEXIBLE"`), `consumeItems`, `defaultQuestShape`, `defaultQuestSize`, `defaultMinWidth`, `defaultPreset`, `autofocusId`, `disableToast`, `alwaysInvisible`, `defaultHideDependencyLines`, `hideQuestDetailsUntilStartable`, `hideQuestUntilDepsComplete`, `hideQuestUntilDepsVisible`, `hideTextUntilComplete`, `defaultRepeatable`, `requireSequentialTasks`.
- **Quest**: `title`, `subtitle` (string), `description` (string array), `locale`, `icon`, `tags`, `customId`, `x`, `y`, `shape`, `size`, `iconScale`, `preset`, `guidePage`, `progressionMode`, `requiredTags`, `tagMode` (`"ALL"`/`"ANY"`), `hideWithoutTags`, `mutex`, `mutexMode` (`"ANY"`/`"ALL"`/`"NUMBER"`), `mutexCount`, `hideIfLocked`, `dependencies`, `dependencyRequirement`, `dependencyControlPoints`, and native display/repeat flags (`hideUntilDepsVisible`, `hideUntilDepsComplete`, `hideDetailsUntilStartable`, `hideTextUntilComplete`, `hideDependencyLines`, `hideDependentLines`, `hideLockIcon`, `disableRecipeMod`, `canRepeat`, `repeatCooldown`, `requireSequentialTasks`, `optional`, `invisible`, `invisibleUntilTasks`, `minWidth`, `minRequiredDependencies`, `maxCompletableDependents`, `ignoreRewardBlocking`, `disableToast`).

```javascript
// Atomic quest publishing example with Postcard Choice reward and inline Reward Table
ServerEvents.loaded(event => {
  const level = event.server.overworld()
  const chapter = ContactQuests.createChapter(level, 'pack:chapters/letters', {
    title: 'Letters & Parcels',
    locale: 'en_us'
  })
  const quest = ContactQuests.publishQuest(
    level,
    String(chapter.codeString),
    'pack:quests/supply_choice',
    {
      title: 'Supply Run',
      description: ['Mail copper ingots to the Quartermaster, then pick your reward by postcard.'],
      x: 2, y: 1,
      requiredTags: ['unlocked_post'],
      tagMode: 'ANY'
    },
    [
      { type: 'contactquests:parcel_task', data: { item: 'minecraft:copper_ingot', count: 4, TargetAddressee: 'Quartermaster' } }
    ],
    [
      {
        type: 'contactquests:parcel_choice',
        data: {
          target_addressee: 'Quartermaster',
          hide_contents: true,
          template_group: 'en_us',
          option_labels: ['Mining Pack', 'Builder Pack'],
          table_data: {
            rewards: [
              { type: 'ftbquests:item', item: 'minecraft:iron_pickaxe', count: 1, weight: 1 },
              { type: 'contactquests:parcel', item: 'minecraft:oak_planks', count: 32, weight: 1 }
            ]
          }
        }
      }
    ]
  )
})
```

#### 3. Quest State Events (`ContactEvents.tagUnlocked`, `mutexChanged`, `scriptBlockChanged`)

Server events fired whenever team tags, quest mutex lock states, or script blocks transition for a team (`QuestStateEventJS`):

| Property | Type | Description |
| --- | --- | --- |
| `event.kind` | `String` | `"tagUnlocked"`, `"mutexChanged"`, or `"scriptBlockChanged"`. |
| `event.questId` | `String` | Full 16-char hex Quest ID (for `mutexChanged` / `scriptBlockChanged`). |
| `event.tag` | `String` | Tag string (for `tagUnlocked`). |
| `event.teamId` | `String` | FTB Team UUID string. |
| `event.playerId` / `event.player` | `String?` / `ServerPlayer?` | Acting player if triggered by a player/tool action (nullable for headless mutations). |
| `event.members` | `List<String>` | Online/member UUID strings. |
| `event.before` / `event.after` | State snapshot | Exposes `.mutex` and `.scriptBlocked` booleans (plus tag snapshot). |
| `event.cause` | `String` | Source cause (e.g., `"physical_item"`, `"tag_grant"`, `"npc_tool"`, `"script_block"`, `"native_complete"`). |
| `event.sequence` | `String` | Monotonic sequence number string. |

```javascript
ContactEvents.tagUnlocked(event => {
  console.log('[ContactQuests] Team ' + event.teamId + ' unlocked tag ' + event.tag + ' via ' + event.cause)
})

ContactEvents.mutexChanged(event => {
  if (!event.before.mutex && event.after.mutex) {
    console.log('[ContactQuests] Quest ' + event.questId + ' became mutex-locked for team ' + event.teamId)
  }
})
```

#### 4. Existing Task, Reward & Text Overrides (`ContactQuests`)

- **Global** methods edit currently loaded FTB quest files; **Saved** methods store per-world overrides without modifying shared configs. Pass explicit positional arguments (use `null` to retain existing values).

| Category | Global Methods | Saved Methods (Current World) | Notes |
| --- | --- | --- | --- |
| **Tasks** | `editParcelTask(id, item, count, target)`<br>`editRedPacketTask(id, item, count, blessing, target)`<br>`editPostcardTask(id, style, text, target)` | `editParcelTaskSaved(level, id, item, count, target)`<br>`editRedPacketTaskSaved(level, id, item, count, blessing, target)`<br>`editPostcardTaskSaved(level, id, style, text, target)` | `count` converted to `Long`. |
| **Rewards** | `editParcelReward(id, item, count, randomBonus, target)`<br>`editRedPacketReward(id, item, count, blessing, randomBonus, target)`<br>`editPostcardReward(id, style, text, sender)` | `editParcelRewardSaved(level, id, item, count, randomBonus, target)`<br>`editRedPacketRewardSaved(level, id, item, count, blessing, randomBonus, target)`<br>`editPostcardRewardSaved(level, id, style, text, sender)` | `count` & `randomBonus` converted to `Int`. |
| **Text** | `editQuestTitle(id, title, locale)`<br>`editQuestSubtitle(id, subtitle, locale)`<br>`editQuestDescription(id, lines, locale)` | `editQuestTitleSaved(level, id, title, locale)`<br>`editQuestSubtitleSaved(level, id, subtitle, locale)`<br>`editQuestDescriptionSaved(level, id, lines, locale)`<br>`resetQuestTextSaved(level, id, locale)` | Explicitly pass `"en_us"` or `"zh_cn"` as `locale`. |

#### 5. Team, Quest State, NPC Config, Stash & Mail (`ContactQuests`)

| Method | Description |
| --- | --- |
| `getData(player)` / `openQuest(player, questId)` | Gets `TeamData` for `player`, or sends packet to open Quest UI at `questId`. |
| `forceQuest(team, id)` / `unforceQuest(team, id)` | Force-unlocks or unforces a quest for `team` (bypasses tag/mutex/dep locks while forced). |
| `blockQuest(team, id)` / `unblockQuest(team, id)` / `resetQuestState(team, id)` | Blocks, unblocks, or clears both forced & blocked states for `team`. |
| `addTag(team, tag)` / `removeTag(team, tag)` / `hasTag(team, tag)` / `getTags(team)` | Adds, removes, checks, or lists team unlock tags. |
| `setNpcConfig(level, name, deliveryTime, autoFill)` / `updateNpcDeliveryTime(level, name, ticks)` / `updateNpcAutoFill(level, name, autoFill)` / `removeNpcConfig(level, name)` / `clearNpcConfigs(level)` | Registers/updates/clears per-world scripted NPC recipients and delivery delays. |
| `setTriggerCount(player, npcName, count)` / `getNpcStash(player, npcName)` / `setNpcStash(player, npcName, items)` / `addToNpcStash(player, npcName, items)` / `clearNpcStash(player, npcName)` | Reads or manipulates player NPC error counters and stashed items. |
| `sendMail(player, sender, item, isEnder)` / `sendParcel(player, sender, items, isEnder)` | Sends mail to `player`'s team Mailbox (`isEnder = true` skips countdown). |
| `createRedPacket(sender, blessing, item)` / `createPostcard(sender, text, unlockTags, style, isEnder)` | Constructs mail `ItemStack` objects without sending immediately. |

#### 6. Event: `ContactEvents.registerReplacers`

| Method | Description |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | Registers a dynamic placeholder for postcard task matching. |
| `event.registerRedPacketTask(key, (player, team) => string)` | Registers a dynamic placeholder for red packet task matching. |
| `event.registerPostcardReward((text, player) => string)` | Processes postcard reward text before sending. |
| `event.registerRedPacketReward((text, player) => string)` | Processes red packet reward blessing text before sending. |
| `event.registerNpcReply((text, context) => string \| null)` | Processes NPC reply text (`context` has `player`, `name`, `triggerCount`, `itemStacks`). Returning `null` invalidates that candidate. |

```javascript
ContactEvents.registerReplacers(event => {
  event.registerPostcardTask('<author>', (player, team) => String(player.getGameProfile().getName()))
  event.registerPostcardReward((text, player) => String(text).replace('<author>', String(player.getGameProfile().getName())))
})
```

### Related Pages

* [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide)
* [Advanced Quest Logic](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#english-guide)
* [Tasks & Rewards Mechanics](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#english-guide)

---

<a id="中文指南"></a>

## 中文指南

适用于 ContactQuests `2.1.6-1.21.1`（Minecraft `1.21.1` NeoForge）。KubeJS 为可选联动依赖，未安装 KubeJS 时模组仍可完整独立运行。

### 脚本位置与对象 ID 获取

* **脚本目录**：将脚本放在 `kubejs/server_scripts/` 下（例如 `kubejs/server_scripts/contactquests.js`）。
* **全局对象与事件**：全局对象 `ContactQuests` 已自动绑定，**不需要** `Java.loadClass`。`ContactEvents` 提供五个服务端事件：`mailReceived`、`registerReplacers`、`tagUnlocked`、`mutexChanged` 与 `scriptBlockChanged`。
* **加载时机**：可通过 `ServerEvents.loaded` 配合 `event.server.overworld()` 注册世界级 NPC、创建持久化任务图谱或应用覆盖。
* **对象 ID**：请使用完整 16 位十六进制字符串（`String(obj.codeString)`，例如 `"60A3B1C2D3E40001"`）避免 JS 大整数精度丢失（`parseId` 先按十六进制解析，再尝试十进制）。图谱创建方法接受小写**稳定字符串键名**（如 `"pack:chapter/intro"`），重复调用同一键名具备幂等性。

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

### API 参考

#### 1. 事件：`ContactEvents.mailReceived`

该事件触发于本模组从邮筒发往 NPC 的处理路径（并非所有任意玩家之间的邮件）。延迟队列中的 KubeJS NPC 若到期时发件玩家离线，会清理队列项而不触发事件。

| 属性/方法 | 类型 | 说明 |
| --- | --- | --- |
| `event.player` | `ServerPlayer` | 发件玩家。 |
| `event.recipient` | `String` | NPC 收件名称。 |
| `event.items` | `List<ItemStack>` | 包裹类为解包后的内部物品列表，明信片/红包为邮件物品本身。访问 `get(0)` 前请先检查 `size() === 0`。 |
| `event.isPostcard` | `boolean` | 是否为明信片。 |
| `event.getMailType(stack)` | `String` | 返回 `'postcard'`、`'red_packet'`、`'parcel'` 或 `'unknown'`。 |
| `event.getContainerContents(stack)` | `List<ItemStack>` | 获取包裹或红包容器内的物品列表。 |
| `event.getPostcardText(stack)` | `String` | 获取明信片正文内容。 |
| `event.getPostcardStyle(stack)` | `String` | 获取明信片样式 ID。 |
| `event.getRedPacketBlessing(stack)` | `String` | 获取红包祝福语。 |
| `event.intercept()` | `void` | 标记脚本接管并消耗附件，跳过默认任务匹配与余物/NPC 处理。 |

#### 2. 持久化任务图谱 CRUD API（`ContactQuests`）

可在服务端主线程直接持久化创建、查询、更新、移动并删除真实 FTB Quests 章节、任务、子任务与奖励（写盘并同步至在线客户端）。创建函数接收稳定小写键名（`[a-z0-9][a-z0-9_./:-]{0,127}`）；同一键名重复调用 `createChapter` / `createQuest` 会幂等返回原对象，不会覆盖已有修改；非法数量或依赖环会被原子拒绝。

| 类别 | 方法签名 | 说明 |
| --- | --- | --- |
| **创建与原子发布** | `createChapter(level, key, titleOrOptions)`<br>`createQuest(level, chapterId, key, titleOrOptions)`<br>`publishQuest(level, chapterId, key, options, tasks, rewards)` | `publishQuest` 原子构建整条任务，同时写入 `tasks` 与 `rewards` 数组（`[{type, data}]`，支持内联 `table_data` 奖励表）。 |
| **查询与枚举** | `getChapter(level, id)` / `listChapters(level)`<br>`getQuest(level, id)` / `listQuests(level, chapterId)`<br>`getTask(level, id)` / `listTasks(level, questId)`<br>`getReward(level, id)` / `listRewards(level, questId)` | 传入 `String(obj.codeString)` 十六进制 ID，找不到返回 `null`。 |
| **更新与迁移** | `updateChapter(level, id, options)`<br>`updateQuest(level, id, options)`<br>`moveQuest(level, id, targetChapterId)` | 省略的字段保留原值；传入空数组 `[]` 会清空对应列表（如 `tags`）。依赖环或越界数值会原子拒绝。 |
| **子项与删除** | `addTask(level, questId, key, type, data)` / `updateTask(level, id, nbt)` / `deleteTask(level, id)`<br>`addReward(level, questId, key, type, data)` / `updateReward(level, id, nbt)` / `deleteReward(level, id)`<br>`deleteQuest(level, id)` / `deleteChapter(level, id)` | 删除任务或章节时会自动清理悬空前置与互斥引用；更新任务/奖励时同步清除冲突的按存档 SavedData 覆盖。 |

```javascript
// 使用 publishQuest 原子创建包含“明信片选择奖励 + 隐藏奖励内容”的任务示例
ServerEvents.loaded(event => {
  const level = event.server.overworld()
  const chapter = ContactQuests.createChapter(level, 'pack:chapters/letters', {
    title: '鸿雁传书',
    locale: 'zh_cn'
  })
  const quest = ContactQuests.publishQuest(
    level,
    String(chapter.codeString),
    'pack:quests/supply_choice',
    {
      title: '物资筹措',
      description: ['请向后勤官寄送 4 个铜锭，随后可自选一项谢礼。'],
      x: 2, y: 1,
      requiredTags: ['unlocked_post'],
      tagMode: 'ANY'
    },
    [
      { type: 'contactquests:parcel_task', data: { item: 'minecraft:copper_ingot', count: 4, TargetAddressee: '后勤官' } }
    ],
    [
      {
        type: 'contactquests:parcel_choice',
        data: {
          target_addressee: '后勤官',
          hide_contents: true,
          template_group: 'default',
          option_labels: ['采矿补给箱', '建筑木料组'],
          table_data: {
            rewards: [
              { type: 'ftbquests:item', item: 'minecraft:iron_pickaxe', count: 1, weight: 1 },
              { type: 'contactquests:parcel', item: 'minecraft:oak_planks', count: 32, weight: 1 }
            ]
          }
        }
      }
    ]
  )
})
```

#### 3. 状态变更事件（`ContactEvents.tagUnlocked`、`mutexChanged`、`scriptBlockChanged`）

当队伍标签解锁、任务互斥状态变化或脚本阻塞切换时，服务端会触发对应事件（`QuestStateEventJS`）：

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `event.kind` | `String` | `"tagUnlocked"`、`"mutexChanged"` 或 `"scriptBlockChanged"`。 |
| `event.questId` | `String` | 完整 16 位十六进制 Quest ID。 |
| `event.tag` | `String` | 解锁或移除的标签字符串（`tagUnlocked`）。 |
| `event.teamId` | `String` | FTB Teams 队伍 UUID 字符串。 |
| `event.playerId` / `event.player` | `String?` / `ServerPlayer?` | 触发操作的玩家（无头后台变更时可为 `null`）。 |
| `event.members` | `List<String>` | 队伍成员 UUID 字符串列表。 |
| `event.before` / `event.after` | 状态快照 | 提供 `.mutex`、`.scriptBlocked` 布尔状态等变更前后快照。 |
| `event.cause` | `String` | 触发来源（如 `"physical_item"`、`"tag_grant"`、`"npc_tool"`、`"script_block"`、`"native_complete"`）。 |
| `event.sequence` | `String` | 单调递增序列号字符串。 |

```javascript
ContactEvents.tagUnlocked(event => {
  console.log('[ContactQuests] 队伍 ' + event.teamId + ' 解锁标签 ' + event.tag + '（来源：' + event.cause + '）')
})

ContactEvents.mutexChanged(event => {
  if (!event.before.mutex && event.after.mutex) {
    console.log('[ContactQuests] 任务 ' + event.questId + ' 已因互斥条件锁定')
  }
})
```

#### 4. 任务/奖励编辑与文本覆盖（`ContactQuests`）

* **Global（无 `Saved` 后缀）**修改当前加载的 FTB 任务文件；**Saved** 仅写入当前世界的 overrides 而不修改共享任务配置。调用时请显式传入所有位置参数（`null` 表示保留原值）。

| 分类 | Global 方法 | Saved 方法（仅当前世界） | 说明 |
| --- | --- | --- | --- |
| **任务编辑** | `editParcelTask(id, item, count, target)`<br>`editRedPacketTask(id, item, count, blessing, target)`<br>`editPostcardTask(id, style, text, target)` | `editParcelTaskSaved(level, id, item, count, target)`<br>`editRedPacketTaskSaved(level, id, item, count, blessing, target)`<br>`editPostcardTaskSaved(level, id, style, text, target)` | `count` 转为 `Long`。 |
| **奖励编辑** | `editParcelReward(id, item, count, randomBonus, target)`<br>`editRedPacketReward(id, item, count, blessing, randomBonus, target)`<br>`editPostcardReward(id, style, text, sender)` | `editParcelRewardSaved(level, id, item, count, randomBonus, target)`<br>`editRedPacketRewardSaved(level, id, item, count, blessing, randomBonus, target)`<br>`editPostcardRewardSaved(level, id, style, text, sender)` | `count` 与 `randomBonus` 转为 `Int`。 |
| **文案覆盖** | `editQuestTitle(id, title, locale)`<br>`editQuestSubtitle(id, subtitle, locale)`<br>`editQuestDescription(id, lines, locale)` | `editQuestTitleSaved(level, id, title, locale)`<br>`editQuestSubtitleSaved(level, id, subtitle, locale)`<br>`editQuestDescriptionSaved(level, id, lines, locale)`<br>`resetQuestTextSaved(level, id, locale)` | 建议显式传入 `"zh_cn"` 或 `"en_us"`。 |

#### 5. 队伍状态、NPC 配置、暂存与邮件发送（`ContactQuests`）

| 方法 | 说明 |
| --- | --- |
| `getData(player)` / `openQuest(player, questId)` | 获取玩家所属 `TeamData`，或通知客户端打开指定任务界面。 |
| `forceQuest(team, id)` / `unforceQuest(team, id)` | 为队伍强制解锁或取消强制解锁任务。 |
| `blockQuest(team, id)` / `unblockQuest(team, id)` / `resetQuestState(team, id)` | 为队伍脚本锁定、解锁或清除状态限制。 |
| `addTag(team, tag)` / `removeTag(team, tag)` / `hasTag(team, tag)` / `getTags(team)` | 增删查队伍解锁标签。 |
| `setNpcConfig(level, name, deliveryTime, autoFill)` / `updateNpcDeliveryTime` / `updateNpcAutoFill` / `removeNpcConfig` / `clearNpcConfigs` | 注册、修改或移除世界级脚本 NPC 的配送延迟与地址补全。 |
| `setTriggerCount(player, npcName, count)` / `getNpcStash` / `setNpcStash` / `addToNpcStash` / `clearNpcStash` | 读写玩家在指定 NPC 处的触发次数与暂存物品。 |
| `sendMail(player, sender, item, isEnder)` / `sendParcel(player, sender, items, isEnder)` | 通过奖励配送投递至当前队伍绑定的邮箱。 |
| `createRedPacket(sender, blessing, item)` / `createPostcard(sender, text, unlockTags, style, isEnder)` | 构造红包或带标签明信片 `ItemStack`。 |

#### 6. 事件：`ContactEvents.registerReplacers`

| 方法 | 说明 |
| --- | --- |
| `event.registerPostcardTask(key, (player, team) => string)` | 注册明信片任务匹配动态占位符。 |
| `event.registerRedPacketTask(key, (player, team) => string)` | 注册红包任务匹配动态占位符。 |
| `event.registerPostcardReward((text, player) => string)` | 发送前替换明信片奖励文本。 |
| `event.registerRedPacketReward((text, player) => string)` | 发送前替换红包奖励祝福语。 |
| `event.registerNpcReply((text, context) => string \| null)` | 处理 NPC 回信文本（返回 `null` 表示舍弃该候选并重选）。 |

```javascript
ContactEvents.registerReplacers(event => {
  event.registerPostcardTask('<author>', (player, team) => String(player.getGameProfile().getName()))
  event.registerPostcardReward((text, player) => String(text).replace('<author>', String(player.getGameProfile().getName())))
})
```

### 相关页面

* [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)
* [进阶任务逻辑](https://github.com/NightFrost42/ContactQuests/wiki/Advanced-Quest-Logic---%E8%BF%9B%E9%98%B6%E4%BB%BB%E5%8A%A1%E9%80%BB%E8%BE%91#中文指南)
* [任务与奖励机制详解](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#中文指南)
