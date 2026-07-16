# 视觉效果

## 朝向模式

| 模式           | 描述                |
| ------------ | ----------------- |
| `fixed`      | 固定朝向指定角度          |
| `horizontal` | 水平方向跟随玩家视角，垂直方向固定 |
| `vertical`   | 垂直方向跟随玩家视角，水平方向固定 |
| `all`        | 完全跟随玩家视角（默认）      |

## 文本对齐

全息图级别的文本对齐设置，所有文本行自动对齐形成统一矩形背景：

| 对齐方式     | 描述      | 效果       |
| -------- | ------- | -------- |
| `LEFT`   | 左对齐（默认） | 短行右侧填充空格 |
| `CENTER` | 居中对齐    | 短行两侧填充空格 |
| `RIGHT`  | 右对齐     | 短行左侧填充空格 |

## 亮度控制

自定义天空光和方块光亮度（0-15）。在没有光源的地方，默认情况下全息图会较暗，可通过设置亮度解决。

```java
holo.setBrightness(new Brightness(15, 15));  // 天空光, 方块光
```

或在 GUI 中通过背景设置界面调整。

## 背景透明度

控制文本背景的透明度，范围为 0-255：

- `0` = 完全透明（不可见背景）
- `128` = 半透明（默认）
- `255` = 完全不透明

## 背景颜色

支持颜色名称和十六进制格式：

| 颜色名称                  | 值       | 颜色名称        | 值       |
| --------------------- | ------- | ----------- | ------- |
| black                 | #000000 | white       | #FFFFFF |
| red                   | #FF0000 | green       | #00FF00 |
| blue                  | #0000FF | yellow      | #FFFF00 |
| aqua / cyan           | #00FFFF | gray / grey | #808080 |
| dark\_red             | #AA0000 | dark\_green | #00AA00 |
| dark\_blue            | #0000AA | dark\_aqua  | #00AAAA |
| dark\_purple / purple | #AA00AA | dark\_gray  | #404040 |
| gold / orange         | #FFAA00 |             |         |

也支持十六进制格式：`#FF0000`、`#00FF00` 等

## 彩虹渐变（Chroma）

背景色和发光色沿 HSL 色轮动态渐变，每帧更新：

```
/wh setchroma <名称> background true     # 全息图级：背景色彩虹渐变
/wh setchroma <名称> glow true           # 全息图级：发光色彩虹渐变
/wh setchroma <名称> 2 background true   # 行级：第2行背景色彩虹渐变
/wh setchroma <名称> 2 glow true         # 行级：第2行发光色彩虹渐变
```

## Display 属性

以下属性支持全息图级统一设置，非 TEXT 行可单独覆盖：

- **缩放**（Scale）：X/Y/Z 三轴独立
- **阴影**（Shadow）：半径和强度
- **发光颜色**（Glow Color）：纯 RGB 值或颜色名
- **亮度**（Brightness）：天空光和方块光
