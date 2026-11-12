# TrustBridge Engineering Handbook
 
Last updated: 2026-11-12
 
## Purpose and how to use this
 
This handbook is the set of rules that keeps TrustBridge a product you can launch, rather than a demo you keep patching. It exists to fix three habits:
 
- **Demo shortcuts.** Tests, access checks and audit logging get skipped to make something work, and the shortcut stays.
- **No finish line.** Work counts as done when it feels done, so unfinished edges pile up.
- **Feature grooves.** Once momentum builds, features keep coming and nothing gets hardened.
How to use it: read the Golden Rules before starting work, run the Definition of Done before closing it, and review the checklists weekly. If a rule gets in your way, write the exception in the log at the end instead of quietly ignoring it.
 
Assumptions: one developer, a real launch someday, and other people's money moving through the system. Items marked **Launch gate** can wait until just before real money moves. Everything else applies from now on.
 
## The Golden Rules
 
These ten rules are the whole handbook in one list. If you only read one section before starting work, read this one.
 
1. **One thing at a time.** Only one feature is in progress. New ideas go in the parking lot, not into the editor.
2. **Done means the checklist, not the feeling.** Work is finished when every item in the Definition of Done is ticked.
3. **Everything goes through a pull request.** Even solo, even for small fixes, and CI must pass before merge.
4. **No money code without tests.** Anything that moves, records or releases funds ships with tests in the same PR.
5. **Deny by default.** Every endpoint checks who is asking and whether they own the thing they are touching.
6. **Money state changes only through the state machine.** One transaction, one audit row, no direct status edits.
7. **Never log secrets or personal data.** No tokens, cookies, passwords or full personal details in logs, ever.
8. **Failing test first for every bug.** Then the fix, so the bug can never quietly return.
9. **Demos never lower the bar.** Demo with the mock provider on main. Never skip a check to make a demo work.
10. **Hardening is scheduled, not hoped for.** After every three features, one hardening cycle before the next feature starts.
## Scope control and Definition of Done
 
You only have one developer, so the main risk is not slow progress. It is starting more than you can finish. These rules keep the work small and closed.
 
### Work in progress
 
- **WIP limit of 1.** Exactly one backlog item is "In progress". Starting another means finishing or parking the first.
- **Write the finish line first.** Before coding, write 3 to 5 acceptance criteria in the backlog item. If you cannot describe the finish in one sentence, the item is too big. Split it.
- **Build vertical slices.** Each slice includes the API, tests, authorisation, audit and docs for one behaviour. Avoid "build all the screens first" or "all the endpoints first".
- **Parking lot.** When a new idea arrives mid-feature, add one line to the parking lot file and go straight back to work. Do not start it.
### The groove check
 
Momentum is useful, but it is also how hardening gets skipped. Run this check at every natural stopping point, and whenever you catch yourself opening a new feature branch:
 
1. Is the previous item fully done against the checklist below?
2. Do the tests for it exist and pass in CI?
3. Did I leave any TODO, debug print or shortcut behind? If yes, it becomes a backlog item now.
4. Is this the third feature since the last hardening cycle? If yes, hardening comes next.
If any answer is no, you are not allowed to start the next feature.
 
### Definition of Done
 
An item is done only when every box is ticked.
 
- [ ] Acceptance criteria are met and shown working locally
- [ ] Tests are written and pass: unit tests, plus an integration test for any new endpoint or state change
- [ ] Authorisation is tested: anonymous, wrong user, right user
- [ ] Money or status changes go through the state machine and write an audit row
- [ ] No `System.out`, and no secrets or personal data in logs
- [ ] Input is validated on the backend (JSR 380) and the frontend (Zod)
- [ ] Any schema change has a new Flyway migration that applies cleanly to an empty database
- [ ] CI is green and the self-review checklist is complete
- [ ] README or an ADR is updated if a decision was made
- [ ] Leftovers are logged as new backlog items, not left as TODO comments in code
## Git, reviews and CI
 
The goal is that `main` is always safe to deploy, and that a machine, not your memory, enforces the rules. Being the only developer is the reason to automate the checks, not a reason to skip them.
 
### Branching and commits
 
- **Protect `main`.** Require a pull request and passing CI, block force pushes, and apply the rules to administrators too so you cannot bypass your own gates.
- **Short-lived branches.** Name them `feat/...`, `fix/...`, `chore/...` or `hardening/...`. One slice of work per branch, merged back quickly.
- **Conventional commits.** Keep the style you already use, such as `fix(disputes): ...`. Small commits, one reason each.
- **One slice per PR.** If a PR changes more than roughly 400 lines of hand-written code, split it.
### Self-review before every merge
 
Review your own PR in the GitHub diff view, as if someone else wrote it. An AI review of the diff is a useful second pair of eyes, but it does not replace this.
 
- [ ] I read every changed line in the diff
- [ ] No debug prints, commented-out code or TODOs without a backlog item
- [ ] No secrets, keys or real personal data
- [ ] For a bug fix, the new test fails without the fix
- [ ] Authorisation and audit are covered for anything touching jobs, milestones, files or payments
- [ ] Any migration is forward-only and tested on an empty database
### Required CI checks
 
A PR cannot merge unless all of these pass:
 
- Backend build and all tests
- Checkstyle with zero warnings
- Frontend lint, strict type check and tests
- Dependency vulnerability scan (for example Dependabot)
- Secret scanning (for example GitHub secret scanning or gitleaks)
- Static analysis (for example CodeQL)
### Database migrations
 
- Flyway migrations are versioned and never edited after they have been applied anywhere.
- No callback or script may drop tables or data. Flyway `clean` stays disabled everywhere except a local throwaway database.
- Migrations run under a separate privileged user. The application user gets only the permissions it needs.
### Decisions and releases
 
- **Write an ADR** for any decision that is hard to reverse: provider choice, data model, authentication, hosting.
- **Every "later" needs a trigger.** If an ADR defers something, it names the event or date that makes it due, so it cannot be forgotten.
- **Deploy only from CI**, never from your own machine. Tag each release and keep a short changelog.
## Testing and quality gates
 
Tests ship in the same PR as the code they cover, and the riskiest code gets the strictest tests. For TrustBridge that means the state machines, the access rules and anything that touches money.
 
### What must be tested
 
| Area | Minimum standard | Example |
| --- | --- | --- |
| State machines | Every allowed transition and every denied one | A milestone cannot go from LOCKED to PAID_OUT |
| Authorisation | Per endpoint: anonymous, wrong user, right user | A client cannot cancel a freelancer's job |
| Money flows | Funding, release, refund, failure, expiry | Releasing funds twice pays out once |
| Inbound payment events | Duplicate, late and out-of-order events | The same confirmation arriving twice funds once |
| Validation | Invalid and boundary input | Negative or zero milestone amounts are rejected |
| Migrations | Applies to an empty database and upgrades from the previous version | Fresh install and upgrade both succeed |
| Frontend | Forms, validation and the critical flows | Login, create job, pay |
 
### Shape of the test suite
 
- **Many fast unit tests** for logic and state transitions.
- **Fewer integration tests** against a real Postgres using Testcontainers. Do not rely on H2, because it hides real database behaviour.
- **A handful of end-to-end tests** that run the full milestone flow against the mock payment provider.
### Habits
 
- **Failing test first for every bug.** Write the test, watch it fail, then fix.
- **Flaky tests are bugs.** Fix or delete them within the week. A suite you do not trust gets ignored.
- **The mock provider must use the same inbound path as the real one.** Otherwise the tests prove nothing about production behaviour.
### Quality gates in CI
 
These are suggested starting floors. Raise them as the suite matures.
 
- All tests pass, and Checkstyle reports zero warnings
- Coverage of at least 70% overall and 90% on state machines and money services (measure with JaCoCo)
- No new critical or high vulnerabilities in dependencies
- Frontend type check passes in strict mode, with no new `any` types
## Security rules
 
Security is built into each feature, not added at the end. A short list of rules, applied every time, prevents most of the damage.
 
1. **Deny by default.** Keep `anyRequest().authenticated()`. Every `permitAll` needs a comment explaining why and a test proving what it exposes.
2. **Check ownership everywhere.** Every read or write of a job, milestone, file or payment verifies the caller is a party to it. Put this rule in one policy class and call it from every service, so it cannot be forgotten.
3. **Treat link tokens as passwords.** Invite, review and payment tokens are random, at least 128 bits, stored hashed, scoped to one resource and expiring. Tokens that change state are single-use.
4. **Keep secrets out of the repo.** Secrets live in environment variables or a secrets manager. Rotate any secret that was ever exposed. Keep secret scanning on.
5. **Log safely.** Never log tokens, cookies, passwords, full personal data or payment details. Use structured logs with request IDs. Keep DEBUG and SQL logging off outside local development.
6. **Sessions done properly.** Cookies are HttpOnly, Secure and SameSite. Use one JWT implementation with short lifetimes and a way to revoke sessions. An invalid token returns 401. Add CSRF protection while cookies carry authentication.
7. **Slow down attackers.** Rate-limit and lock out login, verification and resend endpoints.
8. **Validate input, shape output.** Validate everything on entry. Never return entities, only DTOs. Error responses never reveal internals.
9. **Handle files defensively.** Check type by content, use random stored names, enforce size limits, and check the caller's access on every download. **Launch gate:** malware scanning before launch.
10. **Keep dependencies current.** Review Dependabot PRs weekly. Fix mismatched library versions instead of living with them.
11. **Dev data stays in dev.** Seed data and default accounts exist only in a dev profile. No known credentials exist in any other environment.
12. **Lock down the platform.** Restrict actuator endpoints, and load CORS origins from per-environment configuration.
### Quick threat check for every feature
 
Before building anything that touches identity or money, answer these in the backlog item:
 
- What can a logged-in stranger do with this?
- What can the other party on the job do with this?
- What can someone holding only a link do with this?
- What happens if this request is sent twice, or out of order?
- What would I need to see in the logs to investigate abuse?
**Launch gate:** an external penetration test, with findings fixed, before real money moves.
 
## Money-handling rules
 
TrustBridge is trusted because every movement of money can be explained afterwards. These rules make that true by construction, not by good intentions.
 
1. **Only the state machine changes money state.** No direct `setStatus` calls. A denied transition is an error that stops the operation, never a log line.
2. **One transaction per transition.** The status change, the audit row and the ledger entry commit together or not at all.
3. **Publish events after commit.** Use an outbox table so an event never fires for a change that was rolled back. Listeners must be safe to run twice.
4. **Keep an append-only ledger.** Every movement records who, how much, which currency, from where to where, a reference and a timestamp. Rows are never updated or deleted. A correction is a new reversing entry. Enforce this in the database by giving the application user insert and select rights only on ledger and audit tables.
5. **Audit every status change.** Each entry records the actor, the old status, the new status, the reason, the time and the request ID.
6. **Make everything idempotent.** Every inbound payment event and every outbound money instruction carries an idempotency key. Processing it twice has the same effect as once. If processing fails, return an error so the provider retries.
7. **Store amounts as integers.** Use minor units plus an ISO currency code, with one documented rounding rule. Never floats, and never silent truncation.
8. **Reconcile every day.** A scheduled job compares your records with the provider's and raises an alert on any difference. Run it from the first day of sandbox testing.
9. **Keep the provider interface neutral.** Business code never branches on the provider's name. The mock and the real provider are interchangeable behind one interface.
10. **Never trust the client.** Amounts, currencies and statuses are decided on the server.
11. **Decide who holds the money before building payouts.** Record the decision in an ADR (see Launch gates).
12. **Test the ugly cases.** Duplicate, late, out-of-order, failed, expired, refunded and partial payments each get a test.
## Compliance and launch gates
 
The approach is Minimum Viable Compliance: do the cheap structural work now, and finish the heavy work before real money moves. This section is practical guidance, not legal advice. Get a UK solicitor involved for the regulatory items.
 
### Do now (cheap, structural)
 
- **Data map.** Keep a list of every personal data field: why you hold it, where it is stored, who can see it and how long you keep it.
- **Encrypt sensitive personal data at rest.** Use field-level AES-256-GCM with keys held outside the database, and plan for key rotation.
- **Audit and access control.** The rules in the Security and Money sections already provide most of what an auditor asks for.
- **Change management habits.** Pull requests, CI history and ADRs are your evidence of a controlled process, which is what SOC 2 style reviews look for. Keep them tidy.
- **Keep the legal pages current.** Privacy, terms and cookie consent exist already. Update them whenever data handling changes.
### Launch gates
 
Every box must be ticked before real money moves.
 
- [ ] Regulatory position confirmed in writing: who holds or routes the funds, and which authorisations or licensed partner you need
- [ ] ADR recording the provider choice and the flow of funds
- [ ] Payment-services rules that apply to your chosen payment rail confirmed, including whether newer rules such as PSD3 apply by then
- [ ] GDPR basics in place: lawful basis, privacy notice, a process for access and deletion requests, a retention schedule, and a DPIA if one is required
- [ ] Breach process written down, including reporting notifiable breaches to the ICO within 72 hours
- [ ] External penetration test completed and findings fixed
- [ ] Backups running, and a restore tested end to end
- [ ] Monitoring and alerting on payments, errors and failed logins
- [ ] Incident response runbook with named contacts
- [ ] Reconciliation running in sandbox with no unexplained differences
- [ ] Terms, privacy, refund and dispute policies reviewed by a professional
- [ ] Staged rollout plan: sandbox, then a closed beta with tiny amounts, then a limited release, then general availability, with transaction caps at each stage
## Demo rules
 
A demo must never lower the quality bar. If it does, the shortcut stays in the product long after the demo is over.
 
- **Demo from `main` with the mock provider.** The mock path is a real feature path, so showing it costs nothing in quality.
- **Never bypass authentication or checks for a demo.** If a flow only works with a check disabled, the flow is not ready to demo.
- **Use feature flags to hide unfinished screens**, not to skip security or validation.
- **Keep demo data in the dev profile only**, loaded by a script you run on purpose, never at startup in every environment.
- **Throwaway demo branches are allowed only for visual mock-ups.** They are never merged, and they are deleted afterwards.
- **If you must cut a corner, log it as demo debt** in the exceptions log with a fix trigger. Demo debt must be cleared before the next feature starts.
### Before any demo
 
- [ ] Tests pass on `main`
- [ ] Mock provider is on and no real keys are present
- [ ] Demo data is loaded and the path has been rehearsed once
- [ ] Nothing in the demo depends on a disabled check
## Routines and checklists
 
Rules only work if they are repeated. These routines turn them into habits, so the discipline does not depend on how you feel that day.
 
### Starting a feature
 
- [ ] Previous item passes the Definition of Done
- [ ] Finish line written: 3 to 5 acceptance criteria
- [ ] Slice is small enough to describe in one sentence
- [ ] Quick threat check answered in the backlog item
- [ ] Branch created, and a failing test written first where possible
### Weekly review
 
- [ ] Only one item is in progress
- [ ] Parking lot sorted: promote, defer or delete each idea
- [ ] TODO and FIXME comments counted, with each one turned into a backlog item
- [ ] No failing or flaky tests
- [ ] Dependabot and security alerts reviewed
- [ ] Exceptions log reviewed: anything past its fix trigger gets scheduled now
### Hardening cycle (after every three features)
 
No new features until this is finished.
 
- [ ] Re-run the authorisation test matrix across all endpoints
- [ ] Check logs for secrets and personal data
- [ ] Update dependencies and fix scanner findings
- [ ] Check coverage on state machines and money services
- [ ] Remove dead code and stale configuration
- [ ] Update the README, the ADRs and the threat checks
### Monthly, once something is deployed
 
- [ ] Restore a backup into a clean environment
- [ ] Rotate secrets that are due, and review who has access to what
- [ ] Review the list of third-party services and their permissions
### Exceptions log
 
When you break a rule on purpose, write it here. An exception without a fix trigger is not allowed.
 
| Date | Rule broken | Why | Fix trigger | Status |
| --- | --- | --- | --- | --- |
| (example) | Skipped rate limiting on a login endpoint | Demo next day | Before the next feature starts | Open |