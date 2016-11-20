## Enable SPI on Raspberry Pi

One mode to enable the SPI (Serial Peripheral Interface) is to use the raspi-config command.

SSH into the Pi or if you are already within the graphic desktop environment open a terminal window and issue the following command:

<pre>sudo raspi-config</pre>

You should now see the configuration menu:

![Raspberry enable SPI stage 1](https://github.com/wiredolphin/wiredolphin.github.io/blob/master/wiki/img/raspi_config_spi_1.jpeg)  


Choose `Advance Options` and at the next menu list select `SPI`:


![Raspberry enable SPI stage 2](https://github.com/wiredolphin/wiredolphin.github.io/blob/master/wiki/img/raspi_config_spi_2.jpeg) 

![Raspberry enable SPI stage 3](https://github.com/wiredolphin/wiredolphin.github.io/blob/master/wiki/img/raspi_config_spi_3.jpeg) 


Select `YES` and afterwards `FINISH`, you're **DONE**!