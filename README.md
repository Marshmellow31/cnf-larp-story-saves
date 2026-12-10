# CNF-Larp saves, settings, and benchmarks

- [Harshil](harshil/) contains the [laptop handoff ZIP](harshil/cnf-larp-laptop-handoff.zip), [story saves ZIP](harshil/cnf-larp-story-saves.zip), and [detailed setup guide](harshil/SETUP.md). The standalone story saves ZIP contains the December 11, 2026 snapshot with 11 story save slots.
- [Meet](meet/) contains the [Series S capture notes](meet/README.md), [settings](meet/settings/), and [performance log](meet/performance.log).

## Install on another laptop

1. Locate the existing game folder containing `game_scarlett_master.exe`. If the 208 GB game is already there, keep it in place.
2. Check the laptop's GPU. For Windows/NVIDIA, download and extract the [CNF-Larp v1.2.3 full runtime](https://github.com/larpcity/larp/releases/tag/v1.2.3) into a separate folder. For another GPU, check the release notes for the matching build.
3. Run `configure.cmd` from the extracted runtime and give it the folder from step 1. It writes the computer's own `game-dir.txt`.
4. With Larp closed, back up any settings and saves you intend to replace. To use Harshil's profile, extract the handoff ZIP and copy the contents of `settings-overlay` into the Larp root. For the December 11 saves, extract the standalone story saves ZIP into `Larp/data/7952987A`. The `latest-saves-overlay` inside the handoff ZIP contains the December 7 snapshot.
5. Launch `series-s.cmd`, let the pipeline preparation finish, and check Load Game to verify the slots. Create a desktop shortcut to that CMD file if wanted. Use the default Microsoft Defender settings.

The detailed guide includes the archive checksum, folder layout, NVIDIA profile guidance, and a copyable Codex prompt. [Harshil's setup guide](harshil/SETUP.md)

## Compare against Meet's run

Meet's saved profile uses Series S, 1080p borderless, a 60 FPS cap, DLSS Performance with 0.5 sharpening, Frame Generation off, motion blur off, and automatic streaming. The capture reports six pipeline workers and Reflex On. At launch, the recorded session used DLSS Native with 2× Frame Generation before switching, so its statistics cover both configurations.

To reproduce the final profile, copy Meet's `options.ini` and `controls.ini` to the Larp root and `settings.ini` and `menu_style.ini` to `data/7952987A`. The captured `settings.xml` records the game-level settings under `data/7952987A/storage/settings`. Compare it with the destination copy before replacing hardware and display values. Verify six workers in the launch log or set `LARP_PRELOAD_THREADS=6` in `bin/launch.ps1` after it clears inherited LARP variables. To capture FPS samples, use `LARP_LOG=info` in the same section. Check the local NVIDIA profile independently for the destination GPU.

In Meet's 195 busy intervals of at least 3,000 draws per frame, the mean rendered rate was **28.1 FPS**, the median interval frame time was **36.1 ms**, and **0.5%** of intervals fell below 20 FPS. For a cleaner comparison, record a fresh run with DLSS Performance and FG off from the start, after the pipeline cache is warm, on the same route or scene.
