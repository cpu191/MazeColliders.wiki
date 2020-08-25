# **mazeColliders**
#### **By Gia Nguyen (Tim)**  
#### _Mechatronics 2 Robot Simulator_
##  Introduction 
This is a maze navigation simulation based on multiple MATLAB Toolboxes. The purpose of the simulation is to control a robot by a micro-controller with serial communication from a pre-set command bank. This project is designed and implemented on Windows for Arduino UNO(ATmega328).
## Installation and Set up 
### Software Installation
Arduino IDE (https://www.arduino.cc/en/main/software) 

MATLAB : This simulation is designed to run on MATLAB environment. MATLAB is free for UTS student (https://www.uts.edu.au/current-students/current-students-information-faculty-engineering-and-it/software-download) 

MATLAB Toolboxes required for the simulation 

Mobile Robotics Simulation toolbox:  The script "startMobileRoboticsSimulationToolbox.m" will get called once to initialized the Mobile Robotics Simulation Toolbox, this toolbox is included in the Toolbox folder  

Robotic System toolbox: can be installed from MATLAB Add-Ons page  (https://au.mathworks.com/products/robotics.html) 

Navigation toolbox: can be installed from MATLAB Add-Ons page (https://au.mathworks.com/products/navigation.html)	 

How to install:  

Open MATLAB, on the toolstrip at “HOME” tab: Select Get Add-Ons, Search the toolbox name and select Install. Some toolbox required MATLAB to restart before the toolbox is usable.
### Simulator Set up 
To run this simulator:  

Arduino must be connected to the computer/laptop with the USB A-B cable 

MATLAB must be set to the MazeColliders folder 

In MATLAB, After the first run, line number 5 (run startMobileRoboticsSimulationToolbox.m) can be commented out, the purpose of this line is to initialize the toolbox.  
After plugged in the Arduino, the Serial port which is connected to the Arduino can be found from the Arduino IDE or by running command //serialportlist(“available”)// in MATLAB to find the connected port.  

After the connected Serial port is identified, on line 7, change the value “COM4” to the port you connected the Arduino.  

 Communication baud rate can be adjusted on line 8. 

Change the value of the task variable on line 9, “A3”or “A4” 

Random goals can be generated when the variable randomGoal on line 10 is set to true, set this value to false if does not want random goal to be generated. 

The value of line 11 is to set the map manually 

Line 12 and 13 is the option to spawn random map and initial robot pose 

Select “Run” from MATLAB editor to start the simulation. 

Send the “CMD_START” command from Arduino to start controlling the robot, and “CMD_CLOSE” to clean up and stop the simulation, it is recommended to always stop the simulation with “CMD_CLOSE” instead of stopping from MATLAB. 
### Basic operation 
In Arduino IDE : 

 To send the command, use //PrintMessage(“command”)// in the DemoCode.ino file. The command/values returned is in String format. 

Example : 
PrintMessage("CMD_SEN_IR")
This will send the command CMD_SEN_IR  (query the IR range) to the simulation. 

String incomingByte = Serial.readString()
To receive the values, use //Serial.readString()// function 

This will read the incoming data(String) from the simulation. 


If the Arduino IDE having trouble loading code to the Arduino, clear the Serial variable in MATLAB with // arduinoObj = [] ;// in the MATLAB command window or just simply unplug and plug in the Arduino USB cable again
## Command Guide 
List of commands, definitions, example calls. 

CMD_START - Start the simulation, this command needed to be called to “turn on” the robot 


CMD_CLOSE - Clean up all the variable, disconnect the serial port for the next use and ”turn off” the robot 


CMD_ACT_LAT_*Direction*_*Distance* - Handles lateral movements of the robot. User must specify the direction (0=backwards, or 1 = forwards) and distance value (in metres). Usage:
> CMD_ACT_LAT_0_10  This will move the robot backwards 10 metres 

> CMD_ACT_LAT_1_0.1  This will move the robot forward 0.1 metres 


CMD_ACT_ROT_*Direction*_*Angle* - Rotate the robot by a specific angle.User must specify the direction and the angle. (0 = Counter Clockwise, 1 = Clockwise). Usage:
> CMD_ACT_ROT_0_25  This will turn the robot 25 degree counter clockwise 

> CMD_ACT_ROT_1_1   This will turn the robot 1 degree clockwise 


CMD_SEN_ IR - Return the IR sensor measurement from the simulation in String type, when out of range, the return value will be NaN  


CMD_SEN_ROT_*Angle* - Adjust the angle of the sensor. 0° is where the robot is heading and increasing to 360 Counter-Clockwise. Usage:
> CMD_SEN_ROT_180 This will move the sensor to the 180° position (Backward) 


CMD_SEN_CHECK - Return the current angle of the sensor 



CMD_SEN_X - Return the current X position of the robot 


CMD_SEN_Y - Return the current Y position of the robot 


CMD_SEN_DIST - Return the distance the robot has travelled (robot odometer) 


CMD_SEN_PING - Ping the nearest goal, this function returns the distance to the nearest goal if it stays within 5 metre of the goal, otherwise return 0 


CMD_SEN_ID - Identify which goal is nearby, only work if the robot is within 2 metre of the goal, return 1 or 2 depend on which goal is nearby, otherwise return 0 


CMD_SEN_GOAL - Check what goal the robot achieved, if the robot has reached goal 1, this will return 1, if reached goal 2 will return 2, if have not achieved any goal, will return 0 


CMD_SEN_COLL - Return the number of collisions between robot and the wall 

## Demo code
The demo code will wait for 2 second and send the start command to turn on the robot, then do some basic navigation and sensor position, takes sensor reading, then the robot will go in a circle. Demo code must be run with map set manually to "map\box.png" and randomMap set to false 


