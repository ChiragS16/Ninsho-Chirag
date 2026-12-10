# Submission checklist: JCVHT via Snapp (revised 5 Nov 2026)

**Status: not yet ready to submit.** Ready for **final human review of the content**, but C-1, C-2 (re-run), C-3 (decisions) and C-4 need author action first. See `issue_register.md`.

## 1. What to upload

| Snapp step | File | Ready? |
|---|---|---|
| Anonymised manuscript | `manuscript_latex.zip` (tex, sn-jnl.cls, sn-mathphys-num.bst, references.bib, .bbl, figures/) | After removing all red markers (search `\AIR` and `\ACR`) and recompiling |
| Figures/tables separately | — | Not needed at first submission |
| Supplementary material (published) | `supplementary/ESM_1_evidence_anonymised.tar.gz` (Online Resource 1) | Review its contents once yourselves; it is cited in the data-availability statement |
| Related files (not published) | **Only if** any overlapping paper is still under consideration (see C-1) | Depends on C-1 |
| Cover letter | `cover_letter.docx` | Fill placeholders |
| Forms | author list, affiliations, corresponding author, ORCID, funding, COI, ethics, contributions, acknowledgements, prior dissemination | See `author_input_required.md` |

## 2. Never upload to reviewers
`snapshot/` (contains commit identifiers), `title_page.docx`, `source_snapshot_manifest.md`, `anonymity_audit.md`, `issue_register.md`, `evidence_matrix.md`, the raw `research/` folder.

## 3. Prior-dissemination answer (draft for Snapp / cover letter)

> An earlier version of this work, reporting the same software and an overlapping evaluation, was posted as a preprint on Zenodo in [AUTHOR INPUT REQUIRED: month 2026] and was withdrawn by the authors on [AUTHOR INPUT REQUIRED: date]. A short demonstration-paper submission describing the software was made to ISEC 2027 and [AUTHOR INPUT REQUIRED: withdrawn on <date> / is not under consideration]. The present manuscript is not under consideration elsewhere.

Use only the statements that are true. Do not omit the preprint if the form asks about preprints or prior posting.

## 4. Final checks before upload
- [ ] C-1 confirmed in writing; prior-dissemination answer completed
- [ ] Tests re-run at `2d1a0f0`/HEAD and logged (C-2)
- [ ] D-1 decided; fork visibility checked (C-3)
- [ ] §5.5 completed and approved by all authors (C-4)
- [ ] All `[AUTHOR CONFIRMATION REQUIRED]` paragraphs revised or approved, and markers removed
- [ ] Recompiled in the official Overleaf template; abstract 150–250 words (now 223); 6 keywords
- [ ] File properties of the docx/pdf carry no names (re-check after editing in Word)
