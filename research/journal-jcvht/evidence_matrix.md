# Evidence matrix

Revised 5 Nov 2026 from the **local** repository (see `source_snapshot_manifest.md`). Source states: **S0** = `6f82026` clean (= published 0.1.1 + demo app); **S1** = S0 + uncommitted F-01 change (benchmark); **S2** = S1 + B-01, B-12 (working tree tested 21 Oct; committed locally as `2d1a0f0` on 22 Oct; library code unchanged up to HEAD `467e11c`). Recorded 21 Oct 2026 on Windows 10, i5-4300U, Node 22.13.1, Redis 7.4.11 (Docker/WSL2), unless stated otherwise. File paths below refer to the evaluated source; regression tests for the fixes are at `2d1a0f0`.

## A. Claim → evidence

| Research claim | Implementation evidence | Test evidence | Limitation | In paper? |
|---|---|---|---|---|
| Opaque tokens: 256-bit random, stored as SHA-256 hash | `core/src/crypto.ts` `generateToken`, `hashToken`; `server/src/engine/opaque.ts` | `opaque-engine.test.ts` | Grace record holds raw replacement refresh token ≤30 s | Yes, with exception stated |
| Revocation = record deletion; one read verifies | `engine/opaque.ts` `verify`, `revokeSession` | `store-invariants.test.ts`, `session.test.ts` | Depends on store durability | Yes |
| Rotation: single winner via atomic take | `session/manager.ts` `refresh`, `#rotate`; `store/redis.ts` `take` (GETDEL) | `session.test.ts`, `concurrency.test.ts`, `store.contract.test.ts` | Redis ≥ 6.2 required | Yes |
| Binding checked before destructive consume | `manager.ts` `refresh` (peek) | `review-regressions.test.ts` | — | Yes |
| Reuse after grace → family revoked + audit event | `manager.ts` `#resolveNonLive`, `#revokeFamily` | `session.test.ts`; MT-07 (0.1.0) | Grace window: unbound stolen token usable ≤30 s without alarm (C-04) | Yes |
| Revocation racing issuance leaves nothing valid | `manager.ts` marker + rechecks in `create`, `#rotate`, `#adoptReplacement` | `review-regressions.test.ts` | Logout-all uses a snapshot; logins racing it survive | Yes |
| Fail-closed on store outage (default) | `store/redis.ts` (offline queue off), engine failure mode | `store-invariants.test.ts`, `redis-persistence.test.ts` | `open` mode for PASETO disables checks | Yes |
| Opaque fails closed on data loss; PASETO revoked tokens revive | engines + store | `redis-persistence.test.ts` (7/7 at S0; log `redis-persistence-verbose.log`) | No AOF, kill -9 or failover tests | Yes (RQ1) |
| DPoP proof validation and single-use jti | `dpop/proof.ts` `verifyDpopProof`; `dpop/replay.ts` `claim` | `dpop-proof.test.ts`, `dpop-integration.test.ts`, `dpop-request.test.ts` | No server nonce; F-04 thumbprint malleability; not XSS protection | Yes |
| Guards refuse on unknown owner/tenant | `http/middleware.ts` | `middleware.test.ts`, `fresh-auth.test.ts` | Only protects routes where mounted | Yes (brief) |
| PASETO v4 official vectors | `paseto/v4.ts` | `paseto-v4.test.ts` (4-S-1..3), `paseto-independent-audit.test.ts` | In-repo review, not external | Yes (brief) |
| F-01 revocation bypass (tolerance > 60 s) fixed | `engine/paseto.ts` index TTL | new regression (fails before fix); probe `p4-paseto-index-vs-tolerance.mjs`, logs `probe-p4*.log` | Not in 0.1.1 | Yes |
| B-01 WebAuthn identity confusion fixed | `webauthn/src/server.ts` | 2 regressions in `server.test.ts`; `test-redis-after-fix2.log` | Not in 0.1.1; behaviour change | Yes |
| Store lookup dominates verification cost | harness `research/validation/benchmarks` | `results/2026-10-21T08-47-13-720Z-6f82026-standard/summary.md` | 1 machine, 3 trials, order confound, no CPU/mem | Yes, explicitly exploratory |
| Authorization guards (roles, scopes, owner, tenant, freshness) | `http/middleware.ts` | `middleware.test.ts` (57 cases), `fresh-auth.test.ts`; HTTP rehearsal 403 for another user's resource (`three-demos-after-fix.log`, S1) | MT-09–MT-12 were on 0.1.0 | Yes (RQ2) |
| Adapters behave consistently | `fastify.ts`, `hono.ts`, `koa.ts` | adapter tests (mixed transports) | Not uniform real-HTTP | No |
| Browser key store and cross-tab sync | `client/src/storage.ts`, `session-sync.ts` | `manualtest/browser-*.mjs`, 6/6 at S0 | Stubbed network; automation builds | Yes (brief) |

## B. Version and evidence table

| Evidence | Exact commit | Environment | Date | Establishes | Does not establish |
|---|---|---|---|---|---|
| Full suite 2,150 pass, 0 skip | S0 `6f82026` | Win10, Node 22.13.1, Redis 7.4.11 | 21 Oct 2026 | Suite passes at S0 with real Redis | Behaviour on Linux/Node 20/24; S1/S2 |
| Full suite 2,151 (2 Docker-name failures, rerun) | S1 | same | 21 Oct 2026 | F-01 fix plus regression | — (intermediate; not reported) |
| Full suite 2,152 pass | S2 (pre-commit tree; counts consistent with `2d1a0f0`) | same | 21 Oct 2026 | All three fixes plus regressions | Byte identity with `2d1a0f0`; CI on S2 |
| Persistence 7/7 | S0 | Docker redis:7-alpine | 21 Oct 2026 | RQ1 outcomes | AOF, abrupt kill, failover |
| Browsers 6/6 | S0 | Playwright 1.64.1; Chromium 156, Firefox 157, WebKit 27.2 | 21 Oct 2026 | Scenario assertions in automation builds | Real devices, Safari, suspended tabs |
| Benchmark standard run | S1 | as above, persistence off, 7 co-running containers | 21 Oct 2026 | Exploratory cost comparison | General performance claims |
| CI run 38607481028 | S0 `6f82026` | GitHub Actions, Ubuntu, Node 20/22 | 14 Oct 2026 | 8 jobs green | Anything about S1/S2 |
| Viva guide "2,117 tests" | earlier tree (c7e6539 + patch) | Node 24.19.0, Redis 7.4.11 | 13 Oct 2026 | Historical only | **Not applicable to S0**; do not cite |
| Docs "2,116" / "2,142" | earlier working trees | Windows | Oct 2026 | Historical only | **Outdated**; do not cite |
| PERFORMANCE.md / BENCHMARK-REPORT.md | 0.1.0 (`45f8235`) | i7-8665U / i5-4300U | Sep 2026 | Historical Ninsho-vs-Ninsho | Not current; no JWT comparison |
| Manual attacks MT-01..20 (+5 retests) | 0.1.0 | example apps | Sep–Oct 2026 | 23 pass, 2 N/A on 0.1.0 | Not re-run on 0.1.1 |

## C. Outdated statements (not reviewer-facing; fix before public archive)

 SECURITY.md and the README status line still say "v0.1.0"; REMAINING-ISSUES.md and docs quote 2,116/2,142; the CI persistence guard can't detect a skip (F-05).
