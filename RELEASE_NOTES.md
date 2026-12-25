# TimeTodo V3.10.0 发布说明

- 版本：`3.10.0+100`（versionName `3.10.0` / versionCode `100`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.0`

## 本版主题：Design Token 最终收尾 + 无障碍语义最终收尾

### 1. Design Token 最终收尾（内联常量，33 个新 token）
- 将 V3.7 报告列出的剩余内联设计常量逐值迁移：
  - AppSpacing.s11；AppSizes.sectionBarWidth/Height、sheetMaxHeightFactor 0.88、sheetMinHeight 240；AppMotion.filterReveal 220ms/filterSwipeCooldown 500ms/notesAutoSave 1500ms（仅命名，时序不变）；
  - AppOpacity：Hero 渐变混合 0.58/0.72；备份 alpha 0.7/0.6/0.55/0.3/0.7；年度热力图强度公式 13 个（base/step/min/max/countCap，逐值等价）；
  - AppElevation.cardShadowBlur 10/Offset(0,3)、appIconGlowBlur 18/Offset(0,6)；TintedBadge contrastLerpStep 0.05/20；
  - 复用已有 token（tintedIcon/tintedSurface/sectionDivider 等）。
- 迁移文件：backup_screen、task_list_builders、version_info_sheet、task_card、day_tasks_screen、task_notes_screen、stats_calendar_widgets、app_badge、app_bottom_sheet；app_tokens_test 新增 V3.10 内联常量用例（共 40 项）。
- 视觉/时序零变化：golden 26/26 原样通过；行为阈值（Dismissible 0.7、日期逻辑等）与 WCAG +0.05 保留原值。

### 2. 无障碍语义最终收尾
- **更新页错误 liveRegion**：检查失败/下载失败/安装失败卡把「标题 + 友好摘要」合并为唯一 liveRegion 节点；重试/刷新/查看详情/复制说明仍独立可聚焦；错误清除后 live 节点消失。
- **折叠更新说明**：折叠时只读摘要（“更新说明已折叠：…前 60 字 + 展开提示”）并排除被裁正文，展开后恢复逐段普通文本可读；保留 SelectionArea 长按复制与“复制更新说明”按钮；短说明行为不变。
- **搜索页**：搜索框标签；提示/空态单节点；结果数量单 liveRegion（含筛选时合并说明）；筛选 chip container/enabled/hint；结果行合并为 button 节点（标题、时间、分组、状态、命中摘要、hint=打开任务详情），内部不重复朗读。
- **QuickAdd 已识别卡**：单个 button 节点（“已识别：…，标题「…」”，hint 点击调整），内部文字/星标不再单独读；冲突卡 live 摘要与已识别卡不重复。
- 新增 `semantics_v310_test` 10 项；既有 semantics 16 + v38 12 + update/search/quickadd 回归全部通过。

### 3. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**861 / 861 passed**（V3.9.0 845 + 新增 16；golden 26/26 原样通过）。
- Windows/Linux 双平台 golden 基线（V3.9 测试基础设施）继续生效；本版无视觉变化、未重生成 golden。
- `emulator-5554`：最终纯净首装 3.10.0 空数据、7 索引、startup 正常；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- V3.9.0 轮已完成：emulator SHA-256 校验通过 → 系统安装器 → 实际升级 3.9.0（本地镜像同一 APK 字节；纯公网直连仍受模拟器带宽/连接重置影响）；本版未改更新校验逻辑。
- 真机：仍仅 `emulator-5554`，无物理真机。

## 产物与签名

- `TimeTodo-v3.10.0-release.apk`：70,535,138 bytes（67.3 MB），SHA-256 `FF8C59AEE1139D4D26A0F64E12299CD503E670760E269FABFFA5AC4C7D46A943`。
- `TimeTodo-v3.10.0-release.aab`：65,974,349 bytes（62.9 MB），SHA-256 `558EE5DA7E4CD8E3D6671DC3E4A0E21BD7098165B9B1D5E341008EC99C193FB1`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`；首装空数据；历史 v3.1.0–v3.9.0 保留。
