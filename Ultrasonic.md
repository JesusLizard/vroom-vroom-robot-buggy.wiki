# Ultrasonic Class #
This class is used to attach an HC-SR04 ultrasonic sensor to the robot. It can be attached by calling the constructor, and creating an instance.

```C++
Ultrasonic ultrasonic(int trig, int echo);
```

The trig parameter is the pin number for the trigger pin of the module, and echo is the echo pin of the module.

## Methods #

### Begin #
```C++
ultrasonic.begin();
```

This needs to be called in the setup loop, or the sensor may not work.

### Ping #
```C++
ultrasonic.ping();
```
This function pings the ultrasonic sensor, and returns the result as a float in centimetres.