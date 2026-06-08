# 🦀 rust-learning-now

Thiago's personal repository for **learning Rust from scratch** — starting from never having written a single line of Rust.

## 🎯 Learning philosophy

> **The AI explains and questions. I write the code.**

The goal is to learn **for real**, avoiding the "illusion of learning" that comes from having the AI write everything.
That's why the agent acts as a **Socratic tutor**: it provides the *what* (concepts, hints, compiler-error
translation) and never hands over ready-made Rust code — I'm the one typing it.

Method details in [`AGENTS.md`](./AGENTS.md) / [`CLAUDE.md`](./CLAUDE.md).

## 📁 Structure

```
.
├── docs/                 # learning notes (1 file per project + index)
│   ├── index.md          # overview map + concept glossary
│   └── zero-hello-word.md
├── zero-helloworld/      # project 0 — first "Hello, world!"
├── AGENTS.md             # tutoring method (multi-agent standard)
├── CLAUDE.md             # same, for Claude Code
└── README.md
```

Each project is an independent Cargo package. Names follow `number-in-words-topic`
(e.g. `zero-helloworld`) because **a Rust package name cannot start with a digit**.

## ▶️ How to run a project

```bash
cd zero-helloworld
cargo run        # compiles and runs
```

> Always use `cargo run` (not `rustc` directly) — the executable goes to `target/`, which is git-ignored.

## 📚 Progress

| # | Project | Status | Concepts |
|---|---------|--------|----------|
| 0 | `zero-helloworld` | ✅ | cargo, `fn main`, macros, `print!`/`println!`, `{}` placeholders, `;` |

Next: **Chapter 2 of the [Rust Book](https://doc.rust-lang.org/book/)** — "Guessing Game".

## 🔗 Resources

- [The Rust Book (official)](https://doc.rust-lang.org/book/) — main resource
- [Rustlings](https://github.com/rust-lang/rustlings) — hands-on exercises
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
