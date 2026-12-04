# Contributing to Pad Practice

Thanks for wanting to help! This project is for drummers, so you don’t need to be an expert programmer to contribute. New beats, bug reports, and ideas are just as valuable as code.

## Ways to help

- **Report a bug** using the Bug report issue template.
- **Suggest a feature** using the Feature request template.
- **Add a beat lesson.** Beats are short text patterns, so this is a great first contribution (see below).
- **Test with your hardware.** Tell us which pad or kit you used and whether it worked.

## Project layout

The whole app is one file: `index.html`. There’s no build step and no dependencies.

To run it locally, serve the folder from localhost (Web MIDI needs a secure context):

```
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Edge.

## Adding a beat

Beats live in the `BEATS` object near the top of the script. Each one looks like this:

```js
rock:{name:"Basic rock",sub:2,tip:"…",tracks:{hat:"xxxxxxxx",snare:"..x...x.",kick:"x...x..."}},
```

- `sub` is notes per beat: 2 for eighths, 3 for triplets, 4 for sixteenths.
- Each track is one bar long, so its length must be `sub × 4` characters.
- `x` means play, `.` means rest.
- Track names must match a sound in `VOICES`: `kick`, `snare`, `hat`, `ohat`, `ride`, `crash`, `tom`, `tomlo`, `tomfloor`, `clap`, `rim`, `cowbell`, `pad`.

Then add a matching `<option value="beat:yourkey">` in the Drill menu.

## Adding a beat to the library

The beat library in the app also loads `library.json` from the website, so anyone can share a groove:

1. Build your beat in the app’s beat maker.
2. Add it to the `beats` list in `library.json` with a `name`, `style`, `author`, `sub`, and `tracks` (the same format the file explains at the top).
3. Open a pull request. Once it’s merged, the beat shows up in everyone’s library.

## Pull requests

1. Fork the repo and create a branch for your change.
2. Keep changes focused: one feature or fix per pull request.
3. Test in Chrome or Edge, ideally with a real pad and with the on-screen pads.
4. Describe what you changed and how you tested it.

For bigger changes, please open an issue first so we can talk it through.

## Be kind

Everyone here is learning, whether it’s drums, code, or both. Please be respectful and welcoming in issues, pull requests, and discussions. Harassment or personal attacks aren’t tolerated.
