# Evidence Sorter: Final Product Requirements Document

**Eva Pastore** · ESTEEM GenAI course · Final Project, December 2026
**Live prototype:** [epastore412.github.io/EP-GenAI-Practice](https://epastore412.github.io/EP-GenAI-Practice/) · **Repository:** [github.com/epastore412/EP-GenAI-Practice](https://github.com/epastore412/EP-GenAI-Practice)

This document describes the prototype exactly as submitted at the Prototype Revision checkpoint. Anything not in that prototype is marked **Planned**.

## 1. Problem and primary user

**Primary user.** A graduate student or early-stage founder running sponsor-backed B2B customer-discovery interviews. The model user is an ESTEEM capstone student testing a few dozen assumptions across 50+ interviews for a corporate sponsor.

**Their need and context.** Right after each interview, the user has an auto-generated transcript, often 3,000–6,000 words, plus an assumptions tracker to update. They must find the sentences that matter and match each one to the right assumption, many of which overlap. They also have to keep *what was said* (the observation) separate from *what they think it means* (the interpretation). Doing this by hand is slow. Under deadline pressure, interpretations get logged as facts, and evidence that never gets logged makes an assumption look untested.

**Evidence the problem is real.** It comes from my own capstone. At Problem Framing I had seven transcripts totalling about 29,000 words, 33 assumptions, and a 50-tab tracker template that needed manual entry for every interview. Interviews were also scarce: 8 scheduled from 144 contacts reached. My capstone's go/no-go checkpoint depended on that evidence being complete and credible.

**Intended benefit.** A faster first pass from transcript to evidence, where every piece of evidence is an exact quote the user can trace and defend to an advisor or sponsor. The user, not the tool, decides what each quote means.

## 2. Central user journey

1. **Start.** The user opens the page and clicks **Sort My Interview**.
2. **Input.** They paste one transcript (one speaker turn per line, with labels such as `Interviewer:`) and their assumptions (`P1: statement`, one per line). They can optionally pick the interviewee; otherwise it is auto-detected.
3. **Analyze.** The product returns **evidence cards**. Each card shows:
   - the exact quote, its line number and speaker
   - the matched assumption, with the words that made it match highlighted
   - a "Verified in transcript" check
   - a **suggested** signal: Supports, Challenges, Mixed or Unclear
   - flags for weak matches and for answers that follow a leading question
4. **Review.** For each card the user can open **Context** (the surrounding lines), **Accept…** (read the context and *choose the signal themselves*), **Edit**, or **Reject**.
5. **Result.** The user exports a CSV of confirmed, verified rows for their tracker. A panel lists assumptions with no linked evidence yet, with a warning that the rules can miss evidence worded differently.

Fictional sample interviews (Typical 1, Typical 2, Messy, Off-topic, Leading questions) let anyone try the flow without real data.

## 3. Features and status

| Feature | Status |
|---|---|
| Three-screen flow (welcome, your interview, your evidence); opens empty for the user's own transcript | **Functional** |
| Choosing which sentences are evidence and matching each to an assumption | **Simulated** (keyword rules stand in for AI) |
| Suggested signal (Supports / Challenges / Mixed / Unclear) | **Simulated** (cue-word and negation rules) |
| Highlighted matching words on each quote | **Functional** (shows why the rules matched) |
| Word-for-word quote verification; edited quotes that no longer match cannot be accepted or exported | **Functional** |
| Context view of the lines around a quote | **Functional** |
| Confirm-to-accept: the user must choose the signal before a row can be exported | **Functional** |
| Weak-match and leading-question flags | **Simulated** (rules) |
| Interviewee auto-detection; filler and voicemail skipping | **Functional**, rule-based and **partial** (fails without speaker labels; the page warns) |
| "No linked evidence yet" gap panel with missed-evidence warning | **Functional** |
| CSV download and copy (confirmed, verified rows only) | **Functional** (download is blocked inside some embedded previews; copy works) |
| Clear messages for an empty transcript or missing assumptions | **Functional** |
| Fictional sample interviews | **Functional** |
| Live language model selecting quotes and suggesting signals, with a one-line reason | **Planned** |
| Multiple assumption tags per sentence | **Planned** |
| Saving sessions, accounts, tracker or Zoom integration, audio transcription | **Out of scope** (deliberate non-goals) |

## 4. AI role

| | |
|---|---|
| **Task** | Extraction and classification. Read a conversational transcript, pick the sentences that bear on the user's assumptions, match each to one assumption, and suggest whether it supports or challenges it. |
| **Inputs** | Transcript text with speaker labels, and the user's assumption list. Transcripts can contain names, company details and sponsor-confidential information. |
| **Outputs** | Draft evidence rows: the exact quote, line, assumption ID, suggested signal, flags, an observation and a draft interpretation. |
| **Place in the flow** | Between **Analyze** and the review cards. Nothing the AI produces is final until the user confirms it. |
| **Intended value** | Turns an hour of reading and copying into a short, traceable list to check. |
| **User control** | Every quote is verified against the transcript. The user reads the context, chooses the final signal, can edit or reject any row, and only confirmed rows are exported. |

**Why AI rather than rules, search or templates.** The checkpoint tests answer this directly:
- **Missed evidence.** When the Typical 1 interview was reworded, keyword rules found **1 of 6** answers. "Our couplings took five months to show up" means a lead-time problem, but shares almost no words with the assumption.
- **Wrong labels.** In Typical 2, the rules suggested a wrong or Unclear signal on **all 5** rows, and missed three relevant lines.

Search and templates have the same limit: they match words, not meaning. Judging whether a statement supports or challenges a hypothesis requires understanding it, which is the job a language model can do.

AI is *not* used for the parts that must be reliable: quote verification and export rules stay deterministic.

## 5. Implementation overview

```mermaid
flowchart LR
  A[User pastes transcript + assumptions] --> B[Parse: speaker turns, line numbers, assumption IDs]
  B --> C["Analysis (SIMULATED): keyword overlap, synonyms, negation and cue-word rules"]
  C --> D[Verify every quote word for word against the transcript]
  D --> E[Evidence cards: highlight, flags, suggested signal]
  E --> F{User review: Context, Accept + choose signal, Edit, Reject}
  F --> G[CSV of confirmed, verified rows]
```

- **Interface.** One self-contained page (`index.html`, HTML, CSS and JavaScript), hosted on GitHub Pages. It can also be opened offline.
- **Data.** Everything stays in the browser's memory. Nothing is sent to a server or saved, and refreshing clears it. The sample interviews are fictional.
- **Connected models or services.** None. No API keys or accounts.
- **How the simulation works.**
  - The page splits the transcript into lines and finds the interviewee (the speaker who talks most and asks fewest questions).
  - It skips filler and voicemail lines, and reduces each sentence and assumption to key words, using small synonym groups such as "backup", "shelf", "inventory" → stock.
  - A sentence matches when it shares at least two key words with an assumption. It is a **strong** match when it shares at least three and 40% of the assumption's key words.
  - Cue words set the suggested signal. A negation within three words flips a cue: "never delayed" challenges, while "delayed" supports.
  - A yes/no question from the interviewer about the same topic just before an answer adds the leading-question flag.
- **Manual steps.** The user reads the context, chooses every final signal, and pastes the CSV into their own tracker.

## 6. Evidence and decisions

Sources: [checkpoint test table](docs/revision.md#3-evaluation), [response to peer feedback](docs/revision.md#2-response-to-peer-feedback), [before-and-after comparison](docs/revision.md#before-and-after-same-inputs-v1-rules-vs-v2-rules), and [interpretation of results](docs/revision.md#what-the-evidence-tells-me).

1. **The verification gate is the product's most trusted feature, so it was kept unchanged.** All three peer reviewers singled it out. In every checkpoint test, no unverified quote could be accepted or exported, including when a quote was deliberately edited into invented text.
2. **Missed evidence was the most serious problem, but a manual fix made the tool confusing.** Two reviewers warned that "Still needs evidence" could call an assumption untested when the rules had simply missed it.
   - I tried their suggestion, a list of unmatched lines the user links by hand, and removed it because it cluttered the flow with non-evidence.
   - Instead, I improved the rules so the lines reviewers named now appear. In the before/after on the same inputs, the backup-stock line went from *not shown* to a P3 row, and "never delayed" went from Unclear to Challenges.
   - I also stopped counting weak matches as coverage, and reworded the gap panel to warn that silence is not proof.
3. **Labels need human judgment, so the user chooses the signal.** Typical 2's suggestions were wrong or Unclear on all 5 rows, so the user now chooses the signal with the context in front of them. In the risk test with leading questions:
   - the interviewer's own keyword-filled statement never became evidence
   - a one-word "Yeah." was skipped
   - both prompted answers were flagged
   - nothing could be confirmed without a chosen signal

**What the evidence supports.** Because the AI is simulated, these tests show that the **workflow and safeguards** work and that the example outputs are understandable. They support the value of a traceable, reviewable first pass. They do **not** measure how accurate a real model would be.

**What remains uncertain:**
- how well a language model would find paraphrased evidence, and how consistent its suggestions would be across repeated runs
- whether users actually save time compared with hand-coding (not timed)
- whether users will think about each signal rather than accept the suggestion

The tests used seven fictional interviews, not real ones.

## 7. Limitations and next priorities

**Supported use.** One de-identified, speaker-labelled English transcript at a time, with a short list of clearly worded assumptions. Treat the output as a first draft to review, not an analysis.

**Known constraints:**
- The rules miss evidence worded differently: 1 of 6 in the paraphrase test.
- Suggested signals are often wrong or Unclear.
- Each sentence maps to only one assumption.
- Transcripts without speaker labels may pull in the interviewer's words (the page warns).
- Download can be blocked inside embedded previews; Copy CSV works there.
- Nothing is saved between sessions.

**Most valuable next step.** Replace the simulated matching with a live language model behind a small server route, with the API key kept out of the repository. Keep word-for-word verification and user confirmation exactly as they are, and add a one-line reason to each suggestion. Then re-run the same checkpoint inputs, three times each, to measure missed evidence and label consistency. Finally, time a classmate on a de-identified transcript against hand-coding.

**Before using real interviews.** A live model would send transcripts to a model provider, so de-identification and the sponsor's consent are required first.
