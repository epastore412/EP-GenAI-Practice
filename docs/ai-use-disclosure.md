# AI-Use Disclosure

**Eva Pastore · Evidence Sorter**. Covers the checkpoint (Prototype Revision) plus a short update for the final project.

## Tools used

- **Claude (Anthropic), in claude.ai:** problem-framing outline, prototype code, test scripts, documentation, the final PRD and reflection drafts, and the pitch slide.
- **Replit Agent:** used for the first working slice. **[Eva: confirm or delete this line.]**
- **GitHub Pages:** hosts the live prototype. It is not an AI tool.
- **No AI runs inside the product.** The analysis is simulated with keyword rules (see "AI inside the product").

## Development assistance

- **Writing and planning:** Claude turned the assignment brief and my capstone context into the problem-framing outline, which I then corrected.
- **Code:** Claude wrote the HTML/JavaScript prototype: the analysis rules, evidence cards, quote verification, and CSV export. For the revision it added confirm-to-accept, negation handling, the leading-question flag, word highlighting, and several design passes I requested.
- **Testing:** Claude wrote and ran scripted browser tests on every sample case and a before/after comparison of the v1 and v2 rules, and recorded the results.
- **Documentation:** Claude drafted the README, `docs/revision.md`, and this disclosure from the test output and my peer reviews.

## Representative prompts

1. **"Prepare a concise problem-framing document addressing the sections below."** (Problem Framing.) The first draft skipped sections 2, 4, 5, and 6, because I had only pasted part of the brief. I pasted the full assignment and asked for "an outline… only 1–2 pages and kept very simple." It then covered all six sections.
2. **"You are my AI development partner. Help me build, test, and document a small Replit prototype… If you simulate analysis… clearly label that behavior as simulated… Never paraphrase text in the quote field."** (First Working Slice.) This produced the v1 page, fictional samples, and a test run. The rules I set in this prompt became the product's core safeguards: label the simulation, verify every quote, and don't invent evidence.
3. **"Iterate the product based on this assignment's instructions,"** followed by my three peer reviews. (Prototype Revision.) This produced v2, the test cases, the before/after comparison, and the checkpoint documents. Later prompts changed the design: "use this one as an example… simple and easy to follow," "the font to be easy to read, not typewriter font," and "I don't want italicized font."

## Human judgment

- **Corrected:** the first problem-framing outline left out four required sections. I supplied the full brief and had it redone.
- **Removed:** Claude built a "Not linked: review manually" list, suggested by two reviewers, where unmatched lines could be linked by hand. I tried it and had it removed because it made the tool confusing. I want the tool to show only evidence it actually finds in the transcript, so the gap panel now warns about missed evidence instead.
- **Rejected:** a version that published the prototype with an extra browser download permission. I kept Copy CSV instead.
- **Design:** I rejected the monospaced "typewriter" font and then all italic text because they made the tool harder to read. I also asked for the page to open empty, so users paste their own transcript rather than seeing a pre-filled sample.
- **Decided:**
  - to keep the analysis simulated and client-side, rather than adding an API key to a public project
  - that the user, not the tool, sets the final signal on every row
  - to host on GitHub Pages
- **Chose priorities from peer feedback:** acted on the "no README" and "confirmation disappears" feedback, adapted the missed-evidence and phrase-matching feedback, and deferred general paraphrase handling to a future live model.

## Verification

- **Done:** Scripted browser tests ran the real page on every fictional sample and checked the safeguards: quote verification, confirm-to-accept, and empty input. A before/after script compared the v1 and v2 rules on identical inputs. Layout was checked at phone width and in dark mode. I reviewed the prototype in the browser through several design rounds.
- **Limits of that verification:** Claude wrote the tests it then ran, so they show the workflow behaves as designed, not that the rules are accurate. The keyword lists were written by AI and checked only against fictional samples.
- **Still needs checking:** behavior on a real, de-identified transcript; timing against hand-coding; and any live-model behavior, which is untested because no model is connected.

## AI inside the product

| | |
|---|---|
| Task | Extract exact quotes from a transcript, match each to an assumption, and suggest a signal |
| Inputs | Transcript text with speaker labels, and assumptions as `ID: statement` |
| Outputs | Draft evidence cards quoting the transcript word for word; the user confirms each one before export |
| Current status | **Simulated (Wizard-of-Oz):** keyword rules inside `index.html`. Verification, review, and export are fully functional |
| Planned | A language model proposes quotes and signals with a short reason. The exact-quote check and user confirmation remain |

## Final project update (December 2026)

- **Prototype unchanged.** The submitted prototype is the checkpoint version. No new code, features, or tests were added for the final.
- **Documents:** I used Claude to draft `prd-final.md` and `implementation-ethics.md` from the checkpoint tests, peer feedback, and my earlier project work, and to restore checkpoint documents missing from the repository. I reviewed them against my project before submitting. **[Eva: confirm once you have read both.]**
- **Slide:** Claude built the one-page pitch slide from screenshots of the prototype. I asked for simpler text and larger screenshots, and had the key finding reworded so it reads plainly: "When answers were phrased differently, it found just 1 of 6."

No credentials, API keys, or real interview data are in this repository.
