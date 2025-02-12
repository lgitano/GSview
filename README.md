# GSview
GTK+-2.0 port of the original GSview program written by Russell Lang, Ghostgum Software

Unix and Windows sources are available here: https://ftp.gwdg.de/pub/misc/ghostscript/ghostgum/ 

Version 4.9. from 2007 was the last version released with a Unix/ X11 client, the latest version 5.0 from 2012 had the Unix sources temporarily removed (according to Readme.htm due to gtk2 porting). 

Let's give this another try and give this excellent program a new breeze :)

----

INSTALL:

Make sure to have latest gtk2.0 and glib2.0 headers on board (Debian/ Ubuntu: sudo apt install libgtk2.0-dev libglib2.0-dev)

After download/ extraction:

cd gsview-4.9

sed -i s/netscape/[browser]/ srcunx/gvxreg.c	<- replace [browser] with your current webbrowser in use 

sed 's|GSVIEW_ROOT=/usr/local|GSVIEW_ROOT=/usr|' srcunx/unx.mak > Makefile  <- or add a different directory for the built

make && make install

----


CHANGELOG Feb 2025:

***FIXES***

- Makefile (or src/unx.mak) needs to get a few changes:

--> add `pkg-config gtk+-2.0 --cflags' and `pkg-config gtk+-2.0 --libs" under CFLAGS and LFLAGS instead of old 'gtk-config --cflags --libs'
--> add -lm -ldl to PLINK 
--> add  -DGTK_ENABLE_BROKEN to PFLAGS

- declaration "GFile_s" needs to get changed into "_GFile"

- GTK_WINDOW_DIALOG needs to get changed into GTK_WINDOW_TOPLEVEL

==> compiles successfully.

First successful compilation against gtk+-2.0 program basically runs after a few fixes (s. below). Program can open a file supplied by the commandline, scale it up/down in the viewport and even print it via lpr. Fileinfornation works, all the buttons, even the errormessage console pops up. 

----


*** BUGS 12.02.25 ***

HIGH PRIORITY:

- have to disable menus in srcunx/gvxinit.c:847 by uncommenting //change_language();	/* adds menu bar */ -> otherwise segfault at startup. Alas: no menu gets displayed 	<- worst bug!

- uncomment  set_last_used(); in srcunx/gvx.c:2032 otherwise segfault

- when opening file via normal file open button -> program crash, segfault	<- 2nd worst bug

- check in src for handling newer ghostscript releases, versions until 9.22 see to work fine with GSview.  

- UTF-8 programming in codepage seems to be meesed up, custom characters (öÜä, russian etc.) doesn't get displayed correctly in program.

LOWER PRIORITY:

- change the configure / make routine to something more Unix-like, or maybe something more destined towards cross-compilation (cmake)?

- get rid of the -DGTK_ENABLE_BROKEN switch in Makefiles PFLAGS needed to get over the compilation errors related to the GTK_TEXT section in srcunx/gvxdlg.c:1253. That function seemed to got obolete in gtk2 in the ealy 2000's, needs to get replaced by something similar in gtk2.

- get rid of all X11 related dependencies in order to move the code over to GTK3/4 (-> port to macos as well?)

- port srcwin/gsprint.cpp over to Unix supplying a pipe from ghostscript to lpr

-tba
