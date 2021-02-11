This is for taking notes for the bookshelf lighting project.

# Background

The project consists of a bookcase I built, with 10 individual WS2812b LED strips, about 1 m each (~60 LEDs). Each strip is connected to the GPIO pin of an Arduino, and I have Arduino code in place to control each strip individually.

I would like to avoid writing software where possible. My initial plans consisted of writing a bunch of web APIs and custom everything, but I don't have the time or inclination (mostly the inclination) to do that all myself. So I'd like to patch all the pieces together from existing technology where possible. This will require me to learn about various lighting technology protocols and programs, but that is still preferable to writing everything from scratch at this point.

# Pieces and Parts

[[The LEDs]]

[[The Arduino]]

[[The Raspberry Pi]]

# Links
[Open Pixel Control](http://openpixelcontrol.org/) - Potential for use between rPi and Arduino

[Open Lighting Architecture github](https://github.com/OpenLightingProject/ola)

[Open Lighting Architecture wiki](https://wiki.openlighting.org/index.php/Open_Lighting_Architecture)