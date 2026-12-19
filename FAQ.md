# FAQ

## Is it safe to expose Koder on the internet?

No. Koder executes workspace code on the machine it runs on and has no authentication. It is built for **local, trusted use only** — your own machine, or a network where everyone with access is trusted. Never port-forward it or put it on a public server.

## Which languages can I run?

- **JavaScript** (`.js`) — runs with Node.js
- **Python** (`.py`) — runs with Python 3
- **C#** (`.cs`) — runs with the .NET SDK
- **Spark** (`.spark`) — Koder's own [micro-app language](Spark-Language), interpreted in-process

Press **Run Code** or `Ctrl+Enter`; output, errors and the exit code show in the console panel.

## A runner says "unavailable" — how do I fix it?

The runner for that language isn't installed (or isn't on your `PATH`):

- JavaScript needs **Node.js 18+**.
- Python needs **Python 3** (`python3` on your PATH).
- C# needs the **.NET SDK 8+** (`dotnet` on your PATH).

Install the missing tool, restart Koder, and try again. Spark always works — it needs nothing extra.

## Do my Spark 1.x programs still run?

Yes. Spark 2.0 is backwards compatible: 1.x programs (`app`, `author`, string `set`, `print`, `show`) run unchanged. Numbers, arithmetic, `if`/`else` and `repeat` are new, additive features. See [Spark Language](Spark-Language).

## What limits apply when code runs?

Each run has a **15-second timeout** and a **256 KB output cap**, so an infinite loop or a flood of prints can't hang the IDE. Spark additionally caps execution at 50,000 steps, 10,000 `repeat` iterations and 1,000 lines per program.

## Where are my files and settings stored?

Files live in the `workspace/` folder next to Koder — they are plain files on disk, so you can edit them with any editor. Editor settings (theme, font size, minimap, autosave) are stored in your browser's localStorage.

## Does Koder work offline?

Mostly. The Monaco editor is loaded from a CDN, so the **first load needs internet**. After that, editing and running code work locally.

## Is there a file size limit?

Yes — files are limited to **1 MB** each, which is plenty for source code and keeps the editor responsive.

## How do I run the tests?

```bash
npm test
```

CI runs the same suite on **Node 20 and 22** for every push. Pushing a `v*` tag (for example `v2.0.0`) triggers the release workflow, which builds and attaches a `koder-vX.Y.Z.zip` to the GitHub release.

## See also

- [Getting Started](Getting-Started)
- [Spark Language](Spark-Language)
- [Home](Home)