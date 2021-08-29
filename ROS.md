# catkin Package and Workspace
## catkin Package  
```
package/
  CMakeLists.txt
  package.xml
```
## catkin Workspace  
```
workspace/
  src/
    CMakeLists.txt
    package_1/
      CMakeLists.txt
      package.xml 
    ...
    package_n/
      CMakeLists.txt
      package.xml
```

<!--# Building Package and Workspace-->

# CMakeLists.txt
## CMake Version  
```
cmake_minimum_required(VERSION 2.8.3)
```
## Package Name
```
project(work)
```
## Finding Dependent CMake Packages
```
find_package(catkin REQUIRED COMPONENTS
  rospy
  message_generation
  std_msgs
  mavros_msgs
  sensor_msgs
  geometry_msgs
  geographic_msgs
)
```

## catkin_package()
```
catkin_package()
```