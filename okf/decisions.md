---
type: Decision
description: Design choices visible in the YT Hotkeys code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- This script owns player-action shortcuts. Duplicate handlers in other scripts caused conflicting actions.
- Like and dislike do not repeat when a key is held, because they toggle state. Next and previous may repeat.
- Combined actions never toggle an existing reaction off.
- Bindings live in shared `hk*` settings through `Ytk.settings()` and `Ytk.saveSettings()`, not a separate record.
- One manager menu entry keeps the menu small. Reset and legacy preset live inside the popup.
- Feedback toasts are off by default; nothing is drawn at load.
