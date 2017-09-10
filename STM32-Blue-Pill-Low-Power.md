# Hardware modifications
* Remove R1 (to turn off the power LED)
* U1, Richtek RT9193, is not designed for low power.  It has 130µA quiescent current.  Replace it by a [Richtek RT9073](https://www.digikey.be/product-detail/en/richtek-usa-inc/RT9073N-33GB/RT9073N-33GBCT-ND/5639587) which only draws 3µA quiescent current.  The NCP4684 (Imax=150mA) and NCP4681 are an inferior alternatives.
* Connect VBAT to VDD

# Low power modes
* If application has a repeated loop and every loop takes > 200ms, then use "Standby mode" (start from reset every time), which is the lowest power mode.
    * Mode entry: WFI (Wait for Interrupt) or WFE (Wait for Event) while:
        * Set SLEEPDEEP in Cortex-M3 System Control register
        * Set PDDS bit in Power Control register (PWR_CR)
        * Clear WUF bit in Power Control/Status register (PWR_CSR)
    * wake up with WKP-pin rising edge.
    * all pins HiZ except WKP-pin.
* Turn off peripherals (by clock gating) during run-mode.
