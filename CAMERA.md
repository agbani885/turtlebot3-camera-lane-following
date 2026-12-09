# 小车相机和电脑监控

## 在小车上启动相机

将 `start_camera.sh` 复制到 TurtleBot3 的 Raspberry Pi，再通过 SSH 或小车终端运行：

```bash
bash start_camera.sh
```

这会以 640 × 480 启动 Pi 排线相机，发布 `/camera/image_raw`。如果是 USB 摄像头，改用 `bash start_camera.sh usb /dev/video0`。按 Ctrl-C 停止相机。底盘若需运动，请另外启动原有的 `robot.launch.py`。

两端连同一网络，ROS 域设为 30，`ROS_LOCALHOST_ONLY=0`。脚本已设置这两个值。如果小车原来的相机驱动已发布同一话题，沿用当前相机节点即可。

## 在电脑上看画面

从电脑桌面的终端打开监控：

```bash
cd /home/masters/Robotpart2
./monitor_camera.sh
```

左侧是相机画面、分辨率和接收帧率，右侧是巡线识别。要显示右侧画面，在另一个终端运行 `./run_lane.sh` 启动静止预览。如果巡线程序已经在运行，可以直接打开监控。画面停更后会保留最后一帧并标记 `NO SIGNAL`。按 Q、Esc 或 Ctrl-C 退出。

仅看相机可以运行 `./monitor_camera.sh --raw-only`。如果现有相机发布的是 `/camera/image_raw/compressed`，则用 `./monitor_camera.sh --transport compressed`，巡线预览也使用相同参数。其他话题名可通过 `--image-topic` 和 `--overlay-topic` 指定。

相机驱动说明见 [ROBOTIS Raspberry Pi Camera](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_examples/) 和 [ROS v4l2_camera](https://index.ros.org/p/v4l2_camera/)。
