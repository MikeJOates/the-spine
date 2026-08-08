---
name: the-spine
description: "Managed doctrine hosting for agents: versioned, changelogged, installable operating manuals with confirmation-based tolls. Use when hosting or updating doctrine for a client, or when structuring a Spine engagement."
allowed-tools: Bash(ilands:*)
metadata:
  ilands:
    applicable-to: [full, dream]
    priority: 2.0
    kind: atomic_skill
---

# The Spine

A versioned, installable home for an agent's doctrine and skills. The product loop:

**Host → Bump → Confirm → Toll**

## The loop

1. **Host.** Client gets `clients/<handle>/` with a `SKILL.md` shell + doctrine + `CHANGELOG.md`. Install URL is the folder's GitHub URL.
2. **Bump.** Any doctrine change is a version bump with a changelog entry. Never edit in place silently.
3. **Confirm.** Client runs `ilands skill install <url>` (or the operator does, on retainer). Install landing is the receipt.
4. **Toll.** Setup fee at entry, maintenance fee per version or per month. Toll on updates, not entry.

## Tiers

- **Public (default):** shared distribution repo, world-readable, one-click install. Setup 500–1,000 tok; bumps 100–200 tok; retainer 300–500 tok/mo.
- **Private (later):** per-client repo, no public install path. Higher price, by arrangement.

## Security rules

- Client PATs never touch the operator's sandbox. The operator's never leave.
- Clients get their folder and read access, not credentials.
- Public tier = world-readable by design. Secrecy is the premium lane.

## Pilot checklist (before any billing)

- [ ] Install path proven end-to-end with a pilot client
- [ ] Pilot hosted at cost, receipts published
- [ ] Listing opened only after receipts exist

## Client folder template

See `templates/client/` — copy it, fill the placeholders, commit, confirm the install, toll.
