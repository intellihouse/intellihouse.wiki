Shutting down the Raspberry Pi, removing its SD card and putting this card into a computer having a card reader is painful -- especially, if the Raspberry Pi works inside a suspended ceiling or is otherwise not easily accessible.

But hey, it's GNU/Linux (and not a shitty Windoof). Thus, you can easily copy the raw SD data while the Raspberry Pi is running -- over your LAN to another computer (e.g. your workstation)!

### SSH to the Raspberry Pi

```
ssh root@livingroom-raspi
```

### Stop the _intellihouse_ process

On the Raspberry Pi, we should stop all processes that want to write data. Most importantly, we stop the `intellihouse` process:

```
killall java
```

Since it writes into log files, this is cleaner -- though not essentially necessary.

### Switch off swap

Then, we must switch off swap, because it is located in a file on the mounted "/". Hence, again on the Raspberry Pi, we run this command:

```
swapoff -a
```

I also read the command `dphys-swapfile swapoff` somewhere, but I don't think it's needed.

### Remount the SD card read-only

Now, we can switch the SD card to read-only. `mount -o remount,ro /` did *not* work -- it said the device was busy. But I found a way:

```
mount -o remount,ro /boot
echo u > /proc/sysrq-trigger
```

Check, whether the devices are really read-only, by using `mount`. It should display "ro" (instead of "rw") for "/" and "/boot"!

### Start nc server on workstation

On the workstation which is supposed to receive the SD-card's data and dump it into a file (or onto another SD card), start netcat:

```
nc -l 19000 | openssl enc -a -A -aes-256-cbc -d -k 'SECRET' | gunzip | dd bs=16M of=/tmp/livingroom-raspi.bin
```

This opens the port 19000, decrypts + unzips all incoming data and writes it into the file `/tmp/livingroom-raspi.bin`. This file can later be written to another SD card using the `dd` command, again.

Of course, you must replace SECRET by a secret password. You might want to use `pwgen -s 30` to generate a secure password used to encrypt the stream. It is recommended to use a password only once.

If you want to speed things up, you can use `-aes-128-cbc` for 128-bit instead of 256-bit symmetric encryption. This is faster, but less secure. And if you're absolutely sure that all the network components can be trusted, you may omit `openssl` completely.

### Pump SD data to nc server

Since the SD-card is now mounted read-only, it's safe to pump it to the workstation:

```
dd bs=16M if=/dev/mmcblk0 | gzip | openssl enc -a -A -aes-256-cbc -e -k 'SECRET' | nc MYWORKSTATION 19000
```

Of course, you have to replace MYWORKSTATION by the host-name or IP-address of the machine running the nc server -- usually your workstation. And SECRET must be the same on both sides -- client and server. The same applies to the encryption algorithm (in case you changed it).

### Reboot Raspberry Pi

When the transfer is complete, reboot the Raspberry Pi:

```
reboot
```
