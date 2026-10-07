# Weekly workflow

What you do in the app on a normal week. Nothing changes in Live until you press **Apply** on a card the assistant shows you.

## 1. Bring in a song

Press the paperclip (Import with AI), pick a folder, and add a note if you want ("this one is in D"). Pick either one song's folder or a folder holding several songs; it looks up to three levels down and reads up to 200 files. Holy Sound measures each file, then the assistant proposes what to do.

Every song lands on the same set of **part tracks**, in the same order, every week: Click, Guide, SMPTE, Loops, Drums, Perc, Synth Bass, Bass, Acoustic, Electric, Piano, Organ, Keys, Strings, Horns, Synths, FX, Lead Vocal, Choir, BGVs, Crowd. A stem with a name that fits none of those keeps its own name unless the assistant can tell what it is (a singer's name becomes a vocal part, for example).

- Where one part has several stems (Kick In, Kick Out, Snare Top...), they are mixed into one file for that song. Left and right stems keep their sides. The original stems are not touched; the mix is saved under `~/Music/Holy Sound/Parts`.
- Part tracks are created when they are missing, with **No Input**, a fader low enough that the whole song does not clip, and their folder's colour. A new SMPTE track starts muted.
- Levels are evened out with clip gain, so one fader setting suits every song.
- The assistant tells you the key it heard ("Sounds like it's in E"). It is a guess from the pitched stems (keys, pads, guitars, bass); when it is not clear, it names the runner-up and asks you.

### Stems that came with a vendor's Ableton set

If the folder (or its parent) holds exactly one `.als` file from a vendor such as Washed or MultiTracks, and it matches the stems you imported, Holy Sound reads it for the song's tempo, its sections and which stem is which. It only reads the file. It never changes it, and it does not open it. Live 8 sets work. The song comes into your own set as a new song at that tempo. The assistant knows the sections but cannot jump to one yet.

## 2. Apply

The card lists each step in plain words. Steps that remove things are tagged "removes"; steps that make sound are tagged "plays out loud". Apply runs them in order. If one fails, the rest still run, and the card says which one needed a look. There is no undo button here; use Cmd+Z in Live.

## 3. Mix one song

Open the **Mixer** tab and pick a song in **Song mix**. The mixer then shows only the tracks that play in that song, and each strip gets two extra controls:

- A level slider for that song only (clip gain, -24 to +12 dB).
- An **On/Off** switch that leaves the part out of that song only (Live's clip activator). Use this for a part your band plays live, rather than muting the track.

The faders are still the live mix shared by every song, and muting a track silences it in every song. A song's own mix is saved in its clips, so Live applies it when the song starts, with or without Holy Sound open. Choose **Every track** to go back to the full mixer.

## 4. Change a song's key

On the **Songs** tab each song has a - / Key / + control. The middle button puts the song back in its original key. The song keeps its tempo.

- Click, guide, count and SMPTE keep their key by default. For any other track, open **More** on its strip and tick or untick **Changes with the song key**. Your choice is remembered by track name.
- You can also ask the assistant ("put Way Maker up a whole step"), or run `uv run rig.py song transpose "Way Maker" 2`.
- The control is hidden if Live is running an old RigLink. Restart Live.

## 5. Order the songs

The set's order is its song slots. Ask the assistant to add a song at a position or to move one, or use the CLI: `song add NAME --at 3` and `song move SONG 1`. Moving copies the song's clips into the new slot and deletes the old one; it is undoable in Live, one step per clip.

## 6. Tidy an old set

A set made before part tracks may have one track per stem (one grew to 93 tracks for three songs). Ask the assistant to tidy it, or run `uv run rig.py track tidy`. It rebuilds every song on the part tracks, keeps how each song sounds (clip gain and old faders are mixed in, part faders end at 0 dB, transposed songs stay transposed) and deletes the emptied stem tracks. Stems switched off in a song, or on a muted track, are left out. Effects and sends on the old tracks are not carried over, and it says which ones. **Save a copy of the set first.** It takes a minute or two per song.

## With Live closed

Proposals that add tracks can be downloaded as a `.als` file instead of applied. Only the tracks come along: name, audio or MIDI, hardware input, effects, volume and pan. Everything else (songs, clips, colours, routing to outputs) needs Live open, and the download notes what was left out. Do not generate a file over a set that is open in Live.

See also: [Troubleshooting](Troubleshooting), [CLI reference](CLI-and-Live-Control).
