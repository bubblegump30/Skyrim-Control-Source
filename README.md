# Skyrim Control 1.4.0

Corresponding source for the Skyrim Control 1.4.0 Vortex GPL Flat file (Nexus mod 201916, file 851257). The source ZIP was extracted from the exact installer archive and includes the plugin source, build scripts, notices, and pinned dependency sources. This repository distributes source only.

- [Download matching source](Skyrim-Control-1.4.0-Corresponding-Source.zip)
- [GPL v3 license text](LICENSE.txt)
- [Nexus mod page](https://www.nexusmods.com/skyrimspecialedition/mods/201916?tab=files)

Installer SHA-256: `c29ae7518daebc748a45758cbe1135a7484b6fcd6ad0a15d373784fec16f8472`  
Source ZIP SHA-256: `d3bd7695c80022cb726fc222349ce97c0e9ffdd5e8464639dd96e1735b3ae02f`

## Build

Extract the source ZIP and work from its root. On Linux with Proton or Wine configured, run:

```sh
python3 tools/fetch_toolchain.py
python3 tools/build.py
```

The fetch script prepares the pinned dependencies and downloads Microsoft build tooling. See the bundled README for setup details. For a native Windows build, prepare the same pinned dependency tree and run `python tools/build_windows.py` from an x64 Visual Studio Native Tools Command Prompt. The resulting plugin is `build/mod/SKSE/Plugins/SkyrimControl.dll`.

Skyrim Control is GPL-3.0-or-later. Credit to lnocriesl for the original Dragonborn's Codex, nesslowland for the upstream fork, and AdmetosChiharu for the Skyrim Control release. Refer to the archive's third-party notices for dependency licenses.
