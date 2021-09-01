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

# Creating a Node in Python
## Prepare an Environment
```
package$ mkdir scripts
package/scripts$ touch main_node.py
package/scripts$ chmod +x main_node.py
```
## Creating a Basic Node
Publisher-Friendly
```
#!/usr/bin/env python
import rospy

rospy.init_node('main', anonymous=True)
r = rospy.Rate(10.0)
while not rospy.is_shutdown():
  rospy.loginfo("a") # Works To Do
  r.sleep()
```
```init_node```: initiates a node with node name  
&nbsp;&nbsp;&nbsp;&nbsp;argument ```anonymous```: ```True``` randomizes node name internally so that we don't care about name conflict  
```Rate```: instantiates ```Rate``` and sets min interval time for ```sleep``` method
  
Subscriber-Friendly
```
#!/usr/bin/env python
import rospy

rospy.init_node('main', anonymous=True)
rospy.spin()
```
```spin```: keeps the process from existing until the node terminates
## Publisher
```
from geometry_msgs.msg import PoseStamped

p = rospy.Publisher('/mavros/setpoint_position/local', PoseStamped, queue_size=10)
while not rospy.is_shutdown():
  pose = PoseStamped()

  pose.header.stamp = rospy.Time.now()
  pose.pose.position.x = point.x
  pose.pose.position.y = point.y
  pose.pose.position.z = point.z

  p.publish(pose)
```
## Subscriber
```
from mavros_msgs.msg import State

def stateCb(msg):
  rospy.loginfo("Current mode: %s, Vehicle armed: %r" % (msg.mode, msg.armed))

rospy.Subscriber('/mavros/state', State, stateCb)
```
## Service Client
```
from mavros_msgs.srv import CommandBool

arming_client = rospy.ServiceProxy('/mavros/cmd/arming', CommandBool)

arming_client(True)
```
```
from mavros_msgs.srv import SetMode

set_mode_client = rospy.ServiceProxy('mavros/set_mode', SetMode)

set_mode_client(base_mode=0, custom_mode="OFFBOARD")
```

# Running a Node
```
$ roscore
```
```
package$ . devel/setup.sh
package$ rosrun package main_node.py
```
```.``` is equal to ```source``` in bash
<!-- # Creating a Launch -->