# Changelog

## 2.4.1

- Read my SPD: understands the SPD-SX PRO's own reply format (its answers were being thrown away), switches on the USB ready signals the SPD waits for after being plugged in, and tries three times before giving up
- Read my SPD: the troubleshooting details now show the bytes sent and received
- Fixed: pressing Read my SPD while Pad Practice was already connecting could fail with "Failed to open serial port"

## 2.4.0

Read my SPD (beta)
- New in Settings → Connection: Read my SPD reads your SPD-SX PRO's kit names and the sound on every pad over USB. It only reads: nothing on your SPD changes. Chrome or Edge on a computer.
- The pads in the app now match each kit: named after your SPD's sounds (808 Kick, HH Closed…), with kick, snare, hi-hat and the rest worked out from those sounds, so beats light the right pads
- Each kit's own MIDI notes come from the SPD, so a hit lights the matching pad on every kit
- A kick or hi-hat on a trigger input (a kick pedal, a hi-hat trigger) gets a free square
- Kit changes are followed without any setting on your SPD: the SPD tells Pad Practice, or Pad Practice checks every few seconds when you're not playing
- After the first time, Pad Practice connects by itself when you open it. The pad screen shows the kit number and name, like the SPD's own screen
- Your own changes to a kit's pads are kept
- Details for troubleshooting, with a Copy button, in the same panel

## 2.3.0

Plug in and play
- Plug in an SPD-SX PRO and it's ready: pads 1 to 9 are mapped to its factory notes (60 to 68), with no Learn all notes needed. A card on the practice page shows what was set up. A layout you mapped yourself is kept.
- Listen first and taps on the screen play your pad's own sounds, so the demo sounds like your kit. This is on by itself for the SPD-SX PRO, and any pad or drum module that makes its own sound can turn it on in Settings → Pads.
- One tap plays the click through your SPD-SX PRO, so the click and your kit come out of the same headphones
- Kits 129 to 200 on the SPD-SX PRO show their real numbers
- Kit names: rename a kit's layout to the name on your pad, and the pad screen shows it whenever that kit is on
- The SPD-SX PRO's hi-hat pedal note (44) plays along and never counts as a wrong hit
- The MIDI monitor shows SPD-SX PRO kit numbers and names the hi-hat pedal note

## 2.2.0

One hi-hat, like a real kit
- Open and closed hi-hat now play on the same pad. When a beat has an open hi-hat, your hi-hat pad lights up with an Open badge, and the step grid shows one hi-hat row with round notes for the open ones.
- No pedal needed: hit your hi-hat pad and the beat decides whether you hear an open or closed hi-hat
- Hi-hat pedal setup in Settings → Pads → Hi-hat: hit your hi-hat pad twice with the pedal down and twice with it up, and Pad Practice works out what your pedal sends. That can be different notes for open and closed, the pedal's position (such as controller 4), or a note of its own when you press it.
- With a pedal, your foot decides open or closed, and Pad Practice can check it on every note: "Open hi-hat here: lift your pedal"
- A live meter shows where your pedal is, and the MIDI monitor names your pedal's messages
- Prefer a separate pad for open hi-hat? Choose Separate pad for open hi-hat in the same place
- Learn all notes skips the Open hat square when one pad plays both

## 2.1.0

Works with any pad, drum module, and audio interface
- Kit following for every device: when your pad or drum module switches kits (a program change), Pad Practice switches to that kit's own layout. The first time you use a kit, it gets a copy of your current layout. Works with several devices at once and with bank select.
- Changes you make to a layout while a kit is on are saved to that layout
- The pad unit's screen shows the kit your pad is on
- Sound output: choose which audio interface, headphones, or speakers play the click, drums, and backing tracks (Chrome and Edge)
- MIDI monitor in Settings → Connection: see every hit, kit change, knob, and pedal message from every device, with filters, pause, and clear
- Setup help for kit changes on the SPD-SX PRO, the SPD-SX, and other pads, plus new troubleshooting tips

## 2.0.3

- New footer at the bottom of every page, with the app version and a link to EDDSHK_PROJECTS for more free projects

## 2.0.2

- Fixed: in dark mode, the kit menu’s list could show white text on a white background. Menus now always use the theme’s own colors

## 2.0.1

- Level 1 now unlocks ten drills, beats, and a song: timing, single strokes, double strokes, accented singles, basic rock, four on the floor, rock with push, half-time, waltz, and the rock song
- The rest of the unlocks are spread more evenly from level 2 to level 10

## 2.0.0

Practice smarter
- Progress dashboard: accuracy and top tempo over the last 30 days, this week’s sessions and minutes, best tempo per drill, and your most played drills
- Speed builder: +2 BPM after every clean bar until you fall behind, with a tempo record per drill
- Replay: listen back to your last session against the click and see every hit and miss on a timeline

More to play
- Jam mode: backing tracks with bass and chords in seven styles (rock, pop, funk, hip-hop, jazz, reggae, metal)
- Song mode: three songs that chain beats and fills into intros, verses, choruses, and bridges, with a song bar that shows what’s next
- More rhythm: flams, flam taps, and drag taps; time signatures 3/4, 5/4, 6/8, and 7/8; waltz, 6/8 ballad, 5/4, and 7/8 grooves; 3 against 2 and 4 against 3 polyrhythms
- Lesson path: a 30-day course under Play → Lessons, one lesson a day with a goal, a tip, and bonus XP

Making music
- MIDI export from the beat maker, on General MIDI drum notes, ready for your DAW
- Beat library with starter grooves, extendable through library.json on GitHub
- My samples: load your own drum recordings per sound and play them as a kit

Smarter with your pad
- Switch layouts automatically when your pad sends a program change on a kit change

Also
- Progress now has its own Trophies page, and a new trophy for finishing the course (18 in total)

## 1.14.1

- Light mode: the practice console and the 3D pad unit get a white studio finish, with light rubber pads, a white body, and the dark blue screens kept for contrast
- White pad lights show in dark grey on the white unit so they stay visible

## 1.14.0

- Redesigned 3D pad unit: textured metal body with corner screws, a recessed pad well, raised rubber pads with real depth that press down when hit, a glass display, and a front edge with a status light
- Pads cast a soft colored glow into the well when they light up
- On computers, the unit tilts gently toward your mouse

## 1.13.1

- Pad tools under the pads are now one tidy toolbar: kit menu, Edit layout, Learn all notes, and a help button for pad mapping
- Left-hand controls now come before right-hand controls in Settings → Pads
- Page bar centered under the menu

## 1.13.0

- Reorganized menu with four sections: Play, Progress, Settings, and Guides
- A page bar under the menu for each section: Play (Practice, Beat maker), Progress (Overview, History, Backup), Settings (Connection, Pads, Appearance), Guides (Overview, Connecting, Pad mapping)
- Each section remembers the page you last used
- Setup is now called Settings

## 1.12.0

- Theme switch: Auto (follows your device), Light, or Dark, from the button next to the title or under Setup → Appearance
- Your choice is remembered and applied before the page draws, so there’s no flash on load
- Darker accent text in light mode for better readability

## 1.11.0

- New Guides tab next to Setup, with a hub for the connection guide, the pad mapping guide, and the quick start tour
- Switch between the two guides from the top of each guide page
- Header layout adjusted for five tabs

## 1.10.0

- Illustrated pad mapping guide: how mapping works, when you need it, three ways to map, a live mapping check, hand pads and saved layouts, and troubleshooting
- Links to the guide under the pads, in Pad layouts, in the welcome guide, and in the connection guide

## 1.9.1

- Fixed: hits from real pads were ignored in beat lessons until every pad was mapped. Unmapped hits now count, matched to the note expected at that moment
- The app now learns your pads while you play: after a few consistent hits, an unmapped pad is assigned to the right sound automatically
- Clear hint when your pads aren’t mapped yet
- On-screen pads now light up for unmapped real-pad hits too, and the connect button’s light blinks on every incoming MIDI note
- Hitting an unmapped pad before pressing Start shows its note number and how to map it
- Pressing Start now ends any unfinished Learn all notes or Edit layout mode, which could swallow your hits

## 1.9.0

- Daily challenge: a new goal every day (accuracy, on-time streak, silent bars, or a faster tempo) on a drill you’ve unlocked, worth bonus XP
- One-tap Start challenge sets the drill, tempo, and gap click for you
- Challenge streak, a 7-day overview, and your last attempt
- Two new trophies: Challenge accepted and Challenge week (17 in total)

## 1.8.0

- Gap click: the click drops out for one or more bars (3+1, 2+2, 1+1, or 4+4) and the pads and grid stop lighting, so you can test your own time
- Session report after every session: insights on where you rush or drag, per count, per hand, or per sound, tempo drift, gap-click accuracy, dynamics, consistency, and a suggested next tempo, with charts
- Tempo sync: send MIDI clock to your pad so its click and loops follow the app, with optional start and stop and a mute for the app’s own click

## 1.7.0

- Illustrated connection guide: what you need, which devices and browsers work, step-by-step setup with drawings, a live MIDI test, a software and drivers overview, and troubleshooting
- Clearer connection error messages, and the Can’t connect button now opens the guide

## 1.6.0

- On-screen pads have zones: the middle plays a center hit, and the left or right edge plays a rim shot with that stick
- Edge sounds per instrument: snare rim shots, tom rim clicks, brighter hi-hat edges, ride bell in the center, and a bigger crash at the edge
- L and R stick markers only show for edge hits
- Welcome guide for new visitors with a quick start and an overview of everything you can do, shown on the first visit and anytime from the ? button
- Header switches to two rows on medium screens so the tabs never cover the ? button or level badge

## 1.5.0

- Seven drum kits: Studio, Rock, Metal, Jazz, Funk, Hip-hop, and 808 electronic, with a kit menu under the pads
- Rebuilt sound engine: punchier kicks with beater click and drive, snares with wire noise, metallic hi-hats and cymbals, ride bell, tuned toms, room reverb, and a compressor
- Long cymbal tails no longer cut off early
- Tom 3 is now just called Tom 3

## 1.4.0

- New layout with four tabs: Practice, Beat maker, Progress, and Setup
- Floating app bar with logo, level badge, and a connect button; bottom navigation on phones
- Only the most important sections open by default; options, backup, hand pads, and layouts start closed
- Connection and hand-pad settings split into their own sections

## 1.3.0

- Automatic latency calibration: tap along with 12 clicks and the app sets the latency for you
- Accents and ghost notes, graded by how hard you hit (needs real pads), with Easy, Normal, and Strict levels
- New drills with dynamics: accented singles, accented paradiddle, accented rock, and ghost note funk
- Beat maker: build your own beats with notes, accents, and ghost notes, save them to My beats, and share them with a code
- Wider latency range for wireless headphones

## 1.2.0

- Pad unit now has three slim top pads and six large pads
- Tap the left or right half of an on-screen pad to play it with that stick, with an L or R marker on each hit
- Pad flashes get brighter the harder you hit (MIDI velocity)
- 9 new beats and 3 new hand drills that unlock from level 2 to level 10
- Locked drills show the level they open at, and the progress panel shows the next unlock

## 1.1.0

- Levels and XP, with a level badge in the header and XP earned per session
- 15 trophies with bronze, silver, and gold tiers and bonus XP
- Day streaks, lifetime stats, and pop-up notifications for level-ups and trophies
- Backup download, restore from file or pasted text, and progress reset
- Per-pad light colors, a studio-style redesign, and a one-screen practice layout

## 1.0.0

First public release.

- Live timing feedback in milliseconds for every hit, with a scrolling timing lane
- Rudiment drills: single strokes, double strokes, paradiddles, six-stroke rolls
- Seven beat lessons: basic rock, four on the floor, half-time, boom bap, funk sixteenths, swing ride, tom fill
- “Listen first” mode that plays a beat back with the pads lighting up
- 9-pad layout with editable sounds and MIDI notes per pad, plus saved named layouts
- 15 synthesized, velocity-sensitive drum sounds, including three toms (Tom 3 is a floor tom)
- Auto speed-up after clean bars, session stats, and practice history
- Latency correction and on-screen pads for practicing without hardware
