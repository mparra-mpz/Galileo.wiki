* [Hardware Components](https://github.com/mparra-mpz/Galileo/wiki/Galileo-1:-The-Car#hardware-components)
* [Software Components](https://github.com/mparra-mpz/Galileo/wiki/Galileo-1:-The-Car#software-components)
* Hardware Assembly
* Movement Control Library
* References

In this wiki I will design the hardware and develop the software to control Galileo movements.

## Hardware Components
* [Arduino Uno R3](https://www.arduino.cc/en/Main/ArduinoBoardUno)
* [DFRobot DF-MD V1.3](http://www.dfrobot.com/wiki/index.php?title=MD1.3_2A_Dual_Motor_Controller_(SKU:_DRI0002))
* [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ)
* [9[V] battery (6LR61)](https://en.wikipedia.org/wiki/Nine-volt_battery)
* [DC plug of 2.5[mm] soldered to a battery connector](http://www.learningaboutelectronics.com/images/9V-to-barrel-jack-adapter.png)

## Software Components
* [Arduino IDE](https://www.arduino.cc/en/Main/Software)
* [Fritzing](http://fritzing.org/home/)

All the electronic diagrams in this project were made using [Fritzing](http://fritzing.org/home/), read [Fritzing](http://fritzing.org/home/) documentation to install the program in your operative system. The [Arduino IDE](https://www.arduino.cc/en/Main/Software) will be use to create and load the arduino sketches. 

## Hardware Assembly
In this wiki I will not talk about the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ) assembly and performance, but in this [great review](http://www.rugcommunity.org/page/dfrobot-4wd-arduino-mobile) you can find this information and several videos explaining clearly how to buid the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ). So we will concetrate in the motor cabling, please take 2 minutes and study the following image:

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/Pathfinder_bb.png)

In the image the most notorious details are:
* The postive terminal in the back motors is connect to the negative terminal in the front motors.
* The negative terminal in the back motors is connect to the positive terminal in the front motors.

In the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ) the front motors are inverted to the back motors as we can see in the next image:

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/4x4-robot.jpg)

Image from [BricoGeek](http://blog.bricogeek.com/noticias/tutoriales/tutorial-robot-4x4-con-arduino/).

So, if we want that the back and front motors move in the same direction (foward or reverse) we must perform the arrenge previously described. Other important details are:

* The M1 and M2 pins in the [DFRobot DF-MD V1.3](http://www.dfrobot.com/wiki/index.php?title=MD1.3_2A_Dual_Motor_Controller_(SKU:_DRI0002)) control the rover movement direction, so we can connect to a normal pin in the arduino, in my project I connect the M1 to arduino pin 4 and the M2 to arduino pin 7.
* The E1 and E2 pins in the [DFRobot DF-MD V1.3](http://www.dfrobot.com/wiki/index.php?title=MD1.3_2A_Dual_Motor_Controller_(SKU:_DRI0002)) control the rover speed, so these pins always should be connect to a pulse width modulation (PWM) pin in the arduino, in my project I connect the E1 to arduino pin 5 and the E2 to arduino pin 6.

Finally this is how my "rover" looks:

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/Rover1.jpg)

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/Rover2.jpg)

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/Rover3.jpg)

## Movement Control Library
To control the rover movement I developed the library [Pirate4WD](https://github.com/mparra-mpz/Pathfinder/tree/master/arduino/Pirate4WD), the library have 2 examples, **Movements** to test the rover movements and **Speed** to test the rover speed, both tests will help to check if the rover cabling is correct. To include the library you have to write the following line.
```c
#include <Pirate4WD.h>
```
The library constructor was difined: `Pirate4WD(int M1, int E1, int M2, int E2)`.Note that pin 4 is M1, E1 is 5, M2 is 7 and E3 is 6, so to call the library you have to write:
```c
Pirate4WD rover = Pirate4WD(4,5,7,6);
```
The following command helps to set the speed and the direction.
```c
rover.setSpeed(200);
rover.foward();
rover.reverse();
rover.left();
rover.right();
rover.stop();
```

To get the rover speed and direction you can use the following commands.
```c
rover.getSpeed();
rover.getDirection();
```

In the following [video](https://youtu.be/HoN5aC3YJ3M) you can see how the rover moves (like a Jagger).

## References
* [RUG Community](http://www.rugcommunity.org/page/dfrobot-4wd-arduino-mobile)
* [BricoGeek](http://blog.bricogeek.com/noticias/tutoriales/tutorial-robot-4x4-con-arduino/)