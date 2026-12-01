# Financial Life Simulator — Product specification

Status: agreed direction; implementation not started. Proposed defaults and formulas below require playtesting. Audience: middle-school personal finance elective (T2), two independent groups, two 45-minute meetings per week. Product owner: classroom teacher.

## Purpose and learning outcomes

Students repeatedly make realistic financial decisions, explain trade-offs, and experience consequences over a simulated year. Budgeting is the recurring organizing thread, connecting income, banking, spending, saving, credit, insurance, investing, consumer protection and careers. Students should be able to distinguish a sound decision from a lucky outcome, identify constraints outside their control, and balance present quality of life with future security. Financial success is not simply having the most money.

T1 feedback favored realistic decisions, discussion and experiential learning. The earlier stock simulator was not sufficiently instructive and sometimes rewarded risk-taking. Keep written work light and prioritize meaningful decisions rather than repetitive clicking. Do not copy proprietary PersonalFinanceLab assets, text or implementation; use original content inspired by its general mechanics.

## Users and core workflows

- Teacher: signs in, creates two or more independent classes, sets roster, pace, difficulty and feature releases; sees progress, decisions, next mini-lesson and leaderboard controls; can pause, archive, export and create a test class.
- Student: signs in with school Google account, joins an approved class, plays a fictional adult, receives feedback and saves automatically; resumes from another device. No access to other students' private records.
- Teacher can duplicate class settings and retain separate trimester histories. Joining via class code may request enrollment but never confers access by itself. Teacher approval or explicit roster allowlist is required.

## Proposed initial scenario (configurable)

| Setting | Default |
|---|---|
| Fictional age | 23 |
| Setting | Fictional medium-cost US city |
| Starting checking | $1,500 |
| Starting savings | $500 |
| Monthly gross income | $4,000 |
| Duration | 12 months of 30 simulated days each |
| Initial release | 30 days, subject to curriculum gates |
| Suggested pace | One simulated month per instructional week |
| Target active play | 10–15 minutes per month (validate) |
| Competitive starting conditions | Equivalent resources and opportunity sets |

Illustrative, not a claim about actual living costs or tax obligations. Use integer cents for monetary amounts. Proposed paycheck schedule: twice monthly, each gross $2,000, with simplified 20% deductions ($1,600 net each); clearly label this as a fictional model, not an actual tax calculator. Provisional baseline monthly expenses: housing $1,100; food $350; transport $300; utilities $150; personal spending $250. Allow meaningful housing, transportation and spending choices with ongoing costs and nonfinancial trade-offs. Avoid implying that poverty is a personal failure. Adjust balance after testing.

## Core gameplay

- Calendar with scheduled paydays, bills, upcoming events and current/maximum unlocked day; advance to next meaningful decision rather than requiring 30 daily clicks. Never skip unresolved mandatory choices.
- Checking, savings, account transfers when unlocked, deposits, expenses and running transaction history. Show available cash, upcoming obligations, monthly planned vs actual expenses, net income and surplus/shortfall.
- Recurring commitments, emergency savings, short- and long-term goals, quality-of-life consequences, choices with genuine trade-offs, optional brief rationale prompts.
- Life events: phone repair, job hours change, transportation breakdown, social invitations, unexpected medical expense, suspicious offer, etc. Each has plausible choices, immediate financial effects and sometimes later consequences. Use seeded/reproducible events and common class events for fair comparisons; do not reward clicking speed.
- Feedback explains effects without declaring that every low-cost choice is best. Show transaction record, before/after balances and relevant upcoming costs. Avoid random catastrophic outcomes without instruction or recourse.
- At month end, summary with income, spending, net worth, savings goals, credit/debt when available, decisions and reflection. Teacher can compare choices for a common event.
- Automatic save after each committed action, visible saving/saved/error indicators, safe retries and resume from last confirmed state. No duplicate payouts on reload, back button, retry or concurrent tabs.
- Student dashboard: balances, calendar, budget, goals, decision/event card, transaction history, score explanations and class leaderboard. Chromebook-friendly, readable, keyboard accessible, responsive; Canvas link first, iframe only if authentication works reliably.

## Curriculum synchronization

Maintain a data-driven mechanic catalog with prerequisites, suggested mini-lesson, learning objectives, vocabulary, hook, estimated time, and optional teacher-provided material links. Teacher sees current state and next recommended lesson per class, can mark lesson taught, and explicitly release mechanics separately from calendar time. Do not invent links or claim lessons already exist. Recommended instruction should occur one class meeting before the corresponding mechanic becomes available; teacher may override deliberately. A locked feature must not be usable or essential to resolving an event. Preview upcoming mechanics for teacher only.

| Stage | Mini-lesson | Unlock / application |
|---|---|---|
| 1 | Needs, wants, opportunity cost | Spending choices, basic cash balance |
| 2 | Checking vs savings | Account transfers, savings interest, transaction records |
| 3 | Gross/net pay, deductions | Paycheck detail, employment decisions |
| 4 | Fixed/variable expenses, planning a budget | Budget planner, housing and transport commitments |
| 5 | Emergency funds and goals | Savings targets and more consequential unexpected costs |
| 6 | Benefits/dangers of credit cards; APR, minimum vs full payments | Credit purchases, statements, interest and repayment |
| 7 | Credit scores | Educational score, payment history, utilization and borrowing options |
| 8 | Insurance and risk | Premiums, deductibles, covered losses |
| 9 | Saving vs investing; time horizon and compound growth | Simulated investment account |
| 10 | Diversification, risk and return | Stocks, bonds and broad funds; comparative strategies |
| 11 | Fraud, phishing and consumer protection | Suspicious offers and transactions, response choices |
| 12 | Careers, education and income | Job changes, training costs, promotions |

Ordering provisional: align with actual T2 calendar and lesson needs. Base cashflow must remain coherent before formal banking/income lessons; basic pay and unavoidable bills can be automatic while detailed controls remain locked. Do not require credit to complete early events. For investing, use a seeded synthetic market, not live prices; emphasize decades through separate illustrative comparisons, not short-term returns as proof of good strategy. Advanced investment experience may remain a separate module if integration adds complexity. Taxes, entrepreneurship, student loans and insurance can be incorporated without standalone units.

## Classroom pacing

Independent for every class: manual release (default), weekly automatic release, and unlimited testing/end-of-term mode. Teacher can unlock +7/+14/+30 days, set maximum day, pause/resume, and grant individual catch-up overrides without changing another class. Weekly mode uses a teacher-set start date, timezone (default America/Los_Angeles), interval, release size and maximum; calculate from trusted server time, not client clock. No background scheduler is necessary if gates are evaluated on request. Missed weeks may accumulate unless teacher pauses or changes release settings. No advance, payout or future event beyond effective limit; at limit review/history/planning remain available. Define which nonadvancing actions are allowed and ensure they cannot exploit rewards. Pauses prevent gameplay mutations except explicitly permitted planning. Students who are behind may catch up within allowed time. Teacher cannot silently rewind already committed state; use explicit reset with confirmation and audit record.

## Leaderboards and scoring

Students liked multi-metric competition. Offer class-specific, teacher-toggleable boards for net worth, financial security, quality of life, budget management, goal progress, simulated credit score (after unlock), overall financial health, and most improved; optional achievements and eventual interclass competition only for comparable cohorts. Use aliases, not real names. Prefer checkpoint-based rankings at equal simulated day (e.g. end of month); do not compare a student on day 30 to day 90. Show checkpoint and missing/not-yet-eligible states. Allow teacher to hide metrics or entire board. Avoid public rankings of actual student finances or grades. Display ties consistently, no speed-based tie breakers. Private individual feedback remains available.

Proposed scoring, not validated: net worth = all modeled assets minus liabilities; security based on months of essential expenses covered by accessible savings; budgeting based on feasible planning, keeping obligations and adapting to shocks (not just spending least); goals based on stated target and progress without allowing easy reset exploits; quality of life based on reasonable needs, social/recreation and trade-offs, with caps and diminishing returns; credit score simplified and explicitly not FICO or a real prediction. Overall score uses transparent balanced components (exclude unavailable mechanics and normalize active weights). Most improved compares equal checkpoints using baseline/change. Score formulas versioned and testable, no arbitrary wealth/quality-of-life conversion. Do not reward unnecessary loans, excessive austerity, gambling, or intentional score manipulation. Finalize and document coefficients before classroom competition.

## Technical and privacy requirements

- Browser application; accessible on school Chromebooks, desktop and mobile-sized layouts; no ads, analytics, AI services or paid dependencies. Source in a separate private GitHub repo `financial-life-simulator`; no publishing or deploying without teacher approval.
- Firebase project already created by teacher: `financial-life-simulator`; web app registered, Google provider enabled, Firestore database created. Authentication and database setup are user-reported; no deployment or live connection verified. Use classic Firebase Hosting, Firebase Authentication Google provider, Cloud Firestore. Aim for Spark/no-cost plan, verify current limits before deployment. Do not enable billing without approval.
- Web config supplied in the conversation; request it from product owner or use the verified Firebase console config when integrating. Project ID `financial-life-simulator`, auth domain `financial-life-simulator.firebaseapp.com`, storage bucket `financial-life-simulator.firebasestorage.app`, sender ID `1099314858065`, app ID `1:1099314858065:web:d30d59b478b04c0e019070`. Client API key intentionally not reproduced in these handoff files; it is client configuration, not a server secret. Use local environment configuration and provide example template. Do not collect or store service account secrets in repo.
- Verified school Google identity and explicit enrollment required; proposed school domain `bentleyschool.org`, confirm with teacher before enforcement. Verify actual token identity, verified email and roster membership; domain string alone is insufficient. Teacher privilege must be seeded through a trusted admin process, not self-selected UI or writable profile. Separate student and teacher permissions; deny by default.
- IMPORTANT architecture decision: Firestore rules can enforce identity, ownership, allowed fields, pacing limits and some invariants, but cannot safely execute arbitrary game logic or derive trustworthy leaderboard scores from client-submitted state. For classroom-grade tamper resistance, use trusted authoritative action validation/score calculation (e.g. Cloud Functions or another approved server), with atomic transaction and idempotency. Firebase Functions deployment typically requires Blaze/billing; verify before proposing. If staying strictly Spark, clearly label client simulation as non-authoritative and treat competitive scores as advisory/teacher-reviewed; do not claim strong anti-cheat. Prefer no live leaderboard of unvalidated client scores by default. Present this trade-off to teacher before selecting production architecture. No billing or alternate service without approval.
- Suggested data model (subject to implementation review): `classes/{classId}` teacher ownership/settings; `classes/{classId}/members/{uid}` role/enrollment/alias; `classes/{classId}/runs/{uid}` private authoritative or prototype state; nested `actions`/`transactions` or bounded logs; `checkpoints` and teacher-approved alias-only leaderboard projections; separate invite/join requests readable only by relevant parties; teacher-only audit log. Minimize identity exposure; do not give students list access to member documents or private runs. Multi-class access scoped per class. Version state schema, rules and scoring; avoid unbounded document growth. Test transaction/locking behavior.
- School IT approval before actual students sign in; confirm Google Workspace OAuth app access and school-approved privacy/data retention, access and deletion policies. Use fictional accounts and emulator first. Collect only account UID, enrollment identifier if needed, alias, fictional choices/progress. No real financial information, birthdates, student demographics, or behavioral tracking outside the game. Keep exports private; teacher can archive/delete by policy. Teacher-only roster identity mapping. No public student data.

## Acceptance criteria for classroom release

Two test classes can be independently configured; approved students sign in and resume across devices; unauthorized accounts and cross-class reads/writes are denied; students cannot grant roles or bypass calendar/curriculum gates; simultaneous/retried actions do not duplicate money; locked mechanics are not required; checkpoint leaderboard respects privacy, eligibility and score provenance; teacher can see history, next lesson, unlock/pause and export; at least one month fits target play time and decisions support discussion. If trusted score validation is unavailable, communicate remaining limitations and obtain explicit teacher decision before use. All deployment and real-student use require separate approval.
