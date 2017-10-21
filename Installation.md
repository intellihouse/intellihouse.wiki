## Download and install openHAB

Download and install the [openHAB Distribution 2.1 / Runtime Distribution](http://www.openhab.org/downloads.html). _intellihouse_ works only with version 2.1 (at least we did not test any other).

Make sure your openHAB-server runs fine, before you continue!

## Download and install the openHAB-plug-in

Download all [JAR files here from our build server (under "Build Artifacts")](https://codewizards.co/jenkins/view/intellihouse/job/org.openhab.binding.intellihouse/lastSuccessfulBuild/). Right now, these are:

* bcpg-1.56.0.jar
* bcprov-1.56.0.jar
* house.intelli.core-0.9.0-SNAPSHOT.jar
* org.apache.commons.collections4-4.0.0.jar
* org.openhab.binding.intellihouse-2.1.0-SNAPSHOT.jar
* org.apache.felix.fileinstall-3.4.0.jar
* house.intelli.pgp-0.9.0-SNAPSHOT.jar
* org.bouncycastle.openpgp.wot-1.56.0.jar 

Install them by simply dropping them into your `${openhab}/addons/` directory.

## Download and install Raspberry Pi software

On the Raspberry Pi, you need to run an up-to-date [Raspbian](https://www.raspberrypi.org/downloads/raspbian/).

Once this is running, you connect to this machine via SSH as user _root_. The _intellihouse_ Raspberry Pi software must run as root, because it otherwise cannot access the GPIO pins.

### Install Java

On your Raspberry Pi, you must first install Java:

`apt install oracle-java8-jdk mc`

Note, that we also install `mc`, because not only is the midnight commander extremely useful, but also `mcedit` is a great text editor.

### Download and install _house.intelli.raspi_

Download the [tar.gz file here from our build server (under "Build Artifacts")](https://codewizards.co/jenkins/view/intellihouse/job/house.intelli/lastSuccessfulBuild/).

Place this file on the Raspberry Pi into the `/opt/` directory.

Then extract and delete this file (you don't need the tar ball, anymore):

```
cd /opt
tar xzf *.tar.gz
rm *.tar.gz
```

Now, you have the directory `/opt/house.intelli.raspi/`.

### Start _house.intelli.raspi_

Run: `/opt/house.intelli.raspi/bin/house.intelli.raspi`


### Configure hardware and connection to openHAB-server

During its first start, _house.intelli.raspi_ creates an initial configuration in `/root/.intellihouse/`. You must adapt it to your environment.

Everything is configured using a Spring XML file: `/root/.intellihouse/spring-context-local.xml`

Read more here under [[Spring XML intellihouse hardware]].

You must restart _house.intelli.raspi_ after changing its `spring-context-local.xml`!


### Add a cron job

In order to automatically start _house.intelli.raspi_ when the Raspberry Pi boots, you have add a cron job. Therefore, you open the cron table:

`crontab -e`

Select midnight commander's editor `mcedit` when asked which editor to use (you can change later again via `select-editor`).

At the end of the cron table, you add this line:

`@reboot ( /opt/house.intelli.raspi/bin/house.intelli.raspi >> /tmp/house.intelli.raspi_reboot.log 2>&1 ) &`

Save and exit (F2 + F10).


## Securing the system

### Create OpenPGP-key-pair on openHAB-server

TBD

### Create OpenPGP-key-pair on Raspberry Pi

TBD

### Copy public key from openHAB-server to Raspberry Pi and sign it

TBD

### Copy public key from Raspberry Pi to openHAB-server and sign it

TBD

### Configure the openHAB-intellihouse-plug-in

Create the file `${openhab}/conf/services/RpcServlet.cfg` with the following contents:

```
#org.openhab.binding.intellihouse.servlet.RpcServlet:transportProvider=house.intelli.core.rpc.HttpRpcServerTransportProvider

org.openhab.binding.intellihouse.servlet.RpcServlet:transportProvider=house.intelli.pgp.rpc.PgpHttpRpcServerTransportProvider
org.openhab.binding.intellihouse.servlet.RpcServlet:localHostId=white-tower-openhab
org.openhab.binding.intellihouse.servlet.RpcServlet:pgpPassphrase=xxxGEHEIMxxx
```

The `HttpRpcServerTransportProvider` (without "Pgp") is the default -- and fine for a first test. But in a productive system, you really should always use OpenPGP!!!

