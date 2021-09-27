# Romano Tio ECE3400 - Intelligent Physical Systems Fall 2021
## Lab 1: Using an Arduino with servomotors and ultrasonic sensors
### Objectives

This project was meant to provide insight on basic use of the Arduino, and the servos/sensors that we will use throughout the course.

### Robot Assembly

We assembled our robot from a provided chassis, caster wheel, and servomotors. We encountered little difficulty at this step, however as we assembled the robot further our wiring had grown to a rat's nest and will eventually require rewiring to ensure room exists for future components, which we do preemptively between Labs 1 and 2. We assembled the servomotor circuitry with the Arduino on a large breadboard, before testing the servomotors with a simple test program.

### Servomotor Testing

Our servomotors were probably the most problematic item attached to the robot. The servomotors were difficult to zero, as we did not have screwdrivers that could turn the adjustment screw, forcing us to use a slight offset to achieve zero motion on the servomotor. Secondly, the actual rotation of the servomotor varied between trials, which we theorize is due to the batteries we installed dying as we perform trials, and our lack of a VRM in series with the servos to ensure proper power delivery. Therefore, achieving consistent robot behavior with delays was difficult.

The servo test for the wiki page is [linked here](https://youtu.be/O7qdkd2CErg). As can be seen, the movement is mostly correct but the actual turn radius is inconsistent.

### Ultrasound Sensor Testing

Ultrasound sensors for the most part were plug-and-play due to the very helpful provided interrupt routine code. When wiring up the ultrasound we placed wires with respect to where the pins were in the provided code, however during the rewiring we perform before Lab 2, we may have to readjust the exact pin locations. 

![Measurements from maze start](https://raw.githubusercontent.com/rat83/ece3400wiki/main/maze-start.png)

