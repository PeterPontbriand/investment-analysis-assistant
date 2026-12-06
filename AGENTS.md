# Rules for contributors and agents

- This repository owns the assistant's own plan. How the applications divide the work is recorded in the [suite documentation](https://github.com/PeterPontbriand/investment-analysis-suite); do not restate it here beyond a link.
- The assistant reaches the Engine only through its versioned local HTTP API. It never reads the Engine's database or imports its code. Material under `reference/` is kept for study and is not part of any build.
- A model never types a number into an answer, never advises, and never scores, ranks or predicts. Every statement traces to stored evidence.
- Anything needed later lives in this repository, never only in a chat or a note.
- Never add AI or tool attribution anywhere: no model-naming trailer, no "generated with" footer or badge, no vendor credit in commits, branch names, pull request text or issues.
- Write "project owner", never a person's name, in pull request text.
- Pull requests are squash-merged with titles in the form `type(scope): description`. The project owner opens and merges every pull request.
