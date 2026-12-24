# koh1 断肢 + 医疗体系

适用游戏：**Defilade v0.1.261（build 27568766）**  
当前版本：**v5.6.7**

为 Defilade 加入三阵营战地医疗建筑、断肢与分诊、担架后送、医疗兵 AI 和救护车联动的完整医疗玩法扩展。

## 下载
请在本仓库 Releases 中下载 `defilade-koh1-medical-v5.6.7.zip`。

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

## v5.6.7 更新
- 修复：单人 RTS（solosplit 双进程）被 koh1 误判为联机 net-safe，导致建造栏隐藏“野战医院 / 修复站”，并静默关闭医疗 AI / 后送；现已在 solosplit 下按单机处理
- 真联机（非 solosplit）行为保持不变
- `安装说明.txt` 更新为 v5.6.7 / v0.1.261

## 依赖
无。独立版自带 AVRT 与 v0.1.261 native overlay；可与 DefiladeSE / Realism+ 共存，但 koh1 本身由 AVRT 加载。

## 注意
- 需要 Defilade v0.1.261 / build 27568766
- 与“koh1 单独断肢”包二选一，不要同时启用
- 真实对局表现欢迎反馈
