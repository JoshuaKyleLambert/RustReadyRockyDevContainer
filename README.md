# RustReadyRockyDevContainer

A ready-to-use **Rust** [Development Container](https://containers.dev/) built on [Rocky Linux](https://rockylinux.org/), preconfigured for fast builds (`clang` + `mold` + `sccache`), linting (`clippy`), formatting (`rustfmt`), testing, auditing, and a `zsh` + Oh My Zsh terminal experience.

## Quick Start

### Prerequisites
- [Docker](https://www.docker.com/) (or a compatible container runtime)
- [Visual Studio Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (or any [Dev Container-compatible tool](https://containers.dev/supporting))

### Using this Dev Container
1. Copy the [`.devcontainer`](.devcontainer) directory into your Rust project (or open this repository directly).
2. Open the folder in VS Code and run **Dev Containers: Reopen in Container** from the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).

---

## Base Image & Build Configuration

Configured in [`.devcontainer/Dockerfile`](.devcontainer/Dockerfile):

| Setting | Default | Description |
| --- | --- | --- |
| Base image | [`rockylinux/rockylinux:9`](https://hub.docker.com/r/rockylinux/rockylinux) | Official Rocky Linux container image with [EPEL](https://docs.fedoraproject.org/en-US/epel/) and CRB enabled |
| `ROCKY_VERSION` | `9` | Build argument to select the Rocky Linux major version (e.g., `9` or `10`) |
| `RUST_VERSION` | `1.97.1` | Build argument for the default Rust toolchain installed via [rustup](https://rustup.rs/) |
| `HOST_USER` | `vscode` | Non-root container user (UID/GID `1000`) with passwordless `sudo` and `/bin/zsh` default shell |
| Linker | [Clang](https://clang.llvm.org/) + [mold](https://github.com/rui314/mold) | Configured via `CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER` and `RUSTFLAGS` |
| Build cache | [sccache](https://github.com/mozilla/sccache) | Configured via `RUSTC_WRAPPER=sccache` with incremental compilation enabled |

---

## Included Utilities & Tools

### Rust Toolchain & Components ([rustup](https://rustup.rs/))
Installed system-wide under `/usr/local/rustup` and `/usr/local/cargo`:
- **Default profile**: `rustc`, `cargo`, `rust-std`, `rust-docs`
- **[Clippy](https://github.com/rust-lang/rust-clippy)** (`clippy`) — Rust linter (configured as the default check command in `rust-analyzer`)
- **[rustfmt](https://github.com/rust-lang/rustfmt)** (`rustfmt`) — Automatic Rust code formatter
- **`rust-src`** — Standard library source code for IDE navigation and `rust-analyzer`
- **`llvm-tools-preview`** — LLVM instrumentation and profiling tools for coverage reporting

### Cargo Developer Tools
Installed as fast prebuilt binaries via [cargo-binstall](https://github.com/cargo-bins/cargo-binstall):

| Tool | Description |
| --- | --- |
| [cargo-binstall](https://github.com/cargo-bins/cargo-binstall) | Installs prebuilt Rust CLI binaries quickly without compiling from source |
| [bacon](https://dystroy.org/bacon/) | Interactive background Rust code checker TUI |
| [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit) | Audits `Cargo.lock` against the RustSec Advisory Database for vulnerabilities |
| [cargo-deny](https://embarkstudios.github.io/cargo-deny/) | Lints crate dependencies for licenses, advisories, bans, and duplicates |
| [cargo-expand](https://github.com/dtolnay/cargo-expand) | Prints macro-expanded Rust source code |
| [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) | Source-based Rust code coverage powered by `llvm-tools-preview` |
| [cargo-nextest](https://nexte.st/) | Next-generation, parallel test runner for Rust |
| [cargo-watch](https://github.com/watchexec/cargo-watch) | Watches workspace files and re-runs Cargo commands on change |
| [sccache](https://github.com/mozilla/sccache) | Shared compilation cache wrapper for `rustc` |

### Compilers, Linkers & Native Build Dependencies (`dnf`)
- **[Clang](https://clang.llvm.org/)** (`clang`) — C/C++ compiler and Rust linker driver
- **[mold](https://github.com/rui314/mold)** (`mold`) — High-speed modern drop-in linker
- **[GCC / G++](https://gcc.gnu.org/)** (`gcc`, `gcc-c++`) — GNU C/C++ compilers for native/FFI crates
- **[LLDB](https://lldb.llvm.org/)** (`lldb`) — Native debugger
- **[CMake](https://cmake.org/)** (`cmake`) & **[GNU Make](https://www.gnu.org/software/make/)** (`make`) — Native build systems
- **[OpenSSL](https://www.openssl.org/)** (`openssl-devel`) & **[pkgconf](https://github.com/pkgconf/pkgconf)** (`pkgconf-pkg-config`) — TLS headers and pkg-config metadata

### Shell & CLI Utilities
- **[Zsh](https://www.zsh.org/)** + **[Oh My Zsh](https://ohmyz.sh/)** — Default shell with `git`, `rust`, and `sudo` plugins enabled
- **[Git](https://git-scm.com/)** & **[OpenSSH Client](https://www.openssh.com/)** (`openssh-clients`) — Version control and SSH access
- **[ripgrep](https://github.com/BurntSushi/ripgrep)** (`rg`) — Fast recursive text search
- **[fd](https://github.com/sharkdp/fd)** (`fd-find`) — Fast, user-friendly file finder
- **[jq](https://jqlang.org/)** — Command-line JSON processor
- **Standard utilities** — `tree`, `less`, `procps-ng`, `tar`, `unzip`, `which`, `ca-certificates`, `shadow-utils`, `sudo`

---

## VS Code Customizations

Configured in [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json):

### Extensions
| Extension | ID | Purpose |
| --- | --- | --- |
| [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) | `rust-lang.rust-analyzer` | Rust language server, type hints, code actions, and formatting |
| [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) | `tamasfe.even-better-toml` | TOML syntax highlighting and validation for `Cargo.toml` |
| [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) | `redhat.vscode-yaml` | YAML schema validation and language support |
| [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) | `vadimcn.vscode-lldb` | Native debugging for Rust binaries and tests |
| [Dependi](https://marketplace.visualstudio.com/items?itemName=fill-labs.dependi) | `fill-labs.dependi` | Dependency version and security hints inside `Cargo.toml` |
| [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) | `usernamehw.errorlens` | Inline compiler and Clippy diagnostics in the editor |
| [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) | `eamodio.gitlens` | Enhanced Git blame, history, and diff inspection |
| [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) | `editorconfig.editorconfig` | Respects `.editorconfig` formatting conventions |

### Editor & Terminal Defaults
- **Default terminal**: `zsh` (`terminal.integrated.defaultProfile.linux`)
- **Check on save**: `clippy` (`rust-analyzer.check.command`)
- **Format on save**: Enabled using `rust-lang.rust-analyzer` for Rust files
- **File watcher exclusions**: Ignores `.git/objects`, `.git/subtree-cache`, and `**/target/**`

---

## Persistent Volumes & Caching

To keep builds fast across container rebuilds, [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json) mounts four Docker volumes:

| Volume | Container Path | Purpose |
| --- | --- | --- |
| `rust-cargo-cache` | `/usr/local/cargo/registry` | Shared Cargo crate registry cache |
| `rust-cargo-git` | `/usr/local/cargo/git` | Shared Cargo Git dependency cache |
| `${localWorkspaceFolderBasename}-target` | `/build` | Per-workspace build artifacts (`CARGO_TARGET_DIR=/build/target/`) |
| `rust-sccache` | `/sccache` | Shared `sccache` compilation cache (`SCCACHE_DIR=/sccache`) |

A `postCreateCommand` automatically ensures `/usr/local/cargo`, `/sccache`, and `/build` are owned by the `vscode` user.
