# Phantasy Star Single Player (PSSP)

PSSP is a complete and modular overhaul of **Phantasy Star Online for Xbox** focused around making the game more digestible for a single player to play and progress offline.

Also included(and modular) are many gameplay improvements and QOL changes. (a full list of changes below)

In the ZIP you find the patch executable, it can build PSSP from a copy of **Phantasy Star Online for Xbox** which you will need to source yourself.
There is also the option to include a bunch of content from Episode 4 including Weapons, Armors and MAGs. (This will require a install of Blue Burst, the Ephinea installer can be used if you don't have/want to install Blue Burst)

AI DISCLAIMER: This patcher and the mod itself was made with help from AI tools. 

Click here to download the patcher -> **[Download the patcher](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/releases/latest)**

![The patcher with a PSO disc and both extras added](pictures/install.png)

**A MESSAGE ABOUT SAVE FILES**: Because PSSP adds items and changes how save data is stored, save files from PSSP will only work in PSSP.
PSSP creates two new profiles "Single Player" and "Hardcore" which will allow you to keep your characters for PSSP separate from other versions of PSO on your xbox.

## What you need

- Windows 10 or 11, 64-bit.
- Up to 6.5 GB of free space for the built ISO with everything enabled.
- Your own disc image(ISO) of **Phantasy Star Online for Xbox**. (with or without offline patch works)
- [xemu](https://xemu.app), or an Xbox that runs homebrew.

Optional for additional content (and found automatically when they are in the same folder as the disc image)

- **Ephinea**, the free PC version of PSO. Just the installer is okay too.
- **Phantasy Star I to IV** for Master System and Genesis. (Adds a quest that lets you play all four games)
  (All four are needed, in exactly these versions: Phantasy Star (World) (En) (Sega Ages), II (USA, Europe) (Rev A),
  III (USA, Europe, Korea) (En) and IV (USA).)

## How to install

1. Download `PSSP-Patcher-1.0.2.zip` and unpack all of it.
2. Start `PSSP Patcher.exe`. Windows may warn you, because the program isn't signed: choose "More info", then "Run anyway".
3. Choose your disc image and a folder, then "Install PSSP". (or optionally look through the advanced tab first)

The first install with Survivors of Ragol takes about 15 minutes on a fast PC and an hour or more on a slow one,
because its art is made on your PC.

Your files are only read, never changed, a new ISO is generated. The patcher does not go online.

## What PSSP changes

Always in it:

- You keep your weapon when you die, and grinders, materials and slot items stack to 99.
- An HP bar for enemies, and rare items on the radar.
- A Hardcore account: one life.
- The difficulties also open at level 20, 40 and 80.
- Holiday items all year.

On by default, and each can be turned off:

![The Advanced tab with its seven switches](pictures/advanced.png)

**(EXPERIMENTAL) Co-op version:** Allows for a server-free online co-op(p2p) experience with room codes. It is experimental and only works in xemu.

**Rare drops:** `Rare drops.html` in the download shows where every rare item drops, by section ID and difficulty.
It is also on the [release page](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/releases/latest) as
`PSSP-Rare-Drops.html`. Download it and open it in your browser.

## Problems

Choose "Save the log" in the patcher and add that file to a new
[issue](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/issues). `Guide.txt` in the download has more help,
also about saves. Back up your saves before you switch versions.

## Free, and not for sale

PSSP is a free fan-made project.

Tales of Algol uses the emulator NeoGensPlusGX, with three small changes. Its source code is
`Source-NeoGensPlusGX.zip`, next to the patcher. It's license asks that users keep the two together if you share the patcher elsewhere.

## Credits

PSSP and Ragol Survivors are made by [Teeroy-Jenkins](https://github.com/Teeroy-Jenkins) with the use of AI tools. Other people also contributed to PSO and it's community and helped this project come together:

**The game**

- **SEGA and Sonic Team** made Phantasy Star Online.
- **[newserv](https://github.com/fuzziqersoftware/newserv)** by Martin Michelsen (fuzziqersoftware): file formats, item
  tables, most of the added quest files, and the Xbox versions of the enemy HP bar and rare item radar.
- **[Ephinea](https://ephinea.pioneer2.net)**: Blue Burst's items in English. **Ender** made the Sweep-up Operation quests.
- **Aleron Ives, Fuzziqer and Ralf**: the Bugfix, Deadzone, Gibarta, Rain, Shop, Ice, Common Bank, Decoction, Enemy HP Bar
  and Rare Alert patches. The extra palettes are an idea from Ralf's Palette patch.
- **[pso-decomp](https://github.com/zeroz41/pso-decomp)** by zeroz41: a map of the game's code.
- **The Xbox offline patch** that PSSP's offline accounts are built on. Its maker isn't known yet. If it was you, please open an
  [issue](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/issues), so your name can go here.

**Tales of Algol**

- **XPort and Madmab** for NeoGensPlusGX, and **Charles MacDonald and Eke-Eke** for Genesis Plus GX.

**Survivors of Ragol**

- **[nxdk](https://github.com/XboxDev/nxdk)** by XboxDev and its contributors: the kit it is built with.
- **[SDL](https://www.libsdl.org)** by Sam Lantinga and its contributors: reads the controllers.

**Playing and installing**

- **[xemu](https://xemu.app)**, the Xbox emulator PSSP is tested with.
- **[ntfy](https://ntfy.sh)** by Philipp C. Heckel: the free service the co-op version uses to find rooms.

Phantasy Star Online is a property of SEGA. SEGA is not affiliated with this project.
