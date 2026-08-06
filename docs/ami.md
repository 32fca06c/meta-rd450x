## BMC UART (J44)

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

3.3v  
[GND] [RX] [TX] [   ]  
38400 bod  
sysadmin / superuser  
```sh
PC0M42FJ login: sysadmin
Password:
[2917 INFO]SERIAL Login from IP:127.0.0.1 user:sysadmin

Executing [-/bin/sh]


BusyBox v1.13.2 (2017-12-22 12:19:00 CST) built-in shell (ash)
Enter 'help' for a list of built-in commands.

#
```

### Making a backup

```sh
df -h /tmp
umount /conf /bkupconf 2>/dev/null
dd if=/dev/mtd0 of=/tmp/stock.bin bs=65536
ls -l /tmp/stock.bin
sum -r /tmp/stock.bin
tftp -p -l /tmp/stock.bin -r rd450x-stock-PC0M42FJ-$(date +%Y%m%d).bin 100.64.0.80
rm /tmp/stock.bin
```

### Erasing the flash

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

```sh
i=0
while [ $i -lt 512 ]; do
  flash_erase /dev/mtd0 $((i*65536)) 1
  i=$((i+1))
done
```
