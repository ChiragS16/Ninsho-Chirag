# Ninsho → Journal of Computer Virology and Hacking Techniques (JCVHT): assessment

Prepared 5 Nov 2026. Read with `evidence_matrix.md`, `author_input_required.md` and `submission_checklist.md`.

## 1. Journal suitability

**Requirements verified on the journal's pages (5 Nov 2026):** double-anonymous review; abstract 150–250 words with no undefined abbreviations; 4–6 keywords; decimal headings, max three levels; numeric bracket citations; consecutive references with full DOI links; Springer Nature LaTeX template with `[iicol]` (Word also accepted); all editable source files; data availability statement; LLM use documented in Methods (copy-editing exempt); no word or page limit stated. Snapp instructions (supplied by you) say author names, affiliations, acknowledgements, contribution, competing-interest, ethics and funding statements must **not** appear in the manuscript file. They are entered in Snapp. The journal page itself also mentions a "Statements and Declarations" section, which is inconsistent. The draft follows Snapp, which is the stricter and more recent instruction.

**Scope fit (re-assessed 5 Nov 2026): weak to moderate; a desk-rejection risk remains.**
- *Fits:* the paper studies attacks on credentials (replay, refresh-token reuse, race timing, revocation bypass through store faults) and reports exploitable defects with reproduction probes. That is security engineering with an offensive angle.
- *Does not fit:* none of the listed topics (virology, reverse engineering, IDS, cryptology tools, hardware hacking, OS/network/embedded security, social engineering) names web authentication or session management.
- *Research contribution:* modest but real and empirical. It consists of the failure-semantics asymmetry between opaque and signed tokens under store loss (C1) and defects that survived a large suite (C2). It is not a new mechanism. Without C1 and C2 the paper would be a software-engineering description; the manuscript is built around them.
- *Recommendation:* send the pre-submission enquiry (`presubmission_enquiry_draft.md`) or consider a venue whose stated scope includes web/application security. Nothing has been sent.

**Prior dissemination (revised).** The IEEE-format paper was posted on Zenodo and has been taken down; the ISEC upload is to be ignored per the authors. Removal does not undo prior public availability, so answer Snapp's preprint questions truthfully (`submission_checklist.md` §3). The ISEC submission must be confirmed as withdrawn or not under consideration (C-1).

## 2. Repository technical audit (summary)

| Item | Verified state |
|---|---|
| Public `main` HEAD | `6f82026` (14 Oct 2026); unchanged as of 5 Nov 2026 |
| npm `@ninshorg/*` | latest 0.1.1, published 14 Oct 2026 from commit `f784566`; package sources identical to `6f82026` except version strings |
| Fixes F-01, B-01, B-12 | **Corrected 5 Nov:** committed locally in `2d1a0f0` (22 Oct), pushed only to a branch of a personal fork; not in the public organisation repo, not on npm. See `source_snapshot_manifest.md` |
| CI | Run 38607481028 on `6f82026`: all 8 jobs green (Linux, Node 20/22, 3 browsers). Fixed states not CI-tested |
| Default token | Opaque, 32 bytes CSPRNG, stored as SHA-256 hash; **exception:** the grace record stores the raw replacement refresh token for ≤30 s |
| Rotation | Peek and binding check → atomic `take` (GETDEL) → replacement → grace record → tombstone; revoked-marker rechecks after issuance |
| Revocation | Marker first, then enumerate and delete family, engine `revokeSession`, index removal; logout-all works on a snapshot and throws `RevocationIncompleteError` on partial failure |
| Store failure | Offline queue off; `closed` → 503; `open` rejected for opaque; for PASETO it disables revocation, replay and rate-limit checks |
| DPoP | typ/size/alg↔kty/sig (canonical b64url)/htm/htu/iat/ath/jkt then `setIfAbsent(jkt:jti)`; **no server nonce** |
| Guards | Six; refuse on unknown owner/tenant; protect only routes they are mounted on |
| Adapters | Fastify tests use `inject` (in-process), Hono `app.request` (in-process Fetch), Koa real `listen` + `fetch`, Express examples real HTTP. Hono duplicate-`Authorization` limitation documented in `hono.ts` |
| WebAuthn | 7 attestation formats; challenge/origin/RP ID/signature/counter; B-01 fix makes owner-less credentials refused (behaviour change) |

## 3. Literature (all verified 5 Nov 2026)

| Key | Source | Verified via |
|---|---|---|
| rfc6749/6750/7009/7519/7638/7662/8032/8725/9449/9700 | IETF RFCs | RFC Editor pages (Oct 2026), DOIs 10.17487/RFCnnnn |
| webauthn3 | W3C Recommendation, 25 Aug 2026 | w3.org TR page |
| pasetov4 | PASETO spec repo | GitHub page. **The v4 file path was not confirmed on the fetched page** |
| owaspapi2023 | OWASP API Top 10 2023 | owasp page (API1 = BOLA) |
| bonneau2012 | IEEE S&P 2012, pp. 553–567 | Crossref, DOI 10.1109/SP.2012.44 |
| fett2016 | ACM CCS 2016, pp. 1204–1215 | Crossref, DOI 10.1145/2976749.2978385 |
| fett2019 | IEEE S&P 2019, pp. 453–471 | Crossref, DOI 10.1109/SP.2019.00067 |
| calzavara2017 | ACM CSUR 50(1), 1–34 | Crossref, DOI 10.1145/3038923 |
| sivakorn2016 | IEEE S&P 2016, pp. 724–742 | Crossref, DOI 10.1109/SP.2016.49 |
| ghasemisharif2018 | USENIX Security 2018, pp. 1475–1492 | USENIX page (no DOI) |
| squarcina2023 | USENIX Security 2023, pp. 5539–5556 | USENIX page (no DOI) |
| lassak2024 | USENIX Security 2024, pp. 7231–7248 | USENIX page (no DOI) |
| yang2026 | NDSS 2026 | Crossref, DOI 10.14722/ndss.2026.240697 |
| jose, redispersistence | software / documentation | project pages |

**Gap in the literature work:** there is no verified comparison with existing Node.js session libraries. The manuscript says so and leaves an `[AUTHOR INPUT REQUIRED]` in §2.5. Do not claim other libraries lack features without checking their documentation.

## 4. Novelty assessment

| # | Candidate contribution | Prior work already establishes | What is new here | Evidence | Missing | Verdict |
|---|---|---|---|---|---|---|
| C1 | Revocation guarantees under store failure, opaque vs signed + deny-list | Revocation needs state (RFC 7009/7662); Redis durability modes (docs) | Reproducible fault-injection showing opaque fails closed while revoked PASETO tokens are **resurrected** by data loss or rollback | 7/7 Docker scenarios, asserted outcomes | AOF, abrupt kill, replica failover; Linux re-run | **Keep (primary)** |
| C2 | Ordering hazards in rotation/revocation and defects surviving a 2,150-test suite | RFC 9700 mandates reuse detection; formal OAuth analyses (Fett 2016/2019) | Concrete interleavings (binding before consume, marker before enumerate, tombstone vs grace) plus 10 probe-reproduced findings, e.g. F-01 revocation bypass and B-01 identity confusion | Probes, regressions, logs | Independent replication; coverage is selective; disclosure of AI role | **Keep (primary, best journal fit: "hacking techniques")** |
| C3 | Cost of revocation at equal guarantee | Widely assumed; no measurement found in the reviewed literature | Harness with security preflight; store round trip dominated | 1 machine, 3 trials, order confound | Repeated Linux runs, CIs, CPU/memory, DPoP overhead | **Keep only as secondary, or after re-run** |
| C4 | "Integrated SDK with features X, Y, Z" | All mechanisms are prior art | Nothing scientific | — | — | **Reject** |
| C5 | Adapter consistency across frameworks | — | Weak: transports differ (in-process vs real HTTP) | Adapter tests | Uniform real-HTTP experiment | **Reject or appendix** |

**Conclusion:** a defensible contribution exists (C1 + C2). It is modest and empirical, not a new mechanism. The manuscript must not claim invention of revocation, rotation, DPoP or opaque tokens, and it does not.

## 5. Research questions (adopted in the manuscript)

| RQ | Measurable outcome | Independent variables | Baseline | Status |
|---|---|---|---|---|
| RQ1 store failure vs revocation | Revoked token accepted? (binary) per scenario | Strategy, failure type | Pre-fault behaviour | Data exist (S0) |
| RQ2 attacks on rotation/revocation/binding | Attack succeeds? Defect confirmed by probe? | Attack type, interleaving, config | Default config | Data exist (S0–S2) |
| RQ3 cost at equal guarantee | p50/p95/p99 latency, req/s, CV | Strategy, concurrency | JWT + Redis deny-list | Exploratory; re-run recommended |

Your original RQ3 (DPoP overhead) and RQ5 (adapters) are **not** supported by existing data and were dropped. Add them back only if you run Experiment E3/E4 below.

## 6. Experiments still needed (not performed: do not report as done)

| ID | Experiment | Why | Priority |
|---|---|---|---|
| E0 | Commit F-01/B-01/B-12 fixes, tag, run CI, archive the evaluated commit (Zenodo DOI; anonymised mirror for review) | Results must map to a stable public identifier | **Critical** |
| E1 | Re-run benchmark: Linux host, native Redis, ≥10 trials, randomised and balanced order, record CPU and RSS, report 95% CIs (bootstrap) | Current data: 3 trials, confounded order, CV up to 34% | Major (or keep RQ3 explicitly exploratory) |
| E2 | Durability: AOF `everysec`/`always`, `kill -9`, replica failover for both strategies | Extends RQ1 beyond graceful restart | Recommended |
| E3 | DPoP overhead: same harness, signing in a separate process/machine | Only needed if DPoP cost is claimed | Optional |
| E4 | Adapter consistency over real sockets for all four frameworks | Only needed if RQ5 is reinstated | Optional |

Harness: `research/validation/benchmarks` (`run.mjs --standard|--full`); `METHODOLOGY.md` documents preflight and configurations.

## 7. Originality audit

- All manuscript prose is newly written; no paragraphs were copied from the README, SECURITY.md or docs. Concepts from RFCs are paraphrased and cited.
- **Overlap risk:** the manuscript reuses numbers, tables, figures and some framing from your ISEC demo paper and IEEE-format paper. That is *self-overlap*. It is acceptable only if those are not under review elsewhere and any publication is disclosed (C-1).
- **Figures** (architecture, refresh flow, latency, throughput) come from the project's own `make_figures.py`; no third-party permission is needed. They were generated with AI assistance, so include them in the disclosure.
- Similarity checkers will match the RFC titles and bibliographic entries; that is expected.
- No AI-detection or similarity score is guaranteed.

## 8. Manuscript structure used

1 Introduction · 2 Background and related work · 3 Threat model and security properties · 4 Design and implementation · 5 Evaluation methodology (incl. 5.5 Use of AI assistance) · 6 Results · 7 Discussion (author template) · 8 Threats to validity and limitations · 9 Conclusion (author template) · Data and code availability · References. 7 tables, 4 figures, 24 references, abstract 224 words, 6 keywords.

## 9. Risk assessment

See `issue_register.md` (revised). 
