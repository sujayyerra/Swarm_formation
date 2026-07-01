# 3-Drone Swarm Formation Simulation

V-formation swarm using PX4 SITL + Gazebo Harmonic + ROS2 Humble. Leader-follower controller with dynamic leader switching.

## Architecture

| Component | Count | Details |
|-----------|-------|---------|
| PX4 SITL instances | 3 | Independent firmware, ports offset via `-i N` |
| Micro XRCE-DDS agents | 3 | One bridge per drone, ports 8888–8890 |
| Gazebo world | 1 | Shared sim, drones spawned dynamically |
| ROS2 nodes | 5 | topic_remapper, formation_controller, 3× path_publisher |

## Drone Roles

- **uav0** — leader. Flies the mission path.
- **uav1** — left wing. Holds -3m back, -2.5m left of leader.
- **uav2** — right wing. Holds -3m back, +2.5m right of leader.

Formation offsets rotate with leader heading — V-shape survives turns.

## Prerequisites

- ROS2 Humble
- Gazebo Harmonic (`gz sim` 8.x)
- PX4-Autopilot at `~/PX4-Autopilot`
- Micro XRCE-DDS Agent (`MicroXRCEAgent`)
- px4_msgs built at `~/ros2_px4_ws`
- pymavlink: `pip install pymavlink`

## Setup

### 1. Build PX4 SITL (one-time, ~20 min)

```bash
bash ~/swarm_ws/src/swarm_formation/scripts/build_px4_sitl.sh
```

### 2. Build ROS2 package

```bash
cd ~/swarm_ws
source /opt/ros/humble/setup.bash
source ~/ros2_px4_ws/install/setup.bash
colcon build --packages-select swarm_formation
```

## Running

### Full launch (Terminal 1)

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_px4_ws/install/setup.bash
source ~/swarm_ws/install/setup.bash
ros2 launch swarm_formation swarm_sim.launch.py
```

Startup sequence (automatic):

| Time | Action |
|------|--------|
| t=0s | Gazebo Harmonic + 3 XRCE agents |
| t=5s | uav0 (leader) spawns |
| t=8s | uav1 (left wing) spawns |
| t=11s | uav2 (right wing) spawns |
| t=16s | topic_remapper + formation_controller + path publishers |
| t=18s | RViz2 |

### Arm + takeoff (Terminal 2)

```bash
python3 ~/swarm_ws/src/swarm_formation/scripts/swarm_takeoff.py
```

### Fly square circuit (Terminal 3)

```bash
python3 ~/swarm_ws/src/swarm_formation/scripts/leader_mission.py
```

Flies uav0 through 20×20m square at 10m altitude. Followers track in V-formation.

### Live leader switch (Terminal 4)

```bash
# uav1 becomes new leader
ros2 service call /formation/switch_leader std_srvs/srv/SetBool "{data: true}"

# revert to uav0
ros2 service call /formation/switch_leader std_srvs/srv/SetBool "{data: false}"
```

## Port Allocation

| Drone | Instance | MAVLink UDP | XRCE-DDS |
|-------|----------|-------------|----------|
| uav0  | 0        | 14540       | 8888     |
| uav1  | 1        | 14541       | 8889     |
| uav2  | 2        | 14542       | 8890     |

## Verify Topics

```bash
ros2 topic list | grep fmu
ros2 topic hz /uav0/fmu/out/vehicle_local_position
ros2 topic hz /uav1/fmu/out/vehicle_local_position
ros2 topic hz /uav2/fmu/out/vehicle_local_position
```

## RViz

Three colored trajectory trails pre-configured in `config/swarm.rviz`:

- **Purple** — uav0 leader
- **Blue** — uav1 left wing
- **Teal** — uav2 right wing

## Key Parameters

| Parameter | Value | File |
|-----------|-------|------|
| Formation offset uav1 | [-3, -2.5, 0] m body-frame | `formation_controller.py:11` |
| Formation offset uav2 | [-3, +2.5, 0] m body-frame | `formation_controller.py:12` |
| Control loop rate | 20 Hz | `formation_controller.py:64` |
| Takeoff altitude | 10m | `swarm_takeoff.py:10` |
| Square circuit size | 20×20m | `leader_mission.py:14` |
| Path trail cap | 500 poses | `path_publisher.py:20` |

## File Structure

```
~/swarm_ws/src/swarm_formation/
├── swarm_formation/
│   ├── formation_controller.py   # V-formation + /formation/switch_leader service
│   ├── topic_remapper.py         # /px4_N → /uavN bridge (all fmu topics)
│   └── path_publisher.py         # feeds /uavN/path for RViz trail
├── launch/
│   └── swarm_sim.launch.py       # full stack, timed startup
├── worlds/
│   └── swarm_world.sdf           # Gazebo Harmonic SDF (no pre-spawned models)
├── scripts/
│   ├── build_px4_sitl.sh         # one-time PX4 compile
│   ├── swarm_takeoff.py          # arm + takeoff all 3 via MAVLink
│   ├── leader_mission.py         # uav0 square circuit via ROS2 offboard
│   ├── start_multi_sitl.sh       # manual 3-instance launcher
│   └── start_xrce_agents.sh      # manual 3-agent launcher
└── config/
    └── swarm.rviz                # pre-configured 3-trail display
```

## Troubleshooting

**Models don't spawn:** check `GZ_SIM_RESOURCE_PATH` includes PX4 models dir. Launch file sets this automatically via `SetEnvironmentVariable`.

**Topics missing `/uav0/...`:** topic_remapper starts at t=16s. If PX4 instances took longer than expected, restart the remapper node manually:
```bash
ros2 run swarm_formation topic_remapper
```

**Formation drifts on turns:** rotation matrix in `formation_controller.py:85-91` must use leader yaw from `vehicle_attitude`, not a fixed angle.

**`-i N` port collision warning in logs:** normal if previous PX4 process didn't clean up. Kill stale processes:
```bash
pkill -f "px4 -i" && sleep 2
```

## Logs

```bash
tail -f ~/swarm_logs/uav0.log   # PX4 instance 0
tail -f ~/swarm_logs/xrce0.log  # XRCE bridge 0
```

## Done Criteria

- [ ] All 3 drones arm and takeoff independently
- [ ] V-formation holds during leader's square circuit
- [ ] Formation survives 90° turns without collapsing
- [ ] Leader switch demonstrated live via service call
- [ ] RViz shows 3 distinctly colored trajectory trails
- [ ] Mean formation hold error < 0.5m
- [ ] Screen-recorded Gazebo wide shot + RViz trail overlay
- [ ] README + GIF committed to GitHub
