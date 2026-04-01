# MuinOS

MuinOS is a simplified educational desktop operating system build for x86-64
virtual machine demos.

Main visible customizations in this repository:

- system name updated to `MuinOS`
- login, boot, and desktop text simplified
- default live credentials set to `local / muinos`
- custom login logo and wallpaper added
- panel menu and desktop shortcuts reduced for coursework demos

## Quick Use

- Default user: `local`
- Default password: `muinos`
- Desktop shortcuts include `Terminal`, `Dosyalar`, and project notes
- The panel menu includes terminal, files, and system info tools

## Build

This project can be built in Linux/WSL or with the Docker-based toolchain.
The generated ISO file is `image.iso`.

## Layout

- `boot/` bootloader
- `kernel/` kernel
- `apps/` user applications
- `lib/` user-space libraries
- `base/` live system file tree
- `util/` build and packaging helpers

## Note

License and source files remain in the repository, while the visible runtime
experience is customized for MuinOS.
