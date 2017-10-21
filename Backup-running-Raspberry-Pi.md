### SSH to the Raspberry Pi

`ssh root@livingroom-raspi`

### Stop the _intellihouse_ process

On the Raspberry Pi, we should stop all processes that want to write data. Most importantly, we stop the `intellihouse` process:

`killall java`

Since it writes into log files, this is cleaner -- though not essentially necessary.

### Switch off swap

Then, we must switch off swap, because it is located in a file on the mounted "/". Hence, again on the Raspberry Pi, we run this command:

`swapoff -a`

I also read the command `dphys-swapfile swapoff` somewhere, but I don't think it's needed.

### Remount the SD card read-only

Now, we can switch the SD card to read-only. `mount -o remount,ro /` did *not* work -- it said the device was busy. But I found a way:

`mount -o remount,ro /boot`
`echo u > /proc/sysrq-trigger`

Check, whether the devices are really read-only, by using `mount`. It should display "ro" (instead of "rw") for "/" and "/boot"!

### Start nc server on workstation

On the workstation which is supposed to receive the SD-card's data and dump it into a file (or onto another SD card), start netcat:

`nc -l 19000 | gunzip | dd bs=16M of=/tmp/livingroom-raspi.bin`

This opens the port 19000, unzips all incoming data and writes it into the file `/tmp/livingroom-raspi.bin`. This file can later be written to another SD card using the `dd` command, again.

### Pump SD data to nc server.

Since the SD-card is now mounted read-only, it's safe to pump it to the workstation:

`dd bs=16M if=/dev/mmcblk0 | gzip | nc MYWORKSTATION 19000`

Of course, you have to replace "MYWORKSTATION" by the host-name or IP-address of the machine running the nc server.
