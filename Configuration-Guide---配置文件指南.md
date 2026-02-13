# Configuration Guide / 配置文件指南

<div align="center">

[**[ 🇺🇸 English ]**](#english-config) | [**[ 🇨🇳 中文配置 ]**](#中文配置)

</div>

---

<a id="english-config"></a>

## 🇺🇸 General Configuration

**File Path**: `config/contactquests-common.toml` (or `contactquests-server.toml` depending on loader)

This file controls the global mechanics of the mod, including delivery delays, client-side animations, and default values for map makers.

### ⚙️ Options

| Config Option | Type | Default | Description |
| --- | --- | --- | --- |
| **enable_delivery_time** | Boolean | `true` | **Enable Logistics Delay**<br><br>Determines if packages take time to arrive.<br><br>• `true`: Delivery follows the `deliveryTime` set in NPC config.<br><br>• `false`: All packages and letters arrive instantly. |
| **auto_fill_speed** | Integer | `1` | **Auto-fill Typing Speed** (Client Visual)<br><br>Controls the speed of the "typewriter" animation when auto-filling postcards.<br><br>• `0`: Instant (No animation)<br><br>• `1`: Very Fast<br><br>• `2`: Normal<br><br>• `>2`: Slow (Unit: Ticks) |
| **retry_interval** | Integer | `10` | **Retry Interval**<br><br>How often the system attempts to redeliver a package if the target mailbox was full or the sending failed.<br><br>• **Unit**: Ticks (20 ticks = 1 second) |
| **default_target_addressee** | String | `"QuestNPC"` | **Default NPC Name**<br><br>The default recipient name automatically filled in when you create a new Task or Reward in the quest editor.<br><br>*(Map Maker Utility)* |

---

<a id="中文配置"></a>

## 🇨🇳 通用配置说明

**配置文件路径**: `config/contactquests-common.toml` (或 `contactquests-server.toml`，取决于加载器)

此文件控制模组的全局机制，包括物流是否延迟、客户端动画速度以及整合包作者的默认设置。

### ⚙️ 配置项详解

| 配置项 (Option) | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| **enable_delivery_time** | Boolean | `true` | **启用物流延迟**<br><br>决定包裹派送是否需要等待时间。<br><br>• `true`: 开启延迟。具体耗时取决于 NPC 配置中的 `deliveryTime`。<br><br>• `false`: 关闭延迟。所有包裹和信件将瞬间送达。 |
| **auto_fill_speed** | Integer | `1` | **自动填充打字速度** (客户端视觉)<br><br>控制“一键填充”明信片时的打字机动画速度。<br><br>• `0`: 立即填充 (无动画)<br><br>• `1`: 极快<br><br>• `2`: 正常<br><br>• `>2`: 慢速 (单位: Tick) |
| **retry_interval** | Integer | `10` | **重试间隔**<br><br>当目标邮箱已满或发送失败时，系统尝试重新投递的检测频率。<br><br>• **单位**: Tick (20 ticks = 1 秒) |
| **default_target_addressee** | String | `"QuestNPC"` | **默认 NPC 名称**<br><br>当你在任务编辑器中创建新的任务或奖励时，系统会自动填入此默认收件人名称。<br><br>*(整合包作者辅助功能)* |