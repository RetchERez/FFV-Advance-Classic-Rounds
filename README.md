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

## Compatibility

| Hack | Version | USA | Europe |
|---|---|---|---|
| Sound Restoration (Bregalad, ipatix, Dwedit) | 3.0 | Tested | Tested |
| Sound Restoration, orchestra intro (Bregalad, ipatix, Dwedit) | 3.0 | - | Tested |
| Color Restoration and Improvement (Piggy Chan!) |  | - | Tested |
| No Gradients (lightbulb-sun) | 2023-07-17 | Tested | Tested |
| Dialogue Box Patch (lightbulb-sun) | 2024-09-21 | Tested | - |
| Font Facelift, slim (FlamePurge) | 0.2 | - | Tested |
| Font Facelift, thick (FlamePurge) | 0.2 | - | Tested |
| Action Growth (Retch) | 1.7 | Tested | - |
| Custom Classes (ludmeister) | 1.5 | Tested | - |
| Ian's Balance Hack | 1.21 | Tested | - |
| Waddler balance hack |  | Tested | - |
| CanOfWorms balance hack |  | Tested | - |
| Level 255 (GardyChan420) |  | Tested | - |
| 1A Uncapped Coefficients (GardyChan420) |  | Tested | - |
| 1B Uncapped Coefficients (GardyChan420) |  | Tested | - |
| 5 Digit Damage Popup (GardyChan420) |  | Tested | - |
| Job Mastery Stacking, 3 Digit Fixed (GardyChan420) |  | Tested | - |
| Job Mastery Stacking, Wide Damage Preview (GardyChan420) |  | Tested | - |

### Used together

| Hacks | USA | Europe |
|---|---|---|
| Color + No Gradients + Font Facelift slim + Sound | - | Tested |
| Color + Font Facelift thick + Sound | - | Tested |
| Color + Font Facelift slim + orchestra Sound | - | Tested |
| Font Facelift thick + orchestra Sound | - | Tested |
| No Gradients + orchestra Sound | - | Tested |
| Action Growth + No Gradients + Dialogue Box + Sound | Tested | - |
| Custom Classes + No Gradients + Dialogue Box + Sound | Tested | - |
| Ian's Balance Hack + No Gradients + Dialogue Box + Sound | Tested | - |
| Waddler + No Gradients + Dialogue Box + Sound | Tested | - |
| CanOfWorms + No Gradients + Dialogue Box + Sound | Tested | - |
| Level 255 + No Gradients + Dialogue Box + Sound | Tested | - |
| 1A Uncapped Coefficients + No Gradients + Dialogue Box + Sound | Tested | - |
| 1B Uncapped Coefficients + No Gradients + Dialogue Box + Sound | Tested | - |

### Do not combine

| Hacks | Region | Why |
|---|---|---|
| Font Facelift slim + thick | Europe | Two versions of the same font; pick one |
| Sound Restoration + its orchestra intro version | Europe | Two versions of the same hack; pick one |
| Any two of Action Growth, Custom Classes, Ian's, Waddler and CanOfWorms | USA | Most of them change the same data; pick one |
| Action Growth + any GardyChan420 hack | USA | They change some of the same data |
| Any two GardyChan420 hacks | USA | Each patch already includes the ones it builds on; pick one |

### Patch order

1) Gameplay hack (USA) or color (Europe)
2) No Gradients and Dialogue Box
3) Font
4) Sound
5) Classic Rounds, always last

Tested means Classic Rounds v1.1 was applied last, the game was started from power on and six battles were run by script. A dash means we know of no patch for that version.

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
- Agility above 99 with the Uncapped hacks

## Good to know

- All testing was done by script in an emulator, with cheats to keep fights going and to start each battle; nobody has played this version from start to finish yet
- Not tested on real hardware

## File checksums

| File | CRC32 | SHA-256 |
|---|---|---|
| `FFV_Adv_EU_Classic_Rounds_v1.1.zip` | `FB86D6AF` | `f81a55457103434e0e30fe757bbda3ae20f40874fc4835cac503238e4da53ee2` |
| `FFV_Adv_USA_Classic_Rounds_v1.1.zip` | `8C5AD113` | `05cf1d5a00a60cab93744fe656b268192bd24d7531eac862298af84d70a7e6d2` |
| Europe, patched ROM | `6F9D3D69` | `9247ee0efffb9b70aa74b8390db31c915153be2000181c8285aa6537112da5fc` |
| USA, patched ROM | `C760C37A` | `f393d0483f869b42fde5ee5486ab6a8796d2fa616feeb82ea6b17b47630d00de` |

## More Classic Rounds

- [Final Fantasy IV Advance: Classic Rounds](https://github.com/RetchERez/FFIV-Advance-Classic-Rounds)
- [Final Fantasy VI Advance: Classic Rounds](https://github.com/RetchERez/FFVI-Advance-Classic-Rounds)

## Special thanks

- altaihero, for asking for a turn-based Final Fantasy Advance and inspiring this patch

## Found a problem?

If a battle ever stops moving or something feels off, please open an [issue](../../issues). Tell us which battle it was and what you picked that round.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
