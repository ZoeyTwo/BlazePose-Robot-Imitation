<div align="center">

# 基于 BlazePose 的机器人人体姿势识别与模仿

**Human Pose Estimation & Robot Imitation with BlazePose**

从论文复现到仿真与实体机器人，一条完整的端侧姿态识别链路

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.9-0097A7?style=flat-square)
![TNN](https://img.shields.io/badge/TNN-腾讯轻量推理框架-0052D9?style=flat-square)
![Unity](https://img.shields.io/badge/Unity-2022.1-000000?style=flat-square&logo=unity&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-1.8.19-00979D?style=flat-square&logo=arduino&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-3DA639?style=flat-square)

<sub>2022 年本科毕业设计 · 哈尔滨工业大学</sub>

</div>

---

## 📌 项目简介

BlazePose 是 Google 提出的单目人体姿态估计模型，论文发表于 2020 年（[arXiv:2006.10204](https://arxiv.org/abs/2006.10204)）。它的特点是**两阶段**：先用检测器把人裁出来，再用热图 + 回归联合的分支预测 33 个关键点，因此可以在移动端做到实时。

这个项目做了三件事：

1. **复现** —— 用 LSP 数据集从零训练一个简化版网络，跑通热图分支与回归分支的两阶段训练；
2. **落地** —— 把训练得到的模型替换进 MediaPipe，在 PC、Android、Unity 三个端上跑起来；
3. **闭环** —— 把 33 个关键点映射成关节角度，驱动虚拟机器人和一个真实的舵机机器人。

---

## 🖼️ 效果

| PC 端实时检测 | Android 端（TNN） | 实体机器人模仿 |
|:---:|:---:|:---:|
| <img src="02.BlazePose_pc/result.jpg" width="300" /> | <img src="piture/app2.jpg" width="180" /> | <img src="piture/result_robot.gif" width="300" /> |

---

## 🏗️ 系统架构

```mermaid
flowchart LR
    subgraph 训练
        A[LSP 数据集<br/>14 关键点] --> B[BlazePose 网络<br/>热图分支]
        B --> C[回归分支微调]
        C --> D["model_ep106.h5"]
    end

    D -->|"TF → TFLite"| E[MediaPipe<br/>pose_landmark]
    D -->|"TF → TNN"| F[TNN 模型]

    G[摄像头 RGB] --> H{姿态估计}
    E --> H
    F --> H
    H --> I[33 个 3D 关键点]
    I --> J[PC 可视化<br/>Open3D 点云]
    I --> K[Unity 虚拟机器人<br/>UDP:5052]
    I --> L[Arduino 实体机器人<br/>串口 + 舵机]
```

---

## 📦 五个模块

| 目录 | 内容 | 文档 |
|---|---|---|
| `01.BlazePose_train_test` | 论文复现：网络结构、两阶段训练、测试与对比 | [train.md](01.BlazePose_train_test/train.md) |
| `02.BlazePose_pc` | PC 端：单图 / 摄像头 / 视频 / 抠图与 3D 点云 | [pc.md](02.BlazePose_pc/pc.md) |
| `03.BlazePose_app` | Android 端：基于腾讯 TNN 的移动端推理 | [app.md](03.BlazePose_app/app.md) |
| `04.BlazePose_unity` | Unity 虚拟机器人：33 关键点驱动的姿态跟踪 | [unity.md](04.BlazePose_unity/unity.md) |
| `05.BlazePose_robot` | Arduino + SG90 舵机的实体肘部模仿 | [robot.md](05.BlazePose_robot/robot.md) |

---

## 🧠 技术要点

### 1. 网络复现

BlazePose 的网络由两组子网构成：先做人体检测得到 ROI，再在 ROI 内回归关键点。复现时我把它简化成 **23 层** 的结构，训练分两步：

- **阶段一**：`train_mode = 0`，训练热图（heatmap）分支 —— 让网络学会「关键点大概率在哪」；
- **阶段二**：`train_mode = 1`，从热图分支的最佳 checkpoint 出发，联合微调回归分支，直接输出归一化坐标。

数据集用的是 **LSP**（14 个关键点，不含面部），关键点顺序在 `train.md` 里有完整说明。训练在 RTX 3090 Ti / Ubuntu 18.04 / Python 3.9 上完成，迭代到第 106 个 epoch 收敛。

### 2. 模型部署

训练产物 `.h5` 需要做两次转换：

| 目标端 | 转换路径 | 落地位置 |
|---|---|---|
| PC / Unity | `.h5` → `.tflite`（重命名 `pose_landmark_full.tflite`） | 替换 `mediapipe/modules/pose_landmark/` 下的官方模型 |
| Android | `.h5` → `.onnx` → `.tnnmodel` | TNN demo 工程的 `model/` 目录 |

这样做的关键点是：**接口不变，模型替换**。MediaPipe 的调用代码一行不用改，只是把官方权重换成了自己训练的，33 点输出格式保持一致。

### 3. 从关键点到机器人动作

- **虚拟机器人**：Python 端逐个计算 33 个关键点的相对位置，通过 UDP 发到 `127.0.0.1:5052`，Unity 侧的骨架接收后驱动模型；
- **实体机器人**：只取右肘三个点（12 肩 → 14 肘 → 16 腕），用 `math.atan2` 分别算出 $P_3P_2$ 与 $P_1P_2$ 相对 X 轴的角度，作差即得肘关节夹角，再经串口下发给 SG90 舵机。

$$\angle P_1P_2P_3 = \angle P_3P_2X - \angle P_1P_2X$$

---

## 📊 复现结果（LSP 数据集）

**精度**（`PCK@0.2`）

| 模型 | PCK@0.2 |
|---|---|
| BlazePose 官方 Heavy | 97.5 |
| BlazePose 官方 Full | 95.7 |
| BlazePose 官方 Lite | 93.5 |
| AlphaPose ResNet50 | 96.0 |
| Apple Vision | 88.6 |
| **本复现（Ours）** | **82.5** |

**速度**（AMD Ryzen 7 5800H / Radeon Graphics）

在笔记本 CPU 上仍能满足实时需求。精度上的差距主要来自缩小后的网络规模与 LSP 有限的标注量 —— 这是一个「复现 + 部署验证」性质的工程，不是刷 SOTA。

---

## 📁 目录结构

```
.
├── 01.BlazePose_train_test/   # 网络定义、训练/测试脚本、模型产物
│   ├── model.py  layers.py  data.py  config.py
│   ├── train.py  test.py  Explore.ipynb
│   └── model/                 # .tflite / .onnx
├── 02.BlazePose_pc/           # PC 端四种输入形态 + 演示视频
├── 03.BlazePose_app/          # Android demo（C++ / JNI / Java）
├── 04.BlazePose_unity/        # UDP 发送端 Python
├── 05.BlazePose_robot/        # Python 角度计算 + Arduino 固件
├── piture/                    # 文档配图
└── LICENSE                    # MIT
```

---

## 🚀 快速开始

各模块依赖不同，详细步骤见对应 md。最短路径：

```bash
# 1. 复现训练（需要 GPU）
cd 01.BlazePose_train_test
pip install tensorflow opencv-python numpy scipy
python train.py

# 2. PC 端实时检测（需要把 .tflite 放进 mediapipe 目录）
cd ../02.BlazePose_pc
pip install mediapipe open3d matplotlib
python camera.py

# 3. 实体机器人
cd ../05.BlazePose_robot
pip install pyserial
python robot.py            # 然后把 robot.ino 烧进 Arduino
```

---

## ⚠️ 仓库说明

本仓库是**代码展示版**，为了控制体积做了取舍：

| 未包含 | 原因 | 获取方式 |
|---|---|---|
| 毕业论文 / 答辩 PPT / 外文翻译 | 含个人信息与签名 | 私有归档，不公开 |
| `unity.rar` 工程（93 MB） | 体积过大 | 私有归档 |
| 完整 TNN 源码树（`source/tnn`） | 上游 vendored 代码 | 见 [Tencent/TNN](https://github.com/Tencent/TNN) |
| `model_ep106.h5` 完整权重 | 体积，且可用 tflite/onnx 替代 | 私有归档 |
| 两个 landmark tnn 模型 | 每个约 13 MB | 私有归档 |

---

## 📖 参考文献

```bibtex
@article{Bazarevsky2020BlazePoseOR,
  title   = {BlazePose: On-device Real-time Body Pose tracking},
  author  = {Valentin Bazarevsky and Ivan Grishchenko and Karthik Raveendran
             and Tyler Lixuan Zhu and Fangfang Zhang and M. Grundmann},
  journal = {ArXiv},
  year    = {2020},
  volume  = {abs/2006.10204}
}
```

## 📄 License

MIT © 2022 ZoeyTwo

<div align="center">
<sub>如果这个项目对你有帮助，点个 ⭐ 是最好的鼓励</sub>
</div>