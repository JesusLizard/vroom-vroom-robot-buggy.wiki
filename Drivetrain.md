# The Drivetrain Class #

This class outlines methods for controlling the drivetrain of the robot. This is defined as two motors driven by a L9110S chip.

Instances are created through the constructor like so:

```C++
Drive drive(int leftA, int leftB, int rightA, int rightB);
```
Note the usage of left and right, as opposed to A and B. This means you can wire it however, just make sure that the left parameters are for the pins the left wheel is connected to, to ensure that turning works correctly.

## Forward #
```C++
forward(int power);
```
## Backward #
```C++
backward(int power);
```
## Turn Left #
```C++
turnLeft(int power);
```
## Turn Right #
```C++
turnRight(int power);
```