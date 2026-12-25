# TimeTodo Releases

TimeTodo 是一款本地优先、时间感知型的待办清单（Flutter / Android）。本仓库是 **TimeTodo 的公共发布频道**：仅用于发布正式签名的 release 安装包、校验和与发布说明；完整源码归档在私有仓库 [`Clown119/timetodo-code`](https://github.com/Clown119/timetodo-code)。

## 最新版本：V3.1.2

- 版本：`3.1.2+91`（versionName `3.1.2` / versionCode `91`）
- 发布日期：2026-12-25
- Release 页面：[v3.1.2](https://github.com/Clown119/timetodo-app/releases/tag/v3.1.2)

### 下载

| 文件 | 说明 |
| --- | --- |
| [TimeTodo-v3.1.2-release.apk](https://github.com/Clown119/timetodo-app/releases/download/v3.1.2/TimeTodo-v3.1.2-release.apk) | 通用 release APK（arm64-v8a / armeabi-v7a / x86_64），正式签名，可直接安装 |
| [TimeTodo-v3.1.2-release.aab](https://github.com/Clown119/timetodo-app/releases/download/v3.1.2/TimeTodo-v3.1.2-release.aab) | release App Bundle，供应用商店上架 |
| [SHA256SUMS.txt](https://github.com/Clown119/timetodo-app/releases/download/v3.1.2/SHA256SUMS.txt) | APK / AAB / 基线源码归档校验和 |
| [RELEASE_NOTES.md](https://github.com/Clown119/timetodo-app/releases/download/v3.1.2/RELEASE_NOTES.md) | 本版本发布说明 |
| [V3.1.2-VERIFICATION.md](https://github.com/Clown119/timetodo-app/releases/download/v3.1.2/V3.1.2-VERIFICATION.md) | 自动化、模拟器更新源验证与真机可用性说明 |

### V3.1.2 修复重点：在线更新地址切换

- `AppUpdateService.repo` 从旧公共仓库 `Clown119/timetodo` 切换为新的公共发布仓库 **`Clown119/timetodo-app`**；
- 检查更新请求 `https://api.github.com/repos/Clown119/timetodo-app/releases?per_page=100`，失败回退 `/releases/latest`；Release 链接、更新说明、APK 下载链接均来自新仓库最新 release 资产；
- 验证：`emulator-5554` 上用 3.1.2 代码构建、版本标识 3.1.1+90 的验证专用包检查更新，成功显示“发现新版本 v3.1.2”与 `timetodo-app` Release 链接（旧仓库最高仅 v3.0.0）；正式 3.1.2 显示“已是最新版本 3.1.2”；`flutter test` 263 / 263 通过。
- **迁移提示**：已安装的 3.1.1 及更早版本仍请求旧仓库，无法自动发现 3.1.2；请**手动安装一次 3.1.2**，之后更新走 `timetodo-app`。
- 验证截图：[旧 3.1.1 看不到 3.1.2](screenshots/v312-00-old-installed-311-cannot-see-312.png) · [验证包在新地址发现 v3.1.2](screenshots/v312-01-verification-package-sees-312.png) · [正式 3.1.2 已是最新](screenshots/v312-02-final-312-is-latest.png)

### 纯净 release 与签名

- 使用 `--dart-define=SEED_DEMO=false` 构建；首装无示例/用户数据（任务/分组/会话/重复规则均为 0）。
- APK v2 签名验证通过；AAB `jarsigner -verify` exit 0；证书 SHA-256：`EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`。
- 本仓库不包含源码、release keystore、密码或用户数据。

## 版本历史

- **V3.1.2（2026-12-25）**：应用内在线更新地址切换到 `timetodo-app`；见 `V3.1.2-VERIFICATION.md`。
- **V3.1.1（2026-12-25）**：开始瞬间时钟错乱修复；见 `V3.1.1-VERIFICATION.md`。
- **V3.1.0（2026-12-25）**：V3.1 基线（悬浮底部面板、检查更新红点与多版本直达最新、回顾日期弹层、设置卡片、分组徽章、重置计时/冷启动 FGS 修复）。源码归档见 `timetodo-code` 的 `v3.1.0` tag。

## 验证环境

- 自动化：`flutter analyze` 无问题；`flutter test --timeout 60s` 263 / 263 通过。
- 设备：`emulator-5554`，Android 13（API 33），sdk_gphone64_x86_64；当前环境无物理真机。
- 最终 3.1.2 APK 冒烟：PASS 16 / FAIL 0 / WARN 0 / SKIP 1（可选 KEEP_SCREEN_ON 未指定）；首装数据库全 0。
