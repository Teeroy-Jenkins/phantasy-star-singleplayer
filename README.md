# Phantasy Star Single Player (PSSP)

PSSP is a romhack and a collection of community patches with the goal of overhauling **Phantasy Star Online for Xbox** and focused around making the game more digestible for a single player to play and progress offline.

Also included (and modular) are many gameplay improvements, and QOL changes. (a full list of changes below)

The patcher can build PSSP from a copy of **Phantasy Star Online for Xbox** which you will need to source yourself.
There is also the option to include a bunch of content from Episode 4 including Weapons, Armors and MAGs. (This will require an install of Blue Burst, the Ephinea installer or SEGA's setup of Blue Burst 1.25.11 can be used if you don't have/want to install Blue Burst) 

>AI DISCLAIMER: This patcher and the overhaul/mod itself were made with help from AI tools. 

**[Download the patcher](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/releases/latest)**

![The patcher with a PSO disc and both extras added](pictures/install.png)

**A MESSAGE ABOUT SAVE FILES**: Because PSSP adds items and changes how save data is stored, save files from PSSP will only work in PSSP.
PSSP creates two new profiles "Single Player" and "Hardcore" which will allow you to keep your characters for PSSP separate from other versions of PSO on your Xbox.

## What you need

- Windows 10 or 11, 64-bit.
- Up to 6.5 GB of free space for the built ISO with everything enabled.
- Your own disc image (ISO) of **Phantasy Star Online for Xbox**. (with or without offline patch works)
- [xemu](https://xemu.app), or an Xbox that runs homebrew.

Optional for additional content:

- **Episode 4**, You'll need some source of the Episode 4 files, common sources are: installs of Ephinea, Tethealla or SEGAs last release of BB(Japan 1.25.11).
  Only the installer is needed, but a previously installed game folder will work too.
- **Phantasy Star I to IV**, for Master System and Genesis. Adds a quest that lets you play all four games.
   (All four are needed, in exactly these versions: Phantasy Star (World) (En) (Sega Ages), II (USA, Europe) (Rev A),
   III (USA, Europe, Korea) (En) and IV (USA).)

![Choosing a folder or an installer for the Blue Burst files, and files for Phantasy Star I to IV](pictures/extras.png)

## How to install

1. Download `PSSP-Patcher-1.1.1.zip` and unpack all of it.
2. Start `PSSP Patcher.exe`. Windows may warn you, because the program isn't signed: choose "More info", then "Run anyway".
3. Choose your disc image and a folder, then "Install PSSP". (or optionally look through the advanced tab first)

The first install with Survivors of Ragol takes about 15 minutes on a fast PC and an hour or more on a slow one,
because its art is made on your PC.

Your files are only read, never changed, a new ISO is generated. The patcher does not go online.

## Full list of changes

### Base Changes

- **Hardcore:** a second, optional, account where characters have only one life.
- Hard, Very Hard and Ultimate unlock at level 20, 40 and 80 in offline mode now.
   Beating the final boss still works to unlock difficulties too.
- **Shared Bank** a shared bank for all your characters: hold R while you talk to the bank counter.
- Grinders, materials and slot items stack to 99. Scape Dolls stack to 99 in the bank.
- Your weapon stays equipped when you die.
- Holiday items drop all year, from any enemy or box.
- Better odds at the tekker, with a specialty for Redria (Handgun) and Yellowboze (Saber).
   He no longer asks whether to equip an item.
- The tool shop always sells Antidote and Antiparalysis.
- Freeze specials and Gibarta work more often in Ultimate, and Gibarta casts as fast as Gizonde.
- Heavier rain in Forest 2 and at Gal Gryphon, and rain in the Mountain area.
- An HP bar for enemies.
- Rare items on the floor show as a yellow dot on the radar.
- In split-screen, the UI has been adjusted to fit widescreen.
- PSSP's characters are kept apart from those of other versions of PSO. They can't be moved to or from a Memory Unit.


### Modular Changes

![The Advanced tab with its nine switches](pictures/advanced.png)

**Single player balance**

- Increased experience gains: up to x5, and x7 in Ultimate.
- Bigger level-ups: ATP x1.8, MST x1.6, HP and DFP x1.3, EVP x1.2, ATA x1.1. LCK grows with your level too.
   The stat limits rise with them, so there is as much room for materials as before.
- Enemies have less HP (x0.8), hit harder (ATP x1.2) and more often (ATA x1.1), and have less luck. Bosses keep their normal ATP.
- The Photon Blast gauge fills twice as fast.

**Increased combat speed**

- You run 20% faster, attack and cast 40% faster, and go from walking to running in half the time.
   But watch out! Enemies are quicker too.

**Boosted drop rates**

- Increased Rare Drop Chances: Rare items x4, rare enemies x6, Photon Drops x6, meseta x2.
- Better common weapons: higher tiers, more grinds, more specials, more bonuses, and they have Hit stat more often.
- Better common armor and barriers, with more slots.
- The tekker always raises a weapon's bonuses, by 5% or 10%, also on rare weapons.

**Simplified MAG feeding**

- Each item raises one stat: Mates POW, Fluids MIND, Antidote, Antiparalysis and Sol Atomizer DEX, Moon and Star Atomizer DEF.
- MAGs gain 4x stat XP from feeding and Synchro/IQ gains are always positive.
- MAGs become hungry again after one minute instead of three and a half.

**Modern controls**

- The right stick controls the camera
- Choose how fast it moves under Options > Camera Speed: Slow, Medium, Fast or Very Fast.
- Lock on by clicking the right stick. Flick it to switch targets.
- Six more palette slots: hold L, or L and R. Set them in Customize. Photon Blasts are on L and R together.
- The left stick click puts the camera behind you.

**Widescreen**

- A real 16:9 render. Nothing is stretched or cut off.
- The UI has been arranged to fit a wider screen.

**Added quests**

65 quests which normally could only be played online:

  - Gallon's Shop has some new additions,
      - **Ranger Wall** and the other Walls are obtainable and easier to get.
      - **Decoctions** can undo your Material usage, available at Paganini's Exchange.
      - Paganini will also sell **ES weapons** of all 30 types, for a steep price...
  - Maximum Attack 1, 2, 4th Stage and E, and To the Deepest Blue
  - Towards the Future, Respective Tomorrow, The East Tower and The West Tower
  - Endless Nightmare #1 to #4, Mop-up Operation #1 to #4, Phantasmal World #1 to #4
  - 33 Government quests, and the online story
  - Quests with a long opening text now offer to skip it.


### Optional: PSO Episode 4 Content (Requires Blue Burst files)

- **78 added items:** 23 weapons, 10 armors, 4 barriers, 23 units, 3 MAGs, 13 MAG cells and 2 tools.
   EXCALIBUR, KUSANAGI, HEAVEN STRIKER, LAME D'ARGENT, V101 and more, with their effects and set bonuses.
- **Reworked Section ID themes.** To make room for all the added items, the Rare Drop Table is rearranged with section ID's getting slightly more focused loot pools(Rare Drop Table included with patcher):
    - Hunters: Viridia, Skyly and Oran drop mostly yummy good hunter gear.
    - Rangers: Purplenum, Greenill and Redria drops all the good Ranger items.
    - Force: Pinkal, Bluefull and Whitill give access to some of the best Force gear.
    - Yellowboze has a bit of everything.
- **Sealed items** Adept, LAME D'ARGENT and other sealed items unseal faster.
- **Every rare MAG** can be reached: nine new cells turn a level 50 MAG into iconic evolutions (Sato, Rati, etc.)
- **Dr. Montague** stands next to the shops in Episode 1. Donate rare items to him and he'll give you a gift. (For a Photon Sphere he'll even...)
- **Sonic, Knuckles and Tails costumes**, hidden in holiday items. They change how your character looks.
- **Tome of Expert Techniques**, an item which turns into a random technique disk, level 15 to 30.
- Rare item chime plays when a rare item drops.

**Survivors of Ragol** (needs the Blue Burst files)

- A quest that starts **Ragol Survivors**, a complete survivor-like with PSO's classes, weapons, enemies and bosses.
- What you earn in it becomes gifts from Dr. Montague for your PSO character. The quest opens at level 20, or when you have beaten Normal.

### Optional: Phantasy Star I to IV

- **Tales of Algol:** Lutz comes to Pioneer 2 and lets you play all four games, each with its own saves. When you leave a game, PSO starts again.
- Start all four and he gives you a MAG in one of 18 colors. The quest opens when you have beaten the Dragon.

### Co-op

**(EXPERIMENTAL) Co-op version:** Allows for a server-free online co-op (p2p) experience with room codes. It is experimental and only works in xemu.
It is off by default. Turn it on in the Advanced tab.
Up to 4 players can play together, with everything above.

- Everyone has a room with a 5-digit code. A friend types your code at the lobby counter. There is no server to set up.
- Everyone gets their own drops, by their own Section ID, and the full XP for every enemy on their floor.
- The added quests can be played together. Survivors of Ragol, Tales of Algol and PSO's own offline quests are for one player.
- The games connect directly to each other, so the people you play with can see your IP address. It doesn't work on every network,
   mostly not on mobile hotspots.


### Where does my favorite item drop?!?

`Rare drops.html` in the download shows where every rare item drops, filterable by Section ID and difficulty. It is also on the
[release page](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/releases/latest) as `PSSP-Rare-Drops.html`.

## Reporting Bugs or Issues with the patcher

Choose "Save the log" in the patcher and add that file to a new
[issue](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/issues). `Help.txt` in the download explains how to report a bug, and has basic troubleshooting.
Back up your saves before switching versions of PSSP.

## Free, and not for sale

PSSP is a free fan-made project.

The quest "Tales of Algol" uses the emulator NeoGensPlusGX, with three small changes. Its source code is
`Source-NeoGensPlusGX.zip`, next to the patcher. Its license asks that users keep the two together if they share the patcher elsewhere.

## Credits

PSSP and Ragol Survivors are made by [Teeroy-Jenkins](https://github.com/Teeroy-Jenkins) with the use of AI tools.
Other people also contributed to PSO and its community and helped this project come together:

**Phantasy Star Single Player**

- **SEGA and Sonic Team** made Phantasy Star Online.
- **[newserv](https://github.com/fuzziqersoftware/newserv)** by Martin Michelsen (fuzziqersoftware): file formats, item
   tables, most of the added quest files, and the Xbox versions of the enemy HP bar and rare item radar.
- **[Ephinea](https://ephinea.pioneer2.net)**: I am not affiliated with Ephinea. Though, community members like Soly and Tofu have added so much to the community, it would be a shame to not mention them.
   Tools made by Soly/Solybum were used to read files and research.
- **[PSO Palace](https://psopalace.sylverant.net/): Aleron Ives, Fuzziqer and Ralf**: A few Community patches and bugfixes for xbox, such as the Deadzone, Gibarta, Rain, Shop, Ice,
   Common Bank, Decoction, the enemy HP Bar and Rare Alert.
   The extra palettes is an idea based on Ralf's Palette patch.
- **[pso-decomp](https://github.com/zeroz41/pso-decomp)** by zeroz41: a map of the game's code.
- **The Xbox offline patch** that PSSP's offline accounts are built on. I'm not really sure who made the offline patch for xbox.
   If it was you, please open an
  [issue](https://github.com/Teeroy-Jenkins/phantasy-star-singleplayer/issues), so your name can go here.



**Quests: Tales of Algol and Survivors of Ragol**

- **XPort and Madmab** for NeoGensPlusGX, and **Charles MacDonald and Eke-Eke** for Genesis Plus GX.
- **[nxdk](https://github.com/XboxDev/nxdk)** by XboxDev and its contributors: the kit it is built with.
- **[SDL](https://www.libsdl.org)** by Sam Lantinga and its contributors: reads the controllers.

**Playing and installing**

- **[xemu](https://xemu.app)**, the Xbox emulator PSSP is tested with.
- **[ntfy](https://ntfy.sh)** by Philipp C. Heckel: the free service the co-op version uses to find rooms.

Phantasy Star Online is a property of SEGA. SEGA is not affiliated with this project.
