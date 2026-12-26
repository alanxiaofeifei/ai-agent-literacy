# Quarterly Update Runbook / 季度更新执行手册

This repository is reviewed every quarter. The live Hermes scheduled job prepares each update as a draft pull request, and Alan reviews and merges it; this document keeps the process auditable for contributors.

本仓库每季度复核一次。Alan 的 Hermes 定时任务负责准备更新并创建草稿 PR，由 Alan 审阅并合并；本文档记录公开、可审计的更新流程。

## Schedule / 时间

- January 1, April 1, July 1, October 1
- 09:00 Asia/Shanghai when the scheduler host uses Asia/Shanghai

## Required update lanes / 必查范围

1. New or materially changed generative-AI and Agent terminology.
2. Major interaction paradigms and engineering practices, not every model release.
3. Hermes Agent and OpenClaw official capability/security documentation.
4. Chinese Coding/Token Plan prices, quotas, time windows, and API boundaries.
5. Major global/Chinese models, chat products, coding agents, personal agents, and frameworks.
6. Official learning courses and verified YouTube/Bilibili extension resources.
7. Broken, redirected, removed, or duplicated links.

## Source and deduplication rules / 来源与去重

- Prefer specifications and first-party vendor pages.
- Search snippets are discovery leads, not evidence.
- Normalize canonical URLs and concept/product IDs before adding anything.
- Update an existing entry when the concept already exists; do not add aliases as separate concepts.
- Add a timeline node only when it changes the user interaction or engineering paradigm.
- Prices, quotas, availability, and permission behavior need a new verification date.
- Keep Chinese and English facts synchronized.

## Release gates / 发布门

```bash
python3 scripts/build_data.py
python3 scripts/build_course.py --output index.html
python3 scripts/build_data_en.py
python3 scripts/build_course_en.py
python3 scripts/validate_public_site.py
python3 scripts/quarterly_update_check.py --expected-date YYYY-MM-DD
```

Then run JavaScript syntax checks, Chromium interactions in both languages, responsive screenshots, URL checks, and a sensitive-pattern scan. Only when all gates pass, commit to a new `docs/quarterly-update-YYYY-MM-DD` branch, push that branch, and open a draft pull request. The scheduled job never pushes to `main` or merges.

随后还要执行中英文 JavaScript 语法检查、Chromium 交互、响应式截图、URL 检查和敏感信息扫描。全部通过后，才提交到新分支 `docs/quarterly-update-YYYY-MM-DD`、推送该分支并创建草稿 PR。定时任务不推送 `main`，也不合并。

## Review and publish / 审阅与发布

1. Alan checks the changed facts against their linked sources, in both languages. / Alan 对照来源链接核对中英文改动。
2. Alan marks the pull request ready and merges it. The push to `main` triggers the Pages deployment. / Alan 将 PR 标记为可合并并合并，`main` 更新后自动触发 Pages 部署。
3. After deployment, verify the Pages workflow and both public language URLs. / 部署后检查 Pages 工作流和中英文网址。

## Scheduled job copy / 定时任务中的提示词

The scheduler runs outside this repository. If the job stores its own copy of the prompt, merging a change to `QUARTERLY_UPDATE_AGENT_PROMPT.md` does not update it; replace the stored copy before resuming the job.

调度器在仓库之外运行。如果任务里保存的是提示词副本，合并 `QUARTERLY_UPDATE_AGENT_PROMPT.md` 的改动不会自动同步；恢复任务前需替换副本。
