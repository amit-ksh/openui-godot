# OpenUI for Godot

**A pure-GDScript renderer that turns OpenUI Lang (generative UI from an LLM) into native Godot Controls, live while the answer streams.** An editor dock streams UI into real Controls, the `OpenUISurface` runtime SDK drops the same renderer into a game, and a themed in-game shop and a turn-based tank duel demo it. No binaries, no GDExtension, no C#, no Node at runtime.

[![CI](https://github.com/amit-ksh/openui-godot/actions/workflows/ci.yml/badge.svg)](https://github.com/amit-ksh/openui-godot/actions/workflows/ci.yml)
![Conformance](https://img.shields.io/badge/OpenUI%20conformance-59%2F59%20%C2%B7%2012%2F12-brightgreen)
![Godot](https://img.shields.io/badge/Godot-4.4%2B%20(tested%20on%204.7.2)-478cbf)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

> Unofficial. Not affiliated with Thesys. The core ports the logic of the MIT-licensed [OpenUI](https://github.com/thesysdev/openui) language runtime to GDScript. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Built for the Burn The Chat buildathon, Renderer track.

## Install

Godot 4.4+ (tested on 4.7.2): unzip `openui-godot-0.1.1.zip` into your project root, then enable the plugin under **Project > Project Settings > Plugins**.

The entry has an offline mode (recorded streams, no key, no network) so you can try it straight after installing, and live presets for OpenAI-compatible endpoints (Nebius DeepSeek V4.1 Flash is the default preset).

Full details, usage and the "For judges" section: [godot/README.md](godot/README.md). User guide (install, first UI, tools, safety, connecting a model): [hosted guide](https://amit-ksh.github.io/openui-connector/guide.html).

## Conformance

The GDScript core runs the official OpenUI 1.0 fixtures, pinned and unedited in [`spec-fixtures/1.0/`](spec-fixtures/PINNED.md), and its system prompt is byte-compared against reference output. Observed in this repository:

| Core | Language | Level 1, program | Level 2, interactions | Prompt goldens |
|---|---|---:|---:|---:|
| Godot | GDScript | 59/59 | 12/12 | 5/5 |

Level 2 runs against a headless fake renderer, as the fixture README describes; the host's real widget wiring has its own tests (counts are in [godot/README.md](godot/README.md)).

## Run the tests

```
bash tools/test_all.sh      # needs a Godot 4 binary: GODOT=/path/to/godot
```

## Release archives

```
bash tools/package.sh        # dist/ gets both zips and SHA256SUMS.txt
```

| Archive | Contents |
|---|---|
| `openui-godot-<v>.zip` | `addons/openui/` (unzip into a project root) |
| `openui-godot-demo-<v>.zip` | the complete `godot/` project (addon, demo, tests) |

## Repository layout

| Folder | What is in it |
|---|---|
| `godot/` | Godot project: `addons/openui/` (the addon), `demo/`, `tests/` |
| `tools/` | Scripts: tests (`test_all.sh`), packaging, library generator, opt-in live test |
| `spec-fixtures/` | Official OpenUI conformance fixtures, never edited |
| `docs/` | Design notes, decisions and handoff |
| `.github/workflows/ci.yml` | Godot 4.7.2 tests (headless, checksum-pinned download) and packaging |

Design notes: [architecture](docs/02-architecture.md), [Godot adapter](docs/05-godot-adapter.md), [security](docs/09-security.md), [testing](docs/10-testing-and-conformance.md), [decisions](docs/12-decisions.md), [submission checklist](docs/11-submission-checklist.md), [handoff](docs/HANDOFF.md).

## Sibling renderers

The same OpenUI design for other hosts: [Blender](https://github.com/amit-ksh/openui-blender) and [PowerShell (WPF)](https://github.com/amit-ksh/openui-powershell).

## License

[MIT](LICENSE), Copyright (c) 2026 Amit Sharma. Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Unofficial; not affiliated with Thesys.
