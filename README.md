# Method

MecCog Step 1 submission.

- **Team:** 4936721
- **Hypothesis:** H1 — APOE4 lowers endosome pH (APOE4 endosome mechanism hypotheses, Step 1)
- **Submission date:** 9 December 2026 (prepared as a course exam exercise, CSC493/691, KMUTT; registration pending approval)

## 1. Who did the work

A person and an agent. An AI agent (Claude Code) searched for papers, read the abstracts and drafted the spreadsheet rows (descriptions, quotes, summaries, experimental systems, directness grades). The student (Bhone Thant Lwin) chose the hypothesis, reviewed the rows and the direction of the pH effect, and decided what to keep. A second AI agent checked every quote against the PubMed abstracts (see section 5).

## 2. Model and version

- Extraction agent: claude-opus-5-5 (Anthropic), run through Claude Code on the student's laptop.
- Quote-checking agent: a Claude agent with a built-in browser; exact model version not recorded.

## 3. How papers were found

Started from the hypothesis's own topic (endosomal pH, the Na+/H+ exchanger NHE6, ApoE4 vs ApoE3), searched for papers combining "ApoE4" with "endosome", "pH", "acidification" and "NHE6". The four kept papers are PNAS 2018 (PMID 29946028), eLife 2018 (PMID 30375977), eLife 2021 (PMID 34617884) and Stem Cell Reports 2025 (PMID 40845853). The exact query log was not kept, so searches that returned nothing useful are not recorded; this is a weakness of this submission.

## 4. How full text was obtained

Abstracts only, from PubMed. Full text was not used for any of the 4 papers (0 of 4), so every effect size, P value and sample size is N/A with provenance `full_text_unavailable`, and data locations are not given at panel level.

## 5. What a human checked

All 9 quotes and all 4 DOIs were checked word for word against the PubMed abstracts by a second AI agent; all matched. The student read every row and checked the direction of the effect: the P1 abstract says "pathological endosome acidification" caused by loss of the proton-leak exchanger NHE6, i.e. over-acidified (lower-pH) endosomes in ApoE4 astrocytes; it does not state a pH value.

## 6. Anything else

- Small, abstract-based set (4 papers, 9 findings), so it is a starting point rather than a complete review.
- P2 and P3 test NHE6 inhibition or loss rather than measuring pH directly; they are graded as less direct evidence.
- P3.F2 shows the NHE6 effect on amyloid also occurs without ApoE4, so it does not by itself show that APOE4 lowers pH.

## Code and prompts

No code was written for the extraction; the agent worked from prompts in a Claude Code session. The spreadsheet itself is the output.
