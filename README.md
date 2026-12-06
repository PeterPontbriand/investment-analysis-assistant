# Investment Analysis Assistant

Planning for a local assistant that answers plain-English questions from the evidence the [Investment Analysis Engine](https://github.com/PeterPontbriand/investment-analysis-engine) provides. This repository holds early planning and reference material only. There is no working software yet and nothing to install.

The assistant is meant to run on the investor's own computer with a local language model. It reaches the Engine only through the Engine's versioned local HTTP API. A model's job here is narrow: it understands a question, writes sentences, and checks them. The Engine places every number.

Start with the [plan](docs/PLAN.md). How this application relates to the others is described in the [suite documentation](https://github.com/PeterPontbriand/investment-analysis-suite).

## License

Apache License 2.0. See [LICENSE](LICENSE).
