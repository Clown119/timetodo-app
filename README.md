# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.2.0

- 版本：`3.2.0+92`（versionName `3.2.0` / versionCode `92`）
- 发布日期：2026-12-25
- Release 页面：[v3.2.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.2.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)（App 检查更新优先读取；含 APK URL / 大小 / SHA-256 / 发布说明）

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.2.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.2.0/TimeTodo-v3.2.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.2.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.2.0/TimeTodo-v3.2.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.2.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.2.0/RELEASE_NOTES.md) | V3.2.0 发布说明 |
| [V3.2.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.2.0/V3.2.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.2.0 优化重点

- **AppClock 统一时间源**：列表/详情/时间栏/统计/搜索/导航及仓库/命令/备份 DI 统一取时；新增 15 项 AppClock 测试，全量 **424 / 424** 通过。
- **Release fail-safe**：`SEED_DEMO` 默认 `!kReleaseMode`；缺少 `android/key.properties` 时 release 构建直接失败（不回退 debug 签名）。
- **更新链路加固**：静态 `update.json` 优先（ETag/304）→ GitHub API 回退；只接受 `TimeTodo-v<version>-release.apk`；下载后流式 SHA-256 校验、失败删除重试；更新说明 Markdown 全文渲染 + 上次检查时间。
- **无障碍 / 深色 / 大字体**：底部导航与更新红点语义；11 张 golden（深色、1.3x、360dp）；修复导航 2px 溢出与悬浮面板双重把手；emulator 夜间+1.3 字体无溢出。
- **首页密度 / 空态 / 徽章**：空态单一主按钮并隐藏 FAB；TaskCard 高度降 8%–28%；分组内改用 dense 分组色徽章，与状态徽章同排。
- **结构性改进**：TaskRepository 6 个窄契约、ReminderGateway 注入、类型化 SettingKeys/TypedSettingsRepository。

### 验证截图

- [空态（首次安装）](screenshots/v320-00-first-launch-light.png)
- [更新页：静态清单 v3.2.0 + Markdown 渲染](screenshots/v320-01-update-manifest-markdown.png)
- [更新下载进度](screenshots/v320-02-update-download-progress.png) · [API 回退](screenshots/v320-03-api-fallback.png) · [最终已是最新](screenshots/v320-04-final-is-latest.png)
- [深色 + 1.3x 字体首页](screenshots/v320-05-home-dark-font1.3.png) · [最终浅色首页](screenshots/v320-06-final-clean-home.png)
- Golden：`goldens/`（11 张，浅/深/深色 1.3x 360dp，Home/设置/版本信息/确认面板/日期弹层）

### 纯净 release 与签名

- 本版 release **未传** `SEED_DEMO` 构建，依靠 fail-safe 默认关闭；首装空数据（任务/分组/会话/重复规则均为 0）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。

## 版本历史

- **V3.2.0（2026-12-25）**：AppClock、release fail-safe、更新链路加固、无障碍/金图、首页密度、类型化设置/Repository/ReminderGateway；见 `V3.2.0-VERIFICATION.md`。
- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。源码归档见 `timetodo-code` 的 `v3.1.0` tag。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 424 / 424 通过（含 11 张 Windows golden 与 7 项无障碍语义测试）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.2.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0。
- 更新链路：静态清单命中已验证；公网 raw 抖动时 API 回退成功；模拟器公网下载过慢（约 12% 中止），SHA 匹配/篡改/清理由 22 项 checksum 测试覆盖；详见 `V3.2.0-VERIFICATION.md`。
