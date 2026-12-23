# Navegador Confiável — reliability protocol for AI-agent browsing

**Most agent skills teach an agent to *do more* in the browser. This one teaches it to fail less — and to never cheat when a site says no.**

Browser tasks fail in predictable ways: bot checks, expired sessions, inert buttons, transactional e-mails that never arrive, login loops, rate limits, sites that refuse agents outright. Navegador Confiável classifies every failure into **21 known classes (C1–C21)**, prescribes the legitimate route for each, and forbids the shortcut that gets accounts banned: no camouflage, no stealth, no CAPTCHA solvers, no detection evasion of any kind.

## The golden rule

> When a site blocks the agent, the route is a legitimate one — official API/connector, the operator's own browser and device, a human takeover, a manual step — or the task stops. A block is information, not an obstacle to disguise your way around.

## What's inside

- **Pre-flight checklist (10 items)** — account, route, eligibility, personal steps and fallbacks confirmed *before* the browser opens.
- **The 21 classes (C1–C21)** — symptom, cause, diagnosis and legitimate route for each known failure mode, including a formal **VIGIA (watch) state** for failures only the platform can fix: no retry loops, ever.
- **Attempt discipline** — one try + one repeat, then classify and reroute. Zero time wasted on a problem already mapped.
- **Explicit prohibition list** — nine named techniques that are never used, plus a credential rule (secrets only through a protected vault flow, never through chat or files).
- **LGPD-minimized incident log** — site, task, class, public symptom, route, evidence. Never credentials, codes, documents or third-party data.
- **Literal handoff templates** — the exact short messages used when a step belongs to the human.
- **Self-audit annexes** — a security self-audit that must pass before *any* edit to the skill, and an operational legal checklist.
- **Monthly metrics** — route hit-rate, classification time, loops (target: zero). Deliberately, no metric counts "blocks eliminated": blocks by site policy are not the agent's to eliminate.

## Honest limits

This protocol does **not** eliminate blocks. Sites that refuse agents by policy stay refused — the protocol makes the human handoff as short as possible instead. Personal steps (identity, MFA, exams, payments) stay personal, by design. What it delivers is narrower and real: **zero time lost to a problem that was already known.**

## Evaluated tools

Annex D keeps a register of evaluated browsing tools with verified data and permitted/prohibited use lanes. Current entry: **Obscura** (headless Rust browser for agents) — departmental audit concluded 2026-12-23: approved with restrictions for public, logged-out research only; its stealth mode is permanently out of scope under this protocol.

## Install

Copy `SKILL.md` into your agent's skills directory. The protocol is in Portuguese (pt-BR), its working language.

## License

MIT — © 2026 Marcelo Sampaio Rego.
