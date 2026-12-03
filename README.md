# Improved Agentic Ready Repo

Forked and improved from [bachkukkik/template-agentic-ready-repo](https://github.com/bachkukkik/template-agentic-ready-repo) for better multi-agent work visibility (AMI / Grok Bots).

## Key Improvements

- **Eisenhower Matrix** for prioritization of pending work
- **Fixed percentage progress criteria** (10/30/50/70/90/100) with required evidence
- Explicit blocker reasons ("waiting for X from Y")
- Daily status routine support (09:00 Asia/Bangkok style)
- Office-board style visibility

See full rules in [docs/prd/11-work-tracking-eisenhower.md](docs/prd/11-work-tracking-eisenhower.md)

## Original Features (preserved)

- Document Funnel (scratchpads → kb/raw → kb → PRD → gaps → empirical docs → issues)
- AGENTS.md as single source of agent instructions (symlinks for other harnesses)
- llm-wiki knowledge base
- Multi-tier tests + CI gates (unit/integration/e2e/secret-scan/doctrine)
- Skills ecosystem (root-cause, llm-wiki, karpathy, etc.)

## Quick Start

```bash
git clone https://github.com/the-middle-th/improved-agentic-ready-repo.git
cd improved-agentic-ready-repo
# Continue with original quick start from upstream
```

Full original documentation remains applicable. The new tracking PRD is additive.
