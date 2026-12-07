---
type: Architecture
description: Structure of the YT Hotkeys userscript.
tags: [userscript, youtube, hotkeys]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `yt-hotkeys.user.js` (v3.2.0). It needs the global `Ytk` from `@require` `yt-core-lib-1.2.0.js`. If `Ytk` is missing, it logs an error and stops.
- `ACTIONS` lists six actions: like, dislike, next, prev, likeNext, dislikeNext. Each has a settings key (`hk*`) and a default.
- A capture-phase `keydown` listener builds a combo string (`ctrl`, `alt`, `shift`, `meta`, then the lowercase key). It skips composition and pure modifier keys.
- Typing targets are ignored unless `hotkeyBlockTyping` is false.
- Actions click the first enabled button from selector lists in `CLICKS`. Combined actions set the reaction only if not already pressed, then click next after 150 ms.
- The key is consumed (`preventDefault`, `stopPropagation`) only when the action ran.
- A boot record is written to `localStorage` key `ytk.hotkeys.boot`.
- One menu entry, `Settings…`, opens `Ytk.openSettings` with rebind fields, toggles and actions (legacy preset, reset, test toast).
