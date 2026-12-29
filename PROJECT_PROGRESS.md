# Project progress: SAM_Revit_UI (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show 77bb0fd674d996c0694f5564a3e7949bdca65ef4:PROJECT_PROGRESS.md`.

## Closeout: SAM_Revit_UI#31 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Revit_UI#31](https://github.com/SAM-BIM/SAM_Revit_UI/pull/31) merged into `sow/2027-Q1` at `70ad21baceee1e7502bac8ca15014e13815a9219` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 1 deferred internal files removed (lists in the PR).
- **Validation:** PR checks passed; post-merge runs: [Build (Windows) - SAM_Revit_UI (2025/2026/2027) success](https://github.com/SAM-BIM/SAM_Revit_UI/actions/runs/52581447683).
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `77bb0fd674d996c0694f5564a3e7949bdca65ef4`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `331ea6697e82815ca7ec58865468c891564e6250` after [SAM-BIM/SAM_Revit_UI#30](https://github.com/SAM-BIM/SAM_Revit_UI/pull/30) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- `OpenViewers` still opens an external viewer page on a HoareLea-hosted GitHub Pages site. Owner decides: enable Pages on SAM-BIM/sam-viewer, then repoint. Do not change until the owner decides.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
