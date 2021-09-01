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
    package_1/        |
      CMakeLists.txt  | Package 1
      package.xml     |
    ...
    package_n/        |
      CMakeLists.txt  | Package n
      package.xml     |
```
# Creating a catkin Workspace  
```
workspace$ mkdir src
workspace$ catkin_make
workspace$ source devel/setup.sh # setup ROS_PACKAGE_PATH
```
```
# result of catkin_make
workspace/
  build/           # new
  devel/           # new
  src/
    CMakeLists.txt # new
```
# Creating a catkin Package: CMakeLists.txt & package.xml
```
# catkin_create_pkg {package} {depends}
Without Workspace:
$ catkin_create_pkg package rospy message_generation std_msgs mavros_msgs sensor_msgs geometry_msgs geographic_msgs
With Workspace:
workspace/src$ catkin_create_pkg package rospy message_generation std_msgs mavros_msgs sensor_msgs geometry_msgs geographic_msgs
```
```
# result
workspace/
  build/
  devel/
  src/
    CMakeLists.txt
    package/            # new
      CMakeLists.txt    # new
      package.xml       # new
      src/              # new
```
## CMakeLists.txt
### CMake Version  
```
cmake_minimum_required(VERSION 3.0.2)
```
### Package Name
```
project(package)
```
### Finding Dependent CMake Packages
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
### Conclusion
```
cmake_minimum_required(VERSION 3.0.2)
project(package)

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
## package.xml
### Basic Structure
```
<package format="2">

</package>
```
### Required Tags
`<name>`: Package Name  
`<version>`: Package Version (3 dot-seperated integers: 1.0.1)  
`<description>`: Package Description  
`<maintainer>`: Package Manager  
`<license>`: Package License  
### Dependencies
`<buildtool_depend>`: a build tool depended package  
`<depend>`: a depended package
### Conclusion
```
<package format="2">
  <name>package</name>
  <version>0.0.1</version>
  <description>Drone Package</description>
  <maintainer>Whoever</maintainer>
  <license>MITv2</license>

  <buildtool_depend>catkin</buildtool_depend>
  <depend>rospy</depend>
  <depend>message_generation</depend>
  <depend>std_msgs</depend>
  <depend>mavros_msgs</depend>
  <depend>sensor_msgs</depend>
  <depend>geometry_msgs</depend>
  <depend>geographic_msgs</depend>
</package>
```
# Building Package and Workspace
Without Workspace  
```
package$ cmake .
package$ make
```
With Workspace  
```
workspace$ catkin_make
```