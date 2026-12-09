# Part II · TurtleBot3 Burger 相机巡线

在 ROS 2 Humble 的远程电脑上，用 DeepLabV3-MobileNetV3 分割黄线和白线，估计车道中心和弯道走向，再通过 `geometry_msgs/msg/Twist` 向底盘发速度。节点的传感器输入只有相机画面。程序默认预览，启用 `--drive` 后才创建速度发布者。

## 1. 小车端 · 按原来的设置启动底盘和相机

在 TurtleBot3 的 Raspberry Pi 上执行：

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=0
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup robot.launch.py
```

这版 Humble bringup 读取 `LDS_MODEL`。如果小车环境尚未配置该变量，按底盘实际使用的型号设置为 `LDS-01`、`LDS-02` 或 `LDS-03`。巡线节点只使用相机画面。

如果原来的相机驱动已发布图像，继续用它。使用 ROS Humble 的 Raspberry Pi Camera 启动文件时，在小车的另一个终端执行：

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30 ROS_LOCALHOST_ONLY=0 TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup camera.launch.py format:=BGR888
```

## 2. 电脑端 · 先预览，再启动运动

```bash
cd /home/masters/Robotpart2
./run_lane.sh
```

预览可在另一终端用 `ros2 run rqt_image_view rqt_image_view` 查看 `/lane/overlay`。该终端也需加载 Humble，并设 `ROS_DOMAIN_ID=30`、`ROS_LOCALHOST_ONLY=0`。预览中黄色和青色分别对应黄线和白线，红点表示用于转向的车道中心估计。将车摆在赛道中央，使相机朝向与数据拍摄时相近，确认左右线都能识别。节点根据当前画面自动判断两种颜色在哪一侧，反向跑时重启节点。

预览后按 Ctrl-C 结束预览，再做第一次实车短跑。让 teleop、Nav2 或原有巡线控制器退出，给底盘保留这一个速度发布者：

```bash
./run_lane.sh --drive --speed 0.10 --duration 10
```

短跑确认能稳定过弯之后，可以逐步测试比赛速度：

```bash
./run_lane.sh --drive --speed 0.16
./run_lane.sh --drive --speed 0.20
```

每次单独运行一条命令。速度是直道目标值。起步时把车摆在能看清黄、白两线的位置，程序会确认颜色顺序并估计车道宽度。入弯或偏离车道中心时会减速。硬件标称直线速度上限为 0.22 m/s，程序在转弯时还根据实际轮距限制外侧轮速度。Ctrl-C 会主动发停车命令。[ROBOTIS Burger 规格](https://emanual.robotis.com/docs/en/platform/turtlebot3/features/)

| 终端状态 | 小车动作 |
|---|---|
| `SINGLE LINE` | 按已知车道宽度从可见边界推算中心，持续更新转向，最高 0.055 m/s。默认在单线可靠时持续跟踪。可用 `--single-limit 秒数` 限制距上一次有效双线观测的时间。 |
| `LANE GAP` | 画面持续更新但两条线都看不清。若丢线前处于车道内，沿最后一次确认的曲率以最高 0.05 m/s 行驶，在窗口后半段减速。连续两帧重新确认车道后恢复跟踪。 |
| `ALIGN TO LANE` | 急弯里车头偏向边线、仍能可靠判断车道方向时，暂停前进，朝车道内侧原地回正。回正后继续走，最多转 1.4 秒。 |
| `NO LANE` / `EDGE STOP` | 丢线窗口用尽、缺少可延续的可靠轨迹或过于靠边时停车。默认窗口为 1 秒，从最后一帧可靠轨迹开始计算。`--gap-limit` 可设为 0 到 3 秒，0 表示丢线即停。 |
| `CAMERA TIMEOUT` | 相机断流或图像过期时停车。短时延迟后，连续两帧可靠单线也能恢复跟踪。若距最后一次可靠跟踪已超过三个图像超时周期，需重新确认双线。 |

使用压缩图像、直道目标 0.16 m/s 的整圈试跑命令如下。该命令持续运行，回到起点可按 Ctrl-C 停车。

```bash
./run_lane.sh --transport compressed --drive --speed 0.16
```

无线带宽紧张、且相机已有压缩话题时可用 `./run_lane.sh --transport compressed`，启用运动时在同一条命令上加 `--drive`。原始图像默认 `/camera/image_raw`，压缩图像默认 `/camera/image_raw/compressed`。可通过 `--image-topic`、`--cmd-topic` 指定不同的话题。节点默认用相机时间戳检查图像是否过期。若一直显示 `CAMERA TIMEOUT`，先检查话题名称、消息频率、网络和两台机器的系统时钟；回放使用旧时间戳的 bag 时，可用 `--no-check-stamp` 并保留接收超时保护。

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30 ROS_LOCALHOST_ONLY=0
ros2 topic list -t
ros2 topic info /cmd_vel -v
ros2 topic hz /camera/image_raw
```

## 3. 训练、评估和导出

本机启动脚本可复用现有的 `/home/masters/part2/.venv-lab`。也可以通过 `ROBOTPART2_PYTHON` 指定另一个含 PyTorch、torchvision、Pillow、OpenCV 和 ROS 2 Python 绑定的 Python 3.10 环境。新机器可以在安装 Humble 的系统 Python 环境上用 `python3 -m venv --system-site-packages .venv` 和 `./.venv/bin/python -m pip install -r requirements-training.txt` 建环境。默认模型可直接运行。

重新训练时给实验指定新目录。脚本负责准备标签、训练、在测试集评估最佳验证模型并导出可部署权重：

```bash
ROBOTPART2_RUN=runs/part2_new ./train_lane.sh
./run_lane.sh --checkpoint runs/part2_new/lane_model.pt
```

如需复现本次较高分辨率的微调，使用原有赛道模型作权重初始化，并让脚本用当前全部 194 张训练图更新权重：

```bash
ROBOTPART2_RUN=runs/part2_refine_new ./train_lane.sh \
  --epochs 2 --height 288 --width 384 --threads 5 --lr 0.00025 \
  --init-checkpoint /home/masters/part2/runs/lane_v1_partial/best.pt
```

训练输入包括 174 张有 JSON 多边形的图和 20 张有类别索引 PNG 掩膜的图，验证集 61 张，测试集 40 张。数据准备按分组路径严格配对，39 份在对应集合内找不到原图的 JSON 不参与计算，见 `reports/dataset_audit.json`。原始数据保存在 `dataset/`。验证集黄白线平均 IoU 用于选模型。现有切分在各集合间包含同一拍摄序列中的不同画面，测试指标反映现有测试集，实车稳定性以赛道试跑为准。

## 文件

- `run_lane.sh`、`lane_follower.py` 和 `lane_control.py` 提供 ROS 2 入口、图像处理和速度控制。
- `train_lane.sh` 和 `lane_seg/` 提供数据转换、模型训练、推理、评估和导出。
- `models/lane_model.pt` 是供巡线节点调用的模型。
- `reports/` 保存数据审计、选定模型的验证和测试指标、离线 ROS 2 回放结果。

本工程复用了已有 `part2` 的模型训练和巡线思路，并使用 OpenAI Codex 协助实现。课程材料第 13 页把从 ChatGPT 获取代码列为禁止事项，并要求注明灵感来源。若打算把本工程用于课程提交，先向老师确认允许的使用范围。
