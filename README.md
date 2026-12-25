# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和、发布说明、验证材料与静态更新元数据；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.7.0

- 版本：`3.7.0+97`（versionName `3.7.0` / versionCode `97`）
- 发布日期：2026-12-25
- Release 页面：[v3.7.0](https://github.com/Clown119/timetodo-app/releases/tag/v3.7.0)
- 静态更新清单：[update.json](https://raw.githubusercontent.com/Clown119/timetodo-app/main/update.json)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.7.0-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.7.0/TimeTodo-v3.7.0-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.7.0-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.7.0/TimeTodo-v3.7.0-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.7.0/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.7.0/RELEASE_NOTES.md) | V3.7.0 发布说明 |
| [V3.7.0-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.7.0/V3.7.0-VERIFICATION.md) | 自动化、模拟器与真机可用性说明 |

### V3.7.0 优化重点

- **分页 UI 接线**：搜索页进入「全部任务」分页页；每页 50、已加载 X / 共 N、加载更多、错误重试、刷新保留筛选、详情返回重载；状态筛选带计数；`TaskDao.statuses` 多状态过滤；emulator 29/29 实测。
- **时间冲突提示与计划摘要**：TaskForm 实时摘要 + 非阻塞冲突卡（最多 3 条明细，仍可保存）；QuickAdd 冲突提示；纯函数处理半开区间/跨天/排除自身/状态过滤；修复软键盘遮挡保存栏。
- **Token 与无障碍收尾**：settings/diagnostics/manage/group/update/repeat/stats 等 bare `Colors.*` 清零并补充 spacing/size/border/opacity token；更新/分组/重复规则/设置/管理关键控件补齐 label/hint/expanded/selected/语义动作；11 张 golden 原样通过。

### 验证截图

- [种子数据首页](screenshots/v370-00-home-seeded.png) · [全部任务分页页](screenshots/v370-01-all-tasks.png) · [最终纯净首装](screenshots/v370-02-final-clean.png)
- Golden：`goldens/`（11 张；V3.7 未重生成，全部原样通过）

### 纯净 release 与签名

- 本版 release 未传 `SEED_DEMO`（release 默认关闭）；首装空数据（任务/分组/会话/重复规则均为 0；7 个索引已建）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。
- 备份：本地备份文件含附件副本；复制/粘贴 JSON 不含附件。旧版 app 会忽略新备份中的 `attachments`（DB 可恢复、附件不还原）。

## 版本历史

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

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 790 / 790 通过（11 张 Windows golden 原样通过）。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.7.0 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1；首装数据库全 0、7 索引；全部任务分页页 29/29 实测。
- 公网 APK：host 下载 V3.6.0 APK 校验 SHA 一致；V3.7.0 发布后同样校验。模拟器内公网下载过慢（上一轮 25s 至 3%），SHA 端到端仍未完成（由 checksum 测试覆盖）。详见 `V3.7.0-VERIFICATION.md`。
