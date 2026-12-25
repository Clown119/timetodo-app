# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.6.0

- 版本：`3.6.0+96`（versionName `3.6.0` / versionCode `96`）
- 发布日期：2026-12-25
- Release 页面：[v3.6.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.6.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.6.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.6.0/TimeTodo-v3.6.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.6.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.6.0/TimeTodo-v3.6.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.6.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.6.0/RELEASE_NOTES.md) | V3.6.0 发布说明 |
| [V3.6.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.6.0/V3.6.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.6.0 优化重点

- **Token 收尾**：AppColors / AppTypography / AppSizes / AppBorder（+80 常量）；11 个 UI 文件迁移 377 处 token 引用，范围内颜色字面量清零、视觉逐值不变；token 测试 33 项；11 张 golden 原样通过。
- **启动编排与计时**：StartupTimeline / StartupCoordinator；缓存清理后置并行、通知链与 repeat sync 并行、auto backup/WorkManager 延后 1.2s、首次更新检查延后 1.5s；阶段日志可测、错误隔离；25 项测试；smoke 标记同步更新。
- **本地诊断页**：设置→更新与关于→诊断信息；应用/数据库与索引/通知与备份/更新状态只读展示；复制诊断文本不含路径、notes、凭据；24 项测试；emulator 实测。

### 验证截图

- [首页](screenshots/v360-00-home.png) · [诊断信息页](screenshots/v360-01-diagnostics.png) · [更新下载 3% 截图](screenshots/v360-02-update-download.png) · [最终纯净首装](screenshots/v360-03-final-clean.png)
- Golden：`goldens/`（11 张；V3.6 未重生成，全部原样通过）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

- **V3.6.0（2026-12-25）**：Token 收尾、启动编排、本地诊断页；见 `V3.6.0-VERIFICATION.md`。
- **V3.5.0（2026-12-25）**：顶部收起/Hero 吸顶、设计 Token、Drift 索引/分页基础、CI golden job；见 `V3.5.0-VERIFICATION.md`。
- **V3.4.0（2026-12-25）**：筛选主3+更多、无障碍语义、搜索/记录、附件备份、平板 rail；见 `V3.4.0-VERIFICATION.md`。
- **V3.3.0（2026-12-25）**：跨页体验、秒级重建收窄、更新弹性；见 `V3.3.0-VERIFICATION.md`。
- **V3.2.0（2026-12-25）**：AppClock、release fail-safe、更新链路加固、无障碍/金图、首页密度、类型化设置/Repository/ReminderGateway；见 `V3.2.0-VERIFICATION.md`。
- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 718 / 718 通过（11 张 Windows golden 原样通过）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.6.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0、7 索引；Startup 阶段日志完整；诊断页实测。
- 更新：验证包命中静态清单 v3.6.0；模拟器公网下载过慢（25s 至 3%）未等完，SHA 端到端仍未完成（由 checksum 测试覆盖）；临时本地镜像测试失败后已恢复公网 update.json。详见 `V3.6.0-VERIFICATION.md`。
