# claude-skills

Reusable [Claude Code](https://code.claude.com/docs/en/skills) skills for software engineering. Each skill is general: it works on any repository, and takes project specifics from a small **profile** file in that repository, or discovers them.

The repository is a Claude Code **plugin marketplace**. Skills are grouped into one plugin per kind, so you install the kinds you want.

## Catalogue

| Kind (plugin) | Skill | Invoke | What it does |
|---|---|---|---|
| `architecture` | [architecture-review](plugins/architecture/skills/architecture-review/README.md) | `/architecture:architecture-review [focus]` | Continuous multi-agent architecture review: a profile self-check, a context document, 13 read-only specialist reviewers in parallel, and a CTO synthesis that verifies claims and writes a prioritized action plan with tracked ids. Expensive; run on demand. |
| `architecture` | [design-review](plugins/architecture/skills/design-review/README.md) | `/architecture:design-review [ADR or description]` | Lightweight review of one design before it's built: writes the draft ADR if needed, picks the 3 to 5 most relevant personas of the architecture-review panel by what the design touches, runs them read-only in parallel, merges verdicts, risks and changes, revises the draft and records a "Design review" section with the maintainer's open questions. Never builds. Cheap; Claude may start it when planning a significant change. |
| `architecture` | [user-panel-review](plugins/architecture/skills/user-panel-review/README.md) | `/architecture:user-panel-review [focus]` | Outside-in review by simulated users: a newcomer, a regular and a bad actor (hats chosen by the kind of product), plus an agent builder, an autonomous AI agent and a power agent when the product has an API, CLI, SDK or MCP server. They use the running product seeing only what real users see (or, when it can't be run, walk its latest verification screenshots, marking any step no screenshot shows as not shown), report where they got stuck or what they got away with, and the lead verifies each finding against the code. The counterpart of architecture-review. Expensive; run on demand. |
| `architecture` | [cold-visitor](plugins/architecture/skills/cold-visitor/README.md) | `/architecture:cold-visitor ["the prompt"] [read-only \| throwaway \| live-full <host>]` | A stranger's test of a site: one headless agent, launched from an empty folder with no repository, instructions, memory or notes (and a probe proves it), gets one vague prompt and finds its own way. It reports what it tried, where it stuck or gave up, what confused it and what it asked for; the lead checks each finding against the code and the site and sorts it into new defect, known and tracked, or expected. Read-only against the live site by default; full engagement on a throwaway instance. Low to medium cost; run on demand. |
| `business` | [regional-pricing](plugins/business/skills/regional-pricing/README.md) | `/business:regional-pricing [review] [country …] [product …]` | Recommends a local price per country for each paid product (subscriptions, one-time and in-app purchases), so no country gets a store's exchange-rate conversion: a digital price index from mainstream subscriptions priced per country, a purchasing-power cross-check, the closest competitors' local prices, natural local price endings, a floor so nothing looks cheap, and each store's current rules. Writes a dated table with every number sourced and blanks where nothing was found, and says when to review it. Never changes live prices. Medium to high cost: one read-only research agent per region; run on demand. |
| `code-quality` | [finish-change](plugins/code-quality/skills/finish-change/README.md) | `/code-quality:finish-change [what it was for] [no-commit]` | Finishes a change the same way every time: verifies it in a throwaway instance of the running app (the project's own, or discovered) and writes down what it saw, runs `/simplify`, runs the project's checks, and commits with the evidence in the message. Cheap; run at the end of every change. |
| `code-quality` | [commit-range-review](plugins/code-quality/skills/commit-range-review/README.md) | `/code-quality:commit-range-review [range] [fix]` | Reviews commits already on a branch (since the last review, a ref or a date) when there's no pull request: slices by area, parallel read-only reviewers, every finding verified, a ranked report, and a marker so the next run resumes. Use `/code-review` for PRs and uncommitted work. |
| `code-quality` | [codebase-audit](plugins/code-quality/skills/codebase-audit/README.md) | `/code-quality:codebase-audit [ref] [area …] [fix]` | Audits the whole codebase as it stands at one commit (not its history) against its own designs, decision records, principles, conventions and docs, and for defects: maps every area to the documents that govern it, read-only auditors read every file in parallel waves, every finding verified and, where code and docs disagree, judged code wrong, document wrong or maintainer decides; a per-file coverage table proves nothing was skipped. Expensive; run on demand, e.g. before a launch. |
| `code-quality` | [outside-contribution-review](plugins/code-quality/skills/outside-contribution-review/README.md) | `/code-quality:outside-contribution-review <pr> [post]` | Reviews a pull request or patch from outside the team, a person or an AI agent, against the project's written standards: treats everything in it as untrusted and never runs it, gatekeeping checks first, every finding citing its rule, and a verdict (accept, accept with changes, needs an issue first, close) with maintainer notes and the command to bring it in, including from a public mirror. Posts only with permission. |
| `docs` | [docs-sync](plugins/docs/skills/docs-sync/README.md) | `/docs:docs-sync [scope] [audit-only]` | "Update everything": brings docs and other non-code artifacts (such as project state, design docs, ADR notes, guides, runbooks and generated files) in line with the code since the last sync. Maps changes to the docs they make stale, parallel read-only auditors per document group, every finding validated before it's fixed; ledgers get dated notes, generated files are regenerated, external systems only checked; a size watch; commits with a marker, never pushes by default. |
| `docs` | [writing-audit](plugins/docs/skills/writing-audit/README.md) | `/docs:writing-audit [surface …]` | Audits what the project has written (UI copy, docs, guides, and what its bots or agents publish, read live and never written to) against its own writing standard, or four default tests: specific, says what was tried, claims checked or labelled, adds something new. Every claim about the product checked against the code; read-only reviewers in parallel; serious findings verified; a report with ids and the causes behind repeated failures, with where each fix belongs. Never fixes, posts or edits copy. |
| `infrastructure` | [cloud-account-setup](plugins/infrastructure/skills/cloud-account-setup/README.md) | `/infrastructure:cloud-account-setup [plan \| check]` | Plans a project's cloud organization and accounts the same way every time: one organization per company, a billing-only management account, an account per environment in the chosen region, single sign-on with no personal keys, guardrail policies, budgets and audit logging. Every plan carries a hand-over checklist (owned by the company, nothing shared with other projects) and a documented, not built, fallback region. Writes the guide a person follows, or checks an existing setup. Never creates or changes accounts. |
| `infrastructure` | [cloud-first-apply](plugins/infrastructure/skills/cloud-first-apply/README.md) | `/infrastructure:cloud-first-apply [root]` | Turns an IaC root (OpenTofu/Terraform, CDK, Pulumi, CloudFormation, Bicep) into a first-apply guide: who, where, which region at every step, exact commands and checks; cross-environment dependencies, DNS records and when they go live, secrets, vendor steps, and a scale-to-zero ("park") drill, if the project has one. Never applies. |
| `infrastructure` | [ci-repro](plugins/infrastructure/skills/ci-repro/README.md) | `/infrastructure:ci-repro [run]` | Reproduces a failing CI or workflow job before anyone changes code on a guess: rebuilds the job's environment in a throwaway local container (same image by digest, same flags and setup, the failing commit, no real secrets), runs the failing step with the debug output the CI log didn't keep, and narrows the cause one difference at a time. When it only shows on the real runner, writes a read-only diagnostic for you to run there. Tries the fix in the replica; never pushes or reruns CI. |
| `mobile` | [mobile-verify](plugins/mobile/skills/mobile-verify/README.md) | `/mobile:mobile-verify [what to check] [ios\|android\|both] [quick]` | Verifies an iOS or Android change on throwaway simulators and emulators: builds it, drives the changed flow (UI tests first, then flow scripts, deep links and direct input), captures and reads screenshots across phones, tablets, foldables, light and dark, the largest text size and landscape, runs the platform's accessibility audit and reads the logs. Changes no project files. Cheap; Claude may start it at the end of each mobile change. |
| `mobile` | [os-release-check](plugins/mobile/skills/os-release-check/README.md) | `/mobile:os-release-check [report-only\|test] [app …]` | Keeps iOS, Android, watchOS and Wear OS apps current with OS releases: each app's targets and toolchain against the newest stable and beta platforms and the stores' current deadlines (Google Play's target API level, Apple's minimum SDK for uploads), read from official pages with dates; a dated report of what to change and by when, under the project's policy. Optionally runs the project's tests on the newest emulator image or simulator runtime. Never changes build files or uploads. Cheap; run monthly from a scheduled job behind a fingerprint guard. |
| `setup` | [project-setup](plugins/setup/skills/project-setup/README.md) | `/setup:project-setup [skills] [guardrails]` | Sets up a project to use these skills: checks which plugins are installed, writes a starter profile for each skill you pick, adds a section to CLAUDE.md or AGENTS.md, and optionally installs guardrails for parallel fix runs (permission ask rules and the protected-paths hook, which refuses shell writes to the folders you name). Shows every change first; never overwrites a profile. Cheap; run once per project, and again after adding a plugin. |
| `setup` | [practice-watch](plugins/setup/skills/practice-watch/README.md) | `/setup:practice-watch [sources] [since <date> \| full-history] [report-only]` | Keeps your Claude Code setup current: watches the sources you trust (the Claude Code team, its docs and release notes, practitioners) for new tips, triages each against how you already work, recommends with a reason, and writes what you adopt into the right repository (personal config, a project, a skills repository) and pushes it. Records what it has seen; suggests new people to follow. Cheap; run daily or weekly. |
| `setup` | [headless-job](plugins/setup/skills/headless-job/README.md) | `/setup:headless-job [task and when]` | Turns a recurring task (a check-in, a triage, a daily report) into a headless job that runs outside any session: a cheap shell guard so Claude starts only when there's work, `claude -p` with only the tools the job needs, a model and spend cap, logs, a notification when a person is needed, and a launchd or systemd schedule you install. First judges whether the task can run headless, and says why not when it can't. Cheap. |
| `setup` | [boss-workers](plugins/setup/skills/boss-workers/README.md) | `/setup:boss-workers [setup \| check]` | Sets up one boss session on the strongest model as the only session you talk to: it dispatches work to headless workers on cheaper models (e.g. Opus to build and review, Sonnet for checks and docs), on one subscription account per project at a time, reads its limits before starting one, tells you when the week runs low, and decides what workers would otherwise ask you. Writes the launchers (which check each account's sign-in), a file mailbox between the boss and its workers that works on any account, the operating rules and a profile; names accounts once per machine with their addresses, and sets up a second account's config folder with you, proven separate. Cheap; run once per project. |
| `ui` | [icon-check](plugins/ui/skills/icon-check/README.md) | `/ui:icon-check [app folder]` | Renders the project's icons at the sizes people see them on one review sheet (PNG): favicons at 16 and 32 px with pixel zooms, in mocked light and dark browser tab bars at 1× and Retina, and the manifest, maskable (with Android's safe circle) and Apple touch icons. Reports missing sizes, an SVG favicon that overrides hand-tuned PNGs and maskable content outside the safe zone, then judges how the small sizes read. Never edits icons. Cheap; Claude may start it right after an icon changes. |

## How they fit together

The skills are built to be used as a rhythm, not one-offs: cheap checks with every change, a review of each batch of work, and deep reviews at milestones. Most reviews leave tracked ids, so the next one re-tests what's still open. The range-based ones (`commit-range-review`, `docs-sync`) also leave a marker, so the next run resumes where the last stopped.

| When | Skill | Cost | Why then |
|---|---|---|---|
| **Once per project**, and again after adding a plugin | `project-setup` | Low | Profiles, the agent-instructions section and guardrails in place before the first review. |
| **Daily or weekly** | `practice-watch` | Low | New Claude Code practices from the people you trust, checked against your setup; what you adopt is codified and pushed. |
| **When a task should repeat** (hourly, daily, on a schedule) | `headless-job` | Low | A job outside any session is far cheaper than a session cron or `/loop` (no conversation to re-read each time), survives restarts, and is authorized once with only the tools it needs. |
| **When you're answering several sessions at once**, or want to use cheaper models and more than one account | `boss-workers` | Low | One session decides and talks to you; workers on the model the work deserves never wait on you. |
| **Planning** a significant change: a data model or migration, money, sign-in or permissions, a public API, anything hard to reverse | `design-review` | Low: 3 to 5 read-only agents, minutes | Problems are cheapest to fix before there's code. Small changes and bug fixes skip it. |
| **While building**, on uncommitted work or a pull request | Claude Code's built-in `/code-review` | Low | Catches bugs while the change is still in your head. |
| **At the end of every change** | `finish-change` | Low | Unit tests passing isn't the same as working: the change is run and looked at, simplified and checked before it's committed, with the evidence in the commit. |
| **At the end of every mobile change**, as finish-change's verify step | `mobile-verify` | Low to medium: one session, builds and device boots | The one simulator the author used isn't the matrix people own: large text, dark mode, an iPad, a small phone, a foldable opened mid-task. |
| **Monthly**, and after each big OS release or first beta | `os-release-check` | Low: one session, a few official pages; more with device tests | Store deadlines arrive once a year and bite every upload after them; a new OS changes behaviour for apps that target it. A dated report says what to change before it's urgent. |
| **A pull request from outside the team** (a person or an AI agent) | `outside-contribution-review` | Low: one session, no sub-agents | Its contents are untrusted: it's judged against your written standards and never run on your machine. |
| **After a working session**, in a new session | `docs-sync` | Medium: 3 to 6 read-only auditors | The docs say what's true now, not what was true last week. The session that did the work shouldn't sync its own docs. |
| **After busy days, or before a release**, when commits landed without review (solo work, agents pushing to a branch) | `commit-range-review` | Medium: one agent per slice, often 4 to 8 | Reviews exactly what's new since the last run. |
| **Before a launch or a big release**, after a burst of architectural change, or at a new scale tier | `architecture-review` | High: 13 agents, tens of minutes | Thirteen specialists look at the whole system from the inside. |
| **Before a launch** or a major release, or after a long stretch of fast change | `codebase-audit` | High: about one auditor per 4,000 lines | Every file checked against its own documents: what the docs promise and the code doesn't do, and the reverse. |
| **Before opening to more users**, or after a big change to what users see | `user-panel-review` | High: one agent per persona; needs the app running locally on a throwaway instance, or recent verification screenshots to walk | Simulated users and bad actors try the running product from the outside. |
| **After a change to how the site introduces itself**, or before opening to more people | `cold-visitor` | Low to medium: one headless agent under a time limit, no sub-agents | Everyone who works on a site knows too much about it. A visitor who knows nothing shows what the site says for itself. |
| **Before a launch**, or after a big change to what users read (a redesign, a new guide, a bot's new prompt) | `writing-audit` | Medium: 3 to 5 read-only reviewers, 10 to 20 minutes | Copy drifts from the product quietly, and bots and agents publish more than anyone reads. Every claim is checked against the code; the causes say where to stop it at the source. |
| **The first time** an environment goes up in the cloud | `cloud-first-apply` | Low: one session, no sub-agents | A step-by-step guide written before anyone applies anything. |
| **When a CI job or scheduled workflow fails** and its log doesn't say why | `ci-repro` | Low to medium: one session, no sub-agents; pulls the job's image and runs its setup once or twice | A fix tried where the failure happens beats a fix guessed from a log; the replica shows the output the runner threw away. |
| **Before a first launch in several countries**, when adding countries or paid products, and every 6 months | `regional-pricing` | Medium to high: one read-only research agent per region, tens of minutes | A store's exchange-rate conversion prices a subscription as if every country paid what the base country pays. Raising a subscription later needs notice and sometimes consent, so start right. |
| **When a logo, favicon or app icon changes** | `icon-check` | Low: one script, seconds | An icon that looks right at 512 px can fall apart at 16 px in a tab; the sheet shows every size people meet it at. |

### A typical week

1. **Plan:** for a significant change, write the design up (an ADR draft) and run `design-review`. Settle its open questions, then build.
2. **Build:** run `/code-review` before each commit, and finish each change with `finish-change`. Run `outside-contribution-review` on any outside pull request.
3. **After a working session,** in a new session: `docs-sync`.
4. **After busy days:** `commit-range-review` in a fresh session, then fix what it found, then `docs-sync` again. Skip it in a week when a `codebase-audit` runs: the audit covers the same code.
5. **Before a milestone:** `architecture-review`, `codebase-audit`, `user-panel-review` and `writing-audit`, one at a time; then the fixes; then one `docs-sync`.

### Rules of thumb

- **Reviews, then fixes, then `docs-sync`.** Fixing changes the code the docs describe, so the sync comes last.
- **Review in a fresh session, not the one that wrote the code.** A conversation that built something tends to approve it. The context check at the start of every skill (below) says when to start a new session.
- **Hold the target still.** Don't run a deep review while merges, deploys or agents are still changing the code; wait for them.
- **One expensive review at a time.** Each one reads a lot. Running them together costs more and makes their findings overlap.
- **Mechanical work on a cheaper model, judgement on yours.** Where a skill has purely mechanical sub-agent work (today: `docs-sync`'s fix placers, which place text the lead already validated), it goes to the plugin's `checker` agent on a cheaper model, and is re-run automatically on the session's model when the checker flags a judgement call, returns the wrong shape or fails a spot check. Reviews, audits, verification and triage never move. A profile's `models: { checker: inherit }` turns it off.
- **Cheaper models for whole sessions too.** With `boss-workers`, one boss session on the strongest model decides and talks to you, and each worker runs on the model its work deserves. Sub-agents take their worker's model unless they name one, so reviewers stay on the stronger model.
- **Sub-agents for parallel or independent work only.** Start one per independent unit (an area, a review), with a clear brief: the goal, how to tell it's done, the effort. A lookup that takes a few tool calls is cheaper done directly, and with large context windows "saving context" alone isn't a reason.
- **Reviews that read files from disk get their own worktree.** `/code-review` on a branch checks that branch out in the current working tree, so parallel reviewers sharing one checkout can read each other's branch. Give each its own worktree, or have it read only through git (`git show <branch>:<path>`).
- **Track the ids.** Put adopted findings in your roadmap or issue tracker with their ids, so the next review can tell what's fixed.

## Install

### From GitHub (recommended)

In a Claude Code session:

```
/plugin marketplace add mcbridedm/claude-skills
/plugin install architecture@mcbridedm-skills
/plugin install code-quality@mcbridedm-skills
/plugin install infrastructure@mcbridedm-skills
/plugin install docs@mcbridedm-skills
/plugin install setup@mcbridedm-skills
/plugin install ui@mcbridedm-skills
/plugin install mobile@mcbridedm-skills
/plugin install business@mcbridedm-skills
```

Or from the shell: `claude plugin marketplace add mcbridedm/claude-skills` and `claude plugin install architecture@mcbridedm-skills`.

### From a local clone (for development)

```
claude plugin marketplace add /path/to/claude-skills
claude plugin install architecture@mcbridedm-skills
```

A marketplace added from a local path loads its plugins in place: edits show up at the next session or after `/reload-plugins`, with no version bump.

### As a plain skill folder

Copy or symlink one skill folder into a skills directory:

```
ln -s /path/to/claude-skills/plugins/architecture/skills/architecture-review ~/.claude/skills/architecture-review     # every project
ln -s /path/to/claude-skills/plugins/architecture/skills/architecture-review .claude/skills/architecture-review       # one project
```

It then runs as `/architecture-review`, without the plugin prefix.

### Which to choose

| | Plugin marketplace | Skill folder (copy or symlink) |
|---|---|---|
| Command | `/architecture:architecture-review` (namespaced) | `/architecture-review` |
| Name clashes | None: plugin skills are namespaced, so they load beside a project's own skill of the same name | Personal (`~/.claude/skills`) beats project (`.claude/skills`) silently |
| Updates | Versioned: `/plugin marketplace update mcbridedm-skills`, or turn on auto-update in `/plugin` → Marketplaces | Symlink: live. Copy: manual |
| Sharing | One add command per person, or per project via `--scope project` | Each machine sets it up by hand |
| Per project | Enable or disable per project in settings | Only by where you put the folder |

**Recommendation:** use the marketplace. It's Claude Code's current way to share skill collections, keeps versions explicit, and avoids name clashes. Use a symlink only while developing a skill, or if you want the short command on one machine.

## Update

- **Marketplace installs** get a new copy when the plugin's `version` in `plugin.json` changes. Run `/plugin marketplace update mcbridedm-skills` (or `claude plugin update architecture@mcbridedm-skills`), or enable auto-update for the marketplace in `/plugin` → Marketplaces.
- **Local-path marketplace and symlinks** are always current.

## Set up a project

**The quick way:** install the `setup` plugin and run `/setup:project-setup` in the project. It checks which plugins you have, writes a starter profile for each skill you pick, adds the section below to CLAUDE.md or AGENTS.md, and, if you want them, installs the guardrails in step 3. It shows every change before writing it and commits nothing unless you ask. The steps below are what it does, if you'd rather do it by hand.

### 1. Profiles

Each skill reads a profile at `.claude/<skill-name>.md` in the project: Markdown with YAML front matter.

| Skill | Profile | What it decides | Format and example |
|---|---|---|---|
| architecture-review | `.claude/architecture-review.md` | the project's stage, the reviewers and their lenses, scale tiers, where runs and action items go | [format](plugins/architecture/skills/architecture-review/reference/profile-format.md), [example](plugins/architecture/skills/architecture-review/reference/example-profile.md) |
| design-review | `.claude/design-review.md` | where the panel comes from, which areas pick which reviewers, the ADR folder and format | [format](plugins/architecture/skills/design-review/reference/profile-format.md), [example](plugins/architecture/skills/design-review/reference/example-profile.md) |
| user-panel-review | `.claude/user-panel-review.md` | the throwaway instance and how to start it, the personas and hats, what each persona may see, where verification screenshots live for a screenshot walk | [format](plugins/architecture/skills/user-panel-review/reference/profile-format.md), [example](plugins/architecture/skills/user-panel-review/reference/example-profile.md) |
| cold-visitor | `.claude/cold-visitor.md` | the live URL, the default prompt and mode, allowed hosts per mode, the canary words, how to start a throwaway instance, what's tracked or expected, whether full engagement on the live site is blocked | [format](plugins/architecture/skills/cold-visitor/reference/profile-format.md), [example](plugins/architecture/skills/cold-visitor/reference/example-profile.md) |
| finish-change | `.claude/finish-change.md` | how to start and drive a throwaway instance, which changes need no run, the simplify step, the check and commit commands, whether to push | [format and example](plugins/code-quality/skills/finish-change/reference/profile-format.md) |
| commit-range-review | `.claude/commit-range-review.md` | the branch, slices and skipped paths, the rules, the checks, the marker file, the commit command | [format](plugins/code-quality/skills/commit-range-review/reference/profile-format.md), [example](plugins/code-quality/skills/commit-range-review/reference/example-profile.md) |
| codebase-audit | `.claude/codebase-audit.md` | the areas and the documents that govern each, skipped paths, the rules files, auditors per wave, the commit command | [format](plugins/code-quality/skills/codebase-audit/reference/profile-format.md), [example](plugins/code-quality/skills/codebase-audit/reference/example-profile.md) |
| outside-contribution-review | `.claude/outside-contribution-review.md` | where PRs arrive, a mirror and its import command, public standards and private context, size limits, posting, the commit command | [format](plugins/code-quality/skills/outside-contribution-review/reference/profile-format.md), [example](plugins/code-quality/skills/outside-contribution-review/reference/example-profile.md) |
| docs-sync | `.claude/docs-sync.md` | the document groups and what makes each stale, the marker file, paths to ask before editing, the checks, the commit command | [format](plugins/docs/skills/docs-sync/reference/profile-format.md), [example](plugins/docs/skills/docs-sync/reference/example-profile.md) |
| writing-audit | `.claude/writing-audit.md` | the writing standard and its tests, the surfaces (files or live, with a read-only fetch), the sources of truth for claims, where reports and ids go, the tracker, the commit command | [format](plugins/docs/skills/writing-audit/reference/profile-format.md), [example](plugins/docs/skills/writing-audit/reference/example-profile.md) |
| cloud-account-setup | `.claude/cloud-account-setup.md` | the company, domain, main and fallback regions, environments, what exists today, other organizations to keep apart, lead times, the hand-over list | [format](plugins/infrastructure/skills/cloud-account-setup/reference/profile-format.md), [example](plugins/infrastructure/skills/cloud-account-setup/reference/example-profile.md) |
| cloud-first-apply | `.claude/cloud-first-apply.md` | the IaC tool and roots, environments and regions, DNS, secrets, a scale-to-zero mode, where the guide goes | [format](plugins/infrastructure/skills/cloud-first-apply/reference/profile-format.md), [example](plugins/infrastructure/skills/cloud-first-apply/reference/example-profile.md) |
| ci-repro | `.claude/ci-repro.md` | the CI system and job files, how to read a failed log, the runners and what never reproduces locally, secret names, how to run a read-only check on the real runner, fix rules | [format](plugins/infrastructure/skills/ci-repro/reference/profile-format.md), [example](plugins/infrastructure/skills/ci-repro/reference/example-profile.md) |
| icon-check | `.claude/icon-check.md` | the page and manifest to read, web roots, icon files by role (when they're generated at build time), where `sharp` is | [format and example](plugins/ui/skills/icon-check/reference/profile-format.md) |
| regional-pricing | `.claude/regional-pricing.md` | the base country and prices, the products, stores and countries, the competitors and anchors, the floor, the review cadence, prices already decided, where the table goes | [format](plugins/business/skills/regional-pricing/reference/profile-format.md), [example](plugins/business/skills/regional-pricing/reference/example-profile.md) |
| os-release-check | `.claude/os-release-check.md` | the apps and their paths, the policy windows (betas tested, stables adopted, deadline margin, toolchain lag), test commands, whether it may boot devices and under which lock, where reports go, how to notify | [format](plugins/mobile/skills/os-release-check/reference/profile-format.md), [example](plugins/mobile/skills/os-release-check/reference/example-profile.md) |

- **No profile? Run the skill anyway.** It discovers defaults from the repository (README, CLAUDE.md or AGENTS.md, ADR folders, manifests, CI, infrastructure folders, a roadmap or TODO file) and offers to write a starter profile.
- **Commit the profiles,** so every session and every teammate uses the same ones.
- **A skill never edits its own shared files during a run,** only the project's profile.

### 2. Point your agent instructions at them

Add a few lines to the project's CLAUDE.md or AGENTS.md, adapted to your paths:

```markdown
## Reviews

- Review reports live in `docs/reviews/` (architecture, code, audit, users); the code review's
  marker is `docs/reviews/code/LAST_REVIEWED`, the docs sync's is `docs/.last-docs-sync`.
- Order: reviews, then their fixes, then `/docs:docs-sync`.
- A significant design (a data model or migration, money, sign-in or permissions, a public API,
  anything hard to reverse) gets `/architecture:design-review` before it's built. It's the only
  one of these skills Claude may start on its own; a person starts the others.
- Run a review in a fresh session, not the one that wrote the code.
```

Every skill except `design-review` and `icon-check` sets `disable-model-invocation: true`, so it runs only when someone types it.

### 3. Guardrails for fix runs (optional)

When a review's fixes go to several agents in parallel, make Claude ask before it changes paths that shouldn't change without a person, in the project's `.claude/settings.json`:

```json
{
  "permissions": {
    "ask": [
      "Edit(**/deploy/**)",
      "Write(**/deploy/**)",
      "Bash(gh workflow run:*)"
    ]
  }
}
```

Ask rules on `Edit` and `Write` cover Claude's file tools, not files written from the shell (`sed -i`, a redirect, a script). To cover those too, add the **protected-paths hook**, a `PreToolUse` hook on `Bash` that refuses shell commands writing under the paths you list in `.claude/protected-paths.json`. It ships with the `setup` plugin, in [`plugins/setup/skills/project-setup/hooks/protected-paths/`](plugins/setup/skills/project-setup/hooks/protected-paths/), with its test and an example config; [guardrails.md](plugins/setup/skills/project-setup/reference/guardrails.md) has the install steps and the `settings.json` entry. It's a guard, not a sandbox: still read agents' diffs under those paths before merging.

### 4. Register for the team

Run `claude plugin marketplace add mcbridedm/claude-skills --scope project` in the project and commit the `.claude/settings.json` it writes. Everyone who opens the project is then offered the marketplace.

### 5. Housekeeping

If parallel agents work in git worktrees under `.claude/worktrees/`, add that folder to the project's `.gitignore`.

## Every skill starts with a context check

These skills are expensive to run, in a fresh session or not, so each one first checks whether the current conversation is the best place to run it ([the check](templates/skill/reference/context-check.md)): has this conversation written the work being judged, is it long or compacted, has it already drawn conclusions, is anything still changing the target, is everything the skill needs present, and should another skill run first? If it finds a reason, it stops before spending anything and tells you what to type in a new session, or what to wait for. You can still tell it to run where it is.

## Layout

```
.claude-plugin/marketplace.json     the marketplace: one entry per plugin (kind)
plugins/<kind>/
  .claude-plugin/plugin.json        the plugin's name, version, description
  README.md                         the kind's skills and agents
  agents/<name>.md                  sub-agents the skills dispatch, e.g. a read-only reviewer
                                    (front matter: name, description, tools); scoped as <kind>:<name>;
                                    a checker (model: sonnet) for mechanical work, where a skill has it
  skills/<skill-name>/
    SKILL.md                        the skill (short; front matter + steps)
    README.md                       what it does, cost, when to run it, sample output
    reference/                      detail loaded only when a step needs it; shared copies of
                                    context-check.md and, with a checker, checker-escalation.md
    scripts/                        optional: a script the skill runs (plain Node, few dependencies)
templates/skill/                    starter files for a new skill, and the shared references' originals
scripts/validate.mjs                light checks (plain Node, no dependencies)
.github/workflows/validate.yml      runs the checks on pushes to main and on pull requests
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to propose, add or change a skill, and [CHANGELOG.md](CHANGELOG.md) for releases.

## License

MIT; see [LICENSE](LICENSE).
