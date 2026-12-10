# yt-hotkeys

Read the collection [AGENTS.md](../../AGENTS.md) first.

`yt-hotkeys.user.js` implements six rebindable player actions using the required shared `yt-core-lib`. Preserve the canonical filename and raw-main update/download URLs.

## Contracts

- Keep player-action shortcut ownership here rather than duplicating the same bindings in other toolkit scripts; duplicate handlers previously caused conflicting actions.
- Draw nothing at load. Optional feedback toasts remain off by default.
- Guard typing targets, including inputs, textareas, selects, contenteditable and comment boxes. Preserve the typing-protection setting and its safe default.
- Repeat is per action: next/previous may repeat; like/dislike must not repeat because they toggle state.
- Keep modifier order `ctrl`, `alt`, `shift`, `meta`, then the lowercase key. `shift+a` and `a` are distinct.
- Refuse conflicting bindings when rebinding.
- Keep one manager menu entry, `Settings…`, opening `Ytk.openSettings`. Reset and legacy-key actions belong in that popup.
- Bindings are the `hk*` settings read through `Ytk.settings()` and saved through `Ytk.saveSettings()`, not a separate `ytk.hotkeys` record. Keep shared storage and settings helpers in the core.

## Verification

Run `node --check yt-hotkeys.user.js`. With separately authorized installation, verify Settings, rebinding conflicts, typing protection, modifier handling and held-key behavior on a real video. Syntax checks do not establish installed behavior.

## Why this file remains

Shortcut ownership, modifier normalization and per-action repeat rules prevent duplicate actions and accidental account-state toggles while typing.
