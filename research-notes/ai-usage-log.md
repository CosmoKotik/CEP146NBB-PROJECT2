# AI Usage Log

A record of every time we used AI during research, writing, fact-checking, and editing.
We will use these entries as real examples in `reflection.md` (sections B2 and B3).

**How to add an entry:** Copy the template below and paste it under **your own section**.
Add new entries to the bottom of your section only — this helps prevent merge conflicts.

---

## Template

<!--
#### Entry #__ — [Name], [Date]
- **AI tool:**
- **What I asked:**
- **What the AI answered:** (brief summary)
- **Accuracy:** ✅ Correct / ⚠️ Partly correct / ❌ Incorrect
- **How I verified it:** (source used for comparison)
- **Notes:**
-->

---

## Adrian's Entries

#### Entry #1 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code, using web search and page fetching
- **What I asked:** Find our chosen topic in the GitHub Discussions, read the main reference link, and write a research plan.
- **What the AI answered:** Found the topic in Discussion #8 (Canada's "AI for All", June 4, 2026) and wrote the plan in issue #10. The plan said our proposal was wrong to describe "six pillars" because the PM's release lists three.
- **Accuracy:** ⚠️ Partly correct
- **How I verified it:** Compared against ISED's strategy document and Minister Solomon's June 5, 2026 release, which both list **six** pillars (grouped under three priorities). Our original "six pillars" was right; the AI's correction was wrong because it only read one source.
- **Notes:** Good example for reflection B3. The AI drew a conclusion from a single source. Checking the official strategy document fixed it.

#### Entry #2 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code, using web search and page fetching
- **What I asked:** Research the background, timeline, key facts, people, social impact, criticism and future outlook, using only facts with sources, and draft `research-notes.md` and `SOURCES.md`.
- **What the AI answered:** Gathered 22 sources (government releases, the strategy PDF, LEGISinfo, news and expert commentary) and drafted the notes with a citation for every fact.
- **Accuracy:** ⚠️ Partly correct (needs Summer's review)
- **How I verified it:** Key figures (targets, funding amounts, dates) were cross-checked between at least two sources where possible, e.g. the strategy PDF and Baker McKenzie for the $500M, $700M, $50M and $200M amounts. Items that did not match or could not be confirmed were moved to "Open Questions" in the notes.
- **Notes:** The AI found several small mismatches between sources: "over 11,000" vs "over 11,300" consultation participants; February 2 vs February 5, 2026 for the consultation summary; the reported "$2.3 billion" total does not appear on the official pages. One law firm page also gave a different introduction date for Bill C-27 than expected, so that date was left out.

#### Entry #3 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code
- **What I asked:** Check the AI's own draft for claims that were not backed by a source.
- **What the AI answered:** It removed an unsourced job title for Michael Geist and a general claim that "supporters see it as a long-needed plan", replacing it with a cited industry reaction.
- **Accuracy:** ✅ Correct
- **How I verified it:** Checked that every remaining sentence in the notes has a numbered citation that appears in `SOURCES.md`.
- **Notes:** Even when told to use only sourced facts, the AI added small unsourced details in its first draft.

#### Entry #4 — Adrian, December 10, 2026

- **AI tool:** OpenAI Codex, using web search, Git, and the GitHub CLI.
- **What I asked:** “Review the repository and the research files. Create and work in a separate repository. Review PROJECT-STATUS.md and start working on task 2. Research Review. Make sure everything in the research is accurate, and contains real information. Complete every step from task 2, assign me to the task, and update the progress as you move.  Do not touch ai-usage-log.md. Commit and push often, at the end create a PR review. Start immediately.”
- **What the AI answered:** Codex fact-checked and proofread the research notes, resolved all six open questions, and updated `SOURCES.md` and `PROJECT-STATUS.md`. It assigned me [Issue #15](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/15), pushed four commits to a separate fork, and opened [draft PR #16](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/16). It posted its verification as a review comment and requested Summer’s review.
- **Accuracy:** ✅ The key corrections were supported by the cited sources. Summer’s review is pending.
- **How I verified it:** Codex checked all 35 citations against `SOURCES.md`. It confirmed the consultation summary was online by February 2 using the [House committee transcript](https://www.ourcommons.ca/documentviewer/en/45-1/SRSR/meeting-22/evidence) and checked the 68% data centre opposition figure against the [original Angus Reid Institute survey](https://angusreid.org/ai-regulation-canada/).
- **Notes:** Good example for reflection B2. Codex found that [Budget 2026](https://budget.canada.ca/2026/report-rapport/chap5-en.html) describes $2.7 billion in initial cash-basis investment, while [The Globe and Mail’s launch coverage](https://cfa.ca/ottawas-ai-strategy-includes-more-than-2-3-billion-for-training-adoption-and-startups/) reported more than $2.3 billion in new spending. The revised notes label and attribute each figure.

---

## Summer's Entries

#### Entry #1 — Summer, December 7, 2026
- **AI tool:** Claude (Opus 5.5) on claude.ai, connected to our GitHub repository
- **What I asked:** Create a markdown checklist of what we have done and what is left, based only on existing data and the project rubric. Assign names only to completed tasks, put the file on a separate branch, and open a pull request for human approval. (Full prompt: `prompt-log.md`, Summer's Prompt #1.)
- **What the AI answered:** It read the repository files, commit history, Issues, Pull Requests, and the rubric, then wrote `PROJECT-STATUS.md`. It also flagged two open items: PR #12 comes from an already-merged branch and may conflict with `main`, and Issue #7's task list was left unchecked.
- **Accuracy:** ⚠️ Partly correct
- **How I verified it:** Opened PR #12 on GitHub and confirmed it shows a merge conflict in `research-notes/ai-usage-log.md`. [ ] Still to check: the completed tasks and links in `PROJECT-STATUS.md` against each Issue and PR page.
- **Notes:** The AI could not finish the whole task. GitHub refused its push (403 error), so it could not push the branch or open the pull request. I committed, pushed, and opened PR #13 myself. It also could not open our GitHub Discussions, so the Discussion #3 and #8 entries in the checklist only use what Issue #10 says about them, with no author names. Good example for reflection B3: the AI was honest about what it could not access instead of guessing.
