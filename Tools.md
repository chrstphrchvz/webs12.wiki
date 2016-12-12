## Software platform

The web page for the IDE that the user interacts with is written as a single HTML file with some functionality defined as inline Javascript. The UI consists of four main areas stacked vertically, with some control buttons at the top. The main areas of the UI are:

1. the assembly editor,  
1. the serial monitor,  
1. the assembler message viewer, and  
1. the list file viewer.

Currently, the web page has control

The Perl CGI script `asmstrings.pl` receives an `HTTP POST` request from the web page, and creates a temporary file handle using the `CGI` module. The `hsw12asm.pm` assembler module is invoked directly with the file path to the temporary file as its argument, along with the directory containing `Reg9s12.h` and options for generating an S-Record compatible with the Dragon12 boards. (The use of a temporary file is convenient since `hsw12asm` does not currently accept its input files from strings.) The assembler then provides the S-Record, list file, and assembler messages (variable and code allocations) as strings. These strings are placed in a hash (dictionary) that is serialized to a JSON string and printed as the CGI script's output. The CGI module removes the temporary file when the script finishes.

The main requirement for hosting is a web server with Perl 5 and an HTTP server with CGI support, such as Apache. Because the deployed website does not require large amounts of bandwidth, data transfer, disk space, memory, or CPU, the service requirements, it is within the limits of many free web hosting services, including Host-ed.net. The website was successfully deployed to [webs12.host-ed.me](http://webs12.host-ed.me/).

## Components reused

The project reused several existing software components rather than recreating their functionality from scratch. Primary examples are the `hsw12asm` assembler, and the codebender serial monitor. The project is run popular web technology platforms. It is currently hosted using a web server running Apache and Perl 5.

## Development tools

The web page and CGI script were composed using plaintext source editors, mainly TextWrangler for macOS and `pluma` for Linux. For testing the web pages, both Google Chrome (versions 54 to 56) and Firefox (versions 49 and 50) were used to preview and debug the web pages. The developer tools included in each web browsers were utilized, particularly the use of the Javascript breakpoints and variable introspection via the console.