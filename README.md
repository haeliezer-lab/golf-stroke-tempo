<p align="center">
  <img src="icons/icon-192.png" width="96" height="96" alt="Golf Stroke Tempo icon">
</p>

<h1 align="center">Golf Stroke Tempo</h1>

<p align="center">
  A tempo trainer for your golf swing and putting stroke, with a calm box-breathing tab.<br>
  Frame-accurate beeps and lights. Runs in the browser, installs to your home screen, works offline.<br>
  No account, no ads, no tracking.
</p>

<p align="center">
  <b>English</b> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="docs/screenshot.png" width="640" alt="Golf Stroke Tempo in light mode (English) and dark mode (Japanese)">
</p>

---

## Open the app

**`https://<your-username>.github.io/golf-stroke-tempo/`**

*(Replace `<your-username>` with your GitHub username after publishing. See [docs/DEPLOY.md](docs/DEPLOY.md).)*

Open the link on your phone, tap the dial, and swing on the beeps.

## Features

- **Three modes**
  - **Long game** (フルショット): 3:1 tempo. Presets 18/6 · 21/7 · 24/8 · 27/9 · 30/10
  - **Short game** (アプローチ): 2:1 tempo, two tones (takeaway and impact) like putting. Presets 14/7 · 16/8 · 18/9 · 20/10 · 22/11
  - **Putting** (パター): two tones (takeaway and impact) timed like tour players: 0 = impact 1.00 s after takeaway (60 BPM), adjustable with − / + in 5 BPM steps from 40 to 100. **Stroke** and **Metronome** types, each with its own tempo. See [Putting](#putting).
- **Frame-accurate timing.** Presets are video frames at 30 fps. `24/8` means 24 frames back (0.80 s) and 8 frames down (0.27 s).
- **No drift.** Every beep is scheduled ahead on the phone's audio clock, so the rhythm stays exact over hundreds of reps.
- **No lost first tone.** Phones and Bluetooth earbuds power their audio down during the silent rest and can clip the next sound. While the timer plays, an inaudible 30 Hz signal at about −50 dBFS keeps the output awake, so the takeaway tone always plays.
- **Lights locked to the beeps.** Every color change happens on a beep, never in between, so what you see and what you hear always agree.
- **Putting pendulum view.** In putting mode, the corner button on the dial switches between **Circle**, **Bar** (backstroke to the right) and **Lefty bar** (backstroke to the left).
- **Two sounds.** Soft **Tone** or sharp **Beep**.
- **Rest between reps.** 1.0, 1.6 or 2.5 seconds.
- **Bluetooth delay** (in the settings panel). Wireless earbuds play sound late. Set the delay (−500 to 500 ms, steps of 10, or type a number) until the light changes exactly when you hear the beep. Leave it at 0 for wired headphones or the phone speaker. Below 0, the light changes before the sound.
- **Breathe tab: box breathing.** A calm, pastel-blue second tab: 5·5·5·5, in and out through the nose, with a gentle breath sound, a gong at the start, every minute and after the last set, and short encouraging lines. Set the length in sets or minutes. See [Box breathing](#box-breathing).
- **Settings (gear, top right).** Language, count-in, fading tones, playing with the iPhone silent switch on, reaction delay, Bluetooth delay, and backswing : downswing ratios, in one panel. See [Settings](#settings).
- **Focus mode.** Turn your phone sideways and only the timer is shown, as large as the screen allows. Turn it back to change settings.
- **Share.** The **Share this app** button at the bottom shows a QR code that opens the app at `https://haeliezer-lab.github.io/golf-stroke-tempo/`. Scan it with another phone's camera, or tap **Share link** to open the phone's share sheet (where that isn't available, the link is copied). The QR code is drawn black on white in every theme so it always scans.
- **English and Japanese** (switch in the settings panel), light and dark mode (follows your phone), and the screen stays awake while playing.
- **Private.** Everything runs on your phone. Settings are saved only on your device.

<p align="center">
  <img src="docs/states.png" width="560" alt="Full swing during the backswing, and the putting bar at impact">
</p>
<p align="center"><sub>Left: long game, during the backswing. Right: putting bar view at impact.</sub></p>

## How the timing works

### Long game and short game

Each preset is `X/Y` frames at 30 fps (1 frame = 33.3 ms).

| Cue | When | Sound (Tone) | Light |
|---|---|---|---|
| Get ready | before takeaway | | Pale green |
| Go | 250 ms before takeaway (reaction delay) | | Green |
| Takeaway | `t = 0` | D5 (587 Hz) | Ring fills green |
| Top of backswing | `t = X ÷ 30 s` | D5 (587 Hz) | Yellow, ring fills yellow |
| Impact | `t = (X + Y) ÷ 30 s` | A5 (880 Hz), slightly longer | Yellow with a flash |

Then the chosen rest, and the next rep starts. **Beep** uses 1 kHz for takeaway and top and 2 kHz for impact.

The **short game** plays only the takeaway and impact tones, like putting. There is no tone at the top and the light stays green until impact, so the downswing isn't hurried by a tone; the circle shows a quiet mark where the top falls. Impact comes at the same time as before, `(X + Y) ÷ 30 s` after takeaway.

### Putting

Two tones: the first at takeaway, the second at impact. Between them the stroke is split 2:1, so the putter head reaches the top of the backstroke at two-thirds of the time and comes back through the ball exactly on the second tone. There is no tone at the top; the circle shows a quiet mark where the top falls.

Set the tempo with **−** and **+** (press and hold to keep going). The setting is the BPM from tone to tone, shown as steps from **0 = 60 BPM, the tour average**: impact 1.00 s after takeaway. Each step is 5 BPM, from 40 (−4) to 100 (+8); **+** is quicker and **−** is slower. Tap the number to go back to 0. A new tempo starts from the next stroke (or the next bar in the metronome), so the beat never stumbles.

| Step | BPM (tone to tone) | Takeaway → impact | Back + down | Top → finish | |
|---|---|---|---|---|---|
| +8 (quickest) | 100 | 0.60 s | 0.40 + 0.20 s | 125 | |
| +6 | 90 | 0.67 s | 0.44 + 0.22 s | 113 | the earlier "90 BPM" setting |
| +4 | 80 | 0.75 s | 0.50 + 0.25 s | 100 | the earlier "80 BPM" setting |
| +3 | 75 | 0.80 s | 0.53 + 0.27 s | 94 | near the popular "76 BPM" |
| +1 | 65 | 0.92 s | 0.62 + 0.31 s | 81 | near Tour Tempo 18/9 (0.90 s) |
| **0** | **60** | **1.00 s** | **0.67 + 0.33 s** | **75** | **Tour average** |
| −2 | 50 | 1.20 s | 0.80 + 0.40 s | 63 | |
| −4 (slowest) | 40 | 1.50 s | 1.00 + 0.50 s | 50 | |

**Why 0 is 1.00 s.** The largest measured tour dataset (SAM PuttLab, 99 tour players) found a 670 ms backstroke and 317 ms from the top to impact, about one second in total, with a 2.1:1 ratio. Putting coach Phil Kenyon uses the same 0.66 + 0.33 s as his default. The popular "76 BPM" has no published measurement behind it: counted from takeaway to impact it would be 0.79 s, quicker than every tour player in the data. Players differ a lot in speed (about 0.9 to 1.4 s), so use 0 as a starting point and step until the stroke feels natural.

**Matching other devices.** Under the tempo, the third line shows the same stroke as a metronome timed from the **top to the end of the follow-through** would count it (Science&Motion's "about 75" at tour average). Capto reports backswing time, forward swing to impact time, total swing time and tempo; compare them with the back and down times above and the 2:1 ratio. Capto's and Quintic Ball Roll's metronomes don't publish what their beats mark, so match them by ear against the two tones, or by the seconds shown here.

**Two types:**
- **Stroke**: the two tones, then your rest.
- **Metronome**: a plain 4/4 metronome with no rest, every beat the same sound. It keeps its own tempo, separate from Stroke: **0 = 90 BPM**, from 40 to 160 BPM in 5 BPM steps. The dial shows only the BPM and four dots that light on the beats: no stroke, no ring and no colour changes. The rest setting is not used.

In the Stroke type, the light is green from the takeaway tone and turns yellow on the impact tone. In the bar views, the putter head travels back for two-thirds of the time, returns through the impact line exactly on the second tone, then follows through the same distance.


## Box breathing

A calm second tab for settling your nerves before a round or between shots. The pattern is **5·5·5·5**, breathing **in through the nose and out through the nose**.

| Side of the box | You | Sound | Inside the box |
|---|---|---|---|
| Up the left side | **Inhale** through the nose, 5 s | Soft nasal in-breath | Fills from the bottom, its surface level with the light |
| Across the top | **Hold**, 5 s | Silence | Stays full |
| Down the right side | **Exhale** through the nose, 5 s | Soft nasal out-breath | Empties, its surface level with the light |
| Across the bottom | **Hold**, 5 s | Silence | Stays empty |

One trip around the box is one **set** (20 seconds).

- **Length:** choose **Sets** (default 7) or **Minutes** and type a number or use − / +. Minutes always convert to whole sets (3 per minute), and a session **always ends after a complete set**, on the final bottom hold. Changing the length during a session lets the current set finish first.
- **Gong:** at the start, every minute, and after the last set. The first inhale begins 1.5 seconds after the opening gong, and every minute gong works the same way: it rings exactly one minute after the one before, 1.5 seconds before that minute's first inhale, so it never sounds on top of a breath.
- **Encouragement:** a short line fades in at each new set, in random order and never the same twice in a row, such as *"Just like practice."*, *"You've got this."* or *"Slow is smooth. Smooth is fast."*
- **Gentle motion:** like a breath, the light moves slowly through each corner and a little faster along the middle of each side. It never stops, and it still reaches every corner exactly on the 5-second mark. Behind it, the light leaves one continuous trail that fades slowly and evenly: brightest at the light, and completely faded by the time the light comes back around, so nothing is ever cut off. After the last set, the trail fades out with the closing gong.
- **Soft, smooth look:** no hard edges anywhere in the box. The light is a soft bead with a faint glow, the trail glows gently and has a rounded start, the track and the inner panel have softened edges, and the fill rises with a soft surface instead of a sharp waterline.
- **Calm colors:** muted, low-saturation blue-grey, light by day and dim at night. Research on color and emotion finds that saturation drives arousal and blue is the least arousing hue, so the tab avoids vivid tones.
- **Sound:** on (gong and breath) or off (light only). Can be switched during a session.
- **Keeps playing with the screen off.** The whole session is built as one audio track (in about 0.1 s) and played as media, so it keeps going when the phone locks or you switch apps: Android in the browser or home-screen app, and iPhone in **Safari**. iOS stops home-screen web apps in the background, so on iPhone use Safari for screen-off sessions. The lock screen shows play and pause, the track also plays with the iPhone silent switch on, and the lights catch up instantly when you come back. If a browser or viewer refuses to play the track as media, the same track plays through Web Audio instead, with identical sounds and timing (only screen-off playback is lost there).
- **Bluetooth delay:** uses the same value you set in the settings panel.
- **How to:** the steps are written under the controls, in English and Japanese.
- Turn the phone sideways for the box and the encouragement line only.

The breath sound is modeled on real nasal breathing: broadband airflow shaped by fixed resonances, with no pitch glide, softer highs than mouth breathing, a lighter in-breath and a warmer out-breath, each ending in a smooth fade. The gong is one clean tone per partial, so its long tail fades evenly without wobbling. Every sound sits at an exact sample position in the session track, and the light and countdown follow the track's own clock, so they change together. Starting a breathing session stops the golf timer, and switching back to Tempo stops the breathing.

<p align="center">
  <img src="docs/breathe.png" width="560" alt="Breathe tab in light mode (English) and dark mode (Japanese)">
</p>

## Settings

The gear at the top right opens the settings panel. **Language** comes first, then the options below. Each option starts at its usual value, so nothing changes until you switch it on. Everything is saved on your phone. Tap outside the panel, the ×, or the gear again to close it.

- **Count-in.** A quiet, lower tick before each takeaway, spaced like the gap from takeaway to the next tone (0.80 s before takeaway for 24/8; 1.00 s for putting at 0). When beats are more than about 1.8 s apart, people react to them rather than anticipate them (Repp & Su 2013), and a rest of 1.6 or 2.5 s puts the takeaway tone in that range. The tick lets you time the start. Not used in the metronome.
- **Fade the tones.** On every 3rd or every 2nd rep only the takeaway tone plays, so you keep the rhythm yourself. Motor-learning research finds that guidance on every attempt helps during practice but less in retention than guidance that is gradually reduced (Winstein & Schmidt 1990). The light still shows every step. Not used in the metronome.
- **Play on silent (iPhone).** Tones play even with the silent switch on (Safari 16.4 or later). Music from other apps pauses while the timer runs. Not needed on Android.
- **Reaction delay.** 0 to 500 ms, in steps of 10 (usually 250). The light turns green this long before the takeaway tone, so you can start right on the tone instead of reacting to it. Only the green comes early; the top and impact lights, the ring and the bar stay on their tones. At 0, it turns green with the tone. Long game, short game and putting stroke.
- **Bluetooth delay.** −500 to 500 ms (usually 0). Used by both the Tempo and Breathe tabs. See [Features](#features).
- **Backswing : downswing.** Long game 2.5, 3 or 3.5 (usually 3); short game 1.8, 2 or 2.2 (usually 2). The backswing time stays the same and the downswing follows the ratio, so 24/8 at 3.5:1 becomes 24/6.9 (0.80 s + 0.23 s). Tour players measure about 2.4 to 3.6 on full swings. For putting, 1.8, 2 or 2.2 changes only where the stroke turns in the bar and the circle; the tones stay at takeaway and impact.

## Install it like an app

After the site is live:

- **iPhone:** open the link in **Safari** → Share → **Add to Home Screen**
- **Android:** open the link in **Chrome** → ⋮ → **Install app** (or **Add to Home screen**)

It opens full-screen from its own icon and works without internet after the first visit.

> **iPhone:** turn off the silent switch, or the beeps may not play.

## Publish your own copy

1. Create a **public** repository named `golf-stroke-tempo`.
2. Upload everything in this folder, keeping the `icons/` and `docs/` folders.
3. **Settings → Pages** → Source **Deploy from a branch** → branch `main`, folder `/ (root)` → **Save**.
4. About a minute later the app is live at `https://<your-username>.github.io/golf-stroke-tempo/`.

Step-by-step guide, updating and troubleshooting: **[docs/DEPLOY.md](docs/DEPLOY.md)**

## Project structure

```
golf-stroke-tempo/
├── index.html             The whole app: markup, styles and script in one file
├── manifest.webmanifest   App name, icon and colors used by "Add to Home Screen"
├── sw.js                  Service worker that caches the app for offline use
├── icons/                 App icons: 192, 512, maskable 512, Apple 180
├── docs/
│   ├── DEPLOY.md          GitHub Pages setup and update guide (English and Japanese)
│   ├── screenshot.png
│   └── states.png
├── .nojekyll              Tells GitHub Pages to serve the files as they are
├── README.md
├── README.ja.md
├── LICENSE                CC0 1.0 (public domain)
└── OFL.txt                License of the built-in typefaces
```

No build step, no frameworks, no dependencies. All paths are relative, so it works at any address, including a GitHub Pages project URL or a custom domain.

## Run it locally

Opening `index.html` directly works for a quick look. Offline mode and installing only work over `https://` or `localhost`:

```bash
cd golf-stroke-tempo
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating

Edit, commit and push. Phones load the newest page whenever they have internet, so changes show up the next time the app is opened (if a phone had an older copy, open it twice).

If you change an **icon**, also bump `VERSION` in `sw.js`:

```js
const VERSION = 'golf-stroke-tempo-v3';   // was v2
```

## Browser support

Current Safari (iOS 15 and later), Chrome, Edge and Firefox. Uses the Web Audio API for timing, the Screen Wake Lock API where available, and a service worker for offline use.

**Dark mode:** the app follows your phone's light or dark setting. Some browsers darken pages on their own instead (Samsung Internet's dark mode, and some in-app browsers), which can leave white text on white. The app is built for this: everything that has text on it is drawn as a normal page element, so the browser recolours the text and what is behind it together, and where the browser lets it detect the darkening (Chrome, Android in-app browsers) the app switches to its own dark theme. On Samsung Internet you can also turn on **Labs → Use website dark theme**.

## Privacy

- No accounts, analytics, ads or cookies.
- Settings (language, mode, preset, putting tempo and type, settings panel options, sound, rest, Bluetooth delay, putting view, breathing options and last tab) are stored in your browser on your device only.
- No outside requests. The typefaces are built into the page, so the app looks the same offline from the very first visit.

## License

**Public domain (CC0 1.0).** Free to use, copy, modify and share for any purpose without asking. See [LICENSE](LICENSE).

The built-in typefaces (Barlow Condensed, Noto Sans JP, Cormorant Garamond and Shippori Mincho) keep their own license, the SIL Open Font License 1.1. See [OFL.txt](OFL.txt).

If it helps your game, let Hans know. He'd be very happy to hear it.
