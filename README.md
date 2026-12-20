<p align="center">
  <img src="https://raw.githubusercontent.com/IsaiahAnson/GripandFlip/main/assets/banner.svg" width="100%" alt="Grip &amp; Flip, a Grain Rot mod by Mentalize. Rotate held objects on all three axes. Hold Alt + mouse, Host or singleplayer, UE4SS." />
</p>

<h1 align="center">Grip &amp; Flip</h1>

<p align="center">
  <strong>3-axis rotation for held objects in Grain Rot — pitch and roll on top of native Q/E yaw.</strong>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/Game-Grain%20Rot%20(UE%205.7)-0f766e?style=flat-square" />
  <img alt="Framework" src="https://img.shields.io/badge/Framework-UE4SS%20Lua-1e3a5f?style=flat-square" />
  <img alt="Multiplayer" src="https://img.shields.io/badge/Multiplayer-Host%20%2F%20Singleplayer-10b981?style=flat-square" />
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/GripAndFlip/"><img alt="Thunderstore" src="https://img.shields.io/thunderstore/v/Mentalize/GripAndFlip?style=flat-square&label=Thunderstore&color=0f766e" /></a>
  <a href="https://github.com/IsaiahAnson/GripandFlip/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-d97706?style=flat-square" /></a>
  <br />
  <img alt="Lua" src="https://img.shields.io/badge/lua-%232C2D72.svg?style=flat-square&logo=lua&logoColor=white" />
  <img alt="Unreal Engine" src="https://img.shields.io/badge/unrealengine-%23313131.svg?style=flat-square&logo=unrealengine&logoColor=white" />
  <img alt="Steam" src="https://img.shields.io/badge/steam-%23000000.svg?style=flat-square&logo=steam&logoColor=white" />
  <a href="https://github.com/IsaiahAnson/GripandFlip"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=flat-square&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/GripAndFlip/"><img src="https://raw.githubusercontent.com/IsaiahAnson/GripandFlip/stats/downloads.svg" width="100%" alt="Download count and latest version on Thunderstore. Get it on Thunderstore." /></a>
</p>

---

**Grip & Flip** adds **3-axis rotation** for held objects in **Grain Rot**. The base game only lets you rotate grabbed loot and furniture around the vertical axis (`Q`/`E`). Grip & Flip adds full pitch and roll — tumble that armchair, hang that painting sideways, and stack crates at whatever angle you want.

---

## Controls (while holding an object)

| Input | Action |
| --- | --- |
| **Hold Left Alt + move mouse** | Rotate freely (horizontal = spin, vertical = tumble). Camera stays put while Alt is held. |
| **Arrow keys** | Hold for smooth rotation, tap for a small nudge |
| **Numpad 8 / 2 / 4 / 6** | Precise 15° steps (pitch / roll) |
| **Numpad 5** | Reset to vanilla upright |
| **Shift + Arrow keys** | Precise 15° steps — for keyboards with no numpad |
| **Shift + Backspace** | Reset to vanilla upright — for keyboards with no numpad |
| **Q / E** | Native yaw (untouched) |

Releasing or re-grabbing an object cleanly returns it to vanilla behavior.

---

## Requirements

- **Game:** Grain Rot (Steam, UE 5.7)
- **UE4SS Experimental:** Grab `UE4SS_v3.0.1-*.zip` from the [RE-UE4SS experimental release](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) (builds from Aug 2026 or newer)

---

## Installation

1. Install UE4SS: extract the UE4SS zip into `Steam\steamapps\common\Grain Rot\Helden\Binaries\Win64\` (so `dwmapi.dll` sits next to `Helden-Win64-Shipping.exe`).
2. Copy this repo's `UE4SS_Signatures` folder into the `Win64\ue4ss\` folder. **This step is required** — stock UE4SS cannot find three engine functions in Grain Rot's UE 5.7 build and will fail to start without these signatures.
3. Copy this repo's `Mods\GripAndFlip` folder into `Win64\ue4ss\Mods\`. The included `enabled.txt` activates the mod — no `mods.txt` editing needed.
4. Launch the game. You should see `[GripAndFlip] v17 loaded` in the UE4SS console/log.

---

## Multiplayer

- **Unmodded Friends Welcome:** Friends **do not** need the mod to play with you — nothing in the game files is modified, so modded and unmodded players join each other freely.
- **Host or Singleplayer Only:** **Rotation only works when you are the HOST** (or in singleplayer). The host's machine owns held-object physics; as a joining client your rotation would just fight the server's corrections, so the mod detects this and disables itself with a console message. If everyone in your group wants to grip and flip, take turns hosting.
- **Replication Behavior:** While you carry a tilted item, other players see it upright (the game replicates held rotation yaw-only). The moment you drop or place it, everyone sees the true orientation.

---

## How It Works

<details>
<summary><strong>Technical notes (for the curious)</strong></summary>

Grain Rot's grab system rewrites the held object's physics-handle target rotation as yaw-only every frame (that's the auto-upright behavior). Grip & Flip keeps a pitch/roll offset and re-composes it onto that target every frame from a hook on the player's animation update — after the game's write, before physics — so the game's own physics driver does all the actual movement.

Held-key and Alt state come from a tiny background PowerShell poller (`keypoll.ps1`) because querying key state through the engine's scripting bridge is fatally crash-prone on this UE4SS/UE 5.7 combination. The poller starts with the mod and exits with the game.

</details>

---

## Troubleshooting

- **UE4SS says "PS scan timed out" / game runs unmodded:** You skipped step 2 (the `UE4SS_Signatures` folder). A game update can also invalidate these signatures; check this repo for updates.
- **Taps rotate but holding/Alt does nothing:** The key poller didn't start. Check the UE4SS log for a `keypoll` warning line.
- **`hook registration failed` in the log at startup:** Harmless; the hook registers automatically once you're in a level.

---

## Credits

- **UE 5.7 AOB Signatures:** Adapted from [UE4SS-RE/RE-UE4SS#1228](https://github.com/UE4SS-RE/RE-UE4SS/issues/1228) (posted by **aslavd**).
- **Mod Loader:** Built with [RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).

---

## License

All rights reserved — see [`LICENSE`](https://github.com/IsaiahAnson/GripandFlip/blob/main/LICENSE).

- **Permitted:** View the source code, and download, install, and use the released software for your own personal, non-commercial use.
- **Not Permitted:** Copying, modifying, merging, publishing, redistributing, re-uploading, sublicensing, or selling this software or any portion of it (in source or compiled form, including as part of another project, mod pack, or service) without prior written permission from the copyright holder.

For permission requests, contact Isaiah Anson through GitHub (`@IsaiahAnson`).

`Copyright (c) 2026 Isaiah Anson. All rights reserved.`
