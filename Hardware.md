### Getting Online with Modem Emulators

#### ESP Based Dialup over Serial

Shameless plug, I make and sell my own version of the popular RS232 to TTL WIFI Modem project. It's a modem emulator that runs on an ESP8266 chip. It acts like a Hayes modem so all of your old terminal programs can work with it. It can be used to "dial" into telnet based BBS's and more!

* [http://theoldnet.com/store](http://theoldnet.com/store)
* [https://github.com/ssshake/vintage-computer-wifi-modem](https://github.com/ssshake/vintage-computer-wifi-modem)

Todo: list all of the other competing projects here for some hopefully unbiased comparison. 

#### Raspberry Pi Based Dialup over Serial

* [http://www.steptail.com/guides:virtual_modem](http://www.steptail.com/guides:virtual_modem)
* [https://hackaday.com/2020/06/01/easy-internet-for-retro-computers-with-the-pimodem/](https://hackaday.com/2020/06/01/easy-internet-for-retro-computers-with-the-pimodem/)
* http://podsix.org/articles/pimodem/

___

### Getting Online with Real Modems

* [Doge Microsystems DIY Dialup Server](https://dogemicrosystems.ca/wiki/Dial_up_server)

This is a fantastic project that I run in my own home. Using a raspberry pi and some cheap VOIP Analog Telephone Adapters(ATA) you can connect one or more vintage computers to the internet using real modems! To scale up just buy more ATA's. Each computer can access TCP/IP dial up networking through the Pi's internet connection. They can also dial each other because each computer gets its own dedicated telephone number!

You can also create this set up on any generic linux machine, a Pi is not required. What's nice about this is it gives you more modem options. You could install an internal modem into a desktop PC motherboard which has PCI slots. With the Pi, you will need an external modem. 

* [DreamPi](https://segaretro.org/DreamPi) 

This is a similar project to Doge Microsystems' except it's for the SEGA Dreamcast and it does not use a VOIP phone network. Instead it uses a direct modem-to-modem configuration using a simple Line Voltage Inducer ([found here](https://www.tindie.com/products/theoldnet/telephone-line-voltage-inducer-for-dreamcast-lvi/)). 

* [Dialup in the Age of Broadband](https://gekk.info/articles/ata-dialup.html)
