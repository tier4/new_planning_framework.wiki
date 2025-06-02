# 🌀 Autoware Diffusion Planner Node

The [**Autoware Diffusion Planner Node**](https://github.com/danielsanchezaran/autoware_diffusion_planner) is a trajectory generation module for autonomous vehicles, designed to work within the [Autoware](https://www.autoware.org/) ecosystem. It leverages the [Diffusion Planner](https://github.com/ZhengYinan-AIR/Diffusion-Planner) model, as described in the paper ["Diffusion-Based Planning for Autonomous Driving with Flexible Guidance"](https://arxiv.org/abs/2501.15564) by Zheng et al.

This planner generates smooth, feasible, and safe trajectories by considering:

- Dynamic and static obstacles
- Vehicle kinematics
- User-defined constraints
- Lanelet2 map context
- Traffic signals and speed limits

It is implemented as a ROS 2 component node, making it easy to integrate into Autoware-based stacks. The node is aimed at working within the proposed [Autoware new planning framework](https://github.com/tier4/new_planning_framework).

---

## 🎯 Project Objectives

The primary goal of this planner is to **integrate the Diffusion Planner model into a ROS 2-based autonomous driving stack**, enabling:

- **Flexible and robust trajectory generation** using diffusion-based methods.
- **Seamless integration** with Autoware's new planning framework.
- **Real-time performance** suitable for deployment in autonomous vehicles. ~20ms processing time on a NVIDIA GeForce RTX 3090 GPU.

---

## 🔧 Features

- **Diffusion-based trajectory generation** for flexible and robust planning

https://github.com/user-attachments/assets/226b2ae6-ba8f-492a-a1e9-aee1994510d6


- **Integration with Lanelet2 maps** for lane-level context

![lanelet_map_integration](https://github.com/user-attachments/assets/e4f376e6-d90f-45e2-9af8-036aab6cb4ad)


- **Dynamic and static obstacle handling** using perception inputs

  

https://github.com/user-attachments/assets/f3b9965f-69ab-45ab-a7e2-cbaa28256f9c



- **Traffic signal and speed limit awareness**


https://github.com/user-attachments/assets/4a6c8200-6986-4c9d-938c-8ecc2f76cfe2




- **ONNX Runtime** inference for fast neural network execution
- **ROS 2 publishers** for planned trajectories, predicted objects, and debug markers

---

## 📥 Inputs

### Subscribed ROS 2 Topics

- `/input/odometry` (`nav_msgs/msg/Odometry`): Ego vehicle odometry
- `/input/acceleration` (`geometry_msgs/msg/AccelWithCovarianceStamped`): Ego acceleration
- `/input/tracked_objects` (`autoware_perception_msgs/msg/TrackedObjects`): Detected dynamic objects
- `/input/traffic_signals` (`autoware_perception_msgs/msg/TrafficLightGroupArray`): Traffic light states
- `/input/vector_map` (`autoware_map_msgs/msg/LaneletMapBin`): Lanelet2 map
- `/input/route` (`autoware_planning_msgs/msg/LaneletRoute`): Route information

---

## 📤 Outputs

- `/output/trajectory` (`autoware_planning_msgs/msg/Trajectory`): Planned trajectory for the ego vehicle
- `/output/trajectories` (`autoware_new_planning_msgs/msg/Trajectories`): Multiple candidate trajectories
- `/output/predicted_objects` (`autoware_perception_msgs/msg/PredictedObjects`): Predicted future states of dynamic objects
- `/debug/lane_marker` (`visualization_msgs/msg/MarkerArray`): Lane debug markers
- `/debug/route_marker` (`visualization_msgs/msg/MarkerArray`): Route debug markers

---

## ⚙️ Parameters

Parameters can be set via YAML (see `config/diffusion_planner.param.yaml`) or via the ROS 2 parameter server.

### Main Parameters

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `onnx_model_path` | string | "" | Path to the ONNX model file for the diffusion planner |
| `args_path` | string | "" | Path to model argument/configuration file |
| `planning_frequency_hz` | double | 10.0 | Planning frequency in Hz |
| `predict_neighbor_trajectory` | bool | false | Predict trajectories for neighbor agents |
| `update_traffic_light_group_info` | bool | false | Enable updating of traffic light group info |
| `traffic_light_group_msg_timeout_seconds` | double | 0.2 | Timeout for traffic light group messages (seconds) |

### Debug Parameters

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `debug_params.publish_debug_map` | bool | false | Publish debug map markers |
| `debug_params.publish_debug_route` | bool | false | Publish debug route markers |

---

## 📦 Checkpoint and Model Format

This planner uses a pretrained diffusion model exported to ONNX format. The inference node expects the following:

- A model checkpoint in `.onnx` format.
- A corresponding `args.json` file that specifies model architecture and hyperparameters.

> **Note:**  
> The `args.json` and `.onnx` files required to run this node will be provided at a later time.

---

## 🧪 Testing

Unit tests are provided and can be run with:

```bash
colcon test --packages-select autoware_diffusion_planner
colcon test-result --all
```

---

## 🛠️ Installation

### Dependencies

- [ONNX Runtime](https://github.com/microsoft/onnxruntime) (see `CMakeLists.txt` for required path and version)
- Autoware Universe packages
- Eigen3
- Lanelet2
- C++17

> ⚠️ **Note on ONNX Runtime:**  
> You need to manually download and point to the ONNX Runtime precompiled binaries, as it is not included in standard Autoware dependencies. Make sure to download a release that is compatible with your PC setup.  
> In `CMakeLists.txt` (line 7), update the ONNX Runtime path accordingly.  
> Tested onnxruntime releases:
 [onnxruntime v1.20.1 release (cuDNN 9.x support)](https://github.com/microsoft/onnxruntime/releases/tag/v1.20.1)
 [onnxruntime v1.18.0 release (cuDNN 8.x support)](https://github.com/microsoft/onnxruntime/releases/tag/v1.18.0)

> 💡 **CUDA Compatibility:**  
> There may be version mismatches between ONNX Runtime and your CUDA installation. This setup has been tested with:
>
> ```
> Cuda compilation tools, release 12.4, V12.4.131
> Build cuda_12.4.r12.4/compiler.34097967_0
> NVIDIA-SMI 570.124.06             Driver Version: 570.124.06     CUDA Version: 12.8
> onnxruntime v1.20.1 release
> ```

---

### Autoware Branches and Setup

To use this planner with the new Autoware planning architecture:

```bash
# Clone autoware with new planning framework support
git clone git@github.com:autowarefoundation/autoware.git
cd autoware
git checkout c506cdb109c3f7a068ad071 (compatibility with autoware has been only confirmed with this hash)
mkdir src
# Import Autoware repos
vcs import src < autoware.repos
cd src/launcher/autoware_launch/
git checkout feat/new_planning_framework-oss-autoware-compatible
cd ~/autoware
cd src/universe/external/
git clone https://github.com/tier4/new_planning_framework.git
cd new_planning_framework/
git checkout feat/diffusion-planner-support-universe-0.44.1
cd ~/autoware/src/universe/external/
git clone git@github.com:tier4/autoware_trajectory_optimizer.git 
git clone git@github.com:tier4/autoware_diffusion_planner.git
cd ~/autoware
#Then, build Autoware
rosdep install --from-paths src --ignore-src -r -y
colcon build  --symlink-install (...)
```

---

### Launch File Configuration

In the launch file located at:

```
src/universe/external/autoware_diffusion_planner/launch/diffusion_planner.launch.xml
```

Update the following parameter to point to your ONNX file and your args file:

```xml
<arg name="onnx_model_path" default="/absolute/path/to/your/model.onnx"/>
<arg name="args_path" default="/absolute/path/to/your/args.json"/>

```

> ℹ️ The `.onnx` and args.json files will be shared later.

---

## 🧾 Example Configuration

```yaml
onnx_model_path: "/path/to/diffusion_planner.onnx"
args_path: "/path/to/model_args.yaml"
planning_frequency_hz: 10.0
predict_neighbor_trajectory: false
update_traffic_light_group_info: true
traffic_light_group_msg_timeout_seconds: 0.2

debug_params:
  publish_debug_map: true
  publish_debug_route: false
```

---
## 🚀 Launching the Node

Launch the planner as a component node:

```bash
ros2 launch autoware_new_planning_launch new_planning.launch.xml map_path:=$HOME/autoware_map/sample_map/ vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit

```
This will launch the new planning framework architecture along with the diffusion planner node.

---

## ❗ Limitations

While the Diffusion Planner shows promising capabilities, there are several limitations to be aware of:

- **Route Termination**:  
  The route input to the model consists of a sequence of preferred lanelets from the current position to the goal region. However, **this route does not necessarily end exactly at the goal position**. As a result, the ego vehicle **may continue driving past the goal** instead of stopping at the target location.

- **Training Dataset Domain Gap**:  
  The current diffusion model checkpoint was trained on datasets using a **proprietary Lanelet2 map that is not publicly available**. Consequently, **performance may significantly degrade when running on other maps**, especially in environments with different topology or tagging conventions.

- **Route Adherence & Lane Changing**:  
  The model sometimes **fails to strictly follow the preferred lanelet route**. If the ego vehicle leaves the preferred lane (e.g., to avoid an obstacle), it tends to **only return to the route during curves**. It **seldom performs deliberate lane changes** to merge back into the correct route on straight segments.

- **Agent and Obstacle Avoidance**:  
  Although the planner **reacts to other agents and can perform avoidance maneuvers**, this behavior is **not fully reliable**. In some cases, **collisions with static or dynamic obstacles may still occur** due to ignored agents or insufficient context comprehension.

- **Lack of Static Object Context**:  
  Static environment context such as **traffic cones, guard rails, or construction barriers** is **not currently provided to the model**. Instead, an **empty tensor** is passed in their place, which can lead to **limited understanding of occlusions or drivable boundaries**.

---

## 🤝 Development & Contribution

- Follow the [Autoware coding guidelines](https://autowarefoundation.github.io/autoware-documentation/main/contributing/).
- Contributions, bug reports, and feature requests are welcome via GitHub issues and pull requests.

---

## 📚 References

- [Diffusion Planner (original repo)](https://github.com/ZhengYinan-AIR/Diffusion-Planner)
- ["Diffusion-Based Planning for Autonomous Driving with Flexible Guidance"](https://arxiv.org/abs/2501.15564)
- [Autoware Universe](https://github.com/autowarefoundation/autoware.universe)

---

## 📄 License

This package is released under the Apache 2.0 License.
