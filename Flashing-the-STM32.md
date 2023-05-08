There are many ways to flash code onto a micro-controller. You (like me) might find the jump from Arduino to the STM world more than a little tricky. This is meant as a guide to help you on OAE journey. 

Obviously, the first thing to do is Google "flash STM32". This is great, except a lot of the articles are just out of date enough to be very frustrating. I have tried my best to pull from these and add workarounds when necessary. 

# Using Arduino

The easiest, if not most "professional" way to flash code onto an STM32 chip is to use the Arduino IDE. In fact, ST itself provides cores for flashing their chips this way, and it is probably the environment you are most familiar with. 

One thing to note is that I was unable to do this is the most recent version of Arduino IDE. You're more than welcome to try it yourself, but fair warning. 

## Install STM32 Cores

In your Arduino IDE, go to **File > Preferences**

Add both URLs below to Additional Board Manager URLs text box:

`https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json
 http://dan.drown.org/stm32duino/package_STM32duino_index.json`


![](https://giphy.com/embed/jtOiMr9m84Oa8d710R)

<iframe src="https://giphy.com/embed/jtOiMr9m84Oa8d710R" width="480" height="250" frameBorder="0" class="giphy-embed" allowFullScreen></iframe><p><a href="https://giphy.com/gifs/jtOiMr9m84Oa8d710R">via GIPHY</a></p>

