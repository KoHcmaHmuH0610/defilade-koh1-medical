# koh1 断肢 + 医疗体系

适用游戏：**Defilade v0.1.277（build 27690032）**  
当前版本：**v5.8.6**

为 Defilade 加入三阵营战地医疗建筑、断肢与分诊、担架后送、医疗兵 AI 和救护车联动的完整医疗玩法扩展。

## 下载
请在本仓库 Releases 中下载 `defilade-koh1-medical-v5.8.6.zip`。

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

## v5.8.6 更新（适配 Defilade v0.1.277 / build 27690032）
- 新 native profile `v277`：PROTOCOL 178；`Net.Msg` 新增 `PART=30`，koh1 通道顺延 `KOH1=31`
- 医院规则层：野战医院每队同时至多 1 座；医院医护 8；医疗车 2 辆（帐篷 1，座位 6）；搜索半径 帐篷 200 / 医院 280 / 修复站 220
- 野战医院建模扩展（三阵营）：屋顶白底绿十字、手术翼、救护车泊位、发电机/氧气罐/旗杆/通风
- 分级标识带：T1 绿 / T2 黄 / T3 红，样式 basic 单环 / surgery 双环 / rehab 斜跨带
- 后送头盔十字：后送伤员复用原生白底绿十字（与医疗兵同款）
- 医疗 AI 解耦：F9「医疗建造AI」只控制自动建造与选址，不影响后送派单与医疗兵 AI；net-full 客户端不派单
- 主动派遣 v4：ambulance / stretcher / self / wait 提示（3s 过期）驱动帐篷与救护车取目标
- 伤势代价双档：**真实档** 失血休克不可逆、104s 后送超时（倒地死亡 / 永久伤残 0.60）、感染 180s 转脓毒症（T3、瞄准×1.30、速度 1.0、tier≥2）；**默认档（联机友好，net-full 一律）** 失血×0.5、自然凝血、208s、不致死、永久伤残 0.70、脓毒症 360s（T2、瞄准×1.15、速度 1.3、tier≥1）
- 治疗门槛：真实档照旧；默认档降一档
- F9 概率档显示改为「默认 / 真实」

## 往期：v5.7.6 更新（Defilade v0.1.274）
- 新 native profile `v274`；协议 177；新增工具 `SQ_BREACH`=95 后 koh1 工具顺延为 FIELD_HOSPITAL=96、REHAB_STATION=97
- 单人 RTS SoloSplit 被误判为联机导致医疗建筑隐藏 / 医疗 AI 与后送关闭的问题修复；0.1.274 新增的 MpSplit 多核联机保持 net-safe
- 性能：gore 每帧热路径节流（残效稳定/伤势衰减 10Hz，无断肢单位跳过逐帧属性读写）
- 联机：FULL_STATE 按 state 指纹去重（2s 心跳，need 强制回复），断肢事件即时 mark_dirty；担架 transform 交由原生 NetMedical
- 医疗兵 v3 接入 0.1.274 新增 MedicWays.route 寻路
- 新医疗建筑判定补齐：take_down / rally_words / gambit_exit / gambit_tent 改用 Facility.is_medical
- 存档：koh1_state 加 schema，JSON 回读类型强制还原（22 单位往返 0 差异）
- 国际化：工具名改回英文源串，运行时注入 zh_CN 翻译（野战医院 / 修复站）

## 依赖
无。独立版自带 AVRT 与 v0.1.277 native overlay；可与 DefiladeSE / Realism+ 共存，但 koh1 本身由 AVRT 加载。

## 注意
- 需要 Defilade v0.1.274 / build 27669923
- 与“koh1 单独断肢”包二选一，不要同时启用
- 0.1.274 新增 Steam 启动门：请从 Steam 启动 Defilade
- 真实对局表现欢迎反馈
