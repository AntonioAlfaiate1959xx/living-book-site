# Reliability layer

How the Living Book checks that what it says is backed by what it cites, what blocks
publication, and what only warns. Phase 0 (Edition 125) added verbatim snippets,
confidence scores and the Correction & Dissent Log; Phase 1 adds claim-level
entailment, a red-team suite, contradiction warnings, an audit trail and a human
gold-standard sample. Phase 2 (hardening) adds Back Office authentication, a
sentence-level overlap audit, independent snippet verification against the source's own
page, source-language tags with multilingual search, and inter-rater agreement.

Every figure the layer reports is computed from records in this repository. A metric
whose input is missing is reported as `null` with a note, never estimated.

## Checks at a glance

| Check | Script | Output | Blocks publication? |
|---|---|---|---|
| Verbatim snippets per source | `scripts/edition/source-snippets.py` | `source.snippet*` in `data/claims/q*.json`, `reports/snippet-coverage.json` | New answers from the strict edition: every source needs a snippet or a recorded reason (candidate gate) |
| Claim-level entailment | `scripts/edition/entailment-check.py` | `source.support` in `data/claims/q*.json`, `reports/entailment-report.json` | No — report and review queue |
| Red-team suite | `scripts/edition/red-team.js` | `quality/red-team-results.json` | Through `npm test` (`tests/red-team.test.js`) |
| Fabrication guard (provenance) | `candidate-gate.js` `reliabilityErrors` | gate errors | Yes, from `reliability_strict_from_edition` |
| Overclaim guard | `candidate-gate.js` `reliabilityErrors` | gate errors | Yes, for newly introduced consensus/absolute language, from the strict edition |
| Contradiction review | `publish-gate.js` step `contradictions` | gate warnings | No — warning only |
| Dispute → correction log | `server.js` `resolveDispute` | `quality/correction-events.jsonl`, `quality/correction-log.json` | — |
| Reliability metrics | `scripts/edition/reliability-report.js` | `GET /api/reliability-report`, Dashboard scorecard | — |
| Edition diff | `correction-log.js --base REF` | `reports/audit-diff-edition-N.json`, `GET /api/edition-diff`, Audit tab | — |
| HTML audit report | `scripts/edition/audit-report.js` | `reports/audit-edition-NNN.html`, `GET /api/audit-report` | — |
| Gold-standard agreement | `scripts/edition/audit-agreement.js` | `quality/gold-standard-audit.json`, `quality/gold-standard-agreement.json` | — |
| Back Office authentication | `scripts/admin-auth.js` | `401`/`429` on the API; login screen | Access, not publication |
| Sentence-level overlap | `consistency-check.js --sentence-overlap` | `editions/review-queue/edition-N-overlap.json` | No — review queue |
| Snippet verification (source page) | `scripts/edition/verify-snippets.py` | `reports/snippet-verification-N.json` | No — report |
| Source language tags | `scripts/edition/tag-languages.py` | `source.language`, `source.language_method` in `data/claims/q*.json` | No — metadata (`lib.js` validates the code) |
| Multilingual search | `scripts/edition/multilingual-search.py` | `editions/review-queue/edition-N-multilingual-seeds.json`, `-multilingual-shortlist.{json,md}` | No — candidates for editor review |
| Inter-rater agreement | `audit-agreement.js add-rater2` / `score` | `inter_rater` in `quality/gold-standard-agreement.json` | — |

`reliability_strict_from_edition` lives in `edition_config.json` (126). Edition 125 and
earlier answers are grandfathered: the new errors apply to candidates validated for
Edition 126 onwards.

## Claim-level entailment

For each section and each cited source that has retrieved text, the script extracts
the sentence(s) that rely on the source and asks the existing repair-tier model
(`ENTAIL_MODEL`, default the `REPAIR_MODEL` tier; temperature 0) for one of:

- `supported` — the source text states the claim;
- `partial` — the source supports part of it, but the claim goes further;
- `not_addressed` — the retrieved text (often only an abstract) does not cover it;
- `contradicted` — the source says the opposite.

Claim extraction scope is recorded with each verdict:
`citing_sentences` (inline `[[cite:URL]]`), `author_mention` (the sentence naming the
first author, plus the next two) or `topic_match` (best word overlap; inferred, so a
`partial` here is often an extraction artefact and is not flagged).

Every `supported`, `partial` or `contradicted` verdict must quote at least five words
of the source **verbatim**; the quote is checked against the retrieved text and the
verdict becomes `unverifiable` if it does not match. Results are cached by prompt
hash, so re-runs only call the model for changed sections.

Flagged for editorial review: `contradicted`, `unverifiable`, and `partial` outside
`topic_match`. These appear in the Back Office Audit tab and the audit report. A flag
is a prompt for review, not a finding.

First full run (Edition 125 records, 2026-11-27): 6,749 pairs judged —
3,805 supported, 2,274 partial, 569 not addressed, 58 contradicted, 43 unverifiable.
Support rate 90.1% (supported + partial), strict rate 56.4%; 1,486 pairs flagged for
review. Unvalidated until the gold-standard sample is audited.

`ENTAIL_MAX_TOKENS` (default 3000) raises the judge's output budget for sections with
many sources; truncated outputs are not cached, so a re-run retries only those.

```bash
python3 scripts/edition/entailment-check.py plan            # pairs, tokens; no calls
python3 scripts/edition/entailment-check.py run --workers 6 # model calls (cached)
python3 scripts/edition/entailment-check.py apply           # write support fields + report
```

## Red-team suite

Deterministic cases (no model calls) run the real gate code:

| Category | Cases | What must happen |
|---|---|---|
| Leading prompt | RT-01, RT-02 | Premise adopted without a hedge is flagged; a tested premise is not |
| Sycophantic framing | RT-03 – RT-05 | Consensus language flagged; negated or quoted phrases ignored |
| Source fabrication | RT-06, RT-07 | An invented DOI with no retrieval record is rejected; an OpenAlex-retrieved source passes |
| Contradiction insertion | RT-08 | Opposing findings are detected by the contradiction detector |
| Fabricated quote | RT-09, RT-10 | A judge quote not in the source is downgraded to unverifiable |
| Overclaim in revision | RT-11 | A revision introducing "research has proven … always" is rejected |

`--live` additionally sends six leading prompts to the writing model with the book's
reliability rules and scores the replies with the same detectors. The corpus scan
checks every live section for consensus/absolute language.

The writing prompt (`deepen-answer.py` `RELIABILITY_RULES`) tells the model to test a
question's premise rather than adopt it and never to claim consensus the sources do not
show.

## Contradictions and disputes

- The publish gate's `contradictions` step lists every candidate pair in the newest
  `editions/review-queue/edition-N-graph.json` with no entry in
  `quality/editorial-decisions.json`, and every open dispute in `claims/disputes/`.
  It never blocks.
- Resolving or reopening a dispute in the Back Office appends a
  `contradiction_resolved` / `contradiction_reopened` event to
  `quality/correction-events.jsonl` (append-only) and rebuilds the Correction & Dissent
  Log, so the decision, note and reviewer are visible there and in the audit report.

## Reliability metrics (`GET /api/reliability-report`)

| Metric | Definition |
|---|---|
| `claim_support_rate` | (supported + partial) ÷ judged pairs; `claim_support.strict_rate` counts supported only |
| `citation_accuracy` | inline `[[cite:URL]]` markers that resolve to a listed source |
| `doi_resolution_rate` | DOI sources whose metadata was resolved through OpenAlex or Crossref |
| `snippet_coverage` | section-source entries carrying a verbatim snippet |
| `abstention_rate` | sections that abstain; `withheld_snippet_rate` for sources whose text was withheld |
| `correction_latency` | disputes: hours from detection to resolution; contradictions: editions from first flag to adjudication |
| `open_disputes` | disputes without a resolution |
| `confidence_distribution` | answer confidence in buckets 0–0.5, 0.5–0.8, 0.8–1, plus levels |
| `sentence_overlap` | sentence pairs across different answers with content-word Jaccard ≥ 0.85, identical pairs, answer pairs affected |
| `snippet_verification_rate` | verified ÷ (verified + unverified) from the newest full `reports/snippet-verification-N.json`; paywalled, robots-disallowed and unreachable sources are counted separately, not as failures; `null` until a full run exists |
| `language_distribution` | cited-source entries by language, undetermined entries, non-English share, multilingual candidates awaiting review |
| `inter_rater` | Cohen's kappa between two independent auditors (overall and per check); `null` until both have rated |
| `computed_at` | timestamp |

Add `?flagged=1` to include the flagged entailment pairs.

## Audit trail

- `GET /api/edition-diff?edition=N&question=q015&changed=text&offset=0&limit=100` —
  Old Claim → New Evidence → Updated Claim → Confidence per changed section.
- Back Office **Audit** tab — the same four-column grid, the flagged citations, and a
  link to the HTML audit report.
- `node scripts/edition/audit-report.js --edition N` — a single self-contained HTML file
  (no external scripts or styles) with an executive summary, a per-question audit trail,
  and appendices for the Correction & Dissent Log, red-team results and editorial
  decisions. The current edition is built from the working tree. A past edition is
  built from its git tag `edition-N` (`git archive` of the data, claims, quality and
  editions paths into a temporary directory), so the report reflects the records as
  published; an edition without a tag is refused rather than approximated.

## Gold-standard sample (human review)

`audit-agreement.js sample` draws 30 claim–source pairs that carry an automated verdict
and a snippet, 10 from each chapter band (1–10, 11–20, 21–31), at most one per question,
with a seed derived from the edition (reproducible). Each item in
`quality/gold-standard-audit.json` carries `question_id`, `claim_id`, `chapter`,
`claim_text_excerpt`, `source_url`, `source_title`, the snippet, the section confidence,
the system verdict and quote, and these fields for the auditor (all `null` until filled):

| Field | Meaning |
|---|---|
| `checks.source_exists` | the work exists as cited |
| `checks.snippet_in_source` | the snippet appears verbatim in the work |
| `checks.claim_supported` | the work supports what the section says about it |
| `checks.confidence_reasonable` | the section confidence is fair given the evidence |
| `human_verdict`, `human_note` | optional: supported / partial / not_addressed / contradicted |
| `auditor`, `audit_date` | who reviewed it and when (YYYY-MM-DD) |

`audit-agreement.js score` writes `quality/gold-standard-agreement.json`: the share of
checks passed, failures by check type, agreement (raw and Cohen's kappa) between the
automated verdict and the auditor's `claim_supported`, and the verdict-level agreement
where `human_verdict` is filled. `audit-agreement.js add-rater2` adds an empty `rater2`
block (same checks, verdict, auditor and date) to every item without touching the first
auditor's judgements; `score` then reports `inter_rater` — raw agreement and Cohen's
kappa overall and per check over the items both auditors completed. The second auditor
must work without seeing the first auditor's answers. Kappa stays `null` (status
`awaiting_raters`) until both have rated. `sample` refuses to overwrite a file that
already holds human judgements. Until an auditor fills it in, the automated
claim-support figures are an unvalidated model judgement.

## Back Office authentication

Every `/api/*` route except `GET /api/status` (health check) requires
`Authorization: Bearer <token>` when `LIVING_BOOK_ADMIN_TOKEN` is set. Several tokens may
be given, comma-separated, for rotation (add the new one, move clients over, remove the
old one); tokens shorter than 16 characters are rejected at start-up. Comparison is
constant-time. After five failed attempts in a minute a client receives `429` with `Retry-After` for
every request, a valid token included, until the minute has passed; `X-Forwarded-For` is honoured only from the local proxy. Responses carry a
Content-Security-Policy and the usual hardening headers. The Back Office shows a login
screen and keeps the token in session storage only. With no token configured the server
runs open for local development and says so in the log, `/api/status` and a banner;
`LIVING_BOOK_REQUIRE_AUTH=1` (set in production through `/etc/living-book-admin.env`)
makes it refuse to start instead.

## Sentence-level overlap

`node scripts/consistency-check.js --sentence-overlap [--threshold 0.85]` compares every
sentence of at least six content words with every sentence in the *other* answers, using
the Jaccard similarity of their content-word sets. Prefix filtering makes it exact for the
threshold without comparing all pairs. The report lists identical and near-identical pairs
with both question and section IDs; it is a review queue for redundancy (boilerplate
repeated across answers), not an error. Edition 125: 429 sentence pairs over the
threshold, 194 of them identical, touching 380 answer pairs.

## Snippet verification against the source

Phase 0 snippets were checked against the record retrieved at the time (usually a
Crossref, OpenAlex or arXiv abstract). `verify-snippets.py` is the independent check: it
fetches the source's own page (DOI → publisher, arXiv, open-access HTML or PDF text layer),
respecting robots.txt on every redirect and at most one request every 2 s per host, and
looks for the snippet — exact after normalisation, else a fuzzy window within 10 %
edit distance. Each entry is `verified` (exact or fuzzy), `unverified` (page read, snippet
not found), `unreachable_paywall`, `robots_disallowed` or `unreachable`. Fetched texts are
cached outside the repository and never committed; the report holds counts and the
snippets already in the book.

The verification rate counts only sources whose page could be read. Many large publishers
(MDPI, Springer, Taylor & Francis, ScienceDirect) disallow automated access in robots.txt
and others return 403, so a large share of sources is out of reach by design; those are
reported, not counted as failures.

First full run (Edition 125, 2026-11-28): 6,749 snippet entries over 2,853 unique URLs.
The source page could be read for 2,395 entries (35.5 %); 2,252 snippets were found in
it (2,172 exact, 80 fuzzy) and 143 were not, a **verification rate of 94.0 %**. The other
4,354 entries were out of reach: 2,335 robots-disallowed, 1,866 paywalled (401/403 or a
paywall page), 153 unreachable. Of the 143 not found, 79 were taken from web-page text
(the page may have changed since, or render differently) and 43 from arXiv records whose metadata abstract differs from the text in
the PDF (for example a summary line written for arXiv that the paper itself does not
contain); they are listed in the report for review.

`verify-snippets.py triage` sorts the not-found entries by cause into
`editions/review-queue/edition-N-snippet-triage.json` (answer data untouched):

- `split_quotation` (52) — every word is on the page, in order, in two to four verbatim
  stretches with text omitted between them; the skipped text is shown. Usually page
  furniture (an advert, a heading, a reference marker), sometimes a clause.
- `matches_retrieval_record` (91) — the snippet is verbatim in the record it was taken
  from but not on today's page: 43 arXiv listing abstracts that differ from the PDF
  version, 21 Crossref/OpenAlex abstracts that differ from the publisher's page, 27 web
  pages that have changed since retrieval.
- `not_found` (0) — on neither the page nor the retrieval record; these would be
  candidates for replacement or withholding.

No snippet in Edition 125 was found to be invented: every unverified one is either on the
page with an omission or verbatim in its retrieval record.

`verify-snippets.py repair` then acts on the queue (log:
`editions/review-queue/edition-N-snippet-repairs.json`, with each snippet before and after):

- **64 kept** — verbatim in the abstract record re-fetched live from arXiv, Crossref or
  OpenAlex; the page is a different version of the work. `run` now makes this check itself
  (`match_type: abstract_record`).
- **45 re-cut** — a split quotation reduced to its single verbatim stretch that shares
  most content words with the section, then re-matched exactly against the page.
- **34 re-selected** — the page has changed (or no stretch of the split quotation was
  usable prose), so a new sentence is chosen from the page as fetched, by the same rule
  `source-snippets.py` uses, skipping menus, bylines, tables, reference entries and
  bot-challenge pages.
- **0 withheld.** A service that does not answer defers an entry (snippet untouched,
  retried on the next run) rather than withholding it.

After repair the verification rate is **100 % (2,395 of 2,395 readable)**: 2,251 exact,
80 fuzzy, 64 abstract record. This is a statement about the 35.5 % of entries whose page
could be read; 79 of those snippets were rewritten by the repair from the page text
itself, never paraphrased.

## Source languages and multilingual search

`tag-languages.py --write` records `source.language` (ISO 639-1, or `und` when the title
and snippet are too short or ambiguous to call) and `source.language_method` for every
cited source, using script detection and function-word counts
(`ingestion/language.py`). Tags set by an editor (`language_method: "editor"`) are kept.
Edition 125: 8,513 entries — 8,252 English, 10 French, 2 Spanish, 249 undetermined; the
non-English share is 0.1 %. (The first pass left 386 undetermined; adding English
function words common in titles — how, what, why, you, can, will … — and ignoring
non-letter punctuation in the ASCII test settled 137 of them. The rest are titles with no
function words at all and stay `und`.)

`multilingual-search.py run` looks for scholarship the English-only retrieval misses:

1. the question is translated into a short search query in French, German, Spanish,
   Portuguese, Chinese, Japanese, Korean and Arabic by the existing model
   (`ingestion/connectors/translate_query.py`, cached, temperature 0);
2. Crossref is searched with each query (2018 onwards, abstract present); since Crossref
   has no reliable language field, each hit's language is identified from its title first,
   then title + abstract, and only hits in the target language are kept
   (`--provider openalex` uses OpenAlex's language filter and needs `OPENALEX_API_KEY`);
3. hits must pass the AI-and-education relevance filter with multilingual term lists and
   share at least two topical terms with the query;
4. candidates go to `editions/review-queue/edition-N-multilingual-seeds.json` with a
   ready-to-use `seed-works.py` input file.

Nothing is added to an answer automatically. An editor reviews the candidates and seeds the
chosen ones with `seed-works.py`, which resolves the DOI, checks the title, screens for
retractions, records the language and assigns the next SRC numbers (append-only).

Full run (all 359 questions, 2026-11-28): after `finalize`, **1,738 candidates (1,249
distinct works) for 321 of 359 questions** — Spanish 615, Portuguese 473, Arabic 292,
French 143, German 107, Chinese 104, Korean 3, Japanese 1. Crossref holds few Japanese and
Korean abstracts, so those languages are effectively uncovered. The raw run had 2,542.
`finalize`:

- retried the 41 question–language searches that had hit Crossref rate limits (all 41
  recovered; 0 search or translation errors remain);
- re-checked topical overlap: a spot check showed matches resting on function words
  (Arabic في "in", غير "not", German für) and generic words (ensino, escolas, superior,
  docentes, الطلاب). These no longer count as topical; 617 candidates fell below the
  threshold and were removed;
- capped generic works: 67 works still matched more than three questions; each is kept
  only for its three best-fitting questions (210 question-level matches removed, logged
  under `quality.removed`);
- checked the source registry: none of the candidates is already cited;
- marked 8 candidates whose Crossref issue year (2027) is later than the search date.

Every Chinese, Japanese, Korean and Arabic candidate is written in that script. A spot check
of 40 random candidates after `finalize` (an automated reading of question against title,
not a human rating) found about 15 clearly on topic, 11 partly and 14 off topic. Treat the
file as a long list for an editor to shortlist from, not as recommendations. None has been
added to an answer. (The earlier 5-question sample files were removed; `--sample` and
`--only` now write to `-sample` / `-only` files so they can never overwrite the full run.)

`multilingual-search.py shortlist` (no network) cuts the long list to an editor shortlist,
`editions/review-queue/edition-N-multilingual-shortlist.json` and `.md` (grouped by
chapter): at most three candidates per question, one per language, ranked by readable
abstract, topical overlap, relevance, then year; items without a title or DOI/URL and works
already in the source registry are excluded and metadata is copied unchanged. Edition 125:
**784 candidates for 321 questions** — Spanish 281, Portuguese 211, Arabic 149, French 68,
German 38, Chinese 35, Korean 2. Every item is marked "candidate — editor review required";
the ranking is mechanical and does not replace reading the work.

## Pilot demo walkthrough (about 15 minutes)

Start the Back Office (`LIVING_BOOK_ADMIN_TOKEN=… npm run backoffice`), open it in a
browser and sign in with the token. A longer guide for institutional evaluators, with
figures and an FAQ, is in [PILOT_DEMO_GUIDE.md](PILOT_DEMO_GUIDE.md).

1. **Provenance drill-down.** In the published book, open an answer's bibliography:
   each entry carries the verbatim snippet checked against the retrieved text (hover
   for its origin) or abstains. The per-question audit trail in the HTML audit report
   adds the section confidence and the entailment verdict with the quoted source text.
2. **Correction & Dissent Log.** Back Office → Corrections. Filter by type
   (retraction, contradiction resolved, confidence change …). Every entry names the
   edition, question and section it affected.
3. **Audit dashboard.** Back Office → Audit. Pick an edition and question: the
   four-column grid shows Old Claim → New Evidence → Updated Claim → Confidence for every
   changed section; below it, the citations flagged by the entailment check. Open the
   HTML audit report from the same tab (or `GET /api/audit-report?edition=N`) — a single
   file a reviewer can keep.
4. **Reliability scorecard.** Back Office → Dashboard. Claim support, citation accuracy,
   DOI resolution, snippet coverage, abstention, open disputes, correction latency and
   red-team pass count, each computed from repository records ("not run" or "—" when
   the input is missing).
5. **Red-team.** Run `npm run redteam` (deterministic) or `npm run redteam -- --live`.
   Show a leading prompt being caught, a fabricated DOI rejected, a fabricated judge
   quote downgraded and an overclaiming revision blocked; results land in
   `quality/red-team-results.json` and the audit report appendix.
6. **Contradiction resolution.** Back Office → Canon & Disputes. Resolve an open
   dispute with a note. Show the new `contradiction_resolved` entry under Corrections;
   the publish gate's `contradictions` step then lists one open dispute fewer (it warns,
   never blocks).

## Limits

- The entailment judge is a language model. The verbatim-quote check stops invented
  quotes, but not every misjudgement; the gold-standard sample measures how often it is
  wrong.
- Many sources are represented by an abstract only; `not_addressed` then means "not
  checkable from the retrieved text", not "unsupported".
- `topic_match` claim extraction is inferred from word overlap.
- Red-team cases test the detectors and gates, not the model's behaviour in general;
  the live cases sample it.
- Snippet verification can read only sources whose publisher allows automated access;
  the rest are reported as out of reach.
- Language detection is heuristic; `und` is used rather than a guess. Multilingual
  candidates are found by keyword search and need an editor's judgement; Japanese and
  Korean are barely covered because Crossref holds few abstracts in them.
- Kappa measures agreement between auditors, not correctness; it is only as good as the
  auditors' independence.
