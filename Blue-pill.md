# Step by step debugging on STM32 Blue Pill
## Hardware adjustments
1. Blue pill: R10 0603 resistor : Replace 10K by 1K5
2. Blue pill: leave jumper on BOOT0 to GND (jumper closest to B10)
2. Stm32Nucleo: Remove jumpers on CN2 (ST-LINK NUCLEO)
3. Stm32Nucleo: Open SB12 (NRST)

## Hardware interconnection
| PIN CN4 | ST-LINK | Blue Pill |
|---------|---------|-----------|
| 1       | VDD-TARGET | 3.3 |
| 2       | SWCLK | DCLK |
| 3       | GND | G |
| 4       | SWDIO | DIO |
| 5       | NRST | R |

## Pinout
![Blue Pill Pinout](http://wiki.stm32duino.com/images/thumb/a/ae/Bluepillpinout.gif/700px-Bluepillpinout.gif)

## More information
* [ST Website: Nucleo32](http://www.st.com/content/ccc/resource/technical/document/user_manual/98/2e/fa/4b/e0/82/43/b7/DM00105823.pdf/files/DM00105823.pdf/jcr:content/translations/en.DM00105823.pdf)
* [Blue Pill STM32Duino](http://wiki.stm32duino.com/index.php?title=Blue_Pill)