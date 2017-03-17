# ECE 387 Midterm Project

# Jake Brumfield's Radar Scanner
![](https://electrosome.com/wp-content/uploads/2014/08/HC-SR04-Ultrasonic-Sensor.jpg)
***

# Project Utilities
+ Arduino Uno
+ UltraSonic Sensor
+ Servo Motor
+ 2 LEDs
+ 2 220 Ohm Resistors
+ Wires

***
# Description
  
  For my midterm project, I decided to interface an ultrasonic sensor with the arduino uno. The ultrasonic sensor has 4 pins, which consist of a power supply, ground, input(echo), and output(trig). The sensor needs a 5 volt power supply to send out sonar signals. The signals then return back to the sensor which can detect how far objects are from it. It acts very similar to how bats are able to move around effectively.   
  To add complexity to my project I added two LEDs(red and yellow) and a servo motor to it. The LEDs needs 220ohm resisters to protect them from blowing out. The servo motor acted as a sweeping motion to give the ultrasonic sensor more range on detecting items outside of 15 degrees. The servo motor is able to rotate a full 180 degrees and the position was coded in Arduino's software. The next step to my project was to plot the items within the range of the ultrasonic sensor, which is 300cm. To plot, I used Matlab to do a real time plotting. The data that I needed to send to Matlab was the position of the ultrasonic sensor and the distance of the objects. To make things easier for myself and coding purposes, I used centimeters as the unit of measuring. From there I used the serial command to display the position of the ultrasonic sensor and the distance the closest object was in cm. Both data points were on the same line which made it easier to read in from Matlab. Matlab then turned the position which was a number in between 1-180 into the angle of the line that was graphed. 

# Difficulties
   
  Some difficulties I dealt with was sending over data from Arduino to Matlab. The problem was Matlab reading in data through the port of a computer. I decided to hard code the port ID into Matlab which had to be exact. The main issue I had was the usage of the port. There were many runtime errors inside of Matlab saying the port was busy and already in use. To overcome this issue, it seems to work better when the Matlab program is running before the Arduino code is ran. 

# Schematic

![](http://howtomechatronics.com/wp-content/uploads/2015/07/Arduino-Radar-Circuit-Schematics.png?x57244)

# Final Look

![](https://1.bp.blogspot.com/-53LtW58k51M/VszdLHM3YiI/AAAAAAAAACU/q3mSrqVPkHs/s1600/radar.png)