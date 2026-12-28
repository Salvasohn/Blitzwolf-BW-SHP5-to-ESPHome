# Agent and repository rules

These rules apply to every contribution to this independent repository. All source, comments, UI labels, documentation, commit messages and PR descriptions are English.

## Start with the smallest required context

1. Read this file, `VERSION`, and the latest PR/head/tag metadata. Read only the files involved; don't reload the entire project or prior chat.
2. Keep README.md and the notes in hardware/ current. Don't add further READMEs.
3. For analysis, favor local scripts, focused search, assertions and small summaries. Never feed raw logs, firmware images or large test logs into a model. Save detailed findings in the technical notes; inspect only failures or selected anchors.
4. Work in cohesive milestones. Reuse earlier results and cache read-only source evidence during a task. Don't create commits or tags for trivial intermediate edits, tool retries, or progress updates.
5. Default to one coordinating agent. When permitted and materially useful, delegate genuinely independent work (e.g. isolated research and build checks) with a short, explicit scope, source paths, acceptance tests and compact result; avoid duplicating context, competing edits, or repetitive investigation. Only use parallel agents for independent tasks. The coordinator integrates, verifies and publishes one milestone commit. No agent may perform device or protected-branch writes without the coordinator and owner authorization.
   Role definitions with model and effort defaults are in [.claude/agents/](.claude/agents/); the coordinator uses a mid-tier model at medium effort and runs at most three subagents at once. Each `CLAUDE.md` only imports the adjacent `AGENTS.md`; keep rules in `AGENTS.md`.
6. Use routine script/validation tools for deterministic work; reserve deep reasoning for unresolved architecture/electrical questions. Short progress and final reports: outcome, evidence/check results, blockers, commit/tag/PR and next step. Do not claim a percentage of model-usage savings.

## Repository layout

- `esphome/`: the device configuration and `secrets.example.yaml`; later `components/`, `tests/` and `tools/` if needed.
- `hardware/`: pinout, electrical evidence and photos.

## Evidence and safety

Separate vendor or community templates, successful build, and physical hardware results. Unknown wiring, pin polarity, LED colours and meter accuracy remain unknown until observed on the owner's unit. Do not flash, reboot or reconfigure a device without the owner's explicit approval. Build success does not authorize installation. No default test touches real hardware.

**Mains voltage.** The plug carries 230 V, and its low-voltage side must be treated as live. Never connect a serial adapter or probe the board while it is plugged in. Prefer OTA. A serial connection needs the unit unplugged, opened and powered only from the adapter's 3.3 V.

Relays switch real loads: state the boot and restore behaviour of every relay change.

**This repository is meant to be public**; there is no separate development repository. Never commit private device dumps, Tasmota configuration backups, raw logs, secrets or private LAN/device identifiers. Keep third-party licenses and attribution intact. MIT applies to the project's own code/documentation only.

## GitHub workflow (linear, immutable releases)

1. Read the newest PR, latest relevant branches/SHAs, VERSION, recent tags and affected docs before editing. If the latest PR is open, work in its existing head branch from its latest commit and update that PR. No new PR or branch unless the latest one is closed or the owner explicitly requests one.
2. For a new PR, start from the newest relevant project commit, use a short `feature/<topic>` branch and squash own intermediate edits into one final commit before opening the PR. For an already-open PR, append exactly one cohesive task commit when practical; preserve tagged ancestors. Never rewrite, rebase or force-push published/tagged history.
3. Each finalized milestone uses the next free `XX.XX.XX` VERSION, includes tests/docs/changelog, and receives an annotated immutable version tag by the workflow on that exact commit. Verify the tag object and target SHA. Versions start at 00.00.01. All tags are immutable.
4. Verify expected head SHA before any ref update. On API failures reread actual state rather than retrying blindly. Before opening a new PR verify one commit against its actual base; for updates verify the parent is the prior actual head.
5. **Never change master, merge/close a PR, flash or deploy without explicit owner approval.** Use fast-forward integration when preservation of both exact tagged SHAs and linear history is required; ordinary merge commits or squash/rebase merge change that property. Expose a conflict rather than choosing an unapproved merge strategy.
6. PR descriptions contain a compact summary, versions, checks, risks, and links to the changelog/evidence; avoid appending duplicate full narratives. No passwords or raw logs.
7. Test only relevant components locally. CI runs on PR source changes (not both same-repo push and PR). Review the CI summary, fetch full logs only for a specific failure or a necessary numeric result. A pending check must be reported as pending; never claim it passed. No automated deployment.
