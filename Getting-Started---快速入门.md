# Getting Started

[English](#english-guide) · [中文](#中文指南)

<a id="english-guide"></a>

## English Guide

> **Applies to: 2.1.6-1.21.1 · Minecraft 1.21.1 / NeoForge**

This page explains how to send quest items and receive rewards in ContactQuests. A **Postbox** sends mail; a **Mailbox** receives mail and binds to your FTB Teams party. Quest NPCs are configured recipient names, so no physical NPC entity is needed.

### Send task mail

1. Check the task's recipient, required items, quantities, blessing or postcard text, and postcard style. Prepare the items to submit along with matching Contact mail material (parcel, envelope, red packet, or postcard) in your inventory. If a postcard style is required, prepare that exact style beforehand.
2. Open the task details in FTB Quests and click **Submit**. If valid mail material is found, the recipient name is copied to your clipboard, that mail item's editing or packaging screen opens, and matching items or text are filled in. If mail material is missing, the button stays disabled and shows a red hover tooltip. (If no compatible item is available in your inventory, an informative warning toast is shown.)
3. Check the contents and text, then finish packaging or save the postcard in Contact's screen. Auto-fill only prepares the mail; it does not send it.
4. Open a **Postbox**, put the mail in the attachment slot, paste the recipient name with `Ctrl+V`, and send it.
5. Wait for delivery processing, then check your task progress. All task requirements must be met for the task to complete; sending just any item does not guarantee completion. When sending items to an NPC with multiple active tasks, ContactQuests prioritizes advancing the best-matching tasks cleanly. See the [Configuration Guide](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#english-config) for delivery timing.

### Receive mail rewards

1. Open the FTB Quests sidebar and click **Team Mailbox Binder** to get a binding card.
2. Place a **Mailbox**. Hold the binding card, crouch (`Shift`), and right-click the Mailbox. Success consumes the card and binds the Mailbox to your current FTB Teams party (even solo FTB Teams retain a team binding marker visible only to your team).
3. Each party can only bind one Mailbox. If another Mailbox is already bound, rebinding is refused and its location (plus a clickable teleport link when permitted) is shown—check that original Mailbox first. Breaking/removing a loaded bound Mailbox or disbanding the team automatically clears the stale binding; note there is no dedicated unbind command in the public release.
4. Claim the reward in the quest screen. It is sent to your party's bound Mailbox; if no Mailbox is bound or space is full, delivery retries at intervals.
   - **Sealed / Mystery rewards**: Rewards configured with `hide_contents` appear as a **Sealed parcel** until claimed and delivered to your Mailbox.
   - **Postcard Choice rewards**: Clicking the reward opens an option selector. After picking an option, click **Write a postcard** (with a writable postcard in your inventory) or **Copy letter text**, then mail that postcard via a Postbox to the displayed NPC recipient to receive the chosen reward.
5. Take the mail out of the Mailbox, then use Contact's item interface to open parcels or red packets, or read postcards directly.

Non-item entries in reward tables are granted in their own reward form rather than mailed; see [Tasks & Rewards Mechanics](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#english-guide).

---

<a id="中文指南"></a>

## 中文指南

> **适用版本：2.1.6-1.21.1 · Minecraft 1.21.1 / NeoForge**

本页说明怎么在 ContactQuests 中寄任务物品和收奖励。**邮筒（Postbox）**用来寄出；**邮箱（Mailbox）**用来收件和绑定队伍。NPC 是配置好的收件人名称，不需要实体 NPC。

### 寄出任务邮件

1. 先查看任务的收件人、物品、数量，以及祝福语、明信片文字和样式。背包里备好要提交的物品，以及对应的包裹、信封、红包或明信片材料；有样式要求的明信片必须提前备好完全匹配的样式。
2. 打开 FTB Quests 任务详情，点击 **Submit**。找到有效邮件材料后，系统会复制收件人到剪贴板，打开该邮件的编辑或包装界面，并自动填入物品或文字。缺少邮件材料时按钮会禁用，并显示红色悬停提示；背包里没有可用匹配物品时也会给出提示。
3. 检查内容和文字，按 Contact 界面完成包装或保存明信片。自动填充不会自动发送。
4. 打开**邮筒（Postbox）**放入附件，按 `Ctrl+V` 粘贴收件人名称后寄出。
5. 等待配送处理后再看任务进度。满足全部任务要求才会完成，不保证寄出任意物品就完成；若同一 NPC 名下有多个进行中任务，系统会优先高效推进匹配度最高的任务。配送时间见[配置文件指南](https://github.com/NightFrost42/ContactQuests/wiki/Configuration-Guide---%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%8C%87%E5%8D%97#中文配置)。

### 收取邮件奖励

1. 从 FTB Quests 侧边栏的 **Team Mailbox Binder** 按钮拿一张绑定卡。
2. 放一个**邮箱（Mailbox）**，持绑定卡蹲下（`Shift`）右键邮箱。成功会消耗绑定卡，并绑定到当前 FTB Teams 队伍（单人队伍同样会持久化个人队伍标记，且邮箱上方的队伍 3D 标志仅对同队成员可见）。
3. 每个队伍只能绑定一个邮箱。已有绑定时会拒绝重新绑定并提示原位置（有权限时可点击提示传送前往检查）；已加载区块内的邮箱被破坏、炸毁或队伍解散会自动清理绑定，公开版仍无单独的解绑命令。
4. 之后在任务界面点击领取，奖励会发往队伍邮箱；邮箱未绑定或空间不足时会按间隔重试。
   - **盲盒 / 神秘包裹奖励**：开启隐藏内容后，领取前只会显示为“神秘包裹”图标与提示，送达后才揭晓具体物品。
   - **明信片选择奖励**：点击奖励后会弹出选项列表，选好想要的奖励后可使用背包里的空白明信片点击**填写明信片**（或**复制信件内容**自行誊写），通过邮筒寄给对应 NPC 即可收到所选奖励。
5. 取出后按 Contact 物品界面打开包裹或红包，明信片可直接阅读。

奖励表中的非物品条目会按自身奖励形式发放，不会全部塞进邮件，详见[任务与奖励机制](https://github.com/NightFrost42/ContactQuests/wiki/Tasks-%26-Rewards-Mechanics---%E4%BB%BB%E5%8A%A1%E4%B8%8E%E5%A5%96%E5%8A%B1%E6%9C%BA%E5%88%B6%E8%AF%A6%E8%A7%A3#中文指南)。
