# RootLine

**A lightweight Linux diagnostics and automation CLI written in Rust.**

RootLine aims to provide a unified command-line interface for system inspection and everyday administration tasks.

> **Status:** Work in progress (v0.1.0). CPU, memory and process monitoring are planned; they are not yet available as CLI commands.

---

## Commands

| Command | Description |
| :--- | :--- |
| `help [command]` | Display the built-in help |
| `ip` | Display local and public IP addresses |
| `git push` | Stage, commit and push changes in the current Git repository |

The `ip` command uses network access to determine the public IP address. The Git helper runs `git add .`, `git commit` and `git push`; use it only when you intend to stage and publish the current changes.

## Build and run

Requires Rust and Cargo. Git is required for the Git helper.

```sh
git clone https://github.com/secr1t/RootLine.git
cd RootLine
cargo build --release
```

Run commands during development:

```sh
cargo run -- help
cargo run -- ip
```

The intended command syntax is:

```text
rl <command> [subcommand] [args...]
```

The current Cargo build produces `target/release/RootLine`.

## Roadmap

- CPU, memory and process inspection.
- Additional system and network diagnostics.
- A unified, minimal command interface.
