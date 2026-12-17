# Millar PC BIOS

**English** | [Русский](README - BIOS ru.md)

A browser-based virtual PC firmware and hardware simulation. Millar PC provides a boot environment for operating systems written in OSBuilder, with device behavior defined by PCBuilder drivers.

## Features
- BIOS setup, boot drive selection and automatic drive discovery.
- Interactive computer case with removable components and cables.
- Persistent folder-backed virtual disks.
- OSB installer execution and driver validation.

## Getting started
1. Extract the MillarPC 3.0 distribution into a dedicated writable folder.
2. Open `MillarPC_3.0_EN.html` in desktop Chrome or Edge.
3. Select the extracted folder containing `Instruments` and grant read/write access.
4. Open an `.osb` installer or place a compatible system in `FileSystem/C/System/main.osb`.
5. Press Home after shutdown to boot again.

## Controls
| Key | Action |
|---|---|
| F3 | BIOS setup during POST |
| F10 | Save and restart from BIOS |
| Home | Power on |
| Insert | Open computer case |
| Escape | Close computer case |

## Boot process
The firmware detects drive directories, checks hardware and drivers, and loads `System/main.osb` or the first OSB file in `System` on the selected disk. All six PCBuilder drivers are required.

## Limitations
This is a simulation, not physical PC firmware. Use a dedicated folder: guest programs can modify its files. Version 2.x systems may require porting.

## Author

[Engineer Miller](https://github.com/engineermiller)
