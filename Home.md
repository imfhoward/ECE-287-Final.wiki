Welcome to the ECE-287-Final wiki!

Introduction

This project is about creating a calculator that can perform basic arithmetic operations(+ - * /).
Two unsigned 8 bit numbers are taken as inputs with an operator from a keyboard interfaced to our design.
The whole "equation" of calculation with output will be displayed on a 16 * 2 lcd screen on fpga board.

Design

Please refer to "TopLevelDiagram.jpg" for top level design.

Explanation

A. User enters inputs and operations to keyboard.

B. Keyboard.vhd outputs a unique input code for a key pressed and passes it to logic unit and lcd.

C. LCD displays entered num/operation.

D. Logic unit passes the input code to encoder to convert the input code to a corresponding binary number.

E. When encoder passes the resulting binary number to logic unit, the logic unit performs calculations, resulting in a single unsigned 8 bit number (0 to 255 in decimal), which is then passed to decoder unit (threeditistobinary.vhd file).

F. Decoder Unit translates the binary to decimal and gives the output to LCD, which then displays the output.

* LCD and Keyboard are combined into one file, keyboard.vhd.


Contributions
1. Hao Wang: 

A. LCD screen display, and Keyboard (Keyboard.vhd file in total)

    i. Code to get input from the keyboard
    ii.Code to display input/output from the microprocessor on the LCD screen.
2. Tae Won: 

A. Top-Level design
  
     - coding "components" and "port map" on keyboard.vhd

B. Calculation process

     - Code for calculation (Alu.vhd file)
     - Code to convert input from keyboard to a binary number for calculation
     - Code to convert 8-bit output to appropriate 3-digit decimal

Known Issues 
     - Please refer to "issues" section of our github.


Intellectual Property
1. Keyboard.vhd file has its basis on a code from web as included in reference section. Hao combined several codes to 
     generate a file that would get inputs from keyboard and display them on lcd.
2. Ps2CodeTobinaryNumber.vhd - written from scratch by Tae
3. Alu.vhd - written from scratch by Tae
4. Multiplier.vhd - written from scratch by Tae
5. threeDigitsToBinary.vhd - written from scratch by Tae
Conclusion


References
Keyboard.vhd
     - https://eewiki.net/pages/viewpage.action?pageId=28278929
     - http://www.pyroelectro.com/tutorials/fpga_lcd_interface/software.html

