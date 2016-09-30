![hereyourID](https://cloud.githubusercontent.com/assets/10587300/18410951/a5409d64-776d-11e6-8de0-1b9c63b7a6f2.gif)
# Parts List

* Flora board from Adafruit ([link](https://www.adafruit.com/product/659))
* I2C OLED screen from SeeedStudio or ([link](https://www.seeedstudio.com/Grove-OLED-Display-0.96%22-p-781.html)) Adafruit ([link](https://www.adafruit.com/product/931))
* RFID Reader ([link](http://rfidshop.net/em4100tk4100so-117845em4305-lf-rfid-moduledthink302tmodule-p-464.html ))
* 9v battery clip
* L4940V5 voltage regulator
* 0.1 uF capacitor
* 22 uF capacitor
* access to a 3D printer for the case ([link]http://www.thingiverse.com/thing:1764213)

# Steps

## Power supply block

I'm powering the project using a 9v battery. We need to bring this to 5v for the controller and the RFID reader. The power supply block is based on the L4940V5 voltage regulator and the two capacitors. To build it you can refer to the voltage regulator datasheed or have a look to the following pictures.
I cut a matrix board. Put some hot glue on the incoming and outgoing wires soldering point to make them stronger.
![ps1](https://cloud.githubusercontent.com/assets/10587300/18410906/95c17346-776c-11e6-860a-56a18a30431a.JPG)
the 22uF capacitor is the one nearest to the 9v battery clip. This is the reverse of the board:
![ps2](https://cloud.githubusercontent.com/assets/10587300/18410905/95bed398-776c-11e6-9d4e-a98d652ad0d8.JPG)
then place it in the case as follow (the case is available on Thingverse)
![ps3](https://cloud.githubusercontent.com/assets/10587300/18410909/95c4c546-776c-11e6-8aa2-428426de084a.JPG)

## Power Switch

I added on the side of the case a power switch. I used one I had in my lab, you can use whatever you want.
**NOTE: in the following picture I interrupted the line after the voltage regulator. This is going to drain your battery even when the switch is off. It's better to break the line before, so interrupt the red wire of the 9v battery clip. I already fixed this, but I don't have a clear pitcure :-)**
![ps4](https://cloud.githubusercontent.com/assets/10587300/18410907/95c22e9e-776c-11e6-9bba-fdc330a98959.JPG)

## Mount the reader

So, we are almost finished. Now we can mount the RFID reader on the two mounting point and hot glue the copper coil in place. Before placing the board, you have to solder 4 wires from the RFID board.
The reader has an USB port, and the connections are replicated on the right side of the board (looking at the picture). The 4 connections are for 5v, GND, RX and TX. You'll have to connect these to the Flora board accordingly.
The 5v and ground are the sides connections, the serial are the two in the center:

![rfid](https://cloud.githubusercontent.com/assets/10587300/18410908/95c2c552-776c-11e6-9e8d-b65ac8aecf92.JPG)

## Mount the controller

Now we have to mount the Flora board, the screen and solder everything. The flora board is mount on a custom stand (available with the case on Thingverse, put a bit of glue to hold it)
![flora](https://cloud.githubusercontent.com/assets/10587300/18410910/95c7b9ae-776c-11e6-92b8-278c703461f2.JPG)
I summarize the connections here:
* all power lines need to be connected to VBATT 
* connect the GND as you prefer on the available connections point (from RFID, screen and battery)
* connect the serial from RFID reader to D9 and D10. Don't worry if you invert them, you can reverse in the code
* SDA and SCL coming from the screen must go to the proper connections on Flora
* if you use an OLED screen with a RESET line, attach it to D6

## Load the code

Now you can open Arduino IDE and load the code from GITHUB