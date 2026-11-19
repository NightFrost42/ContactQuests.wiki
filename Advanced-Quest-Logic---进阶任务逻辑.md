# Advanced Quest Logic

[English](#english-guide) · [中文](#中文指南)

---

<a id="english-guide"></a>

## English Guide

In ContactQuests (**2.1.6-1.21.1**, Minecraft 1.21.1 NeoForge), quest logic settings in the FTB Quests editor sidebar control **whether a quest can be started** and **whether it is hidden**, based on team tags or the completion state of conflicting quests.

> **Enforcement in Flexible chapters:** Explicit ContactQuests tag requirements, mutex locks, and script blocks are enforced even when a chapter uses FTB Quests `FLEXIBLE` progression mode (unless forced unlocked via `forceQuest`).

### Required Tags (Clue Quests)

#### Configuration Steps

1. On a Postcard or Parcel reward, add tag IDs to `unlock_tags`. The tags are saved onto the postcard itself or the parcel's inner reward item.
2. Players must claim the mail and **right-click the tagged item in their main hand** to grant the tag to their current team. Receiving mail, keeping it in inventory, or opening the outer parcel does not automatically trigger the unlock.
3. On the target quest, open **`ContactQuests Tag Settings`** in the editor sidebar and configure `required_tags`, `mode`, and `hide_without_tags`.

#### Settings (`ContactQuests Tag Settings`)

| Option | Default | Behavior |
| --- | --- | --- |
| `required_tags` | Empty | List of string tag IDs required by this quest. Empty means no extra tag restriction. |
| `mode` | `ALL` | `ALL`: The current team must hold **all** listed tags to unlock. `ANY`: The current team unlocks the quest as soon as it holds **at least one** listed tag (fixed in `2.1.6-1.21.1`). |
| `hide_without_tags` | `false` | `true` hides the quest while tag requirements are unmet; `false` keeps it visible (showing missing clues tooltip) and blocks starting. |

Tags are stored in FTB Quests' quest data for the current team alongside FTB Teams, so they are shared within the current team and do not cross teams. Admin commands and KubeJS (`ContactQuests.addTag` / `removeTag`) can manage team tags, and FTB Quests' own prerequisites and mutex rules must still be satisfied.

#### Example: "The Secret Letter"

1. Add a **Postcard reward** to a prerequisite quest and put `read_secret_letter` in `unlock_tags`.
2. On the target quest, add `read_secret_letter` to `required_tags`, set `mode` to `ALL`, and set `hide_without_tags` to `true`.
3. **Result:** Claiming the letter into the mailbox alone does not unlock the quest. After a player **right-clicks the postcard in their main hand**, the current team receives `read_secret_letter`; once the team tag and any other quest prerequisites are both satisfied, the target quest becomes visible and startable.

### Mutex / Branching Quests

#### Configuration Steps

1. Open **`Mutual Exclusion/Branching`** in the quest editor sidebar.
2. Select conflicting quests or objects in `mutex_refs`, then configure `mutex_mode`, `mutex_count` (when using `NUMBER`), and `hide_if_locked`.
3. Mutex only applies in the configured direction; if you want two quests to lock each other out (bidirectional exclusion), configure `mutex_refs` on both sides.

#### Settings (`Mutual Exclusion/Branching`)

| Option | Default | Behavior |
| --- | --- | --- |
| `mutex_refs` | Empty | List of conflicting quests or objects. Empty adds no extra mutex lock. |
| `mutex_mode` | `ANY` | `ANY`: Locks if the current team completed any listed object. `ALL`: Locks only if all listed objects are completed. `NUMBER`: Locks when the completed count is `>= mutex_count`. |
| `mutex_count` | `1` | Completion threshold; takes effect only when `mutex_mode` is `NUMBER`. |
| `hide_if_locked` | `false` | `true`: Hides the quest while locked. `false`: Keeps it visible but unstartable. |

- **Quest-level branching vs. single-reward choices**: Mutex locks control quest-level branches; if you simply want players to pick **one reward from multiple options and claim it by postcard**, use **Postcard Choice Reward (`contactquests:parcel_choice`)** instead (see [Tasks & Rewards Mechanics](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#english-guide)).

Lock states are evaluated from the referenced quests or objects' current completion state, so resetting quest progress or changing the configuration updates whether a quest is locked. State changes can also be observed in KubeJS via `ContactEvents.tagUnlocked`, `ContactEvents.mutexChanged`, and `ContactEvents.scriptBlockChanged`.

#### Example: "Choose Your Class"

1. Create two quests: **[Become Warrior]** and **[Become Mage]**.
2. Edit **[Become Warrior]**: add **[Become Mage]** to `mutex_refs` and set `mutex_mode` to `ANY`.
3. Edit **[Become Mage]**: add **[Become Warrior]** to `mutex_refs` and set `mutex_mode` to `ANY`.
4. **Result:** Because both sides are configured, once the current team completes **[Become Warrior]**, **[Become Mage]** locks (and hides if `hide_if_locked` is `true`), and vice versa.

### Related Guides

- [Tasks & Rewards Mechanics](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#english-guide) — Postcard Choice Reward, sealed parcels, and team-size reward scaling.
- [Commands & Permissions](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#english-guide) — Admin commands for inspecting or removing team tags.
- [KubeJS Integration](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#english-guide) — Control quest availability (`forceQuest`/`blockQuest`), react to state-change events, or configure tags/mutex via `publishQuest`/`updateQuest`.

---

<a id="中文指南"></a>

## 中文指南

在 ContactQuests（**2.1.6-1.21.1**，Minecraft 1.21.1 NeoForge）中，FTB Quests 任务编辑器侧边栏的逻辑设置可控制**任务能否开始**与**是否隐藏**，从而结合队伍标签或冲突任务的完成状态实现线索任务与互斥分支。

> **弹性章节（`FLEXIBLE`）强制生效**：即使章节在 FTB Quests 中设为自由进度（`FLEXIBLE`），ContactQuests 配置的显式标签条件、互斥锁定与脚本锁定依然会严格拦截开始任务（除非使用 `forceQuest` 强制开放）。

### 标签锁（线索任务）

#### 操作步骤

1. 在明信片奖励或包裹奖励的 `unlock_tags` 中添加标签 ID，标签会保存在明信片本身或包裹内部奖励物品上。
2. 玩家将邮件领到邮箱后，必须**主手右键该标签物品**，才会把标签授予当前队伍。仅收到邮件、放在背包或打开外包装不会自动解锁。
3. 打开目标任务编辑器侧边栏的 **`ContactQuests Tag 设置`**，配置 `required_tags`、`mode` 与 `hide_without_tags`。

#### 配置说明（`ContactQuests Tag 设置`）

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `required_tags` | 空 | 字符串标签 ID 列表。为空时不附加额外标签限制。 |
| `mode` | `ALL` | `ALL`：当前队伍需拥有**全部**指定标签才解锁。`ANY`：当前队伍只要拥有列表中的**任一**标签即解锁（已在 `2.1.6-1.21.1` 修复判定逻辑）。 |
| `hide_without_tags` | `false` | `true` 会在未满足标签条件时隐藏任务；`false` 保持可见（并显示缺少隐藏线索提示）且阻止开始。 |

标签保存在 FTB Quests 的当前队伍任务数据中，配合 FTBTeams 队伍生效，由当前队伍共享，不跨队。可通过管理命令或 KubeJS（`ContactQuests.addTag` / `removeTag`）增删队伍标签；目标任务仍须同时满足 FTB 原有的前置与互斥条件。

#### 示例：“秘密信件”

1. 为前置任务添加**明信片奖励**，并在 `unlock_tags` 中填写 `read_secret_letter`。
2. 在目标任务中将 `required_tags` 设为 `read_secret_letter`，`mode` 设为 `ALL`，`hide_without_tags` 设为 `true`。
3. **结果：** 仅把信领到邮箱还不会解锁任务。玩家**主手右键明信片**后，当前队伍才会获得 `read_secret_letter`；在队伍标签与任务其他前置条件同时满足后，目标任务才会显示并可开始。

### 互斥/分支任务

#### 操作步骤

1. 在任务编辑器侧边栏打开 **`互斥/分支任务设置`**。
2. 在 `mutex_refs` 中勾选冲突任务/对象，再设置 `mutex_mode`、`mutex_count`（使用 `NUMBER` 时）与 `hide_if_locked`。
3. 互斥只按当前配置的方向生效；仅在需要双向互斥时，才需要在两边任务中互相配置对方。

#### 配置说明（`互斥/分支任务设置`）

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `mutex_refs` | 空 | 冲突任务/对象列表。为空时不施加额外互斥锁定。 |
| `mutex_mode` | `ANY` | `ANY`：当前队伍完成列表中任一对象即锁定。`ALL`：完成全部对象才锁定。`NUMBER`：完成数 `>= mutex_count` 时锁定。 |
| `mutex_count` | `1` | 完成数阈值，仅在 `mutex_mode` 为 `NUMBER` 时生效。 |
| `hide_if_locked` | `false` | `true`：被锁定时隐藏任务。`false`：仍显示任务，但不可开始。 |

- **任务分支 vs 单任务多选领奖**：互斥设置用于控制任务线之间的互斥分支；如果只是想让玩家在一个任务完成后**多选一写明信片向 NPC 领取奖励**，请直接使用 **明信片选择奖励（`contactquests:parcel_choice`）**，详见[任务与奖励机制详解](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#中文指南)。

完成数按所引用任务/对象的当前状态计算，重置任务进度或修改配置都会影响锁定结果；状态变化也会实时派发 `ContactEvents.tagUnlocked`、`mutexChanged`、`scriptBlockChanged` 事件。

#### 示例：“职业选择”

1. 创建 **[成为战士]** 与 **[成为法师]** 两个任务。
2. 编辑 **[成为战士]**：在 `mutex_refs` 中选中 **[成为法师]**，`mutex_mode` 设为 `ANY`。
3. 编辑 **[成为法师]**：在 `mutex_refs` 中选中 **[成为战士]**，`mutex_mode` 设为 `ANY`。
4. **结果：** 因为两边互相配置了对方，当前队伍完成其中一方后，另一方即被锁定（若 `hide_if_locked` 为 `true` 则同时隐藏）。

### 相关文档

- [任务与奖励机制详解](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#中文指南) — 明信片选择奖励、隐藏奖励内容与人数倍率机制。
- [命令与权限](https://github.com/NightFrost42/ContactQuests/wiki/Commands-%26-Permissions---%E5%91%BD%E4%BB%A4%E4%B8%8E%E6%9D%83%E9%99%90#中文指南) — 查询或删除队伍标签的管理命令。
- [KubeJS 联动](https://github.com/NightFrost42/ContactQuests/wiki/KubeJS-Integration---KubeJS-%E8%81%94%E5%8A%A8#中文指南) — 通过 `forceQuest`/`blockQuest` 控制任务可用状态、监听状态事件或脚本化构建图谱。
