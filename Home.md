# Mbed ArtNet Controller
**By Keenan Matelski and William Vaught**

**Georgia Institute of Technology ECE 4180 Final Project**

Device video demonstration: 

https://github.com/kmatelski3/Final-Project/assets/129022047/5dce3ddc-79a0-4d1a-89b1-eba7163065f8

YouTube link: https://www.youtube.com/shorts/aGuPGBjGlTg

## Project Inspiration
Traditional LED Lighting Instruments are controlled with DMX serial communication; however, this is limited to 512 bytes of data per serial port. Art-Net is a newer standard that allows for up to ~40,000 DMX Universes (512 bytes) of control via UDP packets over an intranet. Previous Mbed development led to Art-Net to DMX adapters; however, there was no way to send Art-Net data on a network. Additionally, Art-Net control is relatively new compared to DMX so most commercial hardware for lighting control presets only work over a DMX line and cost hundreds of dollars. This led us to develop an Mbed Art-Net Controller with 6 programmable presets with a price point under $100. 

## Parts List
Required Electronics
* Mbed ArtNet Controller PCB: [KiCad Files available for download](https://github.com/kmatelski3/Final-Project/blob/main/MbedArtNetController_KiCad.zip)
* MBED LPC1768: https://www.sparkfun.com/products/9564
* Ethernet Breakout Board: https://www.sparkfun.com/products/13021
* 6x Buttons: https://www.sparkfun.com/products/11967
* 0805 Resistors (330 ohm): https://www.digikey.com/en/products/detail/bourns-inc/CR0805-JW-331ELF/3741034

Components for Case
* Case: [Top housing](https://github.com/kmatelski3/Final-Project/blob/main/4180%20Top%20Piece.stl) & [Bottom housing](https://github.com/kmatelski3/Final-Project/blob/main/4180%20Bottom%20Piece.stl)
* 6x M3 20mm Screws: https://www.homedepot.com/p/Everbilt-M3-0-5x20mm-Stainless-Steel-Pan-Head-Phillips-Drive-Machine-Screw-2-Pieces-863258/323370320

  
## Schematic and Assembly

### Schematic

![image](https://github.com/kmatelski3/Final-Project/assets/129022047/b7a599ae-05fa-40fd-b711-e83c672556ac)

### Final PCB Design

<img src="https://github.com/kmatelski3/Final-Project/assets/129022047/67a28df4-05f5-40d9-bd91-c8bffa7a9afb" width="500">

PCB Requires 8x 330 Ohm resistors - the placements for the resistors are marked on the PCB by R1-R8. These resistors connect to the LEDs on each of the 6 buttons and the 2 status LEDs on the ethernet port. The ethernet breakout board is situated at the bottom of the board, and is held in place by two screws. The MBED goes at the top of the board, with the USB connection facing outwards.

Bottom Housing          |  Top Housing
:-------------------------:|:-------------------------:
![](https://github.com/kmatelski3/Final-Project/assets/129022047/f2970b4a-d383-4161-84f8-edebd8c30808) |  ![](https://github.com/kmatelski3/Final-Project/assets/129022047/94e5cd86-0291-45dd-a649-f1b03590ba72)

Bottom Housing: 
* Indent for PCB to rest in. 
* 4 Screw holes, which line up with holes in the PCB. 

Top Housing:
* Hole at the back for MBED Mini-B USB connection. 
* Hole in the front for ethernet connection. 
* 6x Button holes for each metal pushbutton.

### Fully Assembled Controller

<img src="https://github.com/kmatelski3/Final-Project/assets/129022047/5437334d-cc0a-4f8a-9fad-f76b414a4474)" width="500">



## Source Code

All code used is provided in the repository. To run the C++ code on the MBED, import into and Keil studio project. Be sure to include all of the libraries used.

### Mbed Interfacing

'''
https://github.com/kmatelski3/Final-Project/blob/35eb54f132bb556ebe5adaed5d4d16638a08f199/ArtNet%20MBed.cpp#L1-L169
'''

### Windows Application
