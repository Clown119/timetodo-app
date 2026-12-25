# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和与发布说明；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.1.1

- 版本：`3.1.1+90`（versionName `3.1.1` / versionCode `90`）
- 发布日期：2026-12-25
- Release 页面：[v3.1.1](https://github.com/Clown119/timetodo-app/releases/tag/v3.1.1)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.1.1-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.1.1/TimeTodo-v3.1.1-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.1.1-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.1.1/TimeTodo-v3.1.1-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.1.1/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.1.1/RELEASE_NOTES.md) | 本版本发布说明 |
| [V3.1.1-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.1.1/V3.1.1-VERIFICATION.md) | 自动化、模拟器录屏与真机可用性说明 |

### V3.1.1 修复重点

- 修复“任务重置后重新开始，开始瞬间倒计时错乱”：列表 Hero、下一项 Hero 与任务卡不再复用上一秒 tick 的旧时刻；任务/分组/设置变化与 App 回前台时立即刷新时钟；详情页与通知的 V3.1.0 修复保持。
- 新增受控时钟回归测试（2 项）：旧实现首帧 1803 秒失败，修复后通过；全量测试 262 / 262 通过。
- 模拟器 `emulator-5554` 录屏确认 3.1.1 首个 running 帧为 `剩余 00:29:58` 并逐秒递减。
- 当前环境未连接物理真机；真机复测限制与步骤见验证报告。

### 纯净 release 与签名

- 使用 `--dart-define=SEED_DEMO=false` 构建；首装无示例/用户数据（任务/分组/会话/重复规则均为 0）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。

## 版本历史

- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。源码归档见 `timetodo-code` 的 `v3.1.0` tag，本地归档见 `release/v3.1.0/`。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 262 / 262 通过。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64。
- 最终 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1（可选 KEEP_SCREEN_ON 未指定）。
