# SUBSYSTEM 2: PROCESSING UNIT
## VIRTUAL IMPLEMENTATION
![MODEL 2 (2)](https://user-images.githubusercontent.com/47086451/56592660-c016c500-6608-11e9-84c2-658e418f3c69.jpeg)
![MODEL 2](https://user-images.githubusercontent.com/47086451/56592664-c311b580-6608-11e9-85ac-1d793df9d74c.jpeg)

## FABRICATION

Sprint 2 included fabrication of the disk containing obstacles. The disk was designed as per requirement in CAD.Then through lazer cutting disk and hole required was formed. Obstacles were made by foam sheet. The disk was then placed on a foam card board of 5 mm thickness which acts as the main body of the subsystem.
Motor is fixed to the board and the disk of 10 RPM DC motor. It rotates clock and anti-clock wise through app control.The ball has to pass through all the obstacles and should be put into the hole.

## INTERACTION
* For the input of the ball,it interacts with the initiation unit.
* When the ball is put inside the hole, it interacts with score computing unit.

## PROGRAM
Rotation of DC motor clock and anti-clock wise.<br/>
else if(data=='3')//clockwise<br/>
        {<br/>
        digitalWrite(8,HIGH);<br/>
        digitalWrite(9,LOW);<br/>
        delay(100);<br/>
        digitalWrite(8,LOW);<br/>
        digitalWrite(9,LOW);<br/>
        }<br/>
        else if(data=='4')//anticlockwise<br/>
        {<br/>
        digitalWrite(8,LOW);<br/>
        digitalWrite(9,HIGH);<br/>
        delay(100);<br/>
        digitalWrite(8,LOW);<br/>
        digitalWrite(9,LOW);<br/>
        }<br/>
   

## PHOTO
![IMG_20190423_210252943](https://user-images.githubusercontent.com/47086451/56595517-6912ef00-660c-11e9-9e07-4edf2f5acacd.jpg)
![IMG_20190423_210339616](https://user-images.githubusercontent.com/47086451/56595519-69ab8580-660c-11e9-9018-cb0d8a781d6c.jpg)

