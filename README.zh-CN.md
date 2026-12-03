# 你好，我是张成钰（Arllo）

[English](./README.md) | **简体中文**

**AI Agent 与全栈客户端架构师** · **9 年+ 研发经验** · 中国青岛

专注于 **本地优先（Local-First）AI Agent 系统、双向复杂文档引擎与跨平台桌面/移动应用架构**（`TypeScript` · `Rust` · `Swift`）。近 6 年+ 担任商业级学术写作与知识管理软件 **Lattics**（上架 Mac App Store / iOS App Store / Microsoft Store，覆盖 13 种语言）前端技术负责人；作为**第一发明人**申请无服务器跨终端文档包合并发明专利 [`CN117743287A`](https://patents.google.com/patent/CN117743287A/zh)（实审中）。

- 个人主页：**[arllo.space](https://arllo.space)** · X：**[@Arllo9](https://x.com/Arllo9)** · 邮箱：**[dx131477@outlook.com](mailto:dx131477@outlook.com)**

---

### 端到端 AI 与文档工程闭环

近期独立设计与开源的三个核心系统构成完整的本地优先文档与智能体工程链路：

```mermaid
flowchart LR
  PDF["固定版面 PDF"] -->|"纯 Rust + WASM"| U["Unweft\nPDF 结构化逆向解析引擎"]
  U -->|"结构化语料与上下文"| A["Archilore（筑界）\nRust Agent Harness 与伴写工作台"]
  A -->|"语义化 HTML / 长文"| P["Pageweft\n同构 HTML/CSS 分页排版与 PDF 引擎"]
```

---

### 代表性开源项目

| 项目 | 技术栈 | 核心定位与可复现工程指标 |
| --- | --- | --- |
| **[Archilore（筑界）](https://github.com/dxc111/archilore)** | `Tauri 2` · `React 19` · `Rust (8 Crates)` · `Rig 0.45` · `SQLite FTS5` | **本地优先 AI 长篇共创工作台与 Rust Agent Harness。** 落地缓存稳定的 `L0–L3` 分层上下文装配（跨模式 System 前缀 **100% 字节一致**）、`L0–L5` 整级无损预算降级、16 工具治理与创作者终审提议卡（HITL）、断点续传记忆蒸馏，内置 **7 维度 17/17（100%）通过的离线确定性评测套件**（`87` 项前端单测 + `91` 项 Rust 测试，macOS 安装包仅 `11.0 MiB`）。 |
| **[Unweft](https://github.com/dxc111/unweft)** | `Rust 2024` · `WebAssembly` · `lopdf` · `skrifa` · `hayro` | **纯 Rust 单模块 WASM 本地 PDF 结构化解析引擎。** 浏览器 `Worker` 与原生 CLI 同源运行，零数据上传，攻克双栏阅读顺序重建、跨栏/跨页中英文续段、矢量三线表拓扑恢复与 `3x` 高清公式保留；在 **34 份 / 1,942 页**真实语料上实现双端 **34/34 结构一致**（**82** 项单测、**2,939** 张 PNG 零全白）。 |
| **[Pageweft](https://github.com/dxc111/page-weft)** | `TypeScript` · `Effect` · `Chromium Layout` · `pdf-lib` | **零第三方分页依赖的同构 HTML/CSS 分页预览与 PDF 导出引擎。** 共享内核贯通浏览器 `PaginatedView`、Node `renderPdf()` 与免二次排版的桌面 `completePdf()` 后处理；实测 **500 页 / 8 万节点总分页 ~498 ms**（单批阻塞 `≤ 12.4 ms < 16.6 ms` 帧预算），支持 `@page` 命名混合纸型、跨页脚注、右侧批注与多轮收敛目录（**56** 个测试套件与 **21** 类交互模板）。 |
| **[prosemirror-docx](https://github.com/dxc111/prosemirror-docx)** | `TypeScript` · `ProseMirror` · `OOXML` | 深度增强的 ProseMirror 转 Word（`.docx`）高保真导出引擎，支持 9 级混合编号、连续多栏分节、原生书签、交叉引用、题注、脚注与批注（**5 年+** 生产演进，**30** 项 OOXML 结构回归测试）。 |
| **[agent-work-harness](https://github.com/dxc111/agent-work-harness)** | `Python` · `Agent Tooling` | 面向 AI Coding Agent 的实证驱动开发规程、重构验证闭环与确定性质量门禁。 |

---

### 核心技术领域

- **AI Agent 工程**：上下文工程（`L0–L3` Prompt Cache 稳定性与 `L0–L5` 确定性预算降级）、工具权限治理与 Human-in-the-Loop 交互、离线确定性 Agent 评测体系、复杂文档结构化解析与 RAG 摄入、端侧离线推理（`sherpa-onnx`）。
- **跨端与系统架构**：`Rust`（多 Crate 工作空间、`wasm32-unknown-unknown`、`C-FFI`、`Tokio`、`rusqlite` WAL/FTS5）、`TypeScript`（`React 19`、`ProseMirror` / `TipTap`、`Effect`、`Node.js 22`）、`Tauri 2`、`Electron`、`Capacitor 8`、`Swift 6`（原生 `CloudKit` C-ABI 传输层与 `ScreenCaptureKit`）。
- **Local-First 同步与富文档**：Causal Frontier 分布式同步内核、事务性 Outbox 与崩溃恢复、AES-256-GCM 端到端加密、Yjs CRDT 离线协作合并、PDF 底层流解析及 OOXML/LaTeX/Typst/Paged-Media 出版导出管线。
