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
int start() 
<br/>{
  <br/>lcd.setCursor(0,0);
  <br/>lcd.print("GAME STARTED");
  <br/>lcd.setCursor(0,1);
  <br/>for(int i =0;i<8;i++)
   <br/> {
     <br/>lcd.print(".");
     <br/>delay(100);
     lcd.print(".");
     <br/>delay(100);
   <br/> }
  <br/>delay(500);
  

  <br/>while(minutes<3)
 <br/> {
    <br/>int irstatus=digitalRead(10);
    <br/>lcd.setCursor(0, 1);
    <br/>sprintf(timeline,"%0.2d mins %0.2d secs", minutes, sec);
    lcd.print(timeline);
<br/>delay(1000);
    <br/>sec++;
   <br/> if (sec == 60)
    <br/>{
     <br/> sec = 0;
    <br/> minutes ++;
   <br/> }
    <br/>if(minutes == 3)
    <br/>{
   <br/> stop();  
    <br/>}

   <br/>if (Serial.available() > 0) {
      <br/>data1 = Serial.read();
      <br/>Serial.print(inByte);
      <br/> if(irstatus==HIGH)
       <br/> score=score+1;
       <br/>switch(data1)
      <br/>{ 
        <br/>case '2':  pos=pos+180;        
                  <br/> s1.write(pos);
                   <br/>delay(1000);
                   <br/>pos=pos-180;        
                   <br/>s1.write(pos);
                   <br/>delay(1000);
                   <br/>break;
        <br/>case '3': digitalWrite(8,HIGH);
                  <br/>digitalWrite(9,LOW);
                  <br/>break;
        <br/>case '4': digitalWrite(8,LOW);
                 <br/> digitalWrite(9,HIGH);
                  <br/>break;
        <br/>case '5':digitalWrite(8,HIGH);
                 <br/>digitalWrite(9,HIGH);
                 <br/>break;
       <br/>}
  <br/> }
  <br/>}
<br/>return(score);
<br/>}
## PHOTO
![IMG_20190423_210252943](https://user-images.githubusercontent.com/47086451/56595517-6912ef00-660c-11e9-9e07-4edf2f5acacd.jpg)
![IMG_20190423_210339616](https://user-images.githubusercontent.com/47086451/56595519-69ab8580-660c-11e9-9018-cb0d8a781d6c.jpg)

