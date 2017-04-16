# Hardware modifications
* Remove R1 (to turn off the power LED)
* Power through 3V3, not 5V.  Remove U1 to save power.  MCP1703A can be an alternative LDO when powering by LiPo.
* Connect VBAT to VDD
* Repeated loop > 200ms -> Standby mode (start from reset every time)
    * Mode entry: WFI (Wait for Interrupt) or WFE (Wait for Event) while:
        * Set SLEEPDEEP in Cortex-M3 System Control register
        * Set PDDS bit in Power Control register (PWR_CR)
        * Clear WUF bit in Power Control/Status register (PWR_CSR)
    * wake up with WKP-pin rising edge.
    * all pins HiZ except WKP-pin.
* Turn off peripherals (by clock gating) during run-mode.
