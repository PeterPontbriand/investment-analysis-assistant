# Rules for contributors and agents

- This repository owns the assistant's own plan. How the applications divide the work is recorded in the [suite documentation](https://github.com/PeterPontbriand/investment-analysis-suite); do not restate it here beyond a link.
- The assistant reaches the Engine only through its versioned local HTTP API. It never reads the Engine's database or imports its code. Material under `reference/` is kept for study and is not part of any build.
- A model never types a number into an answer, never advises, and never scores, ranks or predicts. Every statement traces to stored evidence.
- Anything needed later lives in this repository, never only in a chat or a note.
- Never add AI or tool attribution anywhere: no model-naming trailer, no "generated with" footer or badge, no vendor credit in commits, branch names, pull request text or issues.
- Write "project owner", never a person's name, in pull request text.
- Pull requests are squash-merged with titles in the form `type(scope): description`. The project owner opens and merges every pull request.

## Writing style

Write in STE-style: a plain style based on Simplified Technical English (ASD-STE100), without its controlled dictionary. These rules apply to documentation, plans, plan records, decision lists, pull request and issue texts, and messages to the project owner. They do not apply to code identifiers, API field names, command names, file paths or quoted error text, which stay exact.

- Keep each sentence short.
- Use the active voice.
- Give one action in each sentence.
- Use one term for one concept, and do not use synonyms for it. If a term is already defined, for example in the glossary, use that term.
- Explain a technical term where it first appears, or link to its definition.
- Keep every necessary condition, exception and statement of uncertainty. Do not delete them to make a text shorter.

## Interface text

Interface text is text that a user reads inside an application: screens, buttons, dialogs, status messages and error messages. The reader is a user who is not technical. Interface text follows this section instead of the STE-style bullets above. Quoted error text from other tools still stays exact.

- Write sentences that read naturally and stay concise. One sentence may list several actions, for example "install, update, or remove them". Do not split it only to give each sentence one action.
- Use the active voice. Use one term for one concept. Explain a technical term in plain words where it first appears.
- Do not repeat the same information in nearby text. Never call an app "this window" or "this copy".
- Capitalize the names of the suite apps. Use the full name ("Investment Analysis Engine") in titles and panel headings. Use the short name ("the Engine", "the Desktop app", "the installer") in running text.
- Write button labels with a capital on the first word only, and start each label with a verb: "Install", "Update installer", "Install adapter".
- Keep every necessary condition, exception and statement of uncertainty.
