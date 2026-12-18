# NM-7 · the profile workflow stops drawing the live widgets

status: proposed
cap: 20 min
sources: the requester's message in the session (text, no Jira card); checked on 2026-12-18: README.md has 0 references to assets/live and every live widget points to https://lab.nawi.dev/api/profile/*.svg (NahuelMosse/profile-widgets)
not_read: none

## Specs

- S1 · "sacá el paso que dibuja los widgets en assets/live"
- NM-7-ASM-01 · the auto-commit `file_pattern` drops `assets/live` too, since nothing writes there any more · S1
- NM-7-ASM-02 · `scripts/live.mjs` and the committed `assets/live/` files stay; deleting them is left to the person as an open point in the PR · S1
- NM-7-ASM-03 · the header comment of `profile.yml` describes what the workflow does now: re-syncs the README text and fails on any Spanish · S1

## Tasks

- T1 · S1,NM-7-ASM-01,NM-7-ASM-03 · .github/workflows/profile.yml · tests: none (workflow config; checked by the gate below)
  new: no step or pattern of the workflow is reusable; the edit removes the "Live widgets" step, `assets/live` from `file_pattern` and updates the header comment

## Gate

```
lint: node scripts/check_english.mjs
```

## Log

- L1 · sacá el paso que dibuja los widgets en assets/live
