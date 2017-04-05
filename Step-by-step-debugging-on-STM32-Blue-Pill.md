# Hardware adjustments
1. Blue pill: R10 0603 resistor : Replace 10K by 1K5
2. Blue pill: leave jumper on BOOT0 to GND (jumper closest to B10)
2. Stm32Nucleo: Remove jumpers on CN2 (ST-LINK NUCLEO)
3. Stm32Nucleo: Open SB12 (NRST)

## Hardware interconnection
| PIN CN4 | ST-LINK    | Blue Pill |
|---------|------------|-----------|
| 1       | VDD-TARGET | 3.3       |
| 2       | SWCLK      | DCLK      |
| 3       | GND        | G         |
| 4       | SWDIO      | DIO       |
| 5       | NRST       | R         |
|         |            |           |
|         | CN10.8 (5V power out)| 5V        |

## Pinout
![Blue Pill Pinout](http://wiki.stm32duino.com/images/thumb/a/ae/Bluepillpinout.gif/700px-Bluepillpinout.gif)

## More information
* [ST Website: Nucleo32](http://www.st.com/content/ccc/resource/technical/document/user_manual/98/2e/fa/4b/e0/82/43/b7/DM00105823.pdf/files/DM00105823.pdf/jcr:content/translations/en.DM00105823.pdf)
* [Blue Pill STM32Duino](http://wiki.stm32duino.com/index.php?title=Blue_Pill)

# Debugging
## Checking openOcd connection
Open a terminal and run the following command

    :~$ openocd -f interface/stlink-v2-1.cfg -f target/stm32f1x_stlink.cfg  

The output should show some messages starting with "Info :"  
If that is not the case, run the openocd command with debugging info enabled and see if you can find where it goes wrong.

    :~$ openocd -f interface/stlink-v2-1.cfg -f target/stm32f1x_stlink.cfg -d  

## Checking with Telnet
If you get the above fixed, while openocd is running, open another terminal window and test the following commands.

     :~$ telnet localhost 4444  
     > poll  
     > init
     > reset halt  
     > flash probe 0  
     STM32L flash size is 64kb, base address is 0x8000000  
     flash 'stm32lx' found at 0x08000000  
     > exit  

## Check with gdb
While openocd is running, run the gdb version of your toolchain or the one from Fedora in another terminal window.  The following commands should work without generating errors.

    :~$ arm-none-eabi-gdb  
    (gdb) target remote :3333  
    (gdb) mon reg  
    (gdb) info frame  
    (gdb) quit

# Building using the Arduino environment

    ~/Downloads/arduino-1.6.9/arduino --verify --board Arduino_STM32:STM32F1:genericSTM32F103C --pref target_package=Arduino_STM32 --pref build.path=./build --pref target_platform=STM32F1 --pref board=genericSTM32F103C --pref custom_device_variant=genericSTM32F103C_STM32F103C8 --pref custom_cpu_speed=genericSTM32F103C_speed_72mhz /home/ctack/Arduino/BluePillBlinky/BluePillBlinky.ino --verbose  

## More information
* [STM32F103RB Nucleo toolchain setup](https://github.com/LieBtrau/Aiakos/wiki/STM32F103RB-Nucleo-toolchain-setup)
* [Blue Pill with Arduino on Linux](http://www.wifi4things.com/stm32f103c8t6-blue-pill-board-with-arduino-ide-on-linux/)

# Setting up IDE
## QtCreator
Open a new project: File -> New File or Project... -> Import Project -> Import Existing Project:
* Project Name: ArduinoBluePillBlinky
* Location: /<path to your homedir>/Arduino/BluePillBlinky
