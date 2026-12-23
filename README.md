# Final Fantasy V Advance: Classic Rounds

| Version | Download | Use with | CRC32 before | CRC32 after |
|---|---|---|---|---|
| Europe | `FFV_Adv_EU_Classic_Rounds_v1.1.zip` | Final Fantasy V Advance (Europe) (En,Fr,De,Es,It) | `7197117E` | `6F9D3D69` |
| USA | `FFV_Adv_USA_Classic_Rounds_v1.1.zip` | Final Fantasy V Advance (USA) | `7A24AB0C` | `C760C37A` |

Get the zips from the [Releases](../../releases) page. Each one has the patch and a readme. No ROM is included. Version 1.0 (Europe) is still there too.

AI-directed by Retch

![Classic Rounds in Wait mode](screenshots/classic_rounds.gif)

A patch that turns the battles in **Final Fantasy V Advance** (GBA) into classic, turn-based rounds, like the older Final Fantasy games.

In **Wait** mode, everyone picks what to do first. Then the round plays out, and faster fighters usually go first. No enemy will ever attack while you are still choosing, and the ATB bars are gone.

Prefer the original? Switch to **Active** mode and battles play like they always did.

| Wait mode | Active mode |
|---|---|
| ![Wait mode, no bars](screenshots/wait_mode_plains.png) | ![Active mode, original ATB bars](screenshots/active_mode_plains.png) |

## New in v1.1

- Turn order now has some luck: every fighter gets a small roll each round, so faster fighters usually go first instead of always
- Close speeds can swap places from round to round; a big speed gap still wins almost every time
- Ties are a coin flip; in v1.0 your party won every tie
- Haste and Slow now count right away, even in the middle of a round
- USA version added
- Fixed: party members with Berserk, Confuse or Zombie could miss their turn
- Fixed: a fighter who countered before their own turn lost the action you picked

## How to play

1) Patch your ROM (see below)
2) Start the game and open the menu
3) Go to Config, then Battle Mode
4) Pick Wait for classic rounds, or Active for the original battles

## What changes in Wait mode

- Everyone on both sides gets one turn each round
- You pick commands for your party one at a time, and time stays frozen while you think
- Once everyone has picked, the round plays out; faster fighters usually go first
- Speed comes from the game's own stats, so Agility and lighter gear help you act sooner
- Haste moves you up the order and Slow moves you down
- A preemptive strike gives your party a free first round
- A back attack gives the enemies a free first round
- Quick lets the caster take two turns in a row, then everyone else goes as planned
- Counterattacks still happen right away
- Timed statuses like Stop, Poison, Regen and Doom only tick while actions play out, so they last a little longer than usual

How often the faster fighter goes first, with equal gear weight:

| Matchup | Faster goes first |
|---|---|
| Agility 28 against 25 | 65% |
| Agility 33 against 25 | 84% |
| Agility 40 against 25 | 99% |
| Haste against normal, same Agility | 100% |
| Same Agility | 50% |

## How to patch

1) Use a clean ROM from the table at the top
2) Open an IPS patcher such as Floating IPS or Rom Patcher JS
3) Apply the patch file from the zip to your ROM
4) Load the patched ROM in your emulator or flash cart

Make a backup of your ROM and your save before patching. Coming from v1.0? Patch a clean ROM again and keep your save.

## Compatibility chart

| Hack | Europe | USA |
|---|:---:|:---:|
| Sound Restoration v3.0 (Bregalad, ipatix, Dwedit) | Works | Works |
| Sound Restoration v3.0, orchestra intro | Works | - |
| Color Restoration and Improvement (Piggy Chan!) | Works | - |
| Font Facelift v0.2 SLIM (FlamePurge) | Works | - |
| Font Facelift v0.2 THICK (FlamePurge) | Works | - |
| No Gradients (lightbulb-sun) | Works | Works |
| Dialogue Box Patch (lightbulb-sun) | - | Works |
| Action Growth v1.7 (Retch) | - | Works |
| Custom Classes v1.5 (ludmeister) | - | Works |
| Ian's Balance Hack v1.21 | - | Works |
| Waddler balance hack | - | Works |
| CanOfWorms balance hack | - | Works |
| Level 255 and Uncapped (GardyChan420) | - | Not tested |

- Works: started from power on with a battery save, then fought six enemy groups by script, with one turn each per round and no freeze
- Not tested: Classic Rounds reads the raised limit, so it should work, but the real files have not been tried
- A dash means that hack was not tried on that version; most are only made for the other one

**Tested together, Europe**

- Color, No Gradients, Font Facelift SLIM and Sound
- Color, Font Facelift THICK and Sound
- Color, Font Facelift SLIM and Sound with the orchestra intro
- Font Facelift THICK and Sound with the orchestra intro
- No Gradients and Sound with the orchestra intro

**Tested together, USA**

- Any one gameplay hack with No Gradients, Dialogue Box Patch and Sound

**Do not combine**

- Font Facelift SLIM and THICK; pick one
- The two kinds of Sound Restoration; pick one
- The gameplay hacks (Action Growth, Custom Classes, Ian's, Waddler and CanOfWorms); pick one

**Patch order**

- Europe: color, No Gradients, font, sound, then Classic Rounds last
- USA: gameplay hack, No Gradients or Dialogue Box, sound, then Classic Rounds last

## Tested

- Every enemy group in the game, on both versions
- A 100-round battle on each version where every fighter acted exactly once per round
- Turn order odds over 2,000 rounds per matchup
- Active mode compared with the original game
- Haste, Slow, KO and revive in the middle of a round
- Stop, Sleep, Paralyze, Berserk, Confuse and Zombie
- Quick, counters and running away with L and R, on both versions
- Every special battle command, such as Jump, Mimic, Throw, Sing and Flee, on both versions
- Items and White, Black and Time magic, on both versions
- Preemptive strikes and back attacks
- Battles in all five languages on the Europe version
- Regular battery saves load and play

## Good to know

- All testing was done by script in an emulator, with cheats to keep fights going and to start each battle; nobody has played this version from start to finish yet
- Not tested on real hardware
- Hacks that raise the Agility limit, such as Level 255 and Uncapped, should work, but the real files have not been tested

## File checksums

| File | CRC32 | SHA-256 |
|---|---|---|
| `FFV_Adv_EU_Classic_Rounds_v1.1.zip` | `34CF218F` | `3b53d4a6f144f3af8b587afd80ebd63ae6adbe9a3433c37a8802bf17f1cc944b` |
| `FFV_Adv_USA_Classic_Rounds_v1.1.zip` | `4395FB49` | `2cfe89ac1a868b103dcf32699568c39aa12597a57251732f972e9bb9fad87822` |
| Europe, patched ROM | `6F9D3D69` | `9247ee0efffb9b70aa74b8390db31c915153be2000181c8285aa6537112da5fc` |
| USA, patched ROM | `C760C37A` | `f393d0483f869b42fde5ee5486ab6a8796d2fa616feeb82ea6b17b47630d00de` |

## More Classic Rounds

- [Final Fantasy IV Advance: Classic Rounds](https://github.com/RetchERez/FFIV-Advance-Classic-Rounds)
- [Final Fantasy VI Advance: Classic Rounds](https://github.com/RetchERez/FFVI-Advance-Classic-Rounds)

## Special thanks

- altaihero, for asking for a turn-based Final Fantasy Advance and inspiring this patch

## Found a problem?

If a battle ever stops moving or something feels off, please open an [issue](../../issues). Tell us which battle it was and what you picked that round.
