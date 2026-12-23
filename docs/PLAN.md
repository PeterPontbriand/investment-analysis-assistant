# Plan

Status: early planning. Nothing here is scheduled, and nothing is built.

Development of the application continues in a private repository, `investment-analysis-assistant-app`, until the license is chosen. This repository stays public. It keeps the planning documents and the reference code that other documents link to, and its content does not change. The working plan is in that repository's `docs/PLAN.md`.

## What this application is for

A person asks a question about an instrument in ordinary words and gets an answer in ordinary words, built only from evidence the Investment Analysis Engine has stored. A local language model does narrow jobs: it understands the question, writes sentences, and checks them. It never calculates, never types a number, never advises, and never scores, ranks or predicts.

## Rulings that bind this application (2026-12-06, project owner)

1. The Engine has no interaction with models. This application, and any MCP adapter, reach it only through its versioned local HTTP API.
2. A model's reading of a filing is not Engine evidence. Any such reading is this application's own output.
3. Answer Records live in this application's own store, not in the Engine's database.
4. Executive PDF reporting belongs to this application and to whatever serves as its interface. Whether that involves the Desktop application is not decided.
5. The Engine's "Light Mode" step and two of its version 0.2 exit criteria are not Engine concerns. A loose variant may be planned here.

## Inherited material

Everything below was moved from the Engine's repository without rewording. It is a starting point, and the project owner has said the plans are not set in stone.

- [Version 0.3 plan](inherited/V0_3_PLAN.md): the plain-English question path, feasibility measurements, filing reading and answer checking.
- [Model principles](inherited/MODEL_PRINCIPLES.md) and [their reasoning](inherited/MODEL_REASONING.md).
- [Light Mode and the version 0.2 criteria](inherited/LIGHT_MODE_AND_V0_2_CRITERIA.md).
- [Version 1.0 steps 6 and 7](inherited/V1_0_STEPS_6_AND_7.md): multi-step autonomy and executive reporting.
- [Reference copy of the Engine's retired model loop](../reference/ian-loop/README.md). It is not part of any build.
- [Reference copy of the Engine's retired trajectory telemetry](../reference/ian-telemetry/README.md). It is not part of any build.

## Historical deployment configuration

The [Ollama deployment record](project/deploy/ollama/README.md) preserves a past model configuration. It is not an active recommendation.

## Open questions

- How the assistant's tool layer calls the Engine: a client generated from the Engine's published API description, or an MCP adapter.
- Where an MCP adapter's code lives, and whether it comes before or after the assistant's ask feature.
- How the assistant's own store relates to the Engine's several user databases.
- Which part of the version 0.3 plan is worth building first, given that its first work package is a feasibility measurement.
- Whether the assistant's interface is the Desktop application, a command line, or another application.

## Rules for the work

See [AGENTS.md](../AGENTS.md). The suite documentation holds the shared rules and the boundaries between applications.
