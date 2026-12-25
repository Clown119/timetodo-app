# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料、截图与 golden 基线；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.10.0

- 版本：`3.10.0+100`（versionName `3.10.0` / versionCode `100`）
- 发布日期：2026-12-26
- Release 页面：[v3.10.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.10.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.10.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.10.0/TimeTodo-v3.10.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.10.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.10.0/TimeTodo-v3.10.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.10.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.0/RELEASE_NOTES.md) | V3.10.0 发布说明 |
| [V3.10.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.10.0/V3.10.0-VERIFICATION.md) | 自动化、模拟器、双平台 golden 与更新端到端说明 |

### V3.10.0 优化重点

- **Design Token 最终收尾**：33 个内联设计常量逐值 token 化（间距/浮层/筛选与笔记时长/Hero 渐变/备份 alpha/年度热力图公式/阴影 blur-offset/TintedBadge lerp 等），覆盖 backup、task_card、task_list_builders、version_info、day_tasks、notes、stats、app_badge/app_bottom_sheet；视觉/时序零变化，golden 26/26 原样通过。
- **无障碍语义最终收尾**：更新页检查/下载/安装错误卡唯一 liveRegion；折叠更新说明只读摘要、展开逐段可读；搜索输入/提示/空态/结果计数 live/筛选/结果行单节点；QuickAdd 已识别卡单 button 节点；新增 semantics_v310_test 10 项。
- **双平台 Golden**：内置 Noto Sans SC 子集字体，Windows `goldens/` 与 Linux `goldens_linux/` 各 26 张；CI 的 Linux analyze-and-test 与 golden-windows 均执行并通过。

### 验证截图

- [最终纯净首装](screenshots/v3100-00-final-clean.png)
- V3.9 更新端到端证据：[下载失败新 UI](screenshots/v390-01-download-failed-ui.png) · [SHA 通过/系统安装器](screenshots/v390-02-sha-passed-install.png) · [App installed/3.9.0](screenshots/v390-03-update-installed.png)
- Golden：`goldens/`（Windows 26 张；Linux 26 张在源码 `test/golden/goldens_linux/`）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

- **V3.10.0（2026-12-26）**：Design Token 与无障碍最终收尾；见 `V3.10.0-VERIFICATION.md`。
- **V3.9.0（2026-12-25）**：更新失败态/重试下载/复制说明、SHA 校验→安装器→升级 3.9.0 端到端、Linux golden 基线；见 `V3.9.0-VERIFICATION.md`。
- **V3.8.0（2026-12-25）**：顶部栏一致、TalkBack 收尾、15 张新 golden、CI 修复；见 `V3.8.0-VERIFICATION.md`。
- **V3.7.0（2026-12-25）**：分页 UI、时间冲突提示、Token/无障碍收尾；见 `V3.7.0-VERIFICATION.md`。
- **V3.6.0（2026-12-25）**：Token 收尾、启动编排、本地诊断页；见 `V3.6.0-VERIFICATION.md`。
- **V3.5.0（2026-12-25）**：顶部收起/Hero 吸顶、设计 Token、Drift 索引/分页基础、CI golden job；见 `V3.5.0-VERIFICATION.md`。
- **V3.4.0（2026-12-25）**：筛选主3+更多、无障碍语义、搜索/记录、附件备份、平板 rail；见 `V3.4.0-VERIFICATION.md`。
- **V3.3.0（2026-12-25）**：跨页体验、秒级重建收窄、更新弹性；见 `V3.3.0-VERIFICATION.md`。
- **V3.2.0（2026-12-25）**：AppClock、release fail-safe、更新链路加固、无障碍/金图、首页密度、类型化设置/Repository/ReminderGateway；见 `V3.2.0-VERIFICATION.md`。
- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 861 / 861 通过；golden 26 / 26（Windows 基线 + Linux 基线，CI 双 job 通过）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.10.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0、7 索引。
- 更新端到端：V3.9.0 轮已实测 SHA-256 校验通过 → 系统安装器 → 实际升级 3.9.0（公网清单 + 本地镜像同一发布 APK 字节；验证构建已还原）；纯公网直连下载仍受模拟器带宽/连接重置影响。详见 `V3.9.0-VERIFICATION.md` 4.2。
