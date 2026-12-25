# TimeTodo V3.9.0 发布说明

- 版本：`3.9.0+99`（versionName `3.9.0` / versionCode `99`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.9.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.9.0`

## 本版主题：更新下载失败态与重试、复制更新说明无障碍入口

### 1. 更新失败态区分 + 直接重试下载
- 由 emulator 真机复测发现：下载因 `HttpException: Connection reset by peer` 中断时，界面误显示“检查更新失败”并只给“重新检查”，且原始异常直接当主文案。本版将检查/下载/安装失败分离：
  - 检查失败：保持“检查更新失败”+“重新检查”；IOException 仍显示 `S.updateNoInternet`。
  - 下载失败：标题“下载失败”；网络类异常（SocketException/HttpException/TimeoutException/HandshakeException 及包装/中文网络文案）→ “网络连接中断，请检查网络后重试”；未知异常 → “下载没有完成，请稍后重试”；原始错误放默认折叠的“查看错误详情”。
  - “重试下载”直接复用当前 UpdateInfo 再次调用 downloadApk，不重新请求/manifest refresh；版本卡、更新说明、上次检查时间保持；进度/字节从 0 重新开始；重试中刷新禁用、主按钮“正在下载”禁用态。
  - SHA-256 校验失败保留原专门提示（“安装包 SHA-256 校验失败…已删除损坏文件”），不改写为网络文案、不重复显示详情。
  - 安装失败独立“安装更新失败”+“重新安装”（直接 `_install`，不重新下载/检查）；权限流程不变。
- 新增纯函数 `update_error_copy.dart`（失败类型/网络判断/下载/安装友好文案/说明剪贴板文本）。
- 测试：`update_screen_test` 16→26 项 + `update_error_copy_test` 15 项；覆盖失败映射、重试不 refresh 且版本卡仍在、进度重置、重试成功安装、安装失败/重装、SHA 文案、权限、360dp/1.3x、语义。

### 2. 复制更新说明（TalkBack 显式动作）
- 更新说明标题行新增 `update-copy-notes` 按钮（显式 Semantics label/hint）：复制 `notes.trim()` 到剪贴板并 SnackBar“已复制更新说明”；空/纯空白时禁用并提示“暂无更新说明可复制”。
- 保留 `SelectionArea` 长按选择/复制与 Markdown 呈现；与 V3.8 更新页语义收尾一致。

### 3. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**845 / 845 passed**（V3.8.0 821 + 新增 24；goldens 26/26 原样通过，无视觉改动）。
- `emulator-5554`：最终纯净首装 3.9.0（空数据、7 索引、startup 正常、smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1）。
- SHA 端到端：V3.8.0 轮已定位为 emulator 到 GitHub asset 连接被重置；V3.9.0 最终以「公网清单 + 本机反向隧道资产镜像（同一发布 APK 字节，验证构建已还原）」完成 **SHA-256 校验通过 → 系统安装器 → 实际升级为 3.9.0**；纯公网直连下载仍受 GitHub asset 带宽/网络重置影响。详见验证报告 4.2。
- 真机：仍仅 `emulator-5554`，无物理真机。
- CI：V3.8.0 的诊断 golden runner 容差修复（4d09b30）后 CI 全绿；本版新增测试随 main 推送，CI 结果见验证报告/最终说明。

## 产物与签名

- `TimeTodo-v3.9.0-release.apk`：70,535,134 bytes（67.3 MB），SHA-256 `15ACFFAB5AC65A51C720AE6741A94DE3CDE4214D84F115CE3E5D242114906615`。
- `TimeTodo-v3.9.0-release.aab`：65,956,940 bytes（62.9 MB），SHA-256 `3F44CE98D9ABDF826D5718318B384F6D188089582016EAE59C9AAFF424A0D2CA`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`；首装空数据；历史 v3.1.0–v3.8.0 保留。
