# Apple Music on Independence FM (Mac)

Your Apple Music playlist plays on **Independence FM** inside the game, like one more radio station: the host and the news come in between songs, the music goes down while the host talks, and everything follows the game's normal radio rules.

It is an optional extra for [Liberty Pro Max](https://github.com/Awis13/liberty-pro-max) (GTA IV PC 1.0.8.0 on Mac). **Status: tested by playing on an M1 Pro.**

## What it does

- Reads a playlist from the Music app (default "GTA IV") and plays it on the station you choose (Independence FM is number 18 in my game).
- Works with **Apple Music songs**. They are protected and cannot be copied into the game's User Music folder. The sound comes out of the Music app; the module puts it into the game's radio voices, so it **plays through the game's own mixer** (Doppler, car volume, filters).
- For each song of the playlist it makes a **silent MP3 of the song's real length** in User Music, named `Apple Music <number>.mp3`, with the song's real title inside. The game thinks it is an ordinary user track, so it plays its host, news and ads between songs.
- **The game decides which song comes next** (it picks a file). The Music app only plays what the game picked: the module does not force shuffle or repeat in it.
- By default the station plays **1 song and then a talk**, as the Windows game does. In the launcher you can choose up to 2, 3, 4 or 5 songs before the talk (see "Songs per talk").
- **The host and the news lower the music**, and it comes back up when they finish. It also goes down during phone calls.
- **Skip songs** while the radio plays: hold the d-pad left/right (controller) or press B / N (keyboard).
- Pausing always pauses: if you open the menu, leave the car or change station and come back, the same song goes on at the same second, however long you were away.
- When the game cuts a track, the song fades out. The Music app pauses when you leave the radio or the game.
- Adjustable gain, or automatic gain to match the stations' own level.
- **Also included: Bluetooth (AirPods and the like):** Spatial Audio is off by default there, and a bigger audio buffer when you turn it on, so the sound does not break up; see below.

## Install and use (Mac)

**This repository has no game and no compiled app.** As with Liberty Pro Max, you need your own copy of GTA IV for PC 1.0.8.0 and you build the app on your Mac (Builder or `install.sh`, as in the original project's docs), after applying these patches:

**Easiest:** run `./apply.sh` from this repository. It clones Liberty Pro Max and x86recomp at the tested commits, applies the patches and prints the build steps. Or do it by hand:

```bash
git clone --recurse-submodules https://github.com/Awis13/liberty-pro-max
cd liberty-pro-max
git apply /path/to/patches/liberty-pro-max.patch
git -C vendor/x86recomp apply /path/to/patches/x86recomp.patch
```

(If `vendor/x86recomp` is not a submodule in your copy, run the second command inside that folder.)

1. Build and install the app.
2. In the Music app, make a playlist (for example "GTA IV").
3. In the launcher, **Extras** tab, turn on **Music app on the radio**.
4. The first time, macOS asks for permissions: control the Music app, and capture its audio. Allow both. (If you build the app yourself, macOS asks again after each rebuild.)
5. Tell it the station, and the playlist if it is not called "GTA IV":

   ```bash
   defaults write io.github.awis13.liberty-pro-max MusicStation -int 18
   defaults write io.github.awis13.liberty-pro-max MusicPlaylist "name"
   defaults write io.github.awis13.liberty-pro-max MusicGainDb -float 3
   ```

   The number of any station is in `~/Library/Logs/gtaiv.log`: tune it in a vehicle and look for `music: radio playing: station N`. Without `MusicStation`, the module only writes those lines.
6. Open the game and, **once**, go to Settings > Audio > **Complete Scan** so the game reads the new files. Repeat the scan if you change the playlist or the songs-per-talk setting.
7. Get in a vehicle and tune in Independence FM.

Recommended: turn macOS **Game Mode off** in full screen (the Music app can stutter with it on).

## How it works: silent files, scan and blocks

The game only plays files from its `User Music` folder. So the module makes one **silent** MP3 for each track the game sees. The real music is played by Apple's Music app and mixed into the game's radio.

- **When the game picks a file, the module finds the song by the file's length** (one song per length, within 24 ms), asks the Music app to play it, captures the Music app's audio (a Core Audio process tap, macOS 14.2+) and writes it into the voices the game uses for that track. While it is tapped, the Music app is silent on the speakers; the game plays it.
- Each silent file lasts as long as the song it stands for. The game ends the track by its own clock, and then puts the host, the news or the ads, as always.
- **Songs per talk.** In the launcher, Extras tab, you choose how many songs in a row before the host: 1, or up to 2, 3, 4 or 5. With more than 1, the module groups the playlist into **blocks** of 1 to N songs, in a fixed shuffled order. Each block is **one silent file** whose length is the sum of its songs. For the game it is one long track; the module goes from one song to the next inside the block.
- **That is why the game's scan shows fewer tracks than your playlist.** With 275 songs and "up to 5" you get about 94 files (blocks); all 275 songs still play. With "1 song" there is one file per song.
- Each file's name has the Apple Music number of the song (`Apple Music <number>.mp3`); the title the game shows is the song's real title (or the first song's, in a block).
- If you change the playlist or the songs-per-talk setting, the files change: do **a Complete Scan** in Settings > Audio the first time after that.
- Up to 1000 songs per playlist; the game needs at least 5 tracks.

## Skipping songs

With your playlist on: **hold d-pad left or right for half a second** to go to the previous or next song (a short press still changes station, when you release). On a keyboard, **B** is previous and **N** is next. "Previous" restarts the song if it has played for more than 3 seconds. Holding d-pad down turns the radio off, as the game does.

## Changing station and coming back

If you come back to the station, the same song goes on exactly where it was: the time spent away does not count (the game restarts its track from zero; the module moves it to the song's position). The song only changes when it ends or you skip it. 

## Music app behaviours that affect the radio

The Music app has quirks that shaped this design (a song started alone has no queue and repeats; shuffle refills the queue with only about 5 songs; with repeat off its own endless list starts). That is why the game, not the Music app, chooses each song. The module also notices when the Music app jumps, repeats or stops by itself and handles it: details in [music-app-quirks.md](music-app-quirks.md).

## Also included: more audio buffer on Bluetooth (AirPods)

With AirPods or other Bluetooth headphones, the game's Spatial Audio can make the sound break up now and then (radio, menus and everything else). When the Mac's sound output is Bluetooth, this build keeps **150 ms more audio ready** in the output, so those cuts are caught up without a gap, at the cost of a little more delay. **In this build, Spatial Audio is off by default when the Mac's output is Bluetooth** (the music is captured and written into the radio, and the spatial mix over Bluetooth can break it up). You can turn it on again in the Extras tab, and your choice is kept; with other outputs nothing changes. If you do turn it on, the buffer helps: it is the Extras checkbox **"Spatial Audio: more buffer on Bluetooth"** (on by default; turn it off if you do not want the extra delay). To set another amount: `defaults write io.github.awis13.liberty-pro-max SpatialBufferMs -int 200` (0 to 500; it wins over the checkbox). The change is in `src/main.cpp` and in x86recomp's `mixer.cpp`; it does nothing with other outputs. If you want Spatial Audio on the speakers but off on Bluetooth, tick **"Spatial Audio: off when the output is Bluetooth"** in Extras (off by default; it is decided when the game starts).

## Options

All are `defaults write io.github.awis13.liberty-pro-max <Key> ...`. Only `MusicStation` is needed.

| Key | What it does |
|---|---|
| `MusicStation` (int) | Station where the music plays. |
| `MusicPlaylist` (string) | Playlist name; default "GTA IV". |
| `MusicGainDb` (float, -12..12) | Fixed gain. |
| `MusicAutoGain` (bool, default on), `MusicTargetDb` (float, default -15) | Automatic level to match the stations. |
| `MusicAtmosOff` (bool, default on) | Turns Dolby Atmos off in the Music app while the radio plays, and puts it back. |
| `MusicFadeMs` (int, default 0) | Fade-out when the game cuts a track. |
| `MusicMarginMs` (int 0-10000, default 0) | Extra silence at the end of each silent file (scan again if you change it). |
| `MusicConceal` (bool, default on) | Covers the short gaps the capture can leave. |
| `MusicTapDrift`, `MusicClock`, `MusicRepair` | Capture details for Bluetooth outputs. |
| `MusicVerbose`, `MusicDump` | Diagnostics: more log lines; a WAV of what the capture hears (up to 3 minutes). |

## Known limits

- Sometimes the game cuts a track before the song ends, because it uses its own clock: you hear a fade and the host comes in. The first song after tuning in is the most likely.
- Up to 1000 songs per playlist; each silent file is about 0.5 MB and the scan takes longer with more songs. I don't know how many the game itself can take.
- It does not use the game menu's "continuous mode" (not tested).
- Mac only. Not tested offline.
- A separate bug, not related: cars and the map jump now and then.

## Credits and license

Idea and support of Apple Music, and the silent-file-per-song design: Alex-Latex. Audio technique from [macIV-spotify-radio](https://github.com/DanishjeetSingh/macIV-spotify-radio) (DanishjeetSingh, MIT). Base: Liberty Pro Max by Awis13 (GPL-3.0). The changes in `wmvcore.cpp`, `xinput` and `mixer.cpp` are for the included x86recomp (MIT). These patches are GPL-3.0. **Do not publish a compiled app:** it contains code recompiled from Rockstar's executable. Written with help from Claude (an AI assistant) and tested by playing.
