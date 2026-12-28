# Odnu

**Execution infrastructure for AI coding agents.** One integration to run, observe,
review, and recover agent executions. Odnu runs Claude Code, Codex, Gemini CLI or any
other agent in terminals that keep running after you leave, and makes every turn an
agent takes a diff you can keep or undo.

The name is *undo*, backwards.

- **Every turn is a diff.** Odnu snapshots the repository when an agent starts work
  and when it stops, so each turn holds exactly what that agent changed, shell edits
  included. Keep, undo or redo it from one review queue across all your agents.
- **Flags and checks.** Say in `.odnu.toml` what a turn mustn't change without you,
  such as tests, CI or a proof's statement, and what to run after every turn. A turn
  that sets off a flag or fails a check waits for you.
- **A page for every run.** `odnu replay` writes an agent's turns as one HTML page, to
  read a long run back or to publish it.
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

Odnu runs on Linux (x86_64, WSL included) and macOS. It is written in Rust and
licensed under MIT or Apache-2.0.

```sh
curl -fsSL https://odnu.dev/install.sh | sh
```

**[odnudev/odnu](https://github.com/odnudev/odnu)**: the code and the other ways to
install it. **[odnu.dev](https://odnu.dev)**: the docs and the blog.

From the maker of [Termaxa](https://termaxa.com) and [zerodrop](https://zerodrop.dev).
