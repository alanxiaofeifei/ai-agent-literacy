# ai-agent-literacy handoff


## Migration handoff — 2026-10-06

Candidate branch: `migration/wsl-20261006`. Protected base HEAD: `2e3469c0f1099b86b992ed57059ef7efed38c9ae`. Documentation changes are uncommitted; parent will supply the final remote SHA. This is a migration candidate, not a published release.

Bilingual offline AI/agent literacy course; public educational content only.

First three steps:
1. Read AGENTS.md and this handoff after checking out the exact branch/SHA in the parent migration index.
2. Inspect the target runtime and lockfiles; use the documented install command only in the new isolated environment. Restore authorized private data separately and reauthorize without copying credentials.
3. Run the minimum safe checks from AGENTS.md with synthetic data before development. Existing historical PASS statements are not this migration's results.

Data/known blockers: No private Profile or learner data. External links are user initiated. Pages action runs on main; migration branch only after parent confirms deployment settings.
Profile location: `none`. Source-only/structural checks are recorded in the parent reports; install/runtime/build/remote clean clone NOT_RUN in this author stage. DATA_TRANSFER_PENDING / TARGET_NOT_TESTED. Original source workspace remains the preserved scene.

Future Cloud Run work: identify an approved HTTP entry, durable SQLite/object storage strategy and target authentication. Desktop/static-only projects need separate hosting decisions. Cron, webhook, messages and scheduled publishing remain disabled; no cloud deployment was done.
