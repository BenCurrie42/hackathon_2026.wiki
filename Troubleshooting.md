# Troubleshooting

Messages are quoted as the app words them.

## Live and RigLink

| What you see | What it means | Fix |
| --- | --- | --- |
| "Live not connected", or "Can't reach Ableton Live..." | Live is closed, or RigLink is not selected. | Open Live. Preferences, Link/MIDI, pick **RigLink** as a Control Surface. The app reconnects on its own; no restart. |
| `unknown cmd`, "Live is running an older RigLink. Quit and reopen Live, then try again." | Live loaded RigLink before it was updated, and Live imports it only once at startup. | Quit and reopen Live. Edits to the app or `rig.py` never need this; edits under `ableton_script/RigLink/` always do. Newer commands such as `set_clip_active`, `move_scene` and `delete_clip` fail this way on old code. |
| The Key (transpose) control is missing from a song | Old RigLink: it does not report each song's key. | Restart Live. |
| "Live stopped responding before it finished." | Live was busy (loading an effect or importing a big file blocks Live for a moment). | Try again. |
| `uv run rig.py status` fails | Same as the first row. | Same fix. |

RigLink writes `RigLink: listening on 127.0.0.1:9877` to Live's `Log.txt` when it starts, and `RigLink: failed to open socket: ...` if the port is taken.

## Sound

- **A mic is silent.** Holy Sound cannot arm a track or set its monitoring yet (the most common cause, and the top gap in `docs/td_next.md`). Arm the track and set monitoring to In or Auto by hand in Live. Also check the track's input: new playback tracks are created with **No Input**, so a live source must have its input set (ask the assistant, or `rig.py route in`).
- **A playback track picks up a mic.** Tracks Holy Sound creates have No Input. Live's own default would be input 1. Tracks made by hand in Live keep Live's default.
- **Click or guide went to the wrong place.** Click and Guide should go to the in-ear output, not Master. Ask the assistant to route them; `rig.py route out Click "Ext. Out" 1` does the same. Hardware output routing in generated `.als` files is not known yet; use Live open for that.
- **A transposed song sounds the same speed but a part sounds wrong.** Click, guide, count and SMPTE keep their key on purpose. Check the strip's **Changes with the song key** box.
- **Levels in "listen" look odd on the first play.** The first play after a reset gives bogus meter readings (project notes); play again.

## Importing

| Message | Cause |
| --- | --- |
| "I don't have a file called X. Import its folder first." | The assistant used a file that is not in an imported folder. Import the folder, or use the imported list. |
| "Those stems have different sample rates, so they can't be mixed into one." | One part's stems differ in sample rate. Import them separately or resample them first. |
| "Couldn't read X to mix it." | The mixer reads WAV and AIFF. Other formats cannot be mixed into a part. |
| "There's no folder at ..." / "There are no audio files in ..." | `rig.py song import` was pointed at the wrong folder. |
| "There's already a song called ..." | `rig.py song import` never overwrites a song. Rename or delete the old one. |
| "There are only N song slots. Add a song first to make room." | A song cannot be moved past the last slot. |
| A clip fails to import | The song already has a clip on that part track. Clips cannot be replaced or deleted by the assistant; delete it in Live (Cmd+Z undoes). |
| The vendor set was not read | Needs exactly one `.als` in the folder or its parent, and at least half its stems must be in what you imported. A file Holy Sound cannot read is reported as "isn't an Ableton set Holy Sound can read". |
| The key guess is wrong | It is a guess, and the usual miss is the relative key (E major and C# minor share every note). The assistant names the runner-up; tell it the right one. |

Only the first 200 files in a folder are read.

## Tidy and part tracks

- **Tidy left effects behind.** `tidy_into_parts` does not carry effects or sends from the old stem tracks. It lists what was lost in its result.
- **Tidy was interrupted.** It changes the open set step by step and is not transactional. Undo in Live (many steps) or reopen your saved copy, which is why it asks you to save one first.
- **A stem got its own track.** Its name fits no part pattern. Ask the assistant to map it to a part. Part patterns live in `app/parts.py`.

## Files

- **Never generate a `.als` over a set that is open in Live.** Live reads the file once and holds it in memory; the rewrite does nothing and is overwritten on Live's next save.
- **A downloaded `.als` asks Live to repair it.** That would be a renderer bug (`check_pointee_pool` runs before writing, but Live reconciles silently). Report it with the file. See [File renderer](File-Renderer) and [Ableton format notes](Ableton-Format-Notes).
- **Download fails with "Ableton Live 12 must be installed".** The renderer copies stock devices from Live's own library, so it needs Live's install folder.

## The assistant

- "Type a message first.", or a banner in the chat pane: no key set, or a bad one. Check `.env`. See [Assistant and actions](Assistant-And-Actions#errors) for the full list.
- A reply stops with a generic apology after too many tool steps. Send the message again; a failed turn leaves no trace.
- **Phone cannot connect.** Start with `--lan` and open the full link it prints, including `?key=...`, on the same Wi-Fi.
