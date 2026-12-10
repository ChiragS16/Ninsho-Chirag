# Source snapshot manifest: evaluated implementation

Prepared 5 Nov 2026 by inspecting the local working directory read-only. No commit, push, fetch, tag or remote change was made.

## 1. Local repository state (inspected 5 Nov 2026)

| Item | Value |
|---|---|
| Working directory | local project folder (path withheld from review files) |
| Current branch | `DC` |
| HEAD | `467e11cc2e66d1a7ae4218dd276fd5e4322e8527` ("updte", 5 Nov 2026) |
| Remote `origin` | a personal fork, not the public organisation repository (URL withheld; see `anonymity_audit.md`) |
| Uncommitted changes | none in tracked files; only the untracked `research/journal-jcvht/` (this package) |
| HEAD on any remote? | **No** (`git branch -r --contains HEAD` is empty) |
| Fix commit | `2d1a0f02e51d8a5933a981511a179af3b96e9916`, 22 Oct 2026, "fix: close PASETO revocation gap and WebAuthn owner check; add assessment evidence". Its successor `a3d0bbb` is on remote branch `origin/final-assessment-fixes`, so the fix commit is pushed to the fork |
| Public release base | `6f82026` (= S0); ancestor of HEAD |

**Correction to the earlier assessment.** F-01, B-01 and B-12 are **no longer uncommitted**. They are in local commit `2d1a0f0`, which is pushed to a branch of the personal fork, but not to the public organisation repository and not to npm.

## 2. Where each fix is, and its regression tests

| Fix | Files (diff `6f82026..2d1a0f0`) | Change | Regression test(s) added |
|---|---|---|---|
| F-01 | `packages/server/src/engine/paseto.ts` (+10/−) | session-index TTL = `accessTokenTtl + clockToleranceSeconds + 60` (line 136) | `paseto-engine.test.ts`: *still reaches a token through its session while clock tolerance keeps it acceptable* |
| B-01 | `packages/webauthn/src/server.ts`, `ceremony.ts` (comment) | refuse a stored credential without `userId`; compare owner unconditionally | `server.test.ts`: *refuses a challenge issued for one user and completed with an owner-less credential*; *refuses to take the principal from an unsigned user handle* |
| B-12 | `demo/viva-showcase/src/server.ts` | logout revokes by session id, not by refresh token | `server.test.ts` (demo): *revokes the server session on logout, so neither the access token nor the refresh cookie still works* |

Only these 7 code files differ between `6f82026` and `2d1a0f0`.

## 3. Mapping evidence to source states

| State | Definition | Exact identity |
|---|---|---|
| S0 | public release source + demo | commit `6f82026`, clean tree (logs: `test-redis.log`, persistence, browsers, `secureshop-test.log`) |
| S1 | S0 + uncommitted F-01 change | benchmark `env.json`: commit `6f82026`, dirty = `paseto.ts`, `paseto-engine.test.ts` |
| S2 | S1 + B-01 + B-12, uncommitted working tree, tested 21 Oct 2026 10:00–10:04 UTC | Later committed as `2d1a0f0` (22 Oct). **Byte identity between the tested tree and `2d1a0f0` is not provable**: no hash was recorded at test time. Supporting evidence: the commit changes exactly the files named in the assessment; per-package counts at S2 (server 1,117; WebAuthn 624) equal S0 counts + 1 each, matching +1 `it(` per package between `6f82026` and `2d1a0f0` |
| HEAD | `467e11c` | `packages/` and `demo/viva-showcase/src` are **identical** to `2d1a0f0` (`git diff --quiet`). Later commits changed only playground and demo UI files, docs and media |

**Git tree object IDs at `2d1a0f0`** (content-addressed; identical at HEAD for `packages`):

| Path | Tree / blob id |
|---|---|
| packages | `af8ae074f92272ef4812e9ac606bee59bf84d0a7` |
| demo/viva-showcase | `e355381173a69209fb7964e57525d7448cb6874f` |
| manualtest | `007a79954fdcc5837d9551e9818fcb7da04882a3` |
| examples | `ed7778abdb92dd2511e4ca34a0a657ee286e0bae` |
| research/validation | `88ccf1b4823aaa28cba83fe1a9efa9aaa5a92c7e` |
| package.json | `a0d138b23130e21ddac1ab46a6efe34e7268b6ba` |
| package-lock.json | `9b1660c28ffcaf25532f165c6cca4b52da995240` |

## 4. Checksum files (in `snapshot/`, author-only)

| File | Content | SHA-256 of the file |
|---|---|---|
| `evaluated_source_SHA256SUMS.txt` | 252 files of `git archive 2d1a0f0` for packages, demo/viva-showcase, manualtest, examples, package.json, package-lock.json, tsconfig.base.json | `b492d23db1600443bf61c45c4dcc6001ab5cd887b278ff7f3a0784b0b76e0288` |
| `logs_SHA256SUMS.txt` | 22 raw logs in `research/validation/logs` (git-ignored, exist only on disk) | see file |
| `logs_mtimes.txt` | modification times of those logs (21 Oct 2026, 08:07–10:04) | — |

Reproduce: `git archive 2d1a0f0 <paths> | tar -x -C /tmp/x && (cd /tmp/x && find . -type f | LC_ALL=C sort | xargs sha256sum)`.

## 5. Recorded environment and commands

| Item | Value (from `env.json` and logs) |
|---|---|
| Date | 21 Oct 2026 (tests 08:07–10:04, benchmark 08:47–08:52 UTC) |
| OS / CPU / RAM | Windows 10 Home 10.0.19045, Balanced plan / i5-4300U 2C4T / 16 GB (2.3 GiB free at benchmark start) |
| Node / npm | v22.13.1 / 11.0.0 |
| Redis | 7.4.11 standalone, Docker 27.5.1 on WSL2; benchmark config `save ""`, `appendonly no`, `maxmemory 0`, `io-threads 1` |
| Test commands | `npm run build`; `npm run typecheck`; `REDIS_URL=redis://localhost:6379 npm test` (root script: workspaces + `node --test manualtest/three-demos.test.mjs`) |
| S2 test result | `test-redis-after-fix2.log`: client 117, core 97, server 1,117, WebAuthn 624, Express 101, playground 95, +1 node test = 2,152 |
| Benchmark | `node research/validation/benchmarks/run.mjs --standard`, 3 trials, shuffled; results dir `2026-10-21T08-47-13-720Z-6f82026-standard` |

## 6. Tests were NOT re-run for this revision

The request asked for tests to be run against the actual local snapshot. That was **not possible here**:
- the Linux shell linked to your computer has no Redis and cannot reach the npm registry (proxy 403);
- the installed `node_modules` contain Windows-only native binaries (esbuild, rolldown), which won't load on Linux.

**Required action (authors, on the Windows machine):** at commit `2d1a0f0` (or HEAD, whose library code is identical), run the commands in §5 with a fresh Redis, save the logs, and record `git rev-parse HEAD` plus the SHA-256 of the logs. That turns S2 from "consistent with" into "verified at a committed identifier". It is what C-2 needs.
