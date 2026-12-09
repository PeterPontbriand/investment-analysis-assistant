# Reference copy of the Engine's retired trajectory telemetry

This is not part of any build and does not run. It is kept for study, as a starting point if this application records
what its own model loop does.

- **Source:** the Investment Analysis Engine repository at commit `9304fe68b6cf6449d5806d112bb73f013cb84167`
  (release `v0.2.0a9`), the last commit before the Engine removed its telemetry. Files are copied unchanged under
  their original paths.
- **Why it does not run:** the files import Engine modules (`investment_analysis_engine.*`) that are not in this
  repository, such as the settings, the clock, the database wrapper and the data-quality types.
- **What is here:**
  - the event model and its vocabulary, including the model-loop event types and fields (`core/trajectory_events.py`);
  - the recorder, which numbers events, redacts secrets, hashes payloads and never lets a sink failure reach the
    caller (`telemetry/recorder.py`, `telemetry/redaction.py`);
  - the run identity shared by one process (`telemetry/run_context.py`) and the short summary of recent events
    (`telemetry/recent_events.py`);
  - the JSONL sink with file-count and size retention, and the SQLite sink over the Engine's repository
    (`telemetry/sinks/`, `data/repositories/trajectory.py`);
  - the hook that recorded rejected data-quality inputs as error events (`telemetry/quality.py`);
  - the `trajectory_events` table, defined in the Engine's first migration (`0001_persistence.py`; the file's other
    tables are not telemetry);
  - the tests of all of these (`tests/telemetry/`, `tests/_recording_sink.py`,
    `tests/data/repositories/test_trajectory_imports.py`).
- **How the Engine used it:** the [model loop](../ian-loop/README.md) recorded prompts, model responses, token counts,
  retries and tool calls; after the loop left, only the Golden Suite runner and the command line's data-quality hook
  recorded events, and nothing read them back.

The license of the copied files is Apache-2.0, as in the Engine. They were published under that license and stay under it. This does not set the license of the assistant's new code.
