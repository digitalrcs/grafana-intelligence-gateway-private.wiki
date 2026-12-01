# Grafana Intelligence Gateway — Private

This wiki documents the private internal edition for internal deployments. The internal-edition repository is [https://github.com/digitalrcs/grafana-intelligence-gateway-private](https://github.com/digitalrcs/grafana-intelligence-gateway-private). Current development build: **1.2.0-private.2**, unsigned; private signing and deployment approval remain pending.

Connect an approved real AI provider; there is no bundled mock AI service or fallback. The analysis workflow adds evidence/freshness, presets, calculated sample statistics, incident briefs, supplied-data baseline comparisons and frozen follow-ups. See [Panel setup](Panel-Setup-and-Configuration).

The full feature set is retained: query-data analysis, dashboard and selected-panel capture, PNG/JPEG uploads, previews and explicit image submission. Use the Dashboard data source to reuse another panel's results. Captures do not deliberately refresh queries, but lazy panels and scheduled refreshes can still load data. Never infer a universal no-query guarantee from the successful local test.

- [Installation](Installation)
- [Panel setup](Panel-Setup-and-Configuration)
- [Share panel data](Connecting-Data-from-Other-Panels)
- [Image analysis](Image-Analysis)
- [AI provider settings](Configuration-AI-Providers)
- [LM Studio](LM-Studio-Setup)
- [OpenAI](OpenAI-Setup)
- [Copilot Studio preview](Copilot-Studio-Notes)
- [Prompts and context](Prompt-Engineering-Guide)
- [Private Docker demo](Docker-Private)
- [Private signing and deployment](Private-Signing-and-Deployment)
- [Validation](Validation)
- [Security](Security-Considerations)
- [Development](Development-and-Contributing)

This wiki is versioned under docs/wiki in the public source repository for the internal edition. The public edition has separate source and documentation; do not publish private capture changes there.

## Distribution boundary

This source repository and wiki are publicly readable. Grafana private signing governs installation for the intended internal instances; this edition is not submitted to the public plugin catalog because it retains cross-panel DOM capture. The separate catalog edition omits that functionality.

## Versioned documentation

The [multi-page user guide](https://github.com/digitalrcs/grafana-intelligence-gateway-private/tree/docs/multi-page-documentation/catalog-docs) covers setup, supported workflows, options, and troubleshooting. These development-branch pages will ship with the next release that includes the documentation integration.

This is the private edition. Its documentation is prepared for private distribution, not publication to the public Grafana catalog.
