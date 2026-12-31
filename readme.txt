                                             Txt view

                    The simple tool for printing text files to the console by Popov Evgeniy Alekseyevich

                                           Version 1.0.2


The description.

This program is a simple tool for printing text files to a console. It is similar to the Unix "cat" utility.
Txt view breaks up a large text file into a few pages while it prints to the console.
Each page is 25 lines. Use the Enter key to go to the next page.

This program takes a target file name as the command-line argument.

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

Exit codes.

0: The operation was successfully completed.
1: The target file name is empty.
2: Can't open the target file.
3: The command-line arguments are invalid.

The source code.

The code was compiled under Open Watcom.
You can compile it with any modern C compiler.
The source code can compile for a wide range of operating systems, but you need to create a makefile or a build script by yourself.
I provide the binary file for Windows and the makefile for Linux.

Install and uninstall under Linux.

Follow these steps:

1. Extract the content of the source code archive.
2. Open a terminal and go to the source code directory.
3.
Run as root to install: make install
Run as root to uninstall: make uninstall

Version history.

0.1: The initial version.
0.2-0.7: The small changes.
0.7.0.1: The makefile has been updated.
0.7.0.2: The Windows version of Txt view was recompiled under Open Watcom.
0.7.0.3: The makefile has been updated.
0.7.0.4-0.7.0.5: The documentation has been updated.
0.7.1-0.7.9: The small changes.
0.8: Visual C++ support has been improved.
0.8.0.1-0.8.0.2: The documentation has been updated.
0.8.1: The small changes.
0.8.1.1-0.8.1.2: The documentation has been updated.
0.8.2: The source code was recompiled under Tiny C Compiler.
0.8.2.1: The makefile has been updated.
0.8.2.2-0.8.2.3: The documentation has been updated.
0.8.3: The small changes.
0.8.3.1: The documentation has been updated.
0.8.4-0.8.7: The small changes.
0.8.8-0.8.9: A minor bug has been fixed.
0.9-0.9.6: The small changes.
0.9.6.1: The documentation has been updated.
0.9.7-0.9.8: The small changes.
0.9.9-1.0: The error handling has been improved.
1.0.1-1.0.2: The small changes.