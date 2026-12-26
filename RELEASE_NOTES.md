# TimeTodo V3.10.5 发布说明

- 版本：`3.10.5+105`（versionName `3.10.5` / versionCode `105`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.5`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.5`

## 本版主题：ColorOS 桌面角标诊断增强 + 角标发送串行化/旧协议兼容

### 背景
- V3.10.4 修复了 BADGE_DIGITAL 主线程申请/授权后补发/回前台重发后，用户反馈：所有权限均开启、系统全局“桌面角标”为数字样式、自启动开启、应用内“今日”数字红点与未完成数一致，但 ColorOS 桌面图标仍无角标。
- 说明 V3.10.4 修复的权限链路问题确实存在，但还不足以保证 ColorOS 侧显示；需要真机侧原生请求结果/权限状态来继续定位。

### V3.10.5 变更
1. **角标发送串行化**：原生 `setLauncherBadge` 从每次新建 Thread 改为单线程 `Executor`，避免多次数量变化（如启动时 19→20 或短暂 0）时旧任务晚到覆盖新角标。
2. **兼容旧版 OPPO 广播协议**：对每个桌面包名额外发送 `com.oppo.unsettledevent`（`pakeageName`/`number`），与 ColorOS 16 官方 `setAppBadgeCount` 并存，失败无副作用。
3. **角标诊断（最关键）**：
   - 原生新增 `badgeChannel.getBadgeStatus`：返回最近角标数量、BADGE_DIGITAL 权限是否授予/是否声明、申请版本/当前版本、申请结果、最近一次申请时间、最近一次 `setAppBadgeCount` 结果、`needsRetry`、厂商/API、识别到的桌面包名；
   - Dart `NotificationService.badgeDiagnosticsText()` 汇总 Dart 状态（initialized/enabled/最近下发）+ 原生状态；
   - **设置 → 诊断信息 → 复制诊断信息** 的纯文本【通知与备份】新增一行：`桌面角标: ...`；页面布局/卡片/golden 不变（只改复制文本）。
4. 保留 V3.10.4 的主线程每 versionCode 申请、`onRequestPermissionsResult` 授权补发、`onResume`/`onWindowFocusChanged` 重试、`requestBadgeResync()`。

### 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**1013 / 1013 passed**；golden 26/26（含在套件中）。
- emulator-5554（Android 13）覆盖安装 V3.10.5（seed 数据）：日志 `19→20→20` 串行；返回通知/电池设置后焦点恢复触发 `request badge permission version=105` → `badge permission result granted=false`（Pixel 无 ColorOS 权限）→ `set oplus badge count failed: 20`；无 FATAL。
- 实测**诊断文本已包含**：`桌面角标: Dart: initialized=true; enabled=true; 最近下发=20; 原生: count=20; 权限=未授予; 权限声明=是; 权限申请=granted=false; 申请版本=105/105; 结果=失败 Unknown authority com.android.badge; 需重试=是; 厂商=Google API=33; launchers=...`。
- smoke：**PASS 16 / FAIL 0 / WARN 0 / SKIP 1**。首次 smoke 因系统电池优化设置页（RequestIgnoreBatteryOptimizations）抢占前台失败 1 项；把应用加入电池优化白名单后重跑通过（该设置页由系统权限请求触发，非崩溃）。
- 真机实际角度：仍需用户在 ColorOS 真机安装 V3.10.5 后发送诊断文本/日志，尚未验证最终显示。

## 产物与签名

- `TimeTodo-v3.10.5-release.apk`：70,535,138 bytes，SHA-256 `D19FA5D00601685BCD8A7C41A80F0EE37CCDA7D4FB4C32A2D185CFEBA2BC3DEA`。
- `TimeTodo-v3.10.5-release.aab`：66,013,270 bytes，SHA-256 `1B65EBD2AF6D8BABFDEAC3106A1C922A78E66A92251D836766BB9E187A52DD61`。
- 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 / AAB jarsigner 通过。
- 纯净 release：未传 SEED_DEMO；历史 v3.1.0–v3.10.4 保留。
