# pumdoctrine-lab — measured governance facts

**pumdoctrine.com · 2 December 2026 · updated 4 December 2026**

A governed intelligence layer: machine-readable laws, a signed record of actions, and an
evidence-bearing memory. Every claim here is dated and tagged. No capability is listed
unless it was measured, and the limits are listed beside the results.

**Tags.** **[M]** measured (run, output captured) · **[D]** documented in the record ·
**[U]** unknown or not yet done.
**Scope.** pumdoctrine-lab is a separate project from pumdoctrine; only this tree is
described here.

---

## A · What pumdoctrine-lab is

pumdoctrine-lab is the governance generation of a private AI research realm. It carries
machine-readable laws, a hash-chained and signed record of automated actions, a memory
fabric where nothing is true by default, and a set of enforcement loops that check all of
the above on a clock. The served model is a replaceable channel; the governance, the
memory and the record are the persistent part.

The question it is built to answer is operational, not rhetorical: *how would anyone know
if this system quietly stopped telling the truth?* The answer is structural — claims carry
their origin, actions leave a signed record, corrections are appended, and limits are
published next to the results.

---

## B · The 60-second version

- **33 / 33** Pillars pass a mechanical gate; every check has a sabotage case proving it
  can fail **[M 2026-12-02]**.
- **Five watch layers** plus a recoverability watch, each on its own clock: enforcer 9/9,
  watchdog 11/11, lock clear **[M 2026-12-02]**.
- **1,337 tests pass, 0 fail, 9 skipped** in the lab suite **[M 2026-12-02]**.
- **Identity is a principal** — tenant + subject — and memory is scoped to it: 35/35
  adversarial tests pass after remediation **[M 2026-12-02]**.
- **Governance coverage 40/40**: the eight identity files sit under five instruments
  **[M 2026-12-02]**.
- **70,275 audit entries and 5,456 receipts** in the lab chain, both verifying
  **[M 2026-12-02]**; the current counts are 83,546 / 6,502 below.
- **Published failures:** a suite-wide mutation score of 0.167 is the recorded top
  weakness **[M 2026-09-18]**.
- **No external audit** has been performed **[D]**.

---

## B2 · What it is now — the governed gateway (added 3 December 2026)

- **Invite-only onboarding.** No public signup. An operator-issued, one-use, 72-hour
  invite sets a password and lands on the welcome page; the account page then holds
  Password · API Keys · Admin credentials (owner only). **[M 2026-12-03]**
- **Account is the owner hub.** A fresh owner can create, rotate, revoke and recover admin
  keys, configure and test the upstream, and manage users, quotas, tenants and receipts
  from the portal. **[M 2026-12-03]**
- **Admin credentials** are a separate class: create / rotate (grace) / revoke (last-key
  guard) / recover (one-time codes); hashed at rest, shown once, gated by owner + step-up
  + CSRF. **[M 2026-12-03]**
- **Console consumes credentials.** Connect & API saves and tests the upstream; it points
  to Account → Admin credentials for creation and carries no creation control. **[M 2026-12-03]**
- **Flash-only model policy.** `PUMCORE_MODELS=deepseek-flash` is the single allowlist.
  `/v1/models` returns only flash; a request for `deepseek-v4-pro` returns **400**
  `model not allowed` and is audited as `model_denied`. The semantic cache and the
  upstream prompt cache are unchanged. **[M 2026-12-03]**
- **Evaluator path.** invite → key → first call **200** → `verify-online.sh`
  **EVIDENCE VERIFIED**; the invite, welcome and console link to the facts, guide and
  verifier. **[M 2026-12-03]**
- **Public verification, discoverable.** The welcome page, the console and the invite link
  to the facts, the evaluation guide and `verify-online.sh`; the verifier re-downloads
  every file rather than trusting a cache. **[M 2026-12-03]**
- **Evaluator package.** Final Evaluation Licence (final-form draft), Data Handling &
  Retention Notice, Security Contact, Vulnerability Disclosure Policy, `security.txt`,
  Evaluation Support. **[M 2026-12-03]**
- **Current numbers.** 95 routes (26 admin) · 185 tools · 111 modules · 185 test files ·
  83,546 audit entries · 6,502 receipts. **[M 2026-12-04]**
- **Trial and quotas, as they run now.** 14 days · 200 requests · $1.00 included usage;
  80% and 95% warnings; a hard 429 at 100% that states what happened, when it resets, and
  what to do; a visible usage-card banner; the operator can raise the limit.
  **[M 2026-12-03]**
- **Known limits (published with the wins).** No external audit; the public proof is
  sample-only; no SLA; the gateway evaluation licence is a final-form draft for counsel
  (governing law, entity and liability open); G1 team/tenant budget aggregation is not
  implemented; Stripe/billing is not implemented. The full lab suite was not re-run after
  the last gateway change (the affected 194 tests passed); the bootstrap admin key is
  plaintext until rotated. **[D/UNKNOWN]**

---

## B3 · Current state (3 December 2026)

Everything below was added or measured **after** the B2 publish; the 2 December facts
above are kept, not rewritten.

- **Invite-only onboarding.** No public signup. An operator-issued, one-use, 72-hour
  invite sets a password and lands on `/welcome`; the account page is the hub: Password ·
  API Keys · Admin credentials (owner only). **[M 2026-12-03]**
- **The trial is real and bounded.** 14 days · 200 requests · $1.00 of included usage — an
  allowance, not a charge. Soft warnings at 80% and 95%; a hard 429 at 100% that states
  what happened, when it resets (and, if earlier, when the trial ends), and what to do
  next. **[M 2026-12-03]**
- **API keys are per user.** Created in Account, hashed at rest, shown once, revocable; a
  usage card shows the current period. **[M 2026-12-03]**
- **Quotas run before the upstream call.** Reserve/settle per scope; 80/95/100; the 429
  carries `X-Quota-Reset` and a self-explaining body; the operator can raise the limit.
  **[M 2026-12-03]**
- **The admin portal is owner-only.** `/admin` returns 403 for a non-owner; users,
  tenants, quotas and receipts are managed there; the operator card/JS is not shipped to
  a non-owner. **[M 2026-12-03]**
- **Admin credentials are a separate class.** Account → Admin credentials: create, rotate
  (grace), revoke (last-key guard), recover (one-time codes); hashed at rest, shown once,
  gated by owner + step-up + CSRF. **[M 2026-12-03]**
- **The evaluator path is measured.** invite → key → first call 200 → `verify-online.sh`
  EVIDENCE VERIFIED; the invite, welcome and console link to the facts, guide and
  verifier. **[M 2026-12-03]**
- **Public verification is discoverable from the product.** The welcome page, the console
  and the invite all link to the public facts, the evaluation guide and
  `verify-online.sh`; the verifier re-downloads every file rather than trusting a cache.
  **[M 2026-12-03]**
- **The model policy is flash-only and enforced** (see B2). **[M 2026-12-03]**
- **Fresh counts (current).** 95 routes (26 admin) · 185 tools · 111 modules · 185 test
  files · 83,546 audit entries · 6,502 receipts. **[M 2026-12-04]**
- **Known limitations, published beside the wins:** no external audit; the public proof
  is sample-only; no SLA; the gateway evaluation licence is a final-form draft (governing
  law, entity and liability open); G1 team/tenant budget aggregation is not implemented;
  Stripe/billing is not implemented. **[D]**

---

## C · Governance in numbers (historical baseline, 2 December 2026)

| Measure | Value | Tag |
|---|---|---|
| Lab suite | 1,337 passed / 0 failed / 9 skipped | [M 2026-12-02] |
| Pillars gate (33-point constitution) | 33 / 33 — 31 test-backed, 2 instrument-backed (18, 28) | [M 2026-12-02] |
| Enforcer / watchdog | 9 / 9 · 11 / 11 green; lock clear | [M 2026-12-02] |
| Governance coverage | 40 / 40 (8 identity files × 5 instruments) | [M 2026-12-02] |
| Adversarial identity battery | 35 / 35 (28/35 before remediation) | [M 2026-12-02] |
| Audit entries / receipts | 70,275 / 5,456 | [M 2026-12-02] |
| Memory fabric | 234 rows · 42,084 events · 16,854 uses | [M 2026-12-02] |
| Tools / modules / test files | 181 / 107 / 178 | [M 2026-12-02] |
| Backup set | 170 files + 8 keys · data and code | [M 2026-12-02] |
| API routes | 55 | [M 2026-12-02] |
| Release | v2026.12.02-dstar | [M 2026-12-02] |

The current figures (4 December) are 95 routes, 185 tools, 111 modules, 185 test files,
83,546 audit entries and 6,502 receipts **[M 2026-12-04]**.

---

## D · Five-layer watch stack

| Layer | Function | Cadence | Status |
|---|---|---|---|
| 1 · Guard | Lab code cannot run outside the guarded runner | every process | working [M] |
| 2 · Lock | On red, the lab stops accepting work; only the watcher clears it, after a green re-check | on failure | clear [M] |
| 3 · Seal | A short fingerprint of the governance set, written down by the owner | on demand | 21 parts [M] |
| 4 · Enforcer | Runs the pillar gate, both chains, the mirror check and the gate tests; records every run | every 15 min | 9 / 9 [M 2026-12-02] |
| 5 · Watchdog | Does not trust the enforcer; re-derives liveness from system, record and chain | every 10 min | 11 / 11 [M 2026-12-02] |
| 6 · Backup watch | Separate and non-blocking: a stale backup alarms, it never freezes the workspace | every 2 h | 7 / 7 [M] |

On 1 December 2026 the stack was red and the lab was locked: a rule file and a core module
had changed after the fingerprint was taken. The owner re-took the fingerprint, re-signed
the seal, and the **watchdog itself** cleared the lock — not the operator and not the
blocked process **[M 2026-12-02]**.

---

## E · Memory and principal model

Since 2 December 2026 memory is scoped to a **principal**: `tenant-<id>/<subject>`,
resolved from the credential. The credential authenticates; it no longer is the storage
identity [D].

| Property | Result | Tag |
|---|---|---|
| Two identities in one tenant | different scopes; neither can read the other | [M 2026-12-02] |
| Two subjects in one tenant | different scopes; neither can read the other | [M 2026-12-02] |
| Two tenants | different scopes; no cross-tenant read, not even the tenant root | [M 2026-12-02] |
| Disabled subject or tenant | refused at resolution, scope and authorization (403) | [M 2026-12-02] |
| Prefix attacks | lookalike, other subject, other tenant, dot-dot: refused | [M 2026-12-02] |
| Rotation | new key rebound to the same principal; old key dies; previous file kept | [M 2026-12-02] |
| Restore | verifies every row, every chain, and every scope against the principal store | [M 2026-12-02] |
| Admin | a chat key is not an admin key; measured 401 / 200 | [M 2026-12-02] |

---

## F · Validation battery

A 35-test adversarial battery was written against the identity system and run against the
implemented code. It found six failures; all six were fixed and re-proven.

| Run | Result |
|---|---|
| Before remediation | 28 / 35 |
| After remediation | 35 / 35 [M 2026-12-02] |

The six failures: a bound key could not authenticate; rotating an unbound key orphaned its
memory; a restore passed without the principal store; a disabled tenant's own key degraded
into the default principal; a disabled tenant key that was also a chat key still worked; a
traversal-style prefix was accepted. All six are fixed, and the fixes are listed beside
the defect.

---

## G · Governance hardening: 15% → 100%

| Instrument | Before | After |
|---|---|---|
| Content manifest | data + rules | + gateway and identity modules |
| Owner seal | 13 parts, no identity | 21 parts, includes identity |
| Definition pin | 6 hashes, no identity | + one clocked hash over 8 identity files |
| Backup | data + doctrine text | + code (170 files, 17.8 MB, 8 keys) |
| Receipts | pin changes only | seal write and verify also mint receipts |
| Coverage | 6 / 40 = 15% | 40 / 40 = 100% [M 2026-12-02] |

---

## H · Known limits and open items

- Receipts prove provenance and integrity — **not truth** [D].
- Suite-wide defect-detection score **0.167**: a green suite catches roughly one in six
  deliberately planted bugs [M 2026-09-18].
- Pillars **18** and **28** are instrument-grade, not test-grade [M 2026-12-02].
- The always-on memory block is still injected globally; owner-gating is designed, not
  done [D].
- No operator class and no delegated-subject model yet [D].
- The live lab has no tenant; tenant and subject isolation are proven in isolated test
  stores [M 2026-12-02].
- A bare clone runs 1,333 passed / 1 failed / 3 errors: four tests require the local audit
  chain and fabric. The seeded clone is 1,337 / 0 / 9 [M 2026-12-02].
- No external audit has been performed [D].
- Calibration has been wrong and is included in the number [M].
- The record has known historical breaks, counted and never erased [D].
- Claims are limited to continuity, a grounded self-narrative and evidence-backed
  direction. Nothing broader is claimed [D].

---

## I · Verification

This page states only what was measured and what is documented in the lab record. The
supporting reports are in the private repository; this page states only what was measured
and dated.

**The governance repository is private today; verification does not depend on it — the
packet above is public.** The sample receipt is demonstration material from the pre-fork
record: it proves the mechanism, not the live chain.

### Verify it yourself

Two independent verifiers must agree, and the manifest must be signed. All of it is served
from this domain — no install, no repository access necessary.

```sh
curl -sL https://pumdoctrine.com/verify-online.sh | sh
```

Expected: **EVIDENCE VERIFIED**. The script fetches the manifest, the signature and the
public key, checks the downloaded `verify.sh` against the signed manifest before running
it, then verifies every listed file.

```sh
sh verify.sh
python3 prove_it.py
python3 verify_receipt.py sample-receipt.json public-key.pem
python3 verify_receipt.py tampered-receipt.json public-key.pem   # must FAIL
```

OpenSSL-only manifest check:

```sh
base64 -d PUBLIC-MANIFEST.sig > /tmp/m.sig
openssl pkeyutl -verify -pubin -inkey public-key.pem -rawin \
  -in PUBLIC-MANIFEST.json -sigfile /tmp/m.sig
```

Read more: `PUBLIC-VERIFICATION.md` · verification path status · receipt & checkpoint
spec · tamper sandbox · receipt explorer · case-study method.

---

## J · Contact and evaluation

The lab is a **private preview**. It is not offered for sale on this page, and no access
is granted by it. Evaluation is by the repository owner's invitation; no contact address
is published here, and no personal data appears on this page [D].

---

*pumdoctrine-lab-public · pumdoctrine.com · 2 December 2026 · updated 4 December 2026 ·
sourced from the public facts sheet of the same date · no internals, no keys, no personal
data. Corrections are appended, never rewritten.*
