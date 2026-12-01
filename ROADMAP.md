# Financial Life Simulator — Development roadmap

Status: requirements handoff only. No simulator implementation, deployment or live Firebase verification yet. Teacher reports Firebase project, Google sign-in and Firestore created. Work locally in Codex; use curriculum chat for teaching decisions. Proposed sequence below may be adjusted after testing.

## Phase 0 — Repository bootstrap

- [ ] Open/create a local folder or private repo `financial-life-simulator` (separate from science simulators). Copy these three files to root. Do not publish or push without approval.
- [ ] Inspect environment (Node/npm availability, existing files); scaffold minimal TypeScript web app and test runner; README, `.gitignore`, example environment file, lint/build/test commands.
- [ ] Decide model/state architecture: pure action reducer, versioned content catalog, persistence interface, teacher/class configuration, deterministic event scheduler, checkpoint scoring. Document key decisions.

Exit: local build runs, basic test passes, no cloud calls. Begin Phase 1 locally.

## Phase 1 — Playable prototype (V0.1)

- [ ] Core state: day, cash accounts, income, recurring bills, expenses, commitments, goals, events, decisions and ledger; integer cents, no accidental duplicate transactions. Define exact order of day events (payday/bills/choices) and shortage handling; do not allow unexplained negative balance or impossible choice traps.
- [ ] Build student dashboard, calendar/advance-to-event control, spending decisions, checking/savings, budget planned vs actual, and paycheck details. Basic automatic cashflow before formal feature unlock.
- [ ] Implement at least one complete 30-day month with several original consequential decisions, including at least one unexpected cost, housing/transport choices, end-of-month summary and brief rationale prompts. Extend to 2–3 months with varied events after playtest.
- [ ] Local persistence and resume with versioned state and reset/test mode; visible save status; manual release simulation and locked features; a local teacher preview with two mock classes.
- [ ] Provisional scoring for wealth, security, budgeting, goals and quality of life; clearly identify formulas as draft. No real competitive claims. Test cashflow, rounding, deterministic replay, duplicate actions, gate checks and corrupted/missing saved data.

**Approval gate A: teacher playtest.** Can one month fit 10–15 minutes? Are the choices interesting and age-appropriate? Is feedback clear? Does the budget remain central? Refine before adding cloud complexity. No Firebase deployment.

## Phase 2 — Curriculum and financial depth (V0.2)

- [ ] Mechanic catalog and teaching roadmap: 12 provisional stages in product spec; next mini-lesson, objectives, vocabulary, hook, time, optional teacher material links; mark taught and explicitly unlock. Support independent per-class calendar and mechanic limits.
- [ ] Add emergency fund/goal mechanics, then credit cards (statements, modeled APR/interest, minimum/full payments, missed payment consequences) and simplified credit score. Specify billing and grace-period assumptions; test calculations. Add insurance, scam events and career changes progressively; avoid unneeded standalone units.
- [ ] Add saving/investing with synthetic reproducible returns and long-horizon comparison, then diversification. Decide whether investing is integrated or a separate linked module. No live price feeds. Test risk/reward and ensure scoring does not favor gambling.
- [ ] Expand to 12 playable simulated months, with seeded class events and varied scenarios; stage release and pacing independent. Teacher reviews sequence against actual T2 dates. Prototype checkpoint-based alias leaderboard with toggles, no speed ranking; draft scoring formula documentation, tests for ties, equal checkpoints and gaming incentives.

**Approval gate B: curriculum and score review.** Teacher approves sequence, key formulas, scenario economics and which features are necessary for first classroom release. Optional enhancements can be deferred.

## Phase 3 — Firebase classroom infrastructure (V0.3)

- [ ] Verify official Firebase documentation for Google provider, authorized domains, Firestore rules/emulator, Spark quotas, classic hosting, and any server-side billing requirements. Use project `financial-life-simulator` only when authorized. Retrieve verified browser config from teacher; do not request private service account keys.
- [ ] Decide trusted architecture BEFORE production use. Recommended: server-validated actions and scores, atomic idempotent commits, trusted pacing checks. Firebase Cloud Functions may require Blaze; present no-cost vs authoritative options and obtain explicit decision. If Spark-only, implement rule-enforced access and supported gates, mark unvalidated scores advisory and disable automatic competitive publication by default; document residual risk. No billing change without approval.
- [ ] Google login; teacher bootstrap by trusted admin path; verified school account and approved roster/enrollment, pending join requests and unique class codes; separate teacher/student permissions. Confirm domain and OAuth consent/admin restrictions. Emulate all flows using fictional identities first.
- [ ] Implement Firestore adapter and schema migrations; save after significant action, handle failures/retries, recover last confirmed state across devices; no duplicate financial effects across tabs. Class settings, per-class roster and separate run history. Teacher controls: create/duplicate/archive classes, pacing/manual/weekly/unlimited, pause, individual override, curriculum unlock, common event, student progress/history, CSV export, reset confirmation and audit.
- [ ] Enforce identity and class membership, role restrictions, curriculum gates, calendar caps, pause, and state integrity to architecture's supported level. Use authoritative time for weekly release. Test unauthorized access and cross-class isolation with emulator. Checkpoint leaderboard publishes only permitted sanitized aliases and verified or teacher-approved metrics. Test direct API attempts, not just UI.

**Approval gate C: security, cost and privacy review.** Document architecture and threats, tests, remaining risks, account onboarding and retention/deletion procedure. Obtain explicit signoff before changing live configuration or deploying. No actual student accounts.

## Phase 4 — Classroom trial and deployment (V0.4)

- [ ] Run two fictional classes and multiple test users through sign-in, pending/approved enrollment, resume, independent pacing, class pause, curriculum gate, teacher visibility, score checkpoints and export. Test refresh, network interruption, stale state and concurrent action retry. Test keyboard navigation, Chromebook viewport, mobile layout and actual school device if available.
- [ ] Confirm school IT approval for Google OAuth app, storage of minimal student data, retention and deletion; verify free-tier usage assumptions. Prepare teacher deployment guide, onboarding instructions, classroom support/reset process and data export/delete workflow. Student-facing explanation: fictional simulation, no real financial info.
- [ ] With explicit approval only, deploy tested Firestore rules and app to classic Firebase Hosting; verify deployed URL, auth domains, role controls and no accidental public data. Use Canvas link; test iframe only if requested. Run smoke test using fictional accounts on live environment before inviting students.
- [ ] Pilot with approved students only after signoff. Monitor gameplay fit and errors via teacher feedback, not third-party analytics. Adjust pacing and lessons, version content and formulas; do not change scores retroactively without transparent policy. Archive/delete classes per school policy.

## First Codex task (copy/paste)

Read AGENTS.md, PRODUCT_SPEC.md and ROADMAP.md. Inspect the repository, then implement Phase 0 and the first playable slice of Phase 1 locally. Build a responsive student dashboard with a calendar, checking/savings balances, planned vs actual budget, paydays and recurring bills, several meaningful life events and a month-end summary. Use deterministic pure state transitions, integer cents, local autosave/resume, and unit tests. Include a mock teacher pacing control and respect locked features. Start with one complete simulated month; do not attempt the entire application in one pass. Provide exact local run commands and a short teacher playtest guide. Run tests/build and report actual results, assumptions and gaps. Do not connect to production Firebase, enable billing, deploy, publish or push changes to GitHub. Stop at approval gate A for feedback.

## Minimum test matrix (grow as features arrive)

| Area | Examples |
|---|---|
| Money | Correct gross/net pay; bill due; transfer conservation; shortage path; interest/rounding; net worth |
| State | deterministic events; reload/resume; duplicate action; malformed save; concurrent writes; month rollover |
| Gates | exact cap boundary; no future payout/event; pause; catch-up override; weekly time; locked credit not usable |
| Access | anonymous, wrong domain, pending roster, other class, student role escalation, unauthorized teacher, alias-only board |
| Competition | equal checkpoint, ties, unavailable metric, improvement baseline, no trivial reset/score exploit |
| UI | clear decision outcomes, saving/error/retry, keyboard, Chromebook viewport, Canvas external link |

Keep milestones small and testable. Calendar dates and duration of implementation are deliberately unspecified; this roadmap is a sequence of deliverables, not a promise of future work.
