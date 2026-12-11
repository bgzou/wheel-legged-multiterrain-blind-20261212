# 公开工作与可复用基线（调研汇总，2026-12-12）

> 目的：给训练方案提供**有出处的现成配方**，避免从零发明。
> 每条都带链接；「未找到公开来源」的项已明确标注，不要当事实用。

---

## 1. 最重要的一条：有现成的 16-DoF 轮足配置可以改

**`fan-ziqi/robot_lab`**（IsaacLab 扩展）已经注册了 6 个轮足速度跟踪任务，其中
`RobotLab-Isaac-Velocity-Rough-Unitree-Go2W-v0` 是 16-DoF（12 腿 + 4 轮）的完整可跑配置：

- 仓库：<https://github.com/fan-ziqi/robot_lab>
- 关键文件：`source/robot_lab/robot_lab/tasks/manager_based/locomotion/velocity/config/wheeled/unitree_go2w/rough_env_cfg.py`
- 任务注册：同目录 `__init__.py`

**改造为 AS2-W 的最小改动集：**

| 项 | Go2W 现值 | 应改为 |
|---|---|---|
| 资产 cfg | `UNITREE_GO2W_CFG` | AS2-W 的 USD/URDF cfg |
| 关节命名 | `FL_hip_joint` … | **`FL_hip` / `FL_thigh` / `FL_calf` / `FL_foot`（无 `_joint` 后缀）** |
| 腿力矩 | 23.7 / 35.55 N·m | **60 / 60 / 90** |
| 轮力矩 / 轮速 | 23.7 N·m / 30.1 rad/s | **15 N·m / 98.47 rad/s** |
| 后腿 thigh 下限 | −0.5236 | **−1.300** |
| `base_height_l2.target_height` | 0.40 m | 需按 AS2-W 腿长（0.212+0.212）重标定 |

> ⚠️ 关节命名带不带 `_joint` 是**最容易踩的坑**：照抄 Go2W 配置会直接注册失败。

## 2. 轮足的关键实现经验（robot_lab Go2W 配置的实数）

**观测**
- 轮位置必须从关节位置观测里剔除（`joint_pos_rel_without_wheel`）——连续旋转的轮角是无意义高频输入；
- 关节速度统一缩放 **0.05**；但 AS2-W 轮速上限 98.47 rad/s × 0.05 ≈ 4.9，**已逼近归一化上限**，建议降到 **0.02**；
- 非对称 AC：`height_scan` 与 `base_lin_vel` **只给 critic**（`observations.policy.height_scan = None`）。

**动作**
- 腿：`JointPositionActionCfg`，`scale=0.25`（髋 0.125），`use_default_offset=True`；
- 轮：`JointVelocityActionCfg`，`scale=5.0`；
- clip 在动作单位上给 `(-100, 100)`（实际不限幅），真正限幅靠关节限位/速度限幅；
- **该配置层不暴露低通滤波**，靠 `action_rate_l2` 抑制高频抖动。

**奖励（真实权重，可直接起步）**

| 项 | 权重 | 备注 |
|---|---|---|
| `track_lin_vel_xy_exp` | +3.0 | std=0.5 |
| `track_ang_vel_z_exp` | +1.5 | std=0.5 |
| `upward` | +1.0 | 抑制趴地 |
| `feet_contact_without_cmd` | +0.1 | |
| `lin_vel_z_l2` | −2.0 | |
| `ang_vel_xy_l2` | −0.05 | |
| `joint_torques_l2`（腿） | −2.5e−5 | |
| `joint_acc_l2`（腿 / 轮） | −2.5e−7 / **−2.5e−9** | 轮比腿小 100 倍 |
| `joint_pos_limits` | −5.0 | |
| `joint_power` | −2e−5 | |
| `stand_still` | −2.0 | |
| `joint_pos_penalty` | −1.0 | |
| `joint_mirror` | −0.05 | |
| `action_rate_l2` | −0.01 | |
| `undesired_contacts` | −1.0 | |
| `contact_forces` | −1.5e−4 | |
| `is_terminated` | 0 | 关掉 |

**注意：足式那套步态奖励在轮足配置里全部被置 0**：`feet_air_time`、`feet_gait`、`feet_height`、
`feet_height_body`、`feet_slide`、`feet_stumble`、`feet_contact`、`wheel_vel_penalty`、
`joint_vel_l2`、`joint_torques_wheel_l2`、`base_height_l2`（权重 0，但 `target_height=0.40` 保留）。

## 3. 唯一同时满足「轮足 + 盲走 + 爬台阶」的公开配方

**ICRA 2024**：*Reinforcement Learning for Blind Stair Climbing with Legged and Wheeled-Legged Robots*
（arXiv:2402.06143，<https://arxiv.org/abs/2402.06143>）

可直接照抄的四件事：

1. **特权信息**：线速度、绝对机身高度、**1.6 × 1.0 m 网格的 187 维地形高度**、6 维轮接触力（5 步滑动平均 = 0.1 s）、摩擦系数；
2. **actor 观测**：角速度 ×0.25、投影重力 ×1.0、关节位置 ×1.0、关节速度 ×0.05、上一动作 ×1.0；
   噪声：角速度 ±20%、重力 ±5%、关节位置 ±1 rad、关节速度 ±150%；
3. **控制延迟**：以 50% 概率复用上一时刻状态计算动作（等效 20 ms 延迟）；另加 0–0.5 m/s、最多每 3 s 一次的随机推力；
4. **位置型任务表述**（该文明确说"对爬楼梯至关重要"）：`r_position` 权重 10.0（episode 最后 2 s 生效）、
   `r_pos_bias` 1.0、`r_stall` 1.0（速度 <0.1 m/s 且距目标 >0.5 m 时 −1）、`r_face_goal` 0.1。

**消融数字（很关键）**：去掉特权信息后，ANYmal-on-Wheels 的 14 cm 台阶成功率从 **93.2% 掉到 0.3%**
（同条件 Go1 是 99.7% → 15.4%）→ **轮足的盲走更依赖特权信息蒸馏**，非对称结构不是可选项。

## 4. 轮足特有的坑（论文+实测）

1. **摩擦开太高 → 学会"轮缘卡住台阶棱"的假技能**，仿真成立、真机必崩。必须把轮-台阶摩擦随机化并压低。
2. **轮式 yaw 漂移**是固有问题，靠**平滑斜坡地形**（0–8.5°）压制，不是靠奖励项。
3. **载荷集中在髋关节**（Go2-W 实测发热），解法是**周期性抬脚**分散负载。
4. **轮足动作是"位置 + 速度"混合，两者缩放差 ~20 倍**，必须分组。
5. **轮加速度惩罚比腿小两个数量级**，否则高速轮转被过度惩罚。
6. **轮速观测要归一化**（见 §2）。

## 5. 地形与课程（IsaacLab 官方现成件）

IsaacLab 官方 `ROUGH_TERRAINS_CFG` 是 **6 类**地形（不是 7 类）：

| 地形 | 比例 |
|---|---|
| `pyramid_stairs`（上台阶） | 0.2 |
| `pyramid_stairs_inv`（下台阶） | 0.2 |
| `boxes` | 0.2 |
| `random_rough` | 0.2 |
| `hf_pyramid_slope`（上坡） | 0.1 |
| `hf_pyramid_slope_inv`（下坡） | 0.1 |

- 地形块 8.0 × 8.0 m，`num_rows=10` / `num_cols=20`，`horizontal_scale=0.1`、`vertical_scale=0.005`、`slope_threshold=0.75`；
- **台阶高度范围 0.05–0.23 m**、阶宽 0.3 m、平台 3.0 m → **AS2-W 目标 10 cm 不需要改地形，只需改课程阈值**；
- 坡度 0–0.4 rad（0–22.9°）；随机粗糙 0.02–0.10 m；
- 课程：`max_init_terrain_level = 5`（robot_lab），`terrain_levels_vel` + 命令等级课程。

来源：<https://github.com/isaac-sim/IsaacLab/blob/main/source/isaaclab/isaaclab/terrains/config/rough.py>

## 6. 其他对标资产

- **官方 AS2-W 没有 MJCF**：`as2w_description/` 只有 `as2w.urdf` + `meshes/`；
  `unitree_mujoco` 只有 `go2w/`，没有 as2w → **MJCF/USD 必须自行从 URDF 转**。
- **官方没有 AS2-W 的 RL 代码**：`unitree_rl_gym` 只支持 go2/g1/h1/h1_2；`unitree_rl_lab` 只支持 Go2/H1/G1-29dof；
  两者都**没有轮足**。
- **官方 nominal 关节角/机身高度未公开**（URDF 零位 ≠ 站立姿态）。可用同族基线起步：
  Go2 的 hip ±0.1、thigh 前 0.8 / 后 1.0、calf −1.5，`action_scale=0.25`，`stiffness=20`，`damping=0.5`，`decimation=4`。
- 官方轮胎规格：**7 寸、Ø178 mm、宽 50 mm → r = 0.089 m**（若按此，轮速换算用 0.089；我们 MJCF 里的简化圆柱是 0.086，
  两者差 3%，训练用 0.086–0.089 都可接受，但**同一份配置里要统一**）。
- 官网标称「最大关节扭矩约 95 N·m」，而 URDF `effort` 是 60/90/15 → **训练约束用 URDF 值，峰值上限记 95**。

## 7. 同类平台对比（URDF 实测）

| 项 | **AS2-W** | Go2-W | B2-W |
|---|---|---|---|
| 驱动 DOF | 16 | 16 | 16 |
| 质量 | **26.00 kg** | 19.52 kg | 82.42 kg |
| 髋限位 | **±0.785（±45°）** | ±1.047（±60°） | ±0.87 |
| 小腿限位 | −2.7677 ~ −0.8133 | −2.7227 ~ −0.8378 | −2.82 ~ −0.43 |
| 髋/大腿/小腿力矩 | 60 / 60 / **90** | 23.7 / 23.7 / 35.55 | 200 / 200 / 320 |
| 轮力矩 / 轮速 | **15 N·m / 98.47 rad/s** | 23.7 / 30.1 | 20 / 50 |
| 轴距 | 0.4238 m | 0.3868 m | 0.657 m |

**结论**：AS2-W 是"**高力矩腿 + 高速低扭轮 + 窄髋**"的组合——
腿的力矩裕度比 Go2-W 大一倍多，但髋行程只有 75%、轮力矩只有 63%、轮速上限是 3.3 倍。
所以：**腿可以激进、轮必须保守（速度控制 + 限幅）、侧向能力先天弱。**

## 8. 未找到公开来源的项（不要编）

1. AS2-W 官方 MJCF / MuJoCo 模型；
2. AS2-W 官方 nominal 关节角与关节态机身高度；
3. AS2-W 官方 RL 训练/部署代码、SDK 文档、motion 数据集；
4. AS2-W 官方额定功率（kW）；
5. 轮足动作低通滤波的通用截止频率（该生态里不暴露，靠 `action_rate_l2`）。
