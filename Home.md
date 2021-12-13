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

### Maze navigation

Maze navigation is achieved by an FSM model with states for left turn, right turn, and U turn, should the sensors detect a wall on the right, left, or on both sides respectively, with an iterator to allow us to enter a done state after five turns are taken. The done state drives the robot forward out of the maze and executes the 540 degree final spin. Achieving proper FSM behavior was relatively time-consuming, however the most difficult and time-consuming part of the lab was surprisingly fine-tuning the delay time. The delays would turn 90 degrees one trial, and then turn 10 degrees more or less the next trial, causing many failed trials due to inconsistent servo behavior. Below are our two best trials.

[Video of failed and nearly successful trial, with slight error in spin](https://youtu.be/CYFf1qrX5ac)

[Video of successful maze trial, but mirrored.](https://youtu.be/abCT6270N7w)

## Lab 2: Phototransistor and Seven Segment Display

### Objectives

This lab was meant for us to install systems to collect data about frequencies of IR light, and set up a seven-segment display to output these results to the user

### Testing the phototransistor

For the first part of the lab we prepared an LED test circuit and set it up to pulse at 1000Hz by using a 60 ohm resistor with a 1.2 V pulsing voltage generated from a function generator. We set up a phototransistor test bed with the prescribed 2 kohm pull down resistor, and connected the oscilloscope leads to first confirm output from the function generator, then to confirm that the phototransistor was reading the oscillation correctly. 

![](https://pages.github.coecis.cornell.edu/dsb298/wiki/images/irrec.jpg)
Circuit diagram for the phototransistor

![Photo of LED test circuit](https://github.com/rat83/ece3400wiki/blob/main/image5.jpeg)
Photo of LED test circuit

![My partner and I testing the phototransistor](https://github.com/rat83/ece3400wiki/blob/main/image2.jpeg)
My partner and I testing the phototransistor

![Image of oscilloscope reading. It reports 1.2V at RMS](https://github.com/rat83/ece3400wiki/blob/main/image0(4).jpeg)
Image of oscilloscope reading. It reports 1.2V at RMS

### Displaying phototransistor readings on the serial monitor

The code provided for this task was mostly functional as provided, and the phototransistor circuits were not difficult to add to the robot, so this part of the lab was not terribly difficult. We first added the three phototransistors to the robot with 2k pull-down resistors. We then loaded the program onto the robot, and with minimal code modifications we were able to get a read to display in the serial monitor. Getting a reading from the phototransistor required us to bring the robot very close to the LED. Other groups were having a similar problem, so we chalked this problem up to low power output from the LED. This may be worth investigating if a higher power IR signal does not get read by the phototransistors.

![Serial monitor reading](https://github.com/rat83/ece3400wiki/blob/main/serialmonitorphototransistor.png)
Serial monitor reading

### Assembling the seven-segment display

For the second part of the lab, my partner did most of the preliminary assembly of the circuit. I ended up debugging the circuit after the fact The seven segment display circuit was rather complex, so this was actually the more time consuming aspect of the lab. Our circuit suffered many issues, most of which were based upon not bridging power and ground to all portions of the breadboard. This circuit was initially assembled with the pins controlling the display wired to analog pins, but this had to be changed in consideration of future additions to the base board. During circuit debugging we decided to place all the resistors on an auxilliary board and use color-coded wires to connect pins A through H to the microcontroller through this auxilliary board. We were able to get the display to show 2468 after loading the provided code for the seven segment display. We then took the provided code and added a check to divide by 10 if the number is above 9999, then send a signal to activate the decimal point on the second digit so we could display numbers greater than 9999. As we cannot have numbers with more than 5 digits this is sufficient for our needs.

![](https://pages.github.coecis.cornell.edu/dsb298/wiki/images/7segimg.jpg)
Circuit diagram for the seven-segment display

![](https://github.com/rat83/ece3400wiki/blob/main/image3.jpeg)
Picture of completed circuit, displaying 2468. The camera shutter speed did not agree with the display in this photo, unfortunately.

![](https://github.com/rat83/ece3400wiki/blob/main/image0(5).jpeg)
Seven segment display showing 24680, rendered as 24.68 as per the spec.

![](https://github.com/rat83/ece3400wiki/blob/main/image4.jpeg)
We thus had two boards which we store in two separate ESD bags

## Lab 3: Filtering and FFTs: Performing DSP on the Arduino
### Objectives

This lab was designed to give us experience with digital signal processing, specifically with filtering and the FFT libraries. 

### LTSpice Component

For the LTSpice component, I was unable to open LTSpice on the lab computers and did not have a laptop at the time. My partner later performed this step and most coding work for this lab, while I did the majority of the physical circuit design with some assistance with MATLAB functionality. For the LTSpice intro, he created the low-pass and high-pass filters.

![](https://github.com/rat83/ece3400wiki/blob/main/high_pass.PNG)
Image of high-pass filter test result in LTSpice.

![](https://github.com/rat83/ece3400wiki/blob/main/low_pass.PNG)
Image of low-pass filter test result in LTSpice.

### Circuit construction.

Our circuit was constructed in three parts: the basic microphone circuit on the robot, the improved amplifier circuit attached to an ancillary board, and the final filter put on the same board as the amplifier on the amp's output. All circuit construction was done preemptively due to not having access to a laptop at the first lab session, however the circuit was constructed to allow for later piecemeal testing of the microphone with/without the amp and filter with the Arduino/MATLAB code. Construction of the circuit was done by following the diagrams in the handout, with provided values for circuit components. Filter design used a selected capacitor/resistor to indicate a frequency response filtering out about 600 Hz

![](https://github.com/rat83/ece3400wiki/blob/main/BF7CED05-AB84-44AB-B2F6-48EDFFEA8962.jpeg)

Image of basic microphone circuit on the robot. The mic circuit has a resistor and capacitor for basic high-pass filtering but it does not produce a strong response on its own.

In constructing the amplifier circuit, we initially used a different kind of capacitor, but due to poor performance we swapped them for the untrimmed ones that are seen in this image.

![](https://github.com/rat83/ece3400wiki/blob/main/197FE43D-899D-49DC-8148-C553203EB430.jpeg)

Image of amplifier circuit. Output from the microphone is wired in via the blue wire on the upper part of the circuit, and post-filter output is wired out from the blue wire on the lower part of the circuit. Our filter uses a .1 microfarad capacitor and a 2.7 kiloohm resistor which should be a high-pass filter that passes around 580 Hz. The purple wire does nothing except hold this breadboard down on the robot.

### MATLAB and Arduino base code

The basic code for the Arduino simply read the output from the microphone and subsequently outputted it to the serial monitor. We then used MATLAB to read this data, and produce some plots of the Fourier transform of the output from the Arduino in Matlab.

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/mic_fft_500.jpg)

Graph of unamplified microphone output

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/amp_fft_500.jpg)

Graph of amplified microphone output

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/active_fft_500.jpg)

Graph of amplified microphone output with the active filter added.

After the filter was added to the circuit, we then modified the code to smooth the reading from the serial monitor and took readings from before and after the filter. We divided these two readings to produce a graph of an experimental transfer function. We then plotted this against the simulated high-pass filter from LTSpice, then plotted the difference between the two.

![](https://github.com/rat83/ece3400wiki/blob/main/image.png)

Graph of experimental H against simulated H

![](https://github.com/rat83/ece3400wiki/blob/main/image-1.png)

Graph of difference between experimental and simulated H

Finally, our last task was to implement an FFT library on the Arduino to facilitate on-board frequency measurement to start the robot's tasks in Lab 4 and the demo. We modified the code to contain an ISR for ADC sampling of the microphone measurements, then performs a FFT on these readings once it takes its samples. We outputted this data to Matlab to read it but not process it, and after some fiddling with the code we were able to get reasonable outputs. Although the data 'peaked' at very low values, this frequency response is invalid. We measure significant peaks for 500, 700, and 900 Hz when looking for those to be above ~35 on the Arduino's FFT y axis in positions ~50, ~70, and ~90 on the X axis respectively.

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/arduino_fft_500.jpg)

Graph for Arduino reading a signal of 500 Hz.

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/arduino_fft_700.jpg)

Graph for Arduino reading a signal of 700 Hz.

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/arduino_fft_900.jpg)

Graph for Arduino reading a signal of 900 Hz.

The 900Hz reading is useful because it informs what range we should investigate to implement the FFT triggered robot start. We expect a value ~ 90-100 on the X axis to show a peak of 35 when the played melody should cause our robot to start moving.

## Lab 4: RF Transceiver & Final Demo

### Objectives

For Lab 4, we were tasked with creating hardware and implementing code to enable RF transmission and reception between our robot and our base station. After the RF transceiver is prepared, we were then tasked with making the robot ready and able to navigate an unknown maze, mostly requiring us to upgrade our robot's navigation and go back to ensure our other subsystems were functional within the spec mandated for the demo. Finally, as part of readying the robot for the demo, we were required to integrate all of these programs together to ensure proper functionality running together, and perform the demo successfully.

### RF Transmission

We were first required to solder together our antenna relay with a board in order to allow the antenna to interface with the Arduino's SPI bus properly. To do this, we did some rudimentary soldering to attach pins to a small PCB, as well as a small socket into which we could attach the antenna. We were provided a soldering guide by Prof. Poitras which we were required to watch prior to performing this lab. We arrived at the lab early to secure a soldering station, we retrieved the required pins and socket, and began soldering.

![](https://github.com/rat83/ece3400wiki/blob/main/rf%20thingy.png?raw=true)

We made two soldered PCBs in the model shown above, attached an antenna board (the black board) to them, and plugged one into our base station and another into our robot. The three upwards-facing pins were wired to ports on the other side of the Arduino Nano Every.

### DSP for Start Tone

![](https://github.com/rat83/ECE3400_Labs/blob/main/Lab%203/arduino_fft_900.jpg)

Next, we were required to write code that would accept readings from the microphone, and respond if a signal of 950Hz was detected. Our Lab 3 FFT code was able to relatively accurately discern frequencies, as seen in the above graph of 900 Hz. Our region of interest would be slightly higher though at around the 103 bucket. What we did afterwards was essentially the output from the microphone and move out of our busy-wait if the FFT reads a 'peak' at or around the 103 bucket, we were good to continue. This system, though slightly finicky due to power issues, did eventually work properly.

### Phototransistor for Treasure Detection

For our treasure detection, we performed two modifications, one to allow the result read from the phototransistor to be sent along the RF transciever to our base station, and a pre-filtering on our readings from the phototransistors to ensure we retrieve an accurate reading. To do this, we retrieved the past 100 valid samples from the phototransistor and accepted the lowest one that was prevalent, and if no more than 5 readings were grossly erroneous we accepted that as our value and sent it to the base station. We also implemented an accumulator which would be able to stop the robot upon detecting the second treasure. However, due to limitations in hardware we were not able to achieve consistent readings from the phototransistors. Our software worked during the demo, but only when we held the robot close to the treasure after navigating the maze.

### Navigation code for the maze

This was by far the most time consuming portion of this lab, due to the limitations of our sensors and poor voltage control to the motors. Although we had the option for a fourth sensor available to us, we found it too difficult to integrate and unneeded to program our navigation protocol. To do our navigation, we utilized a PID controller, but we also accepted absolute inputs from our sensors which we used to modify the error input to our PID to induce turns. This started as a relatively simple eight-state finite state machine, but we constantly elaborated upon the machine and adjusted thresholds to try and ensure correct behavior, or the ability to correct after incorrect behavior. Below is a video of us testing a version of our robot's PID controlled movement.

<iframe width="560" height="315" src="https://www.youtube.com/embed/nc8dFRB9T3s" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Final Demo & Final Thoughts / Robot Photos 

Unfortunately, in our excitement, we forgot to take a video of our robot performing the navigation. Prof. Poitras described the video as 'more for us' and not strictly necessary, and because we essentially instantly dismantled the robot we were unable to rerun the demo for video purposes. The demo was witnessed by myself, my lab partner, Prof. Poitras, and Ronin.

The demo did not go as well as it could have, due to our robot electing to ram a wall on the third turn. However, our algorithm was able to extricate itself and continue through the maze before finding the second treasure. As stated, the robot did not immediately detect the treasures within the maze, but was able to transmit the findings after when we held the robot closer. We were not penalized for this, because the root cause was a hardware limitation.

![](https://github.com/rat83/ece3400wiki/blob/main/image0.jpeg)
Photo of our base station

![](https://github.com/rat83/ece3400wiki/blob/main/image5.jpeg)
Photo of our robot right before the demo

![](https://github.com/rat83/ece3400wiki/blob/main/image6.jpeg)
Another photo of our base station

![](https://github.com/rat83/ece3400wiki/blob/main/image4(1).jpeg)
Another photo of our robot
