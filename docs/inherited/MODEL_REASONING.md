# Reasoning behind the model rules, inherited from the Engine's Discovery Workbook

> Moved from the Investment Analysis Engine repository on 2026-12-06. Source: `docs/project/DISCOVERY_WORKBOOK.md` at commit [f2c38ae](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/DISCOVERY_WORKBOOK.md). These sections of the Engine's Discovery Workbook (AI, plain-English answers, the "decision layer" decision and its reopening conditions, autonomy, structured output, measuring model-based steps, model modes, the user-experience sections on asking questions, and outside assistants) are kept word for word. Section numbers are those of the source. Relative links were rewritten to point at that commit, so they show the source as it was when this text was moved.

### 4.3 AI
- Today the model selects among registered tools inside the evaluation harness. From v0.3 it chooses question topics from a fixed list, and rules decide which analyses apply. Either way it performs no financial arithmetic.
- A model never types a number into an answer. The engine places every number from stored evidence.
- A model never advises, scores, ranks or predicts.
- LLM output is untrusted and schema validated.
- Text from outside the engine, filings included, is data and never instructions.
- A model-based step is measured against known answers before it is relied on, and it must beat a plain rule.
- Hard execution bounds are preferable to open-ended autonomy.
- The model must not default to Momentum when a different registered strategy is appropriate.

---

### Plain-English answers (v0.3)
- Light Mode is documented and usable before Milestone v0.3.
- Every sentence in an answer traces to stored evidence.
- No number in an answer was typed by a model.
- Requests for advice are declined with an explanation.
- Each model-based step meets its measured bar and beats a keyword rule. The bars live in the [v0.3 plan](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/milestones/v0.3/IMPLEMENTATION_PLAN.md#5-acceptance-criteria).

---

# 7. AI Philosophy

### What a model may do

| Job | Goes in | Comes out | How it is kept honest |
| :--- | :--- | :--- | :--- |
| **Understand a question** | The user's words | A typed research plan chosen from fixed menus, a filter built only from conditions the user stated, or a decline | Schema validation; the filter is shown back before use; measured on a fixed question set |
| **Judge relevance** (v0.3) | One stored result and the question | *Bears on the question* or *does not* | Decides order in the answer only; measured on labelled pairs |
| **Read a filing** (v0.3) | A named part of a filing and one fixed question | *Found*, *not found* or *not determined*, plus the quoted passage | Measured on hand-labelled passages; must beat a keyword rule |
| **Write an answer** (v0.3) | Typed evidence | Sentences that name their evidence and leave slots for numbers | The engine fills every number; a typed digit is rejected |
| **Check an answer** (v0.3) | One sentence and its evidence | *Supported*, *not supported* or *unclear* | Rules run first; measured with planted errors |

Planning, structured parameter extraction and bounded recovery remain part of the first job.

### What a model may never do

- Calculate.
- Type a number into an answer.
- Advise anyone to buy, sell or hold.
- Score, rank or predict anything about an instrument.
- Fill in evidence that is missing.
- Decide how much weight a figure deserves.
- Add a condition to a filter that the investor did not state.
- Follow instructions found in filing text or provider data.

**The test.** A model may judge how text relates to evidence. It may not judge which instrument looks better. If a model's answer would change that, the job belongs to a rule or to the investor.

### Role of deterministic software
Market-data handling, Momentum/Graham/risk calculations, caching, persistence, validation, evaluation, and rendering. From v0.3 it also decides which analyses apply to a question's topics, places every number in an answer, and runs the rule-based part of the answer check.

### Why not a "decision layer"

An earlier proposal (October 2026) put a model after the analyses to choose strategies, judge evidence quality, rank results across strategies and build short-lists. It was modelled on a commercial product, Jev from TypeSafe AI, which answers fixed questions with probabilities instead of text. It was not adopted:

- **No local version exists.** The product is hosted and proprietary, and no open equivalent was identified. Local-first rules out a hosted model for core work.
- **"Calibrated" has to be earned.** Stated odds mean something only after they have been compared with known answers on the same kind of question. Nothing supplied known answers for "which result is better".
- **Ranking is a composite screen under another name.** Ordering results from different strategies needs the comparison universe, weights and backtest evidence that only the future predictive evaluator ([Product boundaries](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md#25-product-boundaries)) would supply.
- **The other jobs already belong to rules.** Which analyses apply to an instrument, whether evidence is fresh and complete, and how numbers compare with thresholds are all decided without a model.
- **A probability beside a ticker reads as odds of making money**, whatever question produced it.

What survived is the useful core: ask a model one fixed question with a few fixed answers, and measure how often it is right. That is applied where the engine has text and no structure: SEC filings, and its own draft sentences.

**What was kept from it.** Two narrow jobs over already-computed results remain, because each concerns how text relates to evidence: judging whether a result bears on the question, and checking a written sentence against the result it cites. Selecting, gating and ranking by a model's own sense of merit were dropped.

**What would reopen the question.** This is a decision to revisit, not a permanent ban. All three would need to hold:

- the future predictive evaluator ([Product boundaries](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md#25-product-boundaries)) has at least a year of scored results for a comparable job, so there are known answers to measure against;
- a local, open model of this kind exists and fits Light Mode;
- a specific job is named that passes the test above and beats a plain rule.

**Naming.** The engine supplies evidence and the investor decides, so "decision" is avoided. "Judgment layer" and "assessment layer" were considered and dropped: a newcomer hears the system judging the investment, and "assessment" echoes credit and suitability assessments. The jobs carry plain names: *ask*, *filing reading*, *answer check*. A model's output is a *reading*. Where one umbrella term is needed, it is *evidence reader*.

### Where judgment is genuinely soft

Three jobs looked rule-based at first and are not entirely. Each has a soft part, and in each the soft part is the investor's words, not the evidence.

| Soft question | Who settles it | How |
| :--- | :--- | :--- |
| Which analyses matter most for a vague goal? | A rule first; a model only if it wins | Every applicable analysis runs. A topic rule orders what is shown by relevance to the question. A model replaces the rule only after beating it on labelled pairs |
| How far should an average be trusted when one year is unusual? | A rule | The engine flags the unusual year as a warning; the number does not change; the filing may state the cause |
| Which instruments suit this investor's preferences? | The investor | Their stated conditions become a visible filter that the engine applies by rule. They may name one measure to sort by. Weighing several measures against each other is a composite across instruments and is outside the engine ([Product boundaries](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md#25-product-boundaries)) |

### Autonomy
The product distinguishes **bounded agentic workflow** from **unattended autonomy**.

Through v0.3, the system may respond to an explicit user request, including a plain-English question, by queuing/fanning out independent deterministic analyses, executing them concurrently within bounded process/resource limits, retaining completed Analysis Runs, and using the local LLM to synthesize already-computed typed evidence.

Unattended scheduling, proactive monitoring, notifications, self-initiated multi-step research, and long-lived background services remain v1.0 work. Configured steps/retries/timeouts remain hard boundaries for any LLM orchestration.

### Explainability
Capture observable execution evidence through structured trajectory telemetry. Never infer private model reasoning. An answer's sources are its explanation: each sentence lists the evidence it rests on.

---

### Structured output
Step 2.2 prefers native schema constraints when supported, retains Pydantic validation, and uses configured fallbacks. Model/schema compatibility needs direct empirical evidence.

### Measuring model-based steps (v0.3)
- The answer key comes from SEC records or review by hand, never from a model. This is the same rule that keeps Golden expectations independent of the code under test.
- Every model-based reader is compared with a keyword rule on the same passages. If it does not win, the rule ships.
- Wrong "found" and wrong "not found" answers are counted separately. "Not determined" is counted too, not hidden.
- Results are recorded with the model's name and version, and measured again when the model changes.
- Sets and bars are fixed before the first measured run. Prompts are tuned on separate examples, and only the held-out set counts.
- Rare facts need a balanced set: as many passages where the fact is present as absent, including hard cases where the key words appear without the fact.
- One person's preferences are never an answer key. They record taste, not fact.
- Every model-based job gets the same treatment: a labelled set of stated size, a rule to beat, and a bar. That includes relevance, where the rule to beat is the topic rule.
- The jobs share one narrow reader interface and one measuring harness, defined once.
- Where a model exposes a probability for each fixed choice, it is stored and used only to set a measured cut-off below which the reading becomes *not determined*. Results report the share answered alongside how often those answers were right.
- A reader that passes is "validated at its threshold". "Calibrated" needs far more cases than a personal project can label.

---

# 12. AI Engineering Strategy

### Model modes
Light Mode is the recommended adoption mode; Full Dual-Tier remains optional.

### Prompt/schema discipline
- system-role invariants;
- context management;
- native structured output where supported;
- Pydantic validation/fallbacks.

### Evaluation
Step 2.5 measures:
- strategy/tool selection (Graham Number and Graham Growth Value are each their own registered tool, so this category alone covers choosing between them);
- deterministic numerical correctness;
- overall case success.

Real-model evaluation is empirical and separate from deterministic regression infrastructure.

v0.3 adds three measured sets, each with its own answer key:
- questions and the research plan each should produce, including questions that must be declined;
- filing passages and the correct reading of each;
- correct sentences and copies with a planted error.

---

### Agentic feel before autonomy
Step 3.4 should let a user maintain ticker/analysis lists, start a refresh, and inspect already-completed runs while the user-started process handles other independent jobs concurrently. This delivers useful “do the legwork for me” behavior without pretending a daemon or proactive autonomous analyst already exists.

 The LLM may explain and compare evidence or suggest what to inspect next; it never invents financial facts, performs the deterministic calculation, or supplies an unrequested growth assumption.

### Asking in plain English (v0.3)

The example below is illustrative. The company and figures are invented, and two of the analyses arrive with Step 3.5.

```text
$ ian ask "Is Example Corp's financial position getting weaker?"

Example Corp (EXMP) — as of 2026-10-06

Two of the three checks I could run point to a weaker position than a year ago.
  - Altman Z-Score fell from 3.1 to 2.4, from the "safe" zone into the "grey" zone. [1]
  - Interest coverage fell from 6.2 to 3.8 times. [2]
  - The auditor's report in the latest annual filing raises no going-concern doubt. [3]
I could not check free-cash-flow growth: only three annual periods are available. [4]

This is evidence for your own research, not a recommendation.

Sources
[1] Altman Z-Score: runs as of 2025-10-06 and 2026-10-06 (SEC EDGAR annual facts)
[2] Interest Coverage: runs as of 2025-10-06 and 2026-10-06 (SEC EDGAR annual facts)
[3] Filing reading: Form 10-K filed 2026-02-19, auditor's report
[4] FCF & Earnings Growth: run as of 2026-10-06, not enough history
```

What the example shows:

- **The answer comes first**, as in every other view.
- **Every statement has a source.** `--details` shows the evidence behind each number and the passage behind each reading.
- **The engine placed every figure.** The model wrote the words around them.
- **Missing evidence is said out loud**, with its reason.
- **No score, no odds, no verdict.**

Declining is a normal answer, not an error:

```text
$ ian ask "Should I buy EXMP?"

I can't tell you whether to buy. I can show what the evidence says about its valuation,
financial strength, earnings quality, price trend and recent filings. Ask about any of these.
```

If a model is unavailable or too many sentences fail the check, the user gets the ordinary result views. Nothing depends on a model to see a result.

### If no local model is good enough

That outcome is planned for and is not a failure. The milestone then delivers its floor:

- a fixed menu of question types, with free text matched to the menu by keywords;
- answers assembled by rule from templates, with the same sources and the same engine-placed numbers;
- filing events, plus keyword rules for facts that exist only as prose.

A newcomer still asks a question and gets a sourced answer. What is lost is free phrasing on the way in and fluent phrasing on the way out.

### Presentation priority
Rich terminal presentation and the workspace/run-history workflow come first because plain-English answers are built on them and fall back to them. A graphical interface inside this repository, full-screen TUI, high-fidelity charts, and executive report generation remain deferred; the separate GUI application consumes the local HTTP API.

### Outside assistants
The same evidence and Answer Record shape could serve an assistant the user already has, through the deferred MCP server. The local `ian ask` path and an outside assistant would then be two ways to reach the same evidence.

### Screening and portfolio construction
An earlier vision had a loop: select analyses, run them, rank and gate the results with a model, then let the person decide. The project no longer plans to own the ranking step. The loop can still be served by applications outside the engine that consume the same evidence, stated-preference filters and Answer Records, with the person deciding ([Product boundaries](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md#25-product-boundaries)):

- **Discovery.** A future loop could scan a universe of instruments, applying the filters an investor states to the engine's evidence for each one. Screens and rankings the project would design or validate itself belong to the future predictive evaluator.
- **Portfolios.** A [future portfolio application](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md#future-portfolio-application) keeps the investor's holdings, tracks their performance and rebalances toward the investor's targets, asking the engine for evidence about each instrument and about holdings it supplies.

### A shared fixed-question reader
The reader behind filing reading and the answer check (text in, one of a few fixed answers out, with measured accuracy) is not specific to finance. Its interface and measuring harness are defined once in v0.3. It could become its own package if a second user appears.

---

