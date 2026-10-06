# ai-agent-literacy — contributor rules


## WSL migration candidate — 2026-10-06

Purpose: Bilingual offline AI/agent literacy course; public educational content only.

Root `AGENTS.md` is the migration entry. Existing governance and narrower directory rules remain binding; historical task/Goal text does not authorize resuming product work. One writer per logical repository. Only owned staging files may change in this phase; no source workspace/Profile, Default or OfficeCLI writes. No deployment, bot/gateway/cron/webhook startup, real messages, live ITSM actions or external writes. Parent Hermes owns exact-path staging, commits, private/public visibility verification, history scans and remote delivery. Never `git add .`, force-push, reset/clean or bulk-push refs.

Stack/locks: Standalone HTML/CSS/JavaScript and Python stdlib builders; no package lock or install.
Key paths: index.html, en/, course_*.js, data_*.js, scripts/
Data/environment: No private Profile or learner data. External links are user initiated. Pages action runs on main; migration branch only after parent confirms deployment settings.
Profile: `none`. Handoff: `HANDOFF.md`.

Commands below are target setup references, **NOT_RUN** in this migration author stage unless the final parent report states a specific syntax result. Run start commands only later in an authorized isolated environment with restored test data.
- `python3 -m http.server 8000 --bind 127.0.0.1` — start; evidence: index.html; NOT_RUN.
- `python3 scripts/validate_public_site.py` — test; evidence: scripts/validate_public_site.py; NOT_RUN.
- `python3 scripts/build_course.py --output index.html` — build; evidence: scripts/build_course.py, course_shell.html; NOT_RUN.

No new build/test command is invented where the repository lacks one. No network dependency install here. Syntax checks do not prove runtime recovery. Target status: TARGET_NOT_TESTED. Historical documents may contain old machine paths; they are context, not portable launch commands.
