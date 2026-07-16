# 行类型与物品参数

## 行类型格式

| 格式                   | 描述                  | 示例                        |
| -------------------- | ------------------- | ------------------------- |
| 普通文本                 | 显示文本内容              | `&a欢迎来到服务器！`              |
| 多行文本                 | 使用 `\n` 换行          | `&a第一行\n&b第二行`            |
| `#ICON:<物品>`         | 显示物品图标（ItemDisplay） | `#ICON:DIAMOND`           |
| `#BLOCK:<方块>`        | 显示方块（BlockDisplay）  | `#BLOCK:STONE`            |
| `#HEAD:<类型>:<值>`     | 显示玩家头颅              | `#HEAD:PLAYER:oolongho`      |
| `#HEAD:URL:<Base64>` | 显示自定义皮肤头颅           | `#HEAD:URL:eyJ0ZXh0...`   |
| `#HEAD:HDB:<ID>`     | HeadDatabase 头颅     | `#HEAD:HDB:12345`         |
| `#SMALLHEAD:...`     | 小型头颅显示              | `#SMALLHEAD:PLAYER:oolongho` |
| `#ENTITY:<实体类型>`     | 显示实体                | `#ENTITY:ZOMBIE`          |
| `#NEXT`              | 下一页按钮               | `#NEXT 下一页`               |
| `#PREV`              | 上一页按钮               | `#PREV 上一页`               |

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
