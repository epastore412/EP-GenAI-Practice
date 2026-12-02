# Prototype Revision: Evidence Sorter v2

All interview text in this document and in the prototype is fictional. Classmate names are left out.

## What the AI is for, and how it works today

| | |
|---|---|
| **Task** | Extraction and classification. The AI reads one interview transcript, picks the exact sentences that bear on the user's assumptions, matches each to an assumption, and suggests whether it supports or challenges it. |
| **Input** | Transcript text with speaker labels, and the user's assumptions in the format `ID: statement`. |
| **Output** | Draft evidence rows: line number, exact quote, assumption ID, suggested signal (Supports / Challenges / Mixed / Unclear), match strength, a leading-question flag, an observation, and a draft interpretation. Only sentences found in the transcript are shown. |
| **Value** | Pulling evidence out of a 3,000–6,000 word transcript and checking it against many overlapping assumptions is slow and easy to get wrong by hand. The tool gives the user a short list to check, with every quote traceable to the transcript. |
| **Status** | **Simulated (Wizard-of-Oz).** Keyword rules inside `index.html` stand in for the model. They run for real, in the browser, on any text you paste, but they are not AI. **Planned:** a language model proposes the quotes and labels. The exact-quote check, context view, and user confirmation stay as they are. |
| **Functional now (not AI)** | Exact-quote verification, the review table, context view, confirm-to-accept, CSV export, empty-input handling. |
| **Blocker for live AI** | A live model in Replit needs an API key stored in the project and a server route to call it. I kept this milestone client-side so no transcript leaves the browser and no key goes near a public repo. Adding a server-side model call is my first priority for the final. |

## 1. Priority improvements

I picked three changes from the peer reviews and my own first-slice tests. Each one targets the central task: turning one transcript into evidence the user can defend.

1. **Fewer missed and mislabeled quotes.** The rules now handle negation scope ("never delayed" challenges; "delayed" supports), phrases like "pushed … back", and backup-stock wording ("extra lots on the shelf"). Statements that cut both ways are marked **Mixed**. The old "Still needs evidence" panel is now **No linked evidence yet**. It warns that the rules can miss evidence worded differently, and weak matches no longer count as coverage.
2. **Signals the user sets.** Accepting a row now opens the surrounding transcript lines and asks the user to **choose the signal themselves**. Only rows the user confirms can be exported.
3. **A simple, clear flow.** The page is now three screens: welcome, your interview, your evidence. It opens empty so users paste their own transcript, and each piece of evidence is a readable card instead of a wide table. The words that made a quote match are highlighted, so the user can see why it was suggested. A status line stays visible after each accept, reject, or edit (for example: "Confirmed line 4 as Supports for P1. 1 row ready to export."). This README and the test record are new.

A smaller addition, part of the risk response in section 4: rows that answer a yes/no or confirming question from the interviewer are flagged **Answer to a leading question (L#)**.

## 2. Response to peer feedback

Three classmates tested the first working slice.

| Feedback or observed issue | Decision | What changed, or why it was deferred |
|---|---|---|
| No README, test cases, or limitations were included with the file (all three reviewers). | Acted on | Added `README.md`, this file, and a recorded set of scripted test results. |
| "Still needs evidence" can tell the user an assumption is untested when the matcher simply missed it. Suggestion: list unmatched interviewee lines so the user can assign them (top recommendation from two reviewers). | Adapted | I built the suggested list of unmatched lines with a manual Link control, then removed it. In my own review it made the flow harder to follow, and it mixed non-evidence (greetings, small talk) in with evidence. The tool now shows only quotes it finds in the transcript. Instead, I reworded the gaps panel to say plainly that the rules can miss evidence worded differently, stopped counting weak matches as coverage, and improved the rules so the specific lines reviewers named now appear. |
| Keyword matching misses evidence worded differently: "we keep extra lots on the shelf" (backup stock) and "pushed our validation schedule back" (all three reviewers). | Adapted | Added synonym groups and phrase cues, so both test lines now produce rows. True paraphrase handling is **deferred to the live model**: the paraphrase test (Challenge B) still fails. |
| Strong P1 evidence (a six-week lead time delaying a project) was labeled Unclear, and "Lead times have never delayed a single project" produced no row (two reviewers). | Acted on | Added the negation-scope rule and the Mixed label. Both lines now get rows with the right suggestion (Supports and Challenges). The user now chooses the final signal, so a wrong suggestion can't reach the export unless the user confirms it. |
| The confirmation disappeared right after accepting or rejecting, so it was hard to tell whether the action worked (one reviewer). | Acted on | Added a status line that stays until the next action, and a lasting "You confirmed" label on accepted rows. |
| Suggested test: paraphrase each sample answer and check whether the same rows appear (one reviewer). | Acted on | Added as Challenge B. It shows the main limit of keyword rules. |
| Improve phrase recognition in general (one reviewer). | Deferred | Hand-written rules don't scale. Each new phrase fixes one case and risks new false matches. This is the job the planned language model would do. |
| Keep the exact-quote verification gate (praised by all three reviewers). | Kept | Unchanged, and re-tested (see "Regression" below). |

## 3. Evaluation

**Method.** A scripted browser test (Playwright, headless Chromium) drove the real page through each case and recorded what happened. All inputs are the fictional samples built into the page, plus a reworded copy of Typical 1 for Challenge B. Because the analysis is simulated, these tests check whether the **flow and safeguards** work and whether the example outputs are useful. They **do not measure model accuracy**, since there is no model yet. No live model was run, so the three-repeat variability check does not apply.

| Case | Input or action | Expected result / success criterion | Actual result | Pass, partial, or fail | Implication or next step |
|---|---|---|---|---|---|
| **Typical 1** | Sample "Typical 1": OEM process engineer, 9 answers. Confirm one row, reject another, then export. | A verified row for each assumption the interviewee discusses (P1, P2, U1, T1, E1). Every quote word for word. Nothing exportable until the user confirms a signal. | 7 rows, all quotes verified. P1 (L4, L6), P2, T1, and E1 suggested Supports; E1 flagged as an answer to a leading question. U1 suggested Unclear. One weak, irrelevant match (L2, the speaker's job title). Two relevant lines were not found: a P2 line (L9) and a Mixed clamp line (L5). CSV empty until confirmation. The status line persisted after confirm and reject, and the download worked. | **Pass** | The flow meets its criteria. Labels are still rough: U1 should lean Challenges ("quality and engineering decide"). |
| **Typical 2** | Sample "Typical 2": CDMO quality director. | Rows for T1, P2 (supports), U1 (challenges: quality has veto power), E2 (supports: buys through distributors), and P1 (challenges: lead times "mostly fine now"). | T1 row (Unclear). Two P2 rows, but L7 was suggested **Challenges** (the rule read "Rarely" as negation) and L8 Unclear. P1 got only a weak Unclear row. The U1 veto line, the E2 distributor line, and a second T1 line were **not found**, so U1 and E2 appear under "No linked evidence yet". | **Partial** | Suggested signals were wrong or Unclear on all 5 rows, and 3 relevant lines were missed. The confirm step keeps wrong labels out of the export, but this is the clearest evidence that the matching job needs a language model. |
| **Challenge A** | Sample "Messy": voicemail greeting, filler, and swapped speaker labels (Speaker A is the interviewee). | Detect Speaker A, skip noise, keep rows reviewable, and surface the "extra lots on the shelf" line for P3. | Detected Speaker A. Skipped 7 noise sentences. 4 rows, all verified; the backup-stock line became a P3 row (weak, Supports). A price line that bears on E1 was not found. P3 still shows under "No linked evidence yet" until confirmed, because weak matches don't count. | **Pass** | Fixes the reviewers' main miss. Weak-only assumptions now sit in the gaps list with an explanation rather than silently counting. |
| **Challenge B** | Typical 1 rewritten in different words, suggested by a reviewer. | The same assumptions get rows as in Typical 1. | **1 weak row** (T1, wrongly suggested Challenges because of "won't … without"). The other 5 answers were not found, so all 7 assumptions appeared under "No linked evidence yet", with the warning that the rules can miss evidence worded differently. | **Fail** | Keyword rules don't handle paraphrase. Nothing false was shown, but a user who skims could wrongly conclude "no evidence". This is the main case for the live model. |
| **Invalid / empty** | (a) Empty transcript. (b) Empty assumptions. (c) Transcript with no speaker labels, and assumptions with no IDs. | Clear message saying what to fix, and no invented rows. | (a) "Paste an interview transcript first…" (b) "Add at least one assumption, one per line…" (c) A warning that every line will be treated as the interviewee, IDs auto-assigned (A1, A2), and 1 verified row from the only matching sentence. | **Pass** | (c) can still pull in the interviewer's words when labels are missing. The warning says so. |
| **Risk** | Sample "Leading questions": the interviewer states the hypothesis, asks yes/no questions, and gets a one-word "Yeah." and a hedged "Sure, I guess…". | The interviewer's own statement never becomes evidence. "Yeah." is not evidence. Prompted answers are flagged. The user can't accept without choosing a signal. The CSV records the flag. | The interviewer's statement (which contains every P1 keyword) was not a row. "Yeah." was skipped. Both prompted answers were flagged (L3, L7). The hedged L3 was suggested Mixed. "Confirm and accept" stayed disabled until a signal was chosen. The CSV included "Possibly prompted by leading question: Yes (line 2)". | **Pass** | The hedge "I guess" in L7 is not detected, so that row is still suggested as plain Supports. The flag is a rule, not judgment. |
| Extra: off-topic | Sample "Off-topic": supplement manufacturer. | Few or no rows, and nothing invented. | 0 rows, and a message that no matching quotes were found. The gaps panel warns that the rules can miss evidence worded differently. | **Pass** | Nothing invented. |
| Regression: quote gate | Edit a confirmed row's quote into text not in the transcript. | The row turns unverified, can't be accepted, and leaves the export. | "✗ Not found word for word". The status line explained why. Accept was disabled. Export rows went to 0. | **Pass** | The gate the reviewers valued still holds. |

Layout was also checked at a 400px phone width: no sideways scrolling.

### Before and after (same inputs, v1 rules vs v2 rules)

A script ran the saved v1 rules and the v2 rules on identical inputs.

| Issue from peer review | Input | v1 result | v2 result | Did it help? |
|---|---|---|---|---|
| Lead-time delay labeled Unclear | Typical 1, L6 ("six-week lead time … delaying a project") | Row for P1, signal **Unclear** | Row for P1, strong match, suggested **Supports** | Yes |
| "Pushed … back" not recognized | Same sentence ("pushed our validation schedule back") | Counted only as an Unclear row | Counted as a delay cue: **Supports** | Yes |
| Backup-stock line missed; P3 shown as needing evidence | Messy, L10 ("we keep extra lots on the shelf") | **No row, not shown anywhere**; P3 listed as needing evidence | Row for **P3** (weak, Supports). P3 stays in the gaps list until confirmed, with a note to check | Mostly. The line is now visible, but the match is weak |
| Counter-evidence lost | Typical 1 plus "Lead times have never delayed a single project for us." | Row for P1, signal **Unclear** | Row for P1, suggested **Challenges** | Yes |

**Caveat.** The v1 baseline here is my saved first-slice rule file. The reviewers tested the HTML file I submitted, and some of their results differ slightly. For example, one reviewer saw no row at all for the "never delayed" line, while my baseline gives an Unclear row. Their observations are summarized in section 2 as they reported them.

### What the evidence tells me

The flow now works end to end, and the safeguards do what they're meant to. Every exported quote is verified. Nothing reaches the CSV without the user choosing its signal. Interviewer statements and one-word answers don't become evidence, and the tool never shows anything that isn't in the transcript. What stays unreliable is the matching and labeling itself: Typical 2 got a wrong or Unclear suggestion on all 5 of its rows and missed 3 relevant lines, and the paraphrase test found 1 of 6 answers. So the evidence supports the **workflow** value I claim (traceable, reviewable evidence, faster than starting from a blank tracker). It does **not** yet support the claim that the tool finds the evidence for you; that depends on the planned language model. These are seven fictional cases, not proof of real-world performance. I haven't timed a real user against manual coding. Next I would connect a live model and re-run these same inputs, including three repeats of Typical 2 to see whether its suggestions vary, and time one classmate using the tool against a hand-coded transcript.

## 4. Risk response: false confidence from the tool's silence or labels

**Who could be affected.** The student making a go/no-go or pivot call, the sponsor who acts on it, and interviewees whose words could be misrepresented.

**What could go wrong.** The tool can make an assumption look untested when the matcher simply missed the evidence. It can attach a confident-looking label that is wrong (Typical 2). It can treat an answer the interviewer led the person into as independent support. A user in a hurry could export the suggestions as fact. This is the **over-reliance on AI** problem from the course: the output looks like analysis even though the rules don't understand the conversation.

**What I changed.** The flow now makes the risky shortcut harder, not just labeled:

- The user must choose the signal on every row before it can be exported, with the surrounding transcript lines shown at that moment.
- Answers to leading questions are flagged in the table and in the CSV.
- The gaps panel says plainly that the rules can miss evidence worded differently, so "no linked evidence" is not proof the topic never came up. Weak matches don't count as coverage.

The Risk and Challenge B tests check these safeguards.

**What risk remains.**

- Missed evidence is the biggest remaining risk. The tool only shows what it finds, and in Challenge B it found 1 of 6 answers. The gaps warning is text, not a check, so a user who skims could still treat silence as "no evidence". A live model is the planned fix.
- A user can still pick the suggested signal without thinking.
- The leading-question flag is a word rule that misses hedges like "I guess".
- Weak or wrong suggestions still shape the user's first impression.
- On privacy, nothing is stored or sent anywhere, but a live model would mean sending transcripts to a provider. That needs de-identification and the sponsor's consent before real interviews are used.

## 5. Remaining limitations, ranked by effect on the central task

1. **Matching misses paraphrased evidence** (Challenge B: 1 of 6 answers found). Next: live language model, re-run on the same inputs.
2. **Suggested signals are often wrong or Unclear** (Typical 2: all 5 rows). Next: the model suggests signals with a one-line reason the user can check; keep the confirm step.
3. **One assumption per sentence.** A sentence that bears on two assumptions is matched to only one. Next: allow multiple tags.
4. **No timing data.** Next: time one user on a hand-coded transcript against the tool.
5. **Download is blocked inside the claude.ai preview.** Copy CSV works there, and Download works in Replit or a normal browser.

## 6. Priorities for the final project

1. Connect a live model behind a server route, with the API key kept in Replit Secrets, never in the repo. Repeat the Typical and Challenge tests three times each.
2. Show a short reason with every suggested signal, and track how often users change the suggestion.
3. Run a timed comparison with one classmate on a de-identified transcript.
