# The Drivetrain Class #

This class outlines methods for controlling the drivetrain of the robot. This is defined as two motors driven by a L9110S chip.

Instances are created through the constructor like so:

```C++
Drive drive(int leftA, int leftB, int rightA, int rightB);
```
Note the usage of left and right, as opposed to A and B. This means you can wire it however, just make sure that the left parameters are for the pins the left wheel is connected to, to ensure that turning works correctly.

## Methods #
There are 4 methods for controlling the drivetrain. Each takes the parameter power. This defines how much power the action should be completed with. Each function has been created in a way so as to gradually change the power on the motor. This avoids sudden changes in current draw, intended to avoid overloads and bad stuff happening. However it is still recommended to put a capacitor in parallel with the VCC and GND pins of the L9110S chip.

## Begin #
```C++
drive.begin();
```
This is an important method, it is required that it is called from the setup loop, as it configures the pins.

### Forward #
```C++
drive.forward(int power);
```

Drives the drivetrain forwards with the power specified.
### Backward #
```C++
drive.backward(int power);
```

Drives the drivetrain backwards with the power specified.
### Turn Left #
```C++
drive.turnLeft(int power);
```

Does a turn on the spot to the left with the specified power.
### Turn Right #
```C++
drive.turnRight(int power);
```

Does a turn on the spot to the right with the specified power.