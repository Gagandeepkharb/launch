# Contributing

```bash
npm run setup
npm test
```

One test file on its own: `node --test tests/unit.test.mjs` (a second or two). `tests/film.test.mjs` drives Chrome and FFmpeg.

## Windows

Tested on native Windows (Node.js v26.13.1, PowerShell, without WSL):

- `node --test tests/unit.test.mjs` passes (`18/18`, exit code `0`, ~5 s) directly on Windows.
- `npm run setup` installs dependencies and finds HyperFrames plus `ffmpeg`/`ffprobe`, then exits `1` if Chrome/Chromium or `python3`/`bash` are missing (`Terminal takes (python3, bash): use WSL, or import a .cast file`; `Network cut off while filming` is Linux-only). It also prints a Node `[DEP0190]` deprecation warning for spawning with `shell: true` and arguments.
- For filming terminal takes on Windows, use WSL or import a `.cast` file.

- A film never shows something that was not filmed. A change that makes it easier to fake a take will not be merged.
- A new check needs a test with a film that fails it.
- After a change to how takes or cuts are drawn, render `examples/ridge` and look at the frames. Passing tests do not mean it looks right.
- Do not edit files in `takes/`. Film them again.
