# OpenLara 64

**An unofficial Nintendo 64 port of OpenLara, the open-source engine for the classic Tomb Raider games.**

OpenLara 64 plays Tomb Raider (1996) natively on the Nintendo 64. It is based on
[OpenLara](https://github.com/XProger/OpenLara) by Timur "XProger" Gagiev and uses
[libdragon](https://github.com/DragonMinded/libdragon) and [Tiny3D](https://github.com/HailToDodongo/tiny3d).

The OpenLara 64 Builder makes the Nintendo 64 ROM on your computer from your own copy of the game. This repository
contains no game data and no finished ROM.

This is a fan project. It is not affiliated with, endorsed by or connected to the owners of Tomb Raider or Nintendo.

## Download

**[OpenLara 64 Builder on the Releases page](https://github.com/carnagegod/OL64-builder/releases)**

Compare the SHA-256 of `OpenLara64Builder.zip` with [SHA256SUMS.txt](SHA256SUMS.txt), for example with
`certutil -hashfile OpenLara64Builder.zip SHA256`.

## Requirements

- Windows 10 or 11 (64-bit) and about 2 GB of free space while the Builder runs.
- Your own copy of Tomb Raider for PC (1996): a disc image (.cue, .bin, .iso, .img, .nrg, .ccd), an installed version,
  for example from GOG or Steam, or an unpacked disc.
- Optional: a disc image of the PlayStation version, for cleaner films, the loading pictures and additional short
  pieces of music.
- Optional: your own versions of the films, for example in HD. They are scaled down for the N64.
- A Nintendo 64 with an Expansion Pak and a flash cartridge for 64 MB ROMs, or the emulator
  [ares](https://ares-emu.net). Other emulators are not supported; many of them cannot run this ROM.

The Builder needs no internet connection, no administrator rights and no other programs.

## How to build

1. Unpack the whole ZIP file.
2. Start `OpenLara64Builder.exe`.
3. Choose your PC version of the game.
4. If you like, add the PlayStation version or your own films.
5. Choose where to save the ROM and press **Create ROM**. This takes a few minutes.
6. Copy the ROM to your flash cartridge or open it in ares.

The title picture is made from that of your game: "Tomb Raider" is replaced by "OpenLara 64". Untick this in the
Builder to keep the original picture.

The language of the ROM follows your PC version: German for the German one, otherwise English.

If something fails, the window names the reason. Details are in the .log file next to the ROM. The `README.txt` in the
package also describes the names of the film files and the command line (`build.cmd`).

## Licences

- The Builder: [LICENSE.md](LICENSE.md)
- OpenLara and other third-party parts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

Tomb Raider and all associated names belong to their respective owners.
