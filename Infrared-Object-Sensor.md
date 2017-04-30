# Infrared Class #
The infrared class is designed for implementing infrared object sensors that work in a boolean fashion.

It can be attached via the constructor

```C++
Infrared ir(int pin);
```
The pin parameter is the pin that the sensor is attached to.

## Methods #

### Begin #

```C++
ir.begin();
```

Must be called in the setup function to initialise the pin.

### Obstructed #

```C++
ir.obstructed();
```

This function returns a boolean. If true, the sensor sees something within the distance set by the potentiometer on the chip. If false it does not.