# Holy Sound

Describe your Sunday, get a working Ableton Live session. Holy Sound builds and runs a Live set for a church worship team from a plain-English chat. Product framing is in the top-level [README](https://github.com/BenCurrie42/hackathon_2026/blob/main/README.md); what is missing, ranked, is in [td_next.md](https://github.com/BenCurrie42/hackathon_2026/blob/main/docs/td_next.md). Current version: 1.2.0 (see the [changelog](https://github.com/BenCurrie42/hackathon_2026/blob/main/CHANGELOG.md)).

## Using it

| Page | Covers |
| --- | --- |
| [Getting started](Getting-Started) | Install, RigLink, running the app, `--lan`, `--fake-live`, where files are kept |
| [Weekly workflow](Weekly-Workflow) | Import a song folder or vendor set, Apply, song mix, key changes, song order, tidy |
| [CLI and live control](CLI-and-Live-Control) | `rig.py` command reference |
| [Troubleshooting](Troubleshooting) | "unknown cmd", No Input, silent mic, import errors |

## Developer documentation

How the code works, module by module.

| Page | Covers |
| --- | --- |
| [Architecture](Architecture) | The two backends, the web app, how they connect, design principles |
| [Part tracks, imports, key and transpose](Part-Tracks-And-Imports) | `parts.py`, `mixdown.py`, `tidy.py`, `song_key.py`, `vendor_set.py`, transpose that keeps tempo |
| [File renderer](File-Renderer) | `RigSpec` to `.als`: `file_builder/`, ID pools, devices, format invariants |
| [Ableton format notes](Ableton-Format-Notes) | Where the verified `.als` facts live and how to add one |
| [RigLink](RigLink) | The Control Surface inside Live, its socket protocol, `LiveConnection` |
| [Web server API](Web-Server-API) | `app/server.py` endpoints, shared Live connection, `fake_live` |
| [Assistant and actions](Assistant-And-Actions) | Conversation loop, providers, every proposable action |
| [MCP server](MCP-Server) | `app/mcp.py`: driving Holy Sound from any MCP agent |
| [Audio analysis and memory](Audio-Analysis-And-Memory) | WAV/AIFF reading, song maps, room memory, mixer folders and key choices |
| [Frontend](Frontend) | `app/static/`: chat, change slip, console mixer, channel drawer, song mix |
| [Testing and development](Testing-And-Development) | Setup, test suite, Live dev loop, release process |

New to the code: read Architecture, then whichever backend you are touching.

## Planning

| Page | Covers |
| --- | --- |
| [Agent build document](Agent-Build-Document) | The hackathon technical writeup: user, architecture, prompts verbatim, stack, tools, evaluation, guardrails, reproduction |
| [Holy Sound for Agents of Flourishing](Agents-Of-Flourishing) | What to add so it reads as an agent for the Gloo Challenge 1 judges, ranked |
