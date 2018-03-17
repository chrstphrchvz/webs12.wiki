### Assembly file
A plaintext file for containing source code for an assembly program. These files usually have the extension `.asm`.

### AsmIDE
AsmIDE is an existing IDE for S12 microcontroller assembly programming. Its UI consists of four main parts:

1. a plaintext editor with [[syntax coloring|glossary#syntax coloring]],  
1. a viewer for the assembly [[listing file|glossary#list file]] (also with syntax coloring),
1. a viewer for the assembler's output/error messages, and  
1. a [[serial monitor|glossary#serial monitor]] for interacting with the microcontroller.

AsmIDE can load programs directly onto the microcontroller. For assembling programs, it is bundled with the Motorola `as12` assembler. AsmIDE runs natively on Windows, but can also be run on Linux or macOS using Wine. AsmIDE is open source, and was written using Delphi. AsmIDE is no longer maintained; Eric Engler, the author of AsmIDE, passed away in 2008.

### codebender

[codebender.cc](http://codebender.cc/) was a free-of-charge online IDE for the Arduino microcontroller boards, and functioned as an alternative to the official desktop IDE for Arduino. Unfortunately, codebender's free service faced economical issues, and its shutdown was announced October 2016.

Much of the infrastructure of codebender was open source, and for this project, the `compilerflasher` serial monitor was considered for reuse in this project. However, other projects such as `blockly-@rduino` have had limited success reusing `compilerflasher`, and it is not apparent that `compilerflasher` is intended for reuse, as its Javascript code currently checks that it is run only from `codebender.cc` websites, and there is no explicit source code or licensing information available, as well as limited public documentation. Although codebender plans to continue as a paid service, correspondence with them indicated they do not currently have the resources to support reuse of the `compilerflasher` component. 

### D-Bug12
D-Bug12 is an on-chip debugger monitor used for uploading, controlling, and debugging programs on an S12 microcontroller using a command-line interface. The [[Dragon12|glossary#Dragon12]] boards can be purchased with the D-Bug12 monitor programmed into the microcontroller. A reference guide, `DB12RG4.pdf`, is available online.

### Dragon12
Dragon12 is a series of development/trainer boards by [EVBPlus.com](http://www.evbplus.com) that combine an S12 microcontroller with various hardware already connected. These are the boards that have been used in the undergraduate microprocessors course at St. Mary's University for several years. Current models are the Dragon12-Plus2 and Dragon12-Light, which provide an MC9S12 microcontroller with a hardware such as a breadboard, 16x2 LCD, LEDs, pushbuttons, sensors, etc., and use a USB-to-serial converter, since most modern computers do not have serial ports.

### Header file
A header or include file usually contains definitions of constants, usually with the filename extension `.h`. For S12 assembly programming, the `Reg9s12.h` header file is often used to have symbols that correspond to the addresses for registers of the hardware subsystems, interrupt vectors, etc. Using a header file adds convenience for the programmer, so that the definitions do not have to be copied manually into each program they write. Header files can be included at the beginning of an assembly program:
```
#include Reg9s12.h

    ORG $1000
    CLRB
    …
``` 
When the assembler is run, the contents of the included file are effectively inserted at the position of the `#include` statement, without changing the user's program. Since the definitions of symbols in a header file are needed before they are referenced by statements in a program, the `#include` statement must appear before those program statements, so it is often put at the top of the program.

### HSW12
HSW12 is an existing IDE for S12 microcontroller assembly programming. Its UI consists of a viewer for the [[list file|glossary#list file]], a serial monitor with support for macros, and debugging features that integrate with the [[D-Bug12|glossary#D-Bug12]] debugger monitor, such as a program counter follower and dedicated GUIs for sending D-Bug12 commands and inspecting registers, memory variables, and breakpoints. Unlike AsmIDE, it does not include a plaintext editor for composing assembly programs; instead, it can integrate with the user's choice of command-line or GUI plaintext editor, such as `vim`, `nano`, or `gedit`. HSW12 comes with its own assembler, `hsw12asm`, which was written as a more robust alternative to Motorola's `as12`. HSW12 is written in Perl 5 and Perl/Tk, and can run on Linux, macOS, and Windows, once the appropriate environment is installed (e.g. Perl 5, Perl/Tk, XQuartz on macOS). It was created circa 2001 and has been maintained by Dirk Heisswolf, an engineer at NXP, though in recent years only light maintenance has been done. The author of this project (Christopher Chavez) has made minor contributions to HSW12. This project reuses the hsw12asm module for assembling files on a server with Perl 5 rather than on a user's computer.

### List file
The list file, or assembly listing file, is a file that shows the bytecode at a specified address for each line of an assembly program.

Example assembly file contents:
```
    org     $2000
    jmp     start
lcd_ini:
    ldaa    #$ff
    staa    ddrk                ; port K = output
    clra        
```

Corresponding list file contents:
```
2000                            org     $2000
2000 06 20 e4                   jmp     start
2003                    lcd_ini:
2003 86 ff                      ldaa    #$ff
2005 5a 33                      staa    ddrk                ; port K = output
2007 87                         clra        
```

### S-Record
An S-Record file is a file containing an assembled program as in the S-Record format. The entire file consists of ASCII characters, and all data/addresses are represented using hexadecimal notation. `hsw12asm` and `as12` are examples of programs whose output uses the S-Record format. An S-Record has similar purpose as formats such as Intel HEX that are used on other platforms. 
<!-- links for more information on S-Record --> 

### S12 microcontroller
The S12 microcontroller series refers to the HCS12 and MC9S12 16-bit microcontrollers, which were originally manufactured by Motorola, then Freescale, and now NXP. These microcontrollers began as the 16-bit successor to the 8-bit Motorola 68HC11. The S12 series has since been succeeded by the S12X series.

### Serial monitor
The serial monitor or terminal emulator is used for command-line or text based interaction with the microcontroller over a serial port. Similar to how a command-line program on a computer can print messages to the user by writing to `stdout` and receive user input by reading from `stdin`, a user can interact with a program running on a microcontroller by sending and receiving text via serial port. Combined with a debugger monitor such as [[D-Bug12|glossary#D-Bug12]], a programmer can control and debug programs over the serial connection using the serial monitor.

### Syntax coloring
Syntax coloring or highlighting is a feature in many IDEs that color parts of program source code differently based on their syntactic meaning: for an assembly program, this could be done by coloring or formatting opcodes, symbols, literals, and comments differently.
<!-- example figure? -->