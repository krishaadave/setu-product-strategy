# Setu: product vision and a 12-month roadmap

Setu is a voice-first tool for India's frontline health workers. A worker speaks a household visit note in Hindi, Setu turns it into a structured report, she checks it and approves it, and it saves before she leaves the doorstep.

Status: working prototype, used by 18 ASHA workers. No paid deployment and no outcome data yet. This is the plan for the next twelve months, the three bets it rests on, and the numbers I would hold myself to. Every figure here is marked as sourced, observed, an assumption or a target. Nothing is presented as measured that was not measured.

The research, the decision log and the working prototype live in [setu-visit-closeout](https://github.com/krishaadave/setu-visit-closeout).

---

## The vision

An ASHA worker finishes a household visit and the report is already filed. She speaks for forty seconds, checks the draft, taps approve, and walks to the next house. Nothing gets written twice. Her evening comes back to her, her supervisor stops chasing blank fields and starts seeing which households need a follow-up, and the programme paying for Setu can show a funder that its reports are complete and on time. In twelve months that should be true for about 500 workers in three districts, and it should be worth money to the organisation that owns the paperwork.

## The problem, and who actually has it

**The worker.** There are about one million ASHA workers in India, plus ANMs, Anganwadi workers and NGO community health volunteers doing similar reporting. Her day is four to six household visits, and every visit produces the same facts three times: a notebook at the door, a register at the centre, then an app or a spreadsheet. Reporting happens after hours, in a batch, from memory. That batch is where households get mixed up.

**The failure that costs her.** A blank field is read as "forgot" rather than "not measured". So a report comes back for a field she could not have filled, and the rework lands on her, unpaid, at night. A time-motion study cited in the project documents puts average register maintenance at 41 minutes per report. I am quoting that figure, not measuring it myself. Replacing it with my own baseline is the first job of Q1.

**The buyer.** NGO and CSR health programmes, state health missions and district administrations. They are not buying an app. They are buying coverage numbers, fewer escalations and supervisor capacity. The worker does not choose the product and does not pay for it.

That split decides the go-to-market. Nobody downloads Setu. A district rolls it out, and it lives or dies on whether the supervisor's week gets easier. This is a distribution problem before it is a product problem, which is why the roadmap spends its first half on evidence and its second half on a paying programme rather than on features.

## What I know, and what I do not

| Claim | Status | What it lets me say |
| --- | --- | --- |
| Six recorded conversations with ASHA workers, five written up as R1 to R5 | Done, my own recordings, October 2026 | Two product decisions below are grounded in these |
| Working prototype: capture, structure, check, confirm, save, with a live demo | Built | The loop is technically possible in a browser today |
| About 1M ASHA workers nationally | Sourced, but the source is not named in my records | A ceiling on the market, nothing more |
| SAM of roughly 300,000 to 350,000 workers | Assumption, not sourced | Order of magnitude for sizing only |
| SOM of one pilot district, 150 to 400 workers | Assumption, not sourced | The shape of a first deployment |
| 41 minutes average register maintenance per report | Cited from the project documents, not measured by me | How big the prize is, if it holds |
| Workers preferred Setu to paper after three or four sessions | My account from informal sessions, not a scripted test | A signal worth testing properly, not a result |
| Net minutes saved per report | Not measured | Nothing yet |
| Extraction accuracy on real field speech | Not measured | Nothing yet |
| Sustained repeat use after a pilot ends | Not measured | Nothing yet |
| Any buyer's willingness to pay | Not tested | Nothing yet |

The honest summary: the problem is evidenced by six interviews and a cited time study, the loop is built, and the value is unproven. A plan that pretends otherwise is the reason pilots fail in month five.

## The three bets

### Bet 1: Own the closeout, not the record

Setu's job is to end the visit with a filed report. Not to be the worker's diary, not to be the programme's analytics layer, not to give clinical advice. The 41 minutes are rework, not typing, so the product that wins is the one that removes a rewrite. Everything follows from this: one fixed schema, offline by default, a confirmation gate that blocks saving until the worker has checked every field.

**Cheapest test that would prove it wrong:** one day with five workers, timing the same visits twice, once the way they do it now and once through Setu, and watching whether they still copy into the register afterwards. No build, no pilot, one day.

**What stops it:** more than one visit in five still hand-copied into the register after the Setu report was filed, or total time not at least 30 percent below baseline. If the register is the binding artefact, the product writes the register first and the report becomes a by-product, which moves all the schema work.

### Bet 2: Sell to the supervisor's problem, deploy through the district

The worker cannot buy. What a programme buys is supervision capacity: fewer reports to chase, fewer blanks, coverage it can show a funder. So the supervisor is the second user, and the pilot is district-shaped. This is also the answer to "who pays". The buyer is buying back a supervisor's day, not buying a worker an app.

**Cheapest test that would prove it wrong:** a paper list. Print the flagged reports for two supervisors for two weeks before building any queue, and count what they do with it. Two weeks, no code.

**What stops it:** under 70 percent of flagged reports acted on, or supervisors asking for the whole register instead of the exceptions. That would mean the only value is the worker's own time and the buyer is an HR or compliance budget rather than programme delivery, which changes the pricing and the sales motion.

### Bet 3: Depth before breadth

One report type, one dialect, one district until the loop closes. Extraction quality is specific to dialect and schema, and the failure that kills this product is not a missing feature. It is a wrong number saved into a health register without a flag. Coverage is cheap to add and expensive to un-add.

**Cheapest test that would prove it wrong:** twenty real visit notes recorded in a second dialect, run through the existing extractor against a hand-marked answer key. Half a day of marking, no engineering.

**What stops it:** field-level accuracy more than 15 points below the first dialect, or one silently wrong number saved in twenty notes. The opposite result also matters: if the second dialect lands within ten points with no tuning, breadth is cheaper than I assume and the second half of the year changes shape.

## Why this order

Measure first, because the central claim (fewer minutes, fewer corrections) is cheap to test and everything downstream depends on it. Make the loop trustworthy second, because one wrong number saved destroys a supervisor's trust in a way no feature recovers. Prove someone pays third, because distribution is the real risk in Indian public health software, not capability. Scale last, and only what passed a gate. Each quarter ends with a number that either opens the next quarter or stops the plan.

## What I would do

Spend the next month on the one-day timed comparison with five workers, before any build, because the central claim is that Setu gives a worker her evening back and a day of timing settles whether that is true. The cost is five worker-days and my own time, and the risk is that it comes back flat, in which case the closeout bet changes shape before a line of Q1 is written. With another month I would have my own baseline for register maintenance instead of the cited 41 minutes, which is the number the whole value case currently rests on.

## The 12 months

![Setu roadmap, four quarters](roadmap.png)

### Q1, January to March 2027: field truth

Ship:

- Offline capture for one report schema, Hindi, on Android. No signal at the doorstep, so the record has to be created and confirmed locally and synced later.
- Instrumentation on every report: time from visit end to filed report, fields auto-filled, edits made, questions asked, reports abandoned.
- A field trial with 8 to 12 workers in one district, run through a partner NGO, with the worker's current baseline timed first. Target sample, not a promise.

Gate to continue: median time from visit end to filed report is at least 30 percent below that worker's own baseline, and time spent correcting the draft is under half the time it replaces. If it fails, I re-scope instead of building Q2.

### Q2, April to June 2027: make the loop trustworthy

Ship:

- A supervisor review queue that shows only flagged reports, with the reason for each flag. Not a dashboard.
- One-tap send-back to the worker, with the field and the reason attached.
- An audit trail of every edit, so a corrected number can always be traced to who changed it and when.
- A second report type, only if Q1 passed on the first.

Scale: 40 to 60 workers across two districts. Gate: supervisors act on at least 70 percent of flagged reports inside the queue, and edits per confirmed report fall 30 percent against the Q1 baseline.

### Q3, July to September 2027: prove someone pays

Ship:

- Programme admin: roster, coverage, submission rate, and an export in the format the state already expects.
- A pricing and contracting conversation with two NGO programmes and one district health office, run as a real sale with a budget holder in the room.
- A paid pilot, or nothing.

Gate: one signed paid pilot, or a signed letter of intent with a budget line and a date. If neither, the business model is wrong, not the product, and the plan changes rather than the pitch.

### Q4, October to December 2027: scale what worked, and only what worked

Ship:

- Dialects two and three, each only if it clears the accuracy bar on real field speech.
- Integration with the state reporting format, so a supervisor does not keep two systems.
- About 500 workers across three districts.
- A renewal conversation with the Q3 buyer, which is the only proof that the value was real.

Gate: 60 percent of workers onboarded in Q4 still filing in week four, and one renewal signed. Target, not a forecast.

## What I am not building, and why

- **Clinical advice or triage.** Setu would become a medical device and take on a liability that would slow every other decision for a year. The worker's job is not diagnosis, and a wrong instruction from a phone is worse than no instruction.
- **A patient-facing chatbot.** Different user, different trust, different support burden, and I have no evidence base for it. The assigned problem statement is about health information reaching underserved communities; better, complete reports reaching the system is the route I can defend, and I say that plainly rather than claiming the other one.
- **A supervisor analytics dashboard.** Dashboards get bought and not used. The queue is the only supervisor surface that changes behaviour, because it ends in an action.
- **Multi-dialect at launch.** Each dialect needs its own field test. Shipping three at once means shipping three unverified extractors.
- **A second and third report type in the first half.** Each has its own schema and its own rejection rules, and the loop is not yet proven on one.
- **Gamification, streaks, worker incentives.** The worker's incentive is going home earlier. If that is not enough, an app is not the answer.

## The metric tree

**North star: confirmed reports filed per active worker per week.** A confirmed report is one the worker has ticked as checked and saved, on the same day as the visit. It captures adoption, completion and speed at once, and it cannot be gamed by opening the app.

The inputs that move it, in the order I would work on them:

1. **Loop completion rate.** Share of started reports that reach confirmation. Moves with extraction accuracy and with the three-question cap.
2. **Median minutes from visit end to filed report.** The value the worker actually feels, and the number that replaces the 41 minutes.
3. **Edits per confirmed report.** The leading indicator of trust. If this does not fall, nothing else matters.
4. **Reports returned by the supervisor for missing fields.** The buyer's number, and the one that justifies a renewal.
5. **Roster coverage.** Share of enrolled workers filing at least one report a week. Adoption, measured against the roster rather than against installs.

Guardrails, which must not move the wrong way while the north star rises:

- **Wrong-value saves.** An incorrect number saved without a flag. Target zero, measured by a supervisor audit of a 5 percent sample every month.
- **Supervisor override rate.** If supervisors routinely rewrite Setu's output, the schema is wrong.
- **Worker trust after four weeks**, asked as one question in the app.

Business inputs: paying programmes, revenue per active worker per month, and cost per active worker per month including support and inference.

What I deliberately do not track: downloads, registered users, and reports created without confirmation. All three go up when the product is failing.

## Three things that would kill it

1. **Correction costs more than writing.** Tested in Q1 by timing both, on the same two measures the Q1 gate uses. Kill if time spent correcting the draft is not under half the time it replaces, or if total time from visit end to filed report is not at least 30 percent below that worker's own baseline. The first measure is the tax on the worker; the second is whether her evening comes back.
2. **The buyer has no budget line.** State procurement runs on an 18 to 24 month cycle, and NGO and CSR programmes treat reporting tools as overhead inside an existing grant. If there is no paid pilot by the end of Q3, this is a grant-funded programme, not a company, and it should be run as one.
3. **The supervisor never adopts.** Then the district sees no aggregate change, the tool is one more app, and workers drop it when the pilot money ends. Tested in Q2 by queue usage. Kill if under 70 percent of flagged reports are touched by a supervisor.

## What would make me change my mind

- **The register is the real artefact.** Then build register-first, and make the report a by-product.
- **A state already has a reporting app with an open API.** Then integrate instead of replacing, sell a capture layer to the state's vendor, and price per worker instead of per programme.
- **Typing beats speaking in noisy field conditions.** Then drop voice-first and keep structure and check. The closeout bet survives; the voice bet does not.
- **The money is in incentives, not programmes.** If report completeness is tied to a worker's pay or a facility's ranking, the buyer is the incentive scheme, and the first customer changes entirely.
- **Workers want to keep the notebook.** If the paper stays because it is the record of truth in a dispute, then Setu has to feed the paper rather than replace it.

## Notes on the evidence

- The six ASHA interviews are my own recordings from October 2026, in Hindi, with respondents anonymised. Five were written up for the coursework as R1 to R5.
- The two research-forced decisions (hybrid input, and a cap of three clarifying questions per record) come from those interviews, and the reasoning is in the companion repo.
- The 41-minute figure is a time-motion study cited in the project documents. I have not reproduced it.
- The 1M worker figure is the one sourced market number. The source is not named in my records, so it cannot be cited here, and the companion repo says the same. SAM and SOM are my assumptions and are labelled as such.
- Every number attached to a future date in this document is a target, and the gate next to it says what result would stop the plan.

What is not recorded, and what this plan cannot show, is set out in [LIMITS.md](LIMITS.md).

Written by Krishaa Dave, December 2026.

Related: [setu-visit-closeout](https://github.com/krishaadave/setu-visit-closeout) is the product this strategy covers.

Related: [setu-usage-and-iteration-record](https://github.com/krishaadave/setu-usage-and-iteration-record) records who used Setu, what their pushback changed, and what the live build still gets wrong.
