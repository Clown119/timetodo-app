# TimeTodo V3.10.3 发布说明

- 版本：`3.10.3+103`（versionName `3.10.3` / versionCode `103`）
- 发布日期：2026-12-26
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.10.3`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.10.3`

## 本版主题：覆盖率驱动补测（+142 项）与 2 个真实缺陷修复

### 1. 覆盖率补齐（10 个新测试文件，141 项 + 1 项回归）
- 基线全量 coverage：lines 10382/13130 = **79.1%**；针对低覆盖关键路径新增测试：
  - A 组 6 文件 59 项：task_list_actions（开始/暂停/继续/完成/删除/撤销/滑动/筛选滚动）、task_start_flow（无时长面板/快捷时长/取消/错误）、task_detail_handlers（完成/重开/取消/跳过/模板/编辑/删除/撤销/失败重试）、task_detail_screen_more（loading/error/notfound/记录/附件/重复规则入口）、task_detail_more（菜单矩阵/屏幕常亮）、task_form_sections_more（分组回填/内联新建/重复规则）。
  - B 组 4 文件 82 项：notification_service（47 项；MethodChannel mock 覆盖 init/权限/提醒调度/精确兜底/前台常驻/签名节流/错误路径）、inline_group_dialog（10）、task_form_pickers（9）、repeat_rule_form_more（16）。
- 定向覆盖率提升：notification_service 16/157→166/167（99.4%）；task_list_actions 0/81→80/80；task_start_flow 0/29→29/29；task_detail_handlers 24/56→56/56；task_detail_screen 13/33→33/33；task_detail_media 57/101→101/101；task_form_sections 25/48→48/48；inline_group_dialog 0/53→53/53（100%）；task_form_pickers 8/46→45/46；repeat_rule_form_screen 152/277→277/277。
- 仅测试辅助：`NotificationService` 新增 `@visibleForTesting static debugPlatformOverride` / `debugResetForTesting()`（生产行为不变；用于在 Windows 测试 host 进入 Android/iOS 分支）。

### 2. 真实缺陷修复
- **筛选栏 ScrollController 提前释放**：撤销条出现时会 dispose 筛选栏的 `_filterScroll`，筛选栏重建后横向滚动触发 “ScrollController was used after being disposed” 断言。修复：task_list_actions 不再提前 dispose；在 TaskListScreenState.dispose 中正确释放。回归测试覆盖“撤销条出现后滚动筛选栏”。
- **移除附件保存失败未处理**：`_removeAttachment` 的 saveTask 异常此前会外泄为未处理异步异常且无提示；现包入 try/catch + SnackBar“移除附件失败：…”，保存失败时不删除本地文件；新增测试验证提示与文件保留。
- 其它观察（未改，已记录）：detail 页“编辑规则”入口只 push 不重读规则（TaskForm 编辑返回会重读）；少数不可达/防御性分支（detail actions 永久删除条件、timerSection neutral、_deletingIds、_rescheduleTomorrow 无开始时间早退）。

### 3. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**1012 / 1012 passed**（V3.10.2 870 + 新增 142）。
- Golden：26/26 原样通过（未重生成）。
- `emulator-5554`：最终纯净首装 3.10.3 空数据、7 索引、startup 正常；smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1。
- 真机：仍无物理真机；Android 13 + Android 17 模拟器均验证。

## 产物与签名

- `TimeTodo-v3.10.3-release.apk`：70,535,138 bytes（67.3 MB），SHA-256 `725A20DD0D8DAA2024E9A4AFDA310DC0D55EF785814F959135486D810A8E75EF`。
- `TimeTodo-v3.10.3-release.aab`：65,974,465 bytes（62.9 MB），SHA-256 `44876E244B81E9970C17458E3F9D3B3E53A9F25E5493C00C3C5190E00415D88B`。
- 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 / AAB jarsigner 通过。
- 纯净 release：未传 SEED_DEMO；首装空数据；历史 v3.1.0–v3.10.2 保留。
