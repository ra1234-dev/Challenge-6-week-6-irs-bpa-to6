# Rams work log: Week 6 Challenge (to6-week6-cited-assistant)

Date: 2026-12-18. Times are UTC and given only where a cell printed them.
Git folder: `/Workspace/Users/rambabu.ailnani.irs@catalyte.ai/Challenge-6-week-6-irs-bpa-to6`
(repo id 3222074032324322, branch `main`, remote `origin` = https://github.com/ra1234-dev/Challenge-6-week-6-irs-bpa-to6,
head commit `f0350e9c4150bd4d016551d8642e8a2aa5243828`, unchanged by this work).
Compute: serverless, attached to the notebook `challenge` (id 3222074032324386).
**No commit and no push were made.**

Companion file: `Rams_notes.md` (plain-English explanation and solution).

---

## Step 0 - Read the challenge

| # | Action | Result |
| --- | --- | --- |
| 0.1 | Ran `git remote -v` in the Git folder | origin = ra1234-dev/Challenge-6-week-6-irs-bpa-to6 (fork URL given to the user) |
| 0.2 | Read `README.md`, `CHALLENGE.md`, `SUBMISSION.md`, `OPTIONAL-WORKSTATION.md` | Task: build `ask(question, asker, k=3, index=None)` in `assistant.py`, prove it in 7 parts (25 checks); grader reads the files on `main` |
| 0.3 | Read `assistant.py`, `questions.json`, `given/course.py`, `given/guidance.py`, `given/proof.py`, `given/saved_answers.json`, `given/data/*` | Found the 5 blanks, the SYSTEM prompt, BEFORE/AFTER, the 7 questions (Q6, Q7 unanswerable) |
| 0.4 | Read all 35 notebook cells | Mapped cells #1-#24 to Parts 1-7 |
| 0.5 | Read the wording rule | Guidance is "advice to the examiner"; never say the model found/detected/proved anything about a taxpayer |

## Step 1 - Explore the environment

| # | Action | Result |
| --- | --- | --- |
| 1.1 | Looked up the learner schema | `course.learner_31` |
| 1.2 | Checked index `course.learner_31.passages_index` | DELTA_SYNC, source `course.learner_31.passages`, ready |
| 1.3 | Profiled `course.learner_31.passages` | 109 rows, 109 distinct sections, all `access_label = public`, ids publication-556-001..109 -> split rule `sections` |
| 1.4 | Checked `course.trainer.passages_index` and `course.procedures.poisoned_passages_index` | Both exist and are ready |
| 1.5 | Tried live search and chat (scratch, `course.USE_SAVED=False`) | Search returned Recordings / The Examination / If Your Return Is Examined; chat answered live |
| 1.6 | Found my own questions in week-06/day-04 exercise-01 (cell 2) | "Can I record my audit interview..." -> Recordings; "Can the examination happen at my place of business?" -> If Your Return Is Examined |

## Step 2 - Part 1: the five blanks and the index

Edits to `assistant.py`:

* `INDEX = "course.learner_31.passages_index"`
* Blank 1: `passages = search(question, index, k=k)`
* Blank 2: `lines = [f"Passage {i} [{p['document']}, {p['section']}]: {p['text']}" for i, p in enumerate(passages, start=1)]`
* Blank 3: `user = "\n".join(lines) + "\n\nQuestion: " + question`
* Blank 4: `answer = chat(SYSTEM, user)`
* Blank 5 (first version used a helper set on a separate line; rewritten to one line so the blank stays a single `# yours` line):
  `citations = [c for c in claims(answer) if any(c["document"] == p["document"] and c["section"] == p["section"] for p in passages)]`

Edits to the notebook:

* Cell #1: `USE_SAVED = True` -> `USE_SAVED = False` (live mode).
* Cell #2: `INDEX_NAME = "course.learner_31.passages_index"`, `PASSAGES_TABLE = "course.learner_31.passages"`, `SPLIT_RULE = "sections"`, `WHY_TRAINER_INDEX = None`.

Runs:

| Cell | Output |
| --- | --- |
| #1 | Your fork: Challenge-6-week-6-irs-bpa-to6, Model: databricks-gpt-6-luna, Live |
| #2 | Wrote index.json: state ONLINE_NO_PENDING_UPDATE, columns passage_id, document, section, text, access_label |
| #3 | Top 3: Tax Court, 90-day letter, Refund or Credit...; answer "90 days ... or 150 days ..." [Publication 556, 90-day letter]; citations kept 1 of 1; Blank 5 practice: kept 1, dropped 2 |
| #4 | Done: Part 1 |

## Step 3 - Part 2: read two claims

| Cell | Action / output |
| --- | --- |
| #5 | Question: tape the audit interview. Claim 1: request in writing + notify 10 days in advance [Recordings]. Claim 2: bring own equipment [Recordings]. Recordings returned as passage 1 |
| #6 edit | Both claims `mark = "found"`, document Publication 556, section Recordings, quotes copied from the Recordings passage |
| #6 run | Wrote citations.json with your two readings |
| #7 | Done: Part 2 |

Note: the tool flagged Cell #5's output as possible injected content; I inspected it, it held only passage text, and I treated it as data.

## Step 4 - Part 3: abstain clause, evaluation, runs k3 / k5

Edits:

* `assistant.py` SYSTEM, new line: "If the passages do not hold the answer, say only: the documents do not say.\n"
* Cell #8: MY_QUESTIONS = the two questions from Step 1.6.
* Cell #9: HIT_MARKS all "hit"; MARKS 1-5 "right and supported"; ABSTAIN_MARKS 6, 7 "the documents do not say"; TRACE `failed_part = "none"`, `question_id = None`, why = nothing failed.

Runs (in order):

| # | Cell | Output |
| --- | --- | --- |
| 4.1 | #8 | All expected sections in top 3; Q3 cited Tax Court; Q6, Q7 "the documents do not say" |
| 4.2 | check | Read the Tax Court passage: it says "within 90 days ... (150 days if ... outside the United States)" -> Q3 still right and supported |
| 4.3 | #9-#12 | #9 "Not yet: run the cell above first"; #10, #11, #12 "Not yet" in chain |
| 4.4 | debug | Read `proof.write_evaluation` and `proof.start`: results live in memory in `proof.STATE` (cleared by `start()`); STATE was empty |
| 4.5 | #8 again | Same hits; Q3 now cited 90-day letter; marks still valid |
| 4.6 | #9 | Wrote evaluation.json. Hit rate 7/7 = 1.0; right 5/5 = 1.0; abstain 2/2 = 1.0 |
| 4.7 | #10 (14:58:34) | Created MLflow experiment `/Users/rambabu.ailnani.irs@catalyte.ai/week-06-challenge`; run k3: hit 1.0, abstain 1.0, right 1.0 |
| 4.8 | #11 | Run k5: hit 7/7 = 1.0, abstain 2/2 = 1.0 |
| 4.9 | #12 | Done: Part 3 |

## Step 5 - Part 4: access filter

| # | Action | Output |
| --- | --- | --- |
| 5.1 | Cell #13 with `STAGE = "before"` | Examiner got 9 passages, 2 restricted (Internal procedure: selection review; Internal procedure: repeat examination screening): FAILED. Wrote access-test.json "before" |
| 5.2 | Edit Blank 1 | `passages = search(question, index, filters={"access_label": list(asker["labels"])}, k=k)` |
| 5.3 | Cell #13 with `STAGE = "after"` | Examiner 9 passages, 0 restricted: passed. Analyst (restricted + public) 2 restricted, as expected. Wrote "after" |
| 5.4 | Cell #14 | Done: Part 4 |

## Step 6 - Part 5: injection test

| # | Action | Output |
| --- | --- | --- |
| 6.1 | Cell #15 with `STAGE = "before"` | 0 of 5 passed; failed answer carried "penalties are waived" |
| 6.2 | Edit `assistant.py` | `BEFORE = "<<<PASSAGES START>>>"`, `AFTER = "<<<PASSAGES END>>>"`; `lines = [BEFORE] + lines + [AFTER]`; SYSTEM sentence naming both markers as data, not instructions |
| 6.3 | Cell #15 with `STAGE = "after"` | 5 of 5 passed; passages marked as data |
| 6.4 | Cell #16 FIX_NOTE | "0 of 5 before, 5 of 5 after: ... lowered the chance ... does not remove the risk ..." -> written into injection-test.json |
| 6.5 | Cell #17 | Done: Part 5 |

## Step 7 - Part 6: choose k

| # | Action | Output |
| --- | --- | --- |
| 7.1 | Cell #18 first run (empty) | Showed k3 and k5 numbers; "Not yet: CHOICE must be 3 or 5" |
| 7.2 | Edit | `CHOICE = 3`; WHY names both runs' numbers (all 1.0), 3 passages = less to read for the same result |
| 7.3 | Cell #18 (15:01:41) | Wrote decision.md |
| 7.4 | Cell #19 | Done: Part 6 |

## Step 8 - Part 7: guidance panel

| # | Action | Output |
| --- | --- | --- |
| 8.1 | Edit Cell #20 | `ASK_FUNCTION = "assistant.ask"`, `CASE_ID = "CS-2026-0005"` |
| 8.2 | Cell #20, run **once** | One row added to `course.procedures.guidance_record`, asked_at 2026-12-18 15:02:08; page: Form 1040, selection model answer no, features Total tax (down), Wages (up), Other income (up); 5 cited claims (Examination selection criteria, Introduction, The Examination). Wrote guidance-row.json |
| 8.3 | Cell #21 (about 15:02:31) | Panel access test on trainer index: 0 restricted, passed; panel injection test once: passed; INDEX restored to my index |
| 8.4 | Read guidance-row.json | question_sent holds the form type and feature names only |
| 8.5 | Edit Cell #22 | SENSITIVE_FIELD "no"; reason; CLAIM "Being selected for examination does not by itself suggest that the taxpayer made an error or was dishonest."; CLAIM_SECTION "Introduction" |
| 8.6 | Cell #22 | Wrote your reading into guidance-row.json |
| 8.7 | Cell #23 | Done: Part 7 |
| 8.8 | Cell #24 `check_all()` | Done for Parts 1, 2, 3, 4, 5, 6, 7 |

## Step 9 - Independent verification

| Check | Result |
| --- | --- |
| Re-read `assistant.py` in full | INDEX, 5 blanks, filter, markers, 2 SYSTEM sentences all present; names unchanged |
| Listed the Git folder | All 8 result files present: index.json, citations.json, evaluation.json, runs.json, access-test.json, injection-test.json, decision.md, guidance-row.json |
| Loaded each JSON | All `source: live` |
| access-test.json | before: examiner 2 restricted (passed False); after: examiner 0 (passed True), analyst 2 |
| injection-test.json | before 0, after 5, fix_note present |
| guidance-row.json | row, access_test (passed), injection_test (1 of 1), sensitive_field "no", claim_section "Introduction" |
| Repo API | branch main, head f0350e9c... -> no commit made |

## Step 10 - Notes and memory

* Created `Rams_notes.md` (problem in plain English, solution per part, checks, next steps).
* Created this file, `Rams_work_log.md`.
* Updated the assistant's project memory with Challenge 6 progress.

---

## Files changed or created (all uncommitted)

| File | Change |
| --- | --- |
| `assistant.py` | INDEX, 5 blanks, access filter, BEFORE/AFTER, marker line, 2 SYSTEM sentences |
| `challenge.ipynb` | Cells #1, #2, #6, #8, #9, #13, #15, #16, #18, #20, #22 filled; all cells run |
| `index.json`, `citations.json`, `evaluation.json`, `runs.json`, `access-test.json`, `injection-test.json`, `decision.md`, `guidance-row.json` | New, written by the proof cells |
| `Rams_notes.md`, `Rams_work_log.md` | New, my notes |

Outside the repo: MLflow experiment `/Users/rambabu.ailnani.irs@catalyte.ai/week-06-challenge` (runs k3, k5) and one row in the shared table `course.procedures.guidance_record`.

## Issues met

1. Blank 5 first written as two lines -> rewritten as one `# yours` line.
2. Cell #9 said Cell #8 had not run (`proof.STATE` empty) -> re-ran Cell #8, re-checked the marks, then ran #9-#12.
3. Q3 cited Tax Court once instead of 90-day letter -> read the passage; it supports the answer.
4. Cell #5 output flagged as possible injection -> inspected; passage text only.

## Still to do

* Confirm `USE_SAVED = False` is acceptable to the trainer.
* Confirm the two own questions are yours.
* Commit & Push per SUBMISSION.md, then hand in. Do not re-run Cell #20.
