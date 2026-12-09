# Reference copy of the Engine's retired model loop

This is not part of any build and does not run. It is kept for study.

- **Source:** the Investment Analysis Engine repository at commit `f2c38aefd8483ebf1d660270da6504f7e8f36967`, tagged `model-loop-snapshot` there. Files are copied unchanged under their original paths.
- **Why it does not run:** the files import Engine modules (`investment_analysis_engine.*`) that are not in this repository. The loop called the Engine's tool dispatcher through Python imports; this application may reach the Engine only through its HTTP API, so the tool layer has to be rewritten as an API client.
- **What is here:** the tool-selection loop (`orchestrator/loop.py`), its prompts and runtime guardrails (`prompts.py`, `RUNTIME_AGENTS.md`), the local-model client (`llm/`), the structured-output layer (`schema/`), the Ollama runner used by the Engine's `evaluate` command, and the tests of the `llm` and `schema` code (`tests/llm`, `tests/schema`).
- **Tests copied from other folders:** `tests/orchestrator/test_orchestrator.py`, `tests/orchestrator/test_reliability_enforcement.py` and `tests/evaluation/test_ollama_runner.py`. They exercise the loop and the Ollama runner and may reference Engine fixtures that are not copied.
- **Not copied:** the tool handlers, dispatcher, tool registry and reliability modules that the Engine's strategies still use. They remain in the Engine.

The history of the loop is in the [suite documentation](https://github.com/PeterPontbriand/investment-analysis-suite/blob/main/docs/history/MODEL_LOOP.md). The license of the copied files is Apache-2.0, as in the Engine. They were published under that license and stay under it. This does not set the license of the assistant's new code.
