### mavros_msgs/State.msg
```
std_msgs/Header header
bool connected
bool armed
bool guided
bool manual_input
string mode
uint8 system_status
```
```mode```: ```"OFFBOARD"``` ```"AUTO.LAND"``` (PX4 native flight stack)  
```system_status```:  
&nbsp;&nbsp;```0``` ```MAV_STATE_UNINIT```  
&nbsp;&nbsp;```1``` ```MAV_STATE_BOOT```  
&nbsp;&nbsp;```2``` ```MAV_STATE_CALIBRATING```  
&nbsp;&nbsp;```3``` ```MAV_STATE_STANDBY```  
&nbsp;&nbsp;```4``` ```MAV_STATE_ACTIVE```  
&nbsp;&nbsp;```5``` ```MAV_STATE_CRITICAL```  