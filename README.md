# Pragmata VR

PRAGMATA in VR, played third person with a gamepad. The game is rendered in stereo for your headset,
the camera follows your head, and the whole HUD has been rebuilt for VR: it sits on a panel fixed in
the room (or follows your head if you prefer), and every HUD element can be sized and placed on its
own from an in-headset mod menu. There are no motion controls.

Pragmata VR is built on [REFramework](https://github.com/praydog/REFramework) by praydog and
[PureDark's REFramework fork](https://github.com/PureDark/REFramework), which brings Alternate Frame
Warping (AFW) to Capcom's RE Engine games. It also folds in the fixes from the community Pragmata VR
fix pack.

**Download:** see [Releases](../../releases). Each release is a zip you extract into the game folder.

**Support:** Pragmata VR is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/scubasteve2365).

> **Version 1.3.** Version 1.2 was played through to the end of the game on a Meta Quest 3 and a Pimax Dream Air.
> The new features in 1.3 were tested on a PC with a simulated headset, not yet in a real one. If something does
> not look or feel right, please [report it](#reporting-a-problem).

**New in 1.3:** [Head aim](#head-aim) (off by default), based on a script by Dan-Danan: hold aim and your shots go
where you look. Also: the game no longer gets your keys while the mod menu is open, the menu supports a DualSense
without Steam Input (not yet tried with a real one), a Resolution setting, one-press game settings for VR, an
automatic recenter at the start, and a clear message on the monitor when VR does not start. Fixed: a black,
flickering or wrong picture in one or both eyes after a controller connects or disconnects. To update, extract the zip over your old install; your
settings are kept.

<p align="center">
  <img src="docs/images/hud-elements.jpg" alt="The HUD elements Pragmata VR lets you tune" width="90%">
</p>

## What you need

| | |
|---|---|
| Game | PRAGMATA on Steam (checked on game version 1.4.0.0, Steam build 26641706, on 2026-12-22) |
| VR runtime | An OpenXR runtime set as the active one. Tested on SteamVR and on Virtual Desktop (VDXR). |
| Headset | Any PC VR headset on that runtime. Tested with a Meta Quest 3 (Virtual Desktop, VDXR) and a Pimax Dream Air (SteamVR). **Meta Quest:** use Virtual Desktop with its VDXR runtime. |
| Gamepad | Xbox, or others through Steam Input. The mod menu also reads a DualSense directly (new in 1.3, not yet tried with a real one). |
| Graphics card | Tested on an NVIDIA RTX 5090. Pragmata is demanding in VR: see [Recommended game settings](#recommended-game-settings). |

## Install

1. Download the latest Pragmata VR zip from [Releases](../../releases).
2. Extract all of it into the game folder, the one with `PRAGMATA.exe`. In Steam: right-click PRAGMATA,
   Manage, Browse local files.
3. Only if you used the **community Pragmata VR fix pack** or **HUD Controls** before: run
   `PragmataVR_install.bat` in the game folder once. It moves their scripts out of the way (into
   `reframework\autorun\pragmatavr_disabled`), because they fight Pragmata VR's own HUD. Nothing is deleted.
4. In the game's graphics options, set the display mode to **Windowed** (not full screen). Any resolution
   works: the mod renders at your headset's resolution whatever the game is set to, so a small window such as
   1920 x 1080 is a good choice. Pragmata VR has only been tested in windowed mode. See
   [Recommended game settings](#recommended-game-settings) for the rest.
5. Start your VR runtime, then launch PRAGMATA from Steam as usual.

The first launch creates your settings in `reframework\data`. They start from values tuned on a Quest 3;
each headset gets its own settings file, so tuning one headset never changes another.

**Update:** extract the new zip over the old one. Your settings are kept.

**Uninstall:** run `PragmataVR_uninstall.bat` in the game folder. It removes Pragmata VR's files, puts back
anything the install step moved, and keeps your settings in case you come back (delete
`reframework\data\pragmatavr_*` too for a clean removal).

## In game

| Action | Gamepad | Keyboard |
|---|---|---|
| Open the mod menu | Hold both thumbsticks in (L3 + R3) for about half a second | F1 |
| Close the mod menu | Click both thumbsticks (L3 + R3), or B | F1 |
| Change menu tab | LT / RT | Page Up / Page Down |
| Move in the menu | D-pad | Arrow keys |
| Select, edit, done | A | Enter |
| Bigger steps while editing | Hold RB | Hold Shift |
| Back / close | B | Backspace |

The mod menu opens on a hold because the game uses a quick L3 + R3 press for Overdrive: a quick press still
triggers Overdrive, holding both sticks opens the menu instead. The game does not see your gamepad while the
mod menu is open, and every change is saved straight away. The menu stays fixed in the room where you opened
it. It has five tabs:

- **General:** render mode (Native or AFW), HUD mode (Fixed or Follows Head), Picture, Recenter, and the size,
  distance and position of the HUD panel (used by both HUD modes).
  **Picture** sets how the HUD and the mod menu reach your headset: Auto (default) picks Steady on Virtual
  Desktop and Panel everywhere else. Steady draws them into the view like the game picture, Panel shows them
  as their own layers. If the HUD stretches or shears when you turn your head, try the other one.
  **Resolution** sets the picture size as a percent of your headset's own, from the next launch. **Load VR baseline
  settings** and **Load best VR performance** set the game's own graphics options for you; press twice to confirm.
  The view also recenters by itself about 3 seconds after VR starts.
- **HUD:** every HUD element in its own section (see below).
- **Advanced:** sharpening, desktop mirror, the performance log, the low health screen edges, Native in
  menus, Decoupled pitch, and developer tools.
- **Experimental:** newer features with their own on / off switches (see [Experimental](#experimental)).
- **Mod menu:** where the menu sits, its text size, and the click volume.

### HUD customization

<p align="center">
  <img src="docs/images/hud-customization.jpg" alt="How HUD element customization works" width="90%">
</p>

<p align="center">
  <img src="docs/images/one-hud-does-not-fit-all.jpg" alt="Every headset sees a different slice of the game, so each HUD element is tuned on its own" width="90%">
</p>

Every headset, field of view setting and render resolution shows a different slice of the game, and
Pragmata has a lot of HUD that comes and goes. One fixed layout cannot suit them all, so each HUD element
is tuned on its own, and every headset keeps its own settings. On a new install the element sections start
folded up; select a section's title to open it.

Each HUD element has its own section on the HUD tab: **health, stamina, item pickups, objective, hacking
circle, weapon wheel and tutorial box**. Every section has the same controls:

| Control | What it does |
|---|---|
| Lock | Locked elements cannot change by accident. Unlock to tune, lock again when you are happy. |
| Size | Grows or shrinks the element. The game always draws it at full size and the headset scales it, so nothing is ever cut off. |
| Left / right, Up / down | Moves the element on the HUD panel (5 per step, 50 while holding RB). |
| Eye gap | Hacking circle only: how far apart the two eyes see it. The other elements take their depth from the HUD distance. |
| Reset to defaults | Puts the element back to its starting values. |

<p align="center">
  <img src="docs/images/full-size-then-scaled.jpg" alt="The game draws each HUD element at full size and the headset scales it, so nothing is cut off" width="90%">
</p>

**HUD modes:**

- **Fixed:** health, stamina, item pickups, objective, weapon wheel and tutorial box sit on a panel fixed in the room
  in front of you. Look at them when you want them, look past them when you don't. Recenter moves the panel
  to where you are looking.
- **Follows Head:** the same panel stays in your view as you look around, like a helmet display.

Both modes use the same element layout, so tuning in one mode carries over to the other.

The hacking circle, door hacks, the aiming reticle and enemy markers stay in the world in both modes. Button
prompts, enemy health bars and damage numbers that would land on a HUD element's spot at the edge of your view are
moved just clear of it, so they are never cut onto a HUD panel.
Enemy health bars and damage numbers are placed over the enemy automatically on any headset; the **Enemy
health bars** and **Damage numbers** sections move each of them relative to the enemy (Lock, Left / right,
Up / down, Reset).

**Advanced settings worth knowing:**

- **Low health edges** (hidden by default): the game's red effect at the screen edges when health is low. It
  is made for a flat monitor and sits at the edge of your view in VR.
- **Native in menus** (on by default): full-screen menus such as the Firmware Updater are drawn in Native
  while open, because AFW leaves trails in them. The game goes back to AFW when the menu closes. The start-up
  splash screens are always drawn in Native, whatever this is set to.

### Experimental

Newer features, each with its own switch. Press A on a row to change it.

| Setting | What it does |
|---|---|
| Subtitles: New / Original | **New** (the default on a new install) puts the subtitles on their own panel, like the other HUD elements, so AFW no longer doubles them when the camera moves. Tune the panel in the Subtitles section below the switch. When the objective banner shows at the same time, the two share their spot and both stay on their panels. They step aside (drawn the game's way) only while a window or menu covers their spot. |
| Reticle: Original / New / Depth-based | **Original** is the game's own reticle. **New** shows it on its own layer on the game camera's aim at a fixed Distance, so AFW no longer doubles it and it follows the right stick, not your head. **Depth-based** (AFW render mode only) places that layer at the depth of whatever you aim at, read from the game's depth buffer; Depth scale sets how much it shrinks with distance, and Distance is used when you aim at the sky. In Native, Depth-based is not offered and acts as Original (Native has no AFW doubling to fix). Size, Left / right, Up / down and Distance are in the Reticle section; nudge Left / right and Up / down until your shots land on it. |
| Sharp textures (on) | Asks the game to keep its high resolution textures loaded in VR, where it otherwise drops some to low detail. Uses more VRAM. |
| Max detail (off) | Highest detail models everywhere, every texture detail level, and a bigger texture memory target. Try it if textures still look soft. Costs GPU time and VRAM. |
| Reload textures | A test button: makes the game drop and reload its streamed textures, to compare detail before and after. The row shows RELOADING, then DONE. |
| World scale (1.00x) | Above 1.00 the world looks smaller (more depth, like a model); below 1.00 it looks bigger. It scales the distance between your eyes and your head movement; aiming is not affected. High values can show more AFW artifacts at object edges. |

### Head aim

Off by default. Turn on **Head aim** under Reticle on the Experimental tab of the mod menu. While you hold aim, your
shots go where you look and the reticle follows your head; let go of aim and everything is back to normal. You still
turn the camera with the right stick.

- It works with the HUD in either mode, so there is no need to change your HUD settings.
- While it is on, the reticle uses the New style if yours is set to Original.
- Two weapon types fire straight along the gun barrel. Head aim leaves those alone, and their reticle stays where
  the game puts it.
- If the row shows **STOPPED**, the script ran into an error and switched itself off: turn Head aim off and on to try
  again. **NO SCRIPT** means `reframework\autorun\pragmata_head_aim_probe.lua` is missing: extract the zip again.

Head aim is based on a script by [Dan-Danan](https://github.com/Dan-Danan), shared in
[issue #1](https://github.com/scubasteve2365/Pragmata-VR/issues/1). If you installed that script yourself, the 1.3 zip
replaces it. With Head aim off, the script does nothing.

### Render modes

| Mode | What it does |
|---|---|
| Native | Both eyes rendered from the same moment of the game. The best 3D, and the most demanding. |
| AFW | PureDark's Alternate Frame Warping: one eye per frame, the other eye warped to match. Much faster, with very little of the judder of older alternate-eye methods. |

Switch between them on the General tab; it applies straight away.

### Recommended game settings

Pragmata is heavy in VR: the game renders a large image for each eye. Set these in the game's own options
before you play.

**Display**

- **Display mode: Windowed.** Pragmata VR is only tested in windowed mode; full screen can give a black
  screen or a frozen image. Any window size works (1920 x 1080 is a good choice): the mod renders at your
  headset's resolution whatever the game is set to.
- Do not change the resolution or display mode while playing in VR.

**Quality**

- **Upscaling: DLSS on Quality** (recommended; Balanced if you need the frame rate). The game picks texture
  detail for the resolution it renders at before upscaling, so a lower DLSS setting also means softer textures.
- **Texture Quality: the highest option your VRAM allows, Texture Filtering: Anisotropic 16x, Mesh Quality: High
  or higher.** These cost video memory more than GPU time, and lower settings give the game smaller textures and
  lower detail models to choose from, which shows up as soft textures in VR.
- **Most other graphics settings on Low** (shadows, effects, global illumination). Raise them one at a time if
  your GPU has room to spare.
- Set the headset's render resolution in your VR runtime (SteamVR per-app setting, Virtual Desktop, Pimax
  Play). Leave REFramework's own resolution scale at 1.0.
- Try **AFW** (General tab of the mod menu) if Native cannot hold your headset's refresh rate.

**Turn these off.** They cost a lot in VR, or they are camera effects made for a flat screen:

| Setting | Why |
|---|---|
| Path Tracing | Far too heavy for two eye images |
| Ray Tracing | Heavy |
| DLSS Ray Reconstruction | Only needed with ray or path tracing |
| Frame Generation | Not supported in VR |
| Dynamic Resolution | Changes sharpness from frame to frame |
| V-Sync | The VR runtime sets the pace |
| Depth of Field | Blurs what you look at; your eyes do their own focusing in VR |
| Motion Blur | Smears the image when you turn your head |
| Lens Distortion | A camera lens effect, wrong in a headset |
| Lens Flare | A camera lens effect |
| Chromatic aberration and film grain | Camera effects, if your game version offers them |

Pragmata VR already forces motion blur, lens distortion, lens flares and volumetric fog off, and sets the
game's own anti-aliasing to TAA, so those stay off even if the menu shows them on.

## Known issues (1.3)

- Head aim was tested with one gun and a simulated headset, not with every weapon or in a real headset yet.
- In 1.2 the game could, rarely, freeze or close soon after a controller connected or disconnected. This did not
  happen in the 1.3 tests, but it is not proven fixed.
- Some textures can still look soft in VR compared with a flat screen in places. Sharp textures and Max detail
  (Experimental tab) help; work continues.
- A button prompt can now and then still catch the edge of a HUD element's spot.
- Tested in windowed mode only; full screen is not supported.
- The default HUD layout is tuned on a Meta Quest 3. On other headsets, tune each element once in the mod
  menu, then lock it.

## Troubleshooting

**The game only shows on the monitor.** Your VR runtime is not running, or it is not the active OpenXR
runtime. In SteamVR: Settings, OpenXR, Set SteamVR as OpenXR runtime. In Virtual Desktop: use VDXR. Start the
runtime before the game.

**Black screen, or the image freezes after alt-tabbing.** Set the game's display mode to Windowed (graphics
options) and restart the game.

**The Fixed HUD panel is empty or in the wrong place.** Open the mod menu and choose Recenter on the General
tab. If you changed REFramework's own settings, make sure its Ultrawide/FOV fix is on (Pragmata VR needs it).

**HUD elements are doubled or flicker.** Old HUD scripts are still running. Run `PragmataVR_install.bat` once.

**Low frame rate.** See [Recommended game settings](#recommended-game-settings).

**Windows or your antivirus removed or blocked a file.** Mods that hook into a game are sometimes flagged.
Restore `dinput8.dll` from the zip and add an exception if you trust the download. Only download Pragmata VR
from this page's [Releases](../../releases).

**Another mod stopped working.** Pragmata VR is REFramework (`dinput8.dll`). It replaces any other REFramework
version in the game folder; REFramework Lua scripts may still work, but HUD scripts will fight Pragmata VR's HUD.

## Support

Pragmata VR is free. If you enjoy it and want to support more VR mods, you can
[buy me a coffee](https://buymeacoffee.com/scubasteve2365). Thank you!

## Reporting a problem

Open an [issue](../../issues). Run `PragmataVR_collect_logs.bat` in the game folder: it puts a zip on your
Desktop with the logs, the crash dump if there is one, and your Pragmata VR settings. Attach that zip and say
which headset and VR runtime you use, which render mode, and what happened. If the game crashed, run it
**before** starting the game again; the log of the crashed launch is also kept as
`re2_framework_log_prev.txt` for one more launch.

## Source

Pragmata VR's source code is on the `pragmatavr` branch of
[scubasteve2365/REFramework](https://github.com/scubasteve2365/REFramework/tree/pragmatavr), a fork of
PureDark's REFramework. It is built with GitHub Actions (`.github/workflows/pragmatavr.yml`). This repository
holds the documentation, the release files and the releases.

## Credits

- **REFramework:** praydog and contributors
- **Alternate Frame Warping and the RE Engine VR work this builds on:** PureDark. Please support his work; this
  mod would not be playable without it.
- **Community Pragmata VR fix pack:** its authors found many of the HUD fixes folded into this mod
- **Depth-based reticle:** [hookmanuk](https://github.com/hookmanuk) (reticle depth from the game's depth buffer,
  a port of uevrlib's reticule targeting)
- **Head aim:** [Dan-Danan](https://github.com/Dan-Danan), who wrote and shared the script it is based on
- **Menu font:** Barlow Semi Condensed, The Barlow Project Authors (SIL Open Font License)
- Third-party code and licences: see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)

## Licence

Pragmata VR's own code and files are under the [MIT licence](LICENSE), like REFramework. The release also
contains PureDark's `PDAFWPlugin.dll` (MIT licence, PureDark), Khronos's OpenXR loader (Apache 2.0), the head aim
script based on Dan-Danan's work (shared without a stated licence, so the MIT licence does not cover it) and the
other components listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
