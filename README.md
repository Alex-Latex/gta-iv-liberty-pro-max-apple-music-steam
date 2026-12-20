# Liberty Pro Max: Steam achievements + Apple Music on Independence FM (Mac)

The version I use myself: both extras together, for anyone who wants both without combining patches. They are separate options, **both off by default**, turned on in the launcher's Extras tab.

It is an extra for [Liberty Pro Max](https://github.com/Awis13/liberty-pro-max). **Made against Liberty Pro Max `main` at commit `b515cad` (after v0.7.0-beta). Status: tested by playing on an M1 Pro.** If you find a bug, tell me which of the two parts it is in. If you only want one, use the single repos: [Apple Music](https://github.com/Alex-Latex/gta-iv-liberty-pro-max-apple-music) or [Steam achievements](https://github.com/Alex-Latex/gta-iv-liberty-pro-max-steam-achievements).

## What is in it

1. **Apple Music on Independence FM:** your playlist as a radio station inside the game, with the host and the news, the music going down when they talk, song skipping, and the game choosing the songs. Full explanation (silent files, scan, blocks, options): [docs/apple-music.md](docs/apple-music.md).
2. **Steam achievements:** the achievements you earn also unlock on your Steam account. Details: [docs/steam-achievements.md](docs/steam-achievements.md).

3. **Bluetooth (AirPods and the like):** Spatial Audio off by default there, and a bigger audio buffer when you turn it on, so the sound does not break up: described at the end of the Apple Music document.

Music app quirks that shaped the design: [docs/music-app-quirks.md](docs/music-app-quirks.md).

## Install

No game and no compiled app here. You need your own GTA IV PC 1.0.8.0:

**Easiest:** run `./apply.sh` from this repository. It clones Liberty Pro Max and x86recomp at the tested commits, applies the patches and prints the build steps. Or do it by hand:

```bash
git clone --recurse-submodules https://github.com/Awis13/liberty-pro-max
cd liberty-pro-max
git apply /path/to/patches/liberty-pro-max.patch
git -C vendor/x86recomp apply /path/to/patches/x86recomp.patch
```

Then build as the original project explains (Builder or `install.sh`). Setup of each part is in its document.

## Credits and license

GPL-3.0, like Liberty Pro Max (Awis13). x86recomp is MIT. Audio technique: macIV-spotify-radio (DanishjeetSingh, MIT). Idea of both extras and testing: Alex-Latex. Do not publish a compiled app. Written with help from Claude (an AI assistant) and tested by playing.
