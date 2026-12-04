# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Add reusable FTAB UB thesis guidance for the September 2026 profile with local APA 7 and a historical FTP 2022/2023 alternative.
- Update Blader Humanizer to v4.0.0 and add Adhiprib v1.7.2 and OpenCraft v1.0.0. Document selective routing for that intermediate revision.
- Retire the three Humanizer packages from active distribution and route Indonesian academic prose through academic-writing-indonesia. The current bundle contains 204 top-level skills.

## [1.10.0] - 2026-11-25

### Added
- **1 New Unified Skill (203 Unified Skills Milestone - FTAB/FTP UB Academic Writing)**:
  - `skripsi-ftab-ub`: Reusable undergraduate thesis (*skripsi* / proposal) skill for Fakultas Teknologi Agroindustri dan Biosistem (FTAB, formerly FTP) Universitas Brawijaya, including `references/pedoman-format-ftab-ub.md`, `references/sitasi-harvard-ftp-dan-rubrik.md`, and `references/audit-kedalaman-dan-koherensi.md`. Covers §5.1–§5.3 formatting, 1-page 4-paragraph `RINGKASAN`/`SUMMARY`, Harvard-FTP citations & 100% bijectivity, `draw.io` 600 dpi diagrams, depth/coherence auditing, `[[MERAH: ...]]` uncertainty tracking, pre-overwrite SHA-256 archiving, and OOXML-safe Excel reference workbook editing.

### Fixed
- **Skill Router Playbook B**: Fixed escaped control-character typos (`bahasa-inti`, `bahasa-peneliti`, `typst`, `academic-pptx`) and added `skripsi-ftab-ub` to **Playbook B** in `skills/skill-router/SKILL.md`.

## [1.9.0] - 2026-11-17

### Added
- **2 New Unified Skills (202 Unified Skills Milestone - Token Optimization Suite)**:
  - `caveman`: Official prompt behavioral optimization skill based on Julius Brussee's viral framework (*"Why use many token when few token do trick"*). Strips conversational filler, pleasantries, and unnecessary articles while maintaining 100% byte-for-byte fidelity for code blocks, file paths, commands, and error logs, backed by auto-clarity guardrails.
  - `rtk`: Rust Token Killer CLI proxy integration guide and command wrapper for terminal commands (`git status/log/diff`, `pytest`, `cargo`, `npm test`, `docker build`). Compresses CLI outputs by 60%–90% before entering LLM context, with support for `rtk gain` savings analytics.
- **Skill Router Enhancement**:
  - Added **Playbook J: Token Optimization & High-Efficiency Agent Runs** to `skills/skill-router/SKILL.md` orchestrating paired usage of `caveman` (output prose compression) and `rtk` (input CLI log compression).
- **Automated Test Suite Expansion**:
  - Updated `scripts/test-suite.ps1` to assert 202 unified skills, validating frontmatter integrity and Playbook J routing logic.

## [1.8.0] - 2026-11-14

### Added
- **2 New Unified Skills (200 Unified Skills Milestone)**:
  - `find-docs`: Official Upstash Context7 documentation retrieval skill providing real-time, version-specific API reference fetching directly into agent context.
  - `context7`: Dedicated dual-mode (MCP `@upstash/context7-mcp` & CLI `ctx7`) developer knowledge orchestrator to eliminate hallucinations for modern software stacks (Next.js 15, React 19, Tailwind v4, Prisma, etc.).
- **Global Documentation Lookup Directives**:
  - Deployed mandatory Context7 lookup rules across Google Antigravity (`~/.gemini/GEMINI.md`), Anthropic Claude (`~/.claude/CLAUDE.md`), and OpenAI Codex (`~/.codex/instructions.md`), requiring agents to consult authoritative docs before generating code for modern libraries or frameworks.
- **Skill Router Enhancement**:
  - Updated `skills/skill-router/SKILL.md` Playbook A (High-Craft Frontend) and MCP Decision Matrix with Context7 tools (`resolve-library-id`, `query-docs`).
- **Automated Test Suite Expansion**:
  - Updated `scripts/test-suite.ps1` to assert 200 unified skills across all local agent hubs with 100% test gate passing.

## [1.7.0] - 2026-11-13

### Added
- **1 New Unified Skill** (total skills increased from 197 to 198):
  - penulisan-ilmiah-sinta: Pedoman dan standar gaya penulisan naskah akademik/artikel jurnal ilmiah Bahasa Indonesia bereputasi (Sinta 1, Sinta 2, Sinta 3, dan Scopus berbahasa Indonesia). Menegakkan aturan sintaksis fleksibel tanpa storytelling/cerpen populer, tanpa arkaisme kuno, larangan total em dash bergaya, kepatuhan koma EYD V (larangan koma sebelum *sehingga*, larangan *namun* di tengah kalimat), kaidah keutuhan alinea (minimal 3 kalimat per paragraf), dan glosarium baku teknik/agroindustri/riset operasi.
- **Skill Router Enhancement**:
  - Diintegrasikan ke dalam skill-router (Playbook B: Penulisan Bahasa Indonesia, Skripsi & Laporan Akademik) untuk mengorkestrasi penulisan naskah jurnal nasional bereputasi.
- **Automated Test Suite Expansion (scripts/test-suite.ps1)**:
  - Test 4 ditingkatkan untuk memvalidasi keberadaan dan aturan integritas penulisan-ilmiah-sinta bersama ahasa-inti dan ahasa-peneliti (198 skills verified).

## [1.6.0] - 2026-10-30

### Added
- **1 New Unified Skill** (total skills increased from 196 to 197):
  - nti-slop-presentation: Human-level, non-cliché presentation engineering framework eliminating AI tropes, generic 3D orbs, low-contrast slides, and empty corporate buzzwords.
  - Added sub-skills compose-preview and device-hub to ndroid-cli.
- **12th Universal Active MCP Server**:
  -
ea: Reverse Engineer Anything (
ea-agents@6.7.0 mcp) integrated across all agent templates (Codex TOML, Claude Desktop JSON, Claude Code, and Antigravity).
- **Non-Destructive Smart Config Merging (scripts/merge-configs.py)**:
  - Safely merges missing MCP servers into existing JSON and TOML configurations without destroying existing user settings, tokens, or custom paths.
  - Implements automatic timestamped backup creation (.bak_<timestamp>).
- **High-Performance SHA-256 Hash Skill Synchronizer (scripts/sync-skills.ps1)**:
  - Upgraded from simple robocopy timestamps to cryptographic SHA-256 hash comparison with CRLF/LF line-ending normalization.
  - Synchronizes across 5 active agent targets: ~/.agents/skills, ~/.codex/skills, ~/.gemini/config/skills, ~/.gemini/skills, and ~/.claude/skills.

### Fixed
- **Codex TOML Schema Deserialization Crash**:
  - Identified and fixed critical bug in ~/.codex/config.toml where [mcp_servers.figma] included rgs = [], triggering ailed to load workspace requirements: invalid configuration at config.toml:205:1. Streamable HTTP MCP servers in Codex cannot have arguments.
  - Added auto-sanitization to merge-configs.py to permanently prevent this crash.

## [1.5.0] - 2026-10-29

### Added
- **1 New Unified Skill** (total skills increased from 195 to 196):
  - `play-console`: Universal Google Play Developer Console management skill covering app tracks (internal, alpha, beta, production), releases, staged rollouts, release notes, reviews, store listings, and Android Vitals (crash rate, ANRs).
- **1 New Active MCP Server** (total active MCP servers increased from 10 to 11):
  - `play-console`: Official `@orellbuehler/play-console-mcp@0.3.1` server registered across Google Antigravity, Anthropic Claude Desktop, and OpenAI ChatGPT Codex.
- **Dynamic Service Account Key Path Detection**:
  - `scripts/install-all.ps1` dynamically detects Google Service Account credentials (`GOOGLE_SERVICE_ACCOUNT_KEY_PATH` or default `~/.gemini/play-console-key.json`).

## [1.4.0] - 2026-10-23

### Added
- **2 New Unified Skills** (total skills increased from 193 to 195):
  - `deck-builder`: Universal presentation engineering framework supporting Talk Mode (narrative, vector illustrations, exact photo cropping via Sharp) and Analytical Mode (assertion takeaways, method steps, zebra-striped data tables, zero manual number binding) using PptxGenJS and Sharp.
  - `reverse-engineer-anything` (REA): Universal reverse engineering suite by `morluto` for analyzing native binaries, managed artifacts (PE/CLI), Electron/JS web bundles, APKs, and firmware with 207 MCP tools.
- **Node.js Global Dependencies**: Provisioned `pptxgenjs`, `sharp`, `react`, `react-dom`, and `react-icons` with permanent `%NODE_PATH%` configuration.
- **Multi-Agent Hub Distribution**: Synchronized across 64 AI agent hubs on workstation.

### Changed
- Rebuilt `agent-setup-bundle.zip` to include all 195 unified skills.
- Updated `README.md`, `AGENTS.md`, `SOURCES.md`, `scripts/install-all.ps1`, `DECISION_LOG.md`, and `ACTIVITY_LOG.md`.

## [1.3.1] - 2026-10-21

### Added
- **Attribution & Transparency**: Added `SOURCES.md` comprehensively detailing upstream authors, repositories, and licenses across all 193 skills and 10 MCP servers.
- **Repository License**: Added `LICENSE` (MIT) with explicit third-party open-source disclaimer for compilation copyright.
- **`readme-generator` Skill**: Professional README auditing and creation tool (total skills increased from 192 to 193).

### Changed
- **README Overhaul**: Enhanced `README.md` with shields.io badges, personal workstation usage disclaimer, and direct links to `SOURCES.md` and `LICENSE`.
- Rebuilt `agent-setup-bundle.zip` (20.35 MB).

## [1.3.0] - 2026-10-21

### Added
- **9 New Unified Skills** (total skills increased from 183 to 192):
  - `skill-router`: Universal Agent Orchestrator & Capability Router for intelligent skill and MCP tool dispatching.
  - `bahasa-inti`: Official Indonesian language standards adhering to EYD Edisi V and KBBI VI with strict anti-slop rules.
  - `bahasa-peneliti`: Academic, thesis (skripsi), and research paper writing standards with zero-tolerance for hallucinated citations.
  - `playwright`: End-to-end browser automation, visual assertions, and resilient DOM testing.
  - `threejs-fiber`: 3D WebGL development using Three.js and React Three Fiber (R3F).
  - `shadcn-ui`: Modern component architecture using Radix UI primitives and Tailwind CSS.
  - `tailwind-v4`: Modern CSS-first `@theme` architecture for Tailwind CSS v4.
  - `typst`: Modern scientific typesetting and thesis document preparation (faster alternative to LaTeX).
  - `remotion`: Programmatic video creation in React and TypeScript.
- **4 New MCP Servers** (total MCP servers increased from 6 to 10):
  - `playwright`: Live browser automation and visual screenshot verification.
  - `chrome-devtools`: Direct Chromium debugging with dynamic Microsoft Edge / Google Chrome detection.
  - `github`: Full GitHub repository, PR, issue, and CI/CD operations via active GitHub CLI credentials.
  - `context7`: Real-time version-accurate library documentation injection.
- **Enhanced Installer**:
  - `scripts/install-all.ps1` dynamically detects installed Chromium browser (Edge or Chrome) and extracts local GitHub CLI tokens.
  - Rebuilt `agent-setup-bundle.zip` (20.3 MB).

## [1.2.0] - 2026-10-21

### Added
- **9 New Unified Skills** (total skills increased from 174 to 183):
  - `better-icons`, `hallmark`, `humanizer`, `impeccable`, `lottie-maker`, `motion-design`, `stop-slop`, `taste-skill`, `framer-motion`.
- **`better-icons` MCP Server**:
  - Registered across Antigravity, Claude Code, Claude Desktop, and Codex runtimes.
- **Activity & Decision Logs**:
  - Initialized `logs/ACTIVITY_LOG.md`, `logs/DECISION_LOG.md`, and `logs/CHANGELOG.md`.

## [1.1.0] - 2026-10-20
### Added
- Initial two-way sync across local machine and remote repository (174 unified skills, 5 MCP servers).
