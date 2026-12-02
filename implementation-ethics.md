# Evidence Sorter: Implementation and Ethics Reflection

**Eva Pastore** · ESTEEM GenAI course · Final Project, December 2026

## Product judgment

I chose to do this project on this topic because I felt it was very relevant to the overall ESTEEM capstone experience, and is something that myself and my peers have struggled with. My ESTEEM capstone asks whether Ideal Tridon Group can enter the single-use bioprocessing market, and the answer rests on customer-discovery interviews, as all the other capstone do and early-stage entrepreneurial efforts. After every call I had a transcript of thousands of words and an assumptions tracker with dozens of overlapping hypotheses. It was overwhelming and confusing, especially with multiple interviews per week. I would go back to the transcript or recording and pull the most important quotes, decide which assumption each one spoke to, and keep what the person said separate from what I thought it meant. I wanted to use this project as an ideation of a tool that would do the first pass and take some of that burden away, without giving it full autonomy and keeping the ownership of the work.

That first pass through of the transcript is where I gave AI a role in this project. I framed the AI's job very specifically and narrowly as: **finding and tagging candidate evidence**. I purposefully did not ask it to summarize the interview or judge the assumption so that effort could remain in the hands of the entrepreneur. A summary would have likely been easier to build, but that defeats the purpose for the user. The user would need exact quotes and line numbers to extract specific evidence and to point to when they're making their important decisions. Because of this, I prioritized traceability and fact checking over automation. Every quote is able to be verified word for word against the transcript, and nothing is exported until the user has chosen the correct signal and if the assumption is supported or not.

My understanding of the product changed through the process of testing it. At first I thought the value was speed. After the checkpoint tests, I think the value is defensible, evidence-supported speed. This workflow is only useful if the user can trust that nothing shown is hallucinated and can clearly see what the tool might have missed. I also learned that missed evidence is a overlooked risk over wrong evidence, and this was definitely harder to design for, especially given nuances in transcripts. When a reworded interview went through the tool, it found 1 of 6 relevant answers, and it did not signal that anything was missing. That result moved my focus from adding features to being honest about what the tool's silence means.

## Building with AI

I built the prototype with Claude as a development partner. It wrote the HTML and JavaScript, the keyword rules, the scripted browser tests, and drafts of the documentation. It helped most with volume and speed:
- turning my requirements into a working page in one pass
- writing tests that drove the real page through every sample case
- reworking the visual design quickly each time I asked

The rules I gave it at the first milestone became the product's core safeguards: label the simulation, never paraphrase a quote, verify every quote, and don't invent evidence to fill the table.

AI assistance also created problems, and each one needed my judgment:
- **It kept proposing more, including more than I wanted.** Two classmates recommended listing every interviewee line the rules didn't match, so the user could link it by hand. Claude built that feature. When I used it, the flow became confusing: the list mixed greetings and small talk in with real evidence, and it shifted work back onto the user. I had it removed, so the tool shows only quotes it actually finds in the transcript. To keep the reviewers' underlying concern, I asked for two other changes instead: improved matching rules, and a gap panel that warns plainly that the rules can miss evidence worded differently. This is my clearest example of revising an AI suggestion. The suggestion was reasonable, but it didn't fit the user.
- **It added a browser download permission I didn't want.** I declined publishing that version and kept the simpler Copy CSV option.
- **It drifted visually.** I rejected a monospaced "typewriter" font and then italic text because they made the tool harder to read.
- **It built on the wrong version.** Claude revised its own backup copy of the prototype, not the exact file my classmates had tested. That makes my before-and-after comparison slightly different from what reviewers saw, and the revision document has to say so.
- **The pieces didn't all reach the repository.** The README linked to documentation files that were never uploaded, so the links broke. AI can produce a complete set of files quickly, but checking that they actually arrive, in the right places, is still my job.

Testing was the other place my judgment mattered. Claude wrote and ran the tests, so in effect the tool was grading itself. I treat those results as evidence about the workflow, not as proof. I also made sure the documents call the analysis simulated everywhere, including in the app's header.

## Risks and trade-offs

**Risk 1: over-reliance on the tool's output.** This is the risk I designed around, and it ties to the course theme of over-reliance on AI. In human-factors research the same pattern is called **automation bias**: people trust an automated aid more than they should and stop checking it (Parasuraman & Riley, 1997). In Evidence Sorter it can happen in two ways:
- **Trusting a label.** In my Typical 2 test, the suggested signal was wrong or Unclear on all five rows. One quote was labeled "Challenges" only because the interviewee said "Rarely."
- **Trusting silence.** In the paraphrase test, five of six real answers produced no card at all. A user could read "No linked evidence yet" as "this assumption was never discussed."

The people affected go beyond the user. A student who acts on these outputs could tell a sponsor that a market need doesn't exist, or that it does, on the basis of a keyword match. The sponsor might then allocate capital on that conclusion. Interviewees are affected too, because their words could be attached to claims they did not make, especially when the interviewer asked a leading question and the person simply agreed.

**Risk 2: privacy and confidentiality of interview data.** Discovery transcripts contain real names, employers, supplier relationships, prices and plans, and my capstone interviews are covered by a sponsor agreement. Interviewees spoke to a student, not to a software company. The current prototype avoids this risk by design:
- It runs entirely in the browser.
- It sends nothing anywhere and saves nothing; refreshing clears it.
- The repository contains only fictional samples.

But the most valuable next step, a live language model, would send transcripts to an outside provider. That creates a real trade-off: better matching in exchange for moving confidential data outside the user's control.

There is also an ownership question. The quotes belong to the interviewees, and the conclusions belong to the researcher. A tool that drafts interpretations ("may support P1") risks blurring whose judgment a conclusion reflects.

## Safeguards and limits

The safeguards I built target the shortcut, not just the warning label.
- **Every quote is verified** against the transcript. An edited quote that no longer matches cannot be accepted or exported. All three peer reviewers praised this gate, and every checkpoint test confirmed it held.
- **The user chooses the signal.** Accepting a card opens the surrounding transcript lines and requires the user to pick the signal. The tool's guess is only a suggestion, and "Confirm and accept" stays disabled until a choice is made.
- **Leading questions are flagged.** In the risk test, the interviewer's own keyword-filled statement never became evidence, a one-word "Yeah." was skipped, and both prompted answers were flagged in the card and in the export.
- **Missing evidence carries a warning.** The gap panel says the rules can miss evidence worded differently, and weak matches no longer count as coverage.

My evidence shows these safeguards work mechanically. It does not show that they change behavior. A hurried user can still pick the suggested signal without thinking, and the missed-evidence warning is text, not a check. Those are the honest limits. The leading-question flag is itself a word rule: it missed the hedge in "Sure, I guess we'd pay a premium." On privacy, the current safeguard is simply not collecting anything. Before a live model is connected, I would need de-identification before upload, the sponsor's agreement, and a provider whose data terms fit confidential interviews. All of my evidence comes from seven fictional interviews, and I haven't timed a real user, so how much time the tool really saves is still an open question.

## Course concepts

**Over-reliance on AI (automation bias).** This concept explains why my main design choice is the confirmation step rather than better labels alone. Better labels would make users trust the output more, and so check it less. Requiring the user to read the context and choose the signal is a small, deliberate source of friction that keeps the human in the decision. Highlighting the matched words serves the same purpose: it shows *why* a card appeared, so its weaknesses are visible.

**Wizard-of-Oz prototyping.** The course allowed simulating the AI. The technique is to stand in for intelligent behavior so the experience can be tested before the technology is built (Dahlbäck, Jönsson & Ahrenberg, 1993). My keyword rules let me test the workflow, the safeguards and peer reactions without an API key or sending data anywhere. The method also has a limit I had to respect: a simulation can't tell you how well the real AI will perform. That is why my documents separate evidence about the experience from untested claims about model accuracy. The paraphrase failure is a useful result precisely because it shows where a real model has to earn its place.

## Entrepreneurial learning

The biggest lesson is that in an AI product the safeguard can be the product. My classmates criticized the matching, which was mediocre. What they praised was that every quote was real and every decision was theirs. For a startup, that changes the pitch from "AI analyzes your interviews" to "a first pass you can defend." I think the second is more honest and more likely to earn trust from careful users.

The second lesson is about evaluation. A good test is one designed to break your claim. The paraphrase test, suggested by a classmate, did more for my understanding than all the cases that passed. It told me exactly which component needs AI and which should never use it. Quote verification must stay deterministic; meaning-matching needs a model.

Both lessons apply directly to my capstone. My capstone relies on the same evidence discipline: observations logged separately from interpretations, and conclusions only as strong as the quotes behind them. Building this tool made me more careful about the difference between "no evidence" and "evidence I didn't capture." That matters when a go/no-go decision for a sponsor depends on interview data. For a future venture, I would start the same way: simulate the intelligent part, test the workflow and its failure modes with real people, and only then pay for the model.

## References

- Parasuraman, R., & Riley, V. (1997). Humans and automation: Use, misuse, disuse, abuse. *Human Factors, 39*(2), 230–253.
- Dahlbäck, N., Jönsson, A., & Ahrenberg, L. (1993). Wizard of Oz studies: Why and how. *Knowledge-Based Systems, 6*(4), 258–266.
- Evidence Sorter checkpoint documentation: [test table, peer feedback response, and risk response](docs/revision.md).
