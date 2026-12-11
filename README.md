<div align="center">

# 🐉 Yakuza: Like a Dragon VR (LADVR)

**Play Yakuza: Like a Dragon on PC in VR**

![version](https://img.shields.io/badge/version-0.9.32--alpha-8e44ad) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>

> **Alpha.** Tracking and UI scale are confirmed working in a headset. Send a log with every report (see below).

---

## 📦 Install

1. Copy `dxgi.dll` and `ladvr_config.txt` from the `mod` folder into the game's main folder.
   - Steam: `...\Yakuza Like a Dragon\runtime\media`
   - Microsoft Store / Game Pass: enable **Mods** for the game in the Xbox app and use the folder it opens.
   - Another mod already named `dxgi.dll` (ReShade, an ASI loader)? Rename it `dxgi_chain.dll`; LADVR loads it.
   - Already have a `ladvr_config.txt`? Keep yours and copy only `dxgi.dll`.
2. Start your VR software, then start the game the normal way. VR starts when the game opens its window.
3. **The first time with a new headset, start the game twice.** The first start learns the headset's resolution and
   writes it into the game's `graphics.ini`; your old values are kept in `LADVR\graphics_ini_original.txt`.
4. In the game: **Windowed or Borderless**, **Render scale 100 %**, **Anti-aliasing FXAA**, **Motion blur off**
   (Settings → Graphics). LADVR adds no anti-aliasing of its own: the game's FXAA is the one to use. TAA blends the
   frames of the two eyes in every 3D method that draws the eyes in turn (double image, shimmer).

If the game folder cannot be written, settings and logs go to `%LOCALAPPDATA%\LADVR`.
**Uninstall:** delete `dxgi.dll`, `ladvr_config.txt` and the `LADVR` folder.

---

## ⚠️ Before playing or reporting

- **Motion smoothing OFF** (Oculus ASW, SteamVR Motion Smoothing, Virtual Desktop SSW).
- **LADVR alone:** no other camera, FOV, freecam or head-tracking mods, ReShade or ASI plugins at the same time.
- **No FOV cropping** (Oculus Debug Tool FOV multiplier, OpenXR Toolkit FOV). OpenXR layers load as usual; if the
  picture is black, cropped or doubled, try VR panel → Advanced → OpenXR layers off.
- **Reports:** VR panel → View → **Make a report folder**, zip it and send it. Press View → **Mark an issue in the log**
  the moment something goes wrong. Search `LADVR\ladvr.log` for `SETUP` and fix those problems first.

---

## ✨ Features

- **3D methods** (`F8` to cycle; first in the VR panel's list):
  - **Stereo Rebuild** (default): the game draws one eye a frame, left and right in turn, from that eye's own place;
    the other eye is rebuilt from that frame's picture and depth, and what it could not see is taken from its own last
    real frame. Both eyes get a new image every frame at the game's full frame rate. The HUD of the rebuilt eye comes
    from the game's own UI draws, drawn a second time at that eye's place (**Full-rate UI**).
  - **Synchronized**: both eyes from the same game moment (exact geometry, world at half the frame rate).
  - **Centre-view Stereo Rebuild (old)**: the head-centre view drawn, both eyes rebuilt (DD2VR infill).
  - **Alternate eye**, **Head (2D)**, **Flat virtual screen**.
- **Head and position tracking on every camera** (follow camera, first person, cutscenes, menus), applied where the game
  renders, so the game's own camera is never moved and the right stick works as normal.
- **Your headset's own resolution and field of view**, every eye cut 1:1, no pop-in at the edges.
- **First person** (`End`), eye height adjustable (`Page Up` / `Page Down`).
- **HUD in each eye** at your size, depth and height; hide HUD (`F7`).
- **Flat screen by itself** for logos, loading, movies and 2D menus; `HOME` marks a 3D-background menu as flat.
- **Comfort:** level horizon, optional stable-world turning and snap turns, camera offsets.
- **Performance:** frame pacing at the headset's refresh rate, FPS limiter, fixed foveated rendering in every 3D mode
  (NVIDIA RTX 20 / GTX 16 and newer), automatic foveation in reconstruction.
- **Works with speed hacks** (Cheat Engine) at any speed.
- **Depth of field off** by default (it fights the 3D).
- **In-headset VR panel** with every setting (gamepad, keyboard or mouse); **hotkeys you choose**.

<p align="center"><img src="docs/vr_panel_view.png" width="49%"> <img src="docs/vr_panel_hotkeys.png" width="49%"></p>

---

## 🎮 Controls

Defaults; change any of them on the VR panel's **Hotkeys** tab.

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | VR panel |
| `F9` / `Numpad 5` | – | Recenter |
| `End` | – | First person on / off |
| `Page Up` / `Page Down` | – | First person eye up / down |
| `F8` | – | Next 3D method |
| `F7` | – | Hide / show HUD |
| `F6` | – | Flat screen on / off |
| `HOME` | – | This menu is flat on / off |
| `F11` | – | Swap eyes |
| `Delete` | – | Screenshot (left eye, saved in the game folder) |

Settings are saved in `ladvr_config.txt` (change them in the VR panel; delete the file for the defaults).

---

## ❓ Problems?

- **No picture in the headset:** start your VR software first and make it the active OpenXR runtime.
- **Game frozen while the headset runs:** Advanced → Window → Keep running without focus.
- **Pad does not open the panel:** disable Steam Input for the game, or use `Insert`.
- **D-pad does nothing in the panel / presses a mod key:** something turns the pad into keyboard keys (for example
  Steam's desktop layout when the game is not started through Steam). `ladvr.log` lists each key that went down while
  the panel was open; give the pad a gamepad layout.
- **Reconstruction crashes with foveation:** View → Performance → "Also on the game's job threads" off.
- **Head turns the wrong way:** Camera → Turning direction.
- **Synchronized / alternate eye resolution:** these render each eye's exact field of view at the headset's own
  per-eye resolution, pixel for pixel (Advanced → Picture → Exact eye view, on by default). If lighting, shadows or
  reflections look shifted or differ between the eyes, turn it off (the 0.9.5 picture: cropped and softer) and send
  the log.
- **Stereo Rebuild: gameplay turns flat for a moment:** View → Stereo Rebuild → Frozen-scene menus from one view off
  (and send the log).
- **Combat camera jumps in steps:** that is `steady_camera` (Camera → Steady camera in combat / events): fast camera
  swings are taken in one step. Raise `steady_camera_speed` to hold fewer swings, or turn it off.
- **Low video memory in Stereo Rebuild:** the independent UI's layers take about 0.75 GB at 4480 x 2668. If they can
  not be made, the log says so and the UI stays in the drawn eye's picture (View → Stereo Rebuild → Independent
  full-rate UI off does the same).
- **First person: the head or hair still shows:** Camera → First person → "Hide nearer than" up (0.3).
- **Stereo Rebuild too slow:** View → Stereo Rebuild → Preset: Performance.
- **Stereo Rebuild: reflections or glass shimmer in one eye while moving:** Preset: Default (best).
- **Stereo Rebuild: a black edge flashes while turning:** Advanced → Frames queued ahead: 1.
- **Double image or shimmer in Stereo Rebuild, synchronized or alternate eye:** set the game's Anti-aliasing to
  FXAA and Motion blur off. These methods draw the two eyes in turn, and TAA mixes their frames.
- **Stereo Rebuild: an outline or smear beside close objects:** Advanced → Stereo Rebuild - fixes → Infill size or
  Adaptive infill strength up, or Show the sources (green = the eye's own last frame, red = invented infill).
- **Stereo Rebuild: the HUD in the rebuilt eye flickers:** View → Stereo Rebuild → Full-rate UI off (the drawn
  eye's HUD is moved over instead).
- **Logos still play / the title screen races:** Advanced → Start-up → Skip logos at start (off), or change
  "Logo skip: longest". Any button ends the skip.
- **Sharper picture in head (mono) mode:** Advanced → Window → Game render resolution = headset (full density,
  about a third more pixels). Synchronized and alternate eye are already 1 : 1.
- **Reconstruction depth too strong / weak:** View → Reconstruction → Depth strength.
- **HUD in the wrong place:** HUD → Where the UI starts, or the UI picker.
- **Pause menu / title stays 3D:** press `HOME` while it is up.
- **Find which part of LADVR causes a problem:** `debug_off = all` in `ladvr_config.txt`, then narrow it down with
  `context`, `compositor`, `xr`, `camera`, `dof`, `input`, `window`, `modes` (comma separated).

Source and build: `source` folder. History: `CHANGELOG.md`. Build notes: `LADVR-0.8.7-build-notes.pdf`.

---

## 🛠️ For modders

`NOTES.md` has the exe report: signatures, offsets (exe+RVA), the camera and render-view disassembly, the frame
timer, graphics.ini keys and the design of each part. `CHANGELOG.md` and `LADVR-0.8.7-build-notes.pdf` give the root
cause of every fix with its addresses. `source/tools/verify_signatures.py` checks every signature against your exe.

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | The VR framework: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **GOTGVR** | The base mod: compositor, frame pacing, VR panel, diagnostics, setup check |
| **GOTGVR** | Stereo Rebuild (AER-infill), Invisible Infill and Full-rate UI: the method, its passes and its rules |
| **DD2VR** | The centre-view reconstruction infill |
| **Tensai37 / JudgmentVR** | Same-engine camera layout, frustum + crop, first person approach |
| **etra0 / yakuza-freecam, LADFreecam** | Camera and game speed control research |
| **YakuzaLikeADragon-HeadTracking** | The look-at camera layout |
| **NVIDIA** | NVAPI (MIT): variable rate shading definitions |
| **Vernon Adams, The Oswald / Anton Project Authors** | Anton, Oswald (SIL OFL 1.1) |
| **Kinuta Font Factory (Yuji Project)** | Yuji Syuku (SIL OFL 1.1) |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Khronos Group** | OpenXR SDK and loader (Apache 2.0) |

<sub>Yakuza: Like a Dragon is a trademark of SEGA / RGG Studio. Unofficial fan mod; no game files included. You need your own copy of the game.</sub>
