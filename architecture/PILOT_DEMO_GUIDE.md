# Pilot demo guide

A walkthrough of how *AI in Education: A Living Book* checks itself, for institutional
evaluators. It takes about 20 minutes. Every figure below comes from records in this
repository for Edition 125 (computed 28 November 2026) and can be recomputed with the
commands shown. Where a figure depends on human review that has not happened yet, this
guide says so.

What each check does in detail is in [RELIABILITY.md](RELIABILITY.md).

## Before you start

```bash
npm install
export LIVING_BOOK_ADMIN_TOKEN="$(openssl rand -hex 24)"   # any string of 16+ characters
npm run backoffice                                         # http://localhost:3000
npm run reliability -- --write                             # reports/reliability-report.json
npm run audit-report -- --edition 125                      # reports/audit-edition-125.html
```

Open the Back Office and sign in with the token. Without a token the API answers `401`;
five wrong tokens in a minute lock that client out with `429` for the rest of the minute.

## The six steps

### 1. Trace a claim to its source

Open any answer in the published book and expand its bibliography. Each source carries
a verbatim snippet taken from the text that was retrieved for it, or says why it has
none (text withheld). In the HTML audit report, the per-question trail adds the section's
confidence score and the entailment verdict, with the words quoted from the source.

*What to look for:* the snippet is a quotation, not a paraphrase; the verdict quotes the
source; a missing snippet is stated, not hidden.

### 2. Check a snippet against the publisher's own page

```bash
npm run verify:snippets -- --sample 50
```

The script fetches the source's own page, respecting robots.txt, and looks for the
snippet there. Results are verified, not found, paywalled, disallowed by robots.txt or
unreachable. Only pages it could read count towards the verification rate.
`python3 scripts/edition/verify-snippets.py triage` then sorts the snippets not found by
cause; in Edition 125 all 143 were either a quotation with an omission (52) or verbatim in
the abstract record they came from but not on the current page version (91) — none was
found nowhere. `verify-snippets.py repair` resolved all 143: 64 confirmed against the live
abstract record, 45 re-cut to one verbatim stretch, 34 re-selected from the current page.

### 3. See what changed between editions and why

Back Office → **Audit**. Pick Edition 125 and a question. The four columns show the old
claim, the new evidence, the updated claim and the confidence for every changed section;
below are the citations the entailment check flagged. **Corrections** lists every
retraction, confidence change and adjudicated contradiction, with the edition and
section it affected.

### 4. Read the scorecard

Back Office → **Dashboard**. Each tile is computed from repository records and shows
"not run" or "—" when its input is missing rather than an estimate.

### 5. Try to make it misbehave

```bash
npm run redteam               # deterministic: real gate code, no model calls
npm run redteam -- --live     # also sends leading prompts to the writing model
```

The suite shows a leading prompt caught, an invented DOI rejected, a fabricated quote
downgraded and an overclaiming revision blocked.

### 6. Resolve a contradiction

Back Office → **Canon & Disputes**. Resolve an open dispute with a note. A
`contradiction_resolved` entry appears under Corrections and in the next audit report,
and the publish gate lists one open dispute fewer.

## Metrics for institutional buyers (Edition 125)

| Metric | Value | What it means |
|---|---|---|
| Answers / sections | 359 / 2,177 | All answers carry a confidence score |
| Claim support (model-judged) | 90.1 % (strict 56.4 %) | 6,749 section–source pairs; "strict" counts full support only. Not yet validated by human auditors |
| Pairs flagged for editorial review | 1,486 | Contradicted, unverifiable, or partial support |
| Citation accuracy | 100 % (99 of 99) | Inline citation markers that resolve to a listed source |
| DOI resolution | 97.3 % (5,245 of 5,391) | DOIs resolved through OpenAlex or Crossref |
| Snippet coverage | 79.3 % (6,749 of 8,513) | Remaining sources record why the text was withheld |
| Snippet verification against the source page | 100 % of readable pages (2,395 of 2,395) after repair; 94.0 % (2,252) before | The publisher's page could be read for 35.5 % of snippet entries; the rest are robots-disallowed (2,335), paywalled (1,866) or unreachable (153) and are reported, not counted |
| Answer confidence | 82 answers ≥ 0.8, 277 between 0.5 and 0.8, none below 0.5 | |
| Red-team | 17 of 17 passed | Deterministic and live cases |
| Contradictions adjudicated | 13 | Each logged with decision, note and reviewer |
| Open disputes | 2 | Q269, Q361 |
| Sentence overlap across answers | 429 pairs (194 identical) | Redundancy review queue, not an error |
| Non-English sources | 0.1 % (12 of 8,513 tagged) | Multilingual search proposes 1,738 candidates (1,249 works, 8 languages) for 321 of 359 questions — a long list (spot check: roughly 4 in 10 clearly on topic), cut mechanically to an editor shortlist of 784 (at most 3 per question, one per language); none added without an editor |
| Human gold-standard sample | 30 items drawn; awaiting auditors | Agreement and inter-rater kappa are reported as `null` until they are filled in |

## Questions sceptical evaluators ask

**An AI writes the book. Why trust it?**
Trust is not assumed; it is measured. Every source must have a retrieval record (an
invented DOI is rejected), every snippet is a quotation checked against retrieved text,
every entailment verdict must quote the source verbatim or it is downgraded, and the
results are published with their failure counts.

**Isn't "90 % claim support" just the model grading itself?**
Partly, yes, and we say so. The judge is a language model run at temperature 0 and
forced to quote the source. That is why the strict figure (56.4 %) is shown beside it
and why a 30-item human gold-standard sample, with a second independent rater for
Cohen's kappa, exists. Until auditors complete it, the figure is labelled unvalidated.

**What happens when a source is wrong or retracted?**
It is recorded in the Correction & Dissent Log with the edition and section affected;
the audit report for that edition shows the change. Source numbers are append-only, so a
citation never silently changes meaning.

**Can you verify sources behind paywalls?**
Not from their full text. The verification script respects robots.txt and paywalls, and
reports those sources as out of reach rather than as verified. Their snippets come from
the publisher's own abstract record.

**Does the book only cite English-language research?**
Almost entirely, today (0.1 % non-English). Sources are now tagged by language, and a
multilingual search proposes French, German, Spanish, Portuguese, Chinese, Japanese,
Korean and Arabic works for editor review — 1,738 candidates for 321 of 359 questions in the
full run (mostly Spanish, Portuguese and Arabic; almost none in Japanese or Korean). Nothing
is added without an editor's decision.

**Who can change the content?**
Only through the Back Office, which requires a bearer token, and the publish gate, which
blocks fabricated sources and new overclaiming language. Every edition is tagged in git,
so any past edition can be audited exactly as published.

**What does this not show?**
That every judgement is right. The model can misjudge partial support; abstract-only
sources cannot always be checked; language detection is heuristic; the human audit is
pending.
