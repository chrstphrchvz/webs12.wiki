### Serial communication and monitor (codebender replacement)

Prior to working on this project, the [[codebender|glossary#codebender]] serial monitor (aka `compilerflasher`) was a candidate for reuse, as it had already accomplished a few major tasks:

1. communicate with the serial port from the web browser,
1. create a serial monitor UI in the web browser.

Although the `compilerflasher` component, as its name describes, also has capability for compiling and uploading Arduino programs, the funtionality that was to be reused was the serial communication and serial monitor UI. Modern web browsers do not currently provide a native way of allowing web pages to access serial ports. Some web browsers, such as Firefox, allow communicating with serial ports by using an NPAPI plugin and Chrome allows Chrome apps to communicate with serial ports. Previously, this was also done using Java applets. There has been some work on proposing a WebSerial API that would eliminate the need for separate browser apps or plugins. Until then, some alternatives to investigate include:

* node-serialport. The main disadvantage is that it requires writing a Chrome app; Chrome apps are going to be discontinued in the near future for OSes other than Chrome OS.
* p5.js-serial. This is probably the most viable alternative. While it currently does require runnign 

### Other modes for opening files

Once the IDE is able to send S-Record files directly to the development board, it would be ideal to support uploading a user's existing S-Record files, rather than requiring the user to assemble the original source code file again. This can be accomplished by creating an "Open S-Record file" or "Upload S-Record from file" button that then invokes a function similar to `openAsmFile()` currently used by "Open asm file" button.

### Download list file

A button can be added to download the list file for the programmer's convenience. Functionality for downloading the assembly file and S-Record can be reused to accomplish this. 

### User interface

The goal for this semester was to recreate the layout of [[AsmIDE|glossary#asmide]], using tabs to switch between the assembly editor and list file, and similarly for between serial monitor and the assembler messages; and using a split pane between. This was attempted using Split.js and Bootstrap tabs, but was not done successfully due to issues; more advanced knowledge of CSS and how Split.js, Bootstrap, and the Ace editor are interacting.

### Open multiple files

Currently, only a single assembly file can be open at a time. This was deemed sufficient since the programs written are normally contained in a single file. Still, the user may want to have another file open to study or copy from. This requires abstracting the document (editor contents) from the visible editor UI, and supporting multiple documents. Using a tabbed interface can help organize multiple documents open, as is done with many modern text editors.

### Debugger integration
A more advanced feature would be to recreate the debugger interface in [[HSW12|Glossary#hsw12]], which works by detecting and parsing any D-Bug12 output from the microcontroller, and can generate commands for D-Bug12 for certain actions: reading/writing registers and locations in memory, adjusting breakpoints. One useful feature HSW12 provided is a program counter follower, which highlights a line of the list file based on D-Bug12 printing the register contents (e.g. when using the `RD` D-Bug12 command or after a `SWI` software breakpoint instruction).

### Syntax coloring

Most IDEs and source code editors provide syntax coloring/highlighting for popular programming languages, though not including S12 assembly. This is a feature believed to be useful to those newer to assembly programming, though its usefulness can vary by user (some advanced programmers find it distracting). There are existing examples to refer for assembly languages in Ace, such as x86 (NASM syntax). Since both AsmIDE and HSW12 have syntax highlighting, these both provide insight as to what tokens to recognize, though neither may be easy to port directly, since AsmIDE--using a package called SynEdit--has highlighting defined using Pascal; HSW12 has defined this from its assembler in Perl).

### Offline version

Some users may prefer to use an editor and assembler that runs locally, due to limited Internet access, privacy/security reasons, or personal preference. and are unable to connect to the server to run the assembler as needed. Currently, server access is needed for loading the web page and for running the assembler on the server, and the user's programs are only transmitted when assembled. For allowing access to the editor while offline, using service workers (replacement for HTML5 application cache) is one possible approach that is compatible with multiple modern web browsers. Depending on the choice of assembler (`as12` or `hsw12asm`), and without rewriting the assembler in a readily usable language such as Javascript, certain compiled components are needed in order to have a turnkey environment.

### Security improvements

The web page and the user's programs are sent over unencrypted HTTP, so it is possible for eavesdropper to recover user's programs being are sent to or from the assembler. Using HTTPS can improve the security for end users by not allowing their programs to be intercepted. According to Host-ed.net features for free web hosting, SSL is available. **Update:** the server now has HTTPS; cf. [issue #8](https://github.com/chrstphrchvz/eg6328/issues/8).

### C program support

A GNU toolchain was available for the S12 platform; it may be possible to run this on a server and allow compiling C programs, which are another popular way of programming S12 and similar microcontrollers. The Ace editor includes modes for editing C source code. A different hosting provider may be required if arbitrary programs cannot be run or compiled on the current Host-ed.net server.

### Documentation integration

This feature would allow looking documentation up opcodes or addresses by selecting them from the editor. The common approach in the undergraduate microprocessors course was to rely on instructor's lecture materials (Powerpoint files) for specifics on programming the S12. Ideally, these can be retrieved from inside an IDE, e.g. by retrieving and jumping to the specific pages of the official datasheets, or by adopting their contents. This is a more advanced IDE UI feature; although a desktop IDE such as Eclipse has support for this, whether or not this has been done or is possible with web editors such as Ace would need to be investigated. 

### Improved file saving

Currently, the assembly editor contents are "saved" to a file by creating a download. On browsers such as Chrome and Firefox, this results in a new copy of a user's program being stored in their Downloads folder with the generic filenames `myprogram.asm`, `myprogam(1).asm`, `myprogram(2).asm`, and so on each time it is saved. This manner of saving a file is somewhat different from a desktop editor, where an opened file normally overwritten when saved, regardless of where on the user's computer the file came from, unless "save as" is used. For familiarity, something more consistent with a desktop editor should be used. This may be possible with advanced web browser functionality or a third-party JavaScript library.

### Online file storage

Currently, the server does not permanently keep copies of the user's assembly programs; the user must upload the program to the IDE each time it is to be edited or assembled. Because the IDE can be accessed anywhere over the Internet, it is possible to allow users to store programs "in the cloud" and resume work from another computer. Since there are many cloud storage options available (Google Drive, Dropbox, etc.) that provide APIs for third-party applications to access a user's data, using a cloud storage API may be more ideal than trying to set up dedicated cloud storage infrastructure for this IDE.