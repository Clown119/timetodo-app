# TimeTodo V3.4.0 发布说明

- 版本：`3.4.0+94`（versionName `3.4.0` / versionCode `94`）
- 发布日期：2026-12-25
- 包名：`io.github.clown119.timetodo`
- 源码归档：`https://github.com/Clown119/timetodo-code`（private，tag `v3.4.0`）
- 发布页：`https://github.com/Clown119/timetodo-app/releases/tag/v3.4.0`

## 本版主题：完成剩余体验项——筛选、搜索/记录、附件备份与平板布局

### 1. 首页筛选栏「主 3 + 更多筛选」
- 常驻主筛选：`全部 / 待办 / 已完成`（带计数）；`已超时 / 已取消 / 已跳过` 收进 `更多筛选 N`（N=三项计数之和）。
- 点击更多筛选打开悬浮圆角面板：标题/说明/关闭按钮 + 三个选项（图标、名称、N 项、当前选中高亮），点选立即应用并关闭。
- 当前筛选属于“更多”时，主栏会显示选中的额外筛选项（如 `已超时 1`），同时“更多筛选”保持选中态；保留左右滑动循环全部 6 个筛选与空态“查看全部”。

### 2. 无障碍语义补齐
- TaskCard：整卡 button + 打开提示；勾选 label 含标题（已完成/已取消/已跳过独立语义）；开始/暂停/继续按钮 Semantics 含任务标题，替代裸 tooltip。
- Hero 暂停/继续/完成、下一项提示、下一项 Hero 增加 button/打开提示；GroupHeader 单节点 `button + expanded + label + hint`；筛选 chip 语义含选中/计数，读屏不重复播报。

### 3. 搜索页改版
- 结果数量条（找到 N 条）+ 关键词高亮（标题/上下文）；状态筛选：全部 / 待办 / 已完成 / 其他（含各自计数，与关键词组合）。
- 按日期分组：今日 / 未来 / 过去 / 无日期（空组不显示，AppClock 计算）；匹配范围扩到文本记录、分组名；空结果“清除搜索”，筛选为空“查看全部 N 条”。
- 空 query 给出 2–3 个来自真实数据的可点击示例；360dp/1.3x 不溢出；16 项测试。

### 4. 文本记录自动保存与未保存保护
- 输入 1.5s debounce 自动保存（不关闭）；状态条：未保存 → 保存中… → 已保存 HH:mm / 保存失败，点此重试；保存串行队列，不丢失连续输入。
- 返回时若有未保存修改先 flush 保存；保存失败则留在页面并提示；无修改返回不触发保存；保存按钮仍保存并关闭；离开取消定时器。
- 字数统计（忽略空白）、预览/编辑切换保留、Markdown 渲染保留；14 项测试。

### 5. 备份附件打包（本地备份含附件副本）
- CLI 本地备份文件（auto/manual，`writeBackup`）新增可选 `attachments` 字段：`[{path,name,dataBase64,size}]`，按路径去重收集任务引用、位于 `filesDir/attachments` 内且存在的附件；缺失/越界/读取失败计为 skipped。
- 恢复：DB 事务后把缺失附件写回原 path（仅允许当前 attachments 目录内；拒绝 `..`、路径穿越、符号链接逃逸、Windows 段尾规则/ADS；坏 base64/声明大小不符/写失败跳过并计数；已有且大小一致保留，大小不符覆盖修复）；旧 v1/v2 无附件备份兼容（`backupFormatVersion` 保持 2）。
- `exportJson()` 默认不含附件（复制 JSON/剪贴板体积不变）；仅本地备份文件包含附件。
- 备份页：概况新增附件数量；提示改为“本地备份已含附件副本 / 复制与粘贴 JSON 仍不含附件”；恢复确认/创建/恢复 Snackbar 显示附件数量与缺失跳过；详情附件提示同步更新。
- 新增 9 项附件备份测试 + backup screen 2 项；emulator 实测：创建本地备份后 JSON 含 1 个附件（demo.txt 26 bytes base64），Snackbar“已包含 1 个附件”。

### 6. 宽屏 / 平板布局
- 新增 `AppLayout`：宽屏断点 720dp、内容最大宽度 840dp、NavigationRail 宽 80；`AppContentWidth` 窄屏原样返回（零布局变化）。
- `>=720dp` 时 HomeShell 使用 NavigationRail（图标+标签+角标/更新红点，沿用 nav keys/labels/selected/语义，抑制默认 Tab 尾缀），窄屏保留原底部导航；PageView 在窄↔宽切换时保留状态。
- 三个页面外层限宽 840 居中；FAB 位于内容列内、SnackBar 仍贴底；1024/1200、横屏 800x420、1.3x 均无溢出；10 项响应式测试。

### 7. 验证摘要
- `flutter analyze`：No issues found；`flutter test --timeout 60s`：**612 / 612 passed**（V3.3.0 551 + 新增 61；11 张 golden 中 3 张因筛选栏改版重生成）。
- `emulator-5554`：V3.4.0 全新首装空数据、smoke PASS 16 / FAIL 0 / WARN 0 / SKIP 1；种子数据实测筛选更多面板、已超时选中、搜索页高亮/分组、备份含附件、深色/1.3x 回归；详见验证报告。
- 真机：仍仅 `emulator-5554`，无物理真机；真机回归未完成（同前）。

## 产物与签名

- `TimeTodo-v3.4.0-release.apk`：69,338,570 bytes（66.1 MB），SHA-256 `7875C23BA7AE14C4CA1079DAC0B71392FEB9A3EB54839D4EF42ADCF06C633B00`。
- `TimeTodo-v3.4.0-release.aab`：65,000,019 bytes（62.0 MB），SHA-256 `7698DF25BAAB0ADFDCE4E6524EE6F0A1AFB19E538046A467C249CE3757A57903`。
- 正式 release 证书 SHA-256 `EB:1F:D5:B7:C6:6C:2F:BF:F8:B9:CC:2C:2C:3E:68:53:60:6E:43:88:B3:92:40:63:87:25:9A:00:8B:00:68:0D`；APK v2 校验通过、AAB jarsigner 校验通过。
- 纯净 release：未传 `SEED_DEMO`（release 默认关闭）；首装空数据；不含数据库、备份、shared_prefs、keystore 或用户信息。
- 历史版本：V3.1.0 / V3.1.1 / V3.1.2 / V3.2.0 / V3.3.0 的源码 tag 与 release 资产均保留。
- 备份兼容说明：`attachments` 为可选增量字段；旧版 app 会忽略新备份内的附件（DB 正常恢复、附件不还原），跨设备基础路径不同时附件跳过并计数。
