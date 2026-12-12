# Grip & Flip

Grip & Flip (package `GripAndFlip`) is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It adds pitch and
roll to held objects, on top of the game's own Q/E yaw. `README.md` is the promise to users; the header of
`Mods/GripAndFlip/Scripts/main.lua` describes the host and client paths.

## Parts

- `Mods/GripAndFlip/Scripts/main.lua`: the whole mod. Step sizes and rates are constants at the top.
- `Mods/GripAndFlip/keypoll.ps1`: a PowerShell poller that writes held arrow and Left Alt state to a file in
  `%TEMP%`, because engine key-state queries crash this UE4SS/UE 5.7 combination.
- `Mods/GripAndFlip/enabled.txt` loads the mod. `UE4SS_Signatures/`: the UE 5.7 AOB signatures (UE4SS #1228).

## Commands

- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, solo and with a second player, with `UE4SS.log`.

## Rules for every change

1. **Nothing in the game files changes,** and friends without the mod can still join and play.
2. **The host owns held-object physics.** Only the host applies rotation to other players' held objects.
3. **The client-to-host format is a contract.** A client sends `axis * 1e6 + degrees * 10` through
   `PhysGrabRotate_Server` (axis 1 pitch, 2 roll, 3 yaw, 4 reset). The host leaves values below `MAGIC_MIN`
   to the game as normal yaw and zeroes the parameter after decoding. Changing this breaks mixed versions;
   the client log says the host must run v16 or later.
4. **Release returns to vanilla.** Dropping or re-grabbing clears the offset, Numpad 5 and Shift+Backspace
   reset to upright, and look input is restored when Alt mode ends or the mod disables itself after errors.
5. **The idle path stays cheap.** The per-frame hook uses cached references and address checks and makes no
   engine calls when nothing is held. No object scans per frame.
6. **The key poller stays contained.** One instance (named mutex); it exits when the game process is gone
   and deletes its key file. Don't widen what it reads or where it writes.
7. **Mod-manager installs keep working.** The poller is found next to the script first and launched from a
   copy in `%TEMP%`, because shimloader paths only resolve inside the game process.
8. **Controls match the README.** A changed or added binding changes the controls table. Q/E stay native.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- The README says a joining client is disabled; the v17 code sends rotation to a modded host. A PR that
  touches multiplayer must leave the README and the code saying the same thing.
- Bump the header comment, the `v.. loaded` log line and README install step 4 together.
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag any change to the RPC encoding, the key-file format or the poller launch.
- Skip style and naming, and problems that were there before the pull request.
