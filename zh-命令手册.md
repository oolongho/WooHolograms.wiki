# 命令手册

## 命令前缀

WooHolograms 的主命令支持以下别名，任选其一即可：

| 前缀 | 说明 |
| --- | --- |
| `/wooholograms` | 完整命令名 |
| `/hologram` | 简写 |
| `/holo` | 简写 |
| `/wh` | 最简写（推荐） |

**快捷用法**：直接输入主命令即可打开 GUI 管理界面。控制台执行则显示帮助。


## 基础命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh create <名称> [内容]` | 在玩家当前位置创建全息图，可指定初始内容 | `wooholograms.command.create` |
| `/wh delete <名称>` | 删除全息图 | `wooholograms.command.delete` |
| `/wh copy <源名称> <目标名称>` | 克隆全息图 | `wooholograms.command.copy` |
| `/wh near [范围]` | 查找附近的全息图（默认范围 10 格） | `wooholograms.command.near` |
| `/wh list [页码]` | 列出所有全息图 | `wooholograms.command.list` |
| `/wh info <名称>` | 查看全息图详细信息 | `wooholograms.command.info` |
| `/wh enable <名称>` | 启用全息图 | `wooholograms.command.enable` |
| `/wh disable <名称>` | 禁用全息图 | `wooholograms.command.disable` |
| `/wh gui [名称]` | 打开 GUI。不带名称打开列表，带名称直接进入编辑 | `wooholograms.command.gui` |
| `/wh reload` | 重载配置 | `wooholograms.command.reload` |
| `/wh help` | 显示帮助信息 | 无 |

## 位置命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh movehere <名称>` | 将全息图移动到玩家当前位置 | `wooholograms.command.movehere` |
| `/wh moveto <名称> <x> <y> <z> [世界]` | 将全息图移动到指定坐标，省略世界默认当前世界 | `wooholograms.command.moveto` |
| `/wh teleport <名称>` | 传送到全息图位置 | `wooholograms.command.teleport` |

## 行管理命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh addline <名称> <内容>` | 向末尾添加一行 | `wooholograms.command.addline` |
| `/wh removeline <名称> <行号>` | 删除指定行（行号从 0 开始） | `wooholograms.command.removeline` |
| `/wh setline <名称> <行号> <内容>` | 设置指定行的内容 | `wooholograms.command.setline` |
| `/wh insertline <名称> <行号> <内容>` | 在指定位置插入一行 | `wooholograms.command.insertline` |
| `/wh offset <名称> <行号> <x> <y> <z>` | 设置行偏移量 | `wooholograms.command.offset` |
| `/wh height <名称> <行号> <高度>` | 设置行高度 | `wooholograms.command.height` |

## 页面管理命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh addpage <名称> [内容]` | 添加一个新页面，可指定初始内容 | `wooholograms.command.addpage` |
| `/wh removepage <名称> <页码>` | 删除指定页面（页码从 1 开始） | `wooholograms.command.removepage` |
| `/wh swappage <名称> <页码1> <页码2>` | 交换两个页面的位置 | `wooholograms.command.swappage` |
| `/wh setpage <名称> <页码>` | 设置你当前查看的页码 | `wooholograms.command.setpage` |

## 属性设置命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh setrange <名称> <范围>` | 设置显示范围（格） | `wooholograms.command.setrange` |
| `/wh setinterval <名称> <tick>` | 设置刷新间隔（tick，0=禁用） | `wooholograms.command.setinterval` |
| `/wh setpermission <名称> [权限]` | 设置查看权限，不带权限参数则清除 | `wooholograms.command.setpermission` |
| `/wh setfacing <名称> <模式> <yaw> [pitch]` | 设置朝向模式，详见下方参数说明 | `wooholograms.command.setfacing` |
| `/wh setdoublesided <名称> <true\|false>` | 设置双面显示 | `wooholograms.command.setdoublesided` |
| `/wh setscale <名称> [行号] <x> <y> <z>` | 设置缩放。带行号设置行级，不带设置全息图级 | `wooholograms.command.setscale` |
| `/wh setshadow <名称> [行号] <半径> <强度>` | 设置阴影半径和强度 | `wooholograms.command.setshadow` |
| `/wh setglowcolor <名称> [行号] <颜色\|#RRGGBB\|reset>` | 设置发光颜色 | `wooholograms.command.setglowcolor` |
| `/wh setchroma <名称> [行号] <background\|glow> <true\|false>` | 设置彩虹渐变效果 | `wooholograms.command.setchroma` |

## 动作管理命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh actions <名称> <页码> <点击类型>` | 查看指定页面的动作列表 | `wooholograms.command.actions` |
| `/wh addaction <名称> <页码> <点击类型> <动作类型> [值]` | 添加点击动作，详见下方参数说明 | `wooholograms.command.addaction` |
| `/wh deleteaction <名称> <页码> <点击类型> <索引>` | 删除指定动作 | `wooholograms.command.deleteaction` |

> **行级动作**：以上命令仅作用于页面级动作。若需为单行配置点击动作，请通过 GUI 进入「LineEdit → 行动作管理」操作。

## 工具命令

| 命令 | 描述 | 权限 |
| --- | --- | --- |
| `/wh convert <holographicdisplays\|hd\|cmi\|fancyholograms\|fh>` | 从其他插件导入数据 | `wooholograms.command.convert` |
| `/wh profiler [on\|off\|reset]` | 查看/控制性能分析器 | `wooholograms.command.profiler` |

## 参数说明

### setfacing 朝向模式

| 模式 | 说明 |
| --- | --- |
| `fixed_angle` | 固定角度，需额外指定 yaw 参数（0-360 度），可选 pitch 参数（-90~90 度） |
| `horizontal` | 水平跟随，始终面向玩家水平方向 |
| `vertical` | 垂直跟随，始终面向玩家垂直方向 |
| `all` | 完全跟随，始终面向玩家 |

- `yaw`：水平角度（0-360 度），仅 `fixed_angle` 模式必填
- `pitch`：垂直倾斜角度（-90~90 度），仅 `fixed_angle` 模式可选，不填则保留原值

示例：
- `/wh setfacing spawn fixed_angle 90` — 水平旋转 90°，pitch 保留原值
- `/wh setfacing spawn fixed_angle 90 90` — 水平 90° + 垂直 90°

### 点击类型

| 类型 | 说明 |
| --- | --- |
| `left` | 左键点击 |
| `right` | 右键点击 |
| `shift_left` | Shift + 左键 |
| `shift_right` | Shift + 右键 |

### 动作类型

| 类型 | 说明 | 值参数 |
| --- | --- | --- |
| `message` | 发送消息给玩家 | 消息文本（支持颜色代码） |
| `command` | 以玩家身份执行命令 | 命令（不含 `/`） |
| `console` | 以控制台身份执行命令 | 命令（不含 `/`） |
| `sound` | 播放音效 | 音效名称 [音量] [音调] |
| `teleport` | 传送到指定位置 | x y z [世界] |
| `connect` | 连接到 BungeeCord 服务器 | 服务器名称 |
| `next_page` | 翻到下一页 | 无需 |
| `prev_page` | 翻到上一页 | 无需 |
| `page` | 跳转到指定页 | 页码 |

示例：`/wh addaction spawn 1 left message &a欢迎来到出生点！`
