# Anonymity audit (double-anonymous review)

**Bottom line:** the review files contain no author names, emails, affiliations, usernames, repository URLs or identifying paths. Double anonymity is still **not guaranteed**: a motivated reviewer could identify the project, and through it the authors, from distinctive technical details.

## 1. Checks performed on the review files

| File | Check | Result |
|---|---|---|
| `manuscript_blinded.tex` / PDF | names, emails, institution, GitHub/npm URLs, project and package names | none found (`pdftotext` grep for names, institution, gmail, project name and package scope: 0 hits) |
| PDF metadata | Author, Title, Creator | Author/Title empty; Creator is LaTeX/pdfTeX |
| Figures | text and metadata | project and package names removed from Fig. 1 (regenerated); metadata is Matplotlib only |
| Project name | replaced by "the SDK"; four-package structure still described | see residual risk R-1 |
| Self-citation | none; the earlier Zenodo preprint is not cited | — |
| Acknowledgements, funding, COI, ethics, contributions | absent | — |
| AI disclosure | present; names the AI vendor, not the authors | — |
| `ESM_1_evidence_anonymised.tar.gz` | names, paths, usernames, project and package names, git commit/branch | redacted by script; residual grep found only public tool URLs (npm changelog, advisory link) and `C:\Windows\system32\cmd.exe` |
| ESM_1 archive metadata | owner/group set to 0; fixed mtime; no `.git` | done |
| Cover letter | goes to the editor only | no repository URL; contains no names other than the placeholder signature |

## 2. Residual identification risks

| ID | Risk | Likelihood | Mitigation |
|---|---|---|---|
| R-1 | The described design (opaque default, 30 s grace window, PASETO v4 + deny-list, DPoP, WebAuthn with 7 formats, four packages) matches the public README and npm package descriptions; a web search could find the project, and the GitHub/npm metadata names the authors | Medium | Already reduced by removing name, URLs and package scope. Further reduction would weaken the paper. Authors to accept (decision D-1) |
| R-2 | The assessment report and finding IDs (F-01 … B-12) were committed in `2d1a0f0` and pushed to branch `final-assessment-fixes` of a personal fork. If that fork is public, a search for finding text could locate it | Unknown: I could not query the fork | Authors: check whether the fork is public; if it is, consider making it private or removing that branch until review ends (your decision; nothing was changed) |
| R-3 | The previous Zenodo preprint (now taken down) may survive in archives, caches or indexers | Low–Medium | Cannot be removed; disclose in Snapp if asked (see `submission_checklist.md` §3) |
| R-4 | Author-recorded environment details (i5-4300U, Windows 10) are not identifying in themselves | Low | None needed |
| R-5 | The evidence bundle still uses the redacted name "EvaluatedSDK" and mechanically renamed package scopes, so it is not directly executable | — | Stated in the data-availability text |

## 3. What was deliberately not included in review files
- Full source code: renaming 1,300+ occurrences of the project name and the package scope would break the lockfile and the published-package dependency in the demo. Running it then needs network installs that could not be verified here. The manuscript therefore withholds the code during review and commits to a persistent identifier on acceptance (requires author confirmation).
- Raw `.json.gz` benchmark samples: they carry configuration names; the trial-level JSON and summary are included instead.
- Logs of the aborted and stopped benchmark runs (not reported in the paper).
- `final-evidence-summary.md`, `REMAINING-ISSUES.md` and the blackbook: they reference the institution and earlier papers.
