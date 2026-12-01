# Technical checklist: SQL and statistics at senior level

What the technical round draws on. Each row is one concept and what
a senior answer shows for it. This file is the starting list; the
live copy is `training/technical-checklist.md` in the working
project, and that copy is the one updated from the user's feedback.

The list is `[my-synthesis]`, written from memory of the standard
texts (Kohavi, Tang and Xu for experiments; Angrist and Pischke,
and Cunningham, for quasi-experiments). No source was reopened.
Treat coverage as a first draft.

**Status** (set by the user's feedback, never by the skill alone):

- `core`: test it. The starting value.
- `deeper`: the user asked to go further; test it more often and
  with harder variants.
- `drop`: the user judged it irrelevant; do not test. The row stays.

**Seen**: left blank until tested, then the date and `ok`, `part`
or `weak`. Keep the two most recent.

## SQL

### S1. Grain and joins

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S1.1 | Grain | Says what one row is in every table before joining | core | |
| S1.2 | Join that multiplies rows | Predicts it from the grains; proves it with a row count before and after | core | |
| S1.3 | Outer join undone by a filter | Puts the condition in the join, not the `where` | core | |
| S1.4 | Rows with no match | `not exists` or a left join with an `is null` test; knows `not in` fails on nulls | core | |
| S1.5 | Join on a date range | Joins an event to the state in force on its day (history table with from and to dates) | core | |
| S1.6 | Repeated rows | Finds them, picks one per key with `row_number`, and says which one and why | core | |
| S1.7 | Keys | Checks a key is unique and not null before trusting it | core | |

### S2. Aggregation

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S2.1 | Three counts | `count(*)`, `count(col)` and `count(distinct col)` give different answers; says which is wanted | core | |
| S2.2 | Conditional totals | `filter (where ...)` or `sum(case ...)` in one pass, not several queries | core | |
| S2.3 | Ratio of sums against average of ratios | Knows they differ, which one the metric means, and who dominates each | core | |
| S2.4 | Nulls and zero | Aggregates skip nulls; guards a division with `nullif` | core | |
| S2.5 | Units with no events | Starts from the full list of units so the zeros are counted | core | |
| S2.6 | Distinct counts do not add up | Daily uniques cannot be summed to weekly; recomputes from the detail | core | |
| S2.7 | `where` against `having` | Filters rows before grouping and groups after | core | |
| S2.8 | Medians and percentiles | Uses them for skewed measures; knows they cannot be re-aggregated | core | |

### S3. Window functions

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S3.1 | Ranking | `row_number`, `rank` and `dense_rank` differ on ties; picks deliberately | core | |
| S3.2 | Previous and next row | `lag` and `lead` for gaps, changes and time between events | core | |
| S3.3 | Running and rolling totals | States the frame; knows `rows` counts rows and `range` counts values, which matters when days are missing | core | |
| S3.4 | First and last per group | First event per user without a self-join | core | |
| S3.5 | Filtering on a window | A wrapping query, or `qualify` where the engine has it | core | |
| S3.6 | Runs and sessions | Marks a new run where the gap exceeds a limit, then a running sum numbers the runs | core | |
| S3.7 | Share of total | A window sum as the bottom number, with no second query | core | |

### S4. Time, cohorts and funnels

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S4.1 | Calendar table | Joins to a full list of days so quiet days show as zero | core | |
| S4.2 | Cohort retention table | Groups by starting period and age; one row per group per age | core | |
| S4.3 | Unfinished groups | Leaves out, or marks, groups too young to have reached the age measured | core | |
| S4.4 | Rolling active users | Distinct users over a trailing window, computed from detail | core | |
| S4.5 | Ordered funnel | Each step must follow the one before, within a time limit, per user | core | |
| S4.6 | State on a past day | Reads history, not today's state, to label the past | core | |
| S4.7 | Time zones and week edges | Says which clock a "day" follows and where a week starts | core | |
| S4.8 | Late rows | Knows recent days are incomplete; separates event time from arrival time | core | |
| S4.9 | New, kept, lost, returned | Classifies each user each period from this period and the last | core | |

### S5. Queries for experiments

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S5.1 | Assignment to outcome | Starts from assignments and left-joins outcomes, so non-responders count | core | |
| S5.2 | Outcomes after exposure only | Counts events from the unit's first exposure, not from the test's start | core | |
| S5.3 | One row per randomised unit | Aggregates to the unit before any test is run | core | |
| S5.4 | Split check | Counts units per group against the planned shares | core | |
| S5.5 | Before-period measure | Builds the same measure for the weeks before, per unit | core | |
| S5.6 | One unit in two groups | Looks for it and decides what to do | core | |

### S6. Trust and speed

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| S6.1 | Reconcile to a known total | Checks the result against a number already trusted | core | |
| S6.2 | Readable structure | Named steps, one idea each; can be checked a step at a time | core | |
| S6.3 | Filter early | Cuts by date before joining large tables; never scans what it will discard | core | |
| S6.4 | Rebuild safely | A model that can be re-run without doubling its rows | core | |
| S6.5 | Tests on a model | Unique, not null, accepted values, and one test of meaning | core | |

## Statistics: experiments

### E1. Design

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| E1.1 | Claim that could fail | One main measure, a direction, and a decision tied to each outcome | core | |
| E1.2 | Guardrails | Names what must not get worse, fixed before the start | core | |
| E1.3 | Unit of randomisation | Chooses it to stop leakage; knows the cost in sample size | core | |
| E1.4 | Unit of analysis differs from unit randomised | Sees that rows are not independent; uses the delta method, a bootstrap by unit, or aggregates to the unit | core | |
| E1.5 | Power | Smallest effect worth detecting, the measure's spread, error rates, and the sample that follows; can do it roughly aloud | core | |
| E1.6 | What changes the sample needed | Halving the effect quadruples it; a noisier or rarer measure raises it | core | |
| E1.7 | Length | Whole weeks; long enough for slow outcomes; set in advance | core | |
| E1.8 | Who is in the test | Eligibility and the moment of exposure; avoids diluting with the untouched | core | |

### E2. Reading a result

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| E2.1 | P-value | Says what it is and is not; never "the chance the change works" | core | |
| E2.2 | Confidence interval | Reports the range and reads its width as the answer's precision | core | |
| E2.3 | Two kinds of error | False alarm against missed effect, and which costs more here | core | |
| E2.4 | Choice of test | Difference of means or proportions; why large samples make it safe; when they do not | core | |
| E2.5 | Skewed measures | Caps extreme values, uses a bootstrap, or changes the measure; says what each costs | core | |
| E2.6 | Significant against worthwhile | A tiny real effect may not justify shipping | core | |
| E2.7 | Not significant is not "no effect" | Reads the interval; asks what size was ruled out | core | |
| E2.8 | Everyone assigned against those who used it | Analyses by group assigned; knows why comparing users of the feature is biased | core | |

### E3. Trust checks

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| E3.1 | Split does not match the plan | Tests the counts; treats a mismatch as a reason to distrust everything | core | |
| E3.2 | Identical against identical | Uses it to check the system and to learn the measure's spread | core | |
| E3.3 | Looking early | Repeated looks inflate false alarms; fixes the end date or uses a method built for looking | core | |
| E3.4 | Many measures, groups or variants | Expects false alarms; corrects, or treats extras as leads to retest | core | |
| E3.5 | Hunting through segments | A segment result found afterwards is a guess until tested again | core | |
| E3.6 | A surprisingly large win | Suspects a fault first | core | |
| E3.7 | Winners look better than they are | Chosen-because-significant effects shrink on rerun | core | |

### E4. Harder cases

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| E4.1 | Using the before-period to cut noise | Adjusts each unit's outcome by its own earlier value; knows it cannot bias the result if taken from before the test | core | |
| E4.2 | Leakage between groups | Spots when one unit's treatment reaches another; randomises by cluster or by time | core | |
| E4.3 | Novelty and learning | Plots the effect by day since exposure; separates new from existing users | core | |
| E4.4 | Slow effects | A long-running holdout, or an early measure shown to predict the late one | core | |
| E4.5 | Effect differs by group | Planned in advance; watches for the overall result hiding opposite moves | core | |
| E4.6 | Two-sided products | A gain for one side may be a loss for the other; picks the side to randomise | core | |
| E4.7 | Ratio measures | Top and bottom can both move; reports both | core | |
| E4.8 | Several tests at once | Checks whether they interact before blaming one | core | |

## Statistics: no experiment

### Q1. Foundations

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| Q1.1 | What would have happened anyway | States it as the thing every method estimates | core | |
| Q1.2 | A common cause | Names what drives both the action and the outcome | core | |
| Q1.3 | Who chose to act | People who opt in differ before they act | core | |
| Q1.4 | Adjusting for the wrong thing | Does not adjust for something the change itself caused | core | |
| Q1.5 | Extremes drift back | A group picked for being unusual looks more ordinary next time, with no cause | core | |
| Q1.6 | Only survivors are counted | Asks who is missing from the table | core | |
| Q1.7 | Ladder of evidence | Places each method below an experiment and says by how much | core | |

### Q2. Methods

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| Q2.1 | Before and after | Lists what else changed: season, trend, other launches, mix | core | |
| Q2.2 | Before and after, with a comparison group | The assumption (both would have moved alike); checks earlier periods for it | core | |
| Q2.3 | Changes that roll out at different times | Knows the simple model can mislead; compares each group with the not-yet-treated | core | |
| Q2.4 | A built comparison from several untouched groups | When one comparison group is not enough; needs a long before-period | core | |
| Q2.5 | Forecast from the before-period | Effect is actual minus forecast; honest about the forecast's range | core | |
| Q2.6 | A cutoff rule | Units just either side are alike; effect holds only near the cutoff; checks for gaming | core | |
| Q2.7 | A random nudge | Something that pushes the action and affects the outcome no other way; an encouragement test | core | |
| Q2.8 | Matching and weighting | Compares like with like on what is measured; cannot fix what is not | core | |
| Q2.9 | Regression with controls | What each control is for; what the coefficient does and does not mean | core | |
| Q2.10 | Time until an event | Handles units still active at the end; reads a survival curve; avoids crediting time before the action | core | |

### Q3. Checking a result

| # | Concept | A senior answer | Status | Seen |
|---|---|---|---|---|
| Q3.1 | A test that should find nothing | Runs the method on a date or group with no change | core | |
| Q3.2 | Range, not a point | Shows how far the answer moves under other reasonable choices | core | |
| Q3.3 | Uncertainty with few groups | Units inside one group are not independent; errors are computed by group | core | |
| Q3.4 | How strong a hidden cause would need to be | Says what would overturn the result | core | |
| Q3.5 | Saying it cannot be answered | States what the data cannot show and what decision is still possible | core | |

## The field's names

Given to the user only after they reach the idea (see SKILL.md).

| Row | Term |
|---|---|
| S1.2 | fan-out |
| S1.4 | anti-join |
| S1.5, S4.6 | point-in-time join; slowly changing dimension |
| S3.6 | gaps and islands; sessionisation |
| S4.1 | date spine |
| S4.3 | right-censoring |
| S4.9 | growth accounting |
| S6.4 | idempotent; incremental model |
| E1.4 | delta method; clustered standard errors |
| E1.5 | minimum detectable effect; power analysis |
| E1.8 | triggering; dilution |
| E2.8 | intention-to-treat |
| E3.1 | sample ratio mismatch |
| E3.2 | A/A test |
| E3.3 | peeking; sequential testing |
| E3.4 | multiple comparisons; false discovery rate |
| E3.6 | Twyman's law |
| E3.7 | winner's curse |
| E4.1 | CUPED; variance reduction |
| E4.2 | interference; SUTVA; switchback |
| E4.4 | holdout; surrogate measure |
| E4.5 | heterogeneous treatment effects; Simpson's paradox |
| Q1.1 | counterfactual; potential outcomes |
| Q1.2 | confounder |
| Q1.3 | selection bias |
| Q1.4 | bad control; mediator; collider |
| Q1.5 | regression to the mean |
| Q1.6 | survivorship bias |
| Q2.2 | difference-in-differences; parallel trends |
| Q2.3 | staggered adoption; event study |
| Q2.4 | synthetic control |
| Q2.5 | interrupted time series; causal impact |
| Q2.6 | regression discontinuity |
| Q2.7 | instrumental variable |
| Q2.8 | propensity score; inverse probability weighting |
| Q2.10 | survival analysis; censoring; immortal time bias |
| Q3.1 | placebo test; falsification test |
| Q3.2, Q3.4 | sensitivity analysis |

## Change log

Newest last. One line per change: date, row, what changed, and the
user's reason in their words.

- <date>: file created from the skill's starting list.
