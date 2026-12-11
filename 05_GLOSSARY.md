# 05 · 术语表

| 术语 | 含义 |
|---|---|
| **盲走 / blind locomotion** | 部署时策略不使用外部感知（相机/雷达/地形扫描），只用本体感知（编码器、IMU、轮速、指令） |
| **非对称 Actor-Critic** | Actor 只看"部署时能拿到的观测"，Critic 额外看特权信息（真实速度、地形高度扫描），训练期用 Critic 提供更好梯度 |
| **特权信息 / privileged info** | 训练才有的、部署拿不到的量（真值速度、高度扫描、摩擦系数等） |
| **actor 观测 o_P** | 本体历史 + 指令历史 + 上一动作，本方案 262 维 |
| **critic 输入 o_C** | o_P（无噪声）+ 真实线速度 + 高度扫描，本方案 452 维 |
| **decimation** | 一个控制步包含多少个物理步；50 Hz 控制 / 200 Hz 物理 → decimation=4 |
| **nominal pose（标称姿态）** | 关节的默认站立角，动作以它为基准叠加；腿用位置目标 `q = q_default + s·a` |
| **动作缩放 s_leg / s_wheel** | 动作 1.0 对应的物理量：腿是 rad，轮是 rad/s |
| **高度扫描 height_scan** | 机身周围栅格的地形相对高度，只给 critic；典型 17×11=187 维 |
| **地形课程 terrain curriculum** | 按机器人表现（行进距离/成功率）升降地形难度等级 |
| **DR / domain randomization** | 域随机化：随机化质量、摩擦、增益、延迟等，提升 sim2real 鲁棒性 |
| **ds（承重深蹲比）** | 同事项目的口径：爬升窗内承重腿膝角 < −2.03 rad 的时间占比；越小越好 |
| **root（root 高度）** | 机身质心（或其投影）离地高度；官方 ≈0.39 m |
| **CLIMBED / 登顶** | 逐轮 x/z 时间序列 + 顶平台持续窗 ≥0.6 s 的判据（不是瞬时到达） |
| **shank** | 小腿；"shank 贴地"指小腿与地面夹角过小（官方 44–51°，同事的只有 2–8°） |
| **airborne / 腾空** | 少于 2 个轮/足着地；持续 >0.2 s 记为事件，通常要惩罚 |
| **wheel_rolling 一致性** | 轮地纯滚动约束 `v_x − r·ω ≈ 0`；打滑时惩罚 |
| **rsl_rl** | ETH 的 PPO 实现，IsaacLab 官方支持，`OnPolicyRunner` 是入口 |
| **manager-based env** | IsaacLab 的标准组织方式：观测/奖励/终止/事件/课程都是可插拔的 term |
| **USD** | Isaac Sim 的场景描述格式；URDF 需要转 USD（或直接用 URDF importer） |
| **RoverX1** | DOBOT 的四足轮式机器人，本方案的参考对象（16 DoF，262/452 观测） |
| **AS2-W** | 本项目机器人：26 kg，12 腿 + 4 轮，髋 ±45°，膝不能伸直 |
