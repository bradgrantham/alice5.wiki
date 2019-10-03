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
