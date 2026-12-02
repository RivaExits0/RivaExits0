<div align="center">

# RivaExits0

**Reverse engineering · Binary analysis · MCP tooling**

[![GitHub followers](https://img.shields.io/github/followers/RivaExits0?style=social)](https://github.com/RivaExits0)
[![GitHub stars](https://img.shields.io/github/stars/RivaExits0?style=social)](https://github.com/RivaExits0)

Open-source [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers for inspecting binaries, understanding compatibility, debugging crashes, and supporting game-modding workflows.

</div>

## Focus

I build tools that make reverse-engineering workflows easier to inspect from an MCP client. The projects below are currently centered on PE, ELF, APK, Mach-O, and related native artifacts. Most analysis paths are static and read-only; **forge-mcp** also exposes explicit edit, patch, rebuild, export, and undo workflows for game assets.

## Projects

### Game modding and artifact workflows

- [**forge-mcp**](https://github.com/RivaExits0/forge-mcp) — A Python MCP server for game workspaces and modding helpers across hex data, PE/APK files, Unity/Unreal assets, tables, archives, and patches. Its MCP surface includes `open_game`, `inspect`, `search`, `edit`, `patch_code`, `rebuild`, `validate`, `export`, `diagnose`, and `undo`.

### Emulation and compatibility analysis

- [**emu-mcp**](https://github.com/RivaExits0/emu-mcp) — Isolated function emulation with Unicorn. Load ELF/PE/Mach-O binaries, run a function with bounded execution, trace addresses and memory access, inspect or write emulated memory, stub calls, and reset the session through `emu_load`, `emu_run`, `emu_trace`, `emu_read_mem`, `emu_write_mem`, `emu_hook_call`, and `emu_reset`.

- [**henry-mcp**](https://github.com/RivaExits0/henry-mcp) — Evidence-backed static compatibility analysis for EXE/DLL, APK/Kotlin, APK/ELF `.so`, and related module pairs. It provides `henry_inspect_file`, `henry_analyze_pair`, `henry_predict_failure_scenarios`, `henry_explain_finding`, and `henry_reset` without executing, injecting, or modifying the analyzed files.

### Crash and binary-diff analysis

- [**crash-mcp**](https://github.com/RivaExits0/crash-mcp) — A Python MCP server for ELF core dumps and Windows minidumps. Load a dump, inspect its summary and threads, retrieve stacks, disassemble around an address, and compare dumps with `crash_load`, `crash_summary`, `crash_threads`, `crash_stack`, `crash_disassemble`, and `crash_compare`.

- [**patchlens**](https://github.com/RivaExits0/patchlens) — A Rust CLI and MCP server for static PE64 binary diffing and signature analysis. Its five MCP tools—`diff_builds`, `check_signatures`, `explain_change`, `export_offsets`, and `ci_report`—cover function-level changes, signature checks and suggestions, disassembly explanations, offset exports, and SARIF/JSON CI reports.

## Install and verify

Each project documents a stdio MCP setup for Claude Desktop and other MCP clients. The Python servers require Python 3.10+ (forge-mcp requires Python 3.11+); patchlens requires Rust 1.88+.

| Project | Install from GitHub | Test command |
| --- | --- | --- |
| [forge-mcp](https://github.com/RivaExits0/forge-mcp) | `pip install "forge-mcp[full] @ git+https://github.com/RivaExits0/forge-mcp.git@v0.1.1"` | `pytest -q` |
| [emu-mcp](https://github.com/RivaExits0/emu-mcp) | `pip install "emu-mcp @ git+https://github.com/RivaExits0/emu-mcp.git@v0.1.1"` | `pytest -q` or `make test` |
| [henry-mcp](https://github.com/RivaExits0/henry-mcp) | `pip install "henry-mcp @ git+https://github.com/RivaExits0/henry-mcp.git@v0.1.1"` | `pytest -q` |
| [crash-mcp](https://github.com/RivaExits0/crash-mcp) | `pip install "crash-mcp @ git+https://github.com/RivaExits0/crash-mcp.git@v0.1.1"` | `make test` |
| [patchlens](https://github.com/RivaExits0/patchlens) | `cargo install --path crates/patchlens-mcp` | `cargo test --workspace` |

The Python servers expose console entry points such as `forge-mcp`, `emu-mcp`, `henry-mcp`, and `crash-mcp`; patchlens provides both `patchlens` and `patchlens-mcp` binaries. See each repository for optional system dependencies and platform-specific details.

## Technology

- **Python:** MCP servers, binary/file format inspection, emulation and crash analysis
- **Rust:** PE64 parsing, function matching, signature analysis, CLI and MCP server components
- **Core libraries and tools:** Unicorn, LIEF, Capstone, `pefile`, `pyelftools`, `minidump`, `rmcp`, and pytest-based test suites
- **Transport:** MCP over stdio

## Contributing and contact

Issues, focused bug reports, documentation improvements, and small, well-scoped pull requests are welcome in the relevant repository. Please include the project name, platform, input format, reproduction steps, and the smallest useful sample or fixture when sharing a problem.

- Open an issue in the [repository that owns the component](https://github.com/RivaExits0)
- Browse all public work on the [RivaExits0 GitHub profile](https://github.com/RivaExits0)

> Static analysis first where applicable: inspect evidence, state limitations, and avoid treating an analysis result as a runtime guarantee.
