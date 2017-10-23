An openHAB configuration consists of at least 3 files:
* Things
* Items
* Sitemap

Before you continue reading this page, I recommend to first read the [overview of openHAB's concepts](http://docs.openhab.org/concepts/). You should read at least this "Overview" page -- reading the sub-pages is helpful, but not essential.


# Things

*Things* are declared in `*.things` files.

In the context of intellihouse, a *thing* is a *device type* managed by a *single* Raspberry Pi. Take this excerpt from my productive `whitetower.things` file:

```
intellihouse:dimmer:host010 [ hostId="white-tower-010" ]
intellihouse:dimmer:host020 [ hostId="white-tower-020" ]
intellihouse:switch:host020 [ hostId="white-tower-020" ]
```

This excerpt registers 2 raspis (host-ids "white-tower-010" and "white-tower-020") with the 2nd raspi managing both dimmers and switches. The 1st raspi manages dimmers only.

Even though, each raspi manages 5 or even more dimmable lights, there is only 1 *thing*, because all lights are of the same *type*: "dimmer". If more than this one type is needed, a new line needs to be added for the new type -- despite the same raspi being used.

Here are more infos about *things* on the openHAB site:

* [Concepts / Things](http://docs.openhab.org/concepts/things.html)
* [Configuration / Things](http://docs.openhab.org/configuration/things.html)

# Items

*Items* are declared in `*.items` files.

Every item represents a property of the house. For example, every dimmable light is such a property. A single dimmable light might even have 2 items: One for the brightness and one for the colour.

Here an excerpt from my productive `whitetower.items` file:

```
Switch Auxiliary02_LightAll          "Light Auxiliary02 All"  (Auxiliary02, Lights) { channel = "intellihouse:switch:host020:auxiliaryLightController" }

Dimmer Room02_LightGarageAll         "Light Garage All"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:garageLightController"}
Dimmer Room02_Light0                 "Light Garage 0"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:garageLight0"}
Dimmer Room02_Light1                 "Light Garage 1"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:garageLight1"}
Dimmer Room02_Light2                 "Light Garage 2"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:garageLight2"}

Dimmer Room02_LightVerandaAll        "Light Veranda All"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:verandaLightController"}
Dimmer Room02_Light3                 "Light Veranda 3"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:verandaLight0"}
Dimmer Room02_Light4                 "Light Veranda 4"  (Room02, Lights)  {channel = "intellihouse:dimmer:host020:verandaLight1"}
```

All of these *items* are controlled by the same raspi named "host020" in the `*.things` files, i.e. having the host-id "white-tower-020".

This one raspi provides two *things*: One for all devices of type "switch" and one for all devices of type "dimmer".

The name following after the *item*'s prefix -- e.g. "verandaLight0" following "intellihouse:dimmer:host020:" -- is Spring's bean-id declared in the `spring-context-local.xml` on the raspi -- e.g. like this:

```
<bean id="verandaLight0" class="house.intelli.raspi.DimmerActorImpl">
    <property name="pin" ref="GPIO_01" />
</bean>
```

Thus, every Spring *bean* on the raspi is represented in openHAB by a *channel* used in an *item* -- if it is supported by openHAB, i.e. can be read (a sensor) or modified (an actor). Of course, not all Spring *beans* can be controlled by openHAB. Only those that represent actual controllable devices.

Here are more infos about *items* on the openHAB site:

* [Concepts / Items](http://docs.openhab.org/concepts/items.html)
* [Configuration / Items](http://docs.openhab.org/configuration/items.html)


## Switch

A switch can set a real-world-object in 2 different states, usually "on" and "off".

* Item type: `Switch`
* Thing type: `switch`
* Java interface: `house.intelli.raspi.RelayActor`
* Java implementations:
  * `house.intelli.raspi.RelayActorImpl`
  * `house.intelli.raspi.RelayControllerImpl`


## Dimmer

A dimmer can modify a real-world-object gradually -- from 0%...100%.

* Item type: `Dimmer`
* Thing type: `dimmer`
* Java interface: `house.intelli.raspi.DimmerActor`
* Java implementations:
  * `house.intelli.raspi.DimmerActorImpl`
  * `house.intelli.raspi.LightControllerImpl`


# Sitemap

The sitemap declares what *items* exist and how to organize them -- in frames and groups.

Please read the page [Sitemaps](http://docs.openhab.org/configuration/sitemaps.html) in the openHAB documentation.

