<div align="center">

<img src="apps/desktop/src-tauri/icons/128x128.png" alt="Velum Logo" width="88" height="88" />

# ✦ Velum — Scholarly LaTeX Studio

### *Where research becomes timeless literature.*

**An offline-first, cross-platform LaTeX studio built with Tauri 2, React 19, TypeScript, Rust, and Tectonic.**
<br/>Write locally. Compile confidently. Review PDFs, manage citations, and collaborate — all in one calm workspace.

<p align="center">
  <a href="https://github.com/vishalkhadatare/Velum"><img src="https://img.shields.io/badge/Tauri-2.x-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri 2" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white" alt="React 19" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" /></a>
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-2021-CE422B?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" /></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6" /></a>
</p>

<p align="center">
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" /></a>
  <a href="https://codemirror.net/"><img src="https://img.shields.io/badge/CodeMirror-6-D30707?style=for-the-badge&logo=codemirror&logoColor=white" alt="CodeMirror 6" /></a>
  <a href="https://zustand.docs.pmnd.rs/"><img src="https://img.shields.io/badge/Zustand-5-F59E0B?style=for-the-badge&logoColor=white" alt="Zustand 5" /></a>
  <a href="https://mupdf.com/"><img src="https://img.shields.io/badge/MuPDF-WASM-8B5CF6?style=for-the-badge&logo=webassembly&logoColor=white" alt="MuPDF WASM" /></a>
  <a href="https://tectonic-typesetting.github.io/"><img src="https://img.shields.io/badge/Tectonic-0.15-B64A08?style=for-the-badge&logo=latex&logoColor=white" alt="Tectonic" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-251912?style=flat-square&logo=desktop&logoColor=white" alt="Platforms" />
  <img src="https://img.shields.io/badge/pnpm-10.28-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm" />
  <img src="https://img.shields.io/badge/Turborepo-2-EF4444?style=flat-square&logo=turborepo&logoColor=white" alt="Turborepo" />
  <img src="https://img.shields.io/badge/Biome-2-60A5FA?style=flat-square&logo=biome&logoColor=white" alt="Biome" />
  <img src="https://img.shields.io/badge/Vitest-4-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Playwright-E2E-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10B981?style=flat-square" alt="License: MIT" /></a>
</p>

<p align="center">
  <a href="#-key-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-bundled-templates">Templates</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-testing--quality">Testing</a> •
  <a href="#-contributing">Contributing</a>
</p>

</div>

---

## 📖 Overview

**Velum** is a distraction-free, warm-editorial desktop workspace crafted for academic papers, theses, books, posters, CVs, and technical reports. It pairs a high-precision **CodeMirror 6** LaTeX editor with an embedded **Tectonic** compiler, live **MuPDF WebAssembly** PDF preview, bidirectional **SyncTeX**, scholarly citation management, collaborative PDF review, Git-backed local version history, and **optional** AI assistance — all while keeping every manuscript private on your own machine.

> **Local-first & author-controlled:** Editing, compiling, and reviewing work completely offline without any account or API key. Network access is only used when you explicitly opt into external integrations such as remote AI providers, Zotero cloud sync, DOI/ISBN/arXiv metadata lookup, public GitHub repository import, or update checks.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">

### ✍️ Precision LaTeX & BibTeX Editing
- Multi-file **CodeMirror 6** editor with LaTeX & BibTeX highlighting
- Optional **Vim mode** (`@replit/codemirror-vim`)
- Inline structured editors for **citations, figures, environments, cross-references, math, tables, and BibTeX entries**
- One-click formatting powered by **`tex-fmt`**
- Diagnostics, autocomplete, project-wide search, and document outline
- Command palette (`Ctrl/Cmd + K`) and customizable light/dark palettes

### 📄 Embedded Compilation & Live PDF
- Bundled offline **Tectonic** engine (default) with optional **TeX Live** backend
- Crisp, scrollable PDF rendering via **MuPDF WebAssembly**
- Bidirectional **SyncTeX** jump between source lines and PDF coordinates
- Fast-preview build options: single-pass, draft/skip-figures, and `\includeonly` chapter builds
- KaTeX math preview and PDF word count inspection

### 🧭 Collaborative PDF Review
- Highlight text, drop comments, draw freehand/arrow annotations, and organize with tags
- Per-reviewer JSON files under `review/` for clean Git diffs
- Automatic **anchor re-checking** after recompiles to detect shifted quotes
- Export full review reports as Markdown

    </td>
    <td width="50%" valign="top">

### 📚 References & Scholarly Tooling
- **Zotero** OAuth & local collection browser integration
- Import metadata by **DOI, ISBN, or arXiv ID**
- **`bibtex-tidy`** cleanup and duplicate bibliography entry detector
- Reference source manager with live citation preview cards

### 🤖 Optional AI Copilot & Skills
- Pluggable providers: **Anthropic (Claude)**, **OpenAI**, and **local Ollama** endpoints
- Strict URL/port validation when connecting to local Ollama servers
- **Author-in-control workflow:** proposed LaTeX edits appear as reviewable changes with explicit **Accept / Reject** controls
- Reusable project/user **AI Skills** stored as Markdown instructions
- Optional isolated **Python execution** managed via `uv`

### 🗂️ Project Management & Quality
- **13 built-in academic templates** + interactive *"Learn LaTeX"* onboarding project
- Import projects from **ZIP archives** or **public GitHub repositories**
- Automatic **Git-backed version history** (`libgit2`) with snapshots and diffs
- Built-in **LanguageTool grammar checking** and **Project Health** diagnostics
- Export clean project ZIP archives and detect external editors

    </td>
  </tr>
</table>

---

## 🎨 Tech Stack

<div align="center">

### Frontend & UI
![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5.9-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=for-the-badge&logo=radixui&logoColor=white)
![CodeMirror](https://img.shields.io/badge/CodeMirror_6-D30707?style=for-the-badge&logo=codemirror&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand_5-443E38?style=for-the-badge&logoColor=white)
![KaTeX](https://img.shields.io/badge/KaTeX-329894?style=for-the-badge&logo=latex&logoColor=white)

### Desktop Shell & Rust Backend
![Tauri](https://img.shields.io/badge/Tauri_2-FFC131?style=for-the-badge&logo=tauri&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Tokio](https://img.shields.io/badge/Tokio_Async-111827?style=for-the-badge&logo=rust&logoColor=orange)
![Serde](https://img.shields.io/badge/Serde_JSON%2FYAML-CE422B?style=for-the-badge&logo=rust&logoColor=white)
![libgit2](https://img.shields.io/badge/git2_(libgit2)-F05032?style=for-the-badge&logo=git&logoColor=white)
![Reqwest](https://img.shields.io/badge/Reqwest_Rustls-374151?style=for-the-badge&logo=rust&logoColor=white)

### Typesetting, PDF & Scientific Ecosystem
![Tectonic](https://img.shields.io/badge/Tectonic-B64A08?style=for-the-badge&logo=latex&logoColor=white)
![TeX Live](https://img.shields.io/badge/TeX_Live_(Optional)-008080?style=for-the-badge&logo=latex&logoColor=white)
![MuPDF](https://img.shields.io/badge/MuPDF_WASM-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)
![SyncTeX](https://img.shields.io/badge/SyncTeX-943B06?style=for-the-badge&logoColor=white)
![Zotero](https://img.shields.io/badge/Zotero_API-CC2936?style=for-the-badge&logo=zotero&logoColor=white)
![Python uv](https://img.shields.io/badge/Python_(uv)-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Optional AI Providers
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama_Local-000000?style=for-the-badge&logo=ollama&logoColor=white)

### Tooling, Testing & CI/CD
![pnpm](https://img.shields.io/badge/pnpm_10-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)
![Biome](https://img.shields.io/badge/Biome_2-60A5FA?style=for-the-badge&logo=biome&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest_4-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

### Full Stack Breakdown

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| **Desktop Shell** | Tauri 2 (`dialog`, `fs`, `shell`, `process`, `updater`) | Cross-platform native windows, IPC bridge, security & packaging |
| **Frontend Core** | React 19, TypeScript 5.9, Vite 6, `vite-plugin-top-level-await` | Fast reactive UI with ES module & WASM bundling |
| **Design System** | Tailwind CSS 4, Radix UI, Vaul, cmdk, lucide-react, Sonner, next-themes | Accessible warm-editorial components, dialogs, drawers, toasts |
| **Code Editor** | CodeMirror 6, `codemirror-lang-latex`, `@replit/codemirror-vim`, `@codemirror/merge` | Multi-file LaTeX/BibTeX editing, diffs, linting, Vim keybindings |
| **State Management** | Zustand 5 (21 focused stores) | Documents, preview, AI, reviews, history, settings, Zotero, templates |
| **PDF & Math** | MuPDF 1.27 (WASM), KaTeX, `react-markdown`, `remark-math`, `rehype-katex` | High-DPI PDF rendering, text selection, links, math formatting |
| **LaTeX & Formatting** | Tectonic 0.15 (static vcpkg deps), optional TeX Live, `tex-fmt`, SyncTeX | Offline-first PDF compilation and source formatting |
| **Rust Native Core** | Rust 2021, Tokio, Serde, `reqwest` (rustls), `git2`, `zip`, `flate2`, `sysinfo` | Async commands, Git history, ZIP/GitHub import, memory monitoring |
| **Bibliography & QA** | `bibtex-tidy`, Zotero OAuth (`hmac`/`sha1`), Crossref/OpenLibrary/arXiv lookup, LanguageTool | Citations, metadata import, duplicate checks, grammar analysis |
| **Optional AI & Python** | Anthropic API, OpenAI API, local Ollama HTTP endpoint, `uv` Python venv | Author-reviewed editing assistance and optional script execution |
| **Quality & Monorepo** | pnpm 10 workspaces, Turborepo 2, Biome 2, Husky, Vitest 4, Playwright, Cargo test | Formatting, linting, pre-commit checks, unit & E2E testing |

---

## 🏗️ Architecture

### High-Level System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend Layer (apps/desktop/src)"]
        UI["React 19 + Tailwind CSS 4 + Radix UI"]
        ED["CodeMirror 6 Editor + Inline Tools"]
        PDFV["MuPDF WASM PDF Viewer + Review Overlay"]
        STORE["Zustand Stores (21 Domain Stores)"]
        AIUI["AI Chat Bar + Accept/Reject Diff Review"]
    end

    subgraph Bridge["Tauri 2 IPC Bridge"]
        IPC["Invoke Commands + Streaming Events + Plugins"]
    end

    subgraph Backend["Rust Native Backend (apps/desktop/src-tauri/src)"]
        LATEX["latex.rs - Tectonic / TeX Live / SyncTeX"]
        HIST["history.rs - Git Version Snapshots (libgit2)"]
        IMP["project_import.rs & export.rs - ZIP / GitHub"]
        FMT["texfmt.rs - LaTeX Formatter"]
        ZOT["zotero.rs & metadata.rs - Citations & Lookup"]
        GRAM["language_tool.rs - Grammar Engine"]
        AI["ai/ - Provider Registry (Anthropic / OpenAI)"]
        UV["uv.rs - Optional Python Sandbox"]
        MEM["memory_watch.rs - System Guard"]
    end

    subgraph Storage["Local Machine Storage"]
        FS[("Project Files & .tex / .bib / assets")]
        CACHE[(".tectonic-editor/build & history")]
        REV[("review/*.json Annotations")]
    end

    subgraph Optional["Optional External Services"]
        EXT_AI["Anthropic / OpenAI / Local Ollama"]
        EXT_REF["Zotero Cloud / DOI / ISBN / arXiv"]
        EXT_GH["GitHub Public Repo Zipball"]
    end

    UI --> STORE
    ED <--> STORE
    PDFV <--> STORE
    AIUI <--> STORE
    STORE <--> IPC
    IPC <--> LATEX
    IPC <--> HIST
    IPC <--> IMP
    IPC <--> FMT
    IPC <--> ZOT
    IPC <--> GRAM
    IPC <--> AI
    IPC <--> UV
    IPC <--> MEM

    LATEX <--> FS
    LATEX <--> CACHE
    HIST <--> CACHE
    IMP <--> FS
    ZOT <--> FS
    PDFV <--> REV

    AI -.-> EXT_AI
    ZOT -.-> EXT_REF
    IMP -.-> EXT_GH
```

### Compilation & Bidirectional SyncTeX Flow

```mermaid
sequenceDiagram
    actor Author
    participant Editor as CodeMirror 6 Editor
    participant Store as Document Store
    participant Rust as Rust Backend (latex.rs)
    participant Engine as Tectonic / TeX Live
    participant PDF as MuPDF WASM Viewer

    Author->>Editor: Edit main.tex & save
    Editor->>Store: Update buffer & persist to disk
    Store->>Rust: invoke("compile_latex", options)
    Rust->>Engine: Run typesetting pass + generate SyncTeX
    Engine-->>Rust: PDF bytes + diagnostics + synctex.gz
    Rust-->>Store: Return compiled PDF & parsed log issues
    Store-->>PDF: Render updated pages via MuPDF WASM
    Author->>PDF: Double-click paragraph in PDF
    PDF->>Rust: invoke("synctex_edit", page, x, y)
    Rust-->>Editor: Jump directly to matching .tex line & column
```

### Author-in-Control AI Edit Flow

```mermaid
flowchart LR
    Prompt["Author enters prompt"] --> Provider["Configured Provider (Ollama / OpenAI / Claude)"]
    Provider --> Draft["Proposed LaTeX Changes"]
    Draft --> Review["Proposed Changes Panel (Diff View)"]
    Review -->|"Accept"| Apply["Apply Edit & Recompile PDF"]
    Review -->|"Reject"| Discard["Discard — Original Source Preserved"]
```

---

## 🧩 Backend Modules & State Stores

<details>
<summary><b>Click to expand Rust backend modules (<code>apps/desktop/src-tauri/src/</code>)</b></summary>

| Module | Responsibility |
| :--- | :--- |
| `lib.rs` / `main.rs` | Application bootstrap, plugin setup, and Tauri command registration |
| `latex.rs` | Tectonic & optional TeX Live compilation, log parsing, SyncTeX forward/inverse search |
| `history.rs` | Local Git-backed version snapshots and diffs via `libgit2` |
| `project_import.rs` | Safe ZIP extraction and public GitHub repository zipball import |
| `export.rs` | Project archive export preserving sources, reviews, and built PDF/SyncTeX |
| `texfmt.rs` | Native LaTeX source formatting via `tex-fmt` |
| `zotero.rs` | Zotero OAuth sign-in, library browsing, and citation retrieval |
| `metadata.rs` | DOI, ISBN, and arXiv citation metadata resolution with local caching |
| `reference_sources.rs` | External bibliography source configuration and management |
| `language_tool.rs` | Grammar and style checking integration |
| `ai/` | `AiProvider` trait, registry, and Anthropic / OpenAI streaming providers |
| `uv.rs` | Optional isolated Python environment setup and script execution via `uv` |
| `memory_watch.rs` | Runtime memory monitoring via `sysinfo` |

</details>

<details>
<summary><b>Click to expand Zustand frontend stores (<code>apps/desktop/src/stores/</code>)</b></summary>

| Domain | Stores |
| :--- | :--- |
| **Core Workspace** | `document-store`, `project-store`, `preview-store`, `problems-store`, `workspace-layout-store`, `settings-store` |
| **Editing & Quality** | `history-store`, `lens-store`, `grammar-store`, `semantic-index-store`, `template-store`, `onboarding-store` |
| **Review & Collaboration** | `review-store` |
| **References & Citations** | `reference-sources-store`, `zotero-store` |
| **AI & Extensions** | `ai-chat-store`, `ai-provider-store`, `proposed-changes-store`, `pending-approvals-store`, `skills-store`, `uv-setup-store` |

</details>

---

## 📑 Bundled Templates

Velum ships with **13 ready-to-compile scholarly and professional templates** in `apps/desktop/public/examples/`:

| Category | Templates |
| :--- | :--- |
| **Academic Papers** | `paper-standard` · `paper-ieee` · `paper-acm` |
| **Long-Form Writing** | `thesis-standard` · `book-standard` · `report-scientific` · `report-technical` |
| **Presentations & Visuals** | `presentation-beamer` · `poster-academic` |
| **Professional & Personal** | `cv-modern` · `letter-formal` · `newsletter` · `blank` |

---

## 📂 Project Structure

```text
Velum/
├── apps/
│   └── desktop/
│       ├── public/
│       │   ├── examples/             # 13 bundled LaTeX templates + sample PDFs
│       │   ├── tutorial/             # Interactive onboarding assets
│       │   └── tauri-shim.js         # Browser dev compatibility layer
│       ├── src/
│       │   ├── components/
│       │   │   ├── ai-chat/          # Chat bar, composer, skills, diff review
│       │   │   ├── brand/            # Velum logo mark & wordmark
│       │   │   ├── template-gallery/ # Template picker & live preview
│       │   │   ├── ui/               # Reusable Radix/Tailwind primitives
│       │   │   ├── workspace/
│       │   │   │   ├── editor/       # CodeMirror 6 + inline LaTeX editors
│       │   │   │   └── preview/      # MuPDF WASM viewer & review panels
│       │   │   ├── project-picker.tsx        # Editorial landing screen
│       │   │   ├── project-import-dialog.tsx # ZIP & GitHub importer
│       │   │   └── settings-dialog.tsx
│       │   ├── hooks/                # Custom React hooks
│       │   ├── lib/                  # Compilers, parsers, AI, PDF, SyncTeX
│       │   ├── stores/               # 21 Zustand domain stores
│       │   ├── styles/globals.css    # Theme tokens & paper-grid aesthetics
│       │   └── __tests__/            # Vitest component, lib & store tests
│       ├── e2e/                      # Playwright end-to-end tests
│       └── src-tauri/
│           ├── src/                  # Rust backend commands & services
│           ├── capabilities/         # Tauri 2 permission manifests
│           ├── icons/                # App icons (ICO, ICNS, PNG)
│           ├── Cargo.toml
│           └── tauri.conf.json
├── docs/                             # Product site & HTML documentation
├── scripts/                          # Build, audit, CI & release helpers
├── .github/workflows/                # CI, lint & gated release pipelines
├── AGENTS.md                         # Release contract & native dep policy
├── CONTRIBUTING.md                   # Setup & contribution guidelines
├── biome.json                        # Biome linter/formatter config
├── turbo.json                        # Turborepo task pipeline
└── package.json                      # Root workspace scripts
```

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Version / Notes |
| :--- | :--- |
| **Node.js** | `22+` |
| **pnpm** | `10+` (`packageManager: pnpm@10.28.2`) |
| **Rust** | `stable` toolchain (required for Tauri 2 desktop builds) |
| **Native deps (Tectonic)** | Static **ICU, HarfBuzz, Graphite2, FreeType, Fontconfig** via `vcpkg` |

<details>
<summary><b>Platform-specific native dependencies</b></summary>

**Windows (PowerShell):**
```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
git clone https://github.com/microsoft/vcpkg.git C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
[Environment]::SetEnvironmentVariable("VCPKG_ROOT", "C:\vcpkg", "User")
[Environment]::SetEnvironmentVariable("TECTONIC_DEP_BACKEND", "vcpkg", "User")
vcpkg install harfbuzz[graphite2]:x64-windows freetype:x64-windows icu:x64-windows fontconfig:x64-windows
```

**macOS (Homebrew):**
```bash
brew install icu4c harfbuzz pkg-config
```

**Linux (Ubuntu / Debian):**
```bash
sudo apt install libicu-dev libgraphite2-dev libharfbuzz-dev libfreetype-dev libfontconfig-dev libwebkit2gtk-4.1-dev libappindicator3-dev
```

For full details (including release static linking), see [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md).

</details>

### Installation

```bash
git clone https://github.com/vishalkhadatare/Velum.git
cd Velum
pnpm install
```

### Run Desktop App (Recommended)

```bash
pnpm dev:desktop
```

This launches the Vite dev server on `http://localhost:1420` and opens the native Tauri 2 desktop window with full Rust backend capabilities.

### Run Frontend Only (Browser Dev Mode)

```bash
pnpm --filter=@opal/desktop dev --host 127.0.0.1
```

Open `http://127.0.0.1:1420` in your browser. Note that native desktop integrations (embedded Rust compilation, native OS dialogs, `libgit2` history, and Zotero OAuth) require running via `pnpm dev:desktop`.

### Production Build

```bash
pnpm build:desktop
```

---

## 🧪 Testing & Quality

```bash
# Lint & format check (Biome)
pnpm lint

# Auto-fix formatting & lint issues
pnpm lint:fix

# Frontend unit & component tests (Vitest)
pnpm --filter=@opal/desktop test

# End-to-end tests (Playwright)
pnpm --filter=@opal/desktop test:e2e

# Release notes helper tests
pnpm test:release-notes

# Rust backend tests (Cargo)
cd apps/desktop/src-tauri && cargo test
```

---

## 🔐 Privacy & Security

- **Offline by default:** All `.tex`, `.bib`, image, PDF, review, and version-history files stay strictly on your local filesystem.
- **Zero mandatory accounts:** No sign-in required to write, format, compile, or review manuscripts.
- **Explicit network boundaries:** Remote requests only occur when you configure or invoke Anthropic/OpenAI/Ollama, Zotero, DOI/ISBN/arXiv metadata lookup, public GitHub imports, or update checks.
- **Strict Content Security Policy:** Configured in [`apps/desktop/src-tauri/tauri.conf.json`](apps/desktop/src-tauri/tauri.conf.json).
- **Safe updater setup:** Before publishing your own desktop auto-update releases, generate a fresh Tauri minisign keypair and update `plugins.updater.pubkey` in `tauri.conf.json`.

---

## 📦 Release Pipeline

Production releases are managed by [`.github/workflows/release.yml`](.github/workflows/release.yml) using a **gated draft-first pipeline** covering Windows (`x86_64`), Linux (`.deb` & `AppImage` on Ubuntu 22.04/24.04), and macOS (`arm64` & `x86_64`). See [AGENTS.md](AGENTS.md) for architecture audits, native dependency rules, and verification gates.

---

## 🤝 Contributing

Contributions, bug reports, and feature ideas are welcome!

1. Fork the repository at [vishalkhadatare/Velum](https://github.com/vishalkhadatare/Velum)
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Make your changes and run `pnpm lint`, `pnpm --filter=@opal/desktop test`, and `cargo test`
4. Open a Pull Request following [Conventional Commits](https://www.conventionalcommits.org/)

See [CONTRIBUTING.md](CONTRIBUTING.md) for environment setup and conventions.

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for full license text and required copyright notices.

<div align="center">

<br/>

Maintained by **[@vishalkhadatare](https://github.com/vishalkhadatare)** · Repository: **[vishalkhadatare/Velum](https://github.com/vishalkhadatare/Velum)**

*Crafted for calm, focused, timeless scholarly writing.*

</div>
