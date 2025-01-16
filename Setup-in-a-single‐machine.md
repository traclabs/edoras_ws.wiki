1. Clone this repository:
   ```
   git clone git@github.com:traclabs/edoras_ws.git
   cd edoras_ws
   ```

2. Clone software (cFS and edoras workspace)
   ```
   ./scripts/clone_code.sh
   ```
3. Build edoras_core code:

   ```
   cd edoras_core
   mkdir build && mkdir install
   cd  build 
   source /opt/ros/jazzy/setup.bash
   cmake .. -DCMAKE_INSTALL_PREFIX=../install
   make && make install
   cd ../..
   ```
4. Build cFS:
   ```
   cd cFS
   source /opt/ros/jazzy/setup.bash
   make SIMULATION=native prep
   make && make install
   ```
   Link edoras_core to the cFS's edoras_app:
   ```
   ln -s ../edoras_core/install/lib/libedoras_core.so build/exe/cpu1/cf/libedoras_core.so
   ln -s ../edoras_core/install/lib/libedoras_core.so build/exe/cpu2/cf/libedoras_core.so
   cd ..
   ```

5. Finally! Build our ROS2 workspace:
   
   ```
   cd edoras
   source /opt/ros/jazzy/setup.bash
   colcon build --symlink-install   
   ``` 
   ```
   ./scripts/build_images.sh
   ```
4. Build cFS and edoras ROS2 workspace:
   ```
   ./scripts/build_cfe.sh
   ./scripts/build_edoras.sh
   ```
Run Rover example
=================

1. Start services:
   ```
   docker compose -f docker-compose-dev.yml up
   ```
   This will start 3 services: fsw, rosgsw and novnc. fsw starts cFS already
2. Open a terminal in fsw, launch robot on the flight side:
   ```
   docker exec -it edoras_ws-fsw-1 bash
   ```
   Inside the container:
   ```
   cd /code/edoras
   ros2 launch edoras_demos rover_flight_demo.launch.py
   ```
3. Open a terminal in rosgsw:
   ```
   docker exec -it edoras_ws-rosgsw-1 bash
   ```
   Inside the container:
   ```
   cd /code/edoras
   ros2 launch edoras_demos rover_ground_demo_multihost.launch.py
   ```
4. Bridge are up on the ground, operator UI is setup on the ground, and cFS and the robot on the flight side are up. One last thing is needed: Let cFS know that we want telemetry data back:
   ```
   docker exec -it edoras_ws-rosgsw-1 bash
   ```

   ```
   cd /code/edoras
   ros2 service call /to_lab_enable_output_cmd std_srvs/srv/SetBool data:\ false\ 
   ```
   You'll see in the first terminal something like: Telemetry for IP: 10.5.0.3 activated. In the rosgsw's Rviz window, you'll see a red arrow show up, showing that telemetry from the rover is being received back.


Run Gateway example
=================

1. Start services:
   ```
   docker compose -f docker-compose-dev.yml up
   ```
   This will start 3 services: fsw, rosgsw and novnc. fsw starts cFS already
2. Open a terminal in fsw, launch robot on the flight side:
   ```
   docker exec -it edoras_ws-fsw-1 bash
   ```
   Inside the container:
   ```
   cd /code/edoras
   ros2 launch edoras_demos gateway_big_arm_flight_demo.launch.py
   ```
3. Open a terminal in rosgsw:
   ```
   docker exec -it edoras_ws-rosgsw-1 bash
   ```
   Inside the container:
   ```
   cd /code/edoras
   ros2 launch edoras_demos gateway_big_arm_ground_demo_multihost.launch.py
   ```
4. Bridge are up on the ground, operator UI is setup on the ground, and cFS and the robot on the flight side are up. One last thing is needed: Let cFS know that we want telemetry data back:
   ```
   docker exec -it edoras_ws-rosgsw-1 bash
   ```

   ```
   cd /code/edoras
   ros2 service call /to_lab_enable_output_cmd std_srvs/srv/SetBool data:\ false\ 
   ```
   You'll see in the first terminal something like: Telemetry for IP: 10.5.0.3 activated. In the rosgsw's Rviz window, you'll see a red arrow show up, showing that telemetry from the rover is being received back.

