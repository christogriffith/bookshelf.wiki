This is for taking notes for the bookshelf lighting project.

# Background

The project consists of a bookcase I built, with 10 individual WS2812b LED strips, about 1 m each (~60 LEDs). Each strip is connected to the GPIO pin of an Arduino, and I have Arduino code in place to control each strip individually.

I would like to avoid writing software where possible. My initial plans consisted of writing a bunch of web APIs and custom everything, but I don't have the time or inclination (mostly the inclination) to do that all myself.

I have just bought two Fadecandy controllers which should be here tomorrow. I plan to use them, connected to the rPi, to actually drive the LEDs at higher framerates than I can get with the Arduino. Fadecandy runs an OPC server, which can listen on the network for OPC packets and render accordingly. There are some interesting projects out there to act as OPC clients, including all the demos that come with Fadecandy in Processing, C++, and several others. Any OPC-outputting program should work.

For what I want, though, I still think I'll need to write a custom program. At least I can just do it in C++. The hardest part will be a frontend that can drive this custom program.

# Pieces and Parts

[[The LEDs]]

[[The Arduino]]

[[The Raspberry Pi]]

# Links
[Open Pixel Control](http://openpixelcontrol.org/) - Potential for use between rPi and Arduino

[Open Lighting Architecture github](https://github.com/OpenLightingProject/ola)

[Open Lighting Architecture wiki](https://wiki.openlighting.org/index.php/Open_Lighting_Architecture)