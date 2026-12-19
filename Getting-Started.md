# Getting Started

Koder is a web-based IDE (Express + Monaco) for JavaScript, Python, C# and [Spark](Spark-Language), Koder's own micro-app language. There is no build step.

## Prerequisites

- **Node.js 18+** (required)
- **Python 3** (optional, for the Python runner)
- **.NET SDK 8+** (optional, for the C# runner)

Spark needs nothing extra — it runs inside Koder itself.

## Install and run

```bash
git clone https://github.com/chambtai-sys/Koder.git
cd Koder
npm install
npm start
```

Then open http://localhost:3000 in your browser.

> Koder executes workspace code on your machine. Local/trusted use only — it has no authentication, so do not expose it to a network you don't trust.

## Your first run

The `workspace/` folder ships with sample files:

- `index.js` — JavaScript
- `main.py` — Python
- `program.cs` — C#
- `counter_app.spark` — Spark

Open one in the editor and press **Run Code** (or `Ctrl+Enter`). Output, errors and the exit code appear in the console panel.

## Finding your way around

- **Command palette** — `Ctrl/Cmd+K`: open files, switch theme, run commands.
- **Tabs** — open several files at once; dirty files show a dot.
- **Workspace search** — search text across every file in `workspace/`.
- **Themes** — Dracula, Midnight and Light.
- **Settings** — font size, minimap and autosave (saved in your browser's localStorage).
- **Modes** — `code` (full editor) and `kids` (visual blocks).
- **Format** — `Alt+Shift+F` formats the current file.

## Tests

```bash
npm test
```

The test suite covers the Spark interpreter, the runner limits and the API. CI runs it on Node 20 and 22 for every push.

## Next steps

- [Spark Language](Spark-Language) — write your first Spark app
- [FAQ](FAQ) — limits, safety and troubleshooting
- [Home](Home)