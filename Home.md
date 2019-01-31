# Solutions to our problem:
 1. Accelerometer based Gesture Control Robot
 ![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)
 2. Gesture Controlled Robotic Arm
 ![](http://www.digi.com/blog/wp-content/uploads/2014/07/wirelessrobotichand.jpg)
 3.Gesture Controlled Lock
 ![](https://i.ytimg.com/vi/i7oHcb7c9ro/maxresdefault.jpg)
 4. Gesture Controlled Trainable Arduino Robot
 ![](https://hackster.imgix.net/uploads/attachments/434348/giphy-downsized-large_(2)_fqwF4zNVPu.gif?
***
auto=compress&gifq=35&w=900&h=675&fit=min&fm=jpg)
 5. Control Computer using Hand Motion
 ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTz7poLhKkZhcyJWQW_gcDrZwxQqDuivJu7GPbL-_xnu_OfbgZM)

|Sl. No.|Electronic Parts Used|Mechanical Parts Used|Working Principle Identified|Links|
|-------|---------------------|---------------------|----------------------------|-----|
|1.|Arduino Uno||Here the brain of the robot is Arduino Uno (Atmega32) it is fed with some set of code. The gestures/motion made by hand are recognized by a acceleration measuring device called accelerometer (ADXL335).Here the accelerometer reads the X Y Z coordinates when we make gestures by hand and send the X Y Z coordinates to the Arduino (here we don’t need the Z axis we need only two coordinated X and Y So neglect the Z coordinate). The Arduino checks the values of coordinates and sends a 4 bit code to the Encoder IC. The Encoder passes the data to RF transmitter and the transmitted data is received by the RF receiver. The receiver sends the 4 bit code to the Decoder IC and the decoder passes it to Motor Driver IC. Later the motor driver makes the decision to turn the two motors in the required direction.|
|2.|Genuino Uno|
|3.|Triple Axis Accelerometer Breakout-ADXL335||In short, an accelerometer is a three-axis acceleration measuring device. The accelerometer used here is ADXL335 and it has 3 axis (X Y Z).Almost all smart phones now have accelerometers (even though we are not going to take it from a smart phone). You definitely played motion games in your mobile (e.g Temple run) where the character in the game moves left and right when you tilt your phone left and right respectively it is done by the accelerometer. There is  another sensor called Gyroscope found in smart phone which we don’t need now.|
|4.|RF Module 434-MHz||We would be using a 433 MHz RF module to control our Linkit one from our arduino. I specifically prefer using this module because it is very cheap in price, has a good range, easily available in market, easy to use and connect. I searched for it on various online stores and found that the market was flooded with this RF module. There are many variety of the RF module of 433MHZ frequency. I have two types of module, first one has 8 pins in the receiver and the other one has 4 pins in the receiver(I am using the module which has four pin in it receiver) but both work exactly same. So don't get panic.The connections of this module are very simple and easy to understand. One module would be connected to your robot and other to your glove. We are using "RC switch" library to control our RF module. Adafruit also developed a library to control this module but I found that "RC switch" library was more easy to use and understand. The command of this library were not very much complicated. If there are two data pin in your module then sort them and connect anyone of them to the linkit one board. |
|5.|HT12D||It is commonly used for radio frequency (RF) applications. By using the paired HT12E encoder and HT12D decoder we can easily transmit and receive 12 bits of parallel data serially. HT12E simply converts 12 bit parallel data in to serial output which can be transmitted through a RF transmitter.|
|6.|HT12E|
|7.|Dual H-Bridge Motor Drivers L298|
|8.|Prototyping PCB|
|9.|Linear Regulators|
|10.||DC Motor(Generic)|First we will start with the power supply circuit. We need two power supply circuits: one for the transmitter and one for receiver. The receiver circuit needs to powered using 12V supply (since I am using a 12V motor) and the transmitter circuit can be powered using 9V battery.|





**1. Light-based Gesture Recognition:**  Light or illumination tracking and controlling robots with light sensors are being done in a lot of cases. Such robots are autonomous in nature. Generally, there are some light sensors associated with the robot. The sensors send some rays of light and track them as they gets absorbed in the surface or reflected back to it. According to this, the robot can be line-sensing robots where it is made to follow a black or a white path autonomously.  

**2. Vision-based Gesture Recognition:** Several robots are designed to be controlled by vision-based  gestures. In such robots, there are, generally, some cameras as the sensor, which also acts as an interface to control the robot with some manipulators. The input gesture can be some patterns, movements of hands, color tracking, face recognition, finger tracking, or some templates. They are also used in ball tracking and  Robo-football games where the robots play the traditional game of football by tracking the movement of the  ball. Though it has paved a way for advanced robot operations, but  it is affected by factors such as illumination, foggy weather, background lights, etc. [2]

**3. Motion-based Gesture Recognition:** The motions can be used to control a robot. This is generally done by incorporating an accelerometer to control the robot wirelessly. This can also be done using sensors. This method is beneficial over other methods in the sense that it can interact with machines naturally without being intruded by the factors that affects the mechanical devices [3]. One important development in this field is done by Sauvik Das et al in 2010,  where he designed a spying device yielding location and activities of the user without his/her knowledge [4].

**4. Sixth Sense Technology:**  The Sixth sense technology begins in 1990 by Steve Mann who implemented a wearable computing device via neck-projector or head-mounted projector coupled with a camera. Later, following his idea, Pranav Mistry, a young research scientist at MIT at that time came up with new applications of this technology. Pranav Mistry came up with the name "Sixth  Sense  Technology”  and  has  since  been  named  Wear  Ur  World  (WUW).  This  technology applies  all of  the techniques mentioned above and designing applications that give an intuitive output with the connection of internet. 
***
