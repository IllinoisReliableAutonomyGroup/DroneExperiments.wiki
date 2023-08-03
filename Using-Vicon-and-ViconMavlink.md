# Vicon

# ViconMAVlink

# Debugging:
## Determine Vicon position points in arena
1. Open Vicon, start tracking for object, and send state estimation through Mavlink via ViconMavlink application
2. Recieve and display real-time vicon state estimation from python script DroneExperiments/scripts/vicon_report_position.py

## Mavproxy detects no GPS:
1. Check Mission Planner parameters 
2. Check Mavproxy through cmd line. Common issues include changes in Vicon server IP that needs to be redefined within Mavproxy. 

![](https://github.com/IllinoisReliableAutonomyGroup/DroneExperiments/blob/main/Wiki_Images/Mavproxy_nogps.png)