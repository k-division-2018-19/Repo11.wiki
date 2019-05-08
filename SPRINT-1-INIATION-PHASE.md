# SUBSYSTEM 1:INIATION UNIT
## VIRTUAL IMPLEMENTATION
![](https://user-images.githubusercontent.com/47086451/54698722-c91dfd80-4b55-11e9-9aba-156d3b876575.jpeg)

## PROCESS
Initialy we have to put the ball in to the machine by pressing the start button and the ball movement is controlled by a servo motor which rotates in 180 degrees.When ball enters the system the timer starts which is displayed on led.Once the ball fell on the circular plate,we have to fix the ball in a hole by rotating that circular plate.The rotation of circular plate is done by using a DC motor connected to it,through app(we have to press the keys which are present in app to rotate the plate in suitable directions).Then it enters to the processing unit.
## INTERACTION
* Interacts with computing score unit to display score.
## PROGRAM:
void loop()<br/>
{ <br/>
  lcd.clear();<br/>
  lcd.setCursor(0,0);<br/>
  lcd.print("WELCOME");<br/>
  lcd.setCursor(0,1);<br/>
  lcd.print("PRESS START");<br/>
  delay(500);<br/>
  if (Serial.available() > 0) {<br/>
   data1 = Serial.read();<br/>
  Serial.print(data1);<br/>
  delay(1000);<br/>
 
  if(data1=='1')<br/>
  {<br/>
     start();<br/>
  }<br/>
## PHOTO
![image1](https://user-images.githubusercontent.com/47058068/57355762-65df3d80-718c-11e9-8c60-e2d198fb2f01.jpeg)
