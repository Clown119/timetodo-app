# TimeTodo V3.10.4 发布说明

- 版本：`3.10.4+104`（versionName `3.10.4` / versionCode `104`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.4`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.4`

## 本版主题：修复 ColorOS 真机桌面图标角标消失

### 问题
- ColorOS 真机：有进行中/已暂停任务、通知栏常驻通知正常；系统“桌面角标”开关已开；但桌面 TimeTodo 图标的数字/红点角标消失。
- 用户反馈最近正常为 V3.9 或更早，之后通过应用内检查更新覆盖升级。

### 排查结论
- 角标原生实现（`MainActivity.setLauncherBadge`，含 ColorOS 16 `setAppBadgeCount`）自 V3.1.0 以来未改；V3.10.x 除 V3.10.3 的通知服务测试缝外只改了 token/无障碍/测试，未直接改角标逻辑。
- 定位到确定的潜伏缺陷：
  1) `requestPermissions(BADGE_DIGITAL, 5522)` 在 `Thread { setLauncherBadge(count) }` 后台线程中被调用；`Activity.requestPermissions` 必须在主线程发起，异常被吞掉 → 自动申请角标权限一直无效；
  2) SharedPreferences `requested=true` 只写一次且永不重置 → 应用更新（ColorOS 重置角标授权）后不再申请；
  3) 无 `onRequestPermissionsResult`/`onResume` 补发：首次调用在授权前失败后，Dart `_lastNativeBadgeCount` 缓存会跳过数量未变的补发；`setAppBadgeCount` 失败也未标记重试。
- 与反馈吻合的解释：V3.9 或更早时 BADGE_DIGITAL 授权仍在，角标正常；V3.10 应用内升级后 ColorOS 侧角标授权状态变化，旧代码的自动申请/重试无效，角标消失（ColorOS 真机日志无法直接取得，无法 100% 确认系统侧重置动作）。

### 修复
- **主线程申请**：新增 `ensureBadgePermissionIfNeeded()`（主线程，仅在有窗口焦点、未完成数 >0 时申请，避免与启动通知权限弹窗冲突）；从 MethodChannel 主线程处理器、`onWindowFocusChanged`、`onResume` 调用。
- **每个 versionCode 申请一次**：`requested_version_code` 取代一次性 `requested`；覆盖升级后重新获得申请机会；保留旧 `requested` 兼容。
- **授权后立即补发**：`onRequestPermissionsResult`（5522）授权成功 → 立即重发 `lastBadgeCount`；`onResume` 时若已授权或上次失败 → 重发；失败（如 `setAppBadgeCount` 抛错）→ `badgeNeedsRetry=true` 待重试。
- **Dart 回前台强制重发**：`NotificationService.requestBadgeResync()` 清角标缓存；`app.dart` `resumed` 时重新 `syncTaskPresence`；回归测试「requestBadgeResync：数量未变也强制重发一次桌面角标」。
- 角标广播/ContentProvider 仍在**后台线程**执行，保留 v2.43 对前台通知延迟的优化（只把权限申请移到主线程）。
- 新增日志：`request badge permission version=N`、`badge permission result granted=...`；原有 `set oplus badge count` 日志保留，可用 logcat 确认。

### 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**1013 / 1013 passed**（V3.10.3 1012 + 新增角标补发回归 1）；golden 26/26 含在套件中。
- `emulator-5554`（Android 13）覆盖安装 V3.10.4（保留 seed 数据）：日志出现 `request badge permission version=104` → `badge permission result granted=false`（Pixel 无 ColorOS 权限/Provider）→ `set oplus badge count failed: 20 Unknown authority com.android.badge`；HOME 后再回前台出现两次 `set oplus badge count failed: 20`（原生 onResume 与 Dart 强制补发），无 FATAL；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 说明：Pixel 模拟器不能显示 ColorOS 数字角标，实际桌面角标需 ColorOS 真机验证；本次已用日志验证申请、失败标记、回前台补发链路。

## 产物与签名

- `TimeTodo-v3.10.4-release.apk`：70,535,138 bytes（67.3 MB），SHA-256 `0C7F7E1139A408946E6CF3BF8BFD615CBFDDA50EC8EDA956C1F9190E3D0E578C`。
- `TimeTodo-v3.10.4-release.aab`：65,974,097 bytes（62.9 MB），SHA-256 `12D8D964F1181095E5556F17021E3A569F0791BA449AC8E84054FF081842DEEE`。
- 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 / AAB jarsigner 通过。
- 纯净 release：未传 SEED_DEMO；历史 v3.1.0–v3.10.3 保留。
