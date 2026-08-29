# 数据迁移

## DecentHolograms 配置兼容

WooHolograms 支持读取 DecentHolograms 的配置文件格式，方便从 DH 迁移：

- 首次启动时自动检测 `plugins/DecentHolograms/holograms/` 目录下的 `.yml` 文件
- 自动将 DH 格式数据迁移到 `plugins/WooHolograms/holograms/` 目录
- 迁移后使用 WooHolograms 原生格式存储，后续编辑自动保存为新格式
- 支持读取 DH 的 kebab-case 键名（如 `facing-direction`）和 WH 的 camelCase 键名（如 `facingDirection`）

## DecentHolograms API 兼容

WooHolograms 内置了 DecentHolograms API 兼容层，通过 `provides: DecentHolograms` 声明和同包名同类名委托模式实现。

**当服务器未安装 DecentHolograms 时**，依赖 DH API 的插件会自动使用 WooHolograms 作为后端，无需修改任何代码。

覆盖的 DHAPI 方法：

- 创建/删除全息图
- 页面操作（添加/插入/删除/获取）
- 行操作（添加/插入/设置/删除/获取）
- 传送全息图
- 显示/隐藏全息图

## HolographicDisplays 导入

使用 `/wh convert holographicdisplays`（别名 `hd`）导入：

- 扫描 `plugins/HolographicDisplays/` 目录下的 `.yml` 文件
- 自动解析 HD 格式的全息图位置和文本内容
- 名称冲突时自动跳过并提示
- 不支持 HD 3.x 数据库文件（会提示）

## CMI 导入

使用 `/wh convert cmi` 导入：

- 读取 `plugins/CMI/Saves/holograms.yml`（回退 `plugins/CMI/holograms.yml`）
- 自动跳过 CMI 生成的翻页按钮全息图（`#>` / `#<` 结尾）
- `!nextpage!` 分页符自动分割为多页，每页添加翻页动作
- `ICON:` 行自动转换为 `#ICON:` 格式

## FancyHolograms 导入

使用 `/wh convert fancyholograms`（别名 `fh`）导入：

- 读取 `plugins/FancyHolograms/holograms.yml`（仅支持 v2 格式，v1 旧格式会提示不支持）
- TEXT / ITEM / BLOCK 三种类型自动转换：ITEM 取材质转为 `#ICON:` 行，BLOCK 转为 `#BLOCK:` 行
- 缩放、平移、阴影、朝向、亮度、可见距离、对齐、背景色、更新间隔等属性自动映射
- `PERMISSION_REQUIRED` 可见性保留原权限节点 `fancyholograms.viewhologram.<名称>`，已授权限无缝迁移
- 无法映射的属性（文本阴影、穿透显示、NPC 关联、物品 meta 等）自动忽略并在控制台提示
- 名称冲突或非法名称自动跳过，结束显示成功/跳过/失败统计
