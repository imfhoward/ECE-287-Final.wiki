Welcome to the ECE-287-Final wiki!

Introduction

This project indicates to create a calculator that can process basic calculation (+ - * /).
Two unsigned 8 bit numbers will be taken as input with an operator from a keyboard interfaced to our design.
The whole "equation" of calculation with output will be displayed on a lcd screen on fpga board.

Design - Top level block diagram
See in the code section

Contributions
Hao Wang: 

LCD screen display, and Keyboard (Keyboard.vhd file in total).
    - Code to get input from the keyboard
    - Code to display output from the microprocessor on the LCD screen.
Won Tae: 
Top-Level design  
     - coding components and port map on keyboard.vhd
Calculation process
     - Code for calculation (Alu.vhd file)
     - Code to convert input from keyboard to a binary number for calculation
     - Code to convert 8-bit output to appropriate 3-digit decimal

Known Issues 
     - In another section of report


Intellectual Property
     - Keyboard.vhd file has its basis on a code from web as included in reference section. Hao combined several codes to 
     generate a file that would get inputs from keyboard and display them on lcd.

     - Ps2CodeTobinaryNumber.vhd - written from scratch by Tae
     - Alu.vhd - written from scratch by Tae
     - Multiplier.vhd - written from scratch by Tae
     - threeDigitsToBinary.vhd - written from scratch by Tae
Conclusion


References
Keyboard.vhd
     - https://eewiki.net/pages/viewpage.action?pageId=28278929
     - http://www.pyroelectro.com/tutorials/fpga_lcd_interface/software.html

