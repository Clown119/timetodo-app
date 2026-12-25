# TimeTodo V3.10.1 发布说明

- 版本：`3.10.1+101`（versionName `3.10.1` / versionCode `101`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.1`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.1`

## 本版主题：设计常量最后残项收尾（视觉/行为零变化补丁）

### 1. 行高 / 字号 / 小尺寸 / 数据 alpha token 化
- 新增 AppTypography：heightRowTight 1.25、heightSnug 1.3、heightLoose 1.4（1.35 复用既有 heightBody）；fontSizeBadgeFallback 11、fontSizeSmall 12、fontSizeBodyMedium 14。
- 新增 AppSizes.retryCompactMinHeight 32；AppOpacity.conflictCardBackgroundLight 0.08 / Dark 0.14、conflictCardBorderLight 0.45 / Dark 0.55。
- 替换点：settings（1.3/12）、diagnostics（4×1.35 + 1.3）、manage（1.25）、group_management（1.3/1.4）、repeat_rule_list（1.35）、task_form_conflict_card（1.4 + 4 个 alpha + fallback 14）、task_notes_screen（Size(0,32)）、app_badge（fallback 11）；repeat_rule_form 无残项未改。
- 值逐项一致：golden 26/26 原样通过（未重生成）；app_tokens_test 新增 4 项（共 44 项）。

### 2. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**865 / 865 passed**（V3.10.0 861 + 新增 4）。
- 受影响 13 个页面/组件定向测试 119 项通过；golden 26/26 通过（Windows 本地；Linux 基线在 CI）。
- `emulator-5554`：最终纯净首装 3.10.1 空数据、7 索引、startup 正常；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- V3.10.0 轮已补 Android 17 / API 37 AVD 验证（首页/回顾/管理正常、无 FATAL/overflow、smoke PASS 15 / FAIL 0 / SKIP 2）。
- 真机：仍无物理真机；现有 Android 13 + Android 17 两台模拟器。

## 产物与签名

- `TimeTodo-v3.10.1-release.apk`：70,535,134 bytes（67.3 MB），SHA-256 `B67755496622F99F8B522CC465C70758DE7870ACF22220130FB697ABC9F0ABCB`。
- `TimeTodo-v3.10.1-release.aab`：65,974,345 bytes（62.9 MB），SHA-256 `EFCD41AA739FA3FFB12B289D6B11BF8B2A9226E5AD52CA7D9B2623AF8307EB96`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`；首装空数据；历史 v3.1.0–v3.10.0 保留。
