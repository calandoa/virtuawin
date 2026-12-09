
                       VirtuaWin
          <http://virtuawin.sourceforge.net/>
	
                  by Johan Piculell
                 <virtuawin@piculell.se>

NEW FORK !
=========
Check below for official readme.

To build from MSYS/zsh after installing all MS build tools/SDK:
. ./env_msvc.src
./build.sh


OFFICIAL README:
================

Description
--------------------------------------------------------------
VirtuaWin is a small, fast and easy to use virtual desktop manager for
all later Windows releases, with no unnecessary features. The current
desktop is indicated by a small icon in the system tray to conserve space.
There are many configuration possibilities for both mouse and keyboard
control. VirtuaWin also supports modules for adding features without
decreasing the performance in VirtuaWin itself.


Code comments
--------------------------------------------------------------
The source has been compiled using the MINGW & Cygwin gcc compiler as well as
Microsoft MSVC v6.0. It should be possible to compile with other win32 C
compilers with perhaps minor changes.

Check our website for info on module development.


Files
--------------------------------------------------------------
README.TXT      This file.
HISTORY.TXT     Description of changes.
COPYING.TXT     GNU General Public License Version 2.
build.sh        Build script for MINGW MSYS & Cygwin bash.
build.bat       Build script for Microsoft cmd. 
Makefile        Makefile for MINGW & Cygwin.
win32v6.mak     Makefile for Microsoft MSVC v6.0.
src/            Source files (*.c *.h *.rc).
build/          Object files and build output (VirtuaWin.exe, vwHook.dll).


Bugs
--------------------------------------------------------------
If you discover any bugs in this software, please register a bug in the
SourceForge tracking system at http://sourceforge.net/projects/virtuawin/

Please include version number and as much information about the problem as
possible.


Copyright
--------------------------------------------------------------
VirtuaWin is a freely distributed program and is licensed under the GNU
General Public License.

Copyright (c) 1999-2005 Johan Piculell
Copyright (c) 2006-2021 VirtuaWin (virtuawin@piculell.se)

