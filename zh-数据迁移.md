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
