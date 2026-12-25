# TimeTodo V3.8.0 发布说明

- 版本：`3.8.0+98`（versionName `3.8.0` / versionCode `98`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.8.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.8.0`

## 本版主题：顶部栏一致、TalkBack 收尾与新页面 Golden 覆盖

### 1. 顶部栏标题/样式一致性
- 三个主 Tab 的 AppBar 标题与底部导航 / NavigationRail 标签完全一致：**今日 / 回顾 / 管理**（此前 Home 显示 TimeTodo、回顾页显示“统计”）。
- 新增 `S.pageTodayTitle/pageReviewTitle/pageManageTitle`（同源 nav 常量）；`S.appTitle=TimeTodo` 保留作品牌/版本/诊断；`S.statsTitle` 保留为“统计”（仅 sheets golden 背景使用，未改）。
- 沿用 AppBarTheme 同一 titleTextStyle/56 高度；搜索 action、角标/红点、rail 语义均保留；新增 4 项 top_bar_title_consistency_test（窄屏/宽屏/1.3x/样式同源）。
- 5 张 task_list golden 因 AppBar 文案 TimeTodo→今日 重生成；sheets/settings 等其余旧金图未变。

### 2. TalkBack / 语义收尾
- 更新页：`MarkdownBody(selectable:true)` 改为 `SelectionArea` + 非 selectable Markdown：不再产生 isTextField/isReadOnly 节点，版本卡头部成为独立 label，更新说明逐段作为普通文本可读（隐藏 `•` 项目符号）；长按选择/复制保留（测试验证 Copy 写剪贴板）。
- 冲突提示：TaskForm / QuickAdd 的 `TimeConflictCard` 新增 liveRegion 摘要（只播报“时间冲突：与 N 个任务重叠，共 X 分钟”），明细/“仍可保存”为普通非 live 子节点；无冲突不产生 live 节点。
- 全部任务分页页：摘要/已加载全部为 liveRegion（完成事件只有一个 live 变化），加载更多中为单节点“正在加载更多任务”，错误提示 liveRegion + hint；刷新纯图标按钮 label/hint/禁用态；解决旧“加载中…/加载中…”重复朗读。
- 搜索页清除搜索/全部任务入口、QuickAdd 关闭按钮：label+hint；新增 `semantics_v38_test` 12 项（更新页无 isTextField、正文/头部分离、SelectionArea Copy；liveRegion 出现/变化/消失；加载/错误/到底语义；搜索图标语义点击）。

### 3. 新页面 Golden 覆盖（+15 张，共 26 张）
- `diagnostics_golden_test`：5 张（light 390x844、dark、滚动到底、390x1560 全览、360x640@1.3x；固定 AppClock + fake DiagnosticsSnapshot；诊断 detail 等宽字体 helper 仅测试用）。
- `all_tasks_paged_golden_test`：6 张（light/dark、1.3x 窄屏、加载更多后“已加载全部 8 条”、待办筛选、已跳过空筛选；NativeDatabase.memory 8 条种子、pageSize=4、固定 AppClock）。
- `time_conflict_card_golden_test`：4 张（4 冲突折叠为 3 条+另有 1 项、合并重叠 1h30m；light/dark/1.3x 窄屏；无冲突绿色态）。
- 新增 golden 专用 helper `golden_mono_font.dart`（仅诊断页字体，不改 lib 样式）；所有新 golden 沿用 `isGoldenPlatform` Windows 门控。

### 4. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**821 / 821 passed**（V3.7.0 790 + 新增 31；goldens 26 张全通过，其中 5 张 task_list 因标题重生成、15 张新增）。
- `emulator-5554`：V3.8.0 首装实测主页标题“今日”、回顾页标题“回顾”、底部导航一致；最终纯净首装空数据、7 索引、smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- SHA 端到端：模拟器内公网下载仍未完成（上一轮 25s 3%）；本轮构建 3.7.0 标识验证包再次尝试；host 端将实测下载 V3.8.0 APK 并核对 SHA。详见验证报告。
- 真机：仍仅 `emulator-5554`，无物理真机。

## 产物与签名

- `TimeTodo-v3.8.0-release.apk`：70,502,366 bytes（67.2 MB），SHA-256 `C1ACAD22DB4A2DB4C4AA0FCC00AE0407C7DFD5D62BA8677CB468A297C1BCAB7B`。
- `TimeTodo-v3.8.0-release.aab`：65,934,911 bytes（62.9 MB），SHA-256 `71E251750177B071867432CC818E0B7863CB96DE2C2B6FFBEA810981D30B29E8`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`；首装空数据；历史 v3.1.0–v3.7.0 保留。
