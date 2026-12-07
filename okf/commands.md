---
type: Reference
description: Checks available for this repo.
tags: [commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build or test suite.

## Syntax check

```sh
node --check yt-hotkeys.user.js
```

Healthy output: nothing, exit code 0. Verified on 2026-12-07.

## Copy check

```sh
cmp yt-hotkeys.user.js yt-hotkeys-userscript.user.js && echo SAME
```

Healthy output: `SAME`. Verified on 2026-12-07.

Installed behavior needs a manual test on a real video.
