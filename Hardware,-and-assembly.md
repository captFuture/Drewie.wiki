## 1.) Print all parts
All parts have been constructed in Autodesk Fusion 360 and exported as stl
https://www.thingiverse.com/thing:4123460

## 2.) Recommended Hardware
* 1x Raspberry Pi4 1GB

either:
* 2x A4988 Stepper Module 		https://www.aliexpress.com/item/32951539408.html
* 1x Stepper Driver carrier Board    https://de.aliexpress.com/item/32961626845.html
(Attention, the Stepper driver breakout board [has to be modified](https://github.com/captFuture/HexaDrawBot/wiki/Modifying-the-Stepper-Motor-driver-breakout) for correct function otherwise you can damage your raspberry) 
* 2x nema 17 12V Stepper Motor (12V 1,5 to 2,5A) 


or (i am using this now because it is more silent and easier):
* 2x Makerbase MK42S (https://github.com/makerbase-mks/MKS-SERVO42B)

* 1x 3.2" Raspberry pi touch display (with 3 Hardware buttons if possible) https://joy-it.net/de/products/RB-TFT3.2V2 or https://www.aliexpress.com/item/32965280840.html

* 1x DC-DC Stepdown Module 		https://www.amazon.de/MissBirdler-Spannungsregler-Spannungswandler-LM2596S-Arduino/dp/B01MFH8INK/
* 1x Power adapter 12v			https://www.banggood.com/AC-100-240V-to-DC-12V-5A-60W-Power-Supply-Adapter-For-LED-Strip-Light-p-994870.html
* 1x 12v power plug 				https://www.banggood.com/12V-DC-Power-Male-Female-Plug-Jack-Adapter-Connector-Socket-for-CCTV-5_52_5mm-p-1118094.html
* 2x telescopic camera tripod legs (can easily be replaced by wood laths )

## 3.) Wiring
![](http://tarantl.com/HexaDrawBot/images/raspberry-pinout.jpg)

Pins to connect: (Recently updated because of raspberry pwm pins)
Stepper left: 
* DIR: gpio 5 (pin29)
* STEP: gpio 13 (pin33)
* ground (pin30)
* MS1/MS2/Power gpio16 (pin36)

Stepper right: 
* DIR: gpio 6 (pin31)
* STEP: gpio 19 (pin35)
* ground (pin34)
* MS1/MS2/Power gpio20 (pin38) 

Servo:
* signal: gpio26 (pin37)
* The servo needs to be connected to 5v and ground from Stepdown Module

![](http://tarantl.com/HexaDrawBot/images/drewie_wiring_A4988.jpg)
