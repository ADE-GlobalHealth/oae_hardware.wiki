There are many ways to flash code onto a micro-controller. You (like me) might find the jump from Arduino to the STM world more than a little tricky. This is meant as a guide to help you on OAE journey. 

Obviously, the first thing to do is Google "flash STM32". This is great, except a lot of the articles are just out of date enough to be very frustrating. I have tried my best to pull from these and add workarounds when necessary. 

Note: I was using the BluePill (common STM32 dev board) as a playing ground before our OAE boards were assembled. The flashing process may be slightly different, so I have made a note of which board I was using with which technique. 

# Using Arduino via ST-LINK (BluePill)

The easiest, if not most "professional" way to flash code onto an STM32 chip is to use the Arduino IDE. In fact, ST itself provides cores for flashing their chips this way, and it is probably the environment you are most familiar with. 

Note: I could only get this to work with the old version of Arduino IDE


## Install STM32 Cores

In your Arduino IDE, go to **File > Preferences**

Add both URLs below to Additional Board Manager URLs text box:

`https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json
 http://dan.drown.org/stm32duino/package_STM32duino_index.json`

Go to **Tools > Board > Boards Manager**

Search for **STM32**, select latest version of *STM32 Core* by *STMicroelectronics* and click Install

Once the installation in finished, quit and restart Arduino IDE

Then, go into **Tools**, and make sure of the following: 

* Board: "GenericSTM32F103C6/fake STM32103C8"
* Upload Method: "STLink"

## Connect STLink

While the Blue Pill is under external power (i.e. via, USB), connect the SWD pins to the STLink like so:

* ST-Link GND to BluePillGround
* ST-Link SWDIO (pin 7) to BluePill DIO
* ST-Link SWCLK (pin 9) to BluePill CLK
* ST-Link VAPP (pins 1 or 2) to BluePill 3V3

<figure>
<img src="https://waterpigs.co.uk/img/blue-black-pill-usb-power-connection.png" alt="Trulli" style="width:100%">
<figcaption align = "center"><b>Fig.1 - BluePill -> STLink Connections</b>
</figcaption>
</figure>


<p align = "center"><img src = "https://waterpigs.co.uk/img/blue-black-pill-usb-power-connection.png"></p><p align = "center">
Fig.1 - 4K Mountains Wallpaper
</p>





