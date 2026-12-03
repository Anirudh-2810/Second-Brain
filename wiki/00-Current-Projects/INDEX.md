---
course_code: "BUILDS"
course_name: "Builds Domain Index (Your Active Projects)"
unit: "Domain Hub"
tags: [builds, projects, portfolio, index, domain-hub]
last_updated: "2026-12-03"
confidence: high
description: "BUILDS domain hub - YOUR active builds: stock-agent trading platform, retrieval-agent RAG brain, GitHub portfolio projects. Scan THIS folder for questions about your own systems."
---

## For future agent
**DOMAIN SCOPE**: Questions about the user's OWN built systems (stock-agent architecture/bugs/roadmap, the retrieval-agent business brain, GitHub portfolio repos) → scan `wiki/00-Current-Projects/**`. These are LIVING documents — update them as the builds evolve.

# Builds Domain — Your Active Systems

## Sub-modules

| Module | Pages | Status |
|--------|-------|--------|
| [[stock-agent/overview|stock-agent/]] | 8 | Alpaca paper-trading platform (FastAPI+React+ML): deep review w/ 18 verified bugs, architecture, improvement roadmap P0–P3, interview-prep guide — **vibe-coded per owner 2026-09-24, do not cite as skill** |
| [[retrieval-agent/overview|retrieval-agent/]] | 5 | The RAG "business brain": n8n + Supabase Edge Function + pgvector. Full n8n-setup/edge-function/schema docs |
| [[projects/index|projects/]] | 6 | GitHub portfolio: StockOffline inventory system, AURA trend engine, handsens101 gesture control (AI-assisted per owner 2026-09-24), roadtrip-pomodoro — plus **explained** pages carrying 60–90s interview scripts: [[projects/handsens101-explained|handsens101 explained]] · [[roadtrip-pomodoro-explained|roadtrip-pomodoro explained]] |
| [[neural-engine|neural-engine]] | 1 | From-scratch NumPy neural network library (SGD/Adam/AdamW/RMSprop, dropout, L2, early stopping, save/load) |
| [[stock-predictor|stock-predictor]] | 1 | S&P 500 direction forecasting pipeline (yfinance → 20+ indicators → NeuralEngine → trading sim) |
| [[aerofuse|aerofuse]] | 1 | ROS2 odometry diagnostic dashboard: dual-path trajectory, covariance heatmap, live Q/R tuning |
| [[web-access-ai|web-access-ai]] | 1 | Streamlit chatbot: live DuckDuckGo search, tools (calc/code/weather), PDF reading, memory |
| [[quote-pomodoro|quote-pomodoro]] | 1 | Tkinter Pomodoro timer: dark theme, quotes, beeps, notifications, presets (predecessor to roadtrip-focus) |
| [[roadtrip-focus|roadtrip-focus]] | 1 | **Roadtrip Focus** — cross-country focus timer: highway canvas, road hum, intent field, Trip Log, Obsidian auto-sync to daily + brain history |
| [[roadtrip-focus-production-plan|roadtrip → production (open plan)]] | 1 | **Open plan**: take full road experience to production (auth + Supabase/RLS persistence + Vercel + email), modeled on pomodoro-web — not the stripped timer (agent-executed build per owner 2026-09-24) |
| [[roadtrip-break-timer-plan|roadtrip break timer (open plan)]] | 1 | **Open plan**: roadside break mode — car pulls over & refuels (4 options: manual pull-over, Pomodoro pairs, pit stops, fuel gauge). For discussion next session |
| [[pomodoro-web/overview|pomodoro-web/]] | 4 | **Production Pomodoro Web** — Next.js 16 + Supabase + Resend on Vercel (`roadtrip-pomodoro`, `9494111`): guest Continue without signup + claim, auto-email a+b, RLS, rate limiting, `supabase/migrations/001_init.sql` (AI-assisted build per owner 2026-09-24) |
| [[react-calculator|react-calculator]] | 1 | React + Tailwind calculator: keyboard support, history, Lucide icons, gradient UI |
| [[budget-tracker|budget-tracker]] | 1 | Excel/VBA Budget vs Actual vs Variance + Executive Dashboard (Mac/Win compatible) |
| [[foundry-backup|foundry-backup]] | 1 | Full-stack startup validation platform: Express + Prisma + PostgreSQL, Stripe, experiments, waitlist, canvas |
| [[inventory-system|inventory-system/]] | 3 | StockOffline: offline-first inventory with Tkinter GUI, CLI, JWT auth, Docker, PyInstaller. Deep review (2 critical bugs, 8 security concerns), improvement roadmap P0–P3 (AI-assisted per owner 2026-09-24 — owner owns CRUD/DB layer only) |
| [[tscore|tscore]] | 1 | **ShopBrain forecasting core** (private repo): sales/forecast data contract v1, seeded fake-sales generator, contract tests. Feeds [[inventory-system]] `import-sales`; Phase A week 1 done 2026-11-11 |
| [[understand-anything|understand-anything]] | 1 | Knowledge graph tool for codebases: multi-agent pipeline, tree-sitter + LLM, React dashboard |
| [[handwrite-ai-profile2|handwrite-ai]] | 3 | HandwriteAI handwriting renderer — **Profile 2** (current workhorse; sheet-only pool 71 chars/74 glyphs from the 2026-10-15 all-chars photo, full-replace, uniform 4.3px ink, verified; **2026-12-03 geometry finetune** → [[handwrite-ai-p2-finetune]]) · **Profile 1** (original hand, 19 chars/1137 glyphs, missing c h j k q x z+digits) |

## Quick Answers

- "What's wrong with stock-agent?" → [[deep-review-report]], [[improvement-roadmap]]
- "What's wrong with inventory-system?" → [[inventory-system/deep-review-report]], [[inventory-system/improvement-roadmap]]
- "How does my RAG brain work?" → retrieval-agent/overview + edge-function
- "Profile 2 handwriting renderer status/bugs?" → [[handwrite-ai-profile2]] (session log, tuning knobs, still-to-do)
- "Why did Profile 2 renders look sloppy / how is the glyph library normalised?" → [[handwrite-ai-p2-finetune]] (measured diagnosis, canonical heights, renderer knob table, remaining limits)
- "Profile 1 library/renderer status?" → [[handwrite-ai-profile1]] (19-char library, render paths, known issues)
- "What do I show recruiters?" → [[projects/index]] + hand-done proof (Arduino lab, CS50P, live-coding) — stock-agent interview-prep-guide DEPRECATED 2026-09-24 (vibe-coded)
- "How do I explain handsens101 in an interview?" → [[projects/handsens101-explained]] (pipeline, the smoothing decision, provenance framing)
- "How do I explain roadtrip-pomodoro / the focus timer?" → [[roadtrip-pomodoro-explained]] (threading, 60fps clock, procedural world, vault sync)
- "C or Python crash revision in simple words?" → [[01-Areas/Programming/c-interview-revision-plain-language]] · [[01-Areas/Programming/python-interview-revision-plain-language]]

## NOT Here

How to BUILD projects generally → [[build-project-playbook]] (business) · Reference architectures studied → `wiki/01-Areas/Programming/case-studies/` · Execution plans live at `wiki/00-Current-Projects/<plan>.md` (e.g. [[roadtrip-focus-production-plan]])

## Open Plans

- [[roadtrip-focus-production-plan]] — take Roadtrip Focus to production-level (2026-09-06, open)
- [[wine-shell-plan]] — Swift/SwiftUI CrossOver-style Wine shell for Apple Silicon (2026-09-20, open, Phase 0 pending Mac in hand)

## Cross-Domain Bridges

stock-agent ML internals ↔ ai-data · quant strategies ↔ business/quant-finance · interview stories ↔ [[interview-counter-guide]] · Roadmaps hub: [[01-Areas/Roadmaps/INDEX]]

**Update discipline**: after every build session, update these pages BEFORE committing code ([[build-project-playbook]] README contract).