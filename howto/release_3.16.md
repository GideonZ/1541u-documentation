# Ultimate firmware 3.16

Changes since 3.15a, for the Ultimate II, II+, II+L, Ultimate 64, Ultimate 64 Elite and
Ultimate 64 Elite II. Where something applies to some products only, the entry says so.

The first part is for everyone. [For developers](#for-developers) covers the debugger, the
REST API, the Command Interface and other things you only need if you write software.

## Highlights

- **A far more compatible Software IEC drive**, aimed at C64 OS and CMD DOS software.
- **Recovery over Wi-Fi** for the Ultimate 64 Elite II.
- **Readable PETSCII file names** in the file browser.
- **Magic Desk Plus cartridges**, and fixes for COMAL 80, C64GS and Ocean cartridges.
- **More dependable Wi-Fi**, and time zones that are correct all year round.
- For developers: **a debugger** in the machine code monitor.

## Before you update

- **IEC Drive has three settings.** *Enabled*, *UCI Only* (off the serial bus, but still
  available through the Command Interface) and *Disabled* (off completely). A drive that
  was set to Disabled shows up as *UCI Only*, which is how it already behaved.
- **Check your time zone.** The list has been corrected, extended and sorted by UTC offset.

## New features

### Software IEC drive

- Works with many more programs, thanks to broad support for CMD DOS and sd2iec commands:
  partitions, subdirectories, file attributes, write protection, direct block access and
  the clock.
- The `N` command creates and formats D64, D71, D81 and DNP images.
- Relative files, and P00-style (x00) files, can be used directly.
- Partition setups can be loaded from a file named in the settings.
- Fixes for several crashes, and for intermittent `?LOAD ERROR` with JiffyDOS.

Programs that run their own code inside the drive, such as many fast loaders, are still
not supported.

### Recovery over Wi-Fi
*Ultimate 64 Elite II*

With the machine off, hold the power switch down for three seconds. The machine downloads a
signed recovery package over Wi-Fi and starts the updater, which asks before it flashes
anything. No USB stick is needed. If none of your stored networks is in reach, it tries a
phone hotspot named `my_hotspot` with password `my_ultimate`.

This only works once 3.16, including its Wi-Fi module update, has been installed.

### File browser

- `C=+P` (`Ctrl+P` over Telnet) switches between stored names and PETSCII names, so
  `{C6CFCF}.prg` reads as `FOO`. Renaming works in the same view. To make it permanent, use
  *User Interface Settings → Filename view*.

### Cartridges
*Ultimate II+ and II+L*

- **Magic Desk Plus** is supported, as used by *Murder on the Mississippi Remastered*.
  *Save Cartridge* stores saved games in `.SRAM` and `.EEPROM` files next to the CRT.

## Fixes

### Cartridges, tape and SID

- COMAL 80 starts again, and shows correct text on its graphics screen.
- C64GS 4-in-1 games start again.
- The Ocean cartridges *RoboCop 2*, *Shadow of the Beast* and *Space Gun* work again.
- CRT files with extra data at the end are accepted.
- GMod2: looking at System Info no longer causes *Save Cartridge* to lose your saved game.
- Saving a cartridge no longer disturbs the program that is running.
- Opening the menu no longer stops a playing tape, and Pause and Resume are available again.
- The index of a TAP file opens again.
- SID tunes that extend to the very end of memory play correctly.

### Disks and storage

- Pasting into a disk image that the C64 is writing to could corrupt it. The browser now
  refuses with `Mount not writable`; eject the image, edit it, and mount it again.
- Files that are open for writing can no longer be deleted or renamed.
- Damaged G64 and G71 images are handled safely, and a refused MFM format no longer
  overwrites another track.
- Swapping SD cards or USB media about ten times no longer makes new media unreadable
  until a restart.
- USB sticks recover from more kinds of transfer errors without being replugged.

### Wi-Fi and network

- Disabling Wi-Fi really turns the radio off, and on the Elite II it stays off after a
  power cut.
- The Ultimate joins the strongest access point of a network, or exactly the one you picked,
  and tells you when connecting fails.
- Network names of 32 characters and passwords of 64 characters work.
- With Ethernet and Wi-Fi on the same network, Ethernet is preferred.
- Changing only *Use DHCP* takes effect, and so does turning it back on.
- Browsers that keep connections open no longer block FTP and Telnet.
- Modem: *Loop Delay* is in milliseconds as labelled (it was five times too long), and
  failed calls no longer use up network connections.

### Time

- 15 time zones had a wrong offset or wrong daylight saving dates, including the UK,
  Western and Central Europe, and Australia. 29 zones have been added.

### Mouse, menu and printer

- The mouse pointer in port 1 no longer jumps when you use the wheel, and an open Telnet
  menu no longer takes the mouse away from the C64 *(Ultimate 64 models)*.
- Leaving the menu no longer causes a one-frame glitch in programs with raster effects.
- The virtual printer no longer holds up the serial bus while it renders a page, and is
  available as soon as you enable it.

## For developers

### Machine code monitor: debugger
*Ultimate II+, II+L and all Ultimate 64 models*

- Step into, over and out of code, run to the cursor, and inspect the CPU registers.
- Ten breakpoints, with optional labels. They survive a reset and closing the monitor.
- Works from the on-screen menu and over Telnet.
- On the Ultimate 64 you can also debug BASIC and KERNAL ROM. The II+ and II+L can only
  debug code in RAM.

Open the monitor with `C=+O` from the menu, then press `D`. See the
[monitor manual](machine_code_monitor.md).

### BASIC editor on the web page

- Clickable PETSCII table, keyword abbreviations and CBM prg Studio-style tags such as
  `{white}`. Errors are reported with their line number.

### REST API

- Mouse events in `machine:input`, and an optional live VIC palette in the video stream
  (`palette=1`) *(Ultimate 64 models)*.
- `readmem` and `writemem` are reliable while the menu opens.

### Command Interface

- New network commands: `OPEN_UDP_LOCAL`, `SEND_TO`, `RECV_FROM` and `SET_PEER`.
- **Behaviour change:** `READ_SOCKET` answers at once when there is no data, instead of after
  40 ms. Programs that counted reads as a timeout should use a clock.
  See [READ_SOCKET](uci_network_target_read.md).
- **Behaviour change:** HTTP requests fail after 30 seconds without progress, instead of
  waiting forever.
- Writing blocks of 512 bytes or more to USB stores the correct data, and read errors are
  reported.

### Cartridge files

- **TwoMegabyter CRT files need a new type number.** CRT type 87 is now Magic Desk Plus,
  the number VICE assigned to it. TwoMegabyter uses 88, so change the type in the header
  of existing TwoMegabyter files.

### Diagnostics and compatibility

- Software IEC: *Log Every Operation* shows what a program sends to the drive and what it
  answers. The [compatibility specification](softiec_compatibility_spec.md) lists every
  supported command.
- The syslog server setting takes effect immediately.
- *Save C64 Memory* saves the actual contents of memory.
- CPU writes to `$0000` and `$0001` change the RAM underneath as on a real C64, which the
  Emu-Fuxx0r V2.0 check depends on *(Ultimate 64 models, core 1.51)*.

## Thanks

To everyone who contributed code, reports and testing for this release, in particular
Christian Gleissner, JC-000, Enver Haase-Beer, Barry Walker, Alex Damhuis, Meisam Alifallhi
(araxis), radius75 and cybersorcerer.
