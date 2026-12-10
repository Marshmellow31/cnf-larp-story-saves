# Set up CNF-Larp on the second laptop

The second laptop already has the 208 GB game folder. It still needs the CNF-Larp runtime, your settings, and your saves. Locate the folder that directly contains `game_scarlett_master.exe`. Its path can differ from the path on the original laptop.

## Give Codex this prompt on the second laptop

> Read this handoff and use the attached cnf-larp-laptop-handoff.zip. Find my existing 208 GB game folder and confirm it contains game_scarlett_master.exe. Check my GPU and choose a compatible full CNF-Larp release. For Windows/NVIDIA, use the pinned v1.2.3 full package to reproduce the original setup. Verify the package hash, install it in its own folder, point configure.cmd at the existing game folder, and apply the supplied settings and saves. Back up any files before overwriting them. Make a Series S desktop shortcut and verify the game reaches its menu. Tell me any settings you adapted for this GPU.

## Install and restore

1. Check the laptop GPU. On Windows with a supported NVIDIA GPU, extract the **v1.2.3 Windows FULL ZIP** to its own directory, such as `C:\Games\CNF-Larp`. On AMD, pick the appropriate AMD full build from the release list and use FSR in place of DLSS if applicable. The original configuration was tested on an RTX 4060 Laptop GPU.
2. In the extracted Larp folder, run `configure.cmd`. Enter the folder that directly contains the existing `game_scarlett_master.exe`. This writes the second laptop’s own `game-dir.txt`. Keep the existing 208 GB game folder in place.
3. With Larp closed, copy the **contents** of `settings-overlay` from the handoff ZIP into the extracted Larp root. The root is the folder containing `series-s.cmd`. Back up any files the overlay would replace.
4. Import exactly one save snapshot. To use the saves in the handoff ZIP, copy the **contents** of `latest-saves-overlay` into the Larp root. For GitHub alone, extract the repository’s `cnf-larp-story-saves.zip` into `Larp\data\7952987A`, so the `saves` and `storage` folders are both under `Larp\data\7952987A`. If the destination already has saves, back them up and check for slot conflicts or a differing save-provider folder before importing. The standalone ZIP contains the December 11 snapshot with 11 story save slots.
5. Start `series-s.cmd` and allow the first shader and pipeline preparation to finish. Create a desktop shortcut to that CMD file on the second laptop. Check the startup log under `Larp\logs` and check the imported slots in the game’s Load Game menu.

- [Official v1.2.3 release](https://github.com/larpcity/larp/releases/tag/v1.2.3)
- [Windows NVIDIA FULL ZIP](https://github.com/larpcity/larp/releases/download/v1.2.3/larp-v1.2.3-windows-FULL.zip)
- [Other GPU builds](https://github.com/larpcity/larp/releases)
- [Public save repository](https://github.com/Marshmellow31/cnf-larp-story-saves)
- [Public save ZIP](https://github.com/Marshmellow31/cnf-larp-story-saves/raw/main/harshil/cnf-larp-story-saves.zip)

Windows/NVIDIA full ZIP SHA-256

`FE327978F17801C4FB8E0AFB344DB21D95FE9382C462578DB70C8ADF6FD37449`

## Current settings and recent changes

- The original laptop runs v1.2.3 in **Series S**, at **1920×1080**, **DLSS Balanced**, **Frame Generation off**, and **borderless**. During play, the menu cycled through several DLSS modes and saved Balanced last.
- The launcher sets the **60 FPS cap** and **automatic streaming budget**. The game’s own saved XML still reports a desired FPS of 30. The launcher's 60 FPS setting is the effective cap. Worker count is automatic. The last log showed **4 workers** on the original laptop.
- The ZIP contains exact copies of the current Larp INIs, the game’s settings XML, the saved game settings profile, and the current launcher scripts under `reference`. The full release supplies the launchers and runtime DLLs.
- The December 7 laptop handoff ZIP includes the **35.64% Coffee Break autosave** saved at 9:24 p.m. IST on Dec 7, 2026. The furthest manual save is **Moses at 32.67%**.

## NVIDIA shader-heap command

The original laptop reports a **1,024 MiB** Larp NVIDIA shader heap. PowerShell history confirms a command setting it to 1,024 MiB. The contents of a separate closed CMD session could not be verified. This is the CMD equivalent for a supported **8–10 GB NVIDIA** GPU. Check the laptop’s GPU and the project guidance before applying it. The setting belongs to the NVIDIA driver on each PC.

```bat
cd /d "C:\Games\CNF-Larp"
bin\larp.exe nv-profile
:: If the NVIDIA profile needs the 1,024 MiB setting, use Administrator CMD:
bin\larp.exe nv-profile --mb 1024
```

Replace `C:\Games\CNF-Larp` with the extracted Larp directory. Open a new Administrator CMD and run the `cd /d` command again if elevation is needed. AMD and Intel GPUs do not use the NVIDIA profile command. [Larp setup and NVIDIA shader-heap guidance](https://github.com/larpcity/larp/blob/v1.2.3/docs/setup-and-quickstart.md)

## Microsoft Defender

Keep real-time protection on and use the default settings. The optional Defender exclusion is unnecessary for the initial setup. If a file is blocked, check the filename and detection under Windows Security → Protection history. [Microsoft Protection History guidance](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)
