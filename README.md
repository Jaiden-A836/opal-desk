# Opal Desk

Opal Desk is a workflow helper built in Rust that keeps a list of Task Tracker in a Markdown Ledger file and finds them with Substring Search. It opens in a browser window, also works from the terminal, has no dependencies and is covered by tests.

**Works on:** Windows, macOS and Linux. **Edition:** Rust, browser window.

## What it does

| Part | Choice | What it does |
| --- | --- | --- |
| Tracks | Task Tracker | Prioritized actionable items |
| Storage | Markdown Ledger | Plain-text Markdown table file (`data/items.md`) |
| Search | Substring Search | Case-insensitive keyword lookup |
| Theme | Plum Focus | Accent colour #DD8DFA |

## Use

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the window: type an entry and press Enter, search with the box, delete with the
button. If the browser does not open, copy the address printed in the terminal. Press `Ctrl+C` in
the terminal to quit. The window only listens on `127.0.0.1` and every request needs a random token
that is part of the printed address.

For the terminal, the same list is available as commands:

```bash
cargo run --release -- add "first entry" --tag demo
cargo run --release -- list
cargo run --release -- query demo
cargo run --release -- remove 1
```

Pass `--data FILE` or set `OPAL_DESK_DATA` to keep the list somewhere else.
Run `cargo run --release -- --help` for every option.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).
