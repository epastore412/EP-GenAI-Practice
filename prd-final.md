# Evidence Sorter: Final PRD

Eva Pastore · ESTEEM GenAI course · Final Project, December 2026

Live prototype: https://epastore412.github.io/EP-GenAI-Practice/

Repository: https://github.com/epastore412/EP-GenAI-Practice

This PRD describes Evidence Sorter as I submitted it at the Prototype Revision checkpoint. I did not change the prototype for the final. Anything that isn't in the submitted version is labeled as planned.

Problem and primary user:

Evidence Sorter is for someone running customer-discovery interviews who has to turn each conversation into evidence for a decision. The user I had in mind is an ESTEEM student like me: someone doing sponsor-backed B2B interviews and testing a long list of assumptions over 50+ conversations.

I built it because of my own capstone with Ideal Tridon Group. After every interview I had an auto-generated transcript, which usually had thousands of words, and an assumptions tracker to update. I had to find the quotes that mattered and figure out which assumption each one correlated with, and a lot of my assumptions overlap. Then I would have to log what the person actually said separately from what I thought it meant. At the start of the semester I had seven transcripts, 33 assumptions, and a tracker template with 50 tabs to fill in by hand. Interviews were also difficult to get ahold of, so I didn't was to lose any valuable evidence from any of them.

When I was rushed, a lost sight of the important evidence that I found in my interviews. My own interpretations ended up in the "observation" column. And evidence I never logged made an assumption look like it hadn't been tested at all. What I wanted was a faster first pass, where every piece of evidence is an exact quote I can point to, and where I still decide what each quote means.

Central user journey:

The user opens the page and clicks "Sort My Interview". They paste one transcript, with each speaker turn on its own line and labeled (for example `Interviewer:`). They also paste their assumptions, one per line, as `ID: statement` (for example `P1: Lead times delay assembly builds`). The tool picks out the interviewee automatically, or the user can choose them.

After they click on "analyze" and the tool will show a set of evidence cards. Each card will contain:
- the exact quote, with its line number and speaker, and a check showing it appears in the transcript word for word
- the assumption it was matched to, with the matching words highlighted
- a suggested signal (Supports, Challenges, Mixed or Unclear)
- flags if the match is weak or the answer came right after a leading question

The user will the go through each of the cards. Within these cards, they can open "Context" to read the lines around the quote, "Edit" or "Reject" a card, or click "Accept". Accepting shows the context and asks the user to choose the signal themselves. Once they're done, they export a CSV of only the confirmed, verified rows and paste it into their tracker. A panel at the bottom lists assumptions with no linked evidence yet, with a reminder that the tool can miss evidence worded differently. There are also five fictional sample interviews, so anyone can try it without real data.

Features and status:

| Feature | Status |
|---|---|
| Three screens (welcome, paste your interview, review your evidence); the page opens empty | Functional |
| Picking which sentences are evidence and matching them to assumptions | Simulated (keyword rules) |
| Suggested signal: Supports / Challenges / Mixed / Unclear | Simulated (cue-word and negation rules) |
| Highlighted matching words on each quote | Functional |
| Word-for-word quote check; an edited quote that no longer matches can't be accepted or exported | Functional |
| Context view of the surrounding lines | Functional |
| User must choose the signal before a row can be exported | Functional |
| Weak-match and leading-question flags | Simulated (rules) |
| Interviewee detection and skipping filler or voicemail lines | Partial (depends on speaker labels; the page warns if they're missing) |
| "No linked evidence yet" panel with a missed-evidence warning | Functional |
| CSV download and copy | Functional (download can be blocked inside some embedded previews, but copy works) |
| Messages for an empty transcript or missing assumptions | Functional |
| Fictional sample interviews | Functional |
| A live language model that finds quotes and suggests signals with a short reason | Planned |
| Tagging one sentence to more than one assumption | Planned |
| Accounts, saved sessions, tracker or Zoom integration, transcription | Out of scope |

AI role:

I gave AI a specific role in this project. It's job is to read a transcript and find the sentences that matter for my assumptions. For each one, it matches the sentence to an assumption and suggests whether it supports or challenges it, or it could have a mixed review signal. The inputs are the transcript and the assumption list and the output is a set of draft evidence cards. The AI sits between clicking Analyze and the user's review, and nothing it produces is final until the user approves and fact checks it. Every quote gets checked against the transcript, and the user reads the context and picks the signal before anything is exported. The value that AI involvement offers is turning an hour of reading and copying into a short list I can check quickly and makes interview analysis much faster and manageable. 

Right now, this part is simulated with keyword rules, and my testing showed why that isn't good enough. When I reworded the Typical 1 interview, the rules found only 1 of the 6 relevant answers. For example, "our couplings took five months to show up" is clearly a lead-time problem, but it barely shares any words with my assumption. In the Typical 2 interview, the suggested signal was wrong or Unclear on all 5 cards. Search and templates have the same weakness, because they match words, not meaning. Deciding whether someone's answer supports or challenges an assumption takes understanding the sentence, and that's what a language model is for. I purposely kept AI out of the parts that need to be exact and evidence based, the quote check and the export rules are plain code and the user needs to approve them.

Implementation overview:

Evidence Sorter is a single web page (`index.html`) built with HTML, CSS and JavaScript and hosted on GitHub Pages. There is no server, database, account or API key. Everything runs in the browser and is cleared on refresh, so no transcript is sent or saved anywhere.

```mermaid
flowchart LR
  A[Paste transcript and assumptions] --> B[Split into speaker lines and assumption IDs]
  B --> C[Simulated analysis: keyword rules]
  C --> D[Check every quote word for word]
  D --> E[Evidence cards]
  E --> F{User reviews and chooses the signal}
  F --> G[CSV of confirmed rows]
```

The page splits the transcript into lines and picks the interviewee It skips filler and then boils each sentence and each assumption down to key words, using a few small synonym groups (for example "shelf", "backup" and "inventory" all count as stock). A sentence matches an assumption if they share at least two key words. It counts as a strong match if they share at least three, covering 40% of the assumption's key words. Cue words set the suggested signal, and a negation within three words flips it, so "never delayed" challenges while "delayed" supports. If the interviewer asked a yes/no question on the same topic right before the answer, the card gets a leading-question flag. The manual steps are reading the context, choosing each signal, and pasting the CSV into my tracker.

Evidence and decisions:

My evidence comes from the checkpoint: the [test table](docs/revision.md#3-evaluation), the [response to peer feedback](docs/revision.md#2-response-to-peer-feedback), the [before-and-after comparison](docs/revision.md#before-and-after-same-inputs-v1-rules-vs-v2-rules) and my [interpretation of the results](docs/revision.md#what-the-evidence-tells-me). Three findings shaped the product.

First, the word-for-word quote check was the feature people trusted most, so I left that aspect alone. All three classmates who reviewed the prototype pointed it out as the strongest part. It held in every test, including when I deliberately edited a quote into something the interviewee never said.

Second, any sort of missed evidence was the biggest problem. Two reviewers warned that "Still needs evidence" could make an assumption look untested when the rules had simply missed the quote. Their suggested fix was a list of unmatched lines that I could link by hand. I tried it and took it out, because it filled the screen with small talk and made the tool confusing. Instead I improved the rules so the lines they pointed out now show up. Running the same inputs before and after, the "extra lots on the shelf" line went from not showing at all to a P3 card. "Never delayed" went from Unclear to Challenges. I also stopped counting weak matches as coverage, and reworded the gap panel so it says plainly that silence isn't proof.

Third, the suggested labels weren't reliable enough to trust on their own, so the user picks the signal. In the leading-questions test:
- the interviewer's own statement never became evidence
- a one-word "Yeah." was skipped
- both prompted answers were flagged
- nothing could be confirmed until a signal was chosen

Because the AI is simulated, these results tell me the workflow and safeguards work and that the example output makes sense to a user. They don't tell me how accurate a real model would be. I still don't know how well a model would catch reworded evidence, or how consistent its suggestions would be from run to run. I also haven't timed anyone, so I don't know how much time the tool actually saves, or whether people will stop and think about each signal instead of just accepting my suggestion. All seven test interviews were fictional.

Limitations and next priorities:

Right now Evidence Sorter works best for one de-identified and speaker-labeled English transcript at a time, with a short list of clearly worded assumptions. The output from Evidence Sorter should be treated as a first draft to review, not as a finalized analysis. It has these limits which need to be watched for when using:
- It misses evidence that's phrased differently than what the model is expecting: 1 of 6 in the reworded test.
- The suggested signals are often unclear.
- Each sentence can only be tied to one assumption, not multiple, even when there could be nuances in the transcript or context.
- Transcripts without speaker labels can pull in the interviewer's own words, though the page warns about this.
- Nothing is saved between sessions.

If I kept going and iterating on this model , the most valuable next step would be replacing the keyword rules with a real language model behind a small server. I would keep the word-for-word check and the user's confirmation exactly as they are, and add a short reason to each suggestion and re-run the same checkpoint tests three times each to measure missed evidence and consistency. I think it also could be a cool idea to time a classmate using the tool against coding a transcript by hand, and see how efficient the tool actually is to someone from an outside perspective.
