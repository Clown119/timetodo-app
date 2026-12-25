# TimeTodo V3.10.2 发布说明

- 版本：`3.10.2+102`（versionName `3.10.2` / versionCode `102`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.2`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.2`

## 本版主题：设计常量范围外残项收尾（视觉/逻辑零变化补丁）

- 新增 token：AppTypography heightFlush 1.0、heightRailLabel 1.2、fontSizeNavLabel 11、fontSizeRailLabel 12、fontSizeTimeHeaderCountdown 16、fontSizeOverviewMetric 18、fontSizeDetailTimer 36；AppSizes.detailActionMinHeight 46；AppRadius.s18/overviewCard；AppOpacity.overviewCardFill 0.28 / overviewCardBorder 0.16 / detailTimerBorder 0.4 / filterMoreSelected 0.7。
- 替换：home_shell 行高 1.0/1.2 与字号 11/12；repeat_editor 1.35/圆角/字重；app_theme 1.35/字重；stats_overview_card alpha 0.28/0.16、radius 18、字号 18；time_header 倒计时 16、圆角/图标；task_detail_widgets 字号 36/alpha 0.4/圆角/Size(0,46)；task_list_filter_gestures alpha 0.7；task_detail_screen 仅追加 1 行 import（part 限制）。
- 逐值一致；golden 26/26 原样通过；app_tokens_test 新增 5 项（共 49 项）。

### 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**870 / 870 passed**（865 + 新增 5）；定向回归 278 项通过。
- `emulator-5554`：最终纯净首装 3.10.2 空数据、7 索引、startup 正常；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 真机：仍无物理真机；Android 13 + Android 17 双模拟器已验证。

## 产物与签名

- `TimeTodo-v3.10.2-release.apk`：70,535,134 bytes（67.3 MB），SHA-256 `FFA99116C0E66B03C9FD8E9959FD5CB76A5C987674B252C2BAD39AFB30138544`。
- `TimeTodo-v3.10.2-release.aab`：65,974,268 bytes（62.9 MB），SHA-256 `60AE8EBAB12185D34F0AAB11E079353D0E12B0A3DC742B0AC22D209D6A553CD4`。
- 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 / AAB jarsigner 通过。
- 纯净 release：未传 SEED_DEMO；首装空数据；历史 v3.1.0–v3.10.1 保留。
