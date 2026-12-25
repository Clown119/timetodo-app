# TimeTodo V3.2.0 发布说明

- 版本：`3.2.0+92`（versionName `3.2.0` / versionCode `92`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.2.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.2.0`

## 本版主题：稳定性、发布安全、更新链路与体验收口

### 1. AppClock 统一时间源
- 新增 `lib/core/time/app_clock.dart`（`AppClock` / `AppClock.fixed` / `appClockProvider`），列表、详情、时间栏、统计、搜索、导航计数、仓库/命令/备份的 `now` 全部经统一时钟注入；秒/分钟 tick 只触发重建，不再携带旧时刻。
- 新增时间测试：AppClock 15 项（固定时钟、UTC/本地、跨零点/跨年、DST 绝对时长、provider 注入验证等）、列表重置首帧 1800→1799、详情页跨零点与旧 tick 不串时、时间栏明细用同一 clock、统计锚点固定；测试总数 263 → **424**。

### 2. Release fail-safe
- `SEED_DEMO` 默认值改为 `!kReleaseMode`：release 即使漏传 `--dart-define=SEED_DEMO=false` 也不播种示例数据（本版构建未传该 define，首启日志确认 `demo seed disabled for clean release`，数据库四表全 0）。
- 无 `android/key.properties` 时 release 构建不再回退 debug 签名，而是 Gradle 直接失败；已实测移除 key 时 `assembleRelease` 13s 失败并给出中文提示，恢复 key 后正常签名构建。

### 3. 更新链路加固
- 静态清单优先：`https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json`（ETag/If-None-Match，304 复用内存缓存）；清单失败/无合规资产/无 SHA 时回退既有 GitHub Releases 列表/最新 API。
- 资产名约束：只接受 `TimeTodo-v<version>-release.apk`（大小写不敏感）；拒绝 debug/other/旧版本 APK；legacy API 仅回退精确 `app-release.apk`。
- SHA-256：清单含 64 位 sha256，下载后流式校验，不一致删除坏文件并抛出可重试错误；API 回退可读 release 的 `SHA256SUMS.txt` / digest。
- 更新说明用 `MarkdownBody` 全文渲染（标题/列表/加粗，320 高度内滚动，可选中）；新增“上次检查 MM-dd HH:mm”；保留红点、刷新无红点、下载进度、安装权限与错误重试。
- 相关测试 113 项通过（服务 51 + manifest 19 + checksum 22 + provider 6 + screen 10 + red dot 5）。

### 4. 无障碍语义 + 深色/大字体金图
- 底部导航每项增加 `Semantics(button, selected, label)`（含未完成数与“管理，有新版本”）；`UpdateRedDot` 默认语义标签“有新版本”，设置/管理/更新/导航可读。
- 修复两处真实 UI 缺陷：底部导航 2px 溢出（1.0x 即存在，改 ConstrainedBox 随字体增长）；悬浮面板双重拖拽把手（`showDragHandle:false`，只保留 FloatingSheetShell 自己把手）。
- 新增 11 张 golden：版本信息（浅/深/深色 1.3x）、运行中删除确认（深色）、回顾日期弹层（1.3x）、设置页（深色 1.3x）、首页空态/任务列表（浅/深、深色 1.3x 360dp）。Windows 上生成并比对；非 Windows 跳过。

### 5. 首页信息密度、空状态与徽章层级
- 空状态收敛为单一主文案“今天还没有任务” + 唯一“新建任务”按钮；空列表隐藏 FAB；筛选空态保留“查看全部”；仅 Hero 时给“暂无其他待办任务”轻提示并修复筛选空态误判。
- TaskCard 压缩：空副标题行不再渲染、padding/margin 收紧；分组内改用 dense 分组徽章（仍由分组自己的颜色派生、同一 TintedBadge 体系），状态徽章保持标准大小并与分组徽章同一行；完整分组徽章仍用于未分组/搜索/详情。360dp 实测卡片高度：待办 86→62dp、带内容 86→74dp、有开始时间 102→90dp、运行中 122→93dp、已暂停 142→113dp、逾期 112→103dp（−8%～−28%）；1.5x 无溢出。

### 6. 结构性改进
- Repository 拆分：`TaskQueryRepository`、`TaskCommandRepository`、`TaskGroupRepository`、`TaskSettingsRepository`、`TaskRepeatRepository`、`TaskReminderRepository` 6 个窄契约，`TaskRepository` 保留组合接口；新增窄接口 provider 别名。
- 新增 `ReminderGateway` / `NotificationReminderGateway`，仓库经 gateway 调度/取消提醒（默认构造兼容；可注入 fake）；新增 14 项 gateway/契约测试，仓库不再直接调用 `NotificationService`。
- 类型化设置：新增 `SettingKeys` / `SettingDefaults` / `SettingRanges` / `SettingCodec` 与 `TypedSettingsRepository`；设置页、备份、重复规则 horizon/cursor、模板 store 的魔法字符串收口（key 值不变，兼容旧数据）；新增 23 项设置测试。

## 验证摘要

- `flutter analyze`：**No issues found!**；`flutter test --timeout 60s`：**424 / 424 passed**。
- `emulator-5554` 全新安装、首启空数据；`scripts/android-smoke.ps1` PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 更新源实测：详见验证报告（静态清单命中、Markdown 展示、API 回退、最终最新状态；模拟器公网下载约 12% 处中止，SHA-256 由 22 项 checksum 测试覆盖）。
- 真机：当前环境仍仅 `emulator-5554`，无物理真机；真机回归步骤与限制见验证报告。

## 产物与签名

- `TimeTodo-v3.2.0-release.apk`：68,599,610 bytes（65.4 MB），SHA-256 `527F3DA056AFFCF5EA99D43AC60E05999596CEE7D1E658F33DB0E654C968196B`。
- `TimeTodo-v3.2.0-release.aab`：64,279,136 bytes（61.3 MB），SHA-256 `5528F62421C7AF4EE761C9B5A92E96786A6F0D0C3AE39C9C528E002A2A2510D1`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：本版未传 `SEED_DEMO`（默认 release 关闭），首装空数据；APK/AAB 不含数据库、备份、shared_prefs、keystore 或用户信息。
- 历史版本：V3.1.0 / V3.1.1 / V3.1.2 源码 tag 与 release 资产均保留。
