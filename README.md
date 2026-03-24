# Brainuv

A tiny manual attention scheduler — like [libuv](https://libuv.org/), but for your brain.

> **Vibe-coded.** This extension was built in a single session with [Claude Code](https://claude.com/claude-code). The code works, the lint passes, but treat it accordingly — it's vibecode quality, not battle-tested production software.

---

Brainuv keeps a small ordered queue of active work streams visible and makes rotation between them cheap.

It is **not** a task manager. It exists because people who switch context fast *inside* a stream tend to let *entire streams* stall when attention tunnels elsewhere.

## The idea

You maintain a short list of **streams** — broad work contexts like "LLM pipeline", "Review", "Infra cleanup". The top stream is your current focus. When you're done with a chunk of work, hit **Release Queue** — the current stream moves to the bottom and the next one comes up.

That's it. A manual round-robin scheduler for human attention.

![Stream Loop — main queue view](metadata/stream_loop.png)

## Install

### From Raycast Store (pending review)

Search for **Brainuv** in the Raycast Store.

### From source

```bash
git clone https://github.com/srsatt/brainuv.git
cd brainuv
npm install
npm run dev
```

## Commands

| Command | What it does |
|---------|-------------|
| **Stream Loop** | Main view — see the full queue, promote, reorder, edit, delete |
| **Release Queue** | Rotate the top stream to the bottom (bind to a hotkey!) |
| **Release & Show** | Rotate and open the list — instant "done with X, now doing Y" |
| **Add Stream** | Create a new stream with a title and color |
| **Brainuv Menu Bar** | Always-visible current stream in the menu bar |
| **Toggle Menu Bar** | Show or hide the menu bar icon |

## Screenshots

### Adding a new stream

![Add Stream](metadata/new_stream.png)

### Menu bar

![Menu bar with current stream](metadata/toolbar_window.png)

## How to use

1. Add 3–5 streams that represent your current active work contexts
2. Work on the top stream
3. When you've done enough — hit **Release Queue** (or better, bind **Release & Show** to a hotkey)
4. The next stream comes up. Repeat.

The goal is to never let a stream silently stall for hours because your attention tunneled into something else.

## Non-goals

- No subtasks, no checklists, no deadlines
- No priorities beyond manual ordering
- No project management features
- No attempt to replace your actual task tracker

If you want those things, this is not the tool. Brainuv is deliberately minimal.

## License

MIT
