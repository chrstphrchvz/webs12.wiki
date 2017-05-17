## Software platform and construction

The web page for the IDE that the user interacts with is written as a single HTML file with some functionality defined as inline Javascript. The web page consists of four main areas stacked vertically, with control buttons at the very top. The main areas of the UI are:

1. the assembly editor,  
1. the serial monitor,  
1. the assembler message viewer, and  
1. the list file viewer.

The assembly editor, assembler message viewer, and list file viewer are `<div>` elements that are converted to instances of the Ace editor. The assembler message and list file viewers are set to read-only.

The serial monitor is an `<iframe>` pointing to directly to a serial monitor demo page on the codebender website. Although the S-Record is available as a string in the IDE, and the serial monitor contains functionality to send JavaScript strings to a connected microcontroller, the IDE is currently unable to send S-Record: the page running in the `<iframe>` is on a separate domain, and its contents are inaccessible to the IDE web page due to web browsers' same-origin policy.  

The currently active controls at the top of the web page are for creating a new assembly file, opening an existing assembly file, saving the assembly editor contents to a file, running the assembler, and downloading the S-Record file. An `<input type="file">` element is used for opening an existing assembly file, where its `onchange` event is set to run a JavaScript function `openAsmFile()` that uses the `FileReader` API to read the file as a string, and then populate the assembly editor using its `setValue()` method, all without having to send the assembly file to the server. The remaining controls are `<button>` elements with their `onclick` events set to call respective JavaScript functions `newAsmFile()`, `saveAsmFile()`, `runAssembler()`, and `download()`. The `newAsmFile()` function simply runs the editor's `setValue()` method with an empty string as the argument. The `runAssembler()` function uses the Fetch API to create an `HTTP POST` request with the editor's contents as as file (or blob) for a form, similar to a submitting a form with a file upload. It then processes the response as JSON data and copies the S-Record, assembly listing, and assembler messages to their respective variables or viewers. The `download()` function (Pokorný, Flaschen, et al.) allows saving a string to a with a certain filename as a download in the user's web browser; it is used for downloading the assembly editor's contents and the S-Record. `saveAsmFile()`, in addition to calling download()`, will also mark the assembly editor's undo manager as clean. The user is prompted to discard unsaved changes if the editor's undo manager has not been marked clean before creating a new assembly file, opening an existing assembly file, or navigating away from the web page.

The Perl CGI script `asmstrings.pl` receives an `HTTP POST` request from the web page, and creates a temporary file handle using the `CGI` module. The `hsw12asm.pm` assembler module is invoked directly with the file path to the temporary file as its argument, along with the directory containing `Reg9s12.h` and options for generating an S-Record compatible with the Dragon12 boards. (The use of a temporary file is convenient since `hsw12asm` does not currently accept its input files from strings.) The assembler then provides the S-Record, list file, and assembler messages (variable and code allocations) as strings. These strings are placed in a hash (dictionary) that is serialized to a JSON string and printed as the CGI script's output. The CGI module removes the temporary file when the script finishes.

The main requirement for hosting is a web server with Perl 5 and an HTTP server with CGI support, such as Apache. Because the deployed website does not require large amounts of bandwidth, data transfer, disk space, memory, or CPU, the service requirements, it is within the limits of many free web hosting services, including Host-ed.net. The website was successfully deployed to [webs12.host-ed.me](http://webs12.host-ed.me/).

## Components reused

The project reused several existing software components rather than recreating their functionality from scratch. Primary examples are the `hsw12asm` assembler, Ace code editor, and the codebender serial monitor. The project is run on popular web technology platforms. It is currently hosted using a web server running Apache and Perl 5.

## Development tools

The web page and CGI script were composed using plaintext source editors, mainly TextWrangler for macOS and `pluma` for Linux. For testing the web pages, both Google Chrome (versions 54 to 56) and Firefox (versions 49 and 50) were used to preview and debug the web pages. The developer tools included in each web browsers were utilized, particularly the use of the Javascript breakpoints and variable introspection via the console.