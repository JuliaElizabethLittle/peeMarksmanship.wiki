Our initial shot at creating a FlowDiagram to show the steps the Arduino would have to follow was the onw you can see below:

#**OLD FLOWCHART:**

![Old FlowChart](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/FlowChart1.jpg)

**What is it supposed to mean**

It's meant to show that when the Arduino detects water (is this specific case piss) it checks the three sensors and and if any of them has any activity you add to the score (that had started off at 0) the value it is detecting times 20 if it is detected by the first sensor, by 10 if it's detected by the second sensor and by 5 if it's detected by the third sensor. 
After having added the score, for each sensor it would have to check if the toilet had been flushed (see if the button had been flushed) and then if it hadn't check the sensors again, and if it had add all three scores and pint the result on the LCD screen. 
Finally after a second it would restar at score = 0.


**Why is it _super_ wrong?**

In this particular case we are asking the Arduino to check three sensors at the same time, and that's just not how Arduino works. Arduino follows the code in the loop, one step at a time, so it makes no sense to make a flow diagram with three choices for it can not do three tasks simultaneously. 

***

#**NEW FLOWCHART**

![New FlowChart](https://github.com/JuliaElizabethLittle/peeMarksmanship/blob/master/img/Flowchart.jpg)

**What does it mean?**

