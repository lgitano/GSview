<img width="1444" height="883" alt="Screenshot from 2026-12-29 14-02-51" src="https://github.com/user-attachments/assets/7ecff097-85aa-414e-8ca0-485a2de140a4" />

# GSview (GTK+ 2.0 Port)

A modern GTK+ 2.0 port of the classic GSview document viewer originally created by Russell Lang (Ghostgum Software).

> **Historical Context:** Version 4.9 (2007) was the final release featuring a Unix/X11 client. When version 5.0 arrived in 2012, Unix support was temporarily dropped during an incomplete GTK2 migration. This project revives the Unix build to give this lightweight PostScript and PDF viewer a second life.

Original Unix and Windows source archives are preserved at the [GWDG Ghostgum FTP Mirror](https://gwdg.de).

---

## Current Status (February 2025)

The application now **compiles and launches** against `gtk+-2.0`. 
* **Working:** Opening files passed via the command line, zooming/scaling in the viewport, printing through `lpr`, viewing file info, toolbar buttons, and the error message console.
* **In Progress:** GUI menu bars, standard file-open dialogs, and character encoding.

---

## Installation

### 1. Prerequisites
Ensure you have the GTK+ 2.0 and GLib 2.0 development headers installed. On Debian/Ubuntu systems:
```bash
sudo apt update && sudo apt install libgtk2.0-dev libglib2.0-dev
```

### 2. Build & Install
Clone the repository, configure your preferred web browser for help/registration links, and compile:

```bash
git clone https://github.com/lgitano/GSview
cd GSview

# Replace 'firefox' with your preferred browser
sed -i 's/netscape/firefox/' srcunx/gvxreg.c

# Generate the Makefile (adjust GSVIEW_ROOT if installing elsewhere)
sed 's|GSVIEW_ROOT=/usr/local|GSVIEW_ROOT=/usr|' srcunx/unx.mak > Makefile

make && sudo make install
```

---

## Known Issues & Roadmap

### High Priority Bugs
- [ ] **Missing Menu Bar:** `change_language()` in `srcunx/gvxinit.c` (line 847) currently causes a segmentation fault at startup and had to be commented out, leaving the app without top menus.
- [ ] **File Open Crash:** Triggering the standard GUI "File Open" dialog causes a segfault.
- [ ] **Recent Files Crash:** Calling `set_last_used()` in `srcunx/gvx.c` (line 2032) causes a segfault and is currently disabled.
- [ ] **UTF-8 / Codepage Rendering:** Non-ASCII characters (e.g., German umlauts `äöü`, Cyrillic) do not render properly in the UI.
- [ ] **Ghostscript Compatibility:** Verify compatibility with modern Ghostscript releases (versions up to 9.22 are confirmed working).

### Future Improvements (Low Priority)
- [ ] **Replace Deprecated GTK Widgets:** Remove the `-DGTK_ENABLE_BROKEN` compiler flag by replacing the obsolete `GtkText` widget in `srcunx/gvxdlg.c` (line 1253) with `GtkTextView`.
- [ ] **Modernize Build System:** Migrate from raw Makefiles to CMake or Meson to simplify builds and cross-compilation.
- [ ] **Drop X11 Dependencies:** Decouple legacy X11 calls to pave the way for a GTK3/GTK4 port (and potential macOS support).
- [ ] **Unix `gsprint` Port:** Port `srcwin/gsprint.cpp` to Unix to pipe Ghostscript output directly to `lpr`.

---

## Changelog

### February 2025 — Initial GTK+ 2.0 Compilation
* **Makefile:** Replaced legacy `gtk-config` calls with `pkg-config gtk+-2.0 --cflags` and `--libs`, linked math/dynamic loader libraries (`-lm -ldl`), and temporarily enabled `-DGTK_ENABLE_BROKEN`.
* **Type & Constant Updates:** Updated `GFile_s` declarations to `_GFile` and replaced deprecated `GTK_WINDOW_DIALOG` constants with `GTK_WINDOW_TOPLEVEL`.

- port srcwin/gsprint.cpp over to Unix supplying a pipe from ghostscript to lpr

-tba
