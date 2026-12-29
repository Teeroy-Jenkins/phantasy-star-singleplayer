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

![Choosing a folder or the installer for Ephinea, and files for Phantasy Star I to IV](pictures/extras.png)

## How to install

1. Download `PSSP-Patcher-1.0.3.zip` and unpack all of it.
2. Start `PSSP Patcher.exe`. Windows may warn you, because the program isn't signed: choose "More info", then "Run anyway".
3. Choose your disc image and a folder, then "Install PSSP". (or optionally look through the advanced tab first)

The first install with Survivors of Ragol takes about 15 minutes on a fast PC and an hour or more on a slow one,
because its art is made on your PC.

Your files are only read, never changed, a new ISO is generated. The patcher does not go online.

## What PSSP changes

[Always in it](#always-in-it) · [What you can turn off](#what-you-can-turn-off) · [With Ephinea](#with-ephinea) ·
[With Phantasy Star I to IV](#with-phantasy-star-i-to-iv) · [Co-op version](#co-op-version) · [Bug fixes](#bug-fixes)

### Always in it

**Playing alone**

- Hard, Very Hard and Ultimate also open at level 20, 40 and 80. Beating the final boss still works too.
- Your weapon stays equipped when you die.
- Grinders, materials and slot items stack to 99. Scape Dolls stack to 99 in the bank.
- A shared bank for all your characters: hold R while you talk to the bank counter.
- Holiday items drop all year, from any enemy or box.
- **Hardcore:** a second account where a character has one life. No hospital, and a dead character can only be deleted.
- PSSP's characters are kept apart from those of other versions of PSO.

**On the screen**

- An HP bar for the enemy you target. For De Rol Le and Barba Ray it shows the shell or mask first.
- Rare items on the floor show as a yellow dot on the radar.
- In 2-player split-screen, the status windows use the empty space at the top and bottom.

**Shops, weather and techniques**

- Better odds at the tekker, with a specialty for Redria (Handgun) and Yellowboze (Saber). He no longer asks whether to equip an item.
- The tool shop always sells Antidote and Antiparalysis.
- Freeze specials and Gibarta work more often in Ultimate, and Gibarta casts as fast as Gizonde.
- Heavier rain in Forest 2 and at Gal Gryphon, and rain in the Mountain area.

### What you can turn off

Everything here is on by default and has its own switch in the patcher:

![The Advanced tab with its seven switches](pictures/advanced.png)

**Single player balance**

- XP x5, and x7 in Ultimate.
- Bigger level-ups: ATP x1.8, MST x1.6, HP and DFP x1.3, EVP x1.2, ATA x1.1. LCK grows with your level too.
  The stat limits rise with them, so there is as much room for materials as before.
- Enemies have less HP (x0.8), hit harder (ATP x1.2) and more often (ATA x1.1), and have less luck. Bosses keep their normal ATP.
- You run 20% faster, attack and cast 40% faster, and go from walking to running in half the time.
  Normal enemies are 20% faster too.
- The Photon Blast gauge fills twice as fast.

**Boosted drop rates**

- Rare items x4, rare enemies x6, Photon Drops x6, meseta x2.
- Better common weapons: a tier higher, more grinds, more specials, more bonuses, and Hit far more often.
- Better common armor and barriers, with more slots.
- The tekker always raises a weapon's bonuses, by 5% or 10%, also on rare weapons.

**Simplified MAG feeding**

- Each item raises one stat: Mates POW, Fluids MIND, Antidote, Antiparalysis and Sol Atomizer DEX, Moon and Star Atomizer DEF.
- MAGs gain four times as much, and IQ and Synchro always go up.
- They are hungry again after one minute instead of three and a half.

**Modern controls**

- The right stick turns, raises and lowers the camera, and you run where it points. It no longer swings around when you stand still.
- Lock on by clicking the right stick. Flick it to switch targets. When the enemy dies, the lock moves to the next one.
- The left stick click puts the camera behind you.
- Six more palette slots: hold L, or L and R. Set them in Customize. Photon Blasts are on L and R together.

**Widescreen**

- A real 16:9 picture that shows more at the sides. Nothing is stretched or cut off.
- Your status, the palette, the radar and the menus sit at the edges of the screen.

**Added quests**

- 74 quests that could only be played online, sorted into categories in the guild. Episode 2 gets a guild list for the first time:
  - Maximum Attack 1, 2, 4th Stage and E, and To the Deepest Blue
  - Towards the Future, Respective Tomorrow, The East Tower and The West Tower
  - Endless Nightmare #1 to #4, Mop-up Operation #1 to #4, Sweep-up Operation #1 to #9, Phantasmal World #1 to #4
  - 33 Government quests, the online story, which open one after the other
  - Gallon's Shop
- Gallon's Shop trades Photon Drops for Photon Spheres, **ES weapons** of all 30 types with a name you choose, and
  **Decoctions**, which undo your Power, Mind, Evade, Def and Luck Materials. With 300 shop points you get a wall for your class.
- Quests with a long opening talk ask whether to skip it.

**Survivors of Ragol** (needs Ephinea)

- A quest that starts **Ragol Survivors**, a complete survivor-like with PSO's classes, weapons, enemies and bosses.
- What you earn in it becomes gifts from Dr. Montague for your PSO character. The quest opens at level 20, or when you have beaten Normal.

### With Ephinea

- **78 added items**, most of them from Blue Burst: 23 weapons, 10 armors, 4 barriers, 23 units, 3 MAGs, 13 MAG cells and 2 tools.
  EXCALIBUR, KUSANAGI, HEAVEN STRIKER, LAME D'ARGENT, V101 and more, with their effects and set bonuses.
- **Your Section ID is your theme.** In Very Hard and Ultimate, Viridia, Skyly and Oran drop what hunters need, Purplenum, Greenill
  and Redria what rangers need, Pinkal, Bluefull and Whitill what forces need, and Yellowboze a bit of everything.
- **Sealed items** open by defeating enemies, with a fifth of Blue Burst's numbers: LAME D'ARGENT becomes EXCALIBUR after 2,000.
- **Every rare MAG** can be reached: nine new cells turn a level 50 MAG into one, and they drop on Hard.
- **Dr. Montague** stands next to the shops in Episode 1. Give him rare items you don't need and he gives you a gift box for each.
  For a Photon Sphere he adds 10% Hit to a weapon.
- **Sonic, Knuckles and Tails costumes**, hidden in holiday items. They change how your character looks.
- The **Tome of Expert Techniques** turns into a technique disk, most of them level 15 to 30.
- Ephinea's sound plays when a rare item drops.

### With Phantasy Star I to IV

- **Tales of Algol:** Lutz comes to Pioneer 2 and lets you play all four games, each with its own saves. When you leave a game, PSO starts again.
- Start all four and he gives you a MAG in one of 18 colors. The quest opens when you have beaten the Dragon.

### Co-op version

**(EXPERIMENTAL) Co-op version:** Allows for a server-free online co-op(p2p) experience with room codes. It is experimental and only works in xemu.
Up to 4 players can play together, with everything above.

- Everyone has a room with a 5-digit code. A friend types your code at the lobby counter. There is no server to set up.
- Everyone gets their own drops, by their own Section ID, and the full XP for every enemy on their floor.
- The added quests can be played together. Survivors of Ragol, Tales of Algol and PSO's own offline quests are for one player.
- The games connect directly to each other, so the people you play with can see your IP address. It doesn't work on every network,
  mostly not on mobile hotspots.

### Bug fixes

**In PSO**

- Barriers keep their DFP bonus.
- Foie, Rafoie, Barta, Gibarta and Megid aim where they should.
- The left stick moves you in every direction, not only in eight.
- The raindrops can be seen.
- Playing online no longer puts your things at risk. PSO took your meseta and the items you weren't wearing when the game was closed
  or crashed, and could reset the character. PSSP always saves everything.

**In the added quests**

- Quests put your story progress and your warps back as they were when they end.
- Towards the Future: the portal after Vol Opt leads to the Ruins, and "Level 3 Clear" appears.
- Maximum Attack 2 no longer crashes offline when it sends its score.
- Sweep-up Operation #1 no longer freezes, and Government 4-1 and 7-2 give their rewards.

**In co-op**

- All players see the same enemy HP, and hits no longer get lost. Your own HP is always shown to the others.
- Someone joining no longer mixes up items or wipes what lies on the floor.
- Rooms reconnect or open again by themselves. When the host leaves, everyone else plays on.
- Being refused a game takes you back to the lobby instead of locking the game up.

### Where does it drop?

`Rare drops.html` in the download shows where every rare item drops, by Section ID and difficulty. It is also on the
[release page](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/releases/latest) as `PSSP-Rare-Drops.html`.
Download it and open it in your browser. The patcher also saves a list of the added items next to your game.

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
