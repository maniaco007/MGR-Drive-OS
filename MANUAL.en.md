# MGR Drive OS manual

**Version 1.1.0** · [Português](MANUAL.md) · A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project

This manual has two parts: the **Manager** (the computer program, sections 2 to 8) and the **menu on the console** (sections 9 to 12).

## 1. Before you start

- MGR Drive OS is the official **Mega EverDrive Pro** menu, modified. It was built on firmware **v26.1206** and tested on a cartridge running that version: if yours is older, update it from the Krikzz website before installing.
- **Install the official firmware before, not after.** Krikzz's `.efu` package puts the original menu back on the card. If you installed or reinstalled it afterwards, open the Manager and write again (section 8). Do not format the card.
- **New or empty card**: there is nothing to download. The Manager ships the `MEGA` folder files of the official v26.1206 firmware and creates the whole folder when it writes (section 8).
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

The other looks in the **Theme** menu (the other screens in this manual use Night):

![Light theme](imagens/app-en/14-tema-claro-en.png)

![Mega Drive theme](imagens/app-en/14-tema-mega-en.png)

![CRT screen theme](imagens/app-en/14-tema-tela-en.png)

**Help > About** shows the program's version and where each part comes from.

![About window](imagens/app-en/20-sobre-en.png)

## 3. System page

![System page with the card read](imagens/app-en/03-sistema-en.png)

On this screen and on others in this manual the "card" is a folder on the computer, built from scratch by the program for the rehearsal; with a real card the first line of the report shows the format and the free space.

### SD card

Pick the card's drive letter in the list (or **Browse…** to point at a rehearsal folder on the computer) and click **Check card**. The report shows:

- the **format** and block size. FAT32 is right; exFAT and FAT16 get a warning; other formats are refused;
- the **free space**;
- the **menu on the card** (MGR Drive OS and its version, or the official menu);
- the **Sega CD BIOS**: all three verified, or which one is missing;
- how many **games** and **themes** were read.

### MGR Drive OS on the card

- **Install or update the system and the menu**: when ticked, writing puts on the card the `MEGA` folder of the official v26.1206 firmware (only the files that are missing or different; whatever is replaced goes to the backup), the MGR Drive OS `MEGA/megaos.dat` and the `MEGA/mgr` folder. Unticked, the program only handles covers, info cards, cheats and themes.
- **Card without the `MEGA` folder**: the report says so and the system goes in on the write anyway, with the four themes of the official package. You do not need to download the Krikzz package.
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
- **Add games…**: pick ROMs on the computer; they enter the list in green, with an arrow in the folder column, and go to the card when you write.
- **Add folder…**: pick a folder on the computer. The program reads the folder and its subfolders and adds every game of that console to the list. Compressed files (`.zip`, `.7z`, `.rar`) are left out: the program does not unpack.
- **Fetch cheats**: looks for cheats for the games on the page that have none yet (section 6).
- **Search:** and the filter (All, No box, No cart, No cheats, To copy, With a problem) narrow the list.

### Name and folder of the games added through the program

The **Games added through the program** row sits on each page and applies to that console only. You can, for example, use a flat list on the 32X and region folders on the NES.

- **Folders as in the source**: with **Add folder…**, the computer's subfolders are repeated inside the console's folder (`Mega Drive/USA/…`, `Mega Drive/Japan/…`). The part of the path that is the same for every game is left out: if you pick the top folder of a downloaded collection, its wrapper folder (`Collection Name (2021)`) does not go to the card.
- **Flat list**: every game straight in the console's folder.
- **One folder per region**: `USA`, `Europe`, `Japan`, `Brazil` or `Other`, from the region in the file name.
- **Clean the names**: removes what is in parentheses and brackets (region, revision, languages) and moves the article to the front. `Addams Family, The (USA).md` becomes `The Addams Family.md`. If two games would end up with the same name, the one from the preferred region (System page) gets the clean name and the other keeps its tags.

![Computer folder in the list, as in the source](imagens/app-en/15-md-pasta-en.png)

![The same folder with clean names and one folder per region](imagens/app-en/16-md-regiao-en.png)

Changing an option immediately redoes the name and folder of the games still in the queue. Games **already on the card are never moved or renamed**, because saves and favourites depend on the name. The cover, info card and cheats of a queued game are looked up by the file's original name.

### The right panel: cover and info card

Select a game. The panel shows the cover as the console will show it, and the info card.

- **Box / Cart**: switches between the **box** and the **cartridge**. These are the two styles the console menu offers in Options > Cover type; every game keeps one image for each style.
- Under the image the program says **where it comes from**: the database, the card (the one already written), yours (uploaded by you) or no image.
- **Choose another…**: opens the other database images for the same title (other regions, other versions) and lets you search for another name.
- **Upload image…**: uses an image from your computer; the program converts it to the console's format.
- **Remove image**: the game gets no image in that style.
- **Back to default**: undoes your choice and returns to the image the cover database picks for the game, even if the card already has another one written.
- **Edit cheats…**: shows, creates and changes the game's cheats (section 6).
- **Drop from list**: removes a game you added and have not written yet. The program **does not delete** games already on the card.

![Mega Drive page, Cart style](imagens/app-en/04-md-cart-en.png)

![Choosing another cover](imagens/app-en/09-escolher-capa-en.png)

Which image wins, strongest first: **your choice**; the image **already on the card**; the **best one in the database**; no image.

The info card already on the card is kept when the language does not change. New games, games without a card and games that just got cheats receive a new card, built from the database's data.

### Master System, 32X and NES

![Master System page](imagens/app-en/05-sms-box-en.png)

![32X page](imagens/app-en/06-32x-box-en.png)

![NES page](imagens/app-en/08-nes-box-en.png)

The same pages in the Cart style:

![Master System page, Cart style](imagens/app-en/05-sms-cart-en.png)

![32X page, Cart style](imagens/app-en/06-32x-cart-en.png)

![NES page, Cart style](imagens/app-en/08-nes-cart-en.png)

They work like the Mega Drive page. Master System and NES have no cheats (the cartridge does not apply them).

## 5. Sega CD page

The Mega EverDrive Pro only opens a CD game with the BIOS of its region in `MEGA/bios` on the card. Without it the console shows "CD-bios not found". So that no game is left out, the Manager asks for the **three BIOS files** (USA, Europe and Japan) and the page stays locked until they are written and verified. If a wrong file was already in a BIOS slot, it goes to the backups folder before being replaced.

![Sega CD page asking for the BIOS files](imagens/app-en/02-sega-cd-bios-en.png)

1. Click **Select the BIOS files…** and pick your files (you can select all three at once). The program recognises each region (USA, Europe, Japan) by content, not by file name, and tells you what cannot be used as a CD BIOS.
2. Click **Write to the card and check**. The program writes `mcd-us.bin`, `mcd-eu.bin` and `mcd-jp.bin` to `MEGA/bios`, reads them back and compares. No other file on the card is touched. On a new card, with no `MEGA` folder, the program creates `MEGA/bios` in this step; the rest of the system goes in on the Write page.
3. With all three verified, the game list appears.

![Sega CD page, box cover](imagens/app-en/07-cd-box-en.png)

![Sega CD page, disc cover](imagens/app-en/07-cd-cart-en.png)

In the program CD games are treated as CDs: **one line per game**, and the second cover style is the **Disc**. On the card they stay as the console expects: one folder per game, with the `.cue` and `.bin` inside.

**Add games…** and **Add folder…** accept:

- `.cue` (with the `.bin` files beside it): copied into a folder named after the game;
- `.chd`: the Mega EverDrive Pro does not open CHD, so the program converts it to **bin + cue** on the computer before adding the game to the list. It tells you how many games will be converted, asks for the computer folder where the result is kept (prefer one outside the collection folder) and shows the current game and the MB written so far in the bar. Each game takes from seconds to a few minutes and uses the size of the CD. You can cancel.

![Notice before converting the CHD games](imagens/app-en/19-chd-aviso-en.png)

Multi-disc games: the files go in the same folder, with the same name and the number at the end (`Night Trap 1.cue`, `Night Trap 2.cue`). In the source, the program reads as one game both `Game (Disc 1)` and `Game (Disc 2)` and `Game 1.cue` and `Game 2.cue` inside the `Game` folder. The `(Disc 1)`, `(Disc 2)` discs may also be in a folder each.

Collection with the same game twice: if the folder has the game as `.chd` and also as bin + cue, the `.chd` is left out and nothing is converted for no reason. If the same bin + cue game is in two subfolders, the one closer to the top goes in. The message box says how many were left out.

## 6. Cheats

**Fetch cheats** downloads the codes from libretro-database for the **Mega Drive, 32X and Sega CD** games that have none yet and prepares each game's `MEGA/gamedata/<game file>/cheats.txt`. Fetching **does not replace** the `cheats.txt` files already on the card.

Cheat names follow the **program's language** (Language menu) at the time of fetching: in English they are kept as in the source; in Portuguese the most common ones are translated and the others stay in English. If you change the language before writing, click **Fetch cheats** again. To change the language of a `cheats.txt` already on the card, keep a copy, delete the file, read the card again and fetch once more; that game's switched-on cheats and edits are lost.

A big list means hundreds of small files. If the connection fails, the program retries by itself; if it drops for good halfway, the cheats that already arrived stay in the list and a notice says at which game it stopped. Click **Fetch cheats** again to go on: what was already downloaded is not downloaded again.

**Edit cheats…**, in the right-hand panel, opens the 16 cheat slots of the selected game (the cartridge's limit). It works for Mega Drive, 32X and Sega CD.

- Type the **name** (up to 20 letters; accents are removed) and the **code**. Game Genie (`AX2T-AA8Y`) and 16-bit RAW (`FFFE12:0009`) are accepted. 8-bit codes (`FFFE12:09`) do not fit in the cartridge's file.
- **On** leaves the cheat already ticked on the console.
- **▲ ▼** change the order and **✕** deletes the slot.
- **Paste copied codes**: copy the text of a site with the names and codes (Ctrl+C) and click the button. The cheats go into the free slots, switched off. A cheat with several codes uses one slot per code and only goes in whole.
- In red, what stops you from saving (wrong code format, name or code missing). **Repeated code** is only a warning.
- **Save** keeps the edit in the program. It goes to the card with **Write to the card**, shows in the plan as **Edited cheats**, and the old file stays in the backup. If the game's cheats change on the card before that (on the console, for example), the program drops the edit and says so in the messages.

The program checks how the code is written, **not whether it works in the game**: the code must be for the same region and version as your file.

![A game's cheats](imagens/app-en/18-cheats-en.png)

On the console: A on the game, **Cheats**, switch on the ones you want and start the game.

## 7. Themes page

![Themes page](imagens/app-en/10-temas-en.png)

On the left are the **card's themes**. The program does not delete themes.

- **Import .bgr…**: adds `.bgr` themes you have on the computer to the list.
- **Drop new theme**: removes from the list a theme not written yet.

Below are the **themes in the program**: 60 ready-made themes that ship with the Manager.

- **Put the selected ones on the card** and **Put all on the card**: the themes go in on the next write. A theme the card already has under the same name is not replaced.
- **Open in the creator**: loads the theme's image, colours, styles and scroll into the creator, so you can change it and create your own theme under another name. The font goes back to the default: pick another one if you want.

### Theme creator

![Theme creator with a background image](imagens/app-en/11-temas-imagem-en.png)

1. **Name**: up to 23 letters, no accents (it is the name shown in the console's theme list).
2. **Background image** (optional): any image, any size. The program resizes it to the console's screen (320×224) and converts it to the 16 colours the menu accepts.
3. **Image fit**: **Fill** (covers the whole screen and crops the excess), **Fit whole** (the whole image, with borders in the background colour) or **Stretch**. An image already in the menu's format goes through unchanged.
4. **Font**: Menu default, Bold with shadow, Thin, Outlined, or **Other**, to use your own 128×64 paletted PNG in the megatheme font format.
5. **Colours**: background, bars, file text, selected item, folder text, messages and font shadow (used by the fonts with a shadow or outline).
6. **Header, Footer and File list**: the style each part is drawn in.
7. **Scroll H and V**: background scroll, horizontal and vertical, from -128 to 127 (0 = still). The speed is the value divided by 8, in pixels per frame. A negative H value moves the background to the left.
8. **Create theme** puts the theme on the list for the next write. **Save .bgr to the computer…** only keeps the file.

![Theme created and placed on the list](imagens/app-en/12-temas-criado-en.png)

The preview shows the MGR Drive OS menu as it looks on the console: the list on the left, the cover of the selected game (in the Box or Cart style in use in the program) and the info card in its frame, with the chosen font, colours and fit. The background scrolls in the preview as in the theme, including themes opened in the creator that have one speed per strip of the screen. The cover comes from the cover database; without the database on the computer, the preview shows only the place of the image.

## 8. Write page

![Write plan](imagens/app-en/13-gravar-plano-en.png)

1. **Prepare plan**: the program builds everything (menu, cover packages `box.pak` and `cart.pak`, folder cards, cheats, themes, games to copy) and shows the list of files it will create or replace, with sizes. Nothing is written yet.
2. **Write to the card**: asks for confirmation, writes and **verifies every file** by reading it back. The menu (`megaos.dat`) is written last.
3. Whatever was replaced goes to the **backups folder** on the computer (File > Open the backups folder), along with an `alteracoes.json` listing what changed and, if the write stopped halfway, the reason. Cover packages (`.pak`) are not backed up, because the program rebuilds them.

If the card is swapped or changed after the plan, the program asks you to prepare it again.

### New card

![Write plan on a new card](imagens/app-en/17-cartao-novo-plano-en.png)

On a card without the `MEGA` folder, the plan starts with the **System** rows: the `MEGA` folder files of the official v26.1206 firmware, which ship inside the program. Then come the menu, the themes and the games. The Sega CD BIOS files do not ship with the program: write yours on the Sega CD page.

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
- **Order**: Road Rash, Road Rash II and Road Rash 3 appear in that order, and 2 comes before 10. Folders with more than 2,560 items keep the cartridge's original order.

![Box and Cart](imagens/menu-box-cart.png)

### Game info card

![Info cards](imagens/menu-fichas.png)

| Line | Content |
|---|---|
| 1 | genre |
| 2 | publisher and year |
| 3 | region and number of cheats (the slots used in the game's cheat list; a two-code cheat uses two) |
| 4 | size and number of players |

### Sega CD

A CD game's folder shows the box or the disc cover, and so does the `.cue` file inside it. The info card gives the number of discs. In the root, the **Sega CD** folder counts one game per disc.

![Sega CD game in the menu](imagens/menu-sega-cd.png)

#### Returning to the menu from inside the game (new in 1.1.0)

With the Sega CD game running, **hold Down + A + B + C on controller 1 for almost a second** and let go. The console goes back to the cartridge menu, and from there you can open another game, CD or cartridge.

- It is like pressing Reset: **save in the game first**, because anything unsaved is lost.
- Works with 3 and 6-button pads, wired or wireless. Start was left out because it switches some wireless pads off.
- The BIOS files on the card are the same as ever. The menu adds the shortcut to the copy it loads for the game; the file on the card does not change.
- When opening a CD game, the menu now also clears what the previous game left switched on in the console, which could stop the next one at the BIOS screen or on a black screen.

**When it does not respond:** while the game has the video interrupt switched off (some movies), wait for that part to end. **MD+** and **CD 32X** games do not have the shortcut. In those cases use the console's Reset with "Reset To Menu" on.

**Coming from an earlier version:** open Manager 1.1.0, read the card, leave **Install or update the system and the menu** ticked, prepare the plan and write. Just opening the new Manager does not change the card.

**32X games:** the same shortcut is in development and does not work in this version yet.

### Game menu (A on a game)

Start Game, Cheats, Game Data, Rom Info, Configure, **Add favorite / Del favorite** and File Ops. On a Sega CD game you get **Open Folder** and **Add favorite**. Opened from the Favourites list, the same menu is used to remove a favourite.

- **Start Game**: left or right turns the item into **Start Mode-A**. In Mode-A the cartridge behaves like a single-game cartridge: from then on the console powers up straight into that game. To leave it, power the console on while holding **C**. It is a feature of the official menu.
- **Game Data**: opens that game's folder in `MEGA/gamedata`, with the files the cartridge keeps for it, such as `cheats.txt`.

## 10. Options (Main menu > Options)

A single list, in three blocks separated by a blank line:

1. In-Game Menu, Reset To Menu, Cheats, MegaKey, in-game shortcuts.
2. SMS BIOS, SMS YM2413, swap SMS controllers, expansion unit, Mega-CD options.
3. **Cover type** (Box or Cart), **Themes**, **Language** (Portuguese or English), file sorting, notices, set clock, **Controller test**.

The items in bold belong to MGR Drive OS; the others are the official menu's.

**Cover type**: A switches between **Box** and **Cart** (the cartridge; on Sega CD, the disc). It applies to every console and is saved on the card.

**Themes**: the list is paged; A applies the theme at once and the list stays open; B leaves.

**Language**: A switches the menu to the other language and the notice "Power the console off and on" appears. The change only takes effect after **turning the console off and on** (Reset is not enough). The theme and the cover type stay the same. Do not turn the console off before the notice appears: at that moment the menu is rewriting its own file. If power fails right then, write the menu again with the Manager.

### Controller test

A test program that comes with MGR Drive OS. It shows the controller on each port, drawn from photos of the real ones, and lights up in blue every pressed button. It tells whether the console is reading the pad as **3 or 6 buttons** (wireless ones included), whether a button fails and whether both ports answer.

**Open:** Main menu (C) > Options > **Controller test**, the last item. The test starts at once. The Manager writes the test program to `MEGA/mgr/teste-controle.md` together with the menu.

**Coming from an earlier version:** the new artwork belongs to 1.1.0. Open Manager 1.1.0, read the card, leave **Install or update the system and the menu** ticked, prepare the plan and write: `MEGA/mgr/teste-controle.md` shows up as **update**.

**Leave:** use the **In-Game Menu** combination (with "In-Game Menu" on in Options) or the console's Reset (with "Reset To Menu" on). The test becomes the "last game": START in the menu opens the test again.

![3-button pad: right, B and Start pressed](imagens/controle-3-botoes.png)

![6-button pad: left, A and Y pressed](imagens/controle-6-botoes.png)

**One pad connected**, on either port: its drawing fills the screen. **Two pads:** both sit side by side, port 1 on the left and port 2 on the right, and each one lights up only its own buttons. **None:** the drawing goes dim. Plugging or unplugging a pad while the test is open rearranges the screen by itself, in under a second.

![6-button pad on port 1 with everything pressed, and a 3-button pad on port 2 with B and Start](imagens/controle-6-todos.png)

![A single pad, on port 2: right, B and Z pressed](imagens/controle-porta-2.png)

The test's own text is in Portuguese in both menu languages: `Vazia` = empty port, `botões` = buttons, `Segure A+B+C por 3 segundos para trocar o modelo` = hold A+B+C for 3 seconds to switch the model.

| On screen | What it is |
|---|---|
| `1` and `2`, at the top | the ports, with the type read right now: `Vazia` (none), `3 botões` or `6 botões` |
| `Sega` or `8BitDo M30` | the model of the drawing in use on that port |
| Controller drawing | every pressed button turns blue, glows and sinks in its place |
| Button row | D-pad, A, B, C, X, Y, Z, `S` (Start) and `M` (Mode); blue is pressed, grey is released |
| Number row | the port's 8 raw reads in each frame, in hexadecimal |
| `Segure A+B+C por 3 segundos para trocar o modelo` | switches that pad's drawing by hand |

**The drawing follows the pad.** It switches by itself to the 3-button or the 6-button one when the type read changes (in under a second). Holding A+B+C for 3 seconds switches that pad's drawing by hand, in this order: Sega 3-button, Sega 6-button, 8BitDo M30. Only the image changes; the buttons are read the same way.

![The 8BitDo M30 drawing: down, C, X and Mode pressed](imagens/controle-m30.png)

**How to read the number row.** The console reads the pad 8 times per frame, toggling one signal of the connector (TH). Each read is two digits, one in white and the next in grey. On a 3-button pad the reads repeat in pairs (`67 13 67 13 67 13 67 13`). On a 6-button pad the **sixth read ends in 0**: that is how the pad identifies itself. The seventh carries X, Y, Z and Mode, and the eighth ends in F (`7B 23 7B 23 7B 20 7D 2F`). If you have a 6-button pad and the sixth read does not end in 0, the console is seeing it as a 3-button pad.

The test was made to work with "In-Game Menu" on: it waits a moment after each frame before reading the pad, so the cartridge's own read does not disturb the 6-button pad's count.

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
| The original menu came back after installing the official firmware | This is expected: Krikzz's `.efu` replaces `MEGA/megaos.dat`. Open the Manager, read the card, prepare the plan and write again. Do not format the card. |
| The program refuses the card | The card must be FAT32. |
| Another game's cover | Use **Choose another…** and search for the right name. |
| Black screen on an SG-1000 game | The cartridge is not compatible with SG-1000, with the official menu too. |
| A cheat does not work on Master System or NES | The cartridge does not apply cheats on those systems. |
| I cannot leave a Sega CD game with the controller | Hold **Down + A + B + C** on controller 1 for almost a second (section 9, Sega CD). The card must have the 1.1.0 menu. In some movies and in MD+ and CD 32X games the shortcut does not respond: use the console's Reset with "Reset To Menu" on. |
| The Down + A + B + C shortcut does not work on 32X | It does not exist for 32X yet; it is in development. Use the console's Reset with "Reset To Menu" on. |
| I want to undo a write | The replaced files are in the backups folder (section 8). |
| Windows blocks the program | That is SmartScreen: "More info" > "Run anyway". Check the file's SHA-256 against the release's `SHA256.txt`. |

---

© 2026 Maniaco Game Room. All rights reserved. Copying, modifying, selling or reverse engineering MGR Drive OS and the Manager is prohibited: see the [licence](LICENCA.md).
