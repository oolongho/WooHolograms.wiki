# 动作与变量

## 动作类型

| 类型          | 描述                   | 示例                                |
| ----------- | -------------------- | --------------------------------- |
| `COMMAND`   | 以玩家身份执行命令            | `COMMAND:spawn`                   |
| `CONSOLE`   | 以控制台身份执行命令           | `CONSOLE:give {player} diamond 1` |
| `MESSAGE`   | 发送消息                 | `MESSAGE:&a你好 {player}！`          |
| `SOUND`     | 播放音效                 | `SOUND:ENTITY_PLAYER_LEVELUP`     |
| `TELEPORT`  | 传送玩家                 | `TELEPORT:world,100,64,200`       |
| `SERVER`    | 连接到其他服务器（BungeeCord） | `SERVER:lobby`                    |
| `NEXT_PAGE` | 下一页                  | `NEXT_PAGE`                       |
| `PREV_PAGE` | 上一页                  | `PREV_PAGE`                       |
| `PAGE`      | 跳转到指定页               | `PAGE:3`                          |

## 点击类型

| 类型            | 描述       |
| ------------- | -------- |
| `ANY`         | 任意点击     |
| `LEFT`        | 左键点击     |
| `RIGHT`       | 右键点击     |
| `SHIFT_LEFT`  | Shift+左键 |
| `SHIFT_RIGHT` | Shift+右键 |

## 内置变量

| 变量                     | 描述      |
| ---------------------- | ------- |
| `{player}`             | 玩家名称    |
| `{player_uuid}`        | 玩家 UUID |
| `{player_displayname}` | 玩家显示名称  |
| `{player_x}`           | 玩家 X 坐标 |
| `{player_y}`           | 玩家 Y 坐标 |
| `{player_z}`           | 玩家 Z 坐标 |
| `{player_world}`       | 玩家所在世界  |
| `{player_health}`      | 玩家生命值   |
| `{player_level}`       | 玩家等级    |

## PlaceholderAPI 变量

| 变量                           | 描述        |
| ---------------------------- | --------- |
| `%wooholograms_count%`       | 全息图总数     |
| `%wooholograms_player_page%` | 玩家当前查看的页面 |
