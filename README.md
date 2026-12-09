# Part II — Camera-Based Lane Following for TurtleBot3 Burger

This project runs on a remote computer using **ROS 2 Humble**. It uses **DeepLabV3-MobileNetV3** to segment yellow and white lane markings, estimates the lane centre and road curvature, and sends velocity commands to the robot through `geometry_msgs/msg/Twist`.

The lane-following node uses **camera images as its sensor input**. It starts in preview mode by default. A velocity publisher is created only when the `--drive` option is enabled.

## 1. Robot setup — start the base and camera

On the TurtleBot3 Raspberry Pi, start the robot base:

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30
export ROS_LOCALHOST_ONLY=0
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup robot.launch.py
```

This Humble bringup configuration reads the `LDS_MODEL` environment variable. If it has not already been configured on the robot, set it to the model actually installed on the base: `LDS-01`, `LDS-02`, or `LDS-03`. The lane-following node itself uses only the camera image.

If the existing camera driver is already publishing images, continue using it. To use the Raspberry Pi Camera launch file supplied with ROS 2 Humble, open another terminal on the robot and run:

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30 ROS_LOCALHOST_ONLY=0 TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup camera.launch.py format:=BGR888
```

## 2. Remote computer — preview first, then enable movement

On the remote computer:

```bash
cd /home/masters/Robotpart2
./run_lane.sh
```

To view the preview, open another terminal and run:

```bash
ros2 run rqt_image_view rqt_image_view
```

Select `/lane/overlay`. This terminal must also source ROS 2 Humble and set `ROS_DOMAIN_ID=30` and `ROS_LOCALHOST_ONLY=0`.

In the preview:
- **Yellow** indicates the detected yellow lane marking.
- **Cyan** indicates the detected white lane marking.
- The **red point** indicates the estimated lane centre used for steering.

Place the robot near the centre of the track, with the camera orientation similar to the orientation used when collecting the training data. Confirm that both lane boundaries can be detected. The node determines which side each colour occupies from the current image. If the robot is to follow the track in the opposite direction, restart the node.

After previewing, stop the node with `Ctrl-C` before the first movement test. Make sure teleoperation, Nav2, and any other lane-following controller have been stopped so that this node is the only publisher controlling the robot's velocity.

Start with a short, low-speed test:

```bash
./run_lane.sh --drive --speed 0.10 --duration 10
```

After confirming that the robot can negotiate turns reliably, increase the speed gradually. Run each command separately:

```bash
./run_lane.sh --drive --speed 0.16
./run_lane.sh --drive --speed 0.20
```

The speed value is the target speed on straight sections. At startup, position the robot so that both the yellow and white lane boundaries are visible. The program confirms their colour order and estimates the lane width. It slows down when entering a bend or moving away from the lane centre.

The TurtleBot3 Burger's specified maximum straight-line speed is 0.22 m/s. During turns, the program also limits the outer-wheel speed based on the robot's actual wheel track. Pressing `Ctrl-C` sends an explicit stop command. See the [ROBOTIS TurtleBot3 Burger specifications](https://emanual.robotis.com/docs/en/platform/turtlebot3/features/).

### Controller status messages

| Status | Robot behaviour |
|---|---|
| `SINGLE LINE` | Estimates the lane centre from the visible boundary using the known lane width, then continuously updates steering. Maximum speed: 0.055 m/s. Single-boundary tracking is enabled by default when the observation is reliable. `--single-limit` can limit the time since the last valid two-line observation. |
| `LANE GAP` | The camera image is still updating, but neither lane marking is clearly visible. If the robot was inside the lane before the markings disappeared, it follows the curvature of the last confirmed path at up to 0.05 m/s, slowing down during the latter half of the allowed window. Tracking resumes after two consecutive frames confirm the lane again. |
| `ALIGN TO LANE` | In a sharp turn, if the robot is heading towards a lane boundary but the lane direction can still be estimated reliably, forward movement is paused and the robot rotates in place towards the inside of the lane. It then resumes forward movement. Alignment is limited to 1.4 seconds. |
| `NO LANE` / `EDGE STOP` | The lane-loss window has expired, there is no reliable path to continue following, or the robot is too close to the edge. The default lane-loss window is 1 second, measured from the last reliable tracked frame. `--gap-limit` can be set from 0 to 3 seconds; 0 means stop immediately when the lane is lost. |
| `CAMERA TIMEOUT` | The camera stream has stopped or the image is stale, so the robot stops. Tracking can recover after a short delay when two consecutive reliable single-line frames arrive. If more than three image-timeout periods have passed since the last reliable tracking, both lane boundaries must be confirmed again. |

### Compressed camera images

For a full-lap test using compressed images and a straight-line target speed of 0.16 m/s, run:

```bash
./run_lane.sh --transport compressed --drive --speed 0.16
```

This command keeps running until you return to the start and press `Ctrl-C` to stop the robot.

If wireless bandwidth is limited and the camera already publishes a compressed image topic, use `./run_lane.sh --transport compressed`. Add `--drive` to enable movement.

Default image topics:
- Raw images: `/camera/image_raw`
- Compressed images: `/camera/image_raw/compressed`

Use `--image-topic` and `--cmd-topic` to select different topics.

By default, the node checks image freshness using camera timestamps. If `CAMERA TIMEOUT` remains on screen, check the topic name, message frequency, network connection, and system clocks on both computers. When replaying a bag file with old timestamps, `--no-check-stamp` can be used while retaining the receive-timeout protection.

Useful ROS 2 diagnostics:

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=30 ROS_LOCALHOST_ONLY=0
ros2 topic list -t
ros2 topic info /cmd_vel -v
ros2 topic hz /camera/image_raw
```

## 3. Training, evaluation, and model export

The local launch scripts can reuse the existing Python environment at `/home/masters/part2/.venv-lab`. Alternatively, set `ROBOTPART2_PYTHON` to another Python 3.10 environment containing PyTorch, torchvision, Pillow, OpenCV, and the ROS 2 Python bindings.

On a new computer with ROS 2 Humble installed, a virtual environment can be created with access to the system ROS packages:

```bash
python3 -m venv --system-site-packages .venv
./.venv/bin/python -m pip install -r requirements-training.txt
```

The included trained model can be used directly for inference.

To train again, assign a new output directory to the experiment. The training script prepares the labels, trains the model, evaluates the best validation checkpoint on the test set, and exports deployment-ready weights:

```bash
ROBOTPART2_RUN=runs/part2_new ./train_lane.sh
./run_lane.sh --checkpoint runs/part2_new/lane_model.pt
```

To reproduce the higher-resolution fine-tuning run, initialise from the existing lane model and update the weights using all 194 training images:

```bash
ROBOTPART2_RUN=runs/part2_refine_new ./train_lane.sh \
  --epochs 2 --height 288 --width 384 --threads 5 --lr 0.00025 \
  --init-checkpoint /home/masters/part2/runs/lane_v1_partial/best.pt
```

The training inputs contain:
- 174 images with JSON polygon annotations.
- 20 images with class-index PNG masks.
- 61 validation images.
- 40 test images.

Data preparation pairs files strictly by their grouped paths. Thirty-nine JSON annotation files for which no corresponding image could be found within the relevant split are excluded from computation; see `reports/dataset_audit.json`.

The original training dataset is not included in this GitHub package because of its size and to avoid redistributing data without confirming permission. Place the authorised dataset in `dataset/` using the expected `train/`, `validation/`, and `test/` structure before retraining. The mean yellow/white lane IoU on the validation set is used for model selection.

**Dataset limitation:** The current split contains different frames from the same recording sequence across the training, validation, and test sets. Therefore, the test metrics describe performance on this particular test split and should not be interpreted as a fully independent measure of generalisation to unseen recording sessions. Real-robot stability should be assessed through track trials.

## 4. Project structure

- `run_lane.sh`, `lane_follower.py`, and `lane_control.py` provide the ROS 2 entry point, image-processing pipeline, and velocity control.
- `train_lane.sh` and `lane_seg/` provide data conversion, model training, inference, evaluation, and export.
- `models/lane_model.pt` contains the trained model used by the lane-following node.
- `reports/` contains the dataset audit, validation and test metrics for the selected model, and offline ROS 2 replay results.
- `tests/` contains automated tests for lane-control behaviour.

## 5. Acknowledgements and course-use note

This project reuses the model-training and lane-following approach from the existing `part2` work and was implemented with assistance from OpenAI Codex.

The course material's page 13 states that obtaining code from ChatGPT is prohibited and asks students to acknowledge sources of inspiration. If this project is being submitted for course assessment, confirm with the instructor what forms of AI assistance are permitted and disclose assistance accurately according to the course rules.
