# Advanced Quest Logic / 进阶任务逻辑

<div align="center">

[**[ 🇺🇸 English Guide ]**](#english-guide) | [**[ 🇨🇳 中文指南 ]**](#中文指南)

</div>

---

<a id="english-guide"></a>

## 🇺🇸 English Guide

ContactQuests introduces advanced logic controls to FTB Quests, allowing map makers to create **Branching Storylines** and **Hidden Object Quests** without complex KubeJS scripts.

These settings can be found in the quest editor sidebar (usually at the bottom) when editing any quest.

### 🔓 Required Tags (Hidden Clues)

This feature allows you to lock or hide quests until a player obtains a specific "Tag".

* **How to give Tags**: Use the **[Reward: Unlock Tags]** feature on Postcards or Parcels. When a player receives/opens that reward, the tag is permanently added to their team data.
* **How to require Tags**: Configure the target quest to require that specific tag.

#### Configuration Settings

Located in the `ContactQuests Tag Settings` group:

| Option | Description |
| --- | --- |
| **Required Unlock Tags** | A list of Tag IDs (Strings) required to access this quest.<br><br>*(e.g., `clue_forest_temple`)* |
| **Tag Matching Mode** | • `ALL`: Player must have **every** tag listed.<br><br>• `ANY`: Player needs **at least one** of the listed tags. |
| **Hide Completely if Locked** | • `True`: The quest is completely invisible until tags are met.<br><br>• `False`: The quest is visible but locked (cannot be started). |

#### 💡 Example Use Case: "The Secret Letter"

1. Create a quest that gives a **Postcard Reward**.
2. In the reward settings, add a tag: `read_secret_letter`.
3. Create a new quest "Hidden Treasure".
4. In "Required Unlock Tags", add `read_secret_letter` and enable "Hide Completely".
5. **Result**: The "Hidden Treasure" quest will remain invisible until the player actually receives the postcard.

---

### 🔀 Mutex / Branching Quests

"Mutex" (Mutual Exclusion) allows you to create branching paths where choosing one option **locks** the others.

#### Configuration Settings

Located in the `Mutual Exclusion/Branching` group:

| Option | Description |
| --- | --- |
| **Mutex Object IDs** | Select other quests that conflict with this one.<br><br>*Click to select quests from the list.* |
| **Lock Condition Mode** | • `Complete ANY`: This quest locks if **any** selected quest is completed.<br><br>• `Complete ALL`: Locks only if **all** selected quests are completed.<br><br>• `Complete Specific Number`: Locks if X number of selected quests are done. |
| **Hide if Locked** | If enabled, this quest disappears entirely if the path is closed. Otherwise, it shows as locked (greyed out). |

#### 💡 Example Use Case: "Choose Your Class"

Scenario: You want players to pick between **Warrior** and **Mage**.

1. Create two quests: **[Become Warrior]** and **[Become Mage]**.
2. Edit **[Become Warrior]**:
* Open "Mutual Exclusion".
* Add **[Become Mage]** to the "Mutex Object IDs" list.
* Set Mode to `Complete ANY`.


3. Edit **[Become Mage]**:
* Open "Mutual Exclusion".
* Add **[Become Warrior]** to the "Mutex Object IDs" list.
* Set Mode to `Complete ANY`.


4. **Result**: Once a player completes "Become Warrior", the "Become Mage" quest becomes permanently locked (and vice versa).

---

<a id="中文指南"></a>

## 🇨🇳 中文指南

ContactQuests 为 FTB Quests 编辑器注入了高级逻辑控制功能，允许整合包作者在不编写 KubeJS 脚本的情况下，轻松制作 **多线剧情分支** 和 **隐藏线索任务**。

编辑任意任务时，你可以在侧边栏（通常在底部）找到这些新增的设置组。

### 🔓 标签锁 (Required Tags)

此功能允许你锁定或隐藏某个任务，直到玩家获得特定的“Tag”（线索/标签）。

* **如何给予 Tag**：使用明信片或包裹奖励中的 **[解锁标签 (Unlock Tags)]** 功能。当玩家领取或拆开该奖励时，Tag 会被永久记录到玩家的队伍数据中。
* **如何检测 Tag**：在目标任务中配置“所需解锁 Tag”。

#### 配置项说明

位于 `ContactQuests Tag 设置` 组：

| 选项 | 说明 |
| --- | --- |
| **所需解锁 Tag (Required Unlock Tags)** | 进入此任务所需的 Tag ID 列表（字符串）。<br><br>*(例如：`clue_forest_temple`)* |
| **Tag 匹配模式 (Tag Matching Mode)** | • `ALL`: 玩家必须拥有列表中的 **所有** Tag。<br><br>• `ANY`: 玩家只需拥有 **任意一个** Tag。 |
| **未解锁时完全隐藏 (Hide Completely if Locked)** | • `True`: 在满足 Tag 条件前，该任务对玩家完全不可见。<br><br>• `False`: 任务可见，但在满足 Tag 前处于锁定状态。 |

#### 💡 使用案例：“神秘信件”

1. 创建一个任务，给予一个 **明信片奖励**。
2. 在奖励设置中，添加 Tag：`read_secret_letter`。
3. 创建一个新任务“隐藏宝藏”。
4. 在“所需解锁 Tag”中填入 `read_secret_letter`，并勾选“完全隐藏”。
5. **结果**：“隐藏宝藏”任务会一直保持隐藏，直到玩家真正收到那张明信片。

---

### 🔀 互斥/分支任务 (Mutex Tasks)

“互斥 (Mutex)”允许你创建分支路线。当玩家完成某一条路线时，其他冲突的路线将被**锁定**。

#### 配置项说明

位于 `互斥/分支任务设置` 组：

| 选项 | 说明 |
| --- | --- |
| **互斥对象 ID (Mutex Object IDs)** | 选择与当前任务冲突的其他任务。<br><br>*点击列表选择即可。* |
| **锁定条件模式 (Lock Condition Mode)** | • `Complete ANY (完成任一)`: 只要完成了列表中的 **任意一个** 任务，当前任务就会被锁定。<br><br>• `Complete ALL (完成所有)`: 只有完成了列表中的 **所有** 任务，当前任务才会被锁定。<br><br>• `Complete Specific Number (完成特定数量)`: 当完成了 X 个冲突任务时锁定。 |
| **锁定时隐藏此任务 (Hide if Locked)** | 如果启用，当路线被锁死后，该任务会直接消失。否则会显示为锁定状态（灰色不可点击）。 |

#### 💡 使用案例：“职业选择”

场景：你想让玩家在 **[成为战士]** 和 **[成为法师]** 之间二选一。

1. 创建两个任务：**[成为战士]** 和 **[成为法师]**。
2. 编辑 **[成为战士]**：
* 打开“互斥/分支任务设置”。
* 将 **[成为法师]** 加入到“互斥对象 ID”列表中。
* 模式设为 `Complete ANY`。


3. 编辑 **[成为法师]**：
* 打开“互斥/分支任务设置”。
* 将 **[成为战士]** 加入到“互斥对象 ID”列表中。
* 模式设为 `Complete ANY`。


4. **结果**：一旦玩家完成了“成为战士”，“成为法师”任务就会被永久锁定（反之亦然）。