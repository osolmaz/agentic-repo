# The Agentic Repo

Also referred to as **Agentic Repo**.

Opinionated, tool-agnostic conventions for maintaining Git repositories (and monorepos) that are worked on by humans and coding agents.

## What this is

This repository is a catalog of practical patterns that make agent-assisted work more repeatable and auditable:

- Repo-level guidance files (for example `AGENTS.md`)
- Modular “skill” bundles (for example `skills/**/SKILL.md`)
- Documentation that agents can follow (`docs/`)
- Lightweight tooling to build “agent-ready” context packages (repo digests, repo maps, etc.)

The goal is not to standardize one vendor’s configuration format. The goal is to document conventions that can travel with your codebase and remain useful across tools.

## Principles

- Prefer text-first, version-controlled artifacts over opaque UI configuration
- Keep conventions small, composable, and easy to adopt incrementally
- Optimize for reviewability (clear diffs, clear ownership, clear boundaries)
- Assume untrusted inputs; document safe defaults and guardrails

## What this is not

- A framework for building agents
- A replacement for code review, tests, or security practices
- A collection of vendor-specific rule files (those can be documented, but the primary outputs here aim to be portable)

## How to use this repo

- Treat it like a reference library: pick conventions that fit your team and copy the templates into your repo.
- Adopt incrementally. A good “minimum viable” starting point is:
  1. `AGENTS.md` (repo operating rules for agents)
  2. `skills/` (reusable procedures loaded on demand)
  3. `docs/` (the canonical place for docs in this repo)

## Convention index (high level)

- **Always-on repository guidance**
  - `AGENTS.md` at repo root (and optional per-directory overrides)
  - Clear build/test commands, boundaries, and review expectations
- **On-demand procedures (“skills”)**
  - `skills/<skill-name>/SKILL.md` plus optional supporting files and scripts
  - Metadata for discovery; detailed steps only when needed
- **Context packaging**
  - Generated repo digests/maps for fast orientation on large codebases
  - Ignore rules to avoid accidentally packaging secrets or irrelevant content
- **Governance**
  - PR templates and contribution rules optimized for agent-assisted changes

## Website (planned)

This repo is intended to be publishable as a documentation website (for example via GitHub Pages). The site will mirror the convention catalog and templates, with references to real-world examples.

## Contributing

Contributions are welcome. The most useful additions are:

- A clearly named convention with a concrete problem statement
- A template or minimal example that can be copied into another repo
- Compatibility notes (what tools already support it, and how to bridge if they do not)
- Safety notes (how to avoid secrets leakage, destructive actions, and unclear accountability)

## License

No license file is present yet. If you plan to reuse this content broadly, add a license first.
