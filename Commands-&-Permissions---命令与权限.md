# Commands & Permissions / 命令与权限

<div align="center">

[**[ 🇺🇸 English Guide ]**](#english-commands) | [**[ 🇨🇳 中文命令 ]**](#中文命令)

</div>

---

<a id="english-commands"></a>

## 🇺🇸 English Guide

Most features in ContactQuests are accessed via the Quest UI or items, but several commands are provided for team management, debugging, and server administration.

### 👤 Player Commands

*These commands are available to all players.*

* `/contactquests get_binder_internal`
* **Description**: Gives you a **Team Mailbox Binder**. Usually triggered by clicking the button in the Quest sidebar, but can be typed manually if needed.



### 🛡️ Admin Commands

*Requires Permission Level 2 (OP / Cheats Enabled).*

#### 🔧 NPC Data Management

Used to debug NPC interaction logic (e.g., reset a player's "annoyance" level with an NPC).

* `/contactquests admin getcount <npc_name> [player]`
* **Description**: Check the current interaction count (how many times wrong/extra items were sent) for a specific NPC.
* **Example**: `/contactquests admin getcount QuestNPC @s`


* `/contactquests admin setcount <npc_name> <count> [player]`
* **Description**: Manually set the interaction count. Useful for testing specific `errorSolve` stages defined in `npc_config.json`.
* **Example**: `/contactquests admin setcount QuestNPC 10 NightFrost` (Forces the NPC to react as if the player failed 10 times).


* `/contactquests admin removedata <npc_name> [player]`
* **Description**: Clears cached data for an NPC.
* **Usage**:
* `... <npc_name>`: Clears data for **ALL** players (Global reset for that NPC).
* `... <npc_name> <player>`: Clears data only for the specified player.


* **Effect**: Any items currently "Saved" (confiscated) by this NPC for the target will be lost/reset.



#### 🏷️ Tag Management

Manage hidden "Unlock Tags" for FTB Teams manually.

* `/contactquests admin tags view <player>`
* **Description**: Lists all ContactQuests tags currently held by the player's team.


* `/contactquests admin tags add <player> <tag_id>`
* **Description**: Manually grants a tag to the player's team.
* **Example**: `/contactquests admin tags add Dev clue_secret_door`


* `/contactquests admin tags remove <player> <tag_id>`
* **Description**: Removes a specific tag from the player's team.



#### ⚙️ Config Maintenance

* `/contactquests admin removedRedundantNPC`
* **Description**: Scans your active Quests and `npc_config.json`.
* **Action**: Removes configuration entries for NPCs that no longer exist in any active quest or reward. Helps clean up the config file after deleting quests.



#### 🛠️ Utility

* `/contactquests admin givebinder <player>`
* **Description**: Forcefully gives a Team Mailbox Binder to a specific player.


* `/contactquests open <quest_id>`
* **Description**: Forcefully opens the Quest Detail UI for a specific Quest ID (Hex String).



---

<a id="中文命令"></a>

## 🇨🇳 中文命令指南

大多数 ContactQuests 的功能都可以通过任务界面或物品直接使用，但模组也提供了一系列命令用于团队管理、调试以及服务器维护。

### 👤 玩家命令

*所有玩家均可使用。*

* `/contactquests get_binder_internal`
* **说明**：给予玩家一个 **团队邮箱绑定器**。通常点击任务界面侧边栏的按钮会自动执行此命令，但你也可以手动输入。



### 🛡️ 管理员命令

*需要权限等级 2 (OP / 开启作弊)。*

#### 🔧 NPC 数据管理

用于调试 NPC 的交互逻辑（例如重置玩家在某个 NPC 处的“厌烦/错误”计数）。

* `/contactquests admin getcount <npc_name> [player]`
* **说明**：查询指定 NPC 的当前交互计数（玩家累计寄错/多寄物品的次数）。
* **示例**：`/contactquests admin getcount QuestNPC @s`


* `/contactquests admin setcount <npc_name> <count> [player]`
* **说明**：手动修改交互计数。用于测试 `npc_config.json` 中定义的不同阶段反馈。
* **示例**：`/contactquests admin setcount QuestNPC 10 NightFrost` (强制让 NPC 认为该玩家已经捣乱了 10 次)。


* `/contactquests admin removedata <npc_name> [player]`
* **说明**：清除 NPC 的缓存数据。
* **用法**：
* `... <npc_name>`: 清除 **所有** 玩家在该 NPC 处的数据（全局重置）。
* `... <npc_name> <player>`: 仅清除指定玩家的数据。


* **效果**：该 NPC 当前“暂存 (Saved)”（即没收但未退还）的所有物品将被清除/重置。



#### 🏷️ 标签 (Tag) 管理

手动管理 FTB 队伍的隐藏“解锁标签 (Unlock Tags)”。

* `/contactquests admin tags view <player>`
* **说明**：列出该玩家所属队伍目前拥有的所有 ContactQuests 标签。


* `/contactquests admin tags add <player> <tag_id>`
* **说明**：手动给玩家队伍添加一个标签。
* **示例**：`/contactquests admin tags add Dev clue_secret_door`


* `/contactquests admin tags remove <player> <tag_id>`
* **说明**：从玩家队伍中移除指定的标签。



#### ⚙️ 配置维护

* `/contactquests admin removedRedundantNPC`
* **说明**：扫描当前所有活跃的任务和 `npc_config.json`。
* **作用**：自动清理那些在任务或奖励中不再存在的 NPC 配置条目。当你删除了大量旧任务后，可用此命令为配置文件“瘦身”。



#### 🛠️ 实用工具

* `/contactquests admin givebinder <player>`
* **说明**：强制给予指定玩家一个团队邮箱绑定器。


* `/contactquests open <quest_id>`
* **说明**：强制打开指定任务 ID（十六进制字符串）的任务详情界面。这是为您编写的 **命令与权限 (Commands & Permissions)** Wiki 页面。
