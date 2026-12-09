# Spectral Drift

A Winamp-style music visualizer that turns whatever you're playing into living visuals.

**Try it in your browser:** https://aarondoesit.github.io/spectral-drift/

**Windows app (free):** [Microsoft Store](https://apps.microsoft.com/detail/9P8FM3XZN945)

![Spectral Drift](screenshot.jpg)

## What it does

Thirty-one visualizers, grouped the way you reach for them: Hyperspace (endless zooms through space or your own picture, plus Plasma, Lightning and Flame), Sound Weaver (fly through glowing 3D ribbons the music writes as it plays), Music Box (every note the music plays draws its own line on a slowly turning drum: the notes set the lines, not the loudness), 3D Worlds (fourteen scenes drawn on your graphics card, with a free camera; on a PC and in the Android phone app), Ink (a real fluid you stir, that can pour the colors of your picture), Swarm, Mandala (keep it as a PNG), Laser show (it draws words too), Reaction-diffusion, Life, Artwork ring (your album art inside a spectrum ring), 98 classic MilkDrop presets (242 with the extra pack, with favorites and a hide list), an AVS-style effect stack, the Classic analyzer and Reactor — plus five where the music is the mathematics:

- **Harmony Lattice** — the twelve notes laid out so that a perfect fifth is one step right and a major third one step up, which makes every small triangle a chord: up for major, down for minor. The notes playing light up, chords fill in as glowing plates, and the view drifts toward whatever key the music is in (the average of the notes around the circle of fifths).
- **Cymatics** — sand on a vibrating plate. A plate mode's pitch goes as √(n²+m²), so every note sounding is matched to the standing wave whose pitch it is: one note draws a clean Chladni figure, a chord draws the sum of them.
- **Sound Terrain** — the spectrum's own history as a landscape you fly over. Each slice becomes one ridge and stays where it was cut; by default a new slice is cut every quarter beat, so the rhythm lines the ridges up into bars.
- **Attractor** — a chaotic system (Lorenz, Rössler, Thomas, Aizawa, Halvorsen, De Jong, Clifford) whose constants *are* the bass, mids and highs, so the music chooses the shape the equations settle into; kicks and snares knock the point onto a new path.
- **Song Memory** — every moment of the track compared with every moment before it, the self-similarity picture Foote brought to music analysis. A repeated chorus draws a line parallel to the diagonal, a held section fills a block, and a checkerboard slid along the diagonal finds the edges between sections as it plays.

New in 1.7, eleven more:

- **Neon stage** — **LED Stage** (a club LED wall with a spectrum ring and mirrored bar walls, sweeping beams, haze and a crowd, over your own photo if you set one), **Neon Wave** (a glowing spectrum wave on a tiled floor that mirrors it like liquid, with a tunnel of light beside it), **Spectral Ribbon** (rainbow ridgelines of the spectrum stepping back into the distance), **Synthwave** (neon sun, spectrum mountains and an endless grid road) and **Phosphor scope** (an oscilloscope tracing the waveform with afterglow).
- **Trance** — **Julia fractal drift** (a Julia set whose constant rides the edge of the Mandelbrot set with the music; drag to steer), **Flow field**, **Lava lamp**, **Aurora** (a crimson sky, a green curtain on the horizon, drifting clouds and mountains), **Water ripples** (beats drop ripples into a dark pool) and **Photo warp** (your photo bends, ripples and glitches to the beat).

Bass, mid and high each drive the picture their own way, kicks, snares and hats hit harder, and Dynamics decides how calm quiet music looks. **Bright** dims or lifts every visualizer at once without changing how it reacts. Load a picture, or turn on the camera, and every image scene uses it. **Touch ripples**: press or drag the picture and it ripples like water, on any visualizer (switch it off under Post effects & color). **Post** adds bloom, scanlines, pixelate, strobe and VHS on top of any visualizer, and **Color grade** is one grade for everything. Mutate or randomize the dials, then **Undo** (Backspace) if you liked it better before.

Save any picture you like as a named look, make one your startup look, crossfade between looks, and export or import them as a file. Drop several tracks on the picture to queue them.

## Your photo, and split screen

The picture button on the visuals (or **B**) opens **Background & split screen**. Choose a photo and it sits behind any visualizer: set how see-through it is, how opaque the visualizer is over it, a blur, and how they mix (Glow lets the photo through the dark parts of the visuals). The photo stays on your device. **Split screen** puts the visualizer on top and a liquid mirror of it below, over a looping clip (night ocean, neon rain, liquid chrome, ink, lava, aurora) or your photo; tap the bottom half or press **V** for the next clip. The clips were made with Higgsfield and speed up with the music.

## Controls

The controls you reach for most are always in view: the visualizer and its scene (with Prev, Random and Next), Play with one **Source** menu (demo loop, a track or a queue of them, the microphone, or what your computer is playing), **Bright**, **Vol** and **Save**. Below them, **Feel** has four sliders (Reaction, Motion, Color pulse, Trails) and a **Music focus** row (Balanced, Bass, Melody, Hits), then the visualizer's own dials, key dials first with the rest one tap away. On a touch screen, rest a finger on a slider for a moment and then slide it, so scrolling never changes a dial by accident. A saved look that needs 3D Worlds is grayed out and marked "PC only" on a device that cannot draw it. Everything else waits under **More**: the per-band drives and Dynamics, fine tuning, beat detection, **Auto-change** (off unless you turn it on; through scenes, your looks or every visualizer) and **Render quality** with a live fps readout. On a desktop, drag the edge of the side panel to make it wider.

## Help, tour and light theme

The first time you open Spectral Drift a short tour points out the few controls you need. **Help & settings**, at the bottom of the dials, replays the tour, opens a Help & FAQ sheet, and switches the controls between a dark theme, a light theme, or whatever your device is set to. The picture itself always stays dark.

## Your looks on every device

Saved looks stay on the device you made them on. To have them everywhere, press **Sign in with Google** under Saved looks — in the browser, in the Windows app (it opens your browser to sign in, then hands the sign-in back to the app) and in the Android app (Google's own account picker) — and they follow you to every device you sign in on with the same Google account. Signing in is optional. (A copy opened straight off the disk as a `file://` page can't sign in: Google needs a web address. Self-hosting your own copy? Add its address under Authentication → Settings → Authorized domains in the Firebase console; until you do, the sign-in button says so and names the address.) It stores your Google sign-in details (account ID, name, email address and profile picture link) and your saved looks in Google Firebase, used for nothing but syncing them. **Sign out** stops syncing; **Delete cloud copy** erases your looks and your sign-in record from it.

## On your TV

Press the cast button at the top right of the picture (or **C**) to send the visualizer to a Chromecast, an Android TV or any Google Cast device on your Wi-Fi. The TV draws the picture and follows every dial you move; the music keeps playing on the device you started from, which does the listening. Press it again to stop. It works the same from the browser, the Windows app and the Android app. In a browser without Cast support, its own **Cast…** menu still mirrors the tab.

No Chromecast? The Android app can feed any TV on the same Wi-Fi: tap the TV button on the picture and open the address it shows in the TV's web browser (Samsung, LG, Fire TV's Silk), or install Spectral Drift on a Fire TV and choose **Watch your phone**. The TV draws the picture itself, so it stays sharp, unlike screen mirroring.

## On a Mac

Use Chrome or Edge. Press ▶ for the built-in demo, or open **Source** to load a track or pick **Microphone**. To visualize what your Mac is playing (Spotify, YouTube…), pick **Source → System audio** and share your screen with **Share system audio** turned on; that needs Chrome 141 or newer on macOS 14.2 or newer. The video is dropped straight away; nothing is recorded or uploaded.

## Keys

Space play/pause · N / P next/previous · R random · E next visualizer · F fullscreen · H hide controls · S save the look on screen · C cast to a TV · B background & split screen · V split screen, next clip

No ads, no tracking. Made by Aaron Does It.
