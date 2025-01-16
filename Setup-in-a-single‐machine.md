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
   ln -sr ../edoras_core/install/lib/libedoras_core.so build/exe/cpu1/cf/libedoras_core.so
   ln -sr ../edoras_core/install/lib/libedoras_core.so build/exe/cpu2/cf/libedoras_core.so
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


