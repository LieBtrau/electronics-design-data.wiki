# Hardware modifications
* Remove R1 (to turn off the power LED)
* U1, Richtek RT9193, is not designed for low power.  It has 130µA quiescent current.  Replace it by a [Richtek RT9073](https://www.digikey.be/product-detail/en/richtek-usa-inc/RT9073N-33GB/RT9073N-33GBCT-ND/5639587) which only draws 3µA quiescent current.  The NCP4684 (Imax=150mA) and NCP4681 are inferior alternatives.
* Connect VBAT to VDD

# Low power modes
* [Reference](http://www.st.com/resource/en/application_note/cd00171691.pdf)
* If application has a repeated loop and every loop takes > 200ms, then use "Standby mode" (start from reset every time), which is the lowest power mode.
    * Mode entry: WFI (Wait for Interrupt) or WFE (Wait for Event) while:
        * Set SLEEPDEEP in Cortex-M3 System Control register
        * Set PDDS bit in Power Control register (PWR_CR)
        * Clear WUF bit in Power Control/Status register (PWR_CSR)
    * all pins HiZ except WKUP-pin.  WKUP pin is used for wakeup from Standby mode and forced in input pull down
configuration (rising edge on WKUP pin wakes-up the system from Standby mode).
* Turn off peripherals (by clock gating) during run-mode.

# Debugging
* During code development, make sure to add a 1000ms delay before entering standby mode.  In this way, it will be prevented that the debugger can't make connection.
* Put jumper BOOT0 in the "1" position to make sure that after a reset it runs the bootloader and not your own application.  If you had been so stupid to write an application that immediately goes to standby mode, you would no longer be able to debug.  If you "brick" your device by means of the low-power modes, you can restore it by serial programming with the built-in bootloader.  See [this page](http://www.wifi4things.com/stm32f103c8t6-blue-pill-board-with-arduino-ide-on-linux/) for instructions.