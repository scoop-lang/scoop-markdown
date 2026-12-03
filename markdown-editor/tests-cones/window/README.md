# 编辑器应用窗口回归

这个 macOS Cone 验证完整应用的工具栏、原生菜单、自动换行与多文档窗口。`application`、`platform` 是指向应用源码的相对符号链接，测试直接编译当前实现，不复制另一份应用逻辑。测试使用独立临时文稿和最近文件记录，退出后清理。

从仓库根执行，依赖路径与应用本身相同：

```sh
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" check markdown-editor/tests-cones/window --tests --release
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" test markdown-editor/tests-cones/window --release --no-run
~/.scoop/bin/scoop --sysroot "$SCOOP_EDITOR_SDK" bundle \
  --executable target/aarch64-apple-darwin/release/scoop.examples/markdown-application-window/tests/markdown-application-window \
  --target aarch64-apple-darwin \
  --config markdown-editor/tests-cones/window/Bundle.toml \
  --output-dir /tmp/scoop-markdown-application-app --format app
mkdir /tmp/scoop-markdown-application-events
open -n -W --env SCOOP_TEST_RUN_DIR=/tmp/scoop-markdown-application-events \
  '/tmp/scoop-markdown-application-app/aarch64-apple-darwin/prebuilt/org.scoop.tests.markdown-application/app/Scoop Markdown Application Verification.app' \
  --args --scoop-test-filter formattingMenusToolbarAndWrappingFollowTheActivePane
cat /tmp/scoop-markdown-application-events/events.jsonl
```

窗口用例在独立进程中串行运行，每次使用新的事件目录。用 `writingAndExportingInTheCenteredWorkspace` 验证居中正文、大纲、窄窗口搜索及系统保存面板导出；用 `droppingFilesAndPastingASystemImageInsertsSavedAttachments` 验证系统拖图／粘贴；用 `openingRelativeLinksReusesDocumentsAndPositionsChineseAnchors` 验证文稿与浏览器交接。另有窗口复用、快捷输入和进程中断恢复用例。核对 `begin`、空失败列表的 `end` 和最终 `complete`。
