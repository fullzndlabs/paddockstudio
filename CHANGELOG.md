# Changelog

## PaddockStudio 0.1.0-beta.3 (December 28, 2026)

PaddockStudio turns your track day logs and videos into lap analysis and shareable videos with data overlays. This is a beta, so expect rough edges and please tell us what breaks.

**If you have an older beta, please update.** Your sessions, overlays and settings will still be there. This beta works fully until **March 28, 2027**. After that you can still open and analyze your sessions, but you need a newer version to import or export.

### New in beta 3

- **Windows, with video.** PaddockStudio now plays and exports video on Windows, and comes with an installer. Sessions can be opened on both Mac and Windows.
- **Cars.** Keep a page for each car with its mods and notes. Choose once which of your logger's channels is the throttle, brake, oil pressure and so on, and new sessions with that car use the same choices. Sessions you already have don't change unless you update them.
- **Drivers.** Add a name and description for everyone who drives, and pick them in a session.
- **Tracks.** Choose from more than 1,300 tracks around the world, or add your own. If your log has GPS, PaddockStudio suggests the track.
- **Logos and images on overlays.** Add PNG or JPEG pictures, including transparent ones. They're saved inside the overlay, so they're still there when you share it.
- **More kinds of data.** Show tire pressures and temperatures, boost, lambda, fuel level, battery voltage and more in graphs and gauges, if your logger records them.
- **Gauges for both laps.** When you show two laps side by side, each video now has its own gauges.

**Also better**

- Gauges no longer cover each other. Older overlays where they did are tidied up for you.
- Laps can only be compared if they're from the same track.

**Before you update:** beta 2 can't open sessions or overlays that you save in beta 3. If you share them with friends, ask them to update too.

### What you can do

- **Bring in a session.** Import logs and videos together. PaddockStudio finds the laps and lines up each video with your data using GPS, engine sound, motion or the camera's clock. You can also line it up by hand.
- **Analyze your laps.** See speed, throttle, brake, steering, gear and more on one timeline, alongside your video and a track map. If your log has both pedals, the map shows where you were on the throttle, braking or coasting.
- **Compare laps.** Compare with another of your laps, or a lap from a friend's session at the same track.
- **Add an overlay.** Start from a ready-made overlay or design your own with dials, bars, numbers, graphs, a track map, a lap timer, G-force, a steering wheel and your own images. Choose the gauges' colors and share your overlays as files.
- **Export the video.** Save your best lap, any other lap or the whole video as an MP4, up to 4K. You can adjust the picture and sound, or show two laps side by side.

### What you need

- **Mac:** Apple Silicon (M1 or later). Intel Macs aren't supported yet. macOS 15 or later is best. It should open on macOS 11 to 14, but moving things to the Trash from the app won't work there. So far it has only been tested on macOS 26.
- **Windows:** 64-bit Windows 10 or later. This version is newer than the Mac one and has had less testing.
- **Logs:** RaceChrono (`.rcz`, `.vbo` or `.csv`). VBO and CSV files from other loggers may work too, but have had little testing.
- **Videos:** MP4 or MOV, in H.264 or HEVC.

### Install on a Mac

1. Download the file ending in `macos-arm64.dmg` below and open it.
2. Drag PaddockStudio to Applications.
   If you have an older version, quit it first, then choose **Replace**.
3. Open PaddockStudio. macOS will block it the first time, because this beta isn't notarized by Apple yet.
4. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. You only need to do this once per version.

### Install on Windows

1. Download the file ending in `windows-x64-setup.exe` below and open it.
2. If you see "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the beta isn't signed yet.
3. Follow the steps. You don't need to be an administrator. If you have an older version, close it first.

If you can't run installers, download the file ending in `windows-x64.zip` instead, unzip it and open `PaddockStudio.exe`.

Only download PaddockStudio from this page.

### Good to know

- **Your files stay on your computer.** PaddockStudio works offline and doesn't upload anything.
- **Your originals aren't changed.** Logs are copied into the session. Videos stay where they are, so if you move one, it shows as missing until you point PaddockStudio to it.
- **If a video doesn't play or export properly,** open Settings and turn off **Use hardware acceleration**. It's slower, but works with more computers. PaddockStudio also switches to this by itself if your computer can't read a video.
- **The less common data may need setting up.** RaceChrono's `.rcz` files don't name every channel, so you may have to choose the right one yourself, once per car.
- **Not included yet:** sector times, satellite maps and AiM files.

### Tell us what you think

[Report a problem or suggest a feature](https://github.com/fullzndlabs/paddockstudio/issues). For problems, include your PaddockStudio version (this is 0.1.0-beta.3), your macOS or Windows version, your logger or camera, and what you were doing. If a log won't import, a sample file helps a lot, but issues are public and logs show where you drove, so only attach one you're happy to share.

## PaddockStudio 0.1.0-beta.2 (December 26, 2026)

PaddockStudio turns your track day logs and videos into lap analysis and shareable videos with data overlays. This is a beta, so expect rough edges and please tell us what breaks.

**If you have beta 1, please update.** Your sessions and overlays will still be there.

### New in beta 2

- **Exported videos have a small "Made with Paddock Studio" mark** near the bottom left. It moves out of the way of your gauges, and you can see where it goes in the preview and the overlay designer.
- **Betas now expire.** This one works fully until **March 26, 2027**. PaddockStudio reminds you during the last two weeks. After that you can still open and analyze your sessions, but you need a newer version to import or export.

### What you can do

- **Bring in a session.** Import logs and videos together. PaddockStudio finds the laps and lines up each video with your data using GPS, engine sound, motion or the camera's clock. You can also line it up by hand.
- **Analyze your laps.** See speed, throttle, brake, steering, gear and more on one timeline, alongside your video and a track map. If your log has both pedals, the map shows where you were on the throttle, braking or coasting.
- **Compare laps.** Compare with another of your laps, or a lap from a friend's session.
- **Add an overlay.** Start from a ready-made overlay or design your own with dials, bars, numbers, graphs, a track map, a lap timer, G-force and a steering wheel. Choose their colors and share your overlays as files.
- **Export the video.** Save your best lap, any other lap or the whole video as an MP4, up to 4K. You can adjust the picture and sound, or show two laps side by side.

### What you need

- A Mac with Apple Silicon (M1 or later). Intel Macs and Windows aren't supported yet.
- macOS 15 or later is best. It should open on macOS 11 to 14, but moving things to the Trash from the app won't work there. So far it has only been tested on macOS 26.
- **Logs:** RaceChrono (`.rcz`, `.vbo` or `.csv`). VBO and CSV files from other loggers may work too, but have had little testing.
- **Videos:** MP4 or MOV, in H.264 or HEVC.

### Install

1. Download the `.dmg` file below and open it.
2. Drag PaddockStudio to Applications.
   If you have an older version, quit it first, then choose **Replace**.
3. Open PaddockStudio. macOS will block it the first time, because this beta isn't notarized by Apple yet.
4. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. You only need to do this once per version.

Only download PaddockStudio from this page.

### Good to know

- **Your files stay on your Mac.** PaddockStudio works offline and doesn't upload anything.
- **Your originals aren't changed.** Logs are copied into the session. Videos stay where they are, so if you move one, it shows as missing until you point PaddockStudio to it.
- **Sessions may not open in older versions.** Newer versions can open sessions from older ones, but not always the other way around.
- **Not included yet:** sector times and satellite maps.

### Tell us what you think

[Report a problem or suggest a feature](https://github.com/fullzndlabs/paddockstudio/issues). For problems, include your PaddockStudio version (this is 0.1.0-beta.2), your macOS version, your logger or camera, and what you were doing. If a log won't import, a sample file helps a lot, but issues are public and logs show where you drove, so only attach one you're happy to share.
