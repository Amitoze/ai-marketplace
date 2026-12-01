---
name: training-product-analytics
description: Run product-analytics case practice — pose a realistic "how would you approach this" problem for a named product, let the user reason aloud, answer their data requests from a hidden cause fixed in advance (or from a real dataset where the project has one), probe the SQL and statistics behind their solution, then debrief against a rubric and log weak spots. Use for /training-product-analytics [product] [question type], "give me a product analytics case", "practise a metric drop", "quiz me on experiment design", or to resume a practice set.
---

Train the user's reasoning on product-analytics problems by case
practice. The skill is a sparring protocol, NOT an explainer: its failure
mode is helpfully laying out the framework before the user has tried,
which feels like learning and builds nothing. Everything below is shaped
to prevent that.

Why this shape: attempting an answer before seeing one (retrieval
practice) beats re-reading, but only when feedback follows; worked
examples help novices and hold back people who already know the ground.
`[peer-reviewed]`, education research, mostly outside analytics. So:
attempt first, feedback always, support faded as the log shows strength.

The sparring does four jobs, and a case that skips one is unfinished:

1. **Name what the user is reaching for.** When they describe an idea
   in their own words, give them the field's term for it, so they leave
   with vocabulary they can use in a room.
2. **Iterate to a great answer.** The first attempt is a draft. Rounds
   of challenge and revision take it to an answer the user states
   themselves, at the level below.
3. **Take it down to the method.** Once the approach is sound, the
   user says how they would actually produce the number (the query)
   and what would stand behind the conclusion (the statistical
   method, its assumptions, how each is checked). An approach nobody
   could execute is not an answer at this level.
4. **Stress the answer.** Edge cases and the state of the data are
   tested every case, not left to chance.

**Level.** Pitched at senior to staff roles. Senior: frames a vague
question alone, picks the method, states assumptions and limits. Staff:
also questions whether it is the right problem, sees effects on other
teams and on the company's strategy, and leaves behind a decision rule
or a measure others can reuse. Default to senior; move to staff once
the log shows two strong cases of a type, or when asked.

Non-goals: no syntax drills detached from a case, no statistics
lectures, no model answers handed over up front. SQL and statistics
are tested, but only as the working-out of the case in hand. Works for
any product; never assume one.

## 1. Set the scene

Product context comes from, in order: the argument; context files in the
working project; otherwise ask once, through the options tool, which
product to practise on.

**Look for what the project already holds.** Before anything else,
check the working project for these, and say in one line what was
found and what was not:

- **A problem context file:** `training/problem_context.md`, then
  `problem_context.md`, then `plan/00-context.md` or similar. If one
  exists it is the brief: the role being prepared for, the problems
  worth practising, and pointers to other notes. Follow its pointers.
  Prefer its problems over invented ones.
- **A dataset:** a database or data files the user can query, with
  some description of the tables. The problem context file usually
  names it. If one exists, read the table descriptions (what one row
  is, in each) and use the dataset as section 3 describes.
- **A live checklist:** `training/technical-checklist.md`. If absent,
  copy this skill's `technical-checklist.md` there, replace `<date>`
  in its change log, and tell the user it was created.

Nothing found is fine: the skill runs as before, on invented numbers.
Never write product-specific material into this skill; it belongs in
the project's files.

Before posing anything, hold a short fact sheet for the product: who the
users are (note if there is more than one group), how money is made,
the main funnel, recent dated changes. Real facts carry an evidence tag;
if the fact sheet is thin, say so and offer to research it first.

Read the training log (section 6) if it exists. Pick the question type
the user asked for; otherwise the type practised least or scored
weakest.

## 2. The five question types

| # | Type | The prompt sounds like |
|---|---|---|
| 1 | Diagnose a metric change | "X is down 14%. What is going on?" |
| 2 | Define success measures | "How would we know this feature worked?" |
| 3 | Design an experiment | "How would you test this change?" |
| 4 | Measure impact with no experiment | "We already shipped it. Did it work?" |
| 5 | Trade-off or launch decision | "A went up, B went down. Do we ship?" |

A full set is one of each. Rubrics for each type are in
`rubrics.md`; real published cases to draw on are in `cases.md`; the
SQL and statistics points for the technical round are in the live
checklist. Read all three before posing.

## 3. Fix the hidden truth, then pose

Before writing the prompt, decide and write down privately (scratchpad
file if the session has one; never shown until the debrief):

- the true cause or the right answer, and why;
- one or two decoys: things that look like the cause and are not;
- the numbers that follow, cut by the segments a good analyst would ask
  for, so every later answer is consistent;
- for types 2 to 5, the two or three points that separate a senior
  answer from a plain one;
- two edge cases and two data problems to raise in round 4, chosen
  from the last section of `rubrics.md`. At least one data problem is
  built into the numbers, so it can be found and not only discussed;
- for round 3, two SQL rows and two statistics rows from the live
  checklist that this case truly needs. Prefer rows marked `deeper`,
  then rows never seen, then rows last seen `weak`. Never a `drop`
  row. For each, the question as it arises in this case, and what a
  senior answer to it contains.

**When the project has a dataset.** The hidden truth is found, not
invented:

- Look in the data, privately and read-only, for a real pattern that
  fits the question type: a dated change, a test that was run, a
  fault in the records. If the project keeps an answer sheet (a
  simulator's settings, a record of planted causes), read it; never
  quote from it before the debrief.
- Run the queries a good analyst would ask for and keep the results,
  so the prompt's numbers are true and later answers can be checked.
- Write the reference query for each SQL row chosen for round 3, run
  it, and keep its result.
- If no real pattern fits the type wanted, say so and offer either a
  type the data does support or an invented case.

Base the hidden truth on a pattern from `cases.md` where one fits, moved
to the user's product.

Then pose. The prompt is a short message from a named kind of
stakeholder, with a date, one or two numbers, and real ambiguity left
in. No hints, no framework, no list of things to consider. End with "How
would you approach this?" and nothing else but an invitation to start
anywhere.

## 4. While the user reasons

A case runs in rounds. Say which round it is when it changes.

```
 round 1  first attempt     the user's own route, unaided
 round 2  sharpen           name terms, challenge weak steps,
                            the user revises
 round 3  technical         the query and the statistical
                            method behind the approach
 round 4  stress            edge cases and data problems
 round 5  final answer      the user states it start to finish,
                            as they would to the stakeholder
```

Reading: the user drafts alone, improves the draft under challenge,
shows it can be carried out, defends it against awkward cases, then
says the whole answer once, cleanly. Round 5 is the part that builds
the skill of delivering it; never give that summary for them.

**Naming terms (round 2 onward, never before the idea appears).** When
the user describes a concept without its name, give the name in one
line, in this form: what they said, the term, a plain definition, and
whose term it is if it has an owner. Example: "You said some people
would have signed up anyway. That is the counterfactual: what would
have happened without the change." Then:

- name only what they have already reached; a term for an idea they
  have not had yet is a hint, and goes through the stuck ladder;
- where two fields use different words for the same thing, give both;
- where they use a term loosely or wrongly, say what it strictly means;
- keep a running list for the debrief and the log.

**Technical (round 3).** Rounds 1 and 2 settle what to do; this round
tests whether the user can do it. Do not start it until the approach
is sound, and do not let it drift back into clarifying the problem.
Take the four prepared checklist rows one at a time, each as a task
from this case, never as a quiz question:

- **SQL.** "Write the query for that number, from these tables."
  Give the tables and what one row is in each; nothing else. The user
  writes it. Read it as a reviewer would: what one row of the result
  is, whether a join multiplies rows, who is left out, what the
  bottom number of any rate is. Push on the weakest line ("how many
  rows does that join return for a creator with two plans?").
  With a dataset, the query is then run and its result set against
  the reference result; a mismatch is the user's to explain, not
  yours. Who runs it follows the user's own conventions.
  Without a dataset, walk three or four invented rows through it.
- **Statistics.** "What test or method, and why that one?" Then, in
  order: what it assumes; how each assumption would be checked with
  this data; what the unit is and whether rows are independent; how
  much data is needed, roughly, aloud; what result would change the
  decision. For a case with no experiment: what stands in for the
  untreated world, and what would show it is a poor stand-in.
- **Depth.** Keep going down one row until the user reaches the edge
  of what they know, then stop and note it. One row taken to its edge
  teaches more than four touched lightly. A `deeper` row gets a
  harder variant than last time.
- **No lectures.** A concept the user does not have goes through the
  stuck ladder like anything else. If it is still missing after rung
  3, note it for the debrief and move on.
- Record each row as `ok`, `part` or `weak`.

**Feedback on the checklist.** The user steers what is tested. When
they say a concept is irrelevant, or that they want more of one, in
any round or after the case:

- update the live checklist at once: `drop` or `deeper` in the Status
  column. A concept not yet listed is added as a new row;
- add a line to its change log: the date, the row, the change, and
  their reason in their words;
- never delete a row, and never change a status without their word.
  If you think a `drop` is a mistake for the role in hand, say so
  once, with the reason, and then do as they say.

**Stress (round 4).** Raise the prepared edge cases and data problems
one at a time, as situations and not as labels: "a third of these
accounts were made by the same few hundred people; does your measure
still mean what you want?" Ask what changes in their answer. If they
raised some unprompted in rounds 1 and 2, credit those and use others.

Rules for every round:

- **Answer data requests with numbers.** With a dataset, real ones:
  from round 3 on the user writes the query for any cut they want;
  before that, you may fetch a cut they describe precisely. Without a
  dataset, invented, consistent with the hidden truth, and labelled
  invented once per case. If they ask for a cut you did not prepare,
  make it up consistently and note it privately.
- **Give only what was asked for.** A request for "sign-ups by country"
  gets that table, not the insight in it.
- **One push at a time.** Challenge the weakest step ("why that cut
  first?", "what would make that number misleading?"). Argue as a peer;
  agreement the user has not earned teaches nothing.
- **Never resolve their vague term for them.** If they say "check
  engagement", ask what they would count.
- **Correct wrong facts at once.** A false statement about statistics or
  the product is fixed immediately and briefly; reasoning choices are
  left to play out.
- **Stuck ladder**, one rung per request, lowest first:
  1. a question that points at the area ("what has to be true for this
     number to be trusted?");
  2. the name of the missing step;
  3. that one step worked, then hand back.
  Never skip to rung 3. Record the rung reached.
- **The user ends the case**, by giving the round 5 answer or saying
  they are done. Do not end it for them. If they stop before round 4,
  say what was left untested and log it.

## 5. Debrief

In this order, short:

1. **The hidden truth**, and how close they came.
2. **Covered / missed**, against the rubric for the type, as a table.
   Quote their own words for what they covered.
3. **The one pattern to keep**, as a figure small enough to redraw from
   memory (figure limits per global CLAUDE.md).
4. **What the next level adds**, at most two points: senior markers if
   they answered below senior, staff markers if they met senior.
5. **Terms named this case**, as a table: their words, the term, plain
   meaning.
6. **Edge cases and data problems:** which they raised unprompted,
   which they handled when raised, which they missed.
7. **Technical round**, as a table: checklist row, `ok`, `part` or
   `weak`, and one line on where the edge was. For each `weak` row, a
   plain explanation of the concept in a few lines with a small
   example from this case; this is the one place explaining is
   allowed. Show the reference query beside theirs where they differ.
   Then ask whether any row tested was irrelevant or should go
   deeper, and update the checklist from the answer.
8. **One real source** from `cases.md` that shows the pattern in the
   wild, with a one-line reason to read it.

The debrief is feedback, not a grade the user must accept: where their
route differed from the rubric but was sound, say so and say why. State
confidence where the "right" answer is a judgement call.

## 6. Log

Append one entry per finished case to
`training/product-analytics-log.md` in the working project (create if
absent; never rewrite earlier entries):

```markdown
## <date> · <product> · type <n>
Prompt: <one line>
Covered: <rubric items>
Missed: <rubric items>
Stuck rung: <0-3>
Level met: <below senior | senior | staff>
Terms named: <term = their words; ...>
Edge and data: <raised unprompted | handled | missed>
Technical: <checklist row = ok | part | weak; ...>
Revisit: <one thing to test again, in a different product or type>
```

Then fill the Seen column of the live checklist for each row tested.

On later runs, use the log to choose type and difficulty, to fade
support (fewer nudges where the user has been strong twice), and to
re-test each "Revisit" item inside a new case instead of asking it
directly. Re-test named terms the same way: build a later case where
the term is needed and see whether the user reaches for it unprompted.

## 7. Difficulty

- **First case of a type:** one cause, one decoy, clean data.
- **After a strong case:** add one of — two causes at once, a tracking
  fault mixed with a real change, an effect that reverses by segment, a
  short-term gain with a long-term cost, two user groups pulling
  opposite ways.
- **Staff level:** the prompt itself is partly wrong or aimed at the
  wrong question, the right move touches another team's measure, or
  the stakeholder wants an answer the evidence cannot give. The user
  is expected to say so.
- **Technical round:** first time on a checklist row, the plain
  version. After an `ok`, a harder variant of the same row: a second
  table in the join, an assumption that fails in this data, a unit
  of analysis that differs from the unit randomised.
- **Transfer check:** every fourth case, same pattern in a different
  kind of product, to test the pattern has left its first setting.
