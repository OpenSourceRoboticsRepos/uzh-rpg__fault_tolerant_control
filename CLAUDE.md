# CLAUDE.md

## What this is
Code for Sun, Cioffi, de Visser, Scaramuzza, "Autonomous Quadrotor Flight Despite
Rotor Failure With Onboard Vision Sensors: Frames vs. Events", RA-L 6(2), 2021
(DOI 10.1109/LRA.2020.3048875). ROS 1 (Melodic, Ubuntu 18.04) catkin workspace
packages:

- `ftc_ctrl` – fault-tolerant flight controller (nonlinear dynamic inversion,
  primary-axis method). Node `ftc_ctrl` subscribes `state_est`
  (`quad_msgs/QuadStateEstimate`), `reference_pos` (`geometry_msgs/Point`),
  `start_rotors` / `stop_rotors` (`std_msgs/Empty`), `joy`; publishes
  `control_command` (per-rotor throttle) at `ctrl_rate`. `stop_rotors`
  switches to failure mode for rotor `failed_prop` (parameters/*.yaml).
  Horizontal position control is active only after joystick button 3
  (`use_vio_`, `ftc_ctrl.cpp` joyCallback); otherwise only altitude is held.
- `rotors_interface` – bridges RotorS: ground-truth odometry → `state_est`,
  throttle → `command/motor_speed`.
- `ftc_state_est` – rotation-corrected complementary filter / EKF (needs a bag
  with `/imu`, `/terarangerone`, `/ze_vio/odometry`, not released).
- `quad_msgs` – messages.
- `vio_estimator` – frame-based VIO (ZE / OKVIS-style Ceres backend) with many
  ethz-asl catkin dependencies (`dependencies.yaml`); its test bag (Seafile
  link in the README) is offline (404). The event-based estimator was not released.

## Build (native)
`vcs-import < dependencies.yaml` (ssh URLs; use https), then
`catkin build` with `catkin_simple`, `eigen_catkin`, `mav_comm`, `rotors_simulator`.

## Run (native)
`roslaunch ftc_ctrl testSim.launch` (Gazebo GUI + joystick), then
`scripts/start_rotors.sh hummingbird`, `scripts/stop_rotor.sh hummingbird`,
`scripts/reference.sh x y z hummingbird`.

## Docker
- `Dockerfile` (root): ROS Melodic + Gazebo 9 + RotorS (pinned 2021-01), builds
  `quad_msgs`, `ftc_ctrl`, `rotors_interface`, `ftc_state_est` with `-j3`.
- `docker/ftc_sim_headless.launch`: gzserver-only version of testSim.launch
  (no gzclient, joy_node or hovering_example).
- `docker/ftc_demo.py`: plays the pilot: joystick button 3, take-off to 1 m,
  rotor 3 off, 15 s three-rotor hover, nine setpoints in a 2 m square, 5 s each;
  prints RMSEs, yaw rate, and `[demo] RESULT: PASS|FAIL`.
- `docker/run_demo.bash`: starts the launch file, runs the script, shuts down.

```
docker build --progress=plain -t osrr/uzh-rpg__fault_tolerant_control:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=31 \
  osrr/uzh-rpg__fault_tolerant_control:demo
```
CPU only; no GPU needed (gzserver does not render here).
