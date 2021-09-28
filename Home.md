# Romano Tio ECE3400 - Intelligent Physical Systems Fall 2021
## Lab 1: Using an Arduino with servomotors and ultrasonic sensors
### Objectives

This project was meant to provide insight on basic use of the Arduino, and the servos/sensors that we will use throughout the course.

### Robot Assembly

We assembled our robot from a provided chassis, caster wheel, and servomotors. We encountered little difficulty at this step, however as we assembled the robot further our wiring had grown to a rat's nest and will eventually require rewiring to ensure room exists for future components, which we do preemptively between Labs 1 and 2. We assembled the servomotor circuitry with the Arduino on a large breadboard, before testing the servomotors with a simple test program.

![](https://raw.githubusercontent.com/rat83/ece3400wiki/main/image0(3).jpeg)
Image of fully assembled robot during a sensor test.

### Servomotor Testing

Our servomotors were probably the most problematic item attached to the robot. The servomotors were difficult to zero, as we did not have screwdrivers that could turn the adjustment screw, forcing us to use a slight offset to achieve zero motion on the servomotor. Secondly, the actual rotation of the servomotor varied between trials, which we theorize is due to the batteries we installed dying as we perform trials, and our lack of a VRM in series with the servos to ensure proper power delivery. Therefore, achieving consistent robot behavior with delays was difficult.

The servo test for the wiki page is [linked here](https://youtu.be/O7qdkd2CErg). As can be seen, the movement is mostly correct but the actual turn radius is inconsistent.

### Ultrasound Sensor Testing

Ultrasound sensors for the most part were plug-and-play due to the very helpful provided interrupt routine code. When wiring up the ultrasound we placed wires with respect to where the pins were in the provided code, however during the rewiring we perform before Lab 2, we may have to readjust the exact pin locations. Our sensors correctly outputted their measurements to the serial monitor prior to wire cleanup.

![Measurements from maze start](https://raw.githubusercontent.com/rat83/ece3400wiki/main/maze-start.png)
Measurements from maze start

![Measurements from maze end](https://raw.githubusercontent.com/rat83/ece3400wiki/main/maze-end.png)
Measurements from maze turn 3

### Maze nagivation

Maze navigation is achieved by an FSM model with states for left turn, right turn, and U turn, should the sensors detect a wall on the right, left, or on both sides respectively, with an iterator to allow us to enter a done state after five turns are taken. The done state drives the robot forward out of the maze and executes the 540 degree final spin. Achieving proper FSM behavior was relatively time-consuming, however the most difficult and time-consuming part of the lab was surprisingly fine-tuning the delay time. The delays would turn 90 degrees one trial, and then turn 10 degrees more or less the next trial, causing many failed trials due to inconsistent servo behavior. Below are our two best trials.

[https://youtu.be/CYFf1qrX5ac](Video of failed and nearly successful trial, with slight error in spin)

[https://youtu.be/abCT6270N7w](Video of successful maze trial, but mirrored.)