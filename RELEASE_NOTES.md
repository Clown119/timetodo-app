# TimeTodo V3.7.0 发布说明

- 版本：`3.7.0+97`（versionName `3.7.0` / versionCode `97`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.7.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.7.0`

## 本版主题：分页 UI 落地、时间冲突提示与无障碍/Token 收尾

### 1. 分页 UI 接线：全部任务分页浏览页
- 新页面 `AllTasksPagedScreen`（搜索页 AppBar 列表图标 `search-all-tasks-button` 进入）：用 `TaskDao.getTasksPage` 每页 50 条、`countTasks` 统计；已加载 X / 共 N 条；`加载更多`/已加载全部 N 条/加载中禁用；首屏/加载更多/刷新错误重试；下拉刷新回第一页且保留筛选；详情返回按当前已加载范围重载。
- 状态筛选：全部/待办（pending+running+paused）/已完成/已取消/已跳过，带计数；TaskDao 最小扩展 `statuses` 多状态过滤（保留 `status` 兼容）。
- 行含标题、状态徽章、分组徽章（组色）、AppClock 计划时间/时长、无时间段回退；整行 button 语义；点击打开 TaskDetailScreen；不 watch 全量 taskListProvider；360dp/1.3x 无溢出。
- 新增 15 项分页 widget 测试（含首屏 50/55、第二页去重、筛选、错误、刷新、详情返回、不触全量流、360dp/1.3x）+ DAO statuses 1 项 + 搜索入口 1 项；emulator 种子数据实测 29/29 条与各状态计数。

### 2. 任务表单时间冲突提示与计划摘要
- 新纯函数 `time_conflict.dart`：半开区间 `[start,end)`、跨零点、边界相接不算冲突、排除自身、状态过滤（completed/cancelled/skipped 不占用，pending/running/paused 占用可配置）、`totalOverlap`/`coveredOverlap`、无开始/无时长/仅日期计划不提示；29 项单测。
- TaskForm 实时计划摘要卡：标题/时段/时长/分组；有冲突显示 `时间冲突：与 N 个任务重叠，共 X 分钟` + 最多 3 条冲突明细（标题/时段/重叠分钟）+ “仍可保存，冲突仅作提醒”；无冲突显示绿色“该时段暂无冲突”；无时段显示中性提示。非阻塞、不拦截保存；随输入实时更新。
- QuickAdd 解析出具体时段且冲突时在时长 chip 后显示最多 2 条冲突提示；仍可添加。
- 额外修复：TaskForm 底部保存栏在软键盘弹出时被遮挡，现随 `viewInsets.bottom` 上移，键盘上方可点击；收起时布局不变。
- 测试：冲突纯函数 29 + TaskForm 冲突 9 + QuickAdd 4 项；覆盖实时出现/消失、排除自身、状态、相接/跨天、多冲突折叠、360dp/1.3x、键盘弹出保存栏位置；既有 task_form/unsaved/repeat_link/quick_add 回归通过。

### 3. 剩余 Token 与全页无障碍语义细审
- 目标页面/共享件 bare `Colors.*` 清零：settings、diagnostics、manage、group_management、group_form、update、repeat_rule_list、repeat_rule_form、stats_calendar_widgets、app_theme、app_badge、app_bottom_sheet；新增 AppColors.black 与若干 spacing/size/border/opacity 常量逐值迁移；视觉不变。
- 无障碍：设置时间窗/入口卡 hint；诊断刷新/重试/复制 label+语义动作；管理入口动作 hint；分组拖拽把手、更多菜单带分组名、表单颜色色块 button/selected；更新刷新/主操作/取消/展开（expanded+语义切换）；重复规则卡片与暂停/恢复带标题、保存/输入/时间/日期/删除语义；表单保存 hint 等。
- 新增 13 项语义/布局测试（含 update 360dp/1.3x 长说明展开与下载进度行不溢出）；既有 semantics_test 16 项未改通过；11 张 golden 原样通过。

### 4. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**790 / 790 passed**（V3.6.0 718 + 新增 72；11 张 golden 原样通过）。
- `emulator-5554`：V3.7.0 种子数据实测搜索→全部任务页（全部 29/待办 28/已完成 1/已取消 0/已跳过 0，已加载 29/共 29）；最终纯净首装空数据、7 索引、smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1；startup 日志正常。
- 公网 APK 校验：host 端下载 V3.6.0 公网 APK 69,683,018 bytes → SHA-256 完全匹配；V3.7.0 发布后同样校验。模拟器内公网下载 SHA 端到端仍未完成（此前 25s 仅 3%，本轮未重试）；由 checksum 测试覆盖。
- 真机：仍仅 `emulator-5554`，无物理真机。

## 产物与签名

- `TimeTodo-v3.7.0-release.apk`：69,896,158 bytes（66.7 MB），SHA-256 `BC2A5A48B47022D2D41FE268F928CE88BAD68897F8FF8145CDA4E53E1A36C752`。
- `TimeTodo-v3.7.0-release.aab`：65,451,680 bytes（62.4 MB），SHA-256 `FFC92A76270ABCF37201C940987C28EB81D9AFB11A428710EDDC4F7622AA59EB`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`；首装空数据；历史 v3.1.0–v3.6.0 保留。
