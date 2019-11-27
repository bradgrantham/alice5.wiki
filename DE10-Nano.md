Resources:

* [Product page](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046)
* [Downloads](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046&PartNo=4)
* [Digikey resource page](https://www.digikey.com/eewiki/display/linuxonarm/DE10-Nano+Kit)
* [Getting started with the Terasic DE10-Nano](https://www.glennklockwood.com/sysadmin-howtos/terasic-de10-nano.html) (covers getting a new SD card image)

Lawrence has a revision C.

Components:

* [[Cyclone V SoC]]
* ADV7513, which supports all video formats up to 1080p (1920x1080) and UXGA (1600x1200). Looks like it’s controlled via I2C and fed pixels on the fly (24-bit color, HS, VS, DE).
* 1 GB SDRAM
* 800 MHz dual-core ARM Cortex-A9 (HPS)

To sign in:

1. Plug in mini-USB cable in side with ethernet.
2. Insert MicroSD card.
3. Boot board.
4. In MacOS:
    1. `ls -l /dev/tty.usbserial*`
    2. `screen /dev/tty.usbserial-... 115200`
4. Sign in as root (no password). It’s also on the network but at a dynamic address, use `ifconfig` from serial. Can just ssh to root@.
5. To quit screen, type `CTRL-A CTRL-\` to quit altogether, or `CTRL-A CTRL-D` to detach.

