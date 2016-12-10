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

Once we had tested that worked correctly we tried the `scroll` for the high score of the day with [this](https://www.arduino.cc/en/Tutorial/LiquidCrystalScroll) example: 

```arduino

// include the library code:
#include <LiquidCrystal.h>

// initialize the library with the numbers of the interface pins
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("hello, world!");
  delay(1000);
}

void loop() {
  // scroll 13 positions (string length) to the left
  // to move it offscreen left:
  for (int positionCounter = 0; positionCounter < 13; positionCounter++) {
    // scroll one position left:
    lcd.scrollDisplayLeft();
    // wait a bit:
    delay(150);
  }

  // scroll 29 positions (string length + display length) to the right
  // to move it offscreen right:
  for (int positionCounter = 0; positionCounter < 29; positionCounter++) {
    // scroll one position right:
    lcd.scrollDisplayRight();
    // wait a bit:
    delay(150);
  }

  // scroll 16 positions (display length + string length) to the left
  // to move it back to center:
  for (int positionCounter = 0; positionCounter < 16; positionCounter++) {
    // scroll one position left:
    lcd.scrollDisplayLeft();
    // wait a bit:
    delay(150);
  }

  // delay at the end of the full loop:
  delay(1000);

}

```
















 
* [Liquid Crystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal)
* [Display() NoDisplay()](https://www.arduino.cc/en/Reference/LiquidCrystal)