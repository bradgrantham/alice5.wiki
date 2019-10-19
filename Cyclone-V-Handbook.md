[All volumes in HTML](https://www.intel.com/content/www/us/en/programmable/documentation/sam1403481100977.html)

# Volume 1: Device Overview and Datasheet

[PDF](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5v1.pdf), unpublished?

* Overview for Cyclone V Device Family
* Device Datasheet for Cyclone V Devices

# Volume 1: Device Interfaces and Integration

[PDF](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5v2.pdf)

* Logic Array Blocks (description of LEs).
    * Each LAB is 10 ALMs and a bunch of interconnect.
    * Each ALM (Adaptive Logic Module) is two 6-input LUTs, two full adders, and four FFs.
* Embedded Memory Blocks
    * 553 10,240-bit blocks (5530 Kb, 707 KB), 315 MHz max.
    * 994  MLAB 640-bit blocks (621.25 Kb), 420 MHz max.
    * MLAB come from LAB, so they take away computational resources (10 ALMs each). They’re better for wide/shallow memories like wide FIFOs.
    * The above numbers include parity bits. Not sure if we can or want to disable that.
    * See Table 2-5 for full comparison of M10K vs MLAB.
        * [Docs for using IP blocks](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_ram_rom.pdf).
* DSP Blocks
* Clocks and PLLs
* I/O
* Memory Interfaces
* Configuration

# Volume 2: Transceivers

[PDF](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5v3.pdf)

* PCIe, SATA, Ethernet, SATA, etc.

# Volume 3: Hard Processor System

[PDF](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5v4.pdf)

* Clock, reset, FPGA manager, bridges, ARM, memory controller
* How to instantiate the HPS module in Platform Designer (chapter 27).

# Volume 4: Device Basics

[PDF](https://www.intel.co.jp/content/dam/altera-www/global/ja_JP/pdfs/literature/hb/cyclone-v/cv_5v5.pdf)

* Memory blocks, DSP blocks, PLLs, I/O (pull-ups, etc.), Differential transmitters, memory interfaces, configuration, security, JTAG, power
* Transceiver details
