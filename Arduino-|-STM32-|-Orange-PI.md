# Serial
## FTDI - TTL to USB
* Do not connect `VCC` if we're already providing power to the target board.
![FTDI](https://github.com/jrziviani/jrziviani.github.io/blob/main/attachments/ftdi.png)

## TTL to USB
* Do not connect `VCC` if we're already providing power to the target board.
![TTLUSB](https://github.com/jrziviani/jrziviani.github.io/blob/main/attachments/ttlusb.png)

## Orange Pi
* Baud rate is `1500000`
* Serial pins:
![OrangePins](https://github.com/jrziviani/jrziviani.github.io/blob/main/attachments/Orange-pi-4-lts-img77.png)
* **NOTE**: serial port must be cross-connected (`RX->TX`, `TX->RX`).
```
ftdi          orange pi
----+        +------
GND |--------| GND
 RX |--..----| RX
 TX |--' `---| TX
----+        +------
```

# Debugging
## OpenOCD config file
```Shell
$ cat config.cfg
```
```Shell
# daemon config ################################################
telnet_port 4444
gdb_port 3333

# interface config #############################################
source [find interface/stlink-v2.cfg]

# target config #################################################
source [find target/stm32f1x.cfg]

gdb_memory_map enable
```

## GDB
* Terminal 1
```Shellhell
$ openocd -f config.cfg
```
* Terminal 2
```Shell
$ gdb <program>
(gdb) target extended-remote localhost:3333
(gdb) monitor reset halt
      ^-- reset the board and wait for boot instructions
(gdb) load
      ^-- load the program into ram
(gdb) # set breakpoints
(gdb) continue
```
* `monitor reg`: show register states