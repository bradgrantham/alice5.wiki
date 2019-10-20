When creating an HPS module in Quartus Platform Designer (Qsys) for the DE10-Nano, use these parameters. See chapter 28 of the [[Cyclone V Handbook]] for details for these parameters.

* **FPGA Interfaces**
  * **General**
    * Enable MPU standby and event signals
      * So the FPGA can know the standby state of the ARM.
    * Enable general purpose signals
      * This is for the pair of 32-bit signals between the ARM and the FPGA (`h2f_gp` and `f2h_gp`).
    * Enable [[System Trace Macrocell]] hardware events
      * The STM (System Trace Macrocell) has 28 event pins (`f2h_stm_hw_events[28]`) for FPGA to trigger events to it. I believe this is for debugging from the host computer, and we don't use it ourselves.
    * The rest are mostly for debugging.
  * **AXI Bridges**
    * FPGA-to-HPS: 64 bits
    * HPS-to-FPGA: 64 bits
    * Lightweight HPS-to-FPGA: 32 bits
  * **FPGA-to-HPS SDRAM interface**
    * f2h_sdram0: Avalon-MM bidirectional, 256 bits
  * **Resets**
    * Enable FPGA-to-HPS debug reset request
    * Enable FPGA-to-HPS warm reset request
    * Enable FPGA-to-HPS cold reset request
  * **DMA Peripheral Request**
    * All "No"
  * **Interrupts**
    * Enable FPGA-to-HPS interrupts
    * **HPS-to-FPGA**
      * All off
  * **EMAC ptp interface**
    * All off
* **Peripheral Pins**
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
* **HPS Clocks**
  * **Input Clocks**
    * **External Clock Sources**
      * EOSC1 clock frequency: 25.0 MHz
      * EOSC2 clock frequency: 25.0 MHz
    * **FPGA-to-HPS PLL Reference Clocks**
      * Both disabled
      * Both 0 MHz
    * **Peripheral FPGA Clocks**
      * All 100 MHz
  * **Output Clocks**
    * **Clock Sources**
      * Peripheral PLL reference clock source: EOSC1 clock
      * SDMMC clock source: Peripheral NAND SDMMC clock
      * NAND clock source: Peripheral NAND SDMMC clock
      * QSPI clock source: Main QSPI clock
      * L4MP clock source: Peripheral base clock
      * L4SP clock source: Peripheral base clock
    * **Main PLL Output Clocks - Desired Frequencies**
      * Default MPU clock frequency: 800 MHz
      * Use default MPU clock frequency
      * MPU clock frequency: 800 MHz
      * L3 MP clock frequency: 200 MHz
      * L3 SP clock frequency: 100 MHz
      * Debug AT clock frequency: 25 MHz
      * Debug clock frequency: 12.5 MHz
      * Debug trace clock frequency: 25 MHz
      * L4 MP clock frequency: 100 MHz
      * L4 SP clock frequency: 100 MHz
      * Configuration/HPS-to-FPGA user 0 clock frequency: 100 MHz
    * **Peripheral PLL Output Clocks - Desired Frequencies**
      * SDMMC clock frequency: 200 MHz
      * NAND clock frequency: 12.5 MHz
      * QSPI clock frequency: 370 MHz
      * EMAC0 clock frequency: 250 MHz
      * EMAC1 clock frequency: 250 MHz
      * USB clock frequency: 200 MHz
      * SPI clock frequency: 200 MHz
      * CAN0 clock frequency: 100 MHz
      * CAN1 clock frequency: 100 MHz
      * GPIO debounce clock frequency: 32000 Hz
    * **HPS-to-FPGA User Clocks**
      * All unchecked
      * HPS-to-FPGA user 0 clock frequency: 100 MHz
      * HPS-to-FPGA user 1 clock frequency: 100 MHz
      * HPS-to-FPGA user 2 clock frequency: 160 MHz
* **SDRAM**
  * SDRAM Protocol: DDR3
  * **PHY Settings**
    * **Clocks**
      * Memory clock frequency: 400 MHz
      * Checkbox off
      * Achieved memory clock frequency: 400 MHz
      * PLL reference clock frequency: 25 MHz
    * **Advanced PHY Settings**
      * Supply Voltage: 1.5V DDR3
      * I/O standard: SSTL-15
  * **Memory Parameters**
    * Memory vendor: Other
    * Memory format: Discrete Device
    * Memory device speed grade: 800 MHz
    * Total interface width: 32
    * Number of DQS groups: 4
    * Number of chip select/depth expansion: 1
    * Number of clocks: 1
    * Row address width: 15
    * Column address width: 10
    * Bank-address width: 3
    * Enable DM pins
    * DQS # Enable
    * **Memory Initialization Options**
      * Mirror Addressing: 1 per chip select: 0
      * (off) Address and command parity
      * Burst Length: Burst chop 4 or 8 (on the fly)
      * Read burst Type: Sequential
      * DLL precharge power down: DLL off
      * Memory CAS latency setting: 7
      * Output drive strength setting: RZQ/6
      * ODT Rtt nominal value: RZQ/6
      * Auto selfrefresh method: Manual
      * Selfrefresh temperature: Normal
      * Memory write CAS latency setting: 7
      * Dynamic ODT (Rtt_WR) value: Dynamic ODT off
  * **Memory Timing**
    * tIS (base): 175 ps
    * tIH (base): 250 ps
    * tDS (base): 50 ps
    * tDH (base): 125 ps
    * tDQSQ: 120 ps
    * tQH: 0.38 cycles
    * tDQSCK: 400 ps
    * tDQSS: 0.25 cycles
    * tQSH: 0.38 cycles
    * tDSH: 0.2 cycles
    * tDSS: 0.2 cycles
    * tINIT: 500 us
    * tMRD (tMRW): 4 cycles
    * tRAS: 35 ns
    * tRCD: 13.75 ns
    * tRP: 13.75 ns
    * tREFI (tREFIab): 7.8 us
    * tRFC (tRFCab): 300 ns
    * tWR: 15 ns
    * tWTR: 4 cycles
    * tFAW: 37.5 ns
    * tRRD: 7.5 ns
    * tRTP: 7.5 ns
  * **Board Settings**
    * **Setup and Hold Derating**
      * Derating method: Use Altera's default settings
      * CK: 2
      * Address and command slew rate: 1
      * DQS: 2
      * DQ slew rate: 1
      * tIS: 0.325 ns
      * tIH: 0.35 ns
      * tDS: 0.2 ns
      * tDH: 0.225 ns
    * **Channel Signal Integrity**
      * Derating Method: Use Altera's default settings
      * All 0 ns
    * **Board Skews**
      * Maximum CK delay to DIMM/device: 0.6 ns
      * Maximum DQS delay to DIMM/device: 0.6 ns
      * Minimum delay difference between CK and DQS: -0.01 ns
      * Maximum delay difference between CK and DQS: 0.01 ns
      * Maximum skew within DQS group: 0.02 ns
      * Maximum skew between DQS groups: 0.02 ns
      * Average delay difference between DQ and DQS: 0 ns
      * Maximum skew within address and command bus: 0.02 ns
      * Average delay difference between address and command and CK: 0 ns

# Minimal HPS configuration

You can turn off much of the above. Keep the memory settings the same.

1. Generate the files from Platform Designer.
2. Add the `.qip` file to your project (Project -> Add/Remove files in project).
3. Uncomment out the `define ENABLE_HPS` line at the top of the top-level file.
4. Add the `hps/hps_inst.v` file to your top level and fill in the parameters.
5. Run analysis and synthesis (Processing -> Start -> Start Analysis and Synthesis).
6. Run the TCL script to add the SDRAM constraints (Tools -> Tcl Scripts -> `hps/synthesis/submodules/hps_sdram_p0_pin_assignments.tcl`).
7. Compile the project.
