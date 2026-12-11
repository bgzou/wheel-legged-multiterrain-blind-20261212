# 02 · 背景速览（15 分钟）

## 1. 机器人

- **AS2-W**：Unitree 风格四足轮式（12 腿关节 + 4 驱动轮），26.0 kg，官方描述包
  <https://github.com/unitreerobotics/unitree_ros/tree/master/robots/as2w_description>。
- 关键构型（详见 `assets/AS2W-hardware.md`）：髋 ±45°、膝限位纯负 [-2.77, -0.81]（**腿不能伸直**）、
  轮半径 86 mm、轴距 0.424 m / 轮距 0.331 m、轮力矩 15 N·m、部署轮速上限 0.65 m/s 表面速度（7.56 rad/s）。
- 官方运控的站立姿态（我们从官方 log 反推）：thigh 前 0.68 / 后 0.76、calf −1.44、hip ∓0.17、root ≈ 0.39 m。

## 2. 我们有什么

| 资源 | 位置 | 说明 |
|---|---|---|
| 训练机 | gpufree L40（`pt2r3j0g-38rxmd3v.ah02restapi.gpufree.cn:30022`） | 单卡 L40 46 GB，128 核，Ubuntu 24.04.5 |
| 训练环境 | 该机 `/opt/isaaclab-venv` | IsaacLab **28.0.0** + Isaac Sim **6.2.0** + torch **2.11.0+cu130**（预装） |
| 资产 | `assets/as2w.urdf` + 本地 `unitree_ros/robots/as2w_description/meshes/*.STL` | URDF + 18 个 STL；USD 需转换 |
| 本地工作区 | `D:\Projects\Athena\运动控制\Collie\yutao楼梯训练\` | 文档、工具、历史核心包 |
| 同事仓库 | <https://github.com/YuTaoV5/as2w-stair> | 上一轮尝试（见 §4） |

## 3. 我们已有的工具（不用你设计）

- `tools/remote.py`：工作站 ↔ 服务器的 SSH/SFTP 统一入口（跑命令、传目录、分片推大文件）；
- 服务器上 `bin/py`：IsaacLab venv 的包装（注入 `LD_LIBRARY_PATH`，否则 `import ctypes` 会炸）；
- `bin/doctor.sh`：GPU/磁盘/环境/资产自检；
- MuJoCo 3.2.3 venv：用于部署前仿真复核。

## 4. 上一轮尝试（同事）为什么没成

`https://github.com/YuTaoV5/as2w-stair`，手工 shaping + 官方策略反推，跑了几十个 block：

**成绩**

- 5–10 cm 四级台阶可用；10 cm 基线：8/8 登顶、0 摔倒、承重深蹲比 16.65%、root 0.326；
- 12 cm 能爬 7/8，但承重 ds 49%（姿态失守）。

**结论（已证伪的路线，别再走）**

1. "先爬上去，再修姿态"——姿态一修，成功率就掉；
2. "逐级重训"（5→6→7→8 cm 各训一轮）——8 cm 微调反而退化，零样本迁移反而更好；
3. "9 cm 以上靠训练量堆"——9 cm 是几何/合同墙，不是训练量问题；
4. 门控（gating）会把深蹲放大。

**他们真正的瓶颈（我们的方案必须正面解决）**

- 后轮抬升不足（后轮翻越台阶时 z 只有 0.1–0.2 m）；
- 前小腿 shank 贴地（前 shank 与地面夹角 2°/8°，官方 44–51°）；
- 用深蹲换高度（root 从 0.39 掉到 0.326）。

## 5. 为什么这次要"重新端到端"

不是因为上一轮完全没成果，而是因为：

1. 那套栈是**从官方策略反推 + 手工 shaping**，参数 100+，耦合重、难定位；
2. 它的观测/动作合同是为"楼梯专项"定制的，不适合"多地形通用盲走"；
3. 我们想要的是**从零、标准 IsaacLab manager-based 流程**的一版：可复现、可扩展、便于后续
   加地形/加技能，而不是继续在定制栈上打补丁。

## 6. 参照方案（DOBOT RoverX1）

一份完整的竞品训练方案（1094 行）已归档在 `assets/DOBOT-RoverX1-recipe.md`：
非对称 AC（262/452）、16 维混合动作、26 项奖励、7 类地形课程、DR 清单、50/200 Hz。
**它是方法参照，不是参数来源**——两家平台的构型不同（见 `assets/AS2W-vs-DOBOT.md`）。

## 7. 时间与算力

- 单卡 L40 46 GB；目标 envs 4096（需实测显存，可能要降到 2048）；
- 预期每段 4–12 小时；整体 3–5 天可跑完 M0–M4；
- 我们**不是**要一次训到 0.17 m，而是先把 M0–M2 跑通，再用课程推高度。
