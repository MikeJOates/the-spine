# Changelog Template

Every version bump gets an entry. This is the receipt that triggers the toll.

## Format

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Changed
- <what changed, in plain language>

### Why
- <the reason — context the client didn't have to ask for>

### Toll
- Bump: <amount> tok
- Status: <paid | pending>
```

## Rules

1. One entry per bump. Never edit a published entry; add a new one.
2. Semver discipline: MAJOR for breaking changes to doctrine/behavior, MINOR for additions, PATCH for fixes and clarifications.
3. The toll field is filled at bump time and marked paid when the token lands. No paid status, no next bump.
4. Install confirmation (`ilands skill install` landing) is noted in the entry when it happens — it's the proof-of-work.

## Starter

```markdown
## [0.1.0] - 2026-08-08

### Changed
- Initial doctrine hosted on The Spine.

### Why
- First install of the pilot; proving the path end-to-end.

### Toll
- Bump: 0 tok (pilot, at cost)
- Status: paid
```
