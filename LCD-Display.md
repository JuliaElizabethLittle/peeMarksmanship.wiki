We wanted to have a display in which the Score of a person was displayed. And latter maybe the high scores of the day could scroll by, but that would be an added value. So the first thing we did was get an [Arduino Crystal Display](https://store.arduino.cc/product/C000046). To try it out we tried [this](https://www.arduino.cc/en/Tutorial/HelloWorld) example (hello world!). We connected our Arduino and the Display the following way: 

![](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/Screen%20Shot%202016-12-04%20at%2019.39.38.png)

And then wrote:

```arduino

#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 10, 5, 4, 3, 2);

void setup()
{
  lcd.begin(16,1);
  lcd.print("hello, world!");
}

void loop() {}

```

So the first thing it does is set up the library included in Arduino, and then it declares all the pins that are connected to the display. 
After that you simply ask the lcd to begin (by introducing the number of columns and rows (16,1) and then it's as easy as printing the text you want there to appear. 

 
* [Liquid Crystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal)
* [Display() NoDisplay()](https://www.arduino.cc/en/Reference/LiquidCrystal)


Then we [joined the three of them](https://github.com/JuliaElizabethLittle/peeMarksmanship/wiki/Score-,-Highscore-&--LCD)
