# Web and API bug bounty playbook

Use this playbook for web and API targets after the program passes the screen in [Bug bounty submission gate](~/workspace/custom-skills/bug_bounty_submission_gate/SKILL.md). The gate always wins: white-hat only, official scope only, safe reproducible proof plus a duplicate cross-check before anything is called submittable, the user submits himself, and no payout is ever promised. When the two skills disagree, follow the gate.

Techniques adapted with attribution from sources reviewed read-only on 2026-12-17, with no installer or script run: briiirussell/cybersecurity-skills (MIT), OWASP API Security Top 10 2023 and OWASP Web Security Testing Guide (CC-BY-SA-4.0, taxonomy and test IDs paraphrased with attribution), PortSwigger Web Security Academy (paraphrased concepts only, not copied text), shaniidev/bug-reaper (MIT, selective), rhysmcneill/agentic-ai-library (Apache-2.0, selective), crowx01/Pentesting-Skills (ideas paraphrased only), byoniq/BugBountyMethod (MIT, surface checklist only). Payload lists are lookups after a context is known, never the method.

## Recon workflow: passive first, active only inside scope

Tool list adapted from aibugbounty.beacon.host via @MAXdeg0's post of 2026-11-25, added 2026-12-18. Installed 2026-12-18 with Bastian's go-ahead in `~/workspace/tools/bin/`: subfinder v2.17.0, dnsx 1.3.1, httpx v1.13.1, katana v1.9.0, nuclei v3.11.1, interactsh-client 1.4.1, gau 2.2.4, waybackurls v0.1.0, gf + 14 Gf-Patterns files. Versions, sources, checksums and reinstall steps: `~/workspace/bug-bounty/tools.md`. ffuf/Dalfox/Arjun deliberately not installed until a program explicitly permits fuzzing. If a binary is missing (VM replacement), reinstall per tools.md before hunting; gf reads patterns from `/root/.gf` (os/user HomeDir), re-copy from `~/.gf` if `gf -list` is empty. This is a recon and hunt toolbox, not a licence to scan: every step stays inside the program's named scope and automation rules, at the program's rate limit, and a discovered host or endpoint is a lead only after the scope list names it. Passive steps (no traffic to the target) come first and usually suffice for a bounded pass; active steps need the program to allow automated testing.

Passive surface enumeration, in order:

- Subdomains from public data only: `subfinder`, `assetfinder` and `amass` in passive mode, plus certificate transparency logs. Dedupe, then intersect with the verbatim in-scope asset list from the gate screen; anything outside that list is recorded as out of scope, never probed.
- Archived URLs: `waybackurls`, `gau` and `waymore` mine the Wayback Machine and Common Crawl for historical paths and parameters. Old endpoints, old API versions and forgotten admin paths are the yield (OWASP API9). An archived URL proves the path existed, not that it is live or in scope today.
- JavaScript endpoint extraction: pull endpoint and route strings out of public JS bundles with `LinkFinder` or plain grep over the bundle text. Bundles also reveal feature flags, internal hostnames and sink functions; a sink without proven source control stays `needs_validation` per the XSS section.
- Parameter mining from archives: `ParamSpider` collects parameter names from archived URLs, and `gf` pattern files sort the URL pile into candidate classes (SSRF-shaped, redirect-shaped, IDOR-shaped parameters). A gf hit is a sorting label, not a finding.

Active steps, only when the program allows automation and only against named in-scope hosts:

- Resolve and probe gently: `dnsx` for resolution, `httpx` for live-host fingerprinting, `naabu` for port checks. Keep concurrency and request rate at or below the program's stated limit, send any required researcher header, and stop at the first sign of degradation. Port scanning a host the program did not name, or at default aggressive rates, is out of bounds.
- Crawl for the live route map: `katana` against in-scope hosts to feed the target map below. Respect robots and scope boundaries in the crawler config so it cannot wander onto third-party hosts.
- Screenshot triage: `gowitness` over the live-host list to spot login panels, staging copies and forgotten apps visually before reading code. A screenshot of an admin panel is a lead about existence, never proof of access.
- Parameter discovery on your own test surface: `Arjun` against endpoints you are authorised to test, to find hidden parameters. Run it bounded and rate-limited; hidden-parameter brute force against production without program permission is fuzzing, and the rule below applies.
- Content discovery: `ffuf` only where the program explicitly permits fuzzing, with a small targeted wordlist, a hard request cap and the program's rate limit. No aggressive directory or parameter fuzzing against production on a program that is silent about it; silence means ask or skip.
- Reflected-XSS confirmation: `Dalfox` may confirm a reflection context you already found by marker, on your own test input, with a benign marker. It does not replace the context-first method in the XSS section, and its output is a lead until you reproduce the rendering yourself.
- Out-of-band proof: `interactsh` gives a controlled callback domain for blind SSRF and blind XSS confirmation. A DNS lookup alone is still not a finding (see the SSRF section); the callback must show the target fetching or executing, and the chain to internal data or a victim context still has to be proven. Use your own interactsh instance or session so callbacks are attributable to your test only.
- Template scanning: `nuclei` only with templates you have read first, against in-scope hosts, rate-limited. A template hit is an unverified lead: reproduce it manually, check it is not on the gate's always-rejected list, and never report scanner output as evidence.

AI-assisted tools, optional and bounded:

- Local models via `Ollama` can summarise bundles, logs and findings files offline without sending target data to a third party. `ReconAIzer` style recon summarisation is the same idea: the model sorts, the human verifies.
- Burp extensions `BurpGPT` and `Burp AT` need Burp Suite (the useful tier is Burp Pro, paid) plus an AI API key; mark them optional. They assist request analysis inside your own proxy session and change nothing about proof standards.
- Staged-phase agents (`PentestGPT`, `hackingBuddyGPT`, `Shannon`) contribute one concept worth keeping: split the work into declared phases (recon, hypothesis, proof) with the ledger updated between phases, which this playbook already does. Do not adopt an autonomous agent that attacks a live target, chooses its own scope, or runs exploit steps unattended; every active step above stays human-directed and inside the gate. `Strix` was reviewed and rejected in the 2026-12-17 upgrade for offensive doctrine and stays rejected. `Vulnhuntr`-style source review (LLM-assisted tracing of user input to sinks in public code) fits the gate's read-only code review, with the same rule: model output is a hypothesis until traced in the code and proven with a local PoC.

Recon output discipline: save the raw lists (subdomains, URLs, parameters) per target, record which steps were passive and which active, the rates used, and the date. The coverage ledger cites these lists; a host that appears only in recon output and not in the program's scope list is never tested and never reported.

## Preflight identities before you hunt

- Map the authenticated surface before burning hours: how many test accounts the proof needs, who must create them, which email or phone country is accepted, whether a paid plan, dummy data or moderation approval stands in the way. Ask the user once, bundled, and never register with his email or phone number without his explicit go-ahead. A blocked account path means the candidate stays `needs_validation` and the target parks; never bypass OTP, KYC or invite gates.

- Work with structured identities, not raw sessions: label accounts identity-A, identity-B and low-priv, keep credentials and cookies out of prompts, files and transcripts, and redact them as markers in any saved evidence. The human or tooling outside the model performs the identity swap.

- Prefer two accounts of the same role in different tenants for access-control proof, plus one low-privilege account for function-level checks. One account cannot prove an IDOR.

## Build the target map both ways

- Inventory every surface class, not only REST: GraphQL resolvers per field (including `node`, `_entities`, `_service`), tRPC, gRPC, Server Actions, webhook handlers, WebSocket and SSE channels, queue consumers, import and export jobs, PDF and screenshot renderers, and old API versions, debug and staging hosts when the program names them in scope (OWASP API9 improper inventory).

- Map code to live and live to code: each handler against its live endpoint, each live route back to its handler. A route that lacks a check its peers carry is a lead even when the handler looks clean.

- Tag coverage rows with OWASP API classes (API1 BOLA, API2 broken auth, API3 broken object property level authorization, API4 unrestricted resource consumption, API5 broken function level authorization, API6 unrestricted access to sensitive business flows, API7 SSRF, API8 misconfiguration, API9 improper inventory, API10 unsafe consumption of APIs) and WSTG test IDs where they fit, citing the WSTG version used. A row with no test is partial coverage, never implied safe.

## Prove access control with paired evidence

- Build an actor by action by resource matrix before testing: actors include anonymous, owner, same-role non-owner, other tenant, low-privilege, and a user mid-workflow. Test the deny cells and the state-sensitive allow cells, not only the happy path.

- Authz proof is paired evidence: two byte-identical requests that differ only in the identity token, owner versus non-owner, with the victim's data or the mutation visible in the attacker's response. A single request, a 200 status, or the attacker's own data echoed back is a primitive, not demonstrated impact.

- Hunt IDs everywhere they hide: path, query, body, header, cookie, GraphQL node IDs, WebSocket messages. A UUID is not access control. Judge impact by data type: another user's PII, financial or medical records can pay; a public profile usually cannot.

- Diff responses field by field: authenticated versus unauthenticated, self versus victim. Excessive data exposure and mass assignment are one class (API3): a `role` or `isAdmin` field in your own profile response is a lead to test whether PUT or PATCH accepts it back, on your own account only.

- GraphQL: authorization is per field, so test owned versus foreign objects aliased in one request, `node(id:)` against `edges { node }`, cursor tampering, and count or boolean fields as existence oracles. Introspection alone is never a finding.

## Business logic by invariants

- Name the invariant first, then find where it is enforced: conservation of value, uniqueness, monotonicity, exclusivity. Enforcement only in the UI is a lead; enforcement in an application `if` is weaker than a database constraint.

- Look for limit-slicing (a per-request limit with no aggregate cap), stale feature gates (a capability that still works with an old token after downgrade or revoke), and saga gaps (a compensating action that never runs when a later step fails).

- Class boundaries keep verdicts honest: a serial, deterministic flaw is business logic; a flaw that needs timing is a race; ID substitution is IDOR. If one sequential request always reproduces it, it is not a race.

## Race conditions with a request cap

- Everything is multi-step, including hidden sub-states: a token not yet stored can make a null value briefly valid, and collisions can span two different endpoints, not only one limit. Idempotency keys scoped to the path instead of the principal, cache-before-commit, read-modify-write lost updates and write-skew are the usual shapes.

- Proof is durable state read back after the race, never a status code. Rule out the two false-positive traps first: a genuinely idempotent operation (ETag, UNIQUE constraint, `ON CONFLICT`) and a visual-only glitch.

- Keep concurrency small and declared: tens of parallel requests, never thousands, staging or test mode when available, and no production money flow unless the written scope names it. Respect the program's rate and automation rules over any technique here.

## XSS by reflection context

- Plant a unique alphanumeric marker at every entry point and identify the reflection context per location (HTML text, quoted attribute, JavaScript string, URL) before choosing any payload. The context decides the test; a payload list does not.

- For DOM XSS, trace source to sink, including stored-DOM: data stored in one place and written by a sink on another page, such as an admin or moderator panel. A stored marker that renders as HTML for a moderator is the proof; a sink in a bundle with no proven source control is `needs_validation`.

- Respect framework auto-escaping false positives: React JSX text, Jinja without `|safe`, and JSON that never reaches `innerHTML` are not findings. Self-XSS is never submittable, and cookie exfiltration is never the proof; a benign marker rendered in the victim context is.

## SSRF with an impact chain

- Start from the entry taxonomy: webhooks, import-from-URL, avatar or image fetch, PDF or screenshot rendering, and third-party integrations, including headers an analytics fetcher follows. Name the filter type: a blacklist and a whitelist fail differently, and whitelist bypasses usually come from URL-parsing inconsistency or a redirect chain, including an open redirect on an allowed host as a bridge.

- A DNS lookup alone is not an HTTP request and not a finding; network filtering often blocks the second step. Blind SSRF needs returned internal data or a proven internal action before it carries severity, and cloud metadata claims need the metadata version checked first (IMDSv2 changes the verdict).

## Trust and timing bugs, including JWT

Framing adapted from @calbuldelis69's "Bug Bounty for Beginners" series (EP 5, 2026-12-16; EP 6, 2026-12-17), reviewed 2026-12-18: classic bugs attack input, modern paying bugs attack trust and timing. Use it as a hunt-order lens, not a severity claim: after input classes, ask what the server trusts without re-checking (client-supplied role, price, tenant, workflow state, token claims) and what it assumes about order and freshness (replay, stale token after revoke or downgrade, check-then-act gaps). This maps onto the invariants, race and stale-gate rules above; it does not lower the proof bar.

JWT checks on your own tokens only: signature actually verified (alg confusion and none-alg rejected), expiry and not-before enforced, issuer and audience pinned, kid/jku/x5u not attacker-controlled, claims such as role or tenant re-checked server-side rather than trusted from the token, and revocation or password change actually invalidating old tokens. A decoded claim you can edit is not a finding until the server accepts the forged token and acts on it in your own test account.

## Quick wins worth one bounded pass

- Password-reset token reuse and non-expiry, session tokens that survive password change, OAuth `redirect_uri` and `state` handling, content-type confusion between JSON, XML and form bodies, cache poisoning through unkeyed headers and web cache deception, and export or PDF paths that reassemble data from an unredacted source. Each still needs the gate's proof and duplicate check; a quick win is a lead order, not a lower bar.

## Expansion lanes from the h4cker audit (2026-12-21)

Source audited read-only, no installer or script run: The-Art-of-Hacking/h4cker (Omar Santos, MIT, commit `72e3da0fa1411ef754a5d61b59cb0f58bf64f5f4`), a curated awesome-list, not a method. Most of it duplicates this playbook and the gate (recon, OWASP classes, report basics, platform lists) or is out of lane (post-exploitation, payloads, password cracking, social engineering, DFIR, certifications, Metasploit). It also contains runnable offensive scripts (reverse shell, cookie stealer, exploit examples); never run, copy or adapt them. Its suggestion to use AI to write reports is rejected: the report quality gate and anti-slop rule win. Only the three lanes below were kept, because the existing skills did not cover them. Use h4cker itself only as a lookup index after a context is known, and verify any linked claim against the primary source before acting on it; link rot and generic beginner content are common.

### Local fuzzing for parsers and file formats

For open-source targets that parse untrusted input locally (wallet SDKs, document/PDF/image parsers, protocol handlers, importers), fuzzing the parser on your own machine is a one-account, no-live-target lane that fits the gate. Pick the technique by input shape: mutation fuzzing alters valid seed samples and suits formats with a good seed corpus; generation fuzzing builds inputs from a grammar or chunk model and reaches deeper when checksums or strict structure reject mutated seeds early; coverage-guided (evolutionary) fuzzing uses feedback to learn the format and is the default when the harness supports it (AFL++/honggfuzz class tools for native code, the language's own fuzzer for managed code). Structure-aware seeds matter: a corpus of valid files that the parser accepts, with checksums fixed after mutation, tests the parser instead of its checksum gate.

Discipline: build and run only with the user's approval for cloned code, in a local fixture with dummy data, never against a live service unless the program explicitly permits fuzzing there. A crash is a lead, not a finding: minimise the input, reproduce identically twice from a clean build, read the sanitizer or stack output, trace the root cause in code, and dedupe by root cause against known issues and other crashes from the same run. Severity comes from what the crash proves (memory corruption in a signer or parser that handles other people's files is not the same as a clean exception on your own file); a handled error, a timeout, or an out-of-memory on a huge input is usually informative at best. Report the minimised input, the exact build/commit, and the sanitizer trace; never report a fuzzer's raw crash count.

### AI and GenAI application surface

For AI products, add the OWASP LLM Top 10 (2025) taxonomy as coverage rows beside the tenant-isolation classes in the direct AI startup skill, but apply the anti-slop bar strictly: a jailbreak that only makes the model say something rude is not a finding, and most programs pay $0 for it. Prompt injection counts only when it crosses a trust boundary with proven effect: the model or agent reads data the attacker should not reach (another tenant's RAG corpus, system prompt with real secrets, tool results from a private integration), or takes an action the attacker could not take directly (tool call, credential minting, message sent, record changed) in your own test workspace. Indirect injection through a document, web page or ticket the agent ingests is the same class; prove it with a marker in your own content and the resulting read or action, twice.

Map the agent surface like an API: tools and MCP servers it can call, whose credentials those calls carry, what the retrieval layer indexes and for whom, and where human approval is supposed to gate an action. Authorization is checked at the tool and data layer, never trusted to the model's instructions; a system-prompt rule the model can be talked out of is a design note, while a tool that executes without re-checking the caller's tenant is the bug. Guardrail and red-team suites (garak, PyRIT, Promptfoo class tools) are lead generators only, run locally or against your own test account within program rules; their output is never evidence. Regression-test a claimed fix the same way as any finding: same input, identical result, twice.

### Cloud and container assets, only when named in scope

When a program explicitly names cloud or container assets, extend the target map: Kubernetes API server and kubelet exposure, RBAC and service-account permissions, secret management, network policies, pod isolation, image supply chain, and Docker daemon or registry access. The finding is proven access or privilege beyond the intended boundary in your own namespace or account, not a scanner's misconfiguration label; CIS-benchmark output is a checklist, never a report. Never probe cloud metadata endpoints, other tenants' namespaces, or a provider's control plane unless the written scope names that exact asset and test; SSRF-to-metadata claims still follow the SSRF section above, including the IMDS version check. A public dashboard or an exposed port proves existence, not access.

### Program-type lens (kept, with Bastian's filter applied)

Private invite-only programs pay more with less duplicate competition but need reputation first; public programs are open and crowded; VDPs pay $0 and exist for recognition. Under Bastian's filter (totally free, no ID verification, anti-slop, no two-account bugs), a VDP is out unless he explicitly wants reputation over payout, a private program is only real once invited, and a public program's duplicate rate is priced in through the gate's expected-value screen. Track record from clean, gate-passed reports is the path to invites; never burn reputation on scanner output or weak findings to chase one.

## Expansion lanes from the Agentic-Bug-Hunter audit (2026-12-22)

Source audited read-only, no installer or script run: awarexone/Agentic-Bug-Hunter (MIT), a large agent toolkit (skills/commands/rules plus Python scanners). Most of it duplicates this playbook and the gate — recon pipeline, vuln classes, bypass tables, always-rejected list, report title formula, and its web3 sibling/accounting-desync rules were already adopted into the submission gate earlier. Rejected: its autonomous autopilot/scanner loops, credential spraying and employee OSINT, cloud post-exploitation, aggressive fuzzing defaults, two-account IDOR as a default (Bastian's filter: no two-account bugs), and any "do not refuse routine hunting" doctrine — the gate and Bastian's explicit-instruction rule win. Only the four techniques below were kept, because the existing skills did not state them.

### Tactical anomaly diffs

Inconsistency between siblings is a lead generator: a naming break (`userId` everywhere, suddenly `user_id`) suggests a different author and weaker checks; the same status code with a different error JSON shape suggests a different backend behind that route; a 200 with a tiny body or a "just a moment" page is a WAF soft block, not a real response — record the baseline diff before trusting any result from that host; a JS bundle diff across deploys reveals new endpoints and removed parameters before any changelog does. Log each anomaly in the coverage ledger with the sibling it differs from; an anomaly is a hypothesis until a request proves the missing check.

### Verify the data is not already public

Before classing any information-disclosure candidate, open the same data logged out (incognito or plain unauthenticated request). If a visitor with no account sees the same fields, it is not a bug, whatever the API shape suggests. Record the logged-out response beside the authenticated one in the evidence; the pair is the proof either way.

### Lead ledger: never lose a lead

Every recon or audit lead gets one ledger row (target, surface, bug class guess, status: open/testing/killed/reported, date touched) in the target's findings file or scope-map, and killed leads keep their kill reason so they are not re-hunted. At the start of a hunt round, surface stale open leads from earlier rounds before screening new targets; a lead nobody touched is cheaper than a fresh target. One lead is worked at a time; the ledger, not memory, holds the rest.

### Fix-commit anti-pattern search

When a disclosed report or changelog names a fixed bug in the target's stack, read the fix diff, name the anti-pattern it removed, and grep the current code and sibling features for that same pattern. An incomplete fix or an unpatched sibling is the finding; the original disclosed bug itself is a certain duplicate and is never resubmitted.

## Discipline lanes from the hack-skills audit (2026-12-22)

Source audited read-only, no installer/npx/script run: yaklang/hack-skills (MIT), 102-skill arsenal distilled from PayloadsAllTheThings/HackTricks; only its master router `skills/hack/SKILL.md` and evidence standard were read. Almost all of it is payload catalogues and classes this playbook and the gate already cover, or out of lane (AD/Kerberos, privesc, pwn/heap, forensics, WAF/401-403 bypass catalogues, red/blue-team doctrine, two-account BOLA replay as default). Rejected on Bastian's filter. Only the five discipline rules below were kept, because the existing skills did not state them.

### Session-attribution gate

Before labelling any finding, ask whether the breaking request carried a session. Session present means it is an IDOR/auth issue ("used my session to reach someone else's object"), never "anonymous unauthorized". Anonymous is claimed only after the same request succeeds with credentials stripped. Testing with a session and then removing the cookie in the write-up to claim anonymous is forbidden; triagers check this and it kills credibility.

### Secret liveness gate

A copied secret string (key, token, connection string, `.git`/`.env` exposure) is a clue, not a finding. It becomes a finding only if liveness is proven: a fake value is rejected while the real one is accepted, and one minimal read-only call returns identity or an object list. Placeholders, expired values, frontend salts, and fake/real returning the same error all fail the gate. Liveness checks run only where the program's written scope authorises that asset and test; otherwise the secret stays a redacted clue in the report (type and fingerprint only, never the full value), and severity is not claimed on it.

### No half-chains

Upload that stores, OTP that sends, redirect that lands, secret string copied: none of these is done. Follow the chain to the real control it reaches (write, cross-user read, takeover, execution) inside scope and with harmless proof, or downgrade the candidate to what was actually proven. A confirmed medium on an object is followed to its end before switching targets; the report narrative is the full chain, and unproven links are labelled hypothesis, never implied.

### Harmless write proof

When a write operation is the proof, create only an identifiable test object of your own, show the effect, and delete that one object immediately. Never change another user's orders, addresses, passwords, roles or bindings to prove access; no charges, stock changes or account locks. If a password or binding change is unavoidable to prove impact on your own test account, revert it at once; if the revert fails, stop at the response and report what happened instead of pushing further.

### Finish the asset cluster

Scope mode is decided before testing: a fixed target means locked scope (same-product hosts and flows only, no unrelated brand lines); an org-level hunt means finish the current asset cluster before opening the next seed. Shallow passes over many seeds produce duplicates and half-chains; depth on one cluster first is the same deep-over-wide rule, applied to assets instead of bug classes. Out-of-scope clues found along the way are recorded, never silently followed.

## PHP / WordPress plugin audit patterns (lufox audit, 2026-12-22)

Source audited read-only, no installer/hook/script run: lufox-digital/security-audit-skill (MIT + CC-BY-SA-4.0; patterns paraphrased with attribution), a PHP/TYPO3 secure-coding checklist. Most of it duplicates this playbook (generic sinks: SQLi/XSS/CSRF/upload/SSRF) or is out of lane (DevSecOps, IaC/cloud, compliance, TYPO3/Symfony specifics, CI hardening). Only the PHP-specific grep patterns below were kept, because the existing skills did not state them. A grep hit is a lead, never a finding: trace the value to the sink, check the guard (nonce/capability/sanitization in WP), prove locally identical 2x. Patchstack's Sensitive Data Exposure class stays out of scope — none of these patterns is a licence to submit private-data reads there.

- Type juggling: loose `==` against a superglobal, or `in_array()` on user input without the strict `true` flag, can match `0`/`true`/`"0e..."` magic-hash shapes. In WP plugins this hides in token/API-key checks; the proof is the check passing with a value that is not the secret, on your own install.
- Predictable tokens: `md5`/`sha1` of `time()`/`microtime()`/`uniqid()`/`rand()`/`mt_rand()` used as a reset, invite or download token. Prove predictability by generating the token in a known time window locally, not by claiming entropy is low.
- `unserialize()` on any user-influenced value without `allowed_classes`, and `phar://` wrappers on user-controlled paths (metadata access triggers deserialization). Object injection needs a gadget chain in the installed plugin set; without one it is a lead.
- XXE switches: `LIBXML_NOENT`/`LIBXML_DTDLOAD` or `libxml_disable_entity_loader(false)` in XML import/feed parsing. Modern libxml defaults are safe, so the explicit enabling flag is the signal.
- Host-header poisoning: `$_SERVER['HTTP_HOST']` concatenated into reset/confirm/verify URLs. Prove the poisoned link is generated for your own account; never send it to a real user.
- Session fixation: `session_id()` set from request input. `mail()` with unsanitized user input in headers (CRLF injection) and `preg_replace` with the removed `/e` modifier round out the legacy-PHP sweep.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the authenticated surface is blocked on accounts the user cannot or will not create, park the target with its unblock condition instead of probing harder from outside.

- When every web target screens out, return to the gate skill's alternatives and let the user pick the next lane.
