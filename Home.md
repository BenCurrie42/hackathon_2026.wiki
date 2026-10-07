# Developer documentation

How the code works, module by module. Product framing is in the top-level
[README](https://github.com/BenCurrie42/hackathon_2026/blob/main/README.md); what's missing, ranked, is in [td_next.md](https://github.com/BenCurrie42/hackathon_2026/blob/main/docs/td_next.md).

| Page | Covers |
| --- | --- |
| [Architecture](Architecture) | The two backends, the web app, how they connect, design principles |
| [File renderer](File-Renderer) | `RigSpec` → `.als`: `file_builder/`, ID pools, devices, format invariants |
| [RigLink](RigLink) | The Control Surface inside Live, its socket protocol, `LiveConnection` |
| [CLI and live control](CLI-and-Live-Control) | `rig.py` commands, `song import`, stem level/pairing/timecode helpers |
| [Web server API](Web-Server-API) | `app/server.py` endpoints, shared Live connection, `fake_live` |
| [Assistant and actions](Assistant-And-Actions) | Conversation loop, providers, every proposable action |
| [Audio analysis and memory](Audio-Analysis-And-Memory) | WAV/AIFF reading, song maps, room memory, mixer folders |
| [Frontend](Frontend) | `app/static/`: chat, action cards, mixer |
| [Testing and development](Testing-And-Development) | Setup, test suite, Live dev loop, release process |

Start with Architecture, then whichever backend you're touching.
