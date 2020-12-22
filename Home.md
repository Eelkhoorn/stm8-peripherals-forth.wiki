
## This repository is based on https://github.com/TG9541/stm8ef .
The aim of this contribution is to get some peripheral hardware working.

Thomas supplied a Makefile that gets you started with a minimal STM8S development board in no time:  
> hook up a ST-link-V2 to your STM8 MINDEV board,  
run "make" in terminal and you are ready to go.  

## Files
I2ISR:  interrupt service routine for I2C communication  
> Thomas wrote a interrupt service routine for I2C that greatly improved the reliability of the communication. The one published here is a variant.  

OLED: I2C SSD1306 oled display driver  
DIA:  data arrays for OLED  
  
RTC: I2C RealTimeClock modules  
 
ADC-L:    ADC single scan mode for STM8L  
ADC-LD:   ADC in DMA mode for STM8L  
  
sdinit.fs:  Initialise SD card for SPI communication  
sdfat.fs:   SD card FAT32 communication  
  
nRF:         remote console with nRF24 radio's based on Richard's library  
nRF-L:       the same for STM8L051 
  
MARK:  create marker to easily remove words from flash  
IO:      GPIO manipulation  
  
## Procedure

Hook up a ST-link-V2 to your STM8 MINDEV board.  
> $ git clone https://github.com/Eelkhoorn/stm8-peripherals-forth.git  
$ cd stm8-peripherals-forth  
$ make  
  
Now hook up a UART to the board and start playing. For further details visit https://github.com/TG9541/stm8ef . 
