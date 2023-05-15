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

<p align = "center"><img src = "https://freeelectron.ro/wp-content/uploads/2019/12/connections.png"></p><p align = "center">
Fig.1 - BluePill -> STLink Connections
</p>

Now upload your code just like you would with an Arduino!

### Sources

* [https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48)


# Using OpenLibCM3/OpenOCD via ST-Link (BluePill)

**Note: I used Ubuntu 22.04 for this technique**


## Install ST-Link Drivers

Please note, I was unable to do this "easily" with Ubuntu's package manager (apt), so I had to build from binaries. You may have a different experience (see source #1). 

Install build tools: 

`sudo apt-get install git make cmake libusb-1.0-0-dev
sudo apt-get install gcc build-essential`

Download and build ST-Link Utilities:

`cd ~myusername
mkdir stm32
cd stm32
git clone https://github.com/stlink-org/stlink
cd stlink
cmake .
make`

Copy build binaries to their place: 

`cd bin
sudo cp st-* /usr/local/bin
cd ../lib
sudo cp *.so* /lib32`

Then udev rules: 

`sudo cp stlink/config/udev/rules.d/49-stlinkv* /etc/udev/rules.d/`

**Note: udev updates semi-often. If you have problems, that would be a good place to start looking.**

Now, plug the ST-Link device into the USB port, but DON’T CONNECT the target board, then type:

`lsusb`

You should see a USB device registered as ST-LINK/V2 (or similar)

Disconnect from USB and connect to BluePill as in previous example (see Fig.1). Make sure both yellow boot jumpers are set to "Boot 0" position. 

<p align = "center"><img src = "https://pcbwayfile.s3-us-west-2.amazonaws.com/web/20/08/18/1413432311124t.png"></p><p align = "center">
Fig.2 - Boot Jumpers Set to Flash Position
</p>

Connect USB and type: 

`st-flash read dummy.bin 0 0xFFFF`

and hope for no errors!

## Install OpenOCD

In your terminal, type: 

`sudo apt install openocd`

## Install VSCode/PlatformIO

Ok this one should be easy, just go to extensions in VSCode and install **PlatformIO** and **C/C++**. Restart VSCode. 

## Set Up Your Workspace/Upload Code

There are some shenanigans in source#2 involving setting up your workspace that only work with the example code in that tutorial, but is a good primer for when you start writing your own code. I recommend following that from here on out. 

**Be warned:** if you try and follow it from the beginning you will most likely run into issues around installing the ST-Link drivers (at least on Linux). 



### Sources

* [https://github.com/stlink-org/stlink](https://github.com/stlink-org/stlink)
* [https://www.pcbway.com/blog/technology/Juggling_STM32_Blue_Pill_For_Arduino_Jugglers.html](https://www.pcbway.com/blog/technology/Juggling_STM32_Blue_Pill_For_Arduino_Jugglers.html)
* [https://freeelectron.ro/installing-st-link-v2-to-flash-stm32-targets-on-linux/](https://freeelectron.ro/installing-st-link-v2-to-flash-stm32-targets-on-linux/)




