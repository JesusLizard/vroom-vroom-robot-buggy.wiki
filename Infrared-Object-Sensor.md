# Infrared Class #
The infrared class is designed for implementing infrared object sensors like the one below.

![Infrared Object Sensor](https://photos.google.com/share/AF1QipPdRXAFbC-ks_cV1jpp8TyvgSBnWp0RacBgu1hc60zit-ufahhvaLD49URvy9g_kA/photo/AF1QipMr_bzhQ_QZXatBJLeG7S1CI18n_6VWNgy6ReBR?key=dG5sNWRpbFgzLVhFQW9DbmJUdXNZc19mOVI2c213)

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