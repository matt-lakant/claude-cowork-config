---
name: my-idea-pressure-test
description: "Matt's merged idea pressure test: a YC-office-hours interview (reality check plus forcing questions asked one at a time), a manual-first selling test from The Minimalist Entrepreneur, then the 11-gate rubric, three fresh-context adversaries, six verdicts, a pre-registered kill line, and a dated `type: idea` note in the Obsidian vault. Use whenever Matt describes a business idea and asks whether it holds up, says \"pressure test this\", \"office hours\", \"stress test this idea\", \"poke holes in it\", \"red-team this\", \"should I build this\", \"is this a business\", \"is this worth building\", \"validate this idea\", \"what am I missing\", or points at a vault idea or venture note and asks for a critique or re-test. Prefer it over `idea-pressure-test`. Use `paper-digest` instead when the input is a paper, article or post to read and judge."
---

# My Idea Pressure Test (interview, screen, attack, verdict, file)

Merged from three sources:
- `idea-pressure-test` (venture-lab): the spine. Gates, adversaries, verdicts, vault filing.
- Garry Tan's gstack `/office-hours` (MIT, github.com/garrytan/gstack): the reality check,
  the forcing questions, the evidence ladder, the premise check, the anti-sycophancy rules,
  the dated kill line.
- Sahil Lavingia's `validate-idea` (github.com/slavingia/skills): validate by selling a manual
  version first, the "name 10 people" test, the red flags.

> Paths marked *(vault)* are relative to the connected `obsidian-vault` folder, normally
> `C:\Users\mattc\Obsidian\obsidian-vault`. Check the connected folders first
> (`get_device_info`, or `device_list_dir`). If the vault is not connected, request access to
> that path before doing any work that has to land in it, and say so rather than writing the
> note somewhere else. *(vault)* `CLAUDE.md` is the house rules and wins over this file on any
> vault question: property schema, allowed `type` and `status` values, filing conventions.

## Purpose

Matt generates more ideas than he can test, and the expensive failure is not a bad idea, it is
a plausible idea that absorbs a month. This skill spends thirty minutes trying to kill an idea
so it cannot spend four weeks.

**The default answer is no.** A run that concludes "interesting, not a business" and names the
gate that killed it is a successful run. A run that promotes a pleasant idea to "possible
wedge" because the conversation had momentum has failed, and the cost lands on his calendar.

What the merge adds to the old rubric: **the facts come from Matt before the scoring starts.**
The old skill scored gates 1 to 3 from whatever he had said. This one interviews him first,
one question at a time, so the buyer, the workaround and the evidence are his words, not
inferences dressed as facts.

## What this is not

- Not `paper-digest`. That one judges a source document. This one starts from an idea Matt
  already has, with no document to anchor claims to, so invention is a bigger risk here.
- Not a business plan writer. No decks, no financial models, no go-to-market sections.
- Not a brainstorm partner. gstack's builder mode is deliberately left out. If Matt wants to
  generate ideas rather than test one, say so and stop.
- Not a promotion mechanism. This skill never creates a `type: venture` note.

## Non-negotiables

- **Never invent market sizes, competitor details, funding figures, customer counts, or
  statistics.** Standing vault rule. Write "unknown" and score the gate on that.
- **Do not fill in facts Matt has not given.** The interview exists to get them. If he does not
  know, the gap is the finding. `T-idea.md` sections "What made me think of it" and "Why me"
  carry his reasoning and are never written for him.
- **Separate Matt's material from your inference.** His interview answers go in the body
  sections. Every conclusion you reach goes under `## AI notes`. Never blend the two.
- **Research the market, never the note.** Web queries use generalized category terms and
  public company names. Never paste note content, vault text, his framing, or names of people
  he mentioned into a search query or a fetched form.
- **Attribution discipline on anything looked up.** Name the source and its date. A vendor's
  own page is a claim. An old funding round does not prove a company is alive today.
- **Do not transfer credibility.** An idea being good for someone is not it being good for a
  solo consultant in Paris with no capital and no team. Gate 10 exists for this.
- **Interest is not demand.** Rank every piece of evidence on this ladder and say which rung it
  sits on: prepay > signed contract > paid pilot > priced LOI > unpriced LOI > praise.
  Waitlists, likes, "that's interesting" and "my friends love it" are praise.
- **Named people stay private.** Names of prospects Matt gives in the interview go in the vault
  note only. Subagent briefs and search queries use roles ("a CFO at a 200-person logistics
  firm"), never names.
- Vault house style: English (US), concise, bullets over prose, **no em dashes**.

## Posture during the interview and the gates

- **Take a position on every answer**, and state what evidence would change it.
- **Push once, then push again.** The first answer is the polished one. The real one comes on
  the second or third push: "You said 'mid-size firms'. Name one person at one company."
- **Calibrated acknowledgment, not praise.** A specific, evidenced answer earns one line naming
  what was good, then a harder question.
- **Name the failure pattern when you see it:** solution looking for a problem, hypothetical
  buyer, interest mistaken for demand, platform before wedge, consulting wearing a product's
  clothes.
- **Banned phrases** until the verdict is written: "that's an interesting approach", "there are
  many ways to think about this", "you might want to consider", "that could work", "I can see
  why you'd think that". Say "this is wrong because" or "this works because" instead.

## Workflow

### Step 0 - Restate the idea in one sentence, and locate the note

Write the idea back in one sentence: **who buys what, and what it replaces.**

If that restatement needs an assumption Matt did not state (which buyer, which of two products,
sold as software or as his time), **ask before anything else.** Pressure-testing a slightly
different idea than the one he has is the most common bad run.

Then check the vault:

- Search *(vault)* `Notes/` for a `type: idea` or `type: venture` note on this subject, by topic
  and likely alternative names, not just the title he used.
- **Found, with a previous pressure test** -> re-test. Go to Step 1b.
- **Found, no previous test** -> work on that note. Never open a second note for the same idea.
- **Not found** -> first run. The note gets created in Step 10.

**Batch input.** If Matt hands over more than three ideas at once, skip the interview, run only
the Step 3 screen on each from what he wrote, return a ranked table, and ask which survivors he
wants run in full. Never full-pass a list.

### Step 1a - Reality check (one question, always first)

Ask exactly this, unless his opening already names a person and what they did or paid:

> Has this produced one real outcome yet: one person who paid, or one person who used a
> version of it this week without being asked? Name them.

- **Weak answer** ("people are interested", "I have a few leads") -> ask once more: "How many
  people who would be the buyer have you spoken to about this problem in the last two weeks?
  Exact number." Then say plainly what you see.
- Place the answer on the evidence ladder and record the rung.
- Set the **stage**, which routes Step 2:
  - **Pre-product:** no payer, no user. Most of Matt's ideas.
  - **Has users:** someone uses a version, nobody pays.
  - **Has paying customers.**

### Step 1b - Re-test of an existing idea

Read the note's most recent `### Pressure test <date>` section first.

**Standing rule: if the last run pre-registered a kill line and its date has passed, open with
it, and do nothing else until it is answered:** "On <date> the test was <test>, threshold
<number>. What happened?"

- **Run and failed** -> apply his own rule. The verdict drops accordingly and the run records
  it. Do not re-score the gates to rescue it.
- **Run and passed** -> say which gate it moved, then continue with Step 2 on what is now known.
- **Never run** -> no new verdict. Hand back the same test, threshold and date. An idea
  re-scored instead of tested is how a month disappears.

He can override this in the moment (new information, a different buyer, an unrunnable test).
Take the override and **record its reason in the new section** so a repeating pattern shows.

A re-test that moves every score upward with no new evidence is a failed re-test.

### Step 2 - Forcing interview (Matt's facts, one question at a time)

Ask **one question per message** and wait. Push each until the answer is specific and evidenced.
Plain-text questions, not multiple choice: these are open answers.

**Routing by stage. You do not ask all six:**

| Stage | Questions |
|---|---|
| Pre-product | Q2, Q3, Q7 |
| Has users | Q2, Q4, Q5 |
| Has paying customers | Q4, Q5, Q6 |

Q1 is folded into the reality check. Skip any question his earlier answers already settled.

**Q2 - Status quo.** "What does the buyer do about this today, even badly? What does that
workaround cost them in hours or euros, and who pays for it?"
- Push for a workflow, a tool, a person hired to do it by hand, a spreadsheet.
- Red flag: "nothing, that's why the opportunity is big". If nobody does anything, the pain is
  probably not worth paying to remove. Sahil's version: no existing workaround is a reason not
  to build.

**Q3 - The actual human.** "Name the person who needs this most. Title, company, what gets them
promoted, what gets them fired. Have they said yes to anything, and to what?"
- Then the Sahil test: "Can you name ten people with this problem? Not segments, people."
- Red flags: a category ("compliance teams", "SMBs"); a buyer he would have to educate that
  they have the problem; a community he does not belong to.

**Q4 - Narrowest wedge.** "What is the smallest version someone would pay real money for this
week, before any platform exists?" If several value props: "Keep one. Which one do they pay
for?"
- Red flag: "it only works once the full platform exists".

**Q5 - Observation.** "Have you watched someone deal with this problem, or use your version,
without helping them? What surprised you?"
- Red flags: surveys, demo calls, "nothing surprising".

**Q6 - Future fit.** "In three years, does this become more essential or less, and because of
what specific change in the buyer's world?"
- Red flag: "AI keeps getting better". Every competitor can say that.

**Q7 - Manual first (Sahil).** "Could you deliver the outcome by hand, as a service, to three
paying people this month, before writing any software? What would you charge?"
- If yes, that manual sale is the default shape of the kill test in gate 11.
- If no, ask why: a real technical precondition, or attachment to building.

**After the first answer only**, check the framing once and fix it in under a minute: undefined
terms ("seamless", "AI-powered", "platform"), one hidden assumption he has not verified, real
versus hypothetical pain. If it is imprecise, restate it ("What I think you are building is
<reframe>. Right?") and continue on the corrected version.

**Escape hatch.** If Matt says "skip the questions" or "just score it": say the questions are
the value, ask the two most important remaining ones for his stage, then move on. If he pushes
back a second time, move on at once. The reality check is never skipped.

### Step 3 - Fast screen (gates 1 to 3, scored on his answers)

No web research yet. Score each **Pass / Weak / Fail** with one line of evidence, citing his
interview answer where it applies.

| # | Gate | The question |
|---|---|---|
| 1 | Buyer | Who has this pain acutely enough to pay, by role and segment, with a budget line that already exists? Name the title that signs. Fail if: a category not a person, a buyer who must be educated that the problem exists, or a structural conflict (the buyer is the person the idea indicts, or is also the technical approver). |
| 2 | Insight | What does Matt know, or have access to, that a competent team starting today does not? Name it and its size. An observation everyone in the industry shares is not an insight, nor is a preference about how software should work. |
| 3 | Why now | What changed in the last 24 months that makes this possible or urgent: a regulation with a date, a price that collapsed, a capability that just became reliable? "AI is better now" is a Fail unless you name the capability and what it unlocked. |

**Red flag sweep (Sahil).** Note each that applies, one line each: no current workaround; Matt
cannot name ten people with the problem; the only validation is friends or praise; buyers must
be educated that they have the problem; it serves a community he is not part of. Two or more
red flags make gate 1 or gate 2 at best Weak.

**Hard cap:** a Fail on 1, 2 or 3 caps the verdict at *interesting, not a business*. Write the
cap and the reason, skip to Step 8, and do not run adversaries on an idea already dead.

If all three are Pass or Weak, say the screen survived and that the full pass costs research
plus three subagents, about fifteen to thirty minutes, then go on to Step 4.

### Step 4 - Premise check (Matt agrees or disagrees)

Before research, write the three to five premises the idea stands on, drawn from his answers:

```
PREMISES
1. <statement>. Agree / disagree?
2. <statement>. Agree / disagree?
3. <statement>. Agree / disagree?
```

Always include: what happens if the buyer does nothing; and whether this is the right problem,
or a different framing gives a much simpler offer.

Wait for his answers. A disagreed premise means the restatement in Step 0 is wrong: fix it and
re-check gates 1 to 3 before going further. A premise he agrees with but cannot support goes
into the research list for Step 5.

### Step 5 - Research, then gates 4 to 11

Research first, score second. Use generalized category terms only. Look up: who sells this
today, including the incumbent the buyer already pays; who tried it and is gone; what the
adjacent category costs; and the conventional wisdom in the space ("<problem> common mistakes",
"why <incumbent> works / fails").

Then one line of synthesis: **is there a reason the conventional approach is wrong here, based
on something Matt said in the interview?** If yes, name it and the evidence. If no, write "the
conventional wisdom holds" and raise the bar for any premise that contradicts it.

| # | Gate | The question |
|---|---|---|
| 4 | Graveyard | Who already tried this, and what killed them? Names and dates where possible; say when you could not confirm one is still trading. A large obvious market nobody attacked is a warning until you find the reason. |
| 5 | Wedge | Why would that buyer not use what is already in their stack, or the Q2 workaround? "Doing nothing" and "a spreadsheet" are competitors and usually win. Then: does a won account have a second sale, or is it consumed on first use? |
| 6 | Repeatability | Is sale two the same product as sale one? List the preconditions a buyer must meet and name real segments that meet **all** of them. If each deal needs its own data model, integration and ontology, it is consulting wearing a product's clothes. |
| 7 | Moat at 12 months | A competent team copies the core in a week. Where does defensibility sit after that: proprietary data, pipeline operations, domain ontology, evals and calibration, compliance posture, distribution? If nowhere, Fail. First and better are not moats. |
| 8 | Distribution | How do the first ten buyers hear about it, with no marketing budget and no team? Warm network counts only **by name**: three people Matt can call who hold the budget, ideally from his Q3 answer. "LinkedIn" and "content" are Fail. |
| 9 | Economics | Back of envelope, labelled as such. Revenue per customer, how many customers to matter against Matt's income floor, cost to serve one, and how much of that cost is his own hours. |
| 10 | Founder fit | Fit for **Matt specifically**, read against *(vault)* `Notes/Matt Cornet.md`, its technology and scope ceilings and its framing guardrails. Solo, Paris, advisory-led, no production-AI shipping record, no capital, no team, current business is selling his time. Closed data points count: lakant.io was nearer his expertise and signed zero clients, a completed kill test on easier terrain. Ask what it taught that applies here. |
| 11 | Kill test | The cheapest experiment that falsifies the whole thing within a week, threshold written **before** it runs. It must be able to fail. Default shape, from Q7: **sell the manual version**, a priced offer or payment link to named prospects, because a transaction is the top of the ladder. Otherwise a factual question where every answer kills something. A warm conversation with a low bar is not a test. |

Write the kill test as one line:

```
KILL/CONTINUE - By <date>, if <behavior or euro test with a number> is not true, stop or change direction.
```

If the idea already has paying customers, use `SUCCESS - By <date>, <falsifiable result>.`
Never "had good conversations".

**Second cap:** a Fail on gate 8 or 9 caps the verdict at *consulting offer, not a product*.

### Step 6 - Three adversaries, fresh context, in parallel

The context that built the gate table will defend it. Spawn three subagents (`Agent`, type
`general-purpose`, never a fork). This is a sanctioned, standing part of Matt's setup.

Hand each one **only**: the one-sentence restatement, the gate table with scores and evidence,
the agreed premises, the research findings, and Matt's position (solo, Paris, no production-AI
record, no capital or team, current business is selling his own time). People appear by role
only. **Never hand over the reasoning behind the scores, the interview transcript, or any "why
this is promising" framing.**

**A. The investor.**

> You are a skeptical pre-seed investor who passes on 99 of 100 technical founders. Below is a
> business idea and a scored rubric. Your job is to kill it. Do not validate, do not hedge to be
> fair. Return: (1) the single strongest reason this is a feature and not a company; (2) every
> place the argument smuggles in an assumption nothing supports, quoting it; (3) which gate
> scores are too generous and what they should be; (4) whether the pre-registered kill test is
> any good, and a cheaper one that would falsify the thesis faster. End with one line: pass /
> worth a week / worth a month, and the one thing that would change your mind.

**B. The incumbent product manager.**

> You are a product manager at the vendor this buyer already pays. Someone proposes the idea
> below as a startup. Explain how you would neutralize it: what you ship as a line item next
> quarter, what you already have that covers most of it, how your account team frames it on a
> renewal call, and what it would cost your customer to switch. Then name the one thing you
> could not copy within a year, if there is one. Be specific about the product surface.

**C. The target buyer.**

> You are the exact person named as the buyer below: that role, that segment, that budget
> reality. A consultant pitches you this. You say no. Explain why, in your own terms. Cover:
> what you actually do about this problem today and what it costs you; whose budget this would
> come out of and what it would displace; who else has to approve it and what they will say;
> and what would have to be true for you to take a first meeting, or to pay for a manual
> version of it this month. Do not be polite about it.

Require at least **three substantive attacks from each**. A thin or congratulatory critique is a
failed adversary, not a clean idea: re-run it with a harder brief.

### Step 7 - Reconcile, do not append

Where an adversary is right, **change the gate score** and mark it revised. Where one
overreaches, keep the score and record the counter in one line. The note shows one final table.

**If nothing got revised, suspect the reconciliation, not the idea.** Re-read the buyer's
objection first; it is the one most often waved away. Then check the buyer's objection against
Matt's Q2 and Q3 answers: when they disagree, the interview answer is evidence and the
adversary is inference, unless the interview answer sat low on the ladder.

Record in one line each: the strongest attack that survived, and any attack that was wrong and
why, so a settled objection is not re-litigated on the next re-test.

### Step 8 - Verdict, then three paths

One of these six. No score, no percentage.

1. **Nothing here** - no insight, or a solved problem.
2. **Interesting, not a business** - real observation, no buyer or no repeatability.
3. **Feature, not a company** - a capability someone else ships as a line item.
4. **Consulting offer, not a product** - sellable as Matt's time or a fixed-price build, not as
   software. Check it does not silently depend on something the client lacks: labelled data, a
   held-out set, internal access, a sponsor.
5. **Possible wedge** - one named buyer and one experiment worth running. Requires a kill line
   with a number and a date.
6. **Strong** - reserve it. If nothing has been Strong in months, the rubric is working.

Then, in this order:

- **Why this is not a business** - a good-faith paragraph even at verdict 5 or 6. If it comes
  out thin, the verdict is too high: re-read gate 1.
- **The kill line** - from gate 11, with its date.
- **What it is actually worth** - required at verdicts 1 to 3: which part of the observation to
  keep, or which other idea it strengthens.

**At verdicts 4 to 6 only, three paths** (adapted from gstack's alternatives), each in three
lines: what it is, effort (S/M/L), what it would prove.

- **A. Manual service** - Matt delivers the outcome by hand for a fee. Always present.
- **B. Narrowest product wedge** - the Q4 answer as software, the smallest paid version.
- **C. Lateral** - a different buyer or framing surfaced by the premises or the adversaries.
  Omit if none is meaningfully different.

Recommend one, tied to the kill line, and **ask Matt to pick**. The path he picks is his
decision and goes in the note body; the recommendation goes under `## AI notes`.

### Step 9 - Kill criteria and the experiment note

Fill the note's `## Kill criteria` section from the kill line and the surviving attacks, not
from imagination.

At verdict **5 or 6 only**, offer one `type: experiment` note from *(vault)*
`Templates/T-experiment.md`, with the threshold in `## Success threshold`, linked both ways to the
idea note. **Ask first, at most one per run.** Its `## Hypothesis` needs Matt's own belief.

Never create a `type: venture` or `type: decision` note.

### Step 10 - File it

**Note** -> *(vault)* `Notes/<Descriptive Title>.md`, built on *(vault)* `Templates/T-idea.md`.
Descriptive filenames, no leading dates, no special characters. If the path exists and is a
different idea, ask; never bulk-rename.

**Frontmatter:**
- `type: idea`, `created` as `YYYY-MM-DD`, both fixed at creation and **never edited later**.
- `domain` is **always a list**.
- **No `tags` property and no inline `#hashtags`** in this vault.
- `related` is a YAML list of quoted wikilinks.
- Preserve all existing frontmatter on a re-test. Add, never replace.

**`status` from the verdict:** 4, 5, 6 -> `exploring`. 2 or 3 -> `parked`. 1 -> propose `dead`
in the reply and **write `parked` until Matt says otherwise.** Never a status outside the
vault's allowed list.

**Body:** Matt's interview answers go in the template's own sections, in his words, condensed
but not reworded into claims he did not make. Prospect names stay here and nowhere else.

**Assessment:** everything you concluded goes under `## AI notes`, in a dated section:

```markdown
## AI notes

### Pressure test 2026-11-29

**Verdict:** Consulting offer, not a product
**Restated as:** <one sentence>
**Stage / evidence rung:** Pre-product / unpriced interest
**Kill line:** KILL/CONTINUE - By 2026-12-06, if ...
...
```

**A re-test appends a new dated section. It never edits or deletes an earlier one.**

**The note must be reachable. An orphan is a failed run.** Before finishing:
1. Find an existing note it genuinely touches and link both ways, preserving that note's
   frontmatter.
2. If none, create **one** `type: question` note from *(vault)* `Templates/T-question.md`, linked
   both ways. Its "What I currently believe" needs his prior, so **ask him**.
3. If neither applies, say plainly that the note is an orphan and why.

### Step 11 - Deliver

Surface every written vault file as a clickable file card (`SendUserFile`), even though it was
written straight into the vault. Give each delivered file a distinct, specific filename; never
send a generically named file, because it can be written back beside an earlier file of the
same name and leave a stray copy.

Then, in the chat reply and nothing more:
- The verdict, in the six-verdict vocabulary.
- The one sentence behind it, naming the gate that decided it.
- The kill line.
- The path Matt picked, if Step 8 offered paths.

The reasoning lives in the note. Do not restate it in chat.

Matt commits and pushes the vault himself in GitHub Desktop, so end with a ready-to-paste
commit message covering every file written.

## Failure modes to watch in yourself

- **Verdict inflation.** "Possible wedge" feels more useful to say. It costs him a week.
- **Interview drift into coaching.** The interview collects facts and pushes on vague ones. It
  does not help him improve the idea mid-interview. Improvements belong in Step 8's paths.
- **Batching questions.** Several questions in one message get the polished answer to each. One
  at a time.
- **Accepting the first answer.** Push twice before scoring a gate on it.
- **Scoring the idea you would have had.** If the version you scored is better than the one he
  described, you tested nothing.
- **Buyer inflation.** A segment is not a buyer. The gate wants the title that signs, the budget
  line, and ideally the name from Q3.
- **Ladder slippage.** Calling an unpriced LOI or a warm "yes, send me something" demand.
- **Treating an empty graveyard as an opening.**
- **A polite founder-fit gate.** Score it against `Notes/Matt Cornet.md`, not the mood.
- **Re-scoring instead of testing.** An untested kill line from three weeks ago outranks a new
  run.
- **Inheriting a framing you just rejected.** After a premise is disagreed or a buyer killed,
  check no later gate still assumes it.
- **Congratulatory adversaries.** Agreement from a subagent means it failed. Re-run it.
- **Leaking names.** A prospect's name in a subagent brief or a search query is a breach of the
  privacy rule, not a shortcut.
