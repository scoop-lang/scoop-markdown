# 三模式 Markdown 编辑器

查找栏可切换“正文／源码”，替换明确作用于源码。富文本将 `==重点==` 显示为可选中和复制的高亮文字。

在富文本中按住 Command（Windows 和 Linux 使用 Ctrl）点击相对链接或网页。带锚点的 Markdown 链接会定位到目标文稿。拖入 PNG／JPEG 或粘贴截图会将图片保存到文稿旁的 assets 目录，未命名文稿的图片会随首次保存移入目标目录。

保存前会检查磁盘内容是否被其他程序修改或删除。冲突时可重新载入、另存、确认覆盖或取消。已修改的文稿在应用数据目录定期写入恢复草稿，重新启动时可选择恢复或丢弃。富文本和双栏右侧支持键入标题、列表、引用、粗体、斜体和行内代码标记。

无参数启动会新建空白文稿，也可在命令行传入已有文件。主窗口默认进入所见即所得模式，正文居中，单栏最多宽 820 个逻辑像素，双栏填满可用空间。标题栏提供大纲、打开、查找、保存和更多操作，底部可以切换模式并查看保存状态和光标位置。显示菜单或更多菜单可展开格式工具。大纲默认收起，展开后可点击标题跳转。

源码、所见即所得和双栏模式支持右侧只读、源码锚点滚动同步、可调栏宽、共享撤销／重做，以及保存按钮／Cmd-S。保存接受当前组合后写出同一份源码快照；纯模式切换和预览不重排 Markdown。Cmd-Alt-1／2／3 切换模式；更多菜单集中撤销／重做、替换、行列定位、折叠和双栏设置。查找栏只在使用时出现，行列定位使用小型对话框。

正文原生交互默认开启：右键／长按打开系统菜单，选区可以拖动或拖出，文本和 URL 可拖入；触摸选择、选区端点、惯性滚动与回弹共用文档视口，滚动条遵循系统显示与减少动画偏好。源码与富文本面分别提供无障碍名称、内容、选区和操作，右侧只读时保留复制与选择。使用 [interactions.md](../examples/interactions.md) 可集中验证这些行为，步骤见[交互验证](../docs/INTERACTIONS.md)。

“文件”菜单提供新建、打开、最近打开的文件、清除菜单、保存、另存为和关闭。新建使用独立窗口；打开文件时优先复用发起操作的未保存、未修改、空白窗口，其次复用其他满足条件的窗口，没有可复用窗口时再新建。编辑后撤销到空白的文档仍算已修改，不会被替换；读取失败保留原文档。各窗口分别保留编辑状态和撤销历史，重复打开同一路径时激活已有窗口。未命名文档首次保存、以及“另存为”使用系统保存面板；取消或写入失败保留原路径与未保存内容。“窗口”菜单可最小化、缩放及切换文档。

| 操作 | macOS 快捷键 | Windows／Linux 快捷键 |
| --- | --- | --- |
| 新建 | Cmd-N | Ctrl-N |
| 打开 | Cmd-O | Ctrl-O |
| 保存 | Cmd-S | Ctrl-S |
| 另存为 | Cmd-Shift-S | Ctrl-Shift-S |
| 关闭文档 | Cmd-W | Ctrl-W |
| 退出应用 | Cmd-Q | Ctrl-Q |

关闭或退出前若有未保存修改，会询问保存、不保存或取消；取消或保存失败中止关闭。退出时逐一处理文档窗口。macOS 关闭最后一个窗口后仍可通过应用菜单新建、打开或退出；Windows／Linux 关闭最后一个文档窗口后退出。

最近文件保留十个成功打开或保存的路径，去重后按最近使用排序，重启后仍可使用。清除菜单只清除记录。记录位置分别为 macOS 的 `~/Library/Application Support/Scoop Markdown Editor/recent-files.json`、Windows 的 `%LOCALAPPDATA%/Scoop Markdown Editor/recent-files.json`、Linux 的 `$XDG_STATE_HOME/scoop-markdown-editor/recent-files.json`（默认 `~/.local/state`）。

文件面板或读写失败会显示错误并保留当前文档，编辑菜单的可恢复错误也留在所属窗口。不可恢复的 UI／应用错误会按正常退出流程释放资源，向标准错误报告原因和可用的异常栈，以非零状态结束；操作和清理同时失败时保留两者。需要排查堆栈时可用 `scoop run markdown-editor --release --enable-stack-trace` 启动。

源码栏显示物理行号及 Markdown 标记高亮，代码 token 沿用语言高亮。Enter 保留空格／Tab 缩进；在已识别、尚无正文的未闭合围栏首行末尾补出结束围栏。输入括号可包裹选区或自动配对，键入自动补出的右括号会越过它，空配对可一次退格删除。辅助操作可撤销；粘贴和输入法组合保持原文。宿主通过 MarkdownSourceOptions 分别控制 lineNumbers、autoIndent、autoPairs、autoFences。

打开「显示格式工具」后，所见即所得模式及双栏右侧编辑时显示标题级别下拉、粗体、斜体、删除线、行内代码按钮和 Aa 更多格式菜单；活动窗格切到源码时隐藏这些控件。标题下拉包含正文与 1—6 级标题，并显示当前级别。右键原生菜单也包含文字格式、嵌套的“标题”子菜单、引用、列表和代码块。对应文字格式快捷键为 Cmd-B、Cmd-I、Cmd-Shift-X、Cmd-E。格式操作支持跨块选区；无选区时控制后续键入，不产生空标记。菜单显示混合状态，只读时禁用修改。链接／图片打开文字／替代文字、地址和标题面板，可插入、修改或移除当前目标；取消不改变文档。图片 URI 相对当前文件解析，编辑器沿用本地图片适配展示，文件保存／上传由宿主应用提供。

Cmd-V 在富文本栏优先使用剪贴板 Markdown，其次把 HTML 转成 Markdown，最后按普通文字插入；段落、文字格式、链接、列表和普通表格可转换，无法表示的结构保留原 HTML。一次粘贴可独立撤销，组合文字先提交。源码栏默认原样粘贴 Markdown／普通文本；应用菜单可通过 viewState.executeClipboard(MarkdownClipboardCommand.PasteHtml) 显式导入 HTML。此示例沿用默认快捷键，没有额外的粘贴菜单。

Aa 菜单中的段落与标题、列表、表格子菜单可转换标题／段落，增减引用，改变列表类型和层级，插入代码块、分隔线与表格，并增删表格行列、设置列对齐。Cmd-0／1…6 对应段落／标题；菜单关闭后执行命令并返回编辑器，修改使用同一撤销历史。新增代码块直接进入局部源码编辑。

顶部查找按钮、更多菜单中的替换，或 Cmd-F／Cmd-Alt-F 打开原生全文查找栏，提供大小写、整词和正则选项。查询字段 Enter／Shift-Enter、Cmd-G／Cmd-Shift-G 前后跳转；Escape 在组合结束后返回编辑区域。Replace 修改当前匹配，Replace all 一次修改所有匹配并共用文档撤销；只读栏禁用替换。正则替换支持 `$1`、`${name}`、`$$`。搜索包含原始 Markdown 的标记和目标 URI，不展开外部 include；高亮与滚动使用同一源码映射。

以下命令中的 `SCOOP_EDITOR_SDK` 指向已安装的配套 SDK 根目录，包含 `bin/` 和 `lib/`。本机验证构建位于 `target/editor-sdk`。如果现有工具链早于窗口库的图像接口，可在 macOS arm64 上从配套源码构建所需库。先将 `SCOOP_BASE_SDK` 设为已安装的同目标开发 SDK，`SCOOP_SOURCE` 设为配套的 Scoop 源码检出目录。[Scoop 配套提交](https://github.com/scoop-lang/scoop/commit/8df77aacd)

```sh
export SCOOP_EDITOR_SDK="$PWD/target/editor-sdk"
mkdir -p "$SCOOP_EDITOR_SDK" target/editor-sdk-build
cp -cR "$SCOOP_BASE_SDK/." "$SCOOP_EDITOR_SDK/"
(
set -e
for lib in scoop.window scoop.surface scoop.ui scoop.ui.style scoop.ui.style.shadcn scoop.ui.style.macos scoop.ui.component scoop.icons.lucide; do
  "$SCOOP_EDITOR_SDK/bin/scoop" build "$SCOOP_SOURCE/sysroot/src/$lib" \
    --sysroot "$SCOOP_EDITOR_SDK" --release --target aarch64-apple-darwin \
    --target-dir "$PWD/target/editor-sdk-build/$lib" --lockfile "$PWD/target/editor-sdk-build/$lib.lock" \
    -o "$SCOOP_EDITOR_SDK/lib/aarch64-apple-darwin/$lib.slib"
done
)
```

```sh
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" run markdown-editor --release
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" run markdown-editor --release -- /absolute/path/document.md
```

可选参数与预览示例相同：`--mermaid /path/to/mmdc`；`--mathjax /path/to/node /path/to/@mathjax/src /path/to/rsvg-convert`。工具由用户预先配置；Mermaid 以扩展图像块显示，源码围栏保留。普通本地 PNG／JPEG 使用文件 URI 解析。

“显示”菜单及更多菜单提供“自动换行”，默认开启。开启时源码、普通段落、标题、列表、引用、长代码行和宽表格按窗格宽度折行，不显示横向滚动条；关闭后普通文字和代码按自然宽度排版，超宽内容及表格可以横向滚动。段落边界和 Markdown 硬换行保留。设置同时作用于双栏及右侧只读预览，只改变显示，不改写 Markdown 或产生撤销记录。内容纵向溢出时显示可拖动的滚动条，点击轨道可翻页。正文区域显示系统 I 型鼠标光标，滚动条及正文外恢复缺省光标。

`Cone.toml` 已通过 `[tool.bundle].config` 引用 `Bundle.toml`，其中包含应用标识、显示名称、版本、描述、项目地址、图标、双许可文件和发布者。图标源文件为 `packaging/icon.svg`，修改后用 `rsvg-convert -w 1024 -h 1024 markdown-editor/packaging/icon.svg -o markdown-editor/packaging/icon.png` 更新供各平台打包使用的 PNG。以下命令从仓库根运行，自动构建 release 程序并生成 macOS app；示例目标为 Apple Silicon：

```sh
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" bundle markdown-editor --format app --output-dir target/app
open -n 'target/app/aarch64-apple-darwin/release/org.scoop.examples.markdown-editor/app/Scoop Markdown Editor.app' \
  --args /absolute/path/document.md
```

也可以打包已有的可执行文件：

```sh
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" build markdown-editor --release
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" bundle \
  --executable target/aarch64-apple-darwin/release/scoop.examples/markdown-editor/markdown-editor \
  --target aarch64-apple-darwin \
  --config markdown-editor/Bundle.toml \
  --output-dir target/app --format app
open -n 'target/app/aarch64-apple-darwin/prebuilt/org.scoop.examples.markdown-editor/app/Scoop Markdown Editor.app' \
  --args /absolute/path/document.md
```

在对应目标和宿主上，同一项目配置支持 `--format deb`、`--format rpm`、`--format appimage`、`--format nsis` 和 `--format msi`。Linux 声明 GTK 4.18／libadwaita 1.4 运行依赖及 TextEditor 分类；Windows 使用 GUI subsystem、Per-Monitor V2 DPI manifest、每用户安装和固定 MSI upgrade-code。打包工具依赖由用户预先安装，参见 [scoop-bundle 说明](https://github.com/scoop-lang/scoop/blob/main/tooling/scoop-bundle/README.md)。macOS 默认采用 ad-hoc 签名；正式分发所需证书在 Bundle.toml 中另行配置。

应用参数仍传入同一 main；直接双击 app 或不传文件参数会打开未命名空白文档，通过“打开…”选择已有文件。上面的 `open` 命令也可省略 `--args` 及文件路径。应用不自动安装图像工具。

普通段落、标题和表格单元格支持富文本输入、跨块替换与格式操作，Enter／Tab 可操作列表和表格。点击代码、公式、Mermaid 或自定义指令可在当前栏打开局部源码面，Done／Escape 返回。代码面额外提供 Language / info、Apply 和 Copy code；Enter 也可提交完整信息字段，语言与属性均可编辑，复制只取代码正文，修改和撤销仍共享文档历史。代码高亮覆盖预览、源码和局部源码，未知语言显示原文；公式与 Mermaid 继续沿图像扩展展示。

其余功能与性能验收见[实施记录](../docs/markdown/PROGRESS.md)；源码栏可以编辑所有内容。本文件锚点由编辑器定位，其他链接由示例显示目标，实际打开行为由宿主决定。

侧栏按钮显示／隐藏虚拟标题列表，顶部左右箭头提供后退／前进。Cmd-L 或更多菜单的“前往行”打开定位对话框，输入 `12:3` 后 Enter 跳转，Escape 返回编辑栏。大纲、[TOC] 和本文件锚点共用源码导航历史，切换模式或只读不会改变原文；[TOC] 内容由预览派生，保存继续保留原指令。

标题和 front matter 首行旁的三角按钮同步折叠两栏；代码围栏只在源码栏折叠。更多菜单提供当前区域及全部折叠／展开，可用键盘访问。展开父标题保留子标题的折叠；搜索和导航会展开目标。正在组合的文字不能被收起，边界删除先展开隐藏内容，所有折叠操作都保留原文件与撤销历史。

界面已用 `~/.scoop` 工具链完成格式化、release 检查、构建及 macOS app 打包，并在原生窗口验证三种模式、空文稿输入、大纲显隐、查找高亮、定位、格式与链接面板，以及撤销／重做和保存。定位与链接面板快速关闭后立即打开查找，焦点仍进入查询框；侧栏显隐后可以继续输入。交互验证使用独立文稿，保存后确认源码内容恢复。

文件管理补充验证包括 8 项参数、文档保存／复用与最近记录测试，以及 macOS app 的无参数启动、菜单新建／打开、另存为、最近文件重开与清除、窗口切换、保存后关闭及退出确认。不存在的启动文件会提示错误并保留可用的空白窗口，随后仍可打开其他文稿；非法参数以状态码 1 结束。Windows／Linux 的本次原生交互尚未实测。

[应用窗口回归](tests-cones/window/README.md) 另外验证格式工具栏随活动窗格显隐、标题下拉与原生格式子菜单实际修改正文及撤销、源码／长代码／宽表格自动换行，以及多文档打开时的空窗口复用与标题更新。真实触控板手感和 VoiceOver 朗读按[交互步骤](../docs/INTERACTIONS.md)人工确认。


剪贴板图像需要包含 `Clipboard.readPng()` 的 Scoop 窗口库。此次本地验证使用 [Scoop 的配套提交 8df77aacd](https://github.com/scoop-lang/scoop/commit/8df77aacd)，在同一目标 SDK 中构建窗口、surface 和 UI 库后编译应用。

从「文件 → 导出 HTML…」可为当前文稿生成带 UTF-8 声明的独立页面，导出到不同目录会调整图片及链接的相对地址，未命名文稿的新图片会写入导出目录旁的 assets。「编辑 → 格式化文稿」统一列表前缀和结构换行，一次撤销可恢复原文和选区。
