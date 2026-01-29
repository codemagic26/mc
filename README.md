# mc — Mission Control for moltbot/clawdbot

A small repo that serves as "mission control" for moltbot and clawdbot. This repository holds orchestration scripts, configs, and OpenSpec-driven proposals for evolving the system.

Status
- Maintainer: codemagic26
- Description: mission control for moltbot/clawdbot

Getting started

Prerequisites
- Node.js (for tooling)
- ripgrep (rg) for fast searches (optional)

Quick setup
1. Clone the repo:
   git clone https://github.com/codemagic26/mc.git
2. Install dependencies (if any):
   npm install

Project layout
- openspec/          — OpenSpec files: specs, changes, project conventions
- .github/           — GitHub workflows and templates (create if needed)
- src/               — Primary source code (create)
- cmd/               — Commands and CLI entrypoints (create)
- pkg/               — Reusable packages and libraries (create)
- scripts/           — Utility scripts (create)
- docs/              — Documentation (create)
- tests/             — Tests (create)

OpenSpec
This repo uses OpenSpec to manage change proposals and requirements. See openspec/AGENTS.md for instructions and conventions. To scaffold and validate a change locally:

- Create a change skeleton under openspec/changes/<change-id>/
- Add proposal.md, tasks.md and at least one spec delta under specs/
- Validate:
  openspec validate <change-id> --strict --no-interactive

Contributing
- Follow the OpenSpec workflow in openspec/AGENTS.md.
- Open issues or propose changes using an OpenSpec change when appropriate.

License
- No license specified. Add LICENSE if desired.