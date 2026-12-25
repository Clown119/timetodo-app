# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.3.0

- 版本：`3.3.0+93`（versionName `3.3.0` / versionCode `93`）
- 发布日期：2026-12-25
- Release 页面：[v3.3.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.3.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.3.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.3.0/TimeTodo-v3.3.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.3.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.3.0/TimeTodo-v3.3.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.3.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.3.0/RELEASE_NOTES.md) | V3.3.0 发布说明 |
| [V3.3.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.3.0/V3.3.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.3.0 优化重点

- **首页/详情**：空态隐藏筛选、已完成 0/0 与进度；Hero 分组徽章/今日已预留；下一项可点击。详情主操作固定底部 ActionBar，重置移入溢出菜单；计划信息合并、附件备份提示。
- **回顾/统计**：跨天生命周期自动刷新；周期 2×3 选择器（本周/近7天/本月/近30天/本年/自定义）；“已完成 x / y 项” + 自然时长；当天任务“当日概览”、紧凑行、前后日箭头。
- **设置/管理/分组/备份**：五分区设置 + 合并每日时间窗口；管理摘要与下拉刷新；分组卡片化/拖拽把手；备份概况 + “JSON 备份不包含附件文件”警告。
- **表单/重复**：未来 3 次生成预览 + 总次数；TaskForm 固定保存 + 未保存返回确认；QuickAdd 识别摘要可点入完整表单。
- **性能**：TaskCard 仅 running 有效时长局部秒 tick；TimeHeader 仅倒计时/进度局部 VLB；HomeShell 仅订阅导航计数/hasUpdate，PageView 不随任务重建。
- **更新**：ETag/清单持久缓存 + 6h 离线缓存、manifest 6s / API 10s 超时、前台 5 分钟节流；更新说明折叠/展开（无内部滚动）；下载支持取消并清理半成品。

### 验证截图

- [纯净首装空态（隐藏筛选/0/0/进度）](screenshots/v330-00-first-launch-empty.png)
- [管理页摘要](screenshots/v330-01-manage-summary.png) · [设置分区与每日时间窗口](screenshots/v330-02-settings-sections.png)
- [更新页折叠说明](screenshots/v330-03-update-330-collapsed.png) · [取消下载](screenshots/v330-04-update-cancel-download.png) · [展开全部](screenshots/v330-05-update-expanded.png)
- [种子首页 Hero 分组徽章/预留](screenshots/v330-06-home-seeded-hero.png) · [详情固定 ActionBar](screenshots/v330-07-detail-sticky-actions.png) · [回顾统计 2×3](screenshots/v330-08-review-stats.png)
- [最终纯净首页](screenshots/v330-09-final-clean-light.png) · [深色 + 1.3x 首页](screenshots/v330-10-home-dark-font1.3.png)
- Golden：`goldens/`（11 张，7 张因 V3.3 界面更新重生成）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 注：JSON 备份不包含附件文件（仅任务/分组/规则/会话/设置）；应用内与备份页均有明确提示。

## 版本历史

- **V3.3.0（2026-12-25）**：跨页体验打磨、重建范围收窄、更新弹性；见 `V3.3.0-VERIFICATION.md`。
- **V3.2.0（2026-12-25）**：AppClock、release fail-safe、更新链路加固、无障碍/金图、首页密度、类型化设置/Repository/ReminderGateway；见 `V3.2.0-VERIFICATION.md`。
- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。源码归档见 `timetodo-code` 的 `v3.1.0` tag。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 551 / 551 通过（含 11 张 Windows golden；7 张因 V3.3 界面更新重生成）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.3.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0。
- 更新链路：验证包（3.3.0 代码，版本标识 3.2.0+92）命中静态清单 v3.3.0（ETag 缓存写入），折叠/展开、取消下载与清理半成品实测；公网大文件 SHA 端到端未等完，由 checksum 测试覆盖。详见 `V3.3.0-VERIFICATION.md`。
