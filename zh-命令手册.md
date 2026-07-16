# 命令手册

## 基础命令

| 命令                    | 描述          | 权限                            |
| --------------------- | ----------- | ----------------------------- |
| `/wh create <名称>`     | 创建全息图       | `wooholograms.command.create` |
| `/wh delete <名称>`     | 删除全息图       | `wooholograms.command.delete` |
| `/wh copy <名称> <新名称>` | 复制全息图       | `wooholograms.command.copy`   |
| `/wh list [页码]`       | 列出所有全息图     | `wooholograms.command.list`   |
| `/wh info <名称>`       | 查看全息图详情     | `wooholograms.command.info`   |
| `/wh gui [名称]`        | 打开 GUI 管理界面 | `wooholograms.command.gui`    |
| `/wh near [范围]`       | 显示附近全息图     | `wooholograms.command.near`   |
| `/wh reload`          | 重载配置        | `wooholograms.command.reload` |

## 位置命令

| 命令                                 | 描述       | 权限                              |
| ---------------------------------- | -------- | ------------------------------- |
| `/wh movehere <名称>`                | 移动到当前位置  | `wooholograms.command.movehere` |
| `/wh moveto <名称> <x> <y> <z> [世界]` | 移动到指定坐标  | `wooholograms.command.moveto`   |
| `/wh teleport <名称>`                | 传送到全息图位置 | `wooholograms.command.teleport` |

## 行管理命令

| 命令                              | 描述    | 权限                                |
| ------------------------------- | ----- | --------------------------------- |
| `/wh addline <名称> <内容>`         | 添加行   | `wooholograms.command.addline`    |
| `/wh setline <名称> <行号> <内容>`    | 设置行内容 | `wooholograms.command.setline`    |
| `/wh deleteline <名称> <行号>`      | 删除行   | `wooholograms.command.removeline` |
| `/wh insertline <名称> <行号> <内容>` | 插入行   | `wooholograms.command.insertline` |
| `/wh offset <名称> <行号> <偏移>`     | 设置行偏移 | `wooholograms.command.offset`     |
| `/wh height <名称> <行号> <高度>`     | 设置行高度 | `wooholograms.command.height`     |

## 页面管理命令

| 命令                              | 描述     | 权限                                |
| ------------------------------- | ------ | --------------------------------- |
| `/wh addpage <名称>`              | 添加页面   | `wooholograms.command.addpage`    |
| `/wh deletepage <名称> <页码>`      | 删除页面   | `wooholograms.command.removepage` |
| `/wh swappage <名称> <页码1> <页码2>` | 交换两个页面 | `wooholograms.command.swappage`   |

## 属性设置命令

| 命令                                                       | 描述      | 权限                                    |
| -------------------------------------------------------- | ------- | ------------------------------------- |
| `/wh setrange <名称> <范围>`                                 | 设置显示范围  | `wooholograms.command.setrange`       |
| `/wh setinterval <名称> <间隔>`                              | 设置更新间隔  | `wooholograms.command.setinterval`    |
| `/wh setpermission <名称> [权限]`                            | 设置查看权限  | `wooholograms.command.setpermission`  |
| `/wh setfacing <名称> <模式> [角度]`                           | 设置全息图朝向 | `wooholograms.command.setfacing`      |
| `/wh setdoublesided <名称> <true\|false>`                  | 设置双面显示  | `wooholograms.command.setdoublesided` |
| `/wh setscale <名称> [行号] <x> <y> <z>`                     | 设置缩放    | `wooholograms.command.setscale`       |
| `/wh setshadow <名称> [行号] <半径> <强度>`                      | 设置阴影    | `wooholograms.command.setshadow`      |
| `/wh setglowcolor <名称> [行号] <颜色\|#RRGGBB\|reset>`        | 设置发光颜色  | `wooholograms.command.setglowcolor`   |
| `/wh setchroma <名称> [行号] background\|glow <true\|false>` | 设置彩虹渐变  | `wooholograms.command.setchroma`      |
| `/wh enable <名称>`                                        | 启用全息图   | `wooholograms.command.enable`         |
| `/wh disable <名称>`                                       | 禁用全息图   | `wooholograms.command.disable`        |

## 动作管理命令

| 命令                                    | 描述     | 权限                                  |
| ------------------------------------- | ------ | ----------------------------------- |
| `/wh actions <名称>`                    | 查看动作列表 | `wooholograms.command.actions`      |
| `/wh addaction <名称> <行号> <点击类型> <动作>` | 添加点击动作 | `wooholograms.command.addaction`    |
| `/wh deleteaction <名称> <行号> <动作索引>`   | 删除动作   | `wooholograms.command.deleteaction` |

## 工具命令

| 命令                                | 描述                         | 权限                              |
| --------------------------------- | -------------------------- | ------------------------------- |
| `/wh convert holographicdisplays` | 从 HolographicDisplays 导入数据 | `wooholograms.command.convert`  |
| `/wh profiler [on\|off\|reset]`   | 查看/控制性能分析器                 | `wooholograms.command.profiler` |
