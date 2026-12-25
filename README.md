# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.8.0

- 版本：`3.8.0+98`（versionName `3.8.0` / versionCode `98`）
- 发布日期：2026-12-25
- Release 页面：[v3.8.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.8.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.8.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.8.0/TimeTodo-v3.8.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.8.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.8.0/TimeTodo-v3.8.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.8.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.8.0/RELEASE_NOTES.md) | V3.8.0 发布说明 |
| [V3.8.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.8.0/V3.8.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.8.0 优化重点

- **顶部栏一致性**：主 Tab AppBar 标题与底部导航 / NavigationRail 标签一致 —— 今日 / 回顾 / 管理；同源页面标题常量；沿用 AppBarTheme；5 张 task_list golden 因标题重生成。
- **TalkBack 收尾**：更新页 SelectionArea + 非 selectable Markdown（无 isTextField、头部/正文分离、长按选择复制保留）；冲突卡/分页摘要/加载/错误 liveRegion；分页加载中单节点语义；搜索/QuickAdd 图标按钮 label+hint；新增 12 项语义测试。
- **新 Golden 覆盖**：新增 15 张（诊断页 5、全部任务分页 6、冲突卡 4），总计 26 张全部通过；新增 golden 专用等宽字体 helper。

### 验证截图

- [今日首页](screenshots/v380-00-home-review-title.png) · [回顾页](screenshots/v380-01-review-title.png) · [最终纯净首装](screenshots/v380-02-final-clean.png)
- Golden：`goldens/`（26 张：11 旧 + 15 新；V3.8 重生成 5 张 task_list）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

- **V3.8.0（2026-12-25）**：顶部栏一致、TalkBack 收尾、15 张新 golden；见 `V3.8.0-VERIFICATION.md`。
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

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 821 / 821 通过；goldens 26 / 26 通过（Windows golden job）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- CI：GitHub Actions `analyze-and-test` 与 `golden-windows` 均 success（run `51798736040`，commit `4d09b30`）；修复自 V3.5.0 起仅 2 张诊断页 golden 的 runner 字体栅格差异（诊断页 golden ≤0.2% 容差 comparator，测试专用、APK 不变）。
- 最终 3.8.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0、7 索引；今日/回顾顶部栏实测一致。
- 公网 APK：host 下载 V3.8.0 与 SHA256SUMS 一致（host 实测 SHA-256 一致）。模拟器内公网下载过慢且 raw 清单 CDN 返回旧清单，SHA 端到端仍未完成（由 checksum 测试覆盖）。详见 `V3.8.0-VERIFICATION.md`。
