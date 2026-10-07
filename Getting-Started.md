# Getting started

How to install Holy Sound and open it for the first time. You do not need to know Ableton's file format or use a terminal beyond the few commands below.

## What you need

- A Mac. Python 3.11 or newer. [uv](https://docs.astral.sh/uv/) to run it.
- Ableton Live 12. (The format facts were verified on Live 12.4.5; RigLink was probed on 12.4.6.)
- An Anthropic API key, or an [OpenCode Go](https://opencode.ai/docs/go/) key.

You can chat, plan and download a session file without Live running. To change a set that is open in Live, you need RigLink (below).

## Install

Run these from the project folder.

```sh
uv sync
ln -s "$PWD/ableton_script/RigLink" ~/Music/Ableton/User\ Library/Remote\ Scripts/RigLink
cp .env.example .env            # then paste your API key into .env
```

Then in Live, open Preferences, Link/MIDI, and pick **RigLink** as a Control Surface. RigLink listens on `localhost:9877`.

### Using OpenCode Go instead of Anthropic

Put this in `.env` instead of the Anthropic key:

```sh
HOLYSOUND_PROVIDER=opencode-go
OPENCODE_API_KEY=your-key
HOLYSOUND_MODEL=kimi-k3    # optional, kimi-k3 is the default
```

`uv run python -m app --list-models` lists the models available right now. A few (Grok, the GPT ones) speak a format Holy Sound does not support, and it says so if you pick one. Claude is what the project is tested against. Provider details: [Assistant and actions](Assistant-And-Actions).

## Run it

```sh
uv run python -m app               # opens http://127.0.0.1:8765
uv run python -m app --lan         # also prints a link for phones on the same Wi-Fi
uv run python -m app --fake-live   # no Ableton needed: a pretend set to play with
```

- `--lan` generates a random key and prints a link ending in `?key=...`. A phone must open that link once; after that it is remembered in a cookie. Without `--lan`, only the computer running the app can connect.
- `--fake-live` runs against an in-memory set. The page says "Demo set, not Ableton" so nobody mistakes it for the real thing. Imports still need real audio files.
- `uv run rig.py status` checks that Live is connected.

If Live is not open, the page still opens. You can chat and plan, and a proposal that adds tracks can be downloaded as a `.als` instead of applied. See [Weekly workflow](Weekly-Workflow).

## After you change RigLink

Live loads RigLink once, when it starts. If you edit anything in `ableton_script/RigLink/` (or pull an update that does), quit and reopen Live. Edits to the app and to `rig.py` need no restart. See [Troubleshooting](Troubleshooting).

## Where it keeps things

| What | Where |
| --- | --- |
| Room memory, mixer folder moves, key choices | `~/.holysound/room.json`, `~/.holysound/folders.json` |
| Folders you have imported (so you need not import them again) | `~/.holysound/imports.json` |
| Parts mixed from several stems | `~/Music/Holy Sound/Parts/<song>/<part>.wav` |

Setting `HOLYSOUND_HOME` moves the `.holysound` files, and puts the mixed parts under `$HOLYSOUND_HOME/Parts`. Your original stems are never changed or written into.

Next: [Weekly workflow](Weekly-Workflow).
