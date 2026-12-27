---
component: stt-tts
contract: 1
needs:
updated: 2026-12-27
---
# stt-tts: development context

**Start here.** Clone `agents_at_home` from github.com/DanielAyer, then the other repos listed in its `dev/system.md`, all side by side. Run `python3 agents_at_home/dev/devctx.py load stt-tts` and read its output. It includes this file and the working rules.

## 1. Now

- **State:** stable. The last code change (2026-11-23) added the core API and moved the Zenoh service to switchboard-at-home.
- **In progress:** nothing.
- **Next:** see Backlog.

## 2. Contract

A plain Python library: audio in, text out; text in, audio out. No routing, sessions or Zenoh in this contract.

### Calls (`stt_tts.core`)

| Call | Behaviour |
| --- | --- |
| `Core(cfg=None)` | loads config and the text-to-speech engine once. Raises `EngineUnavailable` if an engine's packages are missing |
| `core.input_rate` | 16000 |
| `core.output_rate` | set by the engine; read it, don't assume 24000 |
| `core.open_stream()` | a new speech-to-text stream, one per utterance. Streams share the loaded model |
| `stream.feed(pcm)` | any chunk size |
| `stream.partial()` | the transcript so far; it can change. `""` if the engine has none |
| `stream.finalize()` | the final text; the stream can then be reused |
| `stream.close()` | |
| `core.sentences(text)` | text split into sentences |
| `core.synthesize(text)` | PCM at `output_rate` |
| `core.synthesize_stream(text)` | PCM, one chunk per sentence |
| `core.transcribe(pcm)` | text of a whole clip |
| `core.voices()`, `core.close()` | the one loaded voice; release the engine |

<!-- check: stt_tts/core.py :: ^INPUT_RATE = 16000$ -->
<!-- check: stt_tts/core.py :: def open_stream\(self\) -->
<!-- check: stt_tts/core.py :: def sentences\(self, text: str\) -->
<!-- check: stt_tts/core.py :: def synthesize\(self, text: str, voice -->
<!-- check: stt_tts/core.py :: def partial\(self\) -> str -->
Audio is always 16-bit little-endian mono PCM.

### Limits

- Text-to-speech isn't thread-safe: one call at a time.
- A stream belongs to one thread at a time. Several streams may be open at once.
- One voice per `Core`, from config. Passing any other `voice` raises `ValueError`.
- English, on the CPU. The default engines are Moonshine for both directions.

### Install and config

- `./install.sh --cli --yes` installs without questions.
- The launcher it writes (`~/.local/bin/stt-tts`) is itself read by another installer. These three line forms must stay: `export PYTHONPATH="<app>…"`, `export STT_TTS_CONFIG="<file>"`, `exec "<python>" -m stt_tts "$@"`.
<!-- check: installer/core.py :: ^export PYTHONPATH="\{app\} -->
<!-- check: installer/core.py :: ^export STT_TTS_CONFIG="\{config\}"$ -->
<!-- check: installer/core.py :: ^exec "\{python\}" -m stt_tts -->
<!-- check: installer/__main__.py :: "--yes" -->
- Config: `$STT_TTS_CONFIG`, else `~/.config/stt-tts/config.toml`. `stt_tts.config.load(path)` returns it with defaults filled in.
<!-- check: stt_tts/config.py :: ^def load\(path -->

### Not part of the contract

The repo still has a standalone pipeline, a Zenoh adapter (keys under `voice/`), an LLM bridge and security overlays. Agents-At-Home uses none of them. Don't build on them.

### Changes

- **1** (2026-12-27): first written contract.

## 3. Depends on

Nothing in Agents-At-Home. Outside it: `moonshine-voice` (default engines), `kokoro-onnx` (optional voice), Python 3.11+.

## 4. Asks

None.

## 5. Inside

| Path | Role |
| --- | --- |
| `stt_tts/core.py` | the contract above |
| `stt_tts/engines/` | engine plugins. `SPECS` in `__init__.py` is the catalogue; `base.py` has the interfaces |
| `stt_tts/config.py` | defaults, load, save |
| `installer/` | command-line and graphical installer, with rollback |
| `stt_tts/pipeline.py`, `state.py`, `adapters/`, `security.py`, `pki.py`, `credentials.py`, `profile.py`, `discovery.py` | the older standalone module, outside the contract |
| `bak/` | dated copies of old versions. Ignore them; searches will match them, so exclude the folder |

- Adding an engine: write an adapter, add an `EngineSpec`, and it appears in the installer and config.
- Engine packages are imported lazily, so the core runs with only the chosen engine installed. Keep it that way.

## 6. Build, test, deliver

```bash
python3 -m unittest discover -s tests
```

2026-12-27: 41 tests, all passing (1 skipped). They use the standard library only and load no real engine, so real speech needs checking on the machine that runs it.

## 7. Decisions

- **Moonshine by default,** with Kokoro and "none" selectable. Engines are plugins, so the core stays independent of any one of them.
- **Conversion only.** Routing and state moved to switchboard-at-home so each part can be swapped.
- **Lowest CPU cost wins** over features: the target machine has no GPU.

## 8. Backlog

The README's Roadmap is the full list. The items that would change this contract:

- [ ] Per-call voices, so each agent can have its own.
- [ ] Moonshine streaming synthesis, for a faster first sound and instant stop.
- [ ] Move the leftover Zenoh pipeline, LLM bridge and security overlays out.
- [ ] Choose a license.
