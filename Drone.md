# Basic
## State
```
from mavros_msgs.msg import State

current_state = State()

def stateCb(msg):
  global current_state
  current_state = msg

rospy.Subscriber('/mavros/state', State, stateCb)
```

