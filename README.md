# Cornerstone Audio

![Cornerstone Audio](assets/banner.png)

A sound panel for the Omarchy bar: volume, outputs, and a per-app mixer that also lets you choose which microphone each
app records from.

## Screenshots

<img src="assets/screenshots/panel.png" alt="The Cornerstone Audio panel with output, input and the microphone chosen for each app" width="380">

Output, input and the per-app microphone picker.

Taken on the author's Omarchy desktop with real data.

## What it does

- **Bar icon.** Click to open the panel. Right-click mutes or unmutes output and microphone together. Scroll changes the
  volume.
- **Output and input.** Volume sliders (right-click a slider to mute that channel), a live level meter for the
  microphone, and the list of devices. Click a device to make it the default.
- **Apps playing sound.** Each app has its own volume (up to 150%, the limit PipeWire allows) and shows the output it
  plays on. Click that line to send the app to another output. PipeWire remembers the choice.
- **Microphone by app.** Every app that records, or has recorded before, shows the microphone it uses. You can choose
  one at any time, even while the app is closed, and the choice applies as soon as the app starts listening. Apps that
  are listening now or have a chosen microphone are listed first. The rest sit behind a "Show more" button.
  "Follow default input" makes PipeWire forget the microphone it remembered for that app.

The top of the panel shows where sound is going and which microphone is in use, with one switch that mutes both.

## Keyboard

Up and Down (or j and k) move through the panel one stop at a time. The first press only shows where you are.

| Key | On a slider | On a device | On an app | On a microphone line |
| --- | --- | --- | --- | --- |
| Left / Right (h / l) | volume down / up | | volume down / up | close / open its list |
| Enter or Space | mute | make default | open its list of outputs | open its list of microphones |
| m | mute | mute that channel | mute the app | mute the microphone |
| o | | | send to the next output | |
| x or Delete | | | | follow the default input |

On the switch at the top, Enter, Space or m mutes output and microphone together. Inside an open list, Enter picks an
item and Left goes back. Tab moves to the next bar panel.

## Requirements

- Omarchy with PipeWire, the normal setup.
- These commands: `jq`, `pactl`, `wpctl` and `pw-metadata`. On Arch they come from the packages `jq`, `libpulse`,
  `wireplumber` and `pipewire`.

To check, run this from the plugin folder:

```
bin/audio-route check
```

It prints each tool as `ok` or `missing`, with its package, and exits with 1 if any are missing.

## Install

```
git clone https://github.com/KushBeaverTTV/cornerstone-audio ~/.config/omarchy/plugins/cornerstone.audio
```

The shell loads the folder and reloads it when a file changes. Then put it on the bar in
`~/.config/omarchy/shell.json`, in the place where Omarchy's own audio entry sits:

```json
{ "id": "cornerstone.audio" }
```

Remove the `omarchy.audio` entry in the same list, or you will get two audio icons.

Cornerstone Audio does not take over the built-in audio panel. Omarchy's Super+Ctrl+A binding still opens
`omarchy.audio`, and so does anything else that calls it by name. To open this panel from a key, summon it by its
own id: `omarchy-shell shell summon cornerstone.audio`.

To go back, put `omarchy.audio` where `cornerstone.audio` was.

## Configure

There is no settings screen. Two files hold the choices, and both can be moved with environment variables:

| What | Default | Variable |
| --- | --- | --- |
| Microphone choice for each app | `~/.config/omarchy/audio-mic-pins.json` | `CORNERSTONE_AUDIO_PINS` |
| Apps let go to the default mic | `~/.local/state/cornerstone-audio/released-mics` | `CORNERSTONE_AUDIO_RELEASED` |

The pins file holds one entry per app, `{"<app name>": "<PipeWire source name>"}`. Cornerstone Dictation, a separate
project, reads its own entry (`"Cornerstone"`) from that file, so it records from the microphone chosen for it here. If
you do not use Cornerstone Dictation, the entry does nothing.

## Troubleshooting

- **The panel is empty or the icon does nothing.** Run `bin/audio-route check`. A missing tool is the usual cause.
- **Nothing appears under Microphone by app.** Apps show up once they have recorded at least once. Start the app and
  try recording, then reopen the panel.
- **A chosen microphone is not used.** The choice waits for the microphone to be present. If it is unplugged, the app
  stays on where it is.
- **Helper commands.** `bin/audio-route help` lists them: `play`, `mics`, `pin`, `unpin`, `enforce`, `check`.

## Files

| File | What it is |
| --- | --- |
| `Panel.qml` | The bar icon, the panel layout and the keyboard cursor. |
| `AudioGraph.qml` | Everything read from PipeWire: devices, apps playing and recording, volumes. |
| `MicChoices.qml` | The saved microphone choices, kept by the helper below. |
| `Audio.js` | Naming, sorting and glyph rules, with no Qt in it. |
| `Nav.js` | The order of cursor stops and how the cursor moves between them. |
| `ui/` | The pieces the panel is drawn from: rows, sliders, pick lists. |
| `bin/audio-route` | Moves an app to another output and keeps the microphone choices. |
| `tests/` | `node tests/run.js` checks `Audio.js` and `Nav.js`. `bash tests/audio-route.sh` checks the helper against a scratch file. |

## Where this came from and why

This started from Omarchy's built-in audio panel (Omarchy by David Heinemeier Hansson, MIT; see `LICENSE`). The built-in
panel already has volume, output and input switching, and a per-app volume mixer. It does not route an app to another
output, and it does not choose a microphone for each app. This project adds those two things, so the rewrite was
needed. Its data layer, cursor, naming rules, helpers and layout are written separately.

## Not finished

- The panel is QML that runs inside Omarchy's shell. The tests here cover the JavaScript (`Audio.js`, `Nav.js`) and the
  helper script. They do not start the shell or check the panel on screen.
- The helper is checked against a scratch file, not against a live PipeWire session in every case.
- Tested on the author's desktop only. Other sound hardware has not been tried.

## Licence

MIT. See `LICENSE`. It carries two copyright lines: David Heinemeier Hansson (Omarchy's audio panel) and Kush Beaver
Productionz (this version).
