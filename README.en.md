![MGR Drive OS · Maniaco Game Room](imagens/banner.png)

# MGR Drive OS

**Version 1.1.0** · **[Português](README.md)**

A customised menu for the **Mega EverDrive Pro** (Mega Drive / Genesis), in Portuguese and English, with **each game's cover beside the list** (box or cartridge), a game info card, favourites, recents, ready-made cheats and a theme picker, plus **MGR Drive OS · Manager**, a Windows app that prepares the SD card: it checks the card, installs the menu, adds covers and info cards, fetches cheats, writes and verifies the Sega CD BIOS files, converts CD games and creates themes.

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project.

> **Read first:** MGR Drive OS is **not a new firmware**. It is the cartridge's official menu (Krikzz **v26.1206**, file `MEGA/megaos.dat`) with our routine fitted in, translated texts and extra files read from the SD card. It was tested on **one** Mega EverDrive Pro running firmware **v26.1206**; update the cartridge to that version before using it. Nothing is written to the cartridge's memory: everything lives on the **SD card**, and the Manager keeps a backup of every file it replaces. **Make a copy of your card first.**

## New in 1.1.0: return to the menu from inside Sega CD games

The official menu has no controller shortcut to leave a Sega CD game: you had to press the console's Reset. With MGR Drive OS you now just **hold Down + A + B + C on controller 1 for almost a second** and the console goes back to the cartridge menu.

- Works with **3 and 6-button** pads, wired or wireless, and does not use Start (which switches some wireless pads off).
- **No need to change your BIOS files**: the ones on the card are left untouched.
- Tested on the console and, in an emulator, on the opening of **76 Sega CD discs**.

**In development:** the same shortcut for **32X** games. It is not in this version yet.

![Root with Favourites, Recents and the console folders](imagens/menu-raiz.png)

## The menu

- **Cover beside the list**, in two styles chosen in Options: **Box** (the game box) and **Cart** (the cartridge; on Sega CD, the disc).
- **Game info card** in 4 lines: genre, publisher and year, region and number of cheats, size and number of players.
- **Brazilian Portuguese with accents** or **English**, switched in Options without leaving the menu.
- **Favourites** (21) and **Recents**, pinned at the top of the root, each with its own icon.
- **Console folders** with a picture of the console and the number of games.
- **Sega CD / Mega-CD**: box and disc covers, both for the game folder and for the `.cue` file; Favourite also works for CD games.
- **Return to the menu from inside a Sega CD game**: hold **Down + A + B + C** on controller 1.
- **Ready-made cheats** for Mega Drive, 32X and Sega CD: open the game menu and switch them on.
- **Themes**: paged list in Options; the theme is applied at once, without leaving the list.
- **Reorganised Options menu**, in blocks, with **Cover type**, **Themes**, **Language** and **Controller test**.
- **Controller test** in Options: shows the controller on each port (side by side with two pads), with new artwork made from photos of the real ones, lights up every pressed button and tells whether the pad is read as 3 or 6 buttons.
- **Natural list order**: Road Rash, Road Rash II and Road Rash 3 appear in that order, and 2 comes before 10. No file is renamed.
- **Long names scroll** on the selected line; the file extension is hidden.
- Everything the official menu does still works the same: save states, in-game menu, MegaKey, clock, file operations.

![Cover in Box style and in Cart style, with the info card](imagens/menu-box-cart.png)

![Controller test](imagens/controle-6-todos.png)

## The app: MGR Drive OS · Manager

![Manager, Mega Drive page](imagens/app-en/04-md-box-en.png)

One page per console (**Mega Drive, Master System, 32X, Sega CD and NES**), one for the **System**, one for **Themes** and one for **Write**. With it you can:

1. **check the SD card**: format (FAT32), free space, menu version, Sega CD BIOS;
2. **install or update MGR Drive OS** on the card, in Portuguese or English; on a **new card** it creates the `MEGA` folder of the official v26.1206 firmware by itself, with nothing for you to download;
3. **read the games already on the card** and add more games or **whole folders** from your computer, as they are or with **clean names** and **one folder per region**, console by console;
4. **give every game a cover** from the **cover database** (over 26,000 images already converted for the console): the panel switches between **Box** and **Cart**, and you can **choose another** image from the database, **send your own** or remove the image;
5. **build the info card** for each game (genre, publisher, year, region, cheats, size, players);
6. **fetch cheats** for Mega Drive, 32X and Sega CD, write each game's `cheats.txt`, and create or change your own in an **editor**;
7. **Sega CD**: the page only unlocks after you select the **three BIOS files** and the program writes them to the card and verifies them; it converts **CHD** games to **bin + cue**;
8. ship **60 ready-made themes** and **create themes** with your own background image (resized and converted for the menu), your colours and four fonts, or import `.bgr` themes;
9. **show the plan** of what will be written, **write verifying every file** and keep a **backup** of what was replaced.

The program never deletes games or themes from the card.

## How to use

1. Update the Mega EverDrive Pro to firmware **v26.1206** (Krikzz website), if you have not yet. The program creates the card's `MEGA` folder.
2. Download `MGR-Drive-OS-Gerenciador.exe` from the [Releases](../../releases) page and run it. No installation needed.
3. Put the cartridge's SD card in the computer and pick it on the **System** page.
4. On the **System** page, download the **cover database**.
5. Review the games on the console pages. On **Sega CD**, select the BIOS files first.
6. On the **Write** page, click **Prepare plan**, read it, then **Write to the card**.
7. Put the card back in the cartridge and switch the console on.

> **Install the official firmware before, not after.** Krikzz's `.efu` package puts the original menu back on the card. If that happens, open the Manager and write again. Do not format the card.

The full walkthrough, with every screen, is in the **[manual](MANUAL.en.md)**.

## Requirements

- **Mega EverDrive Pro** with firmware **v26.1206**.
- SD card in **FAT32**.
- Windows 10 or 11 (64-bit).
- Internet to download the cover database and cheats (everything else works offline).
- For Sega CD: your own BIOS files (`mcd-us.bin`, `mcd-eu.bin`, `mcd-jp.bin`). **The program ships no BIOS and no games.**

## Known limits

- **SG-1000**: the cartridge opens the file, but the screen stays black, with the official menu too. Out of the project.
- **Cheats on Master System and NES**: the cartridge does not apply them. Mega Drive, 32X and Sega CD only.
- **Returning to the menu on Sega CD**: the shortcut goes straight to the cartridge menu; there is no in-game menu and no save state on CD. It does not respond while the game has the video interrupt switched off (some movies), nor in MD+ and CD 32X games. In those cases use the console's Reset with "Reset To Menu" on in Options.
- **Returning to the menu on 32X** with the same shortcut: in development, not working yet.
- **NES and 32X** get an info card and, when the database has the image, a cover; not every game has an image in the database.
- **Favourites**: up to 21; the 22nd drops the oldest. The Favourites and Recents lists are text only.
- Folders with more than 2,560 items keep the cartridge's original order.
- Themes with their own upper-case font show accented letters squashed.
- Cheat descriptions have no accents. They follow the program's language; in Portuguese only the most common ones are translated.

## Credits and licence

The menu is a modification of the official Mega EverDrive Pro system, by **Krikzz**. Covers: community-made packs and the LaunchBox Games Database. Cheats: libretro-database. The full list is in [TERCEIROS.md](TERCEIROS.md).

**© 2026 Maniaco Game Room. All rights reserved.** Free for personal use, no warranty. Copying, modifying, selling or **reverse engineering** MGR Drive OS and the Manager is prohibited: see the [licence](LICENCA.md).
