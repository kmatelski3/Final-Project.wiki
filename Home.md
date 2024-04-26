# Mbed Art-Net Controller
**By Keenan Matelski and William Vaught**

**Georgia Institute of Technology ECE 4180 Final Project**

Device video demonstration: 

https://github.com/kmatelski3/Final-Project/assets/129022047/5dce3ddc-79a0-4d1a-89b1-eba7163065f8

YouTube link: https://www.youtube.com/shorts/aGuPGBjGlTg

## Project Inspiration
Traditional LED Lighting Instruments are controlled with DMX serial communication; however, this is limited to 512 bytes of data per serial port. Art-Net is a newer standard that allows for up to ~40,000 DMX Universes (512 bytes) of control via UDP packets over an intranet. Previous Mbed development led to Art-Net to DMX adapters; however, there was no way to send Art-Net data on a network. Additionally, Art-Net control is relatively new compared to DMX so most commercial hardware for lighting control presets only work over a DMX line and cost hundreds of dollars. This led us to develop an Mbed Art-Net Controller with 6 programmable presets with a price point under $100. 

## Parts List
Required Electronics
* Mbed Art-Net Controller PCB: [KiCad Files available for download](https://github.com/kmatelski3/Final-Project/blob/main/MbedArtNetController_KiCad.zip)
* MBED LPC1768: https://www.sparkfun.com/products/9564
* Ethernet Breakout Board: https://www.sparkfun.com/products/13021
* 6x Buttons: https://www.sparkfun.com/products/11967
* 0805 Resistors (330 ohm): https://www.digikey.com/en/products/detail/bourns-inc/CR0805-JW-331ELF/3741034

Components for Case
* Case: [Top housing](https://github.com/kmatelski3/Final-Project/blob/main/4180%20Top%20Piece.stl) & [Bottom housing](https://github.com/kmatelski3/Final-Project/blob/main/4180%20Bottom%20Piece.stl)
* 6x M3 20mm Screws: https://www.homedepot.com/p/Everbilt-M3-0-5x20mm-Stainless-Steel-Pan-Head-Phillips-Drive-Machine-Screw-2-Pieces-863258/323370320

  
## Schematic and Assembly

### Block Diagram
![image](https://github.com/kmatelski3/Final-Project/assets/129022047/dc97f3b9-8e57-4569-8dc5-38f58b5e6e10)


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




## Mbed Source Code

All code used is provided in the repository. To run the C++ code on the MBED, import into and Keil studio project. Be sure to include all of the libraries used.

```c++
/* mbed Microcontroller Library
 * Copyright (c) 2019 ARM Limited
 * SPDX-License-Identifier: Apache-2.0
 */

#include "mbed.h"
#include "rtos.h"
#include "EthernetInterface.h"

// Blinking rate in milliseconds
#define NUM_BUTTONS 6


typedef struct Preset {
    bool sending;
    PwmOut* led;
    char number;
} Preset;

extern "C" void mbed_reset();

EthernetInterface net;
UDPSocket sock;
Endpoint broadcast;
Serial pc(USBTX, USBRX);
DigitalOut green(p28), yellow(p27);
LocalFileSystem local("local");
//file name (Changes number char after art to change file being accessed)
char readFile[16] = {'/', 'l', 'o', 'c', 'a', 'l', '/', 'a', 'r', 't', '0', '.', 't', 'x', 't', 0x00}; 
char outputBuffer[530];
//6 Push buttons for 6 presets
DigitalIn buttons[NUM_BUTTONS] = {DigitalIn(p20), DigitalIn(p19), DigitalIn(p18), DigitalIn(p17), DigitalIn(p16), DigitalIn(p15)};
bool prevState[NUM_BUTTONS] = {true, true, true, true, true, true};
bool currState[NUM_BUTTONS] = {true, true, true, true, true, true};
Mutex FileIO;

Preset createPreset(PwmOut* led, char number) { //initialize preset
    Preset newPreset;
    newPreset.led = led;
    newPreset.sending = false;
    newPreset.number = number;
    return newPreset;
    
}

void handleInput(Preset* preset) {
    preset->sending = !preset->sending;
    *(preset->led) = preset->sending;
    FileIO.lock();
    if (!preset->sending) {
        readFile[10] = '0';
    } else {
        readFile[10] = preset->number;
    }
    FileIO.unlock();
}


//assign LEDs
PwmOut led1(p21), led2(p22), led3(p23), led4(p24), led5(p25), led6(p26);
//create our 6 presets
Preset preset1 = createPreset(&led1, '1');
Preset preset2 = createPreset(&led2, '2');
Preset preset3 = createPreset(&led3, '3');
Preset preset4 = createPreset(&led4, '4');
Preset preset5 = createPreset(&led5, '5');
Preset preset6 = createPreset(&led6, '6');
Preset* presets[6] = {&preset1, &preset2, &preset3, &preset4, &preset5, &preset6};


void fetchButtons() {//fetches Buttons and changes the preset selected based on button pressed
while(1) {
    for (int i = 0; i < NUM_BUTTONS; ++i) {
        prevState[i] = currState[i];
        currState[i] = buttons[i];
        if (currState[i] == 0 && prevState[i] == 1) {
        handleInput(presets[i]);
        for (int j = 0; j < NUM_BUTTONS; ++j) {
            if (j != i) {
                *presets[j]->led = 0.0;
                presets[j]->sending = false;
            }
        }
        Thread::wait(200);
        }
    }
}
}

void sendArtDmx(void const *args) { //reads from file specified by outputFile and sends the proper packets based on preset

  broadcast.set_address("255.255.255.255", 6454);
  FILE* outputFile;
    
    while(1) {
        FileIO.lock();
        outputFile = fopen(readFile, "rb");
        if (outputFile != NULL) {
            while(fread(outputBuffer, sizeof(char), 1, outputFile) == 1) {
                if (outputBuffer[0] == 0x41) {
                    if (fread(outputBuffer + 1, sizeof(char), 529, outputFile) == 529) {
                                        yellow = 1;
                sock.sendTo(broadcast, outputBuffer, sizeof(outputBuffer));
                yellow = 0;
                    }
                }
            }
        }
        fclose(outputFile);
        FileIO.unlock();
        Thread::wait(100);
    }
}

void checkForReset(void const * args) { //simply checks if receiving the string "Reset", and if so soft resets the MBED
    while(1) {
    if (pc.readable()) {
        if (pc.getc() == 'R') {
            if (pc.getc() == 'e') {
                if (pc.getc() == 's') {
                    if (pc.getc() == 'e') {
                        if (pc.getc() == 't') {
                            mbed_reset();
                        }
                    }
                }
            }
        }
    }
    }
}

void PULSE_LEDS(void const* args) { //pulses LEDs on startup
    while(1) {
        for(float i = 0.0f; i <= 1.0f; i += 0.05f) {
            for (int j = 0; j < NUM_BUTTONS; ++j) {
                *presets[j]->led = i;
            }
            Thread::wait(50);
        }
        for(float i = 1.0f; i >= 0.0f; i -= 0.05f) {
            for (int j = 0; j < NUM_BUTTONS; ++j) {
                *presets[j]->led = i;
            }
            Thread::wait(50);
        }
    }
}

int main() {
    Thread temp(PULSE_LEDS, NULL); // Pulses LEDs on startup
    for (int i = 0; i < NUM_BUTTONS; ++i) {
        buttons[i].mode(PullUp); //Set mode to internal pullup for each of the 6 buttons
    }
    net.init("2.0.0.1", "255.255.255.255", "0.0.0.0");
    net.connect();
    sock.init();
    sock.set_broadcasting();
    temp.terminate(); //we have successfully connected so terminate bootup thread
    for (int i = 0; i < NUM_BUTTONS; ++i) {
        *presets[i]->led = 0.0f; 
    }
    green = 1;

    Thread t1(sendArtDmx, NULL); //spin up thread to send the packets to control lighting
    Thread t2(checkForReset, NULL); //spin up thread to check for reset
    //main thread, just fetches buttons to constantly update chosen preset
    while(1) {
    fetchButtons();
    return 1;
}
}
```
The presets are stored in files on the Mbed, each containing UDP packets that are sent over an intranet to control the lighting instrument.

The UDP packets are 530 bytes - 512 bytes of data with an 18 byte packet header. The packet header contains the following information:

```
// char header[530];
// header[0] = 'A';
// header[1] = 'r';
// header[2] = 't';
// header[3] = '-';
// header[4] = 'N';
// header[5] = 'e';
// header[6] = 't';
// header[7] = 0x00;
// header[8] = 0x00;//LSB of OpCode
// header[9] = 0x50;//MSB of OpCode
// header[10] = 0x00;//MSB of Protocol
// header[11] = 0x0E;//LSB of Protocol
// header[12] = 0x00;//Sequencing Disabled
// header[13] = 0x00;//Physical Input Port
// header[14] = 0x00;//LSB of Universe
// header[15] = 0x00;//MSB of Universe
// header[16] = 0x02;//MSB of Channel Count
// header[17] = 0x00;//LSB of Channel Count
```

Example of packet captured in wireshark:

![image](https://github.com/kmatelski3/Final-Project/assets/129022047/113ce19a-7ba1-4536-b528-8e862a36cd5c)


## Windows Application

The windows application is in C# and was made in visual studio. It is comprised of multiple files, which are too long to be shown here. 

The following image is a screenshot of the windows application used to modify the values in the presets and add/delete universes from them:

![image](https://github.com/kmatelski3/Final-Project/assets/129022047/25bf14ab-89ca-4bc0-b0fd-edb742ebcb8b)

There are 32 buttons in a row which correspond to the universes. The user can click on each button to edit and enable/disable each universe at will. 

The Read button is used to load the current preset that is stored on the Mbed and the write button is used to change the preset that is stored on the Mbed. In case the user would like to write the array, or very similar arrays to achieve similar lighting effects to multiple presets, the read and write buttons come in handy, which was a feature that was added during development to smooth out the user experience.

There are two other buttons for the presets, Remove Universe from Presets, and RESET ALL PRESETS, which both do exactly what they say. There is also the ability to change the Mbed Drive letter so that the files can be written and read from in order to achieve proper functionality, as well as the Mbed COM port for serial communication.

The application allows you to choose any of the 6 presets to edit, which are mapped to the 6 buttons on the device as follows:

<img src="https://github.com/kmatelski3/Final-Project/assets/129022047/606efc72-2c61-4dd0-95f0-8696690d6296" width="350">


The source code for the windows application can be found [here](https://github.com/kmatelski3/Final-Project/tree/main/ArtNet%20EXE/ArtNet). 