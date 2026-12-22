# Hunt and validate a bug bounty finding

Open this file with `muse.read` before hunting a screened target or naming a severity. The submission gate in `SKILL.md` still governs screening, proof, drafting and sending.

## Hunt with a coverage ledger, not vibes

- Name the boundary for every candidate: the lower-trust principal, the input or action they control, the control that should stop them, the boundary crossed, and the concrete result. A candidate that cannot fill those slots is a hardening note with no severity, not a finding (cloudflare/security-audit-skill, cdmx-in/security-review).

- Keep a ledger of units reviewed (surface, subsystem, attack class) with a status each: covered, candidate, deferred, out of scope. A scoped or quick pass presents itself as partial coverage and never implies the rest is fine.

- Read all sibling functions. If `vote()` carries a guard, check `poke()`, `reset()`, `harvest()`, `claim()`; the missing modifier on the sibling is the bug. Compare function families state change by state change: what deposit, place or create does, withdraw, update and cancel must reverse, including refunds in every asset type (Agentic-Bug-Hunter web3-audit).

- Hunt the DeFi classes that actually pay, in this order: accounting state desync (two variables that must stay in sync, one path updates only one, early returns that skip state updates), access control (missing or silent modifiers, existence check instead of ownership check, uninitialised initializer), incomplete code paths, off-by-one and boundary conditions, oracle and price manipulation, ERC4626 share inflation, reentrancy including token hooks, flash-loan funded attacks, signature replay and missing nonce or domain separation, and proxy and upgrade flaws. Grep the accounting variables and every early return first.

- For web and API targets, run the ordinary classes per surface: broken access control, injection, SSRF, auth and session lifecycle, race conditions, and parser limits on untrusted input. A route that lacks a check its peers have is a lead even when the handler looks clean.

- After a confirmed finding, run a variant search: the same root cause usually exists in sibling functions, other chains, or the next version. Check the commits that fixed past security defects for an incomplete fix, and test every stated invariant in the docs against the code.

- Rotate when stuck: a lead that cannot state its attacker step-by-step in about five minutes, needs more than two simultaneous preconditions, or has burned half an hour without a reproducible path gets parked in the ledger and you move to the next class. Parking a lead is not stopping the hunt, and no persistence directive overrides a stop rule, a scope limit, or the user's instruction.

## Validate before you believe

- Give every candidate one verdict after opening the code: `confirmed` (traced, reachable, result stated; the only verdict that gets a severity), `needs_validation` (a specific hypothesis blocked on one named missing fact, with who can check it; no severity), or `rejected` (disproved, with the reason recorded). Separate priority from certainty: severity never exceeds demonstrated impact.

- Run the 7-question gate in order and kill the finding on the first wrong answer (Claude-BugHunter triage-validation): attacker can use it right now step by step; impact is on the program's accepted list; root cause sits in an in-scope asset; it needs no privileged access an attacker cannot realistically get ("admin can do X" is centralisation, not a bug); it is not already known or documented as intended; impact is proven beyond "technically possible"; it is not a known-invalid class without a chain.

- Prove access-control impact with two accounts you control: attacker A reads or modifies victim B's resource and B's data or the mutation shows in A's response. A 200 status or A's own data echoed back is a primitive, not demonstrated impact. The same standard applies on-chain: show the attacker's balance or control actually change in the PoC, not just a call that did not revert.

- Beware the layer-ordering trap: a validation-shaped 400 to a malformed body does not prove auth was passed, because a sanitiser or body parser may run before auth. Re-send the simplest well-formed body; only that response tells you where the auth layer sits. An edge or WAF block is not an origin response, and a soft-404 catch-all is not a finding: compare against a junk control request on the same host.

- Refute before you confirm. For any candidate you would label High or Critical, re-verify it independently, ideally a fresh subagent given the code and the question but not your conclusion, told to argue the opposite case. When the second check disagrees, report the finding as ambiguous with both arguments instead of silently dropping or keeping it.

- Class every candidate by exploitability before naming a severity: live-exploitable now, latent (a real code flaw whose window is closed on current deployments and reopens on redeploy or a new chain), conditional on a configuration or governance decision, or residual-only. Check live state on every in-scope deployment before classing, and record any deployment not checked. A latent or conditional finding is drafted with that qualification in the first sentence and a discounted payout expectation; submitting one is the user's decision, never the default.

- Treat a permissionless sweep of residual, stuck, dust or donated balances, and liquidator-takes-the-remainder paths, as intended design until the docs and audits prove otherwise. Search salvage, cleanup, liquidator reward and leftover wording, and quantify the typical live balance over time instead of the theoretical one. For this class the cheap design check runs before any PoC is written, because the PoC always passes and the documentation is what kills it.

- Trace the call chain to the terminal contract, including external and downstream contracts, before stating impact. A guard downstream can revert the whole path, and a local PoC that ignores it is false proof. The same applies across services: a check in the next service is part of the boundary.

- Score severity on the platform's native scale, never a generic table: the CVSS version the program chose on HackerOne, the Bugcrowd VRT leaf variant (one bug class spans P1 to P5 by variant, and P5 pays nothing), or the Immunefi impact list and severity system version the program states. Round borderline severity down; repeated severity inflation is a conduct violation on the platforms and burns signal, accuracy and future program access, so a marginal report costs more than the zero it earns. Downgrade for privileged preconditions, significant user interaction, a small affected subset, a long exploit window, or a needed identifier with no proven way to obtain it. An IDOR on an unpredictable ID starts at high attack complexity until the report proves a reliable way to get the ID.

- Never submit the always-rejected list standalone: missing security headers, SPF/DKIM/DMARC, GraphQL introspection alone, banner or version disclosure, clickjacking on non-sensitive pages, self-XSS, open redirect alone, DNS-callback-only SSRF, host-header injection alone, rate limits on non-critical forms, session not invalidated on logout, cookie flags alone. Each becomes reportable only with a proven chain (open redirect plus OAuth code theft, CORS wildcard plus credentialed PII exfil, SSRF plus internal data returned), and the chain is proven end to end before reporting, never asserted.

## Discipline additions from the bugbountyrules audit (2026-12-22)

Source audited read-only, no script or installer run: sanjarbiy/bugbountyrules (MIT), a 42-rule behavioral discipline skill. Most of it duplicates this file, the gate and the playbook (scope first, evidence over speculation, always-rejected classes, severity anchoring, banned hedging, triager-first writing) or conflicts with Bastian's filter and is rejected: the never-surrender/autonomous predator doctrine, two-account IDOR-first hunting, Burp-mandatory proxying, local-LLM/frontier-peer pack routing, bundled payload/WAF-bypass arsenals, and automatic self-evolution write-backs into skills. Only the discipline below was kept, adapted so an honest 0 stays allowed and no two-account setup is required.

### Hunter, Skeptic, Referee for every candidate

- Before any candidate is called a finding, prosecute it in three hats, not only for High or Critical. Hunter states the exact request or call, the exact response or state change, and the concrete impact. Skeptic defaults to false positive and tries to kill it: self-only or truly another principal, sensitive data or public/own data, response body read or only a status code, intended behaviour, WAF echo or honeypot, unrealistic preconditions. Referee re-reads the raw evidence with no attachment and asks whether a tired skeptical triager accepts this exact evidence.
- Make the Referee independent when the claim matters: a fresh subagent given the evidence and told to argue false positive, never given the Hunter's conclusion. Three hats in one head share one blind spot. Reproduce before dismissing, though: a Skeptic who kills a real bug without re-running the proof has not done the job.
- Minimum evidence per class, below which it stays a lead: access control needs the other principal's data or mutation in the attacker's response (within Bastian's no-two-account rule, this means unauthenticated or one-account proof shapes only; a bug that needs a second account is parked, not hunted); XSS needs script execution in the victim context, not reflection alone; SSRF needs internal data returned or a proven internal action, not a DNS callback; SQLi needs data extracted or an equivalent proven read, not an error or delay alone; auth bypass needs a protected action performed, not a login page passed; race needs durable mutually-exclusive state read back, not a timing window; business logic needs the unauthorized action completed, not described.

### Ledger states, false-positive memory, honest zero

- Give every ledger cell exactly one state: `TESTED-CLEAN` (what was run and why confident), `KILLED-FP` (looked like a bug, investigated, disproved), `SUSPICIOUS` (anomaly with an open lead), `VULNERABLE` (confirmed, with severity), `SKIPPED` (out of scope or not applicable, with the reason), `NOT-YET-TESTED` (the queue). Keep an open-leads section; an unresolved lead means the hunt is not finished, it is parked with its unblock condition.
- Log each test's result before the next probe, not reconstructed at the end. A test not logged will be re-run, and coverage claimed from memory is fiction.
- Keep a false-positive memory per target, separate from tested-clean: the exact artifact (key, constant, endpoint and response shape), what it looked like, the disproof, and roughly what it cost. Grep it before investigating anything familiar and before spending time on a scanner or model handed finding; the thing that fooled you once resurfaces wearing a new label. Never delete an FP entry to tidy up.
- Honest zero is a legitimate result, earned inside the run: when the ledger shows every reachable in-scope cell resolved or skipped with reason, run one bounded stuck loop before concluding (re-read the ledger, name three concrete untested vectors, research the exact stack, expand the surface once), then report 0 plainly with the coverage. The loop is bounded by the run and the user's instruction; it never becomes endless hunting, and it never justifies submitting a weak finding to have something. An abandoned lead is reported as an open lead, not dressed as a clean target.
- Before declaring a surface hardened or dead, re-verify your own setup: expired token, wrong parameter, not actually logged in, stale build. A false dead is usually the hunter's bug, not the target's strength.
- Watch for the target reacting to you: previously working requests now 403/429/timeout from your IP, uniform block pages, new CAPTCHA or step-up auth, account locked or privileges dropped. Stop the aggressive activity, confirm whether it is only you, log the trigger in the ledger, and mark anything tested while blocked as `NOT-YET-TESTED`, never tested-clean; results collected during a block are worthless. Tell the user if something visible tripped.

### Flow transitions and depth, within the run

- Analyse sequential flows, not isolated requests: map the steps in order, where tokens are issued and where they are actually validated, where IDs enter and are trusted without re-verification, and what guards each state change. For every flow ask whether a step can be skipped, replayed out of order, or fed state from another flow. The wound is usually in the transition, which single-endpoint testing never sees.
- One probe does not test a class. Before marking a class tested-clean on a surface, climb distinct techniques, not payload variants (for example injection: error, boolean, time, union or equivalent read; XSS: each reflection context, stored, DOM source-to-sink), bounded by the run's budget and the program's automation rules, and log which rungs were actually run. Stopping at the first clean probe and calling the class clean is a false negative; claiming rungs not run is slop.
- One folder per target: every artifact (findings, PoC, outputs, drafts, ledger) lives in that target's folder under `~/workspace/bug-bounty/`, never scattered in scratch. Findings carry a sequential ID and a status so later runs reuse them instead of re-deriving.
- Banned hedging, complete list: "could potentially", "may allow", "an attacker might be able to", "this could lead to", "probably vulnerable". Each one means the impact was not proven. Write proven impact in the past tense with the evidence, or keep it in the ledger as a lead.

## Expansion from the Claude-BugHunter audit (2026-12-22)

Adapted from elementalsouls/Claude-BugHunter (MIT/CC-BY): bb-methodology, triage-validation, evidence-hygiene, report-writing, regression-hunting. The 7-question gate, layer-ordering trap, never-submit list and kill-fast rotation above already came from this repo; only the non-duplicate remainder is added here. Its red-team, enterprise-identity, post-credential and CVE-exploit lanes and its payload arsenals were rejected as outside Bastian's filter.

- Body-diff rule: a bypass claim needs a response body differential, not a status code. A 200 with a byte-identical body to the baseline is not a bypass (an edge layer may have normalised the input away); a small diff must be explained (correlation ID, timestamp) before it counts. Diff baseline and test bodies side by side before claiming.
- Marker discipline beyond XSS: any injected marker (reflection, cache, parameter pollution, OOB) is a random alphanumeric string of 8+ characters with no English or protocol words, and the baseline response is searched for it first. A marker that appears naturally proves nothing. Sub-tag OOB markers per sink so a callback names the exact sink that fired.
- Statistical-sample rule for timing claims: user-enumeration, blind injection and timing side channels need at least 10 interleaved trials per group (control and test in randomised order), with mean, median and sigma reported; signal means the test mean sits at least 2 sigma above control. A single 2x outlier is network jitter, not a finding.
- Count loop results: any probe loop over a list runs in a script with per-iteration logging, and the result count is checked against the input count. A loop that silently ate iterations looks like clean coverage and is worse than no test.
- Retraction discipline: a claimed finding that fails re-reproduction is never silently dropped. Record it in the target folder as retracted with the original signal, the disproving evidence, why it looked real, and the date, and tell Bastian plainly in the same report. If a submitted finding stops reproducing, tell Bastian at once so he can decide on a pre-emptive retraction in the program thread; self-retraction reads as validation, triager-retraction reads as noise.
- Evidence capture order for state-change findings: pre-state proof, the bug itself, post-state negative (old value dead), post-state positive (new value live), and side effects (notification sent or not), captured in one sitting with numbered filenames the report references. Redact cookies, tokens and other people's data in every artifact while leaving visible the field that proves the bug; keep unredacted originals only in the target folder, share them only through the program's private thread, and after submission rotate the test account's session and password so anything shown in evidence is dead.
- Regression diff on re-hunts: when returning to a target hunted before, diff against the saved ledger and surface snapshot first (new assets, new endpoints, status flips such as 403 to 200, stack changes) and hunt the changed set before re-reading cleared surface. A status flip is a lead, not a finding; it still runs the full gate. Zero diff means move targets, not re-run the same hunt.
- Downgrade counters, stated with evidence not argument: "requires authentication" is answered by the free-account fact when true; "limited impact" by the affected count, data type or amount; "already known" or "by design" by politely asking for the report reference or the documenting page while showing the duplicate search already done; "not exploitable" by the exact response showing impact. Never argue severity the evidence does not carry.

## Additions from the cybersecurity-skills audit (2026-12-22)

Source audited read-only, no installer/script/npx run: briiirussell/cybersecurity-skills (MIT), a 42-skill catalog. The web playbook already adapted this repo on 2026-12-17 (invariants, paired evidence, actor matrix, race traps), so finding-triage, business-logic-testing, api-audit and owasp-audit mostly duplicate existing skills. Rejected: compliance/IR/forensics/red-team/cloud catalog bulk, findings.json/SARIF machinery, nuclei variant templates against live hosts, two-account defaults. Only the method below was kept.

### Variant search method: exact first, generalize one step

- After a confirmed finding, write the root cause as source, sink, missing guard. If you cannot name the guard, a grep for siblings is noise; go back to the code.
- Build the sibling pattern to match only the original first and confirm it hits the known line. Then widen one element per pass (table/function name, param name, handler style, DB API), reading every new match. Stop widening when most new matches are noise; add an exclusion for the guard instead.
- Keep positive and negative examples beside the pattern: the original and one per variant direction must match; the fixed sibling and the guard in each form must not. A pattern with no negative example is a false-positive generator.
- The original must appear in the hits; if it does not, the pattern drifted from the bug. Every other hit is a candidate with its own trace and verdict; a safe sibling never rules out the next hit, and each variant gets its own severity (an admin-only variant is not the public original).

### Coverage critic and false-positive determinations

- Before writing the round report, run a critic pass over the ledger: surfaces nobody mapped, parallel paths nobody checked (second caller of a shared handler, v1 twin of a v2 route), exclusions with no written reason. An endpoint count or "auth reviewed" is not coverage evidence; only a unit with paths checked is. Resolve or explicitly defer each gap, and say plainly when coverage is partial.
- A false-positive verdict must name the control that rules it out and where it runs (file:line or config), confirmed on every attacker-reachable path before the sink. "Looks fine", a control on a different path, or "it is internal" rules nothing out; record the determination so the next scanner hit does not restart the work.

## Additions from the cloudflare/security-audit-skill audit (2026-12-22)

Source audited read-only, no installer/script run: cloudflare/security-audit-skill (MIT), a multi-phase audit skill. Its core was already adopted above (boundary naming, coverage ledger, variant search, stated invariants, regression diff, Hunter-Skeptic-Referee as its second check). Rejected at our scale: the 120-150 agent six-phase audit, SARIF/CI machinery, unit packets and merge scripts, dependency OSV network step. Kept only the passes below, scaled to one hunter plus at most one fresh subagent per pass.

### Lifecycle pass: two flows on one stored state

- When a target stores state that grants something (session, token, grant, code, factor, identity link, cached decision, on-chain allowance/position), map each family before hunting it: where it is created, used, ended, derived/copied, and every other path to the same result. Unit-by-unit reading misses defects that need two flows to see.
- The defects are pairs: one flow ends, expires, revokes or rebinds the state while another still accepts it; a race against the end (second flow completes after the first started); an alternate path to the same result that skips the check the main path makes; a state minted for one context completing a flow for another; a reassigned identity inheriting the old one's grants. For each pair ask whether the order can be swapped and whether acceptance re-reads the end.
- Walk issue, store, transmit, consume, refresh, revoke; at every place the state is accepted, read whether the required control is actually there, including the alternate paths. One-account proof shapes only, per Bastian's filter: own session/token before and after the end event is the usual evidence.

### Entry-point peer groups: missing, only, form

- Group entry points that do the same kind of thing and build the control matrix; check outliers first. Three kinds: `missing` (peers have the control, this one does not — already our sibling rule), `only` (this one has a control its peers all lack — the peers are the finding), and `form` (authorization reads a field in one form, router/proxy/upstream reads it in another: raw vs decoded vs cleaned vs case-folded, first vs last of repeated values).
- A `form` lead is proven by building the input the two readers read differently (encoded slash or dot segment, repeated slash/header/parameter, trailing slash or dot, case) and showing authorization allows an object the caller may use while routing delivers one they may not. A difference that maps both readers to the same object for every input is not a defect; record that.
- Peers having a control is evidence of intent, not proof of requirement; a control no peer has can still be required (state change from a browser needs CSRF/origin, secret guessing needs rate limit). Verify the outlier in code first: a wrapper or middleware the map missed is not a defect.

### Candidate drop rules and primitives

- Not reasons to drop: a comment, TODO or doc calling the defect known, accepted or intended (report it and name that record; owners decide what it covers); docs giving the duty to the caller/operator when a default setting or documented example breaks it (unsafe default stays a finding); a step that is a framework/server default rather than a code line (cite the config line or its absence, name the default as the inferred step, check defaults the config does not override: CSRF exemptions, debug modes, cookie flags, CORS, admin interfaces, host checks).
- Drop only with the deciding line named: a control on the path already gives the same guarantee, only an already-trusted principal can trigger it, or the attacker already gets the same result by a designed path (name it file:line; it must be same attacker, same capability, same victim).
- Keep a primitives list beside the ledger: real weaknesses that need another defect, each with what it needs and what it would give. When two or more primitives exist, run one chain pass asking whether one supplies what another needs; a chain is proven end to end or it stays two primitives, never asserted.

### Second-pass ranking and questions for owners

- One pass misses some of what another finds. When a target is worth a second look, do not re-read everything: rank units by openness (open leads, unresolved conditions, inferred steps, dense session/token/grant code) and give the most-open third to one fresh subagent with the same brief but not the first pass's conclusions. Merge by root cause; a finding one pass confirmed and another refuted stays listed as ambiguous with both arguments.
- End every round report with a questions-for-owners list: each unresolved item as one fact an owner or triager can check, with why it decides the finding. A conditional finding is marked `holds_if` with that fact in its first sentence and discounted expectation, never dressed as confirmed. This is the needs_validation discipline made visible, not a severity.

## Additions from the cdmx-in/security-review audit (2026-12-22)

Source audited read-only, no installer/script/scanner run: cdmx-in/security-review (MIT), a scanner-orchestration audit skill. Its hostile-repo rules (guard verified by implementation, not comment claim; in-repo suppression is a claim, not a decision; known-decisions read only after verdicts) were already adopted in the gate skill, so they are not duplicated here. Rejected: installing a scanner fleet, DAST/ZAP/nuclei live scanning, compliance appendix, SARIF machinery. Only the tool-health discipline below was kept; scanners stay lead generators, never evidence.

### Scanner canary: presence is not health

- Every scanner has a mode that scans nothing and exits 0 (bad config, shallow clone, wrong path, suppression override flag renamed). Exit 0 with zero findings proves nothing until the tool has flagged a known-bad canary.
- Before trusting a scanner's clean result on a target, plant a fabricated canary in scratch (never a real credential, never inside the target tree): a format-valid fake secret, an obvious sink, a pinned known-vulnerable dependency — whichever class that tool covers — and run it with the exact flags the real scan will use, suppression overrides included. Put the suppression markers (`nosemgrep`, `#nosec`, `gitleaks:allow`) on the canary itself: a canary that still fires through its own suppressions proves the override flags work on the installed version.
- Three-state inventory per tool: OK (flagged its canary), BROKEN (present but errored or silent — record the actual error), MISS (not installed). A polite canary tests nothing: scanners allowlist documentation examples and entropy-filter repeated characters, so the fake must exercise the same rules a real hit would. Delete the canary with the scratch at the end of the run.

### Not assessed is not clean

- A surface whose covering tool is BROKEN or MISS, or that was only grep-degraded, is `NOT-YET-TESTED` / not assessed in the ledger and the round report — never "0 hits", "clean" or "no findings". State the reason in one line (tool broken with its error, no history-capable secret scanner, phase skipped) so the gap stays visible instead of reading as coverage.
- Absence from a later run proves nothing either: a finding or lead missing from a re-scan with a broken tool or narrower scope is not fixed or dead. Re-read the code before changing its state.

### Suppression files are read by hand, dismissed stays dismissed

- Concrete hiding places to open and read manually before trusting any scan of a target tree: `.gitleaks.toml` / `.gitleaksignore`, `osv-scanner.toml` ignore entries, `.semgrepignore`, `.trivyignore`, and inline markers (`nosemgrep`, `#nosec`, `gitleaks:allow`). Tally them in the findings file (files, markers, which tools were neutralised, markers read by hand) and read the code under every marker; a committed allowlist can turn real hits into "no leaks found".
- A dismissed candidate is recorded once, in the not-findings / false-positive memory with its disproof, and never stored or emitted as a finding in the ledger, findings file or report. It does not get a severity, a count, or a second life in a later round without new evidence.

## Additions from the trailofbits/skills audit (2026-12-22)

Source audited read-only, no installer/script/make run: trailofbits/skills (CC-BY-SA-4.0; techniques paraphrased in our own words with attribution). Most of it duplicates this file (fp-check ≈ Hunter-Skeptic-Referee + evidence bar, entry-point peer groups, differential/regression review, audit context ≈ coverage ledger) or is out of lane (malware, RE, mobile, dev tooling, formal proofs). Only the checks below were kept.

### Unit labels on every amount formula

- In arithmetic-heavy code (token amounts, shares, prices, fees, time), write the unit and scale beside each value before judging the formula: e.g. amount at 6 decimals of token A, price as B-per-A at 8 decimals, a plain ratio, seconds. A formula is only checked when both sides carry the same label; adding two different tokens, or a share count to an asset amount, is a lead even when the numbers look plausible.
- Price direction is part of the label: A-per-B and B-per-A are different units, and an oracle answer arrives with its own scale that the caller must convert, never assume. The same goes for a denomination helper: the name is the contract, so a converter labelled micro that applies the milli scale is wrong by construction (the Cregis class). Prove with one concrete input on the original code, identical 2x, plus a neighbouring denomination as control.
- Copied formulas inherit the source protocol's units, not this one's; "all 18 decimals" and "it is just a ratio" are claims to verify per value, since a ratio of shares to assets is not dimensionless in the way a ratio of assets to assets is.

### Triage brocards: kill reasons a triager would use

- Before drafting, run the candidate past the dismissals a triager reaches for, and answer each in the findings file: no named attacker/capability/harm; the trigger already needs the power the bug would grant; the path is never exercised by a real caller or deployment; the behaviour is what the governing standard requires; the docs describe it and warn about it; the fix would break more than the bug costs. A candidate that fails one is downgraded or dropped with that reason recorded, not argued around.
- Two nuances keep this honest: a project that promises stricter behaviour than the standard, then breaks its own promise, is still a finding; and documented misuse by a downstream integrator is a finding against the integrator, not the library. Strip any CVE id or CVSS score from your own reasoning too — the technical description alone must carry the claim.

### Spec against code, requirement by requirement

- When a whitepaper, spec or README states guarantees, split it into single checkable requirements and trace each one to where it is enforced, on every path, including modifiers, base classes, middleware and callers that check first. Verdicts: holds, holds only on the paths anyone would test (usually the real finding), contradicted, absent, or too vague to check.
- An "absent" verdict is only as good as the search record behind it: list the patterns tried and where, because enforcement often lives outside the file you expected. Also run the reverse direction once: behaviour the code has that no document mentions is invisible to a requirements-driven pass.
- Severity follows consequence, not distance from the text: a rounding step that bleeds a pool outranks a requirement met by different means than the document describes, and drift with no behavioural effect is a docs note, not a report.

### Insecure defaults and sharp edges as leads

- Grep the defaulting shapes, then trace each hit before believing it: a secret that falls back to a literal when the env var is missing, seeded or well-known credentials, a switch whose missing value means auth off, permissive access defaults (public ACL, world-writable mode, wildcard CORS), debug output shipped enabled. A hit in tests, fixtures or examples is not a finding unless that config reaches a deployment; say which.
- Probe the edge values of security parameters: what 0, empty, null and -1 mean for lifetimes, attempt limits, timeouts and keys — "never expires" and "accept everything" hide there. Same for caller-chosen algorithm/mode parameters and unvalidated constructor options: a safe default does not protect a caller who can override it with a weak value the code accepts silently.
- Silent failure is the tell: verification that returns success on malformed input or a missing key, parse errors replaced by a default, a boolean result callers can ignore. Each is a lead until the reachable path and impact are proven; documented-but-dangerous stays a lead only when the default or the documented example is what breaks.
