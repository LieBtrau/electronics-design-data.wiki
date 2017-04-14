# Hardware modifications
* Remove R1 (to turn off the power LED)
* Power through 3V3, not 5V.  This back biases U1.  TODO: check power consumption on U1 in this case.
* Connect VBAT to VDD
* Repeated loop > 200ms -> Standby mode (start from reset every time)
    * wake up with WKP-pin rising edge.
