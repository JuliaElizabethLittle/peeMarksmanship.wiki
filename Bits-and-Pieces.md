## Electronic Bits

So, first of all we obviously needed the sensors. 

### Sensors
We first had the idea of a liquid sensor that measured the amount oof liquid that goes down through a pipe, [here](http://hetpro-store.com/TUTORIALES/sensor-de-flujo/). But as you will have seen in you visited the page, it measures LITRES of liquid....and well, it seemed a bit much, considering we we're measuring someone's pee...

So we took a look at cars and windscreen wipers that automatically turn on when they detect rain. And decided to go for those sensors. Since apart from the digital entry that measures if it's raining or not, there is also an analogical input that gives you a value between 0 and 1023. [RainSensor](http://tutorial.cytron.com.my/2014/07/08/rain-sensor-module-sn-rain-mod/)

The thing is, we bought the sensors, and received them (on time) but they weren't as good as we'd hoped. 
We bought three sensors (one for each level of accuracy) and only one would read the liquid on them, and all three after 5 minutes of them being around water started to oxidate. So that was a bit of a disappointment...
We are going to try soldering over the circuit of them to see if they then work better. So far we've been testing with Pot sensors to see if our code was working properly. Here we can see a diagram of how it should be connected:

![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/Screen%20Shot%202016-11-28%20at%2021.37.16.png)

### Arduino

We bought an [Arduino Uno](https://store.arduino.cc/product/GBX00066) board, with some [wires](https://store.arduino.cc/product/C000036) and a [bread board and more cables.](https://store.arduino.cc/product/M000005). We also needed some [pushbuttons](https://store.arduino.cc/product/C000027) and a [LCD display](https://store.arduino.cc/product/C000046). All the other things we already had (resistors, LED's etc). But can also be found at the [Arduino Store](https://store.arduino.cc)

Further developements made us switch to the much cooler and more importantly internet connected [Arduino Yún](https://store.arduino.cc/product/A000008)

## Not-so-electrical bits

Here is where we had to improvise... Because we were making a bullseye that had to go in a toilet, we needed it to be waterproof, so being the designers that we are, we decided to model a 3D bullseye of our own design and 3D print it. 

![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/15139451_10210235413195809_1771455141_n.png.jpeg)
![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/15139623_10210235413155808_344175136_n.png.jpeg)
![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/15174637_10210235413235810_299962559_n.png.jpeg)
![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/15211786_10210235413115807_712876563_n.png.jpeg)


