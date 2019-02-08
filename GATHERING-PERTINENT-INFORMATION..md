##  INTRODUCTION
A ROBOTIC GAMING MACHINE is a entertainment machine typically installed in public businesses such as restaurants, bars and amusement arcades. Most game machines are video games, pinball machines, electro-mechanical games, redemption games or merchandisers. The first popular gaming machine included early amusement-park midway games such as shooting galleries, ball-toss games, and the earliest coin-operated machines, such as those that claimed to tell a person's fortune or that played mechanical music. 

Virtually all modern gaming machines make extensive use of solid state electronics, integrated circuits  and Cathode Ray Tube screens. In the past, coin-operated arcade video games generally used custom per-game hardware often with multiple CPUs, highly specialized sound and graphics chips, and the latest in expensive computer graphics display technology. This allowed arcade system boards to produce more complex graphics and sound than what was then possible on video game consoles or personal computers, which is no longer the case in the 2010s.
### Benefits of robotic gaming machine
* recreation for public.
* enjoyment for children.


## Sources of information are
1. Rock paper Scissor DIY
From this video we learnt that easily available materials especially waste materials can be used for various purpose
.Since '**La Mamka Creative Club**' used cardboard and white paper for their activity as well as our day to day games can be played by different innovative ways with the help of Engineering .

 https://youtu.be/vubTGCcW4D8 



2. https://youtu.be/8kGl2Yd-clI

3. 
  https://youtu.be/vXuttFxP_to

4. 
  https://randomnerdtutorials.com/19-awesome-robots-you-can-build-with-an-arduino/

5. https://create.arduino.cc/projecthub/projects/tags/games

6. https://www.hackster.io/gnat-fever/discopong-430752



## Existing solutions
### 1. Arduino Controlled LED Multi-Player Game on "Shield"


![](https://hackster.imgix.net/uploads/cover_image/file/111515/DSCN0391.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)

The green PCB on top of the Arduino was designed with EasyEda. Once the PCB arrives we should solder all the components on with a soldering iron and solder. It should then be able to slot onto an Arduino just like a shield.
Once we have built the whole board and put it onto the Arduino, we can download the code from below, or just copy and paste it into Arduino IDE. Upload the code onto the Arduino via a USB cable. Now that the code is saved, the usb cable can be swapped for a 2.1 mm DC power cable as the program is already saved onto the Arduino flash memory, though powering the Arduino with the USB cable is also fine.

How to play

When the program first starts the lights will be flashing back and forth very slowly, keep in mind that the green LEDs might be very dim. Right now the game is in the main menu state. 
This is a two-player game, each player controls a button in line with the LEDs. The third button is for restarting the game. The aim of the game is to stop the lights when the opposite green LED from your button turns on, this is done by pressing your button. Reference Jabrils' Video if unclear. If you don't press the button at exactly the right time, the red LED that was on when you pressed the button will stay on for 500 ms.It is impossible to score an "own goal". The first to 5 points will win, when this happens, that player's LED will keep flashing, to restart the game, press the button labeled RESTART, or press the Arduino reset button. This will take the game back to the main menu state.




### 2. Memory Game



![](https://hackster.imgix.net/uploads/attachments/310221/111_XooVmgFs7J.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)

How it Works
This project uses an Arduino Mega control unit, Arduino 3x4 keypad, battery mini display and 7 segment display.
The numbers are random appear on the display and the player must enter a specific combination of numbers. When a player enters a good set of numbers on the battery display is increased one level.
 ![](https://hackster.imgix.net/uploads/attachments/731837/blob_MEHLI334b1.blob?auto=compress%2Cformat&w=900&h=675&fit=min)
How the Arduino Mega connects to the keypad. Connect the first pin on the left side to pin 8 on the Arduino. Pins from 8 pins to 2 pins on the Arduino Mega control unit.
 
The Display contains 7 segment display is connected to pins 35,37,39,41,47,49,53. See the schematics.
 


 ## 3. Wooden Chess Board with Piece Recognition
This site describes a fully working chess computer that recognises piece positions using reed switches and signals its move using a LED on each square. https://www.youtube.com/watch?v=f4WUa8H0cPo,It runs from an Arduino which controls the board, connected to a Raspberry PI which runs the chess engine Stockfish and a chess rules library called Chessboard. It is completely self contained, just plug it in, press the green button and you are playing.![](https://hackster.imgix.net/uploads/cover_image/file/107575/Chess%20Computer.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)

|SL. No | COMPONANTS USED | MECHANISMS	| LINKS |
|-------|-----------------|-------------|-------|
| a|Electrical   | ||
|1.|Raspberry Pi Model B+ Board -  RASPBERRY-MODB+-512|runs the chess engine Stockfish and a chess rules library called Chessboard. |https://cpc.farnell.com/raspberry-pi/raspberry-modb-512/raspberry-pi-board-model-b-512mb/dp/SC13456?CMP=EU-Avnet-PLP-cross-sell|
|2.|Arduino Uno Rev 3|controlls board|https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/520x330/604a3538c15e081937dbfbd20aa60aad/a/0/a000066_featured_4.jpg|



## Working principle

This automatic robotic game machine is not designed using complicated components. This machine is simple and portable. The machine is designed using few steels, conveyor shaft, spray gun and a controller unit to control the entire operation of the machine. These machines are compact because of high speed and pressure capabilities. They also have a very small weight to power output ratio and predictable performance i.e. losses are minimum due to less number of moving parts and so gives expected performance. 
The construction of the robotic gaming machine consists of three main parts. They are
* Ardunio: The Arduino Uno board is a microcontroller based on the ATmega328. It has 14 digital input/output pins in which 6 can be used as PWM outputs, a 16 MHz ceramic resonator, an ICSP header, a USB connection, 6 analog inputs, a power jack, and a reset button. This contains all the required support needed for a microcontroller.
Arduino board designs use a variety of microprocessors and controllers. The boards are equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards or breadboards (shields) and other circuits. The boards feature serial communications interfaces, including Universal Serial Bus (USB) on some models, which are also used for loading programs from personal computers. The microcontrollers are typically programmed using a dialect of features from the programming languages C and C++. In addition to using traditional compiler toolchains, the Arduino project provides an integrated development environment (IDE) based on the Processing language project.

* Solar cell: When light reaches the p-n junction, the light photons can quickly enter in the junction, through the very thin p-type layer. The light energy, in the form of photons, supplies sufficient energy to the junction to create some electron-hole pairs.


* Battery: A battery is a device, which consists of various voltaic cells. Each voltaic cell consists of two half cells connected in series by a conductive electrolyte holding anions and cations. One half-cell includes electrolyte and the electrode to which anions move, i.e. the anode or negative electrode; the other half-cell includes electrolyte and the electrode to which cations move, i.e. the cathode or positive electrode.



## Cost Estimation for the machine
Looking at the market quality, efficiency, built quality and user friendliness of the product the machine would cost around 2000 to 5000 Rupees.















