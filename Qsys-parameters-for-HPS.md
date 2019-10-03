When creating an HPS module in Qsys for the DE10-Nano, use these parameters:

* **FPGA Interfaces** tab
  * **General**
    * Enable System Trace Macrocell hardware events
  * **AXI Bridges**
    * FPGA-to-HPS: 64 bits
    * HPS-to-FPGA: 64 bits
    * Lightweight HPS-to-FPGA: 32 bits
  * **FPGA-to-HPS SDRAM interface**
    * f2h_sdram0: Avalon-MM bidirectional, 256 bits
  * **Resets**
    * Enable FGPA-to-HPS debug reset request
    * Enable FGPA-to-HPS warm reset request
    * Enable FGPA-to-HPS cold reset request
  * **DMA Peripheral Request**
    * All "No"
  * **Interrupts**
    * Enable FPGA-to-HPS interrupts
    * **HPS-to-FPGA**
      * All off
  * **EMAC ptp interface**
    * All off
* **Peripheral Pins** tab
  * **Ethernet Media Access Controller**
    * EMAC0 pin: Unused
    * EMAC0 mode: N/A
    * EMAC1 pin: HPS I/O Set 0
    * EMAC1 mode: RGMII
  * **NAND Flash Controller**
    * NAND pin: Unused
    * NAND mode: N/A
  * **Quad SPI Flash Controller**
    * QSPI pin: Unused
    * QSPI mode: N/A
  * **SD/MMC Controller**
    * SDIO pin: HPS I/O Set 0
    * SDIO mode: 4-bit Data
  * **USB Controllers**
    * USB0 pin: Unused
    * USB0 PHY interface mode: N/A
    * USB1 pin: HPS I/O Set 0
    * USB1 PHY interface mode: SDR with PHY clock output mode
  * **SPI Controllers**
    * SPIM0 pin: Unused
    * SPIM0 mode: N/A
    * SPIM1 pin: HPS I/O Set 0
    * SPIM1 mode: Single Slave Select
    * SPIS0 pin: Unused
    * SPIS0 mode: N/A
    * SPIS1 pin: Unused
    * SPIS1 mode: N/A
  * **UART Controllers**
    * UART0 pin: HPS I/O Set 0
    * UART0 mode: No Flow Control
    * UART1 pin: Unused
    * UART1 mode: N/A
  * **I2C Controllers**
    * I2C0 pin: HPS I/O Set 0
    * I2C0 mode: I2C
    * I2C1 pin: HPS I/O Set 0
    * I2C2 mode: I2C
    * I2C3 pin: Unused
    * I2C3 mode: N/A
    * I2C4 pin: Unused
    * I2C4 mode: N/A
  * **CAN Controllers**
    * CAN0 pin: Unused
    * CAN0 mode: N/A
    * CAN1 pin: Unused
    * CAN1 mode: N/A
  * **Trace Port Interface Unit**
    * TRACE pin: Unused
    * TRACE mode: N/A



