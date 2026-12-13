# ros2_template_node

A minimal ROS 2 (C++) package to copy when starting a new node. It has the usual pieces already wired together, so you only fill in the logic:

- a node class (`include/template_node/template.hpp`, `src/template.cpp`) with commented-out subscriber, publisher and timer boilerplate
- an entry point (`src/template_node.cpp`)
- a parameter file (`config/params.yaml`) loaded through a launch file
- `CMakeLists.txt` and `package.xml`

## Build and run
```bash
cd ~/ros2_ws/src
git clone https://github.com/kubikayrakvr/ros2_template_node.git template_node
cd ~/ros2_ws
colcon build --packages-select template_node
source install/setup.bash
ros2 launch template_node template_launch.py
```

## Using it for a new node
1. Copy the package and rename `template_node` in `package.xml`, `CMakeLists.txt`, the launch file and `config/params.yaml`.
2. Rename the `Template_Node` class and files.
3. Uncomment the subscriber/publisher/timer members you need and add your parameters to `params.yaml`.
4. Update `<description>` and `<maintainer>` in `package.xml`.
