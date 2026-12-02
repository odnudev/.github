# Odnu

**A runtime for coding agents.** Odnu runs Claude Code, Codex, Gemini CLI or any
other agent in terminals that keep running after you leave, and makes every turn an
agent takes a diff you can keep or undo.

The name is *undo*, backwards.

- **Every turn is a diff.** Odnu snapshots the repository when an agent starts work
  and when it stops, so each turn holds exactly what that agent changed, shell edits
  included. Keep, undo or redo it from one review queue across all your agents.
- **Status from the agents themselves.** Agents say when they are working, blocked or
  done over [OSC 7501](https://www.superlogical.com/rex/docs/build/program-status).
  Odnu never reads it off their screens, and marks what it infers.
- **A board of what needs you.** One screen sorts every terminal into Needs you,
  Working, To review and Idle.
- **Terminals that outlive Odnu.** Restart, upgrade or crash it, and every agent keeps
  running, mid-turn included.
- **Keep your multiplexer.** `odnu wrap -- claude` records an agent in a tmux or herdr
  pane, and its turns reach the same review queue.
- **One API for everything.** The TUI, the CLI, your scripts and your agents all speak
  the same JSON-RPC protocol.

Odnu runs on Linux, WSL included. It is written in Rust and licensed under MIT or
Apache-2.0.

**[odnudev/odnu](https://github.com/odnudev/odnu)**: the code, how to install it, and
the docs.

From the maker of [Termaxa](https://termaxa.com) and [zerodrop](https://zerodrop.dev).
