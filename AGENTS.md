# 工作流规范

1. **完成后必须测试**
   - 每次修改 `崩解世界.html` 后，必须提取 `<script>` 执行 `node --check` 语法检查，并运行回归测试脚本（覆盖受改动的英雄机制、装备被动、数值、UI 布局与评分等）。
   - 未通过测试不得提交或推送。

2. **测试通过后必须自动提交并推送**
   - 同步本地 `崩解世界.html` 至仓库 `game/index.html`。
   - 执行 `git add`、`git commit`（提交说明使用中文概括改动）。
   - 自动推送到以下两个远端分支：
     - **fork (`origin/main`)**：`https://github.com/qclaw5/WorldCollapse-PowerRestorer`
     - **上游 (`upstream/main`)**：`https://github.com/jc007cyber/Games-WorldCollapse-PowerRestorer`
   - 若本地代理 `127.0.0.1:7890` 未开启，使用 `git -c http.proxy=` 直连推送。
   - 汇报时注明 commit hash、改动范围、测试输出（如未做浏览器实机运行需明确说明）。
