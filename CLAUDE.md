# CallScribe

macOS menu bar app: records WhatsApp calls after a click, transcribes locally with whisper.cpp, writes a Markdown note via `claude -p`. Details: `README.md`.

Class: personal · Mac · AI: yes · rung 2

## File map

- `main.swift`: the whole app (call detection via Core Audio, consent panel, mic and process-tap recording, menu, update check).
- `process_call.sh`: zsh pipeline after a call: ffmpeg to WAV, `whisper-cli` per track, merge, echo filter, `claude -p` summary.
- `build.sh`: builds `~/Applications/CallScribe.app`, signs, restarts it (`--no-run` skips the restart).
- `install.sh`: checks the Mac, installs ffmpeg, whisper.cpp and the model, then builds.
- `update.sh`: pulls the new release into the clone and rebuilds (called by the menu item).
- `AppIcon.icns`, `icon-preview.png`: icon (glyph source in `~/Projects/apps/app-icons`).
- `VERSION`, `BUILD-REPORT.md`, `LICENSE`, `NOTICE`, `TRADEMARK.md`.

## Traps

- `build.sh` writes to `~/Applications` and kills the running app: it ends a recording in progress. Never run it during a call.
- The app never records without the click on **Record**: keep that gate, recording without consent is illegal (StGB 201). Record has no Return shortcut on purpose: the panel takes the keyboard.
- Signing: a certificate named `... Local Code Signing` keeps the TCC grants across rebuilds; ad-hoc signing makes macOS ask again.
- Scripts are zsh (`#!/bin/zsh`): `bash -n` reports false syntax errors.
- Group calls show as "Group voice call", so the name falls back to the last contact (README, Known quirks).
- whisper invents short lines in long silences; the transcript keeps them on purpose.
- Energy: the 1 s tick runs only while WhatsApp runs or a call is active, with timer tolerance. Keep it that way.
- Never delete call audio, even when the summary fails (the note gets an `ERROR:` line).

## Verify

No tests. Offline compile check, side-effect free (does not touch `~/Applications`):

```
swiftc -O -swift-version 5 -target arm64-apple-macos14.2 main.swift -o "$(mktemp -d)/CallScribe" && zsh -n process_call.sh
```

Manual: `~/Projects/apps/call-scribe/build.sh`, then `CallScribe --who` and `--list` (README, Debug commands).

## Ship

Every version bump ends with commit, push and `gh release create v$(cat VERSION)`: the in-app update check only sees GitHub releases, never plain commits.
