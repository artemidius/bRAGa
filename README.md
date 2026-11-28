# bRAGa

<div align="center">

**Local-first, encrypted retrieval for RAG — one Rust core, every language you already use.**

[![CI](https://github.com/artemidius/bRAGa/actions/workflows/ci.yml/badge.svg)](https://github.com/artemidius/bRAGa/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![MSRV](https://img.shields.io/badge/MSRV-1.89-e43762)](Cargo.toml)
[![Version](https://img.shields.io/badge/version-0.1.0-informational)](CHANGELOG.md)

Point it at a folder. It indexes your files, embeds them, and stores everything in one **encrypted**
database. Ask a question; get the most relevant chunks back — with the source file, line numbers,
and a fused score.

**No server. No plumbing. No rebuilding RAG for every project.**

</div>

---

## ✨ Why bRAGa

| | |
|---|---|
| 🔒 **Encrypted at rest** | SQLCipher-backed SQLite. The key lives in `~/.braga/key` (`chmod 600`), never in the DB. |
| ⚡ **Rust fast** | One native core, no interpreter in the hot path. Scan, embed, and query in a single binary. |
| 🧠 **Hybrid retrieval** | `vec0` vector search **+** FTS5 keyword search, fused with Reciprocal Rank Fusion. |
| 🧩 **Bring your own model** | OpenAI-compatible APIs, Ollama, or an in-process `Embedder` — you pick where your text goes. |
| 🔌 **Every language** | Python, Go, JVM, .NET, and Swift, all on one frozen C ABI. Write once, bind everywhere. |
| 📦 **Zero ops** | Local files, local index. Nothing phones home, nothing to deploy. |

## 🚀 30-second quick start

```sh
braga init     # writes braga.toml + an encryption key
braga scan     # index + embed your folder
braga query "how do I reset my password?"
```

> `braga init` refuses to overwrite anything. Tweak `braga.toml`, then re-run `braga scan`.
> Verify everything with `braga doctor` (exit `0` = all checks pass).

Same flow from Python:

```python
import braga

braga.init()                                   # optional: braga.toml + key
with braga.open("braga.toml") as db:           # key defaults to ~/.braga/key
    db.update()                                # scan + embed missing chunks
    for hit in db.query("how do I reset my password?", top_k=5):
        print(f"{hit.path}:{hit.line_start}-{hit.line_end}  {hit.score:.3f}")
        print(hit.content[:200])
```

---

## 📦 Install

One core, six ways to use it. Pick your language.

> ⚠️ **Pre-release (`0.1.0`, Unreleased).** Nothing is published to PyPI, Maven Central, NuGet, or
> GitHub Releases yet — those go live when the first `v0.1.0` tag is pushed. Until then, install
> from source; each section shows how.

### 🦀 CLI (and core)

Rust 1.89+.

```sh
git clone https://github.com/artemidius/bRAGa.git
cd bRAGa
cargo install --path crates/braga-cli
```

The release pipeline builds standalone binaries for macOS (arm64), Linux (x64), and Windows (x64)
on every `v*` tag — not yet live.

```sh
braga init
braga scan
braga query "your question" --top-k 5
braga doctor
```

### 🐍 Python

Python 3.10+, plus Rust 1.89+ for a from-source install.

```sh
git clone https://github.com/artemidius/bRAGa.git
cd bRAGa
cargo build --release -p braga-ffi
pip install ./python
```

The release pipeline publishes platform wheels (bundling the native core) to PyPI on the first `v*`
tag — `pip install braga` isn't live yet.

```python
import braga

with braga.open("braga.toml") as db:
    db.update()
    hits = db.query("how do I reset my password?", top_k=5)
    for hit in hits:
        print(f"{hit.path}:{hit.line_start}-{hit.line_end}  {hit.score:.3f}")
        print(hit.content)
```

### 🐹 Go

```sh
git clone https://github.com/artemidius/bRAGa.git
cd bRAGa
cargo build --release -p braga-ffi   # once: cgo links target/release
cd go && go build ./...
```

```go
package main

import (
    "fmt"
    "log"

    braga "github.com/artemidius/bRAGa/go"
)

func main() {
    db, err := braga.Open("braga.toml", "")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    if err := db.Update(); err != nil {
        log.Fatal(err)
    }
    hits, err := db.Query("how do I reset my password?", 5)
    if err != nil {
        log.Fatal(err)
    }
    for _, h := range hits {
        fmt.Printf("%s:%d-%d  %.3f\n%s\n", h.Path, h.LineStart, h.LineEnd, h.Score, h.Content)
    }
}
```

### ☕ JVM (Java / Kotlin / Scala)

Java 21+. Build the jar from source — the native library is bundled into it:

```sh
cargo build --release -p braga-ffi
cd jvm && ./gradlew build     # → jvm/build/libs/braga-jvm-0.1.0.jar
```

The release pipeline publishes `dev.braga:braga-jvm:0.1.0` to Maven Central on the first `v*` tag —
not yet live. Once it is:

```groovy
// build.gradle
repositories { mavenCentral() }
dependencies { implementation "dev.braga:braga-jvm:0.1.0" }
```

```java
import dev.braga.Braga;

public class Demo {
    public static void main(String[] args) throws Exception {
        try (var db = Braga.open("braga.toml", null)) {
            db.update();
            for (var hit : db.query("how do I reset my password?", 5)) {
                System.out.printf("%s:%d-%d  %.3f%n%s%n",
                    hit.path(), hit.lineStart(), hit.lineEnd(), hit.score(), hit.content());
            }
        }
    }
}
```

### 🔷 .NET (C# / F#)

.NET 8+. Build from source — native runtimes for `win-x64`, `osx-arm64`, `osx-x64`, `linux-x64`,
and `linux-arm64` are staged into the package:

```sh
cd dotnet && ./build.sh        # builds the core, runs tests, `dotnet pack`
```

The release pipeline publishes `Braga` to NuGet on the first `v*` tag — not yet live. Once it is:

```sh
dotnet add package Braga
```

```csharp
using BragaNet;

Braga.Init();                              // optional: braga.toml + key
using var db = Braga.Open("braga.toml");
db.Update();
foreach (var hit in db.Query("how do I reset my password?", topK: 5))
{
    Console.WriteLine($"{hit.Path}:{hit.LineStart}-{hit.LineEnd}  {hit.Score:F3}");
    Console.WriteLine(hit.Content);
}
```

### 🦅 Swift (macOS 13+)

Consumed as a local package; build the core once first.

```sh
git clone https://github.com/artemidius/bRAGa.git
cd bRAGa
cargo build --release -p braga-ffi   # once: Package.swift links target/release
swift build --package-path swift
```

```swift
// Package.swift
.package(path: "../bRAGa/swift")
```

```swift
import Braga

let db = try Braga(configPath: "braga.toml")
defer { try? db.close() }

try db.update()
for hit in try db.query("how do I reset my password?", topK: 5) {
    print("\(hit.path):\(hit.lineStart)-\(hit.lineEnd)  \(hit.score)")
    print(hit.content)
}
```

### 🧩 Rust library

```toml
# Cargo.toml
[dependencies]
braga = { git = "https://github.com/artemidius/bRAGa" }
```

```rust
use std::path::Path;

use braga::config::Config;
use braga_storage::{Key, Store};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = Config::resolve(Some(Path::new("braga.toml")))?;
    let key = Key::load(None)?;                         // ~/.braga/key by default
    let store = Store::open(&config.storage.path, &key)?;

    // Everything else is a module away:
    //   braga::scanner::Scanner::new(config.scan.dir, store).reconcile()?;
    //   braga::retrieval::query(&store, &embedder, "your question", 5)?;
    Ok(())
}
```

### 🤖 Agentic install

Paste this into your AI agent:

```text
Install and set up bRAGa in this environment:

1. Install the platform prerequisites (detect the OS):
   - macOS: `xcode-select --install`, then Rust via
     `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`.
   - Linux (Debian/Ubuntu): `sudo apt-get install -y build-essential pkg-config libssl-dev`,
     then Rust via the same rustup command.
   - Windows: install Rust via rustup-init.exe and Visual Studio Build Tools
     ("Desktop development with C++").
   (Rust must be 1.89+.)
2. Clone https://github.com/artemidius/bRAGa.git and `cd` into it.
3. Install the CLI: `cargo install --path crates/braga-cli`.
4. Python package (if you'll use it from Python):
   `cargo build --release -p braga-ffi && pip install ./python`.
5. Initialize: `braga init` (creates `braga.toml` and an encryption key at `~/.braga/key`).
6. In `braga.toml`, set `[scan] dir` to the folder to index and `[embedding]` to a working
   provider (`openai-compatible` with a base URL + model, or `ollama`).
7. Run `braga scan`, then verify with `braga doctor` (exit 0 = all checks pass).
8. Try `braga query "<a question about the folder>"`.

Stop and report any step that fails; do not invent config values or skip the `doctor` check.
```

---

## 📐 One API, every language

The same lifecycle, idiomatically typed in every binding — no mental translation between them.

| Operation | CLI | Python | Go | JVM | .NET | Swift | Rust |
|---|---|---|---|---|---|---|---|
| Initialize | `braga init` | `braga.init()` | `braga.Init("", "")` | `Braga.init(null, null)` | `Braga.Init()` | `Braga.initialize()` | `Config::default_toml()` + `Key::generate()` |
| Open | *(per command)* | `braga.open("braga.toml")` | `braga.Open("braga.toml", "")` | `Braga.open("braga.toml", null)` | `Braga.Open("braga.toml")` | `Braga(configPath: "braga.toml")` | `Store::open(&path, &key)` |
| Reconcile + embed | `braga scan` | `db.update()` | `db.Update()` | `db.update()` | `db.Update()` | `db.update()` | `Scanner::new(dir, store).reconcile()` |
| Query | `braga query "…"` | `db.query(text, top_k=5)` | `db.Query(text, 5)` | `db.query(text, 5)` | `db.Query(text, 5)` | `db.query(text, topK: 5)` | `retrieval::query(&store, &embedder, text, 5)` |
| Verify | `braga doctor` | `db.doctor()` | `db.Doctor()` | `db.doctor()` | `db.Doctor()` | `db.doctor()` | `doctor::doctor(&config, &key, &embedder)` |
| Close | `—` | `with` / `db.close()` | `db.Close()` | try-with-resources | `using` / `Dispose()` | `db.close()` | `Drop` |

---

## 🧰 Platform prerequisites

Building the core needs a C compiler (for the SQLCipher build) and Rust 1.89+.

<details>
<summary><b>macOS</b></summary>

```sh
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

macOS uses the built-in CommonCrypto — nothing else to install.

</details>

<details>
<summary><b>Linux (Debian / Ubuntu)</b></summary>

```sh
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libssl-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

</details>

<details>
<summary><b>Windows</b></summary>

- Rust: [rustup-init.exe](https://rustup.rs)
- C compiler + linker: Visual Studio Build Tools ("Desktop development with C++")

</details>

---

## 🧠 Bring your own model

Embeddings are pluggable — pick what fits your threat model and budget:

- **Remote API** — any OpenAI-compatible endpoint (`provider = "openai-compatible"`).
- **Local server** — Ollama (`provider = "ollama"`).
- **In-process** — embed on your own machine with no server by implementing the `Embedder` trait
  (e.g. a `candle` model — experimental).

```toml
# braga.toml
[scan]
dir = "./docs"

[embedding]
provider = "ollama"                        # or "openai" | "openai-compatible"
url = "http://localhost:11434"
model = "nomic-embed-text"
```

Chunks only leave your machine when you point them at a remote provider.

## 🔐 Encrypted by default

The index is encrypted at rest; the key lives in `~/.braga/key` with mode `0600`. Nothing phones
home, and file contents or keys are never logged. Details: [`SECURITY.md`](SECURITY.md) ·
[threat model](docs/threat-model.md).

### Extra security

For sensitive data, **`braga-extra`** adds per-chunk **XChaCha20-Poly1305** encryption with keys held
*outside* the database, in-memory search, and an opt-in keyword mode with a published leakage model.

## 🌍 Platforms

| Surface | macOS | Linux | Windows |
|---|---|---|---|
| Core + CLI | ✅ | ✅ | ✅ |
| Python | ✅ | ✅ | ✅ |
| Go | ✅ | ✅ | — |
| JVM | ✅ | ✅ | — |
| .NET | ✅ | ✅ | ✅ |
| Swift | ✅ (macOS 13+) | — | — |

All wrappers share one frozen C ABI (version 1) — the same `open → update → query → doctor` surface,
idiomatically typed per language.

## 📄 License

- `braga` — **Apache-2.0**. Free to use, including in closed-source products.
- `braga-extra` — **AGPL-3.0 + commercial license**. Free for everyone; paid only if you embed it in
  a closed-source product.
