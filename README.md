# Pad Practice 🥁

**A free, open-source practice trainer for electronic drum pads and e-drum kits.** Plug your pad in over USB, play along, and see every hit graded live: how many milliseconds early or late it landed, which hand you used, and how even your dynamics are.

**[Open Pad Practice at padpractice.pro](https://padpractice.pro)**. It runs in Chrome or Edge on a computer or Android. Nothing to install, no account, no ads.

![Pad Practice during a beat lesson: the pad unit lights the next pads, the timing meter shows how late a hit landed, and the beat grid grades every note](screenshots/01-practice-dark.png)

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/02-session-report.png" alt="Session report with timing per count and per sound, and a replay timeline"><br><b>Session report.</b> Where you rush or drag, timing per count and per sound, and a replay of every hit.</td>
    <td width="50%"><img src="screenshots/03-progress-dashboard.png" alt="Progress dashboard with accuracy and tempo charts over 30 days"><br><b>Progress.</b> Accuracy and top tempo over 30 days, your best tempo per drill, and what you play most.</td>
  </tr>
  <tr>
    <td><img src="screenshots/04-30-day-course.png" alt="The 30-day course with one lesson per day"><br><b>30-day course.</b> One lesson a day, from single strokes to odd time signatures.</td>
    <td><img src="screenshots/05-beat-maker.png" alt="Beat maker grid with a groove loaded"><br><b>Beat maker.</b> Build a groove, practice it, and export it as MIDI for your DAW.</td>
  </tr>
  <tr>
    <td><img src="screenshots/06-beat-library.png" alt="Beat library with grooves from different styles"><br><b>Beat library.</b> Grooves shared by drummers, ready to listen to, open, or practice.</td>
    <td><img src="screenshots/07-practice-light.png" alt="Practice screen in light mode"><br><b>Light mode.</b> Or dark, or automatic to match your device.</td>
  </tr>
  <tr>
    <td><img src="screenshots/09-midi-monitor.png" alt="MIDI monitor listing hits, a controller message, and a kit change"><br><b>MIDI monitor.</b> Everything your devices send: hits with their pad names, kit changes, knobs, and pedals.</td>
    <td><img src="screenshots/10-sound-output.png" alt="Sound output picker with a Focusrite interface selected"><br><b>Sound output.</b> Play the click and backing tracks through your audio interface, for example a Focusrite or your pad’s own USB audio.</td>
  </tr>
  <tr>
    <td><img src="screenshots/12-hi-hat.png" alt="Open hi-hat cued on the hi-hat pad with an Open badge, and round open notes in the step grid"><br><b>One hi-hat pad.</b> Open and closed hi-hat on the same pad, like a real kit. With a hi-hat pedal, your foot decides and Pad Practice checks it.</td>
    <td><img src="screenshots/13-plug-and-play.png" alt="Setup card after plugging in an SPD-SX PRO, with the kit name on the pad screen"><br><b>Plug and play.</b> Plug in an SPD-SX PRO: pads mapped, kits followed with their names, and Listen first played on the pad’s own sounds.</td>
  </tr>
  <tr>
    <td><img src="screenshots/11-kit-following.png" alt="Follow your pad's kits, with a layout per kit for two devices"><br><b>Kit following.</b> Each kit on your pad or drum module gets its own layout, and Pad Practice switches with you.</td>
    <td align="center"><img src="screenshots/08-phone.png" alt="Pad Practice on a phone screen" width="230"><br><b>Phone.</b> The same app on a phone screen.</td>
  </tr>
</table>

<sub>Screenshots use demo data.</sub>

## Features

**Practice**
- Metronome with a one-bar count-in, 40–240 BPM, and a timing meter that shows every hit in milliseconds
- A pad unit that lights up the pad to hit next, with a step grid that grades every note
- One hi-hat pad for open and closed notes, with or without a hi-hat pedal. With a pedal, your foot decides and Pad Practice checks it.
- Rudiments: singles, doubles, paradiddles, six-stroke rolls, flams, drags, and more
- Beats, whole songs with fills, odd time signatures (3/4, 5/4, 6/8, 7/8), and polyrhythms
- Accents and ghost notes graded by how hard you hit
- Strict, normal, and relaxed timing windows (±15, ±30, ±50 ms)
- Backing tracks in seven styles, a gap click that drops out to test your inner time, and a speed builder that finds your top clean tempo
- A report after every session, with a replay of your playing

**Learn and track**
- A 30-day course with one lesson a day
- Daily challenges, levels, XP, and 18 trophies
- A progress dashboard with accuracy and tempo over time
- Progress saved in your browser, with backup and restore

**Make music**
- A beat maker with MIDI export for your DAW and share codes for other drummers
- A beat library that anyone can add grooves to
- Seven synthesized drum kits, or load your own samples as a kit

**Works with your gear**
- Any pad, drum module, or MIDI controller that sends notes over USB
- Plug and play for the Roland SPD-SX PRO: pads mapped, kits followed, and Listen first played on the pad's own sounds
- Read my SPD (beta): reads an SPD-SX PRO's kit names and pad sounds over USB, so the app's pads match every kit and follow your kit changes
- Layouts that follow your kits automatically when your device sends a program change
- Sound output to any audio interface your browser can see
- A MIDI monitor, automatic latency calibration, and tempo sync that sends MIDI clock to your pad

## Getting started

1. Connect your pad or drum module to your computer with a USB cable. Most work without a driver. On the Roland SPD-SX PRO, set Driver Mode to GENERIC, or use VENDOR with Roland’s driver.
2. Open [padpractice.pro](https://padpractice.pro) in **Chrome** or **Edge**. Safari and iPhone can’t use MIDI in the browser.
3. Press **Connect pads** and allow MIDI access.
4. Press **Learn all notes** under the pads and hit each real pad in turn. An SPD-SX PRO is mapped for you, so you can skip this step.
5. Pick a drill or beat, press **Start** (or the space bar), and play along.

Tips:
- If steady playing always reads late, open **Settings → Connection** and press **Calibrate automatically**.
- To make layouts follow your kits, your pad has to send a program change when you switch kits. On the SPD-SX PRO: **MENU → SYSTEM → SYSTEM MIDI**, set **Program Change Tx** to ON.
- To hear the click through your audio interface, open **Settings → Connection → Sound output** and press **Find sound devices**.
- The **Guides** tab in the app has illustrated walkthroughs for connecting and mapping your pads, plus troubleshooting.

## Running locally

It’s a single HTML file with no build step. Web MIDI needs a secure context, so serve it from localhost instead of opening the file directly:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## How it works

Your pad sends a MIDI note-on message (note number and velocity) for each hit. Pad Practice schedules the click with the Web Audio API, records the exact time of every step, and compares each hit’s timestamp with the nearest step to get the offset in milliseconds. Kit changes arrive as MIDI program changes (or, with Read my SPD, from the SPD-SX PRO's USB serial port, using the read-only protocol worked out by the MIT-licensed [spdsx-pro-kitedit](https://github.com/jvolker/spdsx-pro-kitedit) project), the hi-hat pedal as a controller (often CC 4) or as different notes for open and closed, and sound output uses the browser’s audio output selection.

## Contributing

Ideas, bug reports, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a beat to the library or send a change. Please open an issue first for larger changes so we can talk them through.

Changes per version are in [CHANGELOG.md](CHANGELOG.md).

## Disclaimer

This is an independent community project and is not affiliated with, endorsed by, or sponsored by Roland Corporation. Roland and SPD-SX are trademarks of Roland Corporation.

## License

[MIT](LICENSE)
