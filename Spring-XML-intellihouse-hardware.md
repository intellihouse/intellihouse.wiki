All hardware devices are configured via `/root/.intellihouse/spring-context-local.xml`. When you start _house.intelli.raspi_ on your Raspberry Pi, this file is automatically created (if it does not yet exist) [with some example contents](https://github.com/intellihouse/intellihouse/blob/master/house.intelli/house.intelli.raspi/src/main/resources/house/intelli/raspi/spring-context-local.xml).

**Important:** You must restart _house.intelli.raspi_ after changing its `spring-context-local.xml`!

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

If the physical button gives a HI on the GPIO pin when we would expect a LO and vice-versa, we can invert the signal easily by adding the `inverse` property:

```
<bean id="bedroomKeyButton" class="house.intelli.raspi.KeyButtonSensorImpl">
    <property name="pin" ref="GPIO_10" />
    <property name="inverse" value="true" />
</bean>
```

## Remote button

If a button is physically connected to another Raspberry Pi, you can use a `KeyButtonSensorRemote` instead of a locally connected `KeyButtonSensorImpl`:

```
<bean id="verandaKeyButtonRemote0" class="house.intelli.raspi.KeyButtonSensorRemote">
    <property name="remoteBeanRef">
        <bean class="house.intelli.core.rpc.RemoteBeanRef">
            <property name="hostId" value="white-tower-030" />
            <property name="beanId" value="verandaKeyButton0" />
        </bean>
    </property>
</bean>
```

In this example, the physical button is registered on the host `white-tower-030` like this:

```
<bean id="verandaKeyButton0" class="house.intelli.raspi.KeyButtonSensorImpl">
    <property name="pin" ref="GPIO_13" />
</bean>
```

While a `KeyButtonSensorImpl` addresses the physical button via the local GPIO `pin` property, the `KeyButtonSensorRemote` uses a `RemoteBeanRef` which addresses a separate host (via the `hostId`) and the real `KeyButtonSensorImpl`'s `id` (via the `beanId`).

Of course, when using OpenPGP (strongly recommended!), the two Raspberry Pis must both have each other's public key and there must be a chain-of-trust (in my case both public keys are signed by the openHAB-server).


# Actor

An actor changes the real world.

## Relay

The most simple output is a [relay](https://en.wikipedia.org/wiki/Relay): Switch a device in the real world on or off.

Of course, the actual electronics don't matter -- this might be a thyristor or a transistor rather than a relay --, but in most cases, this actually is a relay (with [some driver electronics](https://github.com/intellihouse/intellihouse/blob/master/house.intelli/house.intelli.raspi/electronics/Relay_Raspi_interface.dia) containing a transistor and other stuff). What matters, is that this is an output with two states: on or off.

```
<bean id="bedroomPowerSupply" class="house.intelli.raspi.RelayActorImpl">
    <property name="pin" ref="GPIO_07" />
</bean>
```

This causes an object named `bedroomPowerSupply` implementing the interface `RelayActor` to be instantiated on GPIO pin 7.


## Dimmer

In order to dim a light (using pulse-width-modulation, PWM), we can add a `DimmerActorImpl`:
```
<bean id="bedroomLight0" class="house.intelli.raspi.DimmerActorImpl">
    <property name="pin" ref="GPIO_01" />
</bean>
```

This instantiates an object with the name `bedroomLight0` implementing the `DimmerActor` interface and giving an output PWM signal on the GPIO pin 1. The [circuit diagram is here](https://github.com/intellihouse/intellihouse/blob/master/house.intelli/house.intelli.raspi/electronics/LED_Raspi_interface.dia).


# Controller

A controller makes use of sensors and actors to do something meaningful.

## Light controller

The `LightControllerImpl` combines at least one `KeyButton` with at least one `DimmerActor` and an (optional) `RelayActor` (or multiple of them):

```
<bean id="bedroomLightController" class="house.intelli.raspi.LightControllerImpl">
    <property name="keyButtons">
        <list>
            <ref bean="bedroomKeyButton" />
        </list>
    </property>
    <property name="lights">
        <list>
            <ref bean="bedroomLight0" />
            <ref bean="bedroomLight1" />
        </list>
    </property>
    <property name="powerSupplies">
        <list>
            <ref bean="bedroomPowerSupply" />
        </list>
    </property>
</bean>
```

The `LightControllerImpl` gets notified by any of its registered key-buttons. When the user presses one of the keys quickly, it toggles the lights between on and off. When the user holds a key pressed for a few seconds, the lights are slowly dimmed brighter or darker (it switches the direction back and forth).

Whenever one of the lights is on (dimmed state > 0%), the controller automatically powers on its power-supplies. If all lights are off (dimmed state = 0%), the controller powers off all its power-supplies.

The `LightControllerImpl` also implements the `DimmerActor` interface and can therefore be addressed by openHAB as a single (composite) light.

### Multiple light-controllers share a single power-supply

In the following example, the `kitchenLightController` and the `laundryLightController` share the single power-supply `kitchenLaundryPowerSupply`:

```
<bean id="kitchenLaundryPowerSupply" class="house.intelli.raspi.RelayActorImpl">
    <property name="pin" ref="GPIO_15" />
</bean>

<bean id="kitchenPowerSupply" class="house.intelli.raspi.RelayActorVirtual" />

<bean id="laundryPowerSupply" class="house.intelli.raspi.RelayActorVirtual" />

<bean id="kitchenLaundryPowerSupplyGroup" class="house.intelli.raspi.RelayActorGroupOr">
    <property name="input">
        <list>
            <ref bean="kitchenPowerSupply" />
            <ref bean="laundryPowerSupply" />
        </list>
    </property>
    <property name="output" ref="kitchenLaundryPowerSupply" />
</bean>

<bean id="kitchenLightController" class="house.intelli.raspi.LightControllerImpl">
    <property name="keyButtons">
        <list>
            <ref bean="kitchenKeyButton" />
        </list>
    </property>
    <property name="lights">
        <list>
            <ref bean="kitchenLight0" />
            <ref bean="kitchenLight1" />
        </list>
    </property>
    <property name="powerSupplies">
        <list>
            <ref bean="kitchenPowerSupply" />
        </list>
    </property>
</bean>

<bean id="laundryLightController" class="house.intelli.raspi.LightControllerImpl">
    <property name="keyButtons">
        <list>
            <ref bean="laundryKeyButton" />
        </list>
    </property>
    <property name="lights">
        <list>
            <ref bean="laundryLight0" />
        </list>
    </property>
    <property name="powerSupplies">
        <list>
            <ref bean="laundryPowerSupply" />
        </list>
    </property>
</bean>
```
Because each light-controller exclusively controls a relay-actor (as power-supply), we introduce two virtual relay-actors, which we assign to the light-controllers. These virtual actors are then combined by the `kitchenLaundryPowerSupplyGroup` (an ORing group, i.e. a group that energizes its output as soon as at least one of its inputs is energized).


### Combine multiple physical light-controllers into a single federated light-controller

Sometimes, you might want to combine multiple physical light-controllers to cooperate as one single large light-controller (e.g. the multiple floors of a staircase). This can be done by adding `federatedLightControllers` to _one_ of the member-light-controllers:

```
<bean id="corridorLightController" class="house.intelli.raspi.LightControllerImpl">                                                                             
    <property name="autoOffPeriod" value="300" />                                                                                                           
    <property name="federatedLightControllers">                                                                                                             
        <list>                                                                                                                                          
            <bean class="house.intelli.core.rpc.RemoteBeanRef">                                                                                     
                <property name="hostId" value="white-tower-030" />                                                                              
                <property name="beanId" value="corridorLightController" />                                                                      
            </bean>                                                                                                                                 
            <bean class="house.intelli.core.rpc.RemoteBeanRef">                                                                                     
                <property name="hostId" value="white-tower-100" />                                                                              
                <property name="beanId" value="corridorLightController" />                                                                      
            </bean>                                                                                                                                 
            <bean class="house.intelli.core.rpc.RemoteBeanRef">                                                                                     
                <property name="hostId" value="white-tower-200" />                                                                              
                <property name="beanId" value="corridorLightController" />                                                                      
            </bean>                                                                                                                                 
        </list>                                                                                                                                         
    </property>                                                                                                                                             
    <property name="keyButtons">                                                                                                                            
        <list>                                                                                                                                          
            <ref bean="corridorKeyButton" />                                                                                                        
        </list>                                                                                                                                         
    </property>                                                                                                                                             
    <property name="lights">                                                                                                                                
        <list>                                                                                                                                          
            <ref bean="corridorLight0" />                                                                                                           
            <ref bean="corridorLight1" />                                                                                                           
        </list>                                                                                                                                         
    </property>                                                                                                                                             
    <property name="powerSupplies">                                                                                                                         
        <list>                                                                                                                                          
            <ref bean="corridorPowerSupply" />                                                                                                      
        </list>                                                                                                                                         
    </property>                                                                                                                                             
</bean>                                                                                                                                                         
```
Important: You do not need to declare this redundantly! Only one of the multiple light-controllers taking part in a federation needs to declare its peers.

Important 2: If you ever remove one of the federated peers, you must reboot all the physical devices taking part in the federation! Otherwise the removed peer pops up, again, because they currently merge the federation purely additively. The reboot of all the devices must happen within the same minute (the more simultaneous, the better) to avoid the federation setup from happening with old data (if at least one of the devices was not yet restarted).


## Relay controller

Sometimes, you might not need to dim a light, but just switch it on and off. That can be easily done with a `RelayControllerImpl`:

```
<bean id="auxiliaryLightController" class="house.intelli.raspi.RelayControllerImpl">
    <property name="keyButtons">
        <list>
            <ref bean="auxiliaryKeyButton" />
        </list>
    </property>
    <property name="powerSupplies">
        <list>
            <ref bean="auxiliaryPowerSupply" />
        </list>
    </property>
</bean>
```

Whenever someone enters the auxiliary room and presses (and immediately releases) the push-button, the power-supply is switched on -- or off.

If the door contains a sensor and you want the lights to be automatically switched on, whenever the door is open (and switched off, when the door is closed), all you need to do is add the `latching` property like this:

```
<bean id="storageLightController" class="house.intelli.raspi.RelayControllerImpl">
    <property name="latching" value="true" />
    <property name="keyButtons">
        <list>
            <ref bean="storageDoorSensor" />
        </list>
    </property>
    <property name="powerSupplies">
        <list>
            <ref bean="storagePowerSupply" />
        </list>
    </property>
</bean>
```
