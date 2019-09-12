The [[DE10-Nano]] has an Intel Cyclone® V SE 5CSEBA6U23I7NDK. Break down of model number (from [spec](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_51001.pdf), pages 12 and 13):

* 5C: Cyclone V
* SE: SoC, enhanced memory
    * Dual-core ARM Cortex-A9 at 800 MHz.
* B: No hard PCIe or hard memory controller (?)
* A6:
    * 110K LEs (vs. 45K for DE0-Nano-SoC on Alice 4)
    * 224 18x18 multipliers
    * 5,570 Kbits embedded memory (almost 700 KB)
        * Runs at up to 380 MHz.
* U: Ultra FineLine BGA (UBGA)
* 23: 672 pins
* I: Industrial (TJ = -40° C to 100° C)
* 7: Medium speed
* N: Lead-free packaging
* DK: Dunno.

6 fractional PLLs.

See the [[Cyclone V Handbook]].
