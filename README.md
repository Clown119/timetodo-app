# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料、截图与 golden 基线；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.10.2

- 版本：`3.10.2+102`（versionName `3.10.2` / versionCode `102`）
- 发布日期：2026-12-26
- Release 页面：[v3.10.2](https://github.com/Clown119/timetodo-app/releases/tag/v3.10.2)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.10.2-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.10.2/TimeTodo-v3.10.2-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.10.2-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.10.2/TimeTodo-v3.10.2-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.10.2/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.2/RELEASE_NOTES.md) | V3.10.2 发布说明 |
| [V3.10.2-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.2/V3.10.2-VERIFICATION.md) | 自动化、模拟器与验证说明 |

### V3.10.2 优化重点

- 范围外设计常量收尾：新增 heightFlush/RailLabel、fontSizeNavLabel/RailLabel/TimeHeaderCountdown/OverviewMetric/DetailTimer、detailActionMinHeight 46、overviewCard 18、overviewCardFill/Border、detailTimerBorder、filterMoreSelected；迁移 home_shell/repeat_editor/app_theme/stats_overview_card/time_header/task_detail_widgets/task_list_filter_gestures。
- 视觉/逻辑零变化：golden 26/26 原样通过；app_tokens_test 49 项；`flutter test` 870/870。
- 前序：V3.10.0 Design Token/无障碍最终收尾 + Android 17 兼容性验证；V3.9.0 更新失败态/重试/复制说明 + SHA→安装器→升级端到端 + Linux golden 基线。

### 验证截图

- [最终纯净首装](screenshots/v3102-00-final-clean.png)
- Android 17：[首页](screenshots/v3100-01-android17-home.png) · [回顾页](screenshots/v3100-02-android17-review.png) · [管理页](screenshots/v3100-03-android17-manage.png)
- 更新端到端：[下载失败新 UI](screenshots/v390-01-download-failed-ui.png) · [SHA 通过/系统安装器](screenshots/v390-02-sha-passed-install.png) · [App installed/3.9.0](screenshots/v390-03-update-installed.png)
- Golden：`goldens/`（Windows 26 张；Linux 26 张在源码 `test/golden/goldens_linux/`）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

- **V3.10.2（2026-12-26）**：范围外设计常量收尾；见 `V3.10.2-VERIFICATION.md`。
- **V3.10.1（2026-12-26）**：行高/字号/小尺寸/数据 alpha 收尾；见 `V3.10.1-VERIFICATION.md`。
- **V3.10.0（2026-12-26）**：Design Token 与无障碍最终收尾、Android 17 兼容性验证；见 `V3.10.0-VERIFICATION.md`。
- **V3.9.0（2026-12-25）**：更新失败态/重试下载/复制说明、SHA 校验→安装器→升级 3.9.0 端到端、Linux golden 基线；见 `V3.9.0-VERIFICATION.md`。
- **V3.8.0（2026-12-25）**：顶部栏一致、TalkBack 收尾、15 张新 golden、CI 修复；见 `V3.8.0-VERIFICATION.md`。
- **V3.7.0（2026-12-25）**：分页 UI、时间冲突提示、Token/无障碍收尾；见 `V3.7.0-VERIFICATION.md`。
- **V3.6.0（2026-12-25）**：Token 收尾、启动编排、本地诊断页；见 `V3.6.0-VERIFICATION.md`。
- **V3.5.0（2026-12-25）**：顶部收起/Hero 吸顶、设计 Token、Drift 索引/分页基础、CI golden job；见 `V3.5.0-VERIFICATION.md`。
- **V3.4.0（2026-12-25）**：筛选主3+更多、无障碍语义、搜索/记录、附件备份、平板 rail；见 `V3.4.0-VERIFICATION.md`。
- **V3.3.0（2026-12-25）**：跨页体验、秒级重建收窄、更新弹性；见 `V3.3.0-VERIFICATION.md`。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 870 / 870 通过；golden 26 / 26（Windows + Linux 基线）。
- 设备：`emulator-5554`（Android 13 / API 33）与 Android 17 / API 37 AVD；当前环境无物理真机。
- 最终 3.10.2 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0、7 索引。
- 更新端到端：V3.9.0 轮已实测 SHA-256 校验通过 → 系统安装器 → 实际升级 3.9.0（公网清单 + 本地镜像同一发布 APK 字节；验证构建已还原）；纯公网直连下载仍受模拟器带宽/连接重置影响。详见 `V3.9.0-VERIFICATION.md` 4.2。
