All hardware devices are configured via `/root/.intellihouse/spring-context-local.xml`. When you start _house.intelli.raspi_ on your Raspberry Pi, this file is automatically created (if it does not yet exist) with some example contents.

Here's explained how you can wire your Raspi and set up the devices:

# Sensor

A sensor reads data from the real world.

## Button (key, switch, push-button, etc.)

No matter what type of button -- whether it's a fancy [reed switch](https://en.wikipedia.org/wiki/Reed_switch)
or a classic [light switch](https://en.wikipedia.org/wiki/Light_switch), whether it's [latching](https://en.wikipedia.org/wiki/Latching_switch) or [non-latching](https://en.wikipedia.org/wiki/Push_switch) --, it always is represented by a `KeyButtonSensorImpl` like in this example:
```
<bean id="bedroomKeyButton" class="house.intelli.raspi.KeyButtonSensorImpl">
    <property name="pin" ref="GPIO_10" />
</bean>
```

This instantiates an object named "bedroomKeyButton" monitoring the [GPIO pin 10 (physical pin 24)](http://pi4j.com/pins/model-3b-rev1.html). It implements the interface `KeyButtonSensor` and can thus be used with all other objects supporting this interface.


# Actor

An actor changes the real world.


# Controller

A controller makes use of sensors and actors to do something meaningful.
