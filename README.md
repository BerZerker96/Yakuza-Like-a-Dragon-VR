<div align="center">

<img width="2064" height="1152" alt="y7" src="https://github.com/user-attachments/assets/fc155c9f-f2dd-4b0f-bc3d-e6da1aa1c5ec" />


# 🐉 Yakuza: Like a Dragon VR (LADVR)

**Play Yakuza: Like a Dragon on PC in VR**

![version](https://img.shields.io/badge/version-0.9.32--alpha-8e44ad) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>


<img width="5118" height="2671" alt="y76" src="https://github.com/user-attachments/assets/996b3a79-cdfe-46f5-926d-8d01236a628b" />



---

## 📦 Install

1. Copy `dxgi.dll` and `ladvr_config.txt` from the `mod` folder into the game's main folder.
   - Steam: `...\Yakuza Like a Dragon\runtime\media`
   - Microsoft Store / Game Pass: enable **Mods** for the game in the Xbox app and use the folder it opens.
   - Another mod already named `dxgi.dll` (ReShade, an ASI loader)? Rename it `dxgi_chain.dll`; LADVR loads it.
   - Already have a `ladvr_config.txt`? Keep yours and copy only `dxgi.dll`.
2. Start your VR software, then start the game the normal way. VR starts when the game opens its window.
---

## ✨ Features

- **3D methods** (`F8` to cycle; first in the VR panel's list):
  - **Stereo Rebuild** (default): the game draws one eye a frame, left and right in turn, from that eye's own place;
    the other eye is rebuilt from that frame's picture and depth, and what it could not see is taken from its own last
    real frame. Both eyes get a new image every frame at the game's full frame rate. The HUD of the rebuilt eye comes
    from the game's own UI draws, drawn a second time at that eye's place (**Full-rate UI**).
  - **Synchronized**: both eyes from the same game moment (exact geometry, world at half the frame rate).
  - **Alternate eye**, **Head (2D)**, **Flat virtual screen**.
  renders, so the game's own camera is never moved and the right stick works as normal.
- **Your headset's own resolution and field of view**, every eye cut 1:1, no pop-in at the edges.
- **First person** (`End`), eye height adjustable (`Page Up` / `Page Down`).
- **HUD in each eye** at your size, depth and height; hide HUD (`F7`).
- **Comfort:** level horizon, optional stable-world turning and snap turns, camera offsets.
- **Performance:** frame pacing at the headset's refresh rate, FPS limiter, fixed foveated rendering in every 3D mode
  (NVIDIA RTX 20 / GTX 16 and newer), automatic foveation in reconstruction.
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
