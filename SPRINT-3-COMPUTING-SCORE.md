# SUBSYSTEM 3: COMPUTING SCORE UNIT
## VIRTUAL IMPLEMENTATION
![MODEL 3](https://user-images.githubusercontent.com/47086451/57219649-5f2eba00-7016-11e9-8241-2a071991d1f6.jpeg)

##  PROCESS
Once the game starts, the LCD display will indicate that the "Game Started" and then a stopwatch of 3 minutes will be displayed on the screen .When the ball is placed in the desired hole, the ball will pass through a spiral path where a IR sensor is installed .The player has to put maximum balls in the given time .The score i.e. the number of balls passed through the path will be displayed at the end of 3 minutes. If the score is greater than 5 then the player will be awarded an extra time of 3 more minutes. And if the the score is less than 5 then LCD will display "GAME OVER".
## INTERACTION
* Interacts with initiation unit to indicate start of game
* Interacts with processing unit to count the score
## PROGRAM
<br/>void stop()
 {<br/>
 lcd.clear();<br/>
 lcd.setCursor(0,0);<br/>
 lcd.print("GAME OVER");<br/>
 
 delay(500);<br/>
 lcd.setCursor(0,1);<br/>
 sprintf(score1,"score: %0.2d",score);<br/>
 lcd.print(score1);<br/>
 delay(7000);<br/>
 
 if(score>10)<br/>
 {<br/>
    lcd.clear();<br/>
    lcd.setCursor(0,0);<br/>
    lcd.print("CONGRATULATIONS !!");<br/>
    lcd.setCursor(0,1);<br/>
    lcd.print("PLAY AGAIN !!!");<br/>
    delay(500);<br/>
    score=start();<br/>
 }<br/>
 else<br/>
 {<br/>
    lcd.clear();<br/>
    lcd.setCursor(0,0);<br/>
    lcd.print("GAME OVER");<br/>
    delay(500);<br/>
    while(1);<br/>
 }<br/>

## PHOTO
![image2](https://user-images.githubusercontent.com/47058068/57355801-7ee7ee80-718c-11e9-83e3-6cdd98eb044d.jpeg)
