This is currently the most nebulous part of the design and likely to change with research and experience.

My current plan is to use Open Lighting Architecture (ola) to act as a bridge between some sort of design software (such as [Chamsys](https://chamsyslighting.com/) [MagicQ](https://chamsyslighting.com/products/magicq?variant=7841688715300)) and the Arduino.

So I anticipate [sACN](https://artisticlicenceintegration.com/technology-brief/technology-resource/sacn-and-art-net/) or something similar between the design software and the rPi, and a custom simple serial protocol between the rPi and the Arduino. I am unsure if this simple serial protocol is an OLA plugin or client, or what.

Update: It seems like a client application is the easiest way to get running. I have a simple OLA application receiving universe data and printing it to the console. It needs to be extended to support all universes and funnel them to the Arduino, which will be the bottleneck.

The OLA github is [here.](https://github.com/OpenLightingProject/ola)