# Project-You

**Neuromorphic memory infrastructure for AI agents.**

Built on a CUDA-accelerated lattice physics engine, Project-You stores patterns holographically in synaptic weights — not as database records — and retrieves them through the same physics that biological memory uses. Brain cartridges are self-contained, swappable memory units that any MCP-compatible agent can mount and search.

---

## What's New

**Persistent session memory for Claude Code** — Give Claude Code memory that survives across sessions. 4-level hierarchy: auto-loaded context, topic files, semantic search over 2,000+ passages, and full transcript recall. Works today, no GPU required. **[Step-by-step setup guide](https://github.com/project-you-apps/vector-plus-studio/blob/main/docs/PERSISTENT-MEMORY-SETUP.md)**

---

- **1M pattern recall validated** — R@1=1.000 under clean, erasure, and bitflip conditions. No capacity wall. 128 MB brain, fixed regardless of pattern count.
- **Sign-zero Hamming search** — 768-bit binary codes (96 bytes/pattern), r=0.891 vs float32 cosine. No GPU needed.
- **Heartbeat v25 in testing** — Cross-platform chat logger for ChatGPT, Claude, and Gemini via network interception.

---

## Repos

| Repo | What It Does |
|------|-------------|
| **[vector-plus-studio](https://github.com/project-you-apps/vector-plus-studio)** | React + FastAPI GUI for building, searching, and managing brain cartridges. 5 search modes, RW lock, hippocampus navigation. |
| **[membot](https://github.com/project-you-apps/membot)** | Brain cartridge MCP server. Mount, search, store. Multi-session, read-only by default. HTTP + stdio. |
| **[membraine](https://github.com/project-you-apps/membraine)** | Secure web fetch MCP server. 5-layer prompt injection defense, 31 attack signatures. |

---

*Waving Cat Learning Systems — Portland, Oregon*
