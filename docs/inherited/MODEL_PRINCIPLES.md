# Model rules inherited from the Engine's plans

> Moved from the Investment Analysis Engine repository on 2026-12-06. Source: `docs/project/MASTER_PLAN.md` at commit [f2c38ae](https://github.com/PeterPontbriand/investment-analysis-engine/blob/f2c38aefd8483ebf1d660270da6504f7e8f36967/docs/project/MASTER_PLAN.md). These are the Master Plan's design principles 1, 2, 4, 15 and 17, its section 4 on hardware and model tiers, and the prompt-injection rule of its section 5, kept word for word. Relative links were rewritten to point at that commit, so they show the source as it was when this text was moved. On 2026-12-29 the hardware examples were removed, because the suite's documents describe required capabilities and name no hardware brand or model.

## Design principles

Numbers are those in the Engine's Master Plan.

1. **Deterministic Execution over Autonomous Guesswork:** Perform math, caching, and data processing in native Python functions; use the LLM strictly for task planning, tool selection, and narrative synthesis. From v0.3 those jobs narrow to four: understand the question, read a named part of a filing, write sentences, and check them. Rules, not the model, then decide which analyses apply.
2. **Local-First & Isolated by Default:** No cloud dependencies for core reasoning; network outbound calls require an explicit local cache miss and pass through an outbound guardrail.
4. **Explicit Schema over Prompt Parsing:** Enforce native JSON Schema validation at the API boundary to eliminate unstructured string parsing where supported.
15. **Answers Are Built Only From Stored Evidence:** A plain-English answer may state only what stored evidence supports. Every sentence names its evidence, every number is placed by the engine from a stored value, and missing evidence is stated, not skipped. An answer is stored once; showing it again never calls a model.
17. **Measured Before Trusted:** A model-based step is used only after its accuracy has been measured against known answers on the model Light Mode actually runs. If a plain rule does the job as well, the rule is used.

## Hardware strategy and model tiering

| Mode / Tier | Target Models (examples) | Typical Footprint | Primary Responsibilities |
| :--- | :--- | :--- | :--- |
| **Light Mode (default)** | `qwen2.5-coder:14b-instruct-q4_K_M` or smaller quantized models | ~8–16 GB VRAM **or** 32–64 GB unified memory | Tool extraction, schema validation, single-step analysis, basic synthesis. Usable by most target users. |
| **Full Dual-Tier — Fast** | `qwen2.5-coder:14b-instruct-q4_K_M` | ~9–11 GB | Tool extraction, schema validation (when dual-tier is active). |
| **Full Dual-Tier — Deep** | `qwen2.5-coder:32b-instruct-q4_K_M` **or** `deepseek-r1:32b` (configurable) | ~19–24 GB | Multi-step planning, complex synthesis, higher-fidelity report generation. |

- Light Mode is the **recommended default**. Plain-English answers (v0.3) must run within its footprint; a second, smaller model is allowed only if both fit together.
- Full Dual-Tier Mode remains fully supported for users with workstation-class hardware.
- See `docs/user/HARDWARE.md` for consumer hardware guidance.

Deep-tier model selection (when used) remains a configuration choice rather than a hard commitment.


## Security rule

- **Prompt Injection Defense:** External data (e.g., news headlines, raw text from financial APIs) is sanitized and wrapped in clear data delimiters before injection into model context. From v0.3 this covers SEC filing text: a model reading a filing may answer only fixed questions with fixed choices, and the model that writes an answer sees findings and short quoted passages, never a whole filing.
