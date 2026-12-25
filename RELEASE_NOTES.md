# TimeTodo V3.5.0 发布说明

- 版本：`3.5.0+95`（versionName `3.5.0` / versionCode `95`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.5.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.5.0`

## 本版主题：顶部时间区收起/运行 Hero 吸顶、设计 Token、索引与 CI

### 1. 首页顶部时间区收起 + 运行 Hero 精简吸顶
- 向下滚动任务列表 ≥120px：TodayHeader + TimeHeader + 完整 Hero + 下一项提示收起为紧凑吸顶栏（AppBar 下方、筛选栏上方）；滚回 ≤24px 或点吸顶栏恢复完整头部，并保留当前滚动位置。
- 紧凑栏第一行：日期 + 今日剩余（与 TimeHeader 同一 `remaining_calculator`/时间窗口径，秒级局部 VLB）；第二行：进行中/已暂停任务标题+倒计时；无 active 时显示下一项；空态不出现。
- 防抖动：用 GlobalKey 实测展开头部高度，仅 `maxScrollExtent − 展开头部高度 > 24` 才允许收起；短列表/1.5x 高头部保持展开避免「收起→钳回顶部→立刻展开」。只在跨阈值时 setState。
- 收起态筛选栏保持可见可点，切换筛选自动恢复完整头部；空态/仅 Hero/数据清空复位；无障碍单按钮语义含今日概览/进行中/倒计时/点按展开。
- 实测 390x844：展开头部 274→紧凑栏 48，列表区 468→694（+226）；360x800@1.5x：434→62，列表区 264→636；顶部 offset=0 与既有 5 张 home golden 像素一致（未重生成）。

### 2. 设计 Token 收口
- 新增 `AppTokens extends ThemeExtension<AppTokens>`：23 个语义色（brand/danger/updateRed/success/warning/info/paused/neutral/surface/heatmap 等）+ brightness；`AppTheme.light()/dark()` 注册；`context.tokens` 语法糖 + 未注册回退。
- 同文件集中 `AppSpacing`（4–48）、`AppRadius`（2–28 + badge/field/button/card/dialog/sheet 等别名）、`AppMotion`（120/200/280ms + 曲线）、`AppOpacity`、`AppElevation`。
- 迁移 100 处 token 引用：app_theme、app_badge、red_dot、app_bottom_sheet、urgency_colors、stats 热力图/日历颜色（浅/深逐值保持）、home_shell 颜色/等值动效；未改任何视觉值/尺寸值，全部 golden 通过。
- 新增 25 项 `app_tokens_test`：旧 hex 逐值对齐、深浅主题、ThemeExtension 读取/lerp/copyWith、对比度（danger AA、updateRed 非文字≥3、TintedBadge 前景≥4.8）、共享组件绑定。
- 剩余：全 lib 仅 1 处 `Color(0x…)` 字面量（version_info 光晕）与少量 `Colors.*`（表单/删除图标/task_card/白黑锚点）；字体字号/几何等未纳入，后续可继续。

### 3. Drift 查询索引 + 分页查询基础
- 索引（幂等 `CREATE INDEX IF NOT EXISTS`，schemaVersion 保持 6、表结构不变）：保留 repeat_occ，新增 task_records(status/start_time/planned_date/group_id/sort_order) 与 task_session_records(task_id)。onCreate + beforeOpen（既有 v6 库下次打开补齐）+ onUpgrade 调用。
- 分页 API（未接 UI）：`TaskDao.getTasksPage({limit=50, offset=0, sort, status, plannedDateFrom, plannedDateTo})`（limit 上限 200、负值归零；多排序键 + id 稳定兜底）、`countTasks(...)`、`countTasksByStatus()`；`TaskPageSort` 四种。
- 测试：新增 12 项（索引 4 + 分页 8），迁移测试扩展；`EXPLAIN QUERY PLAN` 验证 status/start_time/planned_date/group_id/sort_order/session.task_id/repeat 查询走索引；既有 v6 文件 DB 删除新索引后重开自动补齐。
- 说明：当前首页仍全量取任务后内存排序；分页排序是稳定 sortOrder/id 等顺序，与 sortTasks 的 running/暂停/时间分组顺序不同，接 UI 前需扩展排序键。

### 4. CI：格式检查 + Windows Golden Job
- Linux `analyze-and-test` 增加 `dart format --output=none --set-exit-if-changed lib test`。
- 新增 `golden-windows`（windows-latest）运行 `flutter test test/golden`：Linux 仍跳过 golden，由 Windows job 负责验证 11 张 golden（使用 Windows 微软雅黑）。

### 5. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**661 / 661 passed**（V3.4.0 612 + 新增 49；11 张 golden 全部原样通过，无重生成）。
- `emulator-5554`：V3.5.0 最终落盘 7 个索引（user_version 6）；种子数据实测向下滚动→紧凑吸顶栏（日期/今日剩余/进行中标题+倒计时）、点按恢复完整头部；最终纯净首装空数据、smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 真机：仍仅 `emulator-5554`，无物理真机；真机回归未完成。

## 产物与签名

- `TimeTodo-v3.5.0-release.apk`：69,502,494 bytes（66.3 MB），SHA-256 `DC65912A142AFEBC8B5E90F0ABD78477C3C541A7B5334F9C874ADE40F77F6C5A`。
- `TimeTodo-v3.5.0-release.aab`：65,050,528 bytes（62.0 MB），SHA-256 `E405DD2ED56F3047BC5B882D7FE88F6A0303338C550A374F28272D94EF60E72F`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`（release 默认关闭）；首装空数据；历史 v3.1.0–v3.4.0 保留。
