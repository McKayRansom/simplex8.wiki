
# About The Project

Simplex8 is a micro-controller that I designed and built using 14 breadboards and over 50 integrated circuit(IC) chips. This repository contains the Arduino program to load instructions onto the micro-controller, an assembler written in go to turn semi-readable instructions like "ADD 5" into machine code, and a simulator to test programs.

The pong program is currently the most complete example of what the computer can do. (although it can do much more) You should be able to run it on the simulator [here](https://mckayransom.github.io/simplex8/simulator/game/index.html) or by opening the index.html in the WebSimulator -> game folder. (arrows and WASD) (press k to start it running)

## The Hardware
![](https://cloud.githubusercontent.com/assets/15948651/22409002/118b7886-e640-11e6-992f-948a4b16b812.JPG)
### Arduino
![](https://cloud.githubusercontent.com/assets/15948651/22408999/11809b46-e640-11e6-823d-c32ab747a3db.JPG)
The Arduino does none of the actual computation. It just loads machine code into the memory (the large IC visible in the picture). The LED bar graph display on the right shows the current line that is being executed which is the value of the Program Counter (PC). The Program Counter is composed of the four chips to the right of the memory. The big red button tells the arduinio to reprogram the memory. The instruction memory is an electronically eraseable programable read-only memory (EEPROM). This means it is non-volitile (remembers things after the power is turned off). Because of this, the arduino only needs to re-program the memory when you want to load a new program onto the microcontroller.
### Control Logic
![](https://cloud.githubusercontent.com/assets/15948651/22408996/117a9200-e640-11e6-9106-c8d294dba1c4.JPG)
The control logic is where the current instruction (the PC-specified address in the instruction memory) is translated into control signals that makes everything happen. The chips on the far right just below the arduino start the process. They are 2x8-bit decoders. They take the first 4-bits of the instruction and output 16 control signals, one for each possible combination (in binary 4-bits gives you the numbers 0 through 15). These control signals are sent to the 16 LEDs in the middle of the picture for debugging/looking cool. Then they are sent to some of the logic ICs at the bottom of the image or out of the picture to the left to control various gates. 

On the left the 2 MHz clock is visible (the silver boxy thing). The 555 timer is barely visible behind the blue capacitor. The green knob next to the 555 is a potentiometer that controls the speed of the 555 timer. When trying to find problems it is very useful to step through instructions slower than the blazingly fast main clock. Next to the Green and Yellow status LEDs is a set of DIP switches that select the current clock and turn off the 16 instruction LEDs. The big red button resets the PC to line 0 and starts the currently running program over.

### ALU and Registers
![](https://cloud.githubusercontent.com/assets/15948651/22408995/1174c4f6-e640-11e6-9e29-c25409b90e13.JPG)
The registers are the relatively neat section in the bottom-left. Since all registers share a common input and output bus their wiring looks slightly cleaner. This was also the first part that I wired up.

The ALU is the complete mess in the bottom right. There are 8-bit data busses going everywhere and I didn't even try to keep it neat.

The signals are color-coded by bit index
(LSB-Least Significant Bit) 
* 1 - Green (1)
* 2 - Brown (2)
* 3 - Grey  (4)
* 4 - Yellow(8)
* 5 - White (16)
* 6 - Blue  (32)
* 7 - Orange(128)
* 8 - Purple(256)
(MSB-Most Significant Bit)

### IO - Input Output
![](https://cloud.githubusercontent.com/assets/15948651/22408997/117dc77c-e640-11e6-8bbc-b0b5d6917ffa.JPG)
The simplex8 was built with simple games in mind. I wanted to have demos that non computer-geeks would understand. For this purpose it can support a large number of display and input peripherals. 

In the top left you can see the IO interface chips. They give each IO an address so that the programs can easily interface with them just like any other memory address (memory-mapped-IO). 

The 8x8 dot matrix is the primary display method. It is an RGB (Red, Green, Blue) display. By controlling how long each color is on, programs can trick the brain into seeing any color. This is also how the display you are reading this on works. Unless you foolishly decided to print this...

The two 'Controllers' are just mini-breadboards with push-buttons on them. The Simplex8 in its current configuration can support up to 8 buttons but adding support for up to 16 would be a trivial task.

### future plans
In the future I plan to add a 4-digit 7-segment LED display so that scores or other numbers can be displayed. I also plan to add some timer ICs to the IO so that more accurate timing is possible. Current timing just waits for a large number of clock cycles which would make it difficult to... Add sounds! My final TODO item is to hook up a Piezospeaker to the IO so that the Simplex8 can create simple sound effects. This relies on the timing system being added to accurately cycle the speaker to create tones at a specified Hz.

## Pong
![](https://cloud.githubusercontent.com/assets/15948651/22408998/11801dba-e640-11e6-93ca-581098b19ba4.JPG)
The only game that I have programmed for the Simplex8 is Pong. The Blue LEDs are the paddle for the Blue controller, the Green LEDs are the paddles for the green controller and the Red led is the ball. You can play it yourself on the Simulator!
## Simulator
I wrote a simulator in JS using the Rat game engine (see http://wahoo.com/rat/). It is a work in progress because emulating the display has proven to be difficult (trying to display a display on a display is tricky).

Hopefully it's working and you can see it here -> https://mckayransom.github.io/simplex8/simulator/game/index.html

(press 'k' to start and stop the clock, 't' to run just one clock cycle.)

## How it started
![](https://cloud.githubusercontent.com/assets/15948651/22408994/117438d8-e640-11e6-97a7-864270367831.JPG)

This project was started by me (McKay Ransom) when I wanted to design a microprocessor. I did some cool stuff in Minecraft where I made a mini computer that could run the Fibonacci sequence and display in on essentially a 7-segment display. I started work on a cooler more complicated computer but found it very tedious and difficult to use. 

One of the next things that happened was that I used Logisim to make a microprocessor. ![](https://user-images.githubusercontent.com/15948651/50645782-93dc1900-0f31-11e9-866f-9ec6b1881b07.png) That worked really well so I wanted to make it in real life. I found a cool guide on instructables from someone who made a similar 8-bit computer on a breadboard, so I started on that. I bought a ton of parts from Jameco electronics and started wiring them together on a giant breadboard.