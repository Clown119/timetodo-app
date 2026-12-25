# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.4.0

- 版本：`3.4.0+94`（versionName `3.4.0` / versionCode `94`）
- 发布日期：2026-12-25
- Release 页面：[v3.4.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.4.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.4.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.4.0/TimeTodo-v3.4.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.4.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.4.0/TimeTodo-v3.4.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.4.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.4.0/RELEASE_NOTES.md) | V3.4.0 发布说明 |
| [V3.4.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.4.0/V3.4.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.4.0 优化重点（V3.3 剩余体验项）

- **首页筛选 + 无障碍**：主栏 全部/待办/已完成；已超时/已取消/已跳过收进“更多筛选”悬浮面板（计数、选中态、当前额外项主栏可见）；保留滑动循环。TaskCard/Hero/GroupHeader/筛选 chip 语义补齐（含标题/expanded/selected/计数）。
- **搜索页**：找到 N 条、状态筛选计数、关键词高亮、今日/未来/过去/无日期分组、匹配文本记录/分组名、真实示例、空结果清除、筛选为空查看全部。
- **文本记录**：1.5s debounce 自动保存、状态/失败重试、串行保存、返回前 flush、未保存保护、字数统计。
- **本地备份附件打包**：auto/manual 本地备份内嵌 `attachments` base64，恢复写回；路径越界/坏 base64/大小不符安全跳过并计数；旧 v1/v2 兼容；剪贴板 JSON 仍不含附件；备份页/详情提示同步。
- **宽屏**：>=720dp 使用 NavigationRail（保留语义/keys/角标/红点），三页内容限宽 840 居中；窄屏底部导航不变。

### 验证截图

- [首页筛选主 3+更多](screenshots/v340-00-home-filter-main3.png) · [更多筛选面板](screenshots/v340-01-more-filters-sheet.png) · [已超时选中](screenshots/v340-02-filter-extra-selected.png)
- [搜索页结果（高亮/分组/筛选计数）](screenshots/v340-03-search-results.png)
- [备份附件提示](screenshots/v340-04-backup-attachment-notice.png) · [备份已含附件](screenshots/v340-05-backup-created-attachment.png)
- [最终纯净首装](screenshots/v340-06-final-clean.png) · [深色 + 1.3x 首页](screenshots/v340-07-dark-font1.3.png)
- Golden：`goldens/`（11 张；V3.4 筛选栏改版重生成 3 张 task_list）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

- **V3.4.0（2026-12-25）**：筛选主3+更多、无障碍语义、搜索/记录、附件备份、平板 rail；见 `V3.4.0-VERIFICATION.md`。
- **V3.3.0（2026-12-25）**：跨页体验、秒级重建收窄、更新弹性；见 `V3.3.0-VERIFICATION.md`。
- **V3.2.0（2026-12-25）**：AppClock、release fail-safe、更新链路加固、无障碍/金图、首页密度、类型化设置/Repository/ReminderGateway；见 `V3.2.0-VERIFICATION.md`。
- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 612 / 612 通过（含 11 张 Windows golden；3 张按 V3.4 筛选栏改版重生成）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.4.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0。
- 实测：筛选更多面板/已超时选中、搜索页 Daily 7 条分组高亮、备份 JSON 含 1 附件、深色+1.3x 无溢出。详见 `V3.4.0-VERIFICATION.md`。
