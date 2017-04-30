# The Drivetrain Class #

This class outlines methods for controlling the drivetrain of the robot. This is defined as two motors driven by a L9110S chip.

Instances are created through the constructor like so:

```C++
Drive drive(int leftA, int leftB, int rightA, int rightB);
```