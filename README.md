> Maintained in [chirag127/yt-hotkeys-userscript](https://github.com/chirag127/yt-hotkeys-userscript). [Install](https://raw.githubusercontent.com/chirag127/yt-hotkeys-userscript/main/yt-hotkeys.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# YT Hotkeys

Six rebindable reaction and navigation shortcuts for desktop and mobile YouTube.

| Action | Default | Legacy preset |
|---|---|---|
| Like | A | S |
| Dislike | D | D |
| Next video | N | N |
| Previous video | P | P |
| Like and next | Shift+A | A |
| Dislike and next | Shift+D | X |

## Install and settings

[Install YT Hotkeys](https://raw.githubusercontent.com/chirag127/yt-hotkeys-userscript/main/yt-hotkeys.user.js) with ScriptCat, Tampermonkey, or Violentmonkey. Its versioned shared core is loaded automatically by `@require`.

Open **YT Hotkeys → Settings…** in your userscript manager. The popup provides six rebind controls, a legacy preset, reset to defaults, optional feedback, typing protection, and navigation-repeat settings. Settings persist through the shared core; storage and synchronization depend on your manager's configuration.

Typing and composition are ignored by default. Reaction keys do not repeat. Combined actions preserve an already active reaction and advance after 150 ms; they can advance even when reaction controls are absent. An unavailable action does not consume the key. YouTube's built-in shortcuts can conflict with custom bindings.

## Consolidated shortcuts

Replaces `youtube-reaction-shortcuts`, `youtube-nav-shortcuts`, `youtube-dislike-shortcut`, `youtube-next-video-shortcut`, `youtube-prev-video-shortcut`, `youtube-like-and-next-shortcut`, and `youtube-dislike-and-next-shortcut`. Disable these old installations to avoid duplicate actions. Choose **Use legacy shortcuts (S D N P A X)** to retain their combined key layout.

## Development

There is no package manager, build step or test suite. The script is plain JavaScript loaded by a userscript manager.

- Syntax check: `node --check yt-hotkeys.user.js` (prints nothing and exits 0 when healthy).
- Behavior must be checked by installing the script and using it on a real YouTube video.

Configuration is stored as `hk*` keys (bindings) plus `hotkeys`, `hotkeyFeedback`, `hotkeyBlockTyping` and `hotkeyRepeatSeek`, through the shared `yt-core-lib` settings helpers. Opening any YouTube URL with `#ytk-settings` opens the settings popup.

## Project layout

- `yt-hotkeys.user.js`: the canonical userscript.
- `yt-hotkeys-userscript.user.js`: a byte-identical copy of the canonical script.
- `AGENTS.md`: agent instructions and contracts.
- `okf/`: durable knowledge notes.

## License

MIT. [Catalog and source provenance](https://github.com/chirag127/userscripts).

## Hire me

Chirag Singhal — building free, open APIs and tools. [chirag@oriz.in](mailto:chirag@oriz.in) · [GitHub](https://github.com/chirag127) · [LinkedIn](https://www.linkedin.com/in/chirag127/) · [X](https://x.com/singhal127) · [YouTube](https://www.youtube.com/@ChiragSinghal127) · [Instagram](https://www.instagram.com/chiragsinghal127/) · [Reddit](https://www.reddit.com/user/Far_Macaron_9910/) · [Buy me a coffee](https://buymeacoffee.com/chirag127)
