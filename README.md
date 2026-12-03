# Hi, I'm Chengyu Zhang (Arllo)

**English** | [简体中文](./README.zh-CN.md)

**AI Agent & Full-Stack Client Architect** · **9+ Years of Engineering Experience** · Qingdao, China

I build **local-first AI Agent systems, bidirectional document engines, and cross-platform desktop/mobile applications** in **TypeScript, Rust, and Swift**. Over the past 6+ years, I have led frontend & client architecture for commercial academic writing and knowledge software (**Lattics**, available on the Mac App Store, iOS App Store, and Microsoft Store across 13 languages), and I am the **First Inventor** of patent application [`CN117743287A`](https://patents.google.com/patent/CN117743287A/zh) on serverless multi-terminal document bundle merging.

- Website: **[arllo.space](https://arllo.space)** · X: **[@Arllo9](https://x.com/Arllo9)** · Email: **[dx131477@outlook.com](mailto:dx131477@outlook.com)**

---

### End-to-End AI & Document Engineering Stack

My recent open-source systems form a complete local-first document & agent pipeline:

```mermaid
flowchart LR
  PDF["Fixed-Layout PDFs"] -->|"Pure Rust + WASM"| U["Unweft\nStructural PDF -> HTML Parser"]
  U -->|"Clean Structure & Context"| A["Archilore (筑界)\nRust Agent Harness & Co-Writing Studio"]
  A -->|"Semantic HTML / Prose"| P["Pageweft\nIsomorphic HTML/CSS -> PDF Engine"]
```

---

### Flagship Open-Source Projects

| Project | Stack | What It Solves & Verified Engineering Metrics |
| --- | --- | --- |
| **[Archilore (筑界)](https://github.com/dxc111/archilore)** | `Tauri 2` · `React 19` · `Rust (8 Crates)` · `Rig 0.45` · `SQLite FTS5` | **Local-First AI Long-Form Co-Writing Studio & Rust Agent Harness.** Features cache-stable `L0–L3` context assembly (`100%` byte-identical system prefix across modes), `L0–L5` non-truncating budget degradation, 16 governed narrative tools with Human-in-the-Loop Proposal Cards, resumable memory distillation, and a **17/17 (100%) deterministic 7-dimension Agent Eval suite** (`87` frontend + `91` Rust tests, `11.0 MiB` macOS DMG). |
| **[Unweft](https://github.com/dxc111/unweft)** | `Rust 2024` · `WebAssembly` · `lopdf` · `skrifa` · `hayro` | **Pure-Rust & Single-WASM PDF-to-Reflowable-HTML Structural Parser.** Zero-upload browser `Worker` & CLI engine reconstructing multi-column reading order, CJK/Latin cross-page continuations, vector-ruled & open tables, and `3x` high-DPI math equations. Verified **34/34 structural parity** across a **1,942-page** real-world corpus (**82** Rust tests, **2,939** verified PNGs). |
| **[Pageweft](https://github.com/dxc111/page-weft)** | `TypeScript` · `Effect` · `Chromium Layout` · `pdf-lib` | **Zero-Dependency Isomorphic HTML/CSS Pagination & Headless PDF Engine.** Shared kernel across in-browser `PaginatedView`, Node `renderPdf()`, and browser-free `completePdf()` desktop post-processing. Paginates **500 pages / 80k DOM nodes in ~498 ms** (`≤ 12.4 ms` per batch `< 16.6 ms` frame budget) with `@page` named pages, footnotes, side-notes, and convergent multi-pass TOC (**56** test suites & **21** live Playground templates). |
| **[prosemirror-docx](https://github.com/dxc111/prosemirror-docx)** | `TypeScript` · `ProseMirror` · `OOXML` | High-fidelity ProseMirror-to-Word (`.docx`) serializer enhanced with 9-level hybrid numbering, continuous multi-column sections, native Word bookmarks, cross-references, captions, footnotes, and comments (**5+ years** of production evolution, **30** OOXML regression tests). |
| **[agent-work-harness](https://github.com/dxc111/agent-work-harness)** | `Python` · `Agent Tooling` | Evidence-driven workflow protocols, refactor verification loops, and quality gates for AI coding agents. |

---

### Core Technical Focus

- **AI Agent Engineering**: Context Engineering (`L0–L3` prompt-cache stability & `L0–L5` deterministic budget degradation), Tool Governance & Human-in-the-Loop Proposal UX, Deterministic Offline Agent Evals, Structure-Aware RAG Ingestion, On-Device Inference (`sherpa-onnx`).
- **Systems, Desktop & Mobile**: `Rust` (Multi-crate workspaces, `wasm32-unknown-unknown`, `C-FFI`, `Tokio`, `rusqlite` WAL/FTS5), `TypeScript` (`React 19`, `ProseMirror` / `TipTap`, `Effect`, `Node.js 22`), `Tauri 2`, `Electron`, `Capacitor 8`, `Swift 6` (native `CloudKit` C-ABI transport & `ScreenCaptureKit`).
- **Local-First Sync & Rich Documents**: Causal-frontier sync kernels, transactional outboxes, crash-safe local storage, AES-256-GCM E2EE, Yjs CRDT collaboration, PDF stream parsing, OOXML/LaTeX/Typst/Paged-Media publishing pipelines.
