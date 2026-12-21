CAD source files- https://github.com/Dhruv2212-star/Matrix-LED-display/tree/main/CAD/src%20files
# Martix LED Display 
**a simple 8x8 LED arranged to display a number/character or whatever you want!**  

# What is it and how to use it?
A supper easy and cheap to make display with 64 LEDs and just a micro controller paired with a LED drivere along with a power chip, that's it! and to use it- write a code in C++ and flash it onto the RP2040.  
2 layered PCB makes it supper cheap and the parts used in it are also very easy to source, the entire build closing within 10-15$  
## Components 
1. Micro conrller: Xiao RP2040
2. LED Driver: MAX7219
3. 64 SMD LED [3535]  
4. Custom PCB 
## Working principle 
**XIAO RP2040 communicates with MAX7219 driver using serial interface and MAX7219 recives display data from our microcontroller and it manages our display  
through it's circuitary, this allows the microcontroller to update the display without directly controling each LED individualy.**  
## Instructions: 
Solder the components carefully as the small components like capacitors or resistors can be damanged from high heat for prolonged time 
## Schematic 

<img width="877" height="544" alt="schematic" src="https://github.com/user-attachments/assets/92467ec2-c7d9-48b8-9b36-48db5423cf30" />

## Traced tracks

<img width="478" height="407" alt="tracing F_cu" src="https://github.com/user-attachments/assets/024492d0-b26b-4528-8250-0a4dfa43722e" />

## Gerber view 

<img width="452" height="396" alt="PCB" src="https://github.com/user-attachments/assets/fae80aba-a09c-490c-86da-a13df4aa74bf" />




