# Notes
## Using the DAC on pin PA_5
To use the DAC on pin PA_5, the solder bridges SB16 and SB18 must be removed.

From the Mbed website:
> By default the PA_5 (A4) and PA_6 (A5) pins can only be used as Input floating (ADC function). Remove SB16 and SB18 solder bridges in order to use these pins as Digital output and have access to other functions (DigitalOut, SPI, PWM, etc...). Refer to the user manual for more details.

# Resources
## Website
https://os.mbed.com/platforms/ST-Nucleo-L432KC/