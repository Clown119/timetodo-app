# TimeTodo V3.1.2 发布说明

- 版本：`3.1.2+91`（versionName `3.1.2` / versionCode `91`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.1.2`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.1.2`

## 修复：在线更新地址切换到新的公共发布仓库

**问题**：V3.1.1 及之前 `AppUpdateService.repo` 仍为旧公共仓库 `Clown119/timetodo`，没有随发布仓库迁移更新。App 内“检查更新”只能看到旧仓库的 v3.0.0，看不到新发布的 v3.1.1 / v3.1.2。

**修复**：
- `AppUpdateService.repo` 改为 `Clown119/timetodo-app`；
- 检查更新请求 `https://api.github.com/repos/Clown119/timetodo-app/releases?per_page=100`，失败回退 `https://api.github.com/repos/Clown119/timetodo-app/releases/latest`；
- Release 链接、更新说明与 APK 下载链接全部来自新仓库最新 release 的资产（`TimeTodo-v3.1.2-release.apk`，仍优先名为 `app-release.apk` 的资产）；
- 测试 fake 的 `html_url` 与请求断言同步改为 `timetodo-app`，并新增“更新源指向 timetodo-app”回归断言。

**迁移提示**：已安装的 3.1.1 及更早版本仍然请求旧仓库，无法自动发现 3.1.2（旧仓库最高到 v3.0.0）；请手动安装一次 3.1.2。从 3.1.2 起，后续检查更新与下载均走 `timetodo-app`。

**验证**：
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：263 / 263 通过（新增 1 项更新源断言）。
- `emulator-5554` 上用 3.1.2 代码构建、版本标识为 `3.1.1+90` 的验证专用包（非发布产物）打开“检查更新”：成功从新仓库读取到 `v3.1.2`，显示“发现新版本 v3.1.2”、65.3 MB，Release 链接为 `https://github.com/Clown119/timetodo-app/releases/tag/v3.1.2`（旧仓库最高只到 v3.0.0，证明已不再使用旧地址）。
- 安装 3.1.2 正式包后显示“已是最新版本 3.1.2”；全新卸载重装后数据全 0、首页为空；`scripts/android-smoke.ps1` PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 未连接物理真机（环境仅 emulator-5554）；限制说明见 V3.1.2 验证报告。

## 产物与签名

- `TimeTodo-v3.1.2-release.apk`：68,452,070 bytes（65.3 MB），SHA-256 `2F05F0FDBFF7B4C4648E77808392974BD260DE23F6135E24461111CF4FEC835B`。
- `TimeTodo-v3.1.2-release.aab`：64,090,643 bytes（61.1 MB），SHA-256 `A5B36E7CA72DC22D34EDFD7F6ED1736AE5646320F62B0D3A2612804192BEDFD7`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 构建：`flutter build apk --release --dart-define=SEED_DEMO=false`；`flutter build appbundle --release --dart-define=SEED_DEMO=false`。
- 纯净 release：首装空数据；APK/AAB 不含数据库、备份、shared_prefs、keystore 或用户信息。
- 历史版本：V3.1.0 / V3.1.1 源码 tag 与 release 资产均保留。
