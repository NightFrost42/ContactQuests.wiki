# Commands & Permissions

[English](#english-guide) · [中文](#中文指南)

---

<a id="english-commands"></a>
<a id="english-guide"></a>

## English Guide

> **Version**: ContactQuests `2.1.6-1.21.1` (Minecraft 1.21.1 NeoForge)

### Permissions & Arguments

Regular players do not need commands: click the Team Mailbox Binder button in the Quest sidebar to get a binder, and use the Quest UI for normal gameplay. Entering any `/contactquests` command requires **OP 2** permission.

- `<npc>` / `<tag>`: Wrap in double quotes (`"..."`) if the name contains spaces.
- `<player>`: A single online player name or a single-player selector (such as `@s` or `@p`).
- `<quest_id>`: Hexadecimal string without the `0x` prefix.
- `<count>`: Integer `>= 0`.

### Command Reference

| Command | Scope & Execution | Effect & Notes |
| --- | --- | --- |
| `/contactquests get_binder_internal` | Executor (run by a player; not from console) | Gives the executor a Team Mailbox Binder. Regular players should use the Quest sidebar button instead. |
| `/contactquests open <quest_id>` | Executor (run by a player; not from console) | Opens the Quest UI for the given hex ID (no `0x` prefix). Only opens the UI; does not complete, unlock, or bypass quest conditions. |
| `/contactquests admin givebinder <player>` | Single online player | Gives a Team Mailbox Binder to the specified online player. |
| `/contactquests admin setcount <npc> <count> [player]` | Per player / per NPC (not shared by team) | Sets the interaction count (`>= 0`). Modifies the executor (run by a player; not from console) if `player` is omitted, or the specified online player. |
| `/contactquests admin getcount <npc> [player]` | Per player / per NPC (not shared by team) | Queries the current interaction count. Queries the executor (run by a player; not from console) if `player` is omitted, or the specified online player. |
| `/contactquests admin removedata <npc> [player]` | Overworld global store / online player | Without `player`: clears interaction counts and saved items for all players for that NPC. With `player`: clears only that online player's data. **Saved items are lost.** Does not affect `npc_config.json`, mailboxes, or team tags. |
| `/contactquests admin removedRedundantNPC` | Config file (`npc_config.json`) | Exact casing (`removedRedundantNPC`). Removes entries from `npc_config.json` that are not referenced by the current quest/reward index and saves the file. Back up `npc_config.json` first; does not scan scripted or AI-only NPCs or clear saved items. |
| `/contactquests admin tags view <player>` | Target online player's current team | Lists all ContactQuests tags on the specified online player's current team (team-wide, not personal). |
| `/contactquests admin tags add <player> <tag>` | Target online player's current team | Adds a tag to the specified online player's current team (team-wide, not personal). |
| `/contactquests admin tags remove <player> <tag>` | Target online player's current team | Removes a tag from the specified online player's current team (team-wide, not personal). |

### Examples

```text
# Give a Team Mailbox Binder to an online player
/contactquests admin givebinder Steve

# Set or query an online player's interaction count with "QuestNPC"
/contactquests admin setcount "QuestNPC" 3 Steve
/contactquests admin getcount "QuestNPC" Steve

# Add a tag to an online player's current team
/contactquests admin tags add Steve clue_secret_door
```

### Notes & Limitations

- There is no `/contactquests reload` command (use vanilla `/reload` to reload `choice_templates.json`, `npc_llm.json`, task indices, and KubeJS listeners) and no dedicated `unbind` command in this release.
- `/contactquests admin removedRedundantNPC` only checks the current quest and reward index without scanning world entities or KubeJS/LLM configs, so always back up `npc_config.json` beforehand.

### Related Pages

- [Getting Started](https://github.com/NightFrost42/ContactQuests/wiki/Getting-Started---%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8#english-guide)
- [NPC Interaction Config](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#english-guide)

---

<a id="中文命令"></a>
<a id="中文指南"></a>

## 中文指南

> **适用版本**：ContactQuests 正式版 `2.1.6-1.21.1`（Minecraft 1.21.1 NeoForge）

### 权限与参数说明

普通玩家用任务侧边栏按钮即可获取团队邮箱绑定器，日常游玩无需输入命令；输入 `/contactquests` 命令需 **OP 2** 权限。

- `<npc>` / `<tag>`：名称含空格时必须用双引号（`"..."`）括起。
- `<player>`：单个在线玩家名称或单人选择器（如 `@s`、`@p`）。
- `<quest_id>`：无 `0x` 前缀的十六进制字符串。
- `<count>`：大于等于 `0` 的整数。

### 命令参考表

| 命令 | 作用范围与执行方式 | 说明与注意事项 |
| --- | --- | --- |
| `/contactquests get_binder_internal` | 执行者（由玩家执行，控制台不能直接使用） | 给予执行者一个团队邮箱绑定器。普通玩家请直接点击任务侧边栏按钮获取。 |
| `/contactquests open <quest_id>` | 执行者（由玩家执行，控制台不能直接使用） | 打开指定十六进制 ID（无 `0x` 前缀）的任务界面。仅打开界面，不会完成、解锁或绕过任务条件。 |
| `/contactquests admin givebinder <player>` | 单个在线玩家 | 给予指定在线玩家一个团队邮箱绑定器。 |
| `/contactquests admin setcount <npc> <count> [player]` | 按玩家与 NPC 独立记录（不队伍共用） | 设置交互计数（`>= 0`）。省略 `player` 时修改执行者（由玩家执行，控制台不能直接使用）；指定时修改该在线玩家。 |
| `/contactquests admin getcount <npc> [player]` | 按玩家与 NPC 独立记录（不队伍共用） | 查询当前交互计数。省略 `player` 时查询执行者（由玩家执行，控制台不能直接使用）；指定时查询该在线玩家。 |
| `/contactquests admin removedata <npc> [player]` | 主世界全局数据 / 指定在线玩家 | 无目标 `player`：清除该 NPC 下所有玩家的计数与暂存物品。有目标 `player`：仅清除该在线玩家的对应数据。**暂存物品会丢失**；不会影响 `npc_config.json`、邮箱或队伍标签。 |
| `/contactquests admin removedRedundantNPC` | 配置文件（`npc_config.json`） | 注意大小写（`removedRedundantNPC`）。删除 `npc_config.json` 中未被当前任务或奖励引用的无引用项并保存。操作前请先备份；不会识别纯脚本或纯 AI NPC，也不会清除暂存物品。 |
| `/contactquests admin tags view <player>` | 指定在线玩家的当前队伍 | 查看指定在线玩家当前队伍的 ContactQuests 标签（作用于整个队伍，非个人）。 |
| `/contactquests admin tags add <player> <tag>` | 指定在线玩家的当前队伍 | 为指定在线玩家当前队伍添加标签（作用于整个队伍，非个人）。 |
| `/contactquests admin tags remove <player> <tag>` | 指定在线玩家的当前队伍 | 从指定在线玩家当前队伍移除标签（作用于整个队伍，非个人）。 |

### 常用示例

```text
# 给在线玩家发放团队邮箱绑定器
/contactquests admin givebinder Steve

# 设置或查询在线玩家在 "QuestNPC" 处的交互计数
/contactquests admin setcount "QuestNPC" 3 Steve
/contactquests admin getcount "QuestNPC" Steve

# 为在线玩家当前队伍添加标签
/contactquests admin tags add Steve clue_secret_door
```

### 注意事项与限制

- 本模组没有专门的 `/contactquests reload` 或解绑命令（可执行原版 `/reload` 重载 `choice_templates.json`、`npc_llm.json`、任务索引与 KubeJS 回调）。
- `/contactquests admin removedRedundantNPC` 仅依据当前任务和奖励索引删减配置，不会扫描世界实体、KubeJS 或 LLM 配置；运行前请先备份 `npc_config.json`。

### 相关页面

- [快速入门](https://github.com/NightFrost42/ContactQuests/wiki/Getting-Started---%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8#中文指南)
- [NPC 交互配置](https://github.com/NightFrost42/ContactQuests/wiki/NPC-Interaction-Config---NPC-%E4%BA%A4%E4%BA%92%E9%85%8D%E7%BD%AE#中文配置)
