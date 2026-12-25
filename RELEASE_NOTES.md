# TimeTodo V3.6.0 发布说明

- 版本：`3.6.0+96`（versionName `3.6.0` / versionCode `96`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.6.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.6.0`

## 本版主题：Token 收尾、启动编排与本地诊断

### 1. Design Token 收尾
- 扩展 `AppTokens`：新增 `AppColors`（transparent/onAccent/warningText/dangerText/allDone/appIconGlow/groupFallback 等 7 个旧值锚点）、`AppTypography`（M3 字级/字重/行高/局部角色）、`AppSizes`（25 个图标/按钮/空态/导航等尺寸）、`AppBorder`（hairline/focused/divider/selected）；补充 AppRadius/AppSpacing/AppMotion/AppOpacity/AppElevation。
- 11 个 UI 文件迁移 377 处 token 引用：version_info_sheet、task_form、day_tasks、group_form、inline_group_dialog、task_card、task_list_builders、backup_screen、task_search、task_notes、home_collapsed_header；范围内 `Color(0x…)`/`Colors.*` 清零（仅主题语义引用），视觉逐值不变，11 张 golden 原样通过。
- 新增 AppColors/AppTypography/AppSizes/AppBorder 与旧值/主题对齐测试（25→33 项）。

### 2. 启动阶段编排与计时（StartupCoordinator）
- 新增 `StartupTimeline` / `StartupCoordinator`：`[TimeTodo][startup] +Xms 阶段 ok (耗时)` 日志、单 Stopwatch、错误隔离、可注入测试。
- 首帧前只保留 ensureInitialized/seed/runApp（+更新检查延迟 override）；`cleanupDownloadedApks` 从首帧前移到首帧后立即并行（不阻塞首帧）。
- 首帧后并行：通知链（NotificationService.init→loadSettings→setEnabled→按需 requestPermissions→repeat sync→reschedule→syncTaskPresence；repeat sync 同时尽早开始）；1.2 秒后延迟并行：autoBackupIfDue、WorkManager init/register；首次更新检查延后 1.5 秒（手动刷新不变，测试默认 0）。
- 失败隔离：通知 init/设置/权限/重排/presence/备份/WorkManager 各阶段独立捕获并记录，不因一项跳过后续其它项；权限仅通知开启时申请。
- 新增 25 项 startup 测试（timeline/coordinator/update delay）；emulator 首启实测日志：first-frame +915ms、notification:ready +1447ms、notification-init 527ms、permission 643ms、reminder:ready +5843ms、presence:ready +8027ms、deferred:done +9240ms（并发/延迟执行，自动备份 7.1s）。

### 3. 本地诊断信息页
- 设置→更新与关于→诊断信息（`setting-card-diagnostics`）：只读、本地、不上传；四组卡片：应用（版本/构建/发布日期/平台/本地日期/本地时间/UTC）、数据库与数据（schemaVersion、任务/分组/重复规则/计时会话、附件引用、7 个查询索引名称）、通知与备份（通知权限/精确闹钟/自动备份/最近自动备份/本地备份数量与最近备份）、更新（更新状态/最新版本/结果来源/缓存时间/发布时间/包大小）。
- 顶部隐私说明；复制诊断信息（纯文本字段，不含附件/备份绝对路径、笔记内容、凭据、更新说明或原始错误）；刷新按钮（不触发更新网络请求）；错误重试；语义合并 label；360dp/1.3x 可滚动且底部复制按钮固定。
- 新增 diagnostics data 14 + screen 10 项测试；emulator 实测（空库）版本 3.6.0/96、DB 6、7 索引、0 任务、7 索引名称等显示正常。

### 4. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**718 / 718 passed**（V3.5.0 661 + 新增 57；11 张 golden 原样通过）。
- `emulator-5554`：V3.6.0 首启 startup 日志完整、诊断页实测；最终纯净首装空数据；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1；更新静态清单/下载链路见验证报告。
- 真机：仍仅 `emulator-5554`，无物理真机；真机回归未完成。

## 产物与签名

- `TimeTodo-v3.6.0-release.apk`：69,683,018 bytes（66.5 MB），SHA-256 `DCD61A3DB897E1E54DB206985D3F3706A949D444690066F9464D4DED1EF8EB73`。
- `TimeTodo-v3.6.0-release.aab`：65,247,423 bytes（62.2 MB），SHA-256 `B0E7C1BD2C3860FC005DB0EBAD4CA51EDCE5C3EA7AF06FF3054B9688280DE74C`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`（release 默认关闭）；首装空数据；历史 v3.1.0–v3.5.0 保留。
