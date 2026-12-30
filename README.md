<p align="center">
  <img src="images/banner.png" alt="WorldSmith trainer" width="100%">
  <br><sub>Banner and logo art by <b>Cavs</b></sub>
</p>

<p align="center">
  <a href="https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/releases/latest"><img src="https://img.shields.io/badge/DOWNLOAD-latest-e5533d?style=for-the-badge" alt="Download"></a>
  <a href="https://fluxer.gg/e7FK0YRM"><img src="https://img.shields.io/badge/COMMUNITY-FLUXER-4641D9?style=for-the-badge" alt="Join the community on Fluxer"></a>
  <a href="https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Launchers"><img src="https://img.shields.io/badge/WORKS%20WITH-DARNER%20%C2%B7%20LMB%20%C2%B7%20LARP%20%C2%B7%20VODKA-17a398?style=for-the-badge" alt="Darner, Larp More Better, Larp and VODKA"></a>
  <img src="https://img.shields.io/badge/MENU-F8-f2b134?style=for-the-badge&labelColor=16130f" alt="F8">
  <img src="https://img.shields.io/badge/ONE-DLL-3d7be5?style=for-the-badge" alt="One DLL">
</p>

<h3 align="center">Press F8. It knows what you need.</h3>
<p align="center">Not a cheat list: a menu that reads the room, built on the game's own commands.</p>
<p align="center">
  <a href="https://fluxer.gg/e7FK0YRM"><img src="https://img.shields.io/badge/JOIN%20THE%20COMMUNITY-help%20%C2%B7%20bug%20reports%20%C2%B7%20announcements-4641D9?style=for-the-badge" alt="Join the community: help, bug reports, announcements"></a>
  <br><a href="https://fluxer.gg/e7FK0YRM">https://fluxer.gg/e7FK0YRM</a>
  <br><sub>on <b>Fluxer</b>, a free chat app like Discord: in your browser or its app</sub>
</p>

---

## Community

<table><tr><td>

**Join us on Fluxer**, a free chat app like Discord (in your browser, no download needed, or its app):

- 💬 **Help** when something doesn't work (#help)
- 🐞 **Bug reports** (#bug-reports)
- 📢 **Announcements**: every update first (#announcements)
- 💡 **Ideas** for new features (#suggestions)
- 📸 **Screenshots** and clips (#showcase)

### ➜ [Join WorldSmith Trainer VI](https://fluxer.gg/e7FK0YRM)

https://fluxer.gg/e7FK0YRM

</td></tr></table>

## Install

Before you start, **back up your saves** (in Darner: F1 › PAGE › TOOLS › EXPORT SAVE).

**Any launcher, including future ones, in three steps:**

1. Put **`worldsmith.dll`** and **`Install.cmd`** in one folder (for example Downloads) and run `Install.cmd`. It searches for every launcher it knows, also the ones you started before from any folder, and lists them: **pick where to install with the arrow keys** and press Enter (one line per launcher, *Install to all found*, *Choose a folder manually...*, *Cancel*). It prints `[OK]` and the path of every file it placed. Then press **F8** in the game.
2. **Your launcher isn't listed?** Choose *Choose a folder manually...* and pick your launcher's folder (the one with its `.exe`), or drag that folder onto `Install.cmd`. A second list then offers how to install there, best guess first (`mods` folder, `DLL_Loader\dlls`, or `winmm.dll` beside the exe).
3. **Still nothing?** By hand: a `mods` folder beside the exe gets `worldsmith.dll`; a `DLL_Loader` folder gets it in `DLL_Loader\dlls`; neither: `winmm.dll` goes next to the exe (never over one that is already there). Loaded = F8 opens the menu and `%LOCALAPPDATA%\worldsmith\worldsmith.log` exists. Details: **[Install](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Install)**, **[Other launchers](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Other-launchers)**, **[bandaid](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Running-on-bandaid)**.

**Does worldsmith work with my launcher?** See the **[list of launchers](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Launchers)** (Darner, Larp More Better, VODKA, Jaxe, Whiplash, Larp, LarpNeo, LarpAMD, LarpCity, LarpXMEM, CNF Larp, GIMZZY larp, bandaid, VIctory forks, Dilih, Shadder...).

**ViceHook?** worldsmith is not a ViceHook plugin and does not need it: it runs on its own and works beside ViceHook. You can also let ViceHook load it as `worldsmith.asi`; use one copy only. **[Running with ViceHook](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Install#running-with-vicehook)**

**VODKA?** Put **`worldsmith.asi`** (in the zip) into the `mods` folder beside `vodka.exe`, or let `Install.cmd` do it. VODKA loads it by itself, and ViceHook loads it when ViceHook is there.

**ViceHook?** worldsmith is not a ViceHook plugin and does not need it: it runs on its own and works beside ViceHook. ViceHook can also load it as `worldsmith.asi`; use one copy only. **[Running with ViceHook](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/wiki/Install#running-with-vicehook)**

**Which launcher do you start the game with?** Find your row, then follow only that section.

| Your launcher | How you start the game | Install with |
|---|---|---|
| **Darner** | `darner.exe` | [A. `Install.cmd`](#a-darner-its-forks-and-larp-installcmd) |
| **Larp More Better** (LMB) | `larp-launcher.exe` | [A. `Install.cmd`](#a-darner-its-forks-and-larp-installcmd) |
| Forks of these launchers | `victory.exe` | [A. `Install.cmd`](#a-darner-its-forks-and-larp-installcmd) |
| **Larp** | `larp.exe`, installed by its own installer | [A. `Install.cmd`](#a-darner-its-forks-and-larp-installcmd) |
| **CNF Larp** and other larp builds (LarpCity, larp-amd, ...) | the launcher's `.cmd` start script | [B. `Install.cmd` lists it (or pick its folder)](#b-cnf-larp-and-other-larp-builds) |
| **VODKA** | `vodka.exe` or `vodka-launcher.exe` | [B. `Install.cmd` lists it (or pick its folder)](#b-cnf-larp-and-other-larp-builds) |
| **bandaid** | `bandaid.exe` or its launcher | [B. `Install.cmd` lists it (or pick its folder)](#b-cnf-larp-and-other-larp-builds) |

Your settings, saved positions and saved people are shared by every launcher: switch launchers and
they come along.

### A. Darner, its forks and Larp: `Install.cmd`

<p align="center"><img src="images/install.svg" alt="Download, double-click Install.cmd, press F8" width="100%"></p>

**1. Download.** Open **[Releases](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/releases/latest)** and, under *Assets*, click the
**`worldsmith-….zip`**. Right-click it › **Extract All**, then open the `worldsmith` folder inside. (Or click just
**`worldsmith.dll`** and **`Install.cmd`**: they land side by side in Downloads.)

**2. Double-click `Install.cmd`.** It finds your launcher, creates the `mods` folder if it's missing,
copies the mod in, and tells you where it went:

```
  [OK] Darner:  D:\Games\Darner\mods\worldsmith.dll
  Done. Start the game and press F8 to open the menu.
```

> **Darner moved its mods folder:** since v2026.12.25 it is beside `darner.exe`. If `Install.cmd` doesn't list
> your Darner, choose *Choose a folder manually...* and pick the folder with `darner.exe`.

**3. Start the game and press F8** (controller: **RB + D-pad left**). The menu opens at the top left. The first time, a banner at the top names the key until you open the menu once.

**Updating:** download the new zip and run its `Install.cmd`. It replaces the old version and keeps
your settings.

<details>
<summary><b>Rather do it by hand?</b></summary>

Copy `worldsmith.dll` into your launcher's `mods` folder (paste the path into the File Explorer
address bar). **No `mods` folder yet? Just create it.**

| Launcher | Folder |
|---|---|
| Darner v2026.12.25 or newer | `mods` beside `darner.exe` |
| Darner before v2026.12.25 | `%LOCALAPPDATA%\darner\mods\`; from v2026.12.08 on also the line `DARNER_MODS=1` in `%LOCALAPPDATA%\darner\darner-settings.txt` |
| Larp More Better | `mods` beside its `larp.exe` (v0.9: beside `larp-launcher.exe`; v0.8: in its `bin` folder) |
| Forks of Darner | `%LOCALAPPDATA%\victory\mods\` (ReVictory: `%LOCALAPPDATA%\revictory\mods\`) |
| Larp | `%LOCALAPPDATA%\larp\mods\` |

</details>

### B. CNF Larp and other larp builds

These builds keep no mods folder in `%LOCALAPPDATA%`, so `Install.cmd` needs to be told where your
larp folder is. After that **the game loads the mod by itself**: nothing to run before each play.

**1. Download.** From **[Releases](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI/releases/latest)**, download the **`worldsmith-….zip`**,
right-click it › **Extract All**, and open the `worldsmith` folder inside.

**2. Close the game, then drag your larp folder** (the one with its `.cmd` start script and `bin`) **onto
`Install.cmd`.** It finds `larp.exe` and picks the right spot by itself:

- a build with its **own `mods` folder** (LarpCity, VODKA and the like): `worldsmith.dll` goes into `mods` (VODKA: created beside `vodka.exe`);
- a **[VI-DLL-Loader](https://github.com/outcome/VI-DLL-Loader)** install (a `DLL_Loader` folder
  beside `larp.exe`): `worldsmith.dll` goes into `DLL_Loader\dlls`, next to your other mods;
- **bandaid**: a **`winmm.dll`** next to `bandaid.exe`;
- otherwise: a **`winmm.dll`** next to `larp.exe` (the same file as `worldsmith.dll`), which the
  game loads on its own at startup.

It **never replaces a `winmm.dll` that isn't ours** (other mod loaders use that name too); it tells
you where to put `worldsmith.dll` instead.

**3. Start the game as usual** (your launcher's start script) and press **F8** (controller: **RB + D-pad left**).

**By hand:** copy `winmm.dll` next to `larp.exe` (CNF Larp's `bin` folder), or `worldsmith.dll` into
the build's `mods` folder. **Linux (Wine/Proton):** set `WINEDLLOVERRIDES="winmm=n,b"` so the game
uses that `winmm.dll`.
**Updating:** drag the folder onto the new `Install.cmd`. **Removing:** drag it onto `Uninstall.cmd`
(it only removes files that are ours).

### Windows warnings and problems

> **Windows says "Windows protected your PC"?** That's the normal warning for any downloaded
> script. Click **More info** › **Run anyway**. `Install.cmd` and `Uninstall.cmd` are short text
> files: right-click › **Edit** to read every line first.

<details>
<summary><b>Something not working?</b></summary>

| What you see | What to do |
|---|---|
| F8 opens something else, or another program takes it | Press the second menu key, **\\** (the backslash key; its sign differs by keyboard), then pick the keys you like in *Menu › Keys*. |
| F8 does nothing on Larp More Better 0.9 or the newest Darner | Update to worldsmith v2026.12.29 or newer and run its `Install.cmd`: the newest Darner loads mods beside `darner.exe`. CarSutra installed too? Update it to v2026.12.29 or newer. |
| F8 does nothing (A) | Make sure the DLL is in the `mods` folder of the launcher you actually start, then restart the game. |
| F8 does nothing (larp builds) | Run `Install.cmd` again, pick your launcher in its list (or *Choose a folder manually...*) and check it printed `[OK]`. On Linux, set `WINEDLLOVERRIDES="winmm=n,b"`. |
| `Install.cmd` says a `winmm.dll` *is already there* | Another mod loader uses that name. Put `worldsmith.dll` in that loader's own mods folder instead. |
| `Install.cmd` says *no launcher folder found* | Start your launcher once and close it, then run `Install.cmd` again. On a larp build, use B instead. |
| `Install.cmd` says *could not copy* | Close the game first: it keeps the DLL open while running. |
| The menu stays off after a game update | worldsmith only runs on game versions it knows. Grab the newest release. |
| You want it gone | A: double-click `Uninstall.cmd` (in the zip). B: drag the larp folder onto `Uninstall.cmd`. Your settings stay in `%LOCALAPPDATA%\worldsmith`; delete it too for a clean slate. |

</details>

---

## New in this update

- **2026-12-30, a fixes update**: bodyguards, weather and rain, screen looks, night vision, riot and armed people, dances, carry and throw, play as, Keep area clear and more do what their rows say. Rows that did nothing are gone (sleet and snow, five screen looks).
- **Your wishes**: tyre size and width, **Hop**, **Windows stay up**, **Club radio everywhere**, **No restricted areas**, **Sit where I look**, **Carry a person**, **Unlock doors**, **Find an armoured truck**, **Silent aim**, loadouts that keep unique variants.
- **Larp More Better 0.9 and the newest Darner** work, Body shape and the Character creator included. `Install.cmd` finds both.
- **Fill consumables**: Zombix, Adrenaline and the rest in one press; **Bigger pockets**: up to 99 of each thing.
- **Fighting style** (Jason, Lucia's martial arts, jiu-jitsu, bouncer), **Face expression**, **Bring back to life**, a **second menu key**.
- **العربية** by ABUSHMR, **فارسی** by taa692863 (the menu reads right to left), **Polski** by ennooo.
- **Fixes**: the freeze after about 100 spawned vehicles, spawned vehicles without doors, trunk or ramp (#45), police that kept fighting after Clear wanted, swapped people without a head, No reload that stopped (#54), saved looks (#53), Keep vehicle repaired after a restart.


---

## Only in worldsmith

<table>
<tr>
<td width="50%" valign="top">
<img src="images/art-fp.svg" alt="First person" width="100%">
<h3>First person, anytime</h3>
The game only gave you first person through a phone glitch, and then patched it out.
worldsmith makes it a switch: on foot and behind the wheel, and back to your normal camera
whenever you want.
</td>
<td width="50%" valign="top">
<img src="images/art-rep.svg" alt="Your reputation" width="100%">
<h3>Your reputation, your call</h3>
Set <b>Jason &amp; Lucia's relationship</b> to the max and keep it there, whatever the story does.
Pick your <b>criminal status</b>, the tier the law knows you by, and lock it: no more drifting up or down.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="images/art-mine.svg" alt="Make any car yours" width="100%">
<h3>Make any car yours. For real.</h3>
Sit in any car and make it your <b>active car</b>: it gets your map marker, your old one goes
back to the garage, and the game's own phone app treats it as yours. Call any car from any
garage, with its exact look. Advanced trackers? Gone.
</td>
<td width="50%" valign="top">
<img src="images/art-guards.svg" alt="Bodyguards that fight" width="100%">
<h3>Bodyguards that fight</h3>
Up to nine guards who follow you the way your partner does: they keep up, jump in your car, and
open fire on whoever comes for you. Pick from <b>2,715 people</b>, story characters included,
or run a <b>Mandy &amp; Vicki</b> squad. Every guard gets a different gun and outfit.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="images/art-aware.svg" alt="A menu that knows" width="100%">
<h3>A menu that knows</h3>
Rows show up only when they make sense: <i>Fix car</i> when it's damaged, <i>Flip upright</i>
when it's on its roof, <i>Unlock</i> next to a locked car. With the menu closed, a prompt pops up
when something needs you: <b>F11</b> does it, <b>F8</b> opens the menu right on it
(<i>Camera &amp; GUI &rsaquo; Hide prompts</i> turns the prompts off).
</td>
<td width="50%" valign="top">
<img src="images/art-heat.svg" alt="Clear wanted and heat" width="100%">
<h3>Clear wanted <i>and</i> heat</h3>
Other menus drop your stars and leave the rest. worldsmith clears what the police remember:
crime records, <b>outfit heat</b> and <b>appearance heat</b>, the same way the game does after a
mission reset. Want a reputation instead? Pick a criminal tier and lock it.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="images/art-skip.svg" alt="Skip the hard part" width="100%">
<h3>Skip the hard part</h3>
Stuck on a stage? <b>Skip checkpoint</b> uses the game's own skip. Or let it skip for you when you
fail. Skip cutscenes, and teleport straight to the mission objective.
</td>
<td width="50%" valign="top">
<img src="images/art-esp.svg" alt="ESP" width="100%">
<h3>ESP that lines up</h3>
Boxes and labels on people, police, hostiles and vehicles, up to 400 m. Drawn on
its own overlay and matched to the game's own screen math, so the boxes sit exactly on target.
</td>
</tr>
</table>

## The menu

<p align="center">
  <img src="images/menu-main.png" alt="Main menu" width="32%">
  <img src="images/menu-player.png" alt="Player" width="32%">
  <img src="images/menu-world.png" alt="People" width="32%">
</p>
<p align="center"><sub>Real renders from the mod. ON / OFF switches, a hint for every row, one row per feature.</sub></p>

## Everything else

<p align="center">
  <img src="images/features.svg" alt="All features" width="100%">
</p>

<details>
<summary><b>The full list</b></summary>

| Section | What you get |
|---|---|
| **Player** | God mode · bulletproof · fireproof · explosion proof · no ragdoll · stagger proof · no fall damage · infinite ammo · no reload · explosive ammo · unlimited focus · infinite stamina · fast regen · armor vest · noclip with 4 fly speeds · first person · heal · give weapons · weapons anywhere · cash · fill the bank · Jason & Lucia relationship (max, keep max) · no clothes |
| **Police** | Clear wanted level and heat · wanted +1 · never wanted · police ignore me · everyone ignores me · criminal status (pick, lock) |
| **Vehicles** | Spawn any of 327 vehicles (cars, bikes, planes, helicopters, boats) · get in · bring nearest · lock / unlock · remove spawned |
| **My cars** | Make the car you're in yours · call any car from your garages · copy · remove · remove trackers |
| **Car tuning** | Fix · flip upright · boost · refuel · infinite fuel · can't be damaged · auto-repair · always clean · make it filthy · nitrous · more power · paint · finish · unique looks · randomize · randomize maxed out |
| **World** | ESP · people and traffic levels · weather · no rain · slow motion · time of day · freeze time · skip cutscenes · spawn people and enemies ×1 / ×10 / ×20 from 2,715 models · outfits · clothing layers · bodyguards · nearby people: freeze, invincible, flee, calm, angry |
| **Teleport** | Map waypoint · mission objective · skip checkpoint · 50 m forward · 20 m up · saved positions |

</details>

## Keys

| Key | |
|---|---|
| **F8** | open / close the menu |
| **\\** | the same, a second key for when F8 is taken (the backslash key: its sign differs by keyboard, *Menu › Keys › Second menu key* shows yours) |
| **↑ ↓** | move |
| **→ / Enter** | open, run, switch |
| **← / Backspace** | back |
| **F11** | do what the prompt suggests |
| **F12** | first person on / off |

Numpad works too (8 / 2 / 4 / 6 move, 5 open or run, 0 back). Your settings are saved between sessions. Every key can be changed in *Menu › Keys*:
Enter on the row, then press the key you want, any free key, not only F-keys. The second menu key and the
first person key can also be off (Esc or Delete).

**On a controller** the whole menu works too:

| Button | |
|---|---|
| **RB + D-pad left** | open / close the menu (the controller drives it; Menu › Keys: pick another combo) |
| **D-pad ↑ ↓ / left stick ↑ ↓** | move (hold to scroll) |
| **D-pad → / A** | open, run, switch (on a saved look, position or person, A uses it and D-pad → saves over it) |
| **D-pad ← / left stick ←** | back, or less on a slider |
| **B** | back (closes on the first page) |
| **Y** | search |
| *Menu › Keys* | first person on the controller: off by default, pick a combo there |

**PlayStation pads** (DualSense, DualSense Edge, DualShock 4, over USB or Bluetooth) work without
Steam Input or DS4Windows: Cross = A, Circle = B, Square = X, Triangle = Y, L1 / R1 = LB / RB,
L2 / R2 = LT / RT, so **R1 + D-pad left** opens the menu.

**Quick menu**: press **Q** (controller: **X**) on any menu row (teleport to waypoint, god mode,
noclip, ...), page (Clothes, Vehicle tuning, ...) or saved look, position or person to add it to
your quick menu, up to 10; again takes it off. A page there jumps straight into it. Give
the quick menu an F-key and / or a controller combo in Menu › Keys › Quick menu, and that one press
opens just your rows from the game (press it again to close).

While the controller drives the menu, the game ignores those buttons (no phone, no jumping) and
your character stands still; the right stick still looks around. A menu opened with F8 leaves the
controller to the game.

## Translations

The menu can speak your language, and the translations are made by players: one file per
language in [`translations/`](translations), picked in game under **Menu > Language**. Every
release includes every language that's there. Want to add yours, or fix one? See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Building

The source is all here: Rust, Windows x64. You need [Rust](https://rustup.rs) (stable).

```powershell
cargo test --release
cargo build --release
```

`target\release` then holds `worldsmith.dll` (the loader a launcher loads) and `worldsmith_core.dll`
(the mod, hot-reloaded while the game runs: put a `worldsmith.dev` file holding the core's path
beside the loader). The release is one DLL with the core and its data lists built in:
`python tools\package.py --data <folder>`. Those lists (model names, vehicles, liveries, ...) are
made from the game, so they are never in this repository.

## Built the game's way

worldsmith runs on the game's own script commands, the same ones its missions use. That's why
your cars, your guards and your money behave like the real thing. It patches the game's code only
where a script command cannot do the job, it runs beside the launcher's own features, and if anything inside the mod goes wrong it
stops that one thing, never the game.

## Credits

- Menu translations by players: GCSC666 (Simplified Chinese), sysrootix (Russian), KingAlcatraz (Italian), JUHA2399 (German), nhutaudio68 (Vietnamese), ABUSHMR (Arabic), taa692863 (Persian and right-to-left), ennooo (Polish).
- [openrage](https://github.com/ragetools/openrage) (MIT): archive and script tools used for research.
- The reverse-engineering community index and the native databases it lists.
- Fonts in the images: [Lilita One](https://fonts.google.com/specimen/Lilita+One) and [Fredoka](https://fonts.google.com/specimen/Fredoka), SIL Open Font License.

## License

[GPL-3.0-or-later](LICENSE). Banner and logo art by Cavs ([assets/CREDITS.md](assets/CREDITS.md)).
Reusing, porting or re-implementing anything from here (code or method)? Credit **"worldsmith by worldsmithh"**: see [NOTICE.md](NOTICE.md).

---

<p align="center"><sub>Single player only. Not affiliated with the game's publisher or with any launcher.</sub></p>
