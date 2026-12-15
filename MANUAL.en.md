# MGR Drive OS manual

**Version 1.0.0** · [Português](MANUAL.md) · A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project

This manual has two parts: the **Manager** (the computer program, sections 2 to 8) and the **menu on the console** (sections 9 to 12).

## 1. Before you start

- MGR Drive OS is the official **Mega EverDrive Pro** menu, modified. It was built on firmware **v26.1206**. Update the cartridge to that version from the Krikzz website before installing.
- Everything lives on the **SD card**: the menu is the file `MEGA/megaos.dat` and the extra data sits in the `MEGA/mgr` folder. Nothing is written to the cartridge's memory.
- The card must be **FAT32**.
- **Make a copy of the card** before the first write. The Manager also keeps a backup of every file it replaces (section 8).
- The program ships **no games and no BIOS**. You use your own files.

## 2. The Manager

Download `MGR-Drive-OS-Gerenciador.exe` from the Releases page and run it. There is no installer. The first time, Windows may show the SmartScreen warning because the program is not signed: click "More info" and "Run anyway".

The left column has one page per console (**Mega Drive, Master System, 32X, Sega CD, NES**) and the **System**, **Themes** and **Write** pages. The bottom bar shows what the program is doing and has a **Cancel** button for long operations.

In the top menu:

- **File**: read the card, open the card in Explorer, open the backups folder, quit.
- **Theme**: the program's look (Night, Light, Mega Drive, CRT screen).
- **Idioma / Language**: Portuguese or English, for the program.
- **Help**: manual, Blog Maniaco Game Room, check for updates (and check on start), about.

![System page before choosing the card](imagens/app-en/01-sistema-antes-en.png)

## 3. System page

![System page with the card read](imagens/app-en/03-sistema-en.png)

### SD card

Pick the card's drive letter in the list (or **Browse…** to point at a rehearsal folder on the computer) and click **Check card**. The report shows:

- the **format** and block size. FAT32 is right; exFAT and FAT16 get a warning; other formats are refused;
- the **free space**;
- the **menu on the card** (MGR Drive OS and its version, or the official menu);
- the **Sega CD BIOS**: all three verified, or which one is missing;
- how many **games** and **themes** were read.

### MGR Drive OS on the card

- **Install or update the menu**: when ticked, writing puts this program's `MEGA/megaos.dat` and `MEGA/mgr` folder on the card. Unticked, the program only handles covers, info cards, cheats and themes.
- **Language of the menu and info cards**: Portuguese or English. This is the language the card leaves the write with; you can switch later on the console itself (Options > Language).

### Cover database

Covers are not inside the program. They live in a **cover database**: `.mgrcapas` files, one per console and style, already converted to the console's format.

- **Download or update the database**: downloads the files and checks each one by SHA-256.
- **Use a folder on the computer…**: uses a folder of yours that already holds the `.mgrcapas` files.
- **Back to the default folder**: returns to the database downloaded by the program.
- **Preferred region**: when a game has covers from more than one region, which comes first.

## 4. Console pages

![Mega Drive page, Box style](imagens/app-en/04-md-box-en.png)

Each page lists that console's games on the card, with name, region, size, whether it has a **Box** and a **Cart** image, how many **cheats** and the folder.

At the top:

- **Read the card**: reads the card's games again.
- **Add games…**: pick ROMs on the computer; they enter the list marked "to copy" and go to the console's folder when you write.
- **Fetch cheats**: looks for cheats for the games on the page that have none yet (section 6).
- **Search:** and the filter (All, No box, No cart, No cheats, To copy, With a problem) narrow the list.

### The right panel: cover and info card

Select a game. The panel shows the cover as the console will show it, and the info card.

- **Box / Cart**: switches between the **box** and the **cartridge**. These are the two styles the console menu offers in Options > Cover type; every game keeps one image for each style.
- Under the image the program says **where it comes from**: the database, the card (the one already written), yours (uploaded by you) or no image.
- **Choose another…**: opens the other database images for the same title (other regions, other versions) and lets you search for another name.
- **Upload image…**: uses an image from your computer; the program converts it to the console's format.
- **Remove image**: the game gets no image in that style.
- **Back to default**: undoes your choice and returns to the image the cover database picks for the game, even if the card already has another one written.
- **View cheats…**: shows the game's cheats.
- **Drop from list**: removes a game you added and have not written yet. The program **does not delete** games already on the card.

![Mega Drive page, Cart style](imagens/app-en/04-md-cart-en.png)

![Choosing another cover](imagens/app-en/09-escolher-capa-en.png)

Which image wins, strongest first: **your choice**; the image **already on the card**; the **best one in the database**; no image.

The info card already on the card is kept when the language does not change. New games, games without a card and games that just got cheats receive a new card, built from the database's data.

### Master System, 32X and NES

![Master System page](imagens/app-en/05-sms-box-en.png)

![32X page](imagens/app-en/06-32x-box-en.png)

![NES page](imagens/app-en/08-nes-box-en.png)

They work like the Mega Drive page. Master System and NES have no cheats (the cartridge does not apply them).

## 5. Sega CD page

The Mega EverDrive Pro only opens a CD game with the BIOS of its region in `MEGA/bios` on the card. Without it the console shows "CD-bios not found". So that no game is left out, the Manager asks for the **three BIOS files** (USA, Europe and Japan) and the page stays locked until they are written and verified. If a wrong file was already in a BIOS slot, it goes to the backups folder before being replaced.

![Sega CD page asking for the BIOS files](imagens/app-en/02-sega-cd-bios-en.png)

1. Click **Select the BIOS files…** and pick your files (you can select all three at once). The program recognises each region (USA, Europe, Japan) by content, not by file name, and tells you what cannot be used as a CD BIOS.
2. Click **Write to the card and check**. The program writes `mcd-us.bin`, `mcd-eu.bin` and `mcd-jp.bin` to `MEGA/bios`, reads them back and compares. No other file on the card is touched.
3. With all three verified, the game list appears.

![Sega CD page, disc cover](imagens/app-en/07-cd-cart-en.png)

In the program CD games are treated as CDs: **one line per game**, and the second cover style is the **Disc**. On the card they stay as the console expects: one folder per game, with the `.cue` and `.bin` inside.

**Add games…** accepts:

- `.cue` (with the `.bin` files beside it): copied into a folder named after the game;
- `.chd`: converted to **bin + cue** on the computer before entering the list. The program asks where to keep the result.

Multi-disc games: the files go in the same folder, with the same name and the number at the end (`Night Trap 1.cue`, `Night Trap 2.cue`).

## 6. Cheats

**Fetch cheats** downloads the codes from libretro-database for the **Mega Drive, 32X and Sega CD** games that have none yet and prepares each game's `MEGA/gamedata/<game file>/cheats.txt`. The `cheats.txt` files already on the card are **not replaced**.

On the console: A on the game, **Cheats**, switch on the ones you want and start the game.

## 7. Themes page

![Themes page](imagens/app-en/10-temas-en.png)

On the left are the **card's themes**. The program does not delete themes.

- **Import .bgr…**: adds `.bgr` themes you have on the computer to the list.
- **Drop new theme**: removes from the list a theme not written yet.

### Theme creator

![Theme creator with a background image](imagens/app-en/11-temas-imagem-en.png)

1. **Name**: up to 23 letters, no accents (it is the name shown in the console's theme list).
2. **Background image** (optional): any image; the program fits it to the console's screen (320×224) and reduces the colours.
3. **Colours**: background, bars, file text, selected item, folder text and messages.
4. **Header, Footer and File list**: the style each part is drawn in.
5. **Background scroll**: horizontal and vertical, from -128 to 127 (0 = still).
6. **Create theme** puts the theme on the list for the next write. **Save .bgr to the computer…** only keeps the file.

The preview is approximate: the console uses the menu's font.

## 8. Write page

![Write plan](imagens/app-en/13-gravar-plano-en.png)

1. **Prepare plan**: the program builds everything (menu, cover packages `box.pak` and `cart.pak`, folder cards, cheats, themes, games to copy) and shows the list of files it will create or replace, with sizes. Nothing is written yet.
2. **Write to the card**: asks for confirmation, writes and **verifies every file** by reading it back. The menu (`megaos.dat`) is written last.
3. Whatever was replaced goes to the **backups folder** on the computer (File > Open the backups folder), along with an `alteracoes.json` listing what changed. Cover packages (`.pak`) are not backed up, because the program rebuilds them.

If the card is swapped or changed after the plan, the program asks you to prepare it again.

## 9. The menu on the console

![Root](imagens/menu-raiz.png)

| Button | Does |
|---|---|
| D-pad | moves in the list; left and right switch page |
| **A** | opens the folder, or the game menu |
| **B** | goes back |
| **C** | Main menu (Options, Device info, Diagnostics, About) |
| **START** | starts the last game |

- **Root**: **Favourites** (star) and **Recents** (clock) always sit at the top. A on them opens the list. The console folders show a picture of the console and the number of games.
- **Game list**: the cover and info card appear to the right of the selected game. Long names scroll by themselves.

![Box and Cart](imagens/menu-box-cart.png)

### Game info card

![Info cards](imagens/menu-fichas.png)

| Line | Content |
|---|---|
| 1 | genre |
| 2 | publisher and year |
| 3 | region and number of cheats |
| 4 | size and number of players |

### Game menu (A on a game)

Start Game, Cheats, Game Data, Rom Info, Configure, **Add favorite / Del favorite** and File Ops. On a Sega CD game you get **Open Folder** and **Add favorite**. Opened from the Favourites list, the same menu is used to remove a favourite.

## 10. Options (Main menu > Options)

A single list, in three blocks separated by a blank line:

1. In-Game Menu, Reset To Menu, Cheats, MegaKey, in-game shortcuts.
2. SMS BIOS, SMS YM2413, swap SMS controllers, expansion unit, Mega-CD options.
3. **Cover type** (Box or Cart), **Themes**, **Language** (Portuguese or English), file sorting, notices, set clock, **Controller test**.

The items in bold belong to MGR Drive OS; the others are the official menu's.

**Themes**: the list is paged; A applies the theme at once and the list stays open; B leaves.

**Controller test**: starts a test program that shows every pressed button on screen.

## 11. Going back to the official menu

The official menu is the file `MEGA/megaos.dat` from the Krikzz package. To go back:

1. take the `megaos.dat` the Manager kept in the backups folder on the first write, or the one from the official v26.1206 package;
2. copy it over `MEGA/megaos.dat` on the card.

The `MEGA/mgr` folder can stay: the official menu does not use it. Your saves and games are not touched.

## 12. Troubleshooting

| What happens | What to do |
|---|---|
| A Sega CD game shows "CD-bios not found" | Write the three BIOS files from the Sega CD page (section 5). |
| The menu shows no covers | Check Options > Cover type and that the write finished without errors; the game may have no image in the database (use Upload image…). |
| The program refuses the card | The card must be FAT32. |
| Another game's cover | Use **Choose another…** and search for the right name. |
| Black screen on an SG-1000 game | The cartridge is not compatible with SG-1000, with the official menu too. |
| A cheat does not work on Master System or NES | The cartridge does not apply cheats on those systems. |
| I cannot open the menu during a Sega CD game | The cartridge has no in-game menu for CD. Use the console's Reset with "Reset To Menu" on. |
| I want to undo a write | The replaced files are in the backups folder (section 8). |
| Windows blocks the program | That is SmartScreen: "More info" > "Run anyway". Check the file's SHA-256 against the release's `SHA256.txt`. |
