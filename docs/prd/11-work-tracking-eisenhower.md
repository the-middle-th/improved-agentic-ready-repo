# 11 — Work Tracking with Eisenhower Matrix & Percentage Progress

> Version: 0.1.0
> Date: 2026-12-03
> Status: **ACCEPTED** — Improvement for AMI / Grok Bots visibility
> Knowledge Base: `kb/`

## Context

Existing template has strong document funnel and CI gates, but lacks explicit prioritization and progress visibility for multi-agent / multi-department work (e.g. AMI Holding, Managing Director Bot, PMO).

## Success Criteria

1. Every tracked work item has a clear percentage based on fixed criteria (not free-form).
2. Every stalled item has an explicit blocker reason ("waiting for X from Y").
3. Daily status can be generated automatically (e.g. 09:00 Asia/Bangkok).
4. Eisenhower Matrix is available as a prioritization view.

### Percentage Criteria (fixed)

| % | Stage | Evidence required |
|---|-------|-------------------|
| 10 | PRD / Plan | PRD or issue with SC exists |
| 30 | Draft | First implementation or doc draft |
| 50 | Review accepted | Peer / IA / owner review recorded |
| 70 | QA / Legal / Test | Tests green or legal clearance |
| 90 | Owner approval | Explicit approval recorded |
| 100 | Released | Merged / deployed / in maintenance |

No percentage may be increased without the corresponding evidence.

### Eisenhower Matrix

Work items are classified into:

1. **Do First** (Urgent + Important) — blockers of other work, overdue critical path
2. **Schedule** (Important, not Urgent) — strategic, planned work
3. **Delegate** (Urgent, not Important) — can be handled by specialists / bots
4. **Eliminate / Defer** (Neither) — low value, park or drop

## Verification

- Daily summary routine lists open items by matrix quadrant + percentage + blocker.
- Office board (or equivalent) shows the matrix and percentages.
- No "waiting for Friday" style reasons allowed.

## Implementation Notes

- Add to AGENTS.md Standing Orders a reference to this PRD.
- Managing Director Bot (or PMO) generates the daily matrix + percentage summary.
- Blocker reasons must name the person or system being waited on.
