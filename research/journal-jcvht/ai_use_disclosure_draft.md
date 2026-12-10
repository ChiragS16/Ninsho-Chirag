# AI-use disclosure (Methods §5.5): draft for author confirmation

**Policy.** LLMs cannot be authors. Their use must be documented in Methods or a suitable alternative section. AI-assisted copy-editing alone is exempt, but generative work is not. Authors stay accountable (journal submission guidelines, checked 5 Nov 2026).

**What is documented in the project records** (assessment report, evidence summary, benchmark env, session history). The table below distinguishes the categories you asked for; the right-hand column is yours to complete.

| Category | Documented AI role | Human role: **[AUTHOR CONFIRMATION REQUIRED]** |
|---|---|---|
| Repository analysis | Read code, tests, docs; described session manager, engines, store, DPoP | Did you review these descriptions against the code? |
| Code and documentation review | Proposed suspected weaknesses; wrote probes; classified findings; wrote regression tests; implemented F-01, B-01, B-12 fixes | Did you review or approve the fixes before committing `2d1a0f0`? Did you re-run any probe? |
| Experiments | Wrote benchmark harness; ran suites, fault-injection, browser tests and benchmark on your machine; generated figures | Did you start or supervise the runs? Will you re-run the tests (C-2)? |
| Literature discovery and organisation | Found sources; verified metadata against Crossref, RFC Editor, W3C and publisher pages | Did you read the cited works you rely on? |
| Manuscript structuring and drafting | Drafted all sections, tables and captions; language editing | Which sections did you write or substantially revise? |
| Interpretation and approval | Drafted interpretations marked `[AUTHOR CONFIRMATION REQUIRED]` | You must revise and approve them |

The manuscript's §5.5 already lists uses (i)–(v) and ends with an `\AIR` box for the human-role statement. Example of acceptable final wording, to be used **only if true**:

> The authors defined the research questions and threat model, reviewed and approved every code change, re-executed the test suite at the committed revision, checked each reported figure against the raw logs, and wrote the interpretations in Sections 6–9. All authors reviewed the final text and accept full responsibility for it.

C-4 stays open until all authors approve the final wording.
