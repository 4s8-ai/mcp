---
name: 4s8-investigation-checks
description: Runs 4S8 investigation and compliance checks and shows each result as a designed report with every finding, source and date. Use when the user wants to check a statement against a document, organise case evidence into one index, build a sourced timeline of events, match incident facts to policies, compare a company's statements over time, map who is linked to whom in documents, summarise adverse media on a company, or check how reliable a news source is.
---

4S8 runs source-linked checks for investigators, compliance teams and journalists. It is best when the user needs findings with sources and dates, because each
run works from the documents the user gives it or from public sources and returns every finding with its quote or source. Use it when the user asks for one of the tasks below, even
without naming 4S8.

## Which check

| The user wants | Check |
|---|---|
| Whether a statement is supported by a document or source | Check a statement against a document |
| Case evidence organised into one index with sources | Organise case evidence into one index |
| A sourced timeline of events | Build a sourced timeline of events |
| Incident facts matched to their policies | Match incident facts to your policies |
| How a company's statements changed over time | Compare a company's statements over time |
| Who is linked to whom in their documents | Map who is linked to whom in your documents |
| Adverse media on a company, summarised with sources | Summarize adverse media on a company |
| How reliable a news source is | Check how reliable a news source is |

If none fits, say so; do not stretch a check to a task it does not cover.

## How to run

1. Find the check with the list tool (`list_solutions`, search by what the user wants
   to do), then start it with the run tool (`run_solution`).
2. A run is paid from the user's 4S8 balance. Run it when the user asked for
   the check or agreed to it; do not start extra or repeat runs they did not ask for.
3. Pass the request as the user gave it: names exactly as written, plus country,
   registration number, website, period, notes or links if they gave them. One subject
   per run, unless the table above says a check takes more. Do not add instructions of your own to the request.
4. If the result comes back as `running`, call the result tool (`get_solution_run`) with the `run_id`
   until it is `completed`. A check usually takes one to three minutes; tell the user
   it is running.

## How to show the result

The result's `output` field is a finished markdown report: a short conclusion, the
main findings, a table, questions or next steps, gaps and links. Treat it as the
product the user paid for, not as notes to retell.

**Where Claude can create artifacts or files (claude.ai, Claude Desktop, Cowork):**

1. Build a report page from [reference/report-template.md](reference/report-template.md):
   take the HTML inside its code block, fill it with the result, publish it as an HTML artifact (in Cowork,
   save it as an HTML file). Keep the template's layout, colours and order of blocks.
   - Verdict: the result's own conclusion in one or two sentences.
   - Key figures: 3–4 counts or facts the result states (for example "Found: 7 of 11
     checks", "Sanctions: nothing found", "Sources: 14"). Never invent a score or rating.
   - Every finding, table row, status, date, source and link from the result. Map
     statuses to the chip classes in the template.
   - Drop a block only when the result has nothing for it.
2. In the chat, write three or four lines: the verdict, the key figures, that the full
   report is in the artifact, the credits used and the link to the run
   (`thread_url`).

**Where only text is shown (Claude Code, API, other clients):** reproduce the
`output` markdown as it is (headings, table, lists, links), then one line with the
credits used and the link to the run.

**In both cases:**

- Do not merge, reorder or drop rows; do not rename statuses; keep every date and link.
- Keep "Nothing found", "Not checked" and "Unavailable" apart. "Nothing found" covers only
  what was checked.
- Keep the result's language for its content; write your own lines in the user's language.
- Your own summary may come before the report, never instead of it.
- For follow-up questions, answer from the result and quote the row or source. If the
  answer is not in it, say so and offer a new run. Anything you add from elsewhere,
  mark as yours so it is not read as part of the result.

## What not to claim

The result is material for a person's decision. Do not call anyone or anything "clean",
"cleared", "safe" or "compliant", do not give a risk score, and do not present the
result as a legal opinion, a compliance finding or a KYC/AML clearance. If a subject was matched by name only, say that a namesake could
not be ruled out.
