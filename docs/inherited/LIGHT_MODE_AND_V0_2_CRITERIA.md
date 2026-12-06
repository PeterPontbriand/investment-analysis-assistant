# Light Mode and the version 0.2 criteria that left the Engine

> Moved from the Investment Analysis Engine repository on 2026-12-06. Source: `docs/project/milestones/v0.2/IMPLEMENTATION_PLAN.md` at commit [f2c38ae](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/milestones/v0.2/IMPLEMENTATION_PLAN.md). Step 3.6 (Light Mode), the Engine's version 0.2 success definition, and its exit criteria are kept word for word. On 2026-12-06 the project owner ruled that Step 3.6 and exit criteria 2 and 3 are no longer Engine concerns. A Desktop 1.0 release meets the intent behind Light Mode. Whatever of this fits the assistant's planning can be reworked here. Relative links were rewritten to point at that commit, so they show the source as it was when this text was moved.

### 4.12 Step 3.6 – Light Mode Support

**Goal**
The complete investor workflow—data fetch/cache → deterministic analytics → durable Analysis Run → concise/detailed inspection → bounded local-model synthesis—runs cleanly under Light Mode with a 14B-class (or smaller) model.

**Implementation outline**
1. Make Light Mode the configuration default (model tag, single-tier behaviour).
2. Ensure README, `docs/user/HARDWARE.md` and the GUI application's user guide give a new user a complete workflow to first analysis/watchlist refresh and stored-run inspection.
3. Add a minimal smoke test covering direct analysis or watchlist refresh, result persistence, concise rendering, and provenance inspection under Light Mode resource assumptions.
4. Confirm dual-tier functionality remains available as opt-in features.
5. Complete the Step 2.2 empirical schema/model compatibility check for the supported Light Mode configuration.
6. Add or validate a simple `ian analyze TICKER` entry point, and the same operation in the local HTTP API, that can request the default deterministic analyses and optionally ask the local LLM to synthesize only their completed typed results.
7. Ensure synthesis failure, timeout, or schema failure never discards valid deterministic Analysis Runs.
8. Expose synthesis through the local HTTP API, so that the GUI application can request it for a run or a refresh and show it.

Prefix matching for Analysis Run and refresh IDs, and a CLI glossary command, were dropped on 2026-10-30
([API plan A.3](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/milestones/v0.2/api/API_CONTRACT_AND_SLICE_PLAN.md#a3-step-36-items-dropped-2026-10-30)).

**Synthesis boundary**
The model may summarize, compare, flag tensions, and suggest what the investor may wish to inspect next. It may not invent financial facts, perform the deterministic arithmetic, silently select a growth assumption, or turn a screening result into an investment recommendation.

**Acceptance criteria (exit criterion for Step 3.6)**
- A new user who installs the GUI application with its documented installer and follows only Light Mode instructions can analyze/add a real ticker, refresh supported analyses, and revisit stored results. This step's record names the GUI release that met this criterion.
- The user can see a concise result and inspect detailed provenance without developer assistance.
- Bounded local-model synthesis works on the supported Light Mode configuration and is clearly downstream of deterministic results.
- Synthesis failure leaves deterministic results usable.
- Configuration defaults favor Light Mode and dual-tier remains optional.
- Documentation is consistent across README, `docs/user/HARDWARE.md`, the GUI application's user guide, Master Plan, and Discovery Workbook.

**Success definition for the milestone**<br/>
A clean, Light-Mode-capable analysis workflow exists that:
1. Logs full trajectories (prompts, tool calls, latency, tokens).
2. Enforces native Ollama JSON schema constraints + Pydantic validation.
3. Passes a golden-test suite at the ≥ 90 % target.
4. Has hard circuit-breaker and timeout limits.
5. Persists data, execution logs, and later investor-facing Analysis Run history in SQLite (WAL) with typed repositories and basic data-quality checks.
6. Presents Momentum, Graham, Free Cash Flow & Earnings Growth, **and the Step 3.5 quantitative screening suite** through a coherent terminal experience, and through the local HTTP API, with concise defaults, detailed provenance, explicit overrides/warnings or assumptions, resolution diagnostics, and machine-readable output.
7. Can be used end-to-end by a new user who installs the GUI application with its documented installer and follows only Light Mode instructions, to analyze or add a ticker, refresh supported analyses (including the Step 3.5 screens), revisit completed runs, and inspect the evidence behind a result.

## 7. Exit Criteria for Milestone v0.2

All of the following must be true before declaring the milestone complete and starting Milestone v0.3:

1. Steps 2.1–2.6 and 3.1–3.6, including the Step 3.4 research workspace and the Step 3.5 quantitative screening suite, and work package API are fully implemented and merged.
2. Step 2.5 Golden-test suite exists, runs headlessly, exercises Momentum, Graham Number, Graham Growth Value, and Free Cash Flow & Earnings Growth as independent strategies, and reports strategy-selection, numerical-correctness, and overall pass rates against the ≥ 90 % target.
3. A new user who installs the GUI application with its documented installer completes the investor workflow: direct/watchlist analysis (including selected Step 3.5 screens), refresh, persisted Analysis Run, concise view, detailed provenance, and bounded synthesis. A fresh repository clone following the Light Mode setup instructions completes the same workflow through the CLI.
4. CI pipeline is green on `main`.
5. Master Plan and Discovery Workbook cross-references remain consistent.
6. Temporary scaffolding and blocking TODOs are cleaned up or documented.
