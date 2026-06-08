# 🦀 rust-learning-now

Repositório pessoal do **Thiago** aprendendo **Rust do zero** — partindo de nunca ter escrito uma linha de Rust.

## 🎯 Filosofia de aprendizado

> **A IA explica e questiona. Eu escrevo o código.**

O objetivo é aprender **de verdade**, evitando a "ilusão de aprendizado" de ter a IA escrevendo tudo.
Por isso o agente atua como **tutor socrático**: dá o *o quê* (conceitos, dicas, tradução de erros do
compilador) e nunca entrega código Rust pronto — quem digita sou eu.

Detalhes do método em [`AGENTS.md`](./AGENTS.md) / [`CLAUDE.md`](./CLAUDE.md).

## 📁 Estrutura

```
.
├── docs/                 # anotações de aprendizado (1 arquivo por projeto + índice)
│   ├── index.md          # mapa geral + glossário de conceitos
│   └── zero-hello-word.md
├── zero-helloworld/      # projeto 0 — primeiro "Hello, world!"
├── AGENTS.md             # método de tutoria (padrão multi-agente)
├── CLAUDE.md             # idem, para o Claude Code
└── README.md
```

Cada projeto é um pacote Cargo independente. Os nomes seguem `numero-por-extenso-tema`
(ex.: `zero-helloworld`) porque **nome de pacote Rust não pode começar com dígito**.

## ▶️ Como rodar um projeto

```bash
cd zero-helloworld
cargo run        # compila e executa
```

> Sempre use `cargo run` (não `rustc` direto) — o executável vai para `target/`, que é ignorado pelo git.

## 📚 Progresso

| # | Projeto | Status | Conceitos |
|---|---------|--------|-----------|
| 0 | `zero-helloworld` | ✅ | cargo, `fn main`, macros, `print!`/`println!`, placeholders `{}`, `;` |

Próximo: **Capítulo 2 do [Rust Book](https://doc.rust-lang.org/book/)** — "Adivinhe o número".

## 🔗 Recursos

- [The Rust Book (oficial)](https://doc.rust-lang.org/book/) — recurso principal
- [Rustlings](https://github.com/rust-lang/rustlings) — exercícios práticos
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
