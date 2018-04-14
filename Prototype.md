The purpose of the rapid prototype in this project is to validate models and validate claims made by COTS products. Below shows a number of iterations of the prototype:

### Iteration 1: RF Transmittion and Reception

Testing of received signal strength in different environments to simulate an oil rig. This test will then be used to analyse the claims made by COTS products. This iteration will also be used to analyse the [path loss models](https://drive.google.com/open?id=1eTW31K58iL9IMQgo1sBdHNjTFcR5FB6I).<br />
![Iteration1](https://github.com/woojin444/EAssetTracking/blob/master/Landing/Iteration1.png)<br />
In this iteration, the two Arduinos and the wireless transmitters and recievers will be used. The system can also use path loss model to determine the distance from the transmitter to the reciever.<br />

#### 06/04/2018 ~ 08/04/2018

Various tests were conducted on the components and the breadboard: Initial communication between Arduinos, error testing, 7-seg display and accelerometer tests.

#### 09/04/2018

Prototype was capable of transmitting a series of numbers to its receiver. Objective was to work out how to determine the distance between the transmitter and the receiver.<br />
Initial concepts involved system time synchronisation and determining the distance by calculating the time difference between signal transmission and reception which ultimately shows the distance. However, Arduino chips don't possess a built in system clock which rendered time synchronisation nearly impossible.
Due to the simplicity and precision of time delay concept, we looked into pulsed communication. This would necessitate the adaption of the design, so we did some basic calculations:<br />
* Radio waves travel at 300,000,000 m/s
* Oil rigs are approximately 150m by 100m[<sup>src</sup>](http://theweek.com/articles/494480/oil-rigs-cities-sea)
* If the base station was located at the centre of the rig, and the tag at the extremity, a pulse would have to travel 150m
* This would take 0.5 microseconds
* Even if the rig was 1km in diameter and the signal had to travel 1km, it would only take 3.3 microseconds
* Arduino chips only have a maximum resolution of 4 microseconds[<sup>src</sup>](https://www.arduino.cc/reference/en/language/functions/time/micros/)

### Iteration 2: Accelerometer

Addition of an accelerometer to the system as a way of detecting a falling personnel. This iteration is to add the accelerometer to the transmitter to compliment the distance tracking.<br />
![Iteration2](https://github.com/woojin444/EAssetTracking/blob/master/Landing/Iteration2.png)<br />

### Iteration 3: Water Sensor

Addition of a water sensor to determine if a personnel has fallen into the ocean. The concept behind this iteration is that if the water sensor detects water after the accelerometer has detected a fall, the transmitter will send an alert to the network.<br />
![Iteration3](https://github.com/woojin444/EAssetTracking/blob/master/Landing/Iteration3.png)<br />