<div align="center">

# RivaExits0

**Reverse engineering · Binary analysis · Native tooling · MCP servers**

[![GitHub followers](https://img.shields.io/github/followers/RivaExits0?style=social)](https://github.com/RivaExits0)
[![GitHub stars](https://img.shields.io/github/stars/RivaExits0?style=social)](https://github.com/RivaExits0)

Building practical, evidence-driven tools for understanding native binaries, crash artifacts, Android packages, and game-mod workflows.

</div>

## About

I build open-source developer tools around the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), reverse engineering, binary analysis, emulation, crash investigation, and Android/game artifact workflows.

The projects are designed to make difficult native-artifact workflows inspectable from an MCP client while keeping analysis bounded, explicit, and reproducible. Static analysis is preferred wherever possible; mutation and rebuild operations are exposed as separate, deliberate workflows.

## Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**RV-Tools**](https://github.com/RivaExits0/RV-Tools) | Native Rust toolkit for APK, DEX, AXML, resources, smali, decompilation, signing, verification, and MCP workflows. | Rust |
| [**forge-mcp**](https://github.com/RivaExits0/forge-mcp) | Game workspace and artifact workflows for archives, APKs, PE files, tables, patches, and rebuild/export operations. | Python · MCP |
| [**emu-mcp**](https://github.com/RivaExits0/emu-mcp) | Bounded function emulation, tracing, memory inspection, and controlled hooks for ELF, PE, and Mach-O binaries. | Python · Unicorn · LIEF |
| [**henry-mcp**](https://github.com/RivaExits0/henry-mcp) | Evidence-backed compatibility analysis for EXE/DLL, APK, and APK native-library pairs. | Python · MCP |
| [**crash-mcp**](https://github.com/RivaExits0/crash-mcp) | Inspection of ELF core dumps and Windows minidumps, including threads, stacks, disassembly, and crash comparison. | Python · MCP |
| [**patchlens**](https://github.com/RivaExits0/patchlens) | Function-level PE64 diffing, signature validation, change explanations, offset export, and SARIF/JSON reporting. | Rust · MCP |

## Engineering principles

- **Evidence first:** distinguish observed facts, inferred findings, and runtime limitations.
- **Bounded execution:** keep emulation, parsing, memory access, and resource extraction within explicit limits.
- **Read-only by default:** analysis should not modify the input artifact.
- **Native implementations:** prefer project-owned Rust/Python implementations over opaque external subprocess chains where practical.
- **Reproducible workflows:** expose CLI and stdio MCP entry points that can be tested with real artifacts.
- **Clear failure modes:** invalid, truncated, unsupported, or unavailable inputs should produce controlled errors.

## Quick start

Each repository contains its own setup instructions and MCP client configuration. The Python servers generally require Python 3.10+; `forge-mcp` requires Python 3.11+. Rust projects document their required toolchain versions.

| Project | Install | Verify |
| --- | --- | --- |
| [forge-mcp](https://github.com/RivaExits0/forge-mcp) | `pip install "forge-mcp[full] @ git+https://github.com/RivaExits0/forge-mcp.git@v0.1.1"` | `pytest -q` |
| [emu-mcp](https://github.com/RivaExits0/emu-mcp) | `pip install "emu-mcp @ git+https://github.com/RivaExits0/emu-mcp.git@v0.1.1"` | `pytest -q` |
| [henry-mcp](https://github.com/RivaExits0/henry-mcp) | `pip install "henry-mcp @ git+https://github.com/RivaExits0/henry-mcp.git@v0.1.1"` | `pytest -q` |
| [crash-mcp](https://github.com/RivaExits0/crash-mcp) | `pip install "crash-mcp @ git+https://github.com/RivaExits0/crash-mcp.git@v0.1.1"` | `pytest -q` |
| [patchlens](https://github.com/RivaExits0/patchlens) | `cargo install --path crates/patchlens-mcp` | `cargo test --workspace` |
| [RV-Tools](https://github.com/RivaExits0/RV-Tools) | `cargo build --release` | `cargo test --all-targets` |

Python projects expose console commands such as `forge-mcp`, `emu-mcp`, `henry-mcp`, and `crash-mcp`. Rust projects provide native CLI/MCP binaries. See each repository for optional platform tools and artifact-specific dependencies.

## Tooling

`Rust` · `Python` · `MCP` · `Unicorn` · `LIEF` · `Capstone` · `pyelftools` · `minidump` · `PE/ELF/APK/DEX/AXML` · `SARIF` · `pytest`

## Contributing

Focused bug reports, documentation improvements, reproducible fixtures, and small well-scoped pull requests are welcome. Please include the project name, platform, input format, reproduction steps, and the smallest useful sample when reporting an issue.

- [Browse the repositories](https://github.com/RivaExits0?tab=repositories)
- [Open an issue in the relevant repository](https://github.com/RivaExits0?tab=repositories)

> Static analysis is not automatically a runtime guarantee. Inspect the evidence, state the limitations, and validate important conclusions with a real artifact whenever possible.
