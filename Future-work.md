## Serial communication and monitor (codebender replacement)

Prior to working on this project, the [[codebender|glossary#codebender]] serial monitor (aka `compilerflasher`) was a candidate for reuse, as it had already accomplished a few major tasks:
1. communicate with the serial port from the web browser,
1. create a serial monitor UI in the web browser.
Although the `compilerflasher` component, as its name describes, also has capability for compiling and uploading Arduino programs, the funtionality that was to be reused was the serial communication and serial monitor UI. Modern web browsers do not currently provide a native way of allowing web pages to access serial ports. Some web browsers, such as Firefox, allow communicating with serial ports by using an NPAPI plugin and Chrome allows Chrome apps to communicate with serial ports. Previously, this was also done using Java applets. There has been some work on proposing a WebSerial API that would eliminate the need for separate browser apps or plugins. Until then, some alternatives to investigate include:
* node-serialport. The main disadvantage is that it requires writing a Chrome app; Chrome apps are going to be discontinued in the near future for OSes other than Chrome OS.
* p5.js-serial. This is probably the most viable alternative. While it currently does require runnign 

## Other modes for opening files

Once the IDE is able to send S-Record files directly to the development board, it would be ideal to support uploading a user's existing S-Record files, rather than requiring the user to assemble the original source code file again. This can be accomplished by creating an "Open S-Record file" or "Upload S-Record from file" button that then invokes a function similar to `openAsmFile()` currently used by "Open asm file" button.

## Download list file

A button can be added to download the list file for the programmer's convenience. Functionality for downloading the assembly file and S-Record can be reused to accomplish this. 

## User interface
# Basic layout
The goal for this semester was to recreate the layout of [[AsmIDE|glossary#asmide]], using tabs to switch between the assembly editor and list file, and similarly for between serial monitor and the assembler messages; and using a split pane between. This was attempted using Split.js and Bootstrap tabs, but was not done successfully due to issues; more advanced knowledge of CSS and how Split.js, Bootstrap, and the Ace editor are interacting.

# Advanced UI features

## Debugger integration
A more advanced feature would be to recreate the debugger interface in [[HSW12]], which works by detecting and parsing any D-Bug12 output from the microcontroller, and can generate commands for D-Bug12 for certain actions: reading/writing registers and locations in memory, adjusting breakpoints. One useful feature HSW12 provided is a program counter follower, which highlights a line of the list file whenever the D-Bug12 prompt returns (e.g. after a `SWI` software breakpoint instruction), and displays  

## Syntax coloring
Most IDEs and source code editors provide syntax coloring/highlighting for popular programming languages, though not including S12 assembly. This is a feature believed to be useful to those newer to assembly programming, though its usefulness can vary by user (some advanced programmers find it distracting). There are existing examples to refer for assembly languages in Ace, such as x86 (NASM syntax). Since both AsmIDE and HSW12 have syntax highlighting, these both provide insight as to what tokens to recognize, though neither may be easy to port directly, since AsmIDE--using a package called SynEdit--has highlighting defined using Pascal; HSW12 has defined this from its assembler in Perl).