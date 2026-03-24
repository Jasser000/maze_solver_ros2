cmake_minimum_required(VERSION 3.8)
project(maze_solver_ros2)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# -----------------------
# Dependencies
# -----------------------
find_package(ament_cmake REQUIRED)
find_package(ament_cmake_python REQUIRED)

find_package(rclcpp REQUIRED)
find_package(rclpy REQUIRED)
find_package(std_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(image_transport REQUIRED)
find_package(cv_bridge REQUIRED)

# -----------------------
# Install Python Nodes
# -----------------------
install(PROGRAMS
  scripts/maze_solver_node.py
  # scripts/localization_node.py
  # scripts/mapping_node.py
  # scripts/planning_node.py
  # scripts/controller_node.py
  DESTINATION lib/${PROJECT_NAME}
)

# -----------------------
# Install Launch Files
# -----------------------
install(DIRECTORY
  launch
  DESTINATION share/${PROJECT_NAME}
)

# -----------------------
# Install Robot & Sim Assets
# -----------------------
install(DIRECTORY
  urdf
  worlds
  models
  meshes
  config
  DESTINATION share/${PROJECT_NAME}
)

# -----------------------
# Testing & Linting
# -----------------------
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  set(ament_cmake_copyright_FOUND TRUE)
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()