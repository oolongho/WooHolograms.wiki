# 行类型与物品参数

## 行类型格式

| 格式                   | 描述                  | 示例                        |
| -------------------- | ------------------- | ------------------------- |
| 普通文本                 | 显示文本内容              | `&a欢迎来到服务器！`              |
| 多行文本                 | 使用 `\n` 换行          | `&a第一行\n&b第二行`            |
| `#ICON:<物品>`         | 显示物品图标（ItemDisplay） | `#ICON:DIAMOND`           |
| `#BLOCK:<方块>`        | 显示方块（BlockDisplay）  | `#BLOCK:STONE`            |
| `#ICON:<CE物品ID>`     | CraftEngine 自定义物品    | `#ICON:simmarket:cash_register` |
| `#BLOCK:<CE方块ID>`    | CraftEngine 自定义方块    | `#BLOCK:simmarket:shelf`  |
| `#HEAD:<类型>:<值>`     | 显示玩家头颅              | `#HEAD:PLAYER:oolongho`      |
| `#HEAD:URL:<Base64>` | 显示自定义皮肤头颅           | `#HEAD:URL:eyJ0ZXh0...`   |
| `#HEAD:HDB:<ID>`     | HeadDatabase 头颅     | `#HEAD:HDB:12345`         |
| `#SMALLHEAD:...`     | 小型头颅显示              | `#SMALLHEAD:PLAYER:oolongho` |
| `#ENTITY:<实体类型>`     | 显示实体                | `#ENTITY:ZOMBIE`          |

> **翻页按钮**：创建普通文本行（如 `&a下一页`），然后在动作管理中添加 `NEXT_PAGE` 或 `PREV_PAGE` 动作即可。

## 行偏移与独立分组

每行可通过 `/wh offset <名称> <行号> <x> <y> <z>` 或 GUI 设置 X/Y/Z 偏移。**X/Z 偏移非零的行会自动从主文本组拆分为独立的渲染组**，拥有独立的 TextDisplay 与 Interaction 实体；Y 偏移不会触发拆分。

利用此特性可实现：

- **错位布局**：将某行 X 或 Z 设为非零值即可横向移出主列
- **瀑布流**：多行递增 X/Z 偏移形成阶梯效果
- **双列结构**：奇偶行分别使用相反符号的 X 偏移形成左右两列

> 同一全息图中所有 X/Z 偏移为 0 的行始终聚合为一组（主组），偏移相同的非零行合并为一组，偏移不同的非零行各自独立成组。

## 物品参数

在 `#ICON` 后可添加参数：

```
#ICON:DIAMOND_SWORD custom-model-data:10000 name:&6传说之剑 glow
```

| 参数                      | 描述        | 示例                        |
| ----------------------- | --------- | ------------------------- |
| `custom-model-data:<值>` | 自定义模型数据   | `custom-model-data:10000` |
| `cmd:<值>`               | 自定义模型数据简写 | `cmd:10000`               |
| `color:<RGB>`           | 皮革颜色      | `color:FF0000`            |
| `name:<名称>`             | 自定义名称     | `name:&6传说之剑`             |
| `lore:<描述>`             | 物品描述      | `lore:&7这是描述`             |
| `glow`                  | 发光效果      | `glow`                    |
| `unbreakable`           | 无法破坏      | `unbreakable`             |

> `name:` 与 `lore:` 的值可包含空格；CE 物品（含 `:` 的 ID）同样可叠加以上参数，参数会覆盖在 CE 物品原有外观之上。

> **参数支持变量**：物品 ID 与全部参数值均支持占位符（需 PlaceholderAPI），如 `#ICON:DIAMOND_SWORD cmd:%server_custom_model%`。变量按全息图的刷新间隔周期替换（详情 GUI按钮 或 `/wh setinterval` 设置，默认 0 = 禁用自动刷新，静态省性能；使用变量建议设为 20 = 1 秒）。`cmd:` 的变量结果必须为整数，否则该参数被忽略。

## CraftEngine 自定义物品/方块

服务器安装 CraftEngine 时，`#ICON:`/`#BLOCK:` 可直接使用其 `namespace:path` 格式的自定义 ID（如 `#ICON:simmarket:cash_register`）。CraftEngine 离线或 ID 未注册时回退原版兜底并在控制台提示一次。命令补全（TabComplete）会自动列出已注册的 CE ID。
