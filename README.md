# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：正式签名 release 安装包、校验和、发布说明、验证材料、截图与 golden 基线；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.10.5

- 版本：`3.10.5+105`（versionName `3.10.5` / versionCode `105`）
- 发布日期：2026-12-26
- Release 页面：[v3.10.5](https://github.com/Clown119/timetodo-app/releases/tag/v3.10.5)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.10.5-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.10.5/TimeTodo-v3.10.5-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.10.5-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.10.5/TimeTodo-v3.10.5-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.10.5/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.5/RELEASE_NOTES.md) | V3.10.5 发布说明 |
| [V3.10.5-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.5/V3.10.5-VERIFICATION.md) | 诊断、修复与验证说明 |

### V3.10.5 重点：ColorOS 桌面角标诊断增强 + 发送串行化

- 背景：V3.10.4 后仍反馈权限全开但 ColorOS 桌面无角标；应用内今日红点正确、通知正常。
- 变更：角标发送改单线程 Executor 串行（避免旧数量/0 覆盖）；新增旧版 `com.oppo.unsettledevent` 广播并存；原生 `getBadgeStatus` + Dart `badgeDiagnosticsText()`；**设置 → 诊断信息 → 复制诊断信息** 新增 `桌面角标:` 行（界面/golden 不变）。
- 仍保留 V3.10.4 主线程 `BADGE_DIGITAL` 申请（每 versionCode 一次）、授权/回前台补发。请将诊断文本中 `桌面角标:` 行反馈以继续定位。
- 自动化：`flutter test` 1013/1013；emulator 诊断文本实测完整输出；smoke PASS 16。

### 验证截图

- [V3.10.5 权限弹窗（模拟器）](screenshots/v3105-permission-dialog.png)
- [V3.10.4 seed 数据首页](screenshots/v3104-badge-permission-screen.png) · [V3.10.3 首装](screenshots/v3103-00-final-clean.png)
- [V3.10.0 Android 17 首页](screenshots/v3100-01-android17-home.png) · [回顾](screenshots/v3100-02-android17-review.png) · [管理](screenshots/v3100-03-android17-manage.png)
- 更新端到端：[下载失败新 UI](screenshots/v390-01-download-failed-ui.png) · [SHA 通过/系统安装器](screenshots/v390-02-sha-passed-install.png) · [App installed/3.9.0](screenshots/v390-03-update-installed.png)
- Golden：`goldens/`（Windows 26 张；Linux 26 张在源码 `test/golden/goldens_linux/`）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首次安装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。

## 版本历史

- **V3.10.5（2026-12-26）**：ColorOS 桌面角标诊断增强 + 发送串行化 + 旧版 OPPO 广播兼容。
- **V3.10.4（2026-12-26）**：ColorOS 桌面角标修复：BADGE_DIGITAL 主线程申请 + 授权/回前台补发。
- **V3.10.3（2026-12-26）**：覆盖率补测（84.9%）+ 筛选栏 dispose / 附件移除失败修复。
- **V3.10.2 / V3.10.1（2026-12-26）**：设计常量收尾（视觉零变化，golden 26/26）。
- **V3.10.0（2026-12-26）**：Design Token 与无障碍最终收尾、Android 17 兼容性验证。
- **V3.9.0（2026-12-25）**：更新失败态/重试下载/复制说明、SHA 校验→安装器→升级 3.9.0 端到端、Linux golden 基线。
- V3.8.0 / V3.7.0 / V3.6.0 / V3.5.0 / V3.4.0 / V3.3.0：分页/标题/TalkBack/Token/启动编排/诊断页/窄宽屏与备份等。详见各版 `V3.x-VERIFICATION.md`。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 1013 / 1013 通过；golden 26 / 26（Windows + Linux 基线）。
- 设备：`emulator-5554`（Android 13 / API 33）与 Android 17 / API 37 AVD；当前环境无物理真机（ColorOS 真机角标待用户诊断反馈）。
- 最终 3.10.5 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 更新端到端：V3.9.0 轮实测 SHA-256 校验通过 → 系统安装器 → 实际升级 3.9.0（公网清单 + 本地镜像同一发布 APK 字节；验证构建已还原）；纯公网直连仍受模拟器带宽/连接重置影响（详见 `V3.9.0-VERIFICATION.md` 4.2）。
