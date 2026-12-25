# koh1 断肢 + 医疗体系

适用游戏：**Defilade v0.1.274（build 27669923）**  
当前版本：**v5.7.6**

为 Defilade 加入三阵营战地医疗建筑、断肢与分诊、担架后送、医疗兵 AI 和救护车联动的完整医疗玩法扩展。

## 下载
请在本仓库 Releases 中下载 `defilade-koh1-medical-v5.7.6.zip`。

## 功能
- 断肢、截肢、断肢效果
- 蓝/红/叛军三阵营医疗帐篷、野战医院、修复站
- 医疗建筑新模型（9 个分建筑 GLB）
- basic / surgery / rehab 分诊
- 单腿 prefer_if_idle、双腿 must_wait、grace 回退
- 担架、医护人员、后送与床位预留
- 医疗兵 AI v3：威胁判断、目标/路线暴露、安全窗口、等待/接近/中止/撤退
- 医疗 AI 医疗建筑网络与动态上限
- 救护车 / Medevac 状态联动
- F9 医疗 / 断肢面板与医疗手册

## 安装
1. 解压压缩包
2. 运行 `install-oneclick.ps1`（或 `一键安装-独立版.cmd`）
3. 启动游戏，按 F9 打开面板
4. 不会替换原版 `Defilade.pck`

## v5.7.6 更新（适配 Defilade v0.1.274）
- 新 native profile `v274`；协议 177；新增工具 `SQ_BREACH`=95 后 koh1 工具顺延为 FIELD_HOSPITAL=96、REHAB_STATION=97
- 单人 RTS SoloSplit 被误判为联机导致医疗建筑隐藏 / 医疗 AI 与后送关闭的问题修复；0.1.274 新增的 MpSplit 多核联机保持 net-safe
- 性能：gore 每帧热路径节流（残效稳定/伤势衰减 10Hz，无断肢单位跳过逐帧属性读写）
- 联机：FULL_STATE 按 state 指纹去重（2s 心跳，need 强制回复），断肢事件即时 mark_dirty；担架 transform 交由原生 NetMedical
- 医疗兵 v3 接入 0.1.274 新增 MedicWays.route 寻路
- 新医疗建筑判定补齐：take_down / rally_words / gambit_exit / gambit_tent 改用 Facility.is_medical
- 存档：koh1_state 加 schema，JSON 回读类型强制还原（22 单位往返 0 差异）
- 国际化：工具名改回英文源串，运行时注入 zh_CN 翻译（野战医院 / 修复站）

## 依赖
无。独立版自带 AVRT 与 v0.1.274 native overlay；可与 DefiladeSE / Realism+ 共存，但 koh1 本身由 AVRT 加载。

## 注意
- 需要 Defilade v0.1.274 / build 27669923
- 与“koh1 单独断肢”包二选一，不要同时启用
- 0.1.274 新增 Steam 启动门：请从 Steam 启动 Defilade
- 真实对局表现欢迎反馈
