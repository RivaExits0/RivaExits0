<div align="center">

# RivaExits0

**Reverse engineering · Binary analysis · Native tooling · MCP**

I build practical tools for understanding binaries, crash artifacts, Android packages, and game-mod workflows.

[Repositories](https://github.com/RivaExits0?tab=repositories) · [Issues](https://github.com/RivaExits0?tab=repositories)

</div>

## About me

I’m an independent developer focused on reverse engineering, native software, binary formats, emulation, and developer tooling. I enjoy turning difficult low-level workflows into clear, inspectable tools that can be used from the command line or through the Model Context Protocol.

My work is mostly centered on Rust and Python, with a strong preference for evidence-based analysis, bounded execution, reproducible results, and clear failure modes.

## What I’m building

- **Binary analysis:** PE, ELF, APK, DEX, AXML, native libraries, signatures, and function-level changes.
- **Crash investigation:** ELF core dumps, minidumps, threads, stacks, disassembly, and comparisons.
- **Emulation:** Controlled function execution, tracing, memory inspection, and hooks.
- **Game and Android workflows:** Artifact inspection, patching, resources, archives, rebuilds, and compatibility checks.
- **MCP tooling:** Small, composable servers that make low-level analysis accessible from MCP clients.

## Featured projects

- [**RV-Tools**](https://github.com/RivaExits0/RV-Tools) — Native Rust toolkit for APK, DEX, AXML, resources, smali, signing, verification, and MCP workflows.
- [**forge-mcp**](https://github.com/RivaExits0/forge-mcp) — Game workspace and artifact tooling for archives, APKs, PE files, patches, and rebuild workflows.
- [**emu-mcp**](https://github.com/RivaExits0/emu-mcp) — Bounded native-function emulation with tracing, memory access, and controlled hooks.
- [**henry-mcp**](https://github.com/RivaExits0/henry-mcp) — Compatibility analysis for EXE/DLL, APK, and native-library pairs.
- [**crash-mcp**](https://github.com/RivaExits0/crash-mcp) — Crash-dump inspection for ELF cores and Windows minidumps.
- [**patchlens**](https://github.com/RivaExits0/patchlens) — PE64 diffing, signature analysis, change explanations, and CI reports.

## Principles

- Evidence before assumptions.
- Read-only analysis by default.
- Explicit limits for parsing and execution.
- Native, reproducible, and testable implementations.
- Honest reporting of uncertainty and environmental limitations.

## Tech

`Rust` · `Python` · `MCP` · `Unicorn` · `LIEF` · `Capstone` · `PE` · `ELF` · `APK` · `DEX` · `SARIF`

If you’re interested in reverse engineering, binary tooling, emulation, or MCP, feel free to explore the repositories and open an issue with a reproducible example.
