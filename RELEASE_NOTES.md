# TimeTodo V3.1.1 发布说明

- 版本：`3.1.1+90`（versionName `3.1.1` / versionCode `90`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.1.1`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.1.1`

## 修复：重置后重新开始任务，开始的瞬间倒计时错乱

**现象**：任务重置后重新开始，开始的瞬间任务显示的倒计时会比完整时长多出若干秒（例如 30 分钟任务首帧出现 `00:30:0x`）；在真机掉帧、后台恢复或主线程繁忙时更明显。

**根因**：列表页把秒级 tick 的旧值当作当前时刻——
- V3.1.0 已修复详情页 `_now` 与通知签名，但列表 Hero、下一项 Hero 与任务卡仍使用 `_secondTick.value` 作为 `now`；
- 重置/开始使任务流变化后，首帧重新绘制时仍读取变化前最后一次 tick，把“旧 tick 到开始时刻”的空闲秒数算入倒计时；
- 真机上旧 tick 可能因掉帧/后台滞后数秒，开始瞬间尤其明显。

**修复**：
- Hero / 下一项 Hero / TaskCard 每次重建都读取当前时刻，秒级 tick 只负责触发重建，不再作为时间计算基准；
- `TaskListScreen` 在任务/分组/设置变化以及 App 回到前台（`WidgetsBindingObserver`）时立即刷新 `_secondTick`；
- 列表筛选、逾期判断与页头日期使用当帧时刻；`TaskCard` 支持测试注入时钟；
- 详情页实时 `_now`、通知 `startedAt` 签名与立即刷新保持 V3.1.0 的修复。

**验证**：
- 新增 `test/widget/task_list_start_clock_test.dart`（2 项）；修复前受控测试首帧 1803 秒（>1800）失败，修复后通过；
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：262 / 262 通过；
- `emulator-5554` 录屏确认 3.1.1 首个 running 帧 `剩余 00:29:58` 并逐秒递减；
- 当前环境无物理真机（`adb devices` 仅 emulator-5554），真机复测限制见 `docs/V3.1.1-验证报告.md`；代码已消除对旧 tick 的依赖，连接真机后可按“重置 → 等待数秒 → 开始 → 观察首帧”复核。

## 产物与签名

- `TimeTodo-v3.1.1-release.apk`：68,452,066 bytes（65.3 MB），SHA-256 `C223AF65132834E1DFD0B1B58C8DD8218D6C6D534C6022C2E95813A6D72917D5`。
- `TimeTodo-v3.1.1-release.aab`：64,090,205 bytes（61.1 MB），SHA-256 `D7F6C6DE5C7A267A18ADD6B9F85C30DC521AEB020744B36110B01B7873B0CD08`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- `flutter build apk --release --dart-define=SEED_DEMO=false`；`flutter build appbundle --release --dart-define=SEED_DEMO=false`。
- 纯净 release：首装空数据；APK/AAB 不包含数据库、备份、shared_prefs、keystore 或用户信息。
- 上一版：`3.1.0+89`（V3.1 基线）仍保留在 `release/v3.1.0/` 与 `timetodo-code` 的 `v3.1.0` tag。
