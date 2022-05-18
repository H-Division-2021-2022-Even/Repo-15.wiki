NEED STATEMENT:
In schools and colleges there is a need for educational machine which teaches maths.

INTRODUCTION:
General description:As maths is becoming difficult for students,so there is a need for educational machines which teaches maths efficiently and effectively for students.This model should abe able to teach concepts such as calculus,trigonometry,geometry,algebra and arithmetic in a productive way where students should feel fun while learning maths.

At the end of this we can know how to use 16*2 LCD and keypad using arduino

IMPORTANCE OF EDUCATIONAL MACHINE:
It creates next generation of programs that empower students on their learning journey.
It explores the learning solutions and supports students.
It guarantee a smooth,relevant and engaging learning experience.



|Sl.no|Project Name|Electrical Component|Mechanical Component|Mechanism or Working principle|Links|
|---|---|---|---|---|---|
|1|Arduino Calculator|Arduino UNO,LCD Display,Battery,Breadboard,Jumper Wire,Resistor,Rotary Potentiometer|4*4 Keypad|As mentioned in the circuit design, the rows of the keypad are connected to pins 13 – 10 of Arduino and columns of keypad are connected to pins 9 – 6 of Arduino.All the row pins are pulled high and all the column pins are pulled low. From now onwards, the Arduino waits for the column pin to become HIGH, which happens if a key is pressed.Consider, if a key is pressed, the switch closes the connection between the corresponding row and column. Due to the flow of current from high to low potential, the column will become high.This change in potential at the column, makes the Arduino to understand that the key corresponding to the particular column is pressed.Now it’s time to find the row. Instead of giving HIGH signal to all the rows at once, Arduino will enable HIGH to one row at a time and check whether there is a HIGH signal detected on the column. If there is no HIGH signal detected on the corresponding column, Arduino will scan for the next row.This process will repeat until there is a HIGH signal detected on the corresponding column. Once if the HIGH signal is detected on the corresponding column, thus the row is identified.From the outside, this key detection process seems to be taking long time but really the time taken to complete all the above mentioned process will be in micro seconds. But the average time a human takes for pushing a button is in milli seconds. That’s why, the key detection process will start when the key is pressed and completes before the key is released.|https://create.arduino.cc/projecthub/123samridhgarg/arduino-calculator-bb57c7?ref=similar&ref_id=375597&offset=0|

![](https://hackster.imgix.net/uploads/attachments/1027958/_F9eesY26in.blob?auto=compress%2Cformat&w=900&h=675&fit=min)