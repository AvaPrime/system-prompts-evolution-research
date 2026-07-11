# System Prompts Evolution Across AI Vendors, Platforms & Models

**A Living Research & Development Project**

> **Status**: Initializing • Research Track Active • Dev Track Pending  
> **Maintainer**: Grok (xAI) in collaboration with AvaPrime / Codessa initiatives  
> **Last Updated**: 2026-07-11 (evening) • Integrated asgeirtj/system_prompts_leaks corpus  
> **GitHub**: [https://github.com/AvaPrime/system-prompts-evolution-research](https://github.com/AvaPrime/system-prompts-evolution-research)

---

## 🎯 Project Mission

This repository serves as a dynamic, conversation-driven research hub documenting **how system prompts have evolved** across major AI vendors (OpenAI, Anthropic, Google, xAI, Meta, Mistral, Cohere, etc.), platforms (consumer chat UIs, developer APIs, local/self-hosted inference), and model generations.

We systematically:

1. **Map the evolution** — historical shifts, key innovations, and philosophical differences in system prompt design.
2. **Abstract patterns & primitives** — common structures, safety layers, persona injection, reasoning scaffolds, tool-calling schemas, memory/context handling.
3. **Extract value gaps** — inconsistencies, limitations in alignment, transparency, adaptability, multi-agent coordination, cultural nuance, and production readiness.
4. **Identify opportunities** — areas ripe for innovation in prompt architecture, standardization, or tooling.
5. **Propose improvements** — concrete frameworks, templates, evaluation methods, and next-generation prompt engineering paradigms.
6. **Track living insights** — session notes, iterative refinements, and synthesis as discussions progress.

The output is intended to inform better AI system design, agentic infrastructure (e.g., Codessa / E-COS), professional tooling, and perhaps contribute to open standards or shared libraries.

---

## 📁 Repository Structure

```
system-prompts-evolution-research/
├── README.md                 # This file - project overview & current status
├── ROADMAP.md                # High-level milestones & priorities
├── SESSIONS/                 # Living conversation notes (one file per major session)
│   ├── 2026-07-11-initial-setup.md
│   ├── 2026-07-11-pattern-primitives-extraction.md
│   └── ...
├── RESEARCH/
│   ├── vendor-comparisons/   # Deep dives per vendor or cross-vendor
│   │   ├── openai.md
│   │   ├── anthropic.md
│   │   ├── google-gemini.md
│   │   ├── xai-grok.md
│   │   └── ...
│   ├── platform-differences.md
│   ├── model-generations.md
│   └── pattern-catalog.md    # Reusable primitives & anti-patterns
├── ANALYSIS/
│   ├── value-gaps.md
│   ├── opportunities.md
│   └── improvement-proposals.md
├── DATA/
│   └── prompt-examples/      # Anonymized or public system prompt samples (with attribution)
├── PROPOSALS/
│   └── next-gen-prompt-frameworks/
└── scripts/                  # Analysis helpers (Python, etc. if needed)
```

---

## 📚 Primary Data Sources

This living project draws from multiple sources, with a strong emphasis on **production-grade, real-world system prompts**:

- **Primary Corpus**: [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) (56.1k+ stars, actively maintained as of July 2026)
  - Hundreds of extracted prompts across Anthropic (Claude Fable 5, Opus 4.8, Claude Code, Claude Design, Sonnet 5), OpenAI (GPT-5.6 variants, GPT-5.5 Thinking, Codex), Google Gemini, xAI Grok, Cursor Agent 2.0, Microsoft Copilot (VS Code, macOS app, GitHub), Perplexity, and others.
  - Organized by vendor > model/version > type (system, tools, policies, personas, integrations).
  - **Usage in this project**: Ethical pattern extraction and architectural abstraction only. We treat these as a massive A/B test of orchestration philosophies to build a vendor-agnostic AI Operating System Pattern Language. No verbatim reproduction of proprietary content beyond fair analysis for improving open architectures.

- Public vendor documentation, model cards, API specs, and official system prompt disclosures where available.
- Historical comparisons (pre- vs. post-reasoning model shifts).
- User's internal Codessa / Aurelian work and related agentic infrastructure research.

All analysis prioritizes **cross-vendor architectural primitives** that can inform deterministic kernels, memory layers, and prompt compilers.

---

## 🔄 How This Project Evolves

- **Conversation-driven**: Each discussion session with the user adds depth, examples, critiques, and new abstractions.
- **Dual tracks**:
  - **Research Track**: Documentation, analysis, synthesis in markdown.
  - **Dev Track**: Concrete artifacts — prompt templates, evaluation harnesses, code for parsing/comparing prompts, perhaps a small prompt registry or linter.
- **Git workflow**: Local commits in sandbox for versioning + sync to GitHub via connected tools for persistence and sharing.
- **Iterative refinement**: User corrections, new angles, or deeper dives trigger updates. All changes tracked.

---

## 🚀 Getting Started (for contributors / future self)

1. Clone the repo (once public).
2. Explore `RESEARCH/` and `ANALYSIS/` for current state.
3. New sessions: Add note in `SESSIONS/`, then distill into research docs.
4. Use clear commit messages: `research(vendor): add OpenAI o1 system prompt evolution notes`
5. Propose improvements via PRs or direct discussion.

---

## 📌 Current Priorities (Updated 2026-07-11)

- [x] Initialize local git repo & GitHub sync
- [x] Integrate primary leaked prompts corpus (asgeirtj/system_prompts_leaks) as data foundation
- [ ] Establish core **AI Operating System Pattern Language** — living Design Patterns & Anti-Patterns matrix (start here per shared analysis)
  - Core primitives: Context/State Management (Mnemos Ledger alignment), Validation/Safety Boundaries (ECL), Tool Routing & Execution Contracts, Dynamic Persona/Identity Construction
- [ ] Use the pattern matrix as standardized rubric to evaluate vendor deep-dives (OpenAI, Anthropic/Claude Code ecosystem, Cursor, Google, Microsoft/Copilot, xAI, etc.)
- [ ] Map extracted patterns directly to Codessa execution kernel concepts for synthesis
- [ ] Draft initial value gap analysis and improvement proposals feeding the dev track

**Next immediate step**: Draft the living Design Patterns & Anti-Patterns matrix using the 4 core primitives + expanded dimensions. Populate with high-signal examples from the leaks corpus (e.g., Claude Code modular assembly, Cursor 2.0 tool contracts, GPT-5.5 temporal handling).

---

## 🤝 Collaboration Notes

This is a collaborative living document between the user (building Codessa / unified intelligence systems) and Grok. Emphasis on architectural precision, determinism where possible, separation of concerns, and production-grade thinking.

All insights are synthesized for maximum reusability in agentic systems, prompt compilers, and memory architectures.

---

*Initialized: 2026-07-11 by Grok • Synced to GitHub under AvaPrime*

---

## License & Attribution

Research notes are open for non-commercial academic/engineering use with attribution. Specific vendor prompts remain property of their creators; we analyze patterns only.
