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

### Mbed Control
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

### Windows Application

```c#
using Microsoft.VisualBasic;
using System;
using System.DirectoryServices;
using System.Linq.Expressions;
using System.Reflection;
using System.Reflection.Emit;
using System.Text;
using System.Windows.Forms;
using System.Windows.Forms.VisualStyles;
using System.IO.Ports;

namespace ArtNet
{
    public partial class Form1 : Form
    {
        private Button[] uniButtonArray = new Button[32];
        private Button[] presetButtonArray = new Button[6];
        private int prevUni = 0;
        private int prevPreset = 0;
        NumericUpDown[] addressArray;
        private int activeUniverse = 1;
        private int activePreset = 1;
        private bool universeinPresets = false;
        private int[] validUni;
        private String mbedDrive = "E";
        private SerialPort serialPort;
        private String comPort = "COM4";
        public Form1()
        {
            InitializeComponent();
            const int numControls = 512;
            addressArray = new NumericUpDown[numControls];
            System.Windows.Forms.Label[] labelArray = new System.Windows.Forms.Label[numControls];

            int startX = 0;
            int startY = 100;
            int labelWidth = 50;
            int controlWidth = 60;
            int spacing = 2;
            int verticalGap = 30;

            for (int i = 0; i < 6; ++i)
            {
                presetButtonArray[i] = new Button();
                presetButtonArray[i].Width = 42;
                presetButtonArray[i].Height = 30;
                presetButtonArray[i].Text = "" + (i + 1);
                presetButtonArray[i].BackColor = Color.Red;
                presetButtonArray[i].Location = new Point(242 + (i * 55), 14);
                presetButtonArray[i].Click += presetButton_Click;
                Controls.Add(presetButtonArray[i]);
            }
            presetButtonArray[activePreset - 1].BackColor = Color.LawnGreen;

            for (int i = 0; i < uniButtonArray.Length; i++)
            {
                uniButtonArray[i] = new Button();
                uniButtonArray[i].Width = 42;
                uniButtonArray[i].Height = 30;
                uniButtonArray[i].Text = "" + (i + 1);
                uniButtonArray[i].BackColor = Color.Gray;
                uniButtonArray[i].Location = new Point(20 + (i * 55), 50);
                uniButtonArray[i].Click += uniButton_Click;
                Controls.Add(uniButtonArray[i]);
            }

            for (int i = 0; i < numControls; i++)
            {
                labelArray[i] = new System.Windows.Forms.Label();
                labelArray[i].Text = "" + (i + 1);
                labelArray[i].Location = new Point(startX + (i / 32) * (labelWidth + controlWidth + spacing), startY + (i % 32) * verticalGap);
                labelArray[i].Width = labelWidth;
                labelArray[i].TextAlign = System.Drawing.ContentAlignment.MiddleRight;


                addressArray[i] = new NumericUpDown();
                addressArray[i].Minimum = 0;
                addressArray[i].Maximum = 255; // You can change the maximum value as needed
                addressArray[i].Width = controlWidth;
                addressArray[i].Location = new Point(startX + labelWidth + spacing + (i / 32) * (labelWidth + controlWidth + spacing), startY + (i % 32) * verticalGap);
                addressArray[i].Hexadecimal = true;
                Controls.Add(labelArray[i]);
                Controls.Add(addressArray[i]);


            }

            FileStream fs = new FileStream(mbedDrive + ":\\art0.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
            BinaryReader sr = new BinaryReader(fs);
            byte[] buffer = new byte[530];
            while (true)
            {
                if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                {
                    int tempUniverse = ((int)buffer[15] << 8) | (int)buffer[14];
                    if (validUni == null)
                    {
                        validUni = new int[1] { tempUniverse };
                        uniButtonArray[tempUniverse - 1].BackColor = Color.LawnGreen;
                        activeUniverse = tempUniverse;
                        prevUni = activeUniverse - 1;
                    }
                    else
                    {
                        Array.Resize(ref validUni, validUni.Length + 1);
                        validUni[validUni.Length - 1] = tempUniverse;
                        uniButtonArray[tempUniverse - 1].BackColor = Color.Red;
                    }
                }
                else
                {
                    break;
                }
            }
            if (validUni == null)
            {
                universeinPresets = false;
                button3.Text = "Add Universe to Presets";
                uniButtonArray[0].BackColor = Color.LawnGreen;
            }
            sr.Close();
        }

        private void presetButton_Click(object sender, EventArgs e)
        {
            if ((prevPreset + 1) != Int32.Parse((sender as Button).Text))
            {
                activePreset = Int32.Parse((sender as Button).Text);
                (sender as Button).BackColor = Color.LawnGreen;
                presetButtonArray[prevPreset].BackColor = Color.Red;
                for (int i = 0; i < 6; ++i)
                {
                    if ((sender as Button).Text == presetButtonArray[i].Text)
                    {
                        prevPreset = i;
                        break;
                    }
                }

            }
        }
        private void uniButton_Click(object sender, EventArgs e)
        {
            if ((prevUni + 1) != Int32.Parse((sender as Button).Text))
            {
                activeUniverse = Int32.Parse((sender as Button).Text);
                (sender as Button).BackColor = Color.LawnGreen;
                if (validUni != null && validUni.Contains(prevUni + 1))
                {
                    uniButtonArray[prevUni].BackColor = Color.Red;
                }
                else
                {
                    uniButtonArray[prevUni].BackColor = Color.Gray;
                }
                for (int i = 0; i < 32; ++i)
                {
                    if ((sender as Button).Text == uniButtonArray[i].Text)
                    {
                        prevUni = i;
                        break;
                    }
                }

            }
            if (validUni != null && validUni.Contains(activeUniverse))
            {
                universeinPresets = true;
                button3.Text = "Remove Universe from Presets";
            }
            else
            {
                universeinPresets = false;
                button3.Text = "Add Universe to Presets";
            }
        }

        private void button1_Click(object sender, EventArgs e)
        {
            if (validUni != null && validUni.Contains(activeUniverse))
            {
                button3.BackColor = Color.White;
                FileStream temp = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                FileStream fs = new FileStream(mbedDrive + ":\\art" + activePreset + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                temp.SetLength(0);
                BinaryWriter sw = new BinaryWriter(temp);
                BinaryReader sr = new BinaryReader(fs);
                byte[] buffer = new byte[530];
                while (true)
                {
                    if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                    {
                        int tempUniverse = ((int)buffer[15] << 8) | (int)buffer[14];
                        if (tempUniverse == activeUniverse)
                        {
                            for (int i = 0; i < 512; ++i)
                            {
                                buffer[i + 18] = (byte)(Convert.ToInt32(Math.Round(addressArray[i].Value, 0)));
                            }
                        }
                        sw.Write(buffer, 0, buffer.Length);
                    }
                    else
                    {
                        break;
                    }
                }
                sw.Flush();
                sw.Close();
                sr.Close();

                temp = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                fs = new FileStream(mbedDrive + ":\\art" + activePreset + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                fs.SetLength(0);
                sw = new BinaryWriter(fs);
                sr = new BinaryReader(temp);

                while (true)
                {
                    if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                    {
                        sw.Write(buffer, 0, buffer.Length);
                    }
                    else
                    {
                        break;
                    }
                }

                sw.Flush();
                sw.Close();
                sr.Close();
            } else
            {
                button3.BackColor = Color.HotPink;
            }

            }

            private void button2_Click(object sender, EventArgs e)
        {
            FileStream fs = new FileStream(mbedDrive + ":\\art" + (activePreset) + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
            BinaryReader sr = new BinaryReader(fs);
            byte[] buffer = new byte[530];
            bool inFile = false;
            while (true)
            {
                if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                {
                    int tempUniverse = ((int)buffer[15] << 8) | (int)buffer[14];
                    if (tempUniverse == activeUniverse)
                    {
                        inFile = true;
                        for (int i = 18; i < 530; ++i)
                        {
                            addressArray[i - 18].Value = ((int)buffer[i]) & 0xFF;
                        }
                    }
                }
                else
                {
                    break;
                }
            }
            if (!inFile)
            {
                for (int i = 0; i < 512; ++i)
                {
                    addressArray[i].Value = 0;
                }
            }
            sr.Close();
        }

        private void button3_Click(object sender, EventArgs e)
        {
            button3.BackColor = Color.White;
            if (!universeinPresets)
            {
                for (int i = 0; i <= 6; ++i)
                {
                    FileStream temp = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    FileStream fs = new FileStream(mbedDrive + ":\\art" + i + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    temp.SetLength(0);
                    BinaryWriter sw = new BinaryWriter(temp);
                    BinaryReader sr = new BinaryReader(fs);
                    byte[] buffer = new byte[530];
                    bool inFile = false;
                    while (true)
                    {
                        if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                        {
                            sw.Write(buffer, 0, buffer.Length);
                        }
                        else
                        {
                            break;
                        }
                    }
                    byte[] artNet = [(byte)0x41, (byte)0x72, (byte)0x74, (byte)0x2d, (byte)0x4e, (byte)0x65, (byte)0x74, (byte)0x00, (byte)0x00, (byte)0x50, (byte)0x00, (byte)0x0e, (byte)0x00, (byte)0x00, (byte)0x05, (byte)0x00, (byte)0x02, (byte)0x00];
                    artNet[15] = (byte)((activeUniverse >> 8) & 0xFF);
                    artNet[14] = (byte)(activeUniverse & 0xFF);
                    sw.Write(artNet, 0, artNet.Length);
                    for (int j = 0; j < 512; ++j)
                    {
                        sw.Write((byte)addressArray[j].Value);
                    }
                    sw.Flush();
                    sw.Close();
                    sr.Close();

                    temp = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    fs = new FileStream(mbedDrive + ":\\art" + i + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    fs.SetLength(0);
                    sw = new BinaryWriter(fs);
                    sr = new BinaryReader(temp);

                    while (true)
                    {
                        if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                        {
                            sw.Write(buffer, 0, buffer.Length);
                        }
                        else
                        {
                            break;
                        }
                    }

                    sw.Flush();
                    sw.Close();
                    sr.Close();
                }
            }
            else
            {
                for (int i = 0; i <= 6; ++i)
                {
                    FileStream temp = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    FileStream fs = new FileStream(mbedDrive + ":\\art" + i + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    temp.SetLength(0);
                    BinaryWriter sw = new BinaryWriter(temp);
                    BinaryReader sr = new BinaryReader(fs);
                    byte[] buffer = new byte[530];
                    while (true)
                    {
                        if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                        {
                            int tempUniverse = ((int)buffer[15] << 8) | (int)buffer[14];
                            if (tempUniverse != activeUniverse)
                            {
                                sw.Write(buffer, 0, buffer.Length);
                            }
                        }
                        else
                        {
                            break;
                        }
                    }
                    sw.Flush();
                    sw.Close();
                    sr.Close();
                    fs = new FileStream("temp.txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    temp = new FileStream(mbedDrive + ":\\art" + i + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                    temp.SetLength(0);
                    sw = new BinaryWriter(temp);
                    sr = new BinaryReader(fs);
                    while (true)
                    {
                        if (sr.Read(buffer, 0, buffer.Length) == 530 && buffer[0] == 0x41)
                        {
                            sw.Write(buffer, 0, buffer.Length);
                        }
                        else
                        {
                            break;
                        }
                    }
                    sw.Flush();
                    sw.Close();
                    sr.Close();
                }
            }
            universeinPresets = !universeinPresets;
            if (universeinPresets)
            {
                universeinPresets = true;
                button3.Text = "Remove Universe from Presets";
                if (validUni != null)
                {
                    Array.Resize(ref validUni, validUni.Length + 1);
                    validUni[validUni.Length - 1] = activeUniverse;
                }
                else
                {
                    validUni = new int[1] { activeUniverse };
                }

            }
            else
            {
                for (int i = 0; i < validUni.Length; ++i)
                {
                    bool replace = false;
                    if (validUni != null && validUni[i] == activeUniverse)
                    {
                        replace = true;
                    }
                    if (replace)
                    {
                        if (validUni != null && i == (validUni.Length - 1))
                        {
                            Array.Resize(ref validUni, validUni.Length - 1);
                            break;
                        }
                        else
                        {
                            validUni[i] = validUni[i + 1];
                        }
                    }
                }
                universeinPresets = false;
                button3.Text = "Add Universe to Presets";
            }
        }

        private void button4_Click(object sender, EventArgs e)
        {
            for (int i = 0; i <= 6; ++i)
            {
                FileStream fs = new FileStream(mbedDrive + ":\\art" + i + ".txt", FileMode.OpenOrCreate, FileAccess.ReadWrite);
                fs.SetLength(0);
                fs.Close();
            }
            validUni = null;
            for (int i = 0; i < uniButtonArray.Length; ++i)
            {
                if (uniButtonArray[i].BackColor == Color.Red)
                {
                    uniButtonArray[i].BackColor = Color.Gray;
                }
            }
            button3.Text = "Add Universe to Preset";
            universeinPresets = false;
        }

        private void textBox1_TextChanged(object sender, EventArgs e)
        {
            if ((sender as TextBox).Text.Length > 1)
            {
                mbedDrive = (sender as TextBox).Text;
            }
        }

        private void textBox2_TextChanged(object sender, EventArgs e)
        {
            comPort = (sender as TextBox).Text;
        }

        private void button5_Click(object sender, EventArgs e)
        {
            serialPort = new SerialPort(comPort);
            serialPort.BaudRate = 9600;
            serialPort.Open();
            serialPort.Write("Reset");
            serialPort.Close();


        }
    }
}
```


