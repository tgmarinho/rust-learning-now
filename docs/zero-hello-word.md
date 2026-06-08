# 📦 zero-helloworld — Meu primeiro programa em Rust

> Projeto: imprimir "Hello, world!" no console.

---

## 🛠️ Cargo (o "canivete suíço" do Rust)

`cargo` é a ferramenta que cria, compila e roda projetos Rust.

| Comando | O que faz |
|---|---|
| `cargo new nome` | Cria um projeto novo com a estrutura básica |
| `cargo build` | Só **compila** o código (gera o executável) |
| `cargo run` | **Compila e executa** de uma vez |
| `cargo --version` | Mostra a versão instalada |

---

## 📁 Estrutura que o `cargo new` cria

```
zero-helloworld/
├── Cargo.toml      # "identidade" do projeto: nome, versão, dependências
├── Cargo.lock      # trava as versões exatas das dependências (vai pro git em apps)
├── src/
│   └── main.rs     # onde o código vive
└── target/         # arquivos compilados (PESADO e descartável → vai no .gitignore)
```

- **`Cargo.toml`** → eu edito (configuro o projeto).
- **`Cargo.lock`** → o cargo gerencia sozinho.
- **`target/`** → nunca commitar; recriável com `cargo build`.

---

## 🧩 Anatomia do `main.rs`

```rust
fn main() {
    println!("Hello, world!");
}
```

### `fn`
Abreviação de **function** (função). Toda função começa com `fn`.

### `main`
Função **especial**: é o **ponto de partida** do programa. Todo programa Rust começa a rodar pelo `main`.

### `()`  — os parênteses
Lugar dos **parâmetros** (as "entradas" da função). No `main` estão **vazios** porque ele não recebe nada.

> 💡 `()` = "o que entra" · `{}` = "o que faz"

### `{ }` — as chaves
O **corpo** da função: o código que de fato executa fica aqui dentro.

### `println!`
Imprime texto no console e pula uma linha.

⚠️ O **`!`** indica que isso é uma **macro**, não uma função.

#### O que é uma macro?
Uma macro é um **"código que escreve código"** automaticamente, **antes** de o programa compilar.

> 🪧 Analogia do carimbo: em vez de escrever a mesma coisa à mão várias vezes,
> você "carimba" com a macro, e o Rust expande isso em código de verdade.

**Por que `println!` é macro e não função?** Porque aceita número **variável** de
argumentos e confere na compilação se o texto bate com os valores:

```rust
println!("oi");
println!("{} tem {} anos", "Ana", 30);
println!("{} + {} = {}", 2, 3, 5);
```

Uma função normal precisa de um número **fixo** de argumentos — por isso `println`
precisa ser macro.

| | Função | Macro |
|---|---|---|
| Sintaxe | `nome()` | `nome!()` |
| Marca | sem `!` | tem `!` |
| Quando age | em tempo de execução | gera código antes de compilar |
| Argumentos | número fixo | pode ser variável |

Outras macros que vão aparecer: `vec!`, `format!`, `print!`.
Por enquanto basta **usar** as prontas — criar macros é tópico avançado.

Regra de bolso: **viu `!`, é macro.**

### `;` (ponto e vírgula)
Termina uma instrução (statement) em Rust. (Lembra Java!)

**Regra prática:** sempre termine as linhas com `;`.

🌱 *Semente pra depois:* a **última** linha de um bloco **sem `;`** vira o
**valor de retorno** do bloco. Isso é uma diferença grande de Java e a gente
volta nisso ao estudar funções que retornam valores. Por enquanto: `;` sempre.

Erro típico de esquecer o `;`:
```
error: expected `;`, found `println`
```

---

## 🖨️ `print!` vs `println!`

| Macro | O que faz |
|---|---|
| `println!` | imprime **e pula uma linha** (`ln` = *line*) |
| `print!` | imprime **sem pular linha** (o próximo texto cola) |

```rust
print!("Estou aprendendo Rust");
println!("I'm learning Rust lang");
// saída (tudo na mesma linha, grudado):
// Estou aprendendo RustI'm learning Rust lang
```

---

## 🔣 Placeholders `{}` — colocando valores no texto

O `{}` dentro do texto é um **espaço reservado**: "vou colocar um valor aqui".

```rust
println!("I'm learning {} lang", "Rust");
//                     ↑          ↑
//                  espaço      valor que entra no espaço
// saída: I'm learning Rust lang
```

**Ordem:** os `{}` são preenchidos na **mesma ordem** dos valores —
1º `{}` ← 1º valor, 2º `{}` ← 2º valor, e assim por diante.

```rust
println!("Eu {} me chamo {}", "Thiago", "Thiago Marinho");
// saída: Eu Thiago me chamo Thiago Marinho
```

⚠️ Se abrir `{}` e **não passar valor**, a macro reclama **na compilação**:
```
error: 1 positional argument in format string, but no arguments were given
```
👉 Isso é a **macro fazendo o trabalho dela** — pegando o erro antes de rodar.
(É o que uma função normal não conseguiria fazer.)

---

## ⚠️ Pegadinhas que descobri na prática
- Nome de projeto **não pode começar com número** (`01-hello` falha → usei `zero-helloworld`).
- `cargo` só funciona **dentro** da pasta do projeto (onde tem `Cargo.toml`).
- Esquecer `;` entre as linhas → `error: expected ;`.
- Abrir `{}` sem passar valor → erro de compilação da macro.

---

## 🔑 Conceitos novos desta etapa
- [ ] cargo (new / build / run)
- [ ] estrutura de um projeto Rust
- [ ] `fn` e a função `main`
- [ ] parâmetros `()` vs corpo `{}`
- [ ] macro vs função (o `!`)
- [ ] `print!` vs `println!`
- [ ] placeholders `{}` no texto
- [ ] `;` termina instruções
- [ ] `target/` e por que ignorar no git

*(marque [x] quando sentir que entendeu de verdade — teste: reescreva o `main.rs` do zero sem olhar)*
