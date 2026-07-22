# Climate Scenario Selector

**An interactive working of the NSW DCCEEW guidance _Selecting climate scenarios — key criteria and principles_ (June 2026).**

**Source guidance:** [Selecting climate scenarios — NSW DCCEEW](https://www.environment.nsw.gov.au/publications/selecting-climate-scenarios)

---

## What it does

The NSW Department of Climate Change, Energy, the Environment and Water (DCCEEW) guidance sets out four criteria for selecting Shared Socio-economic Pathway (SSP) climate scenarios in a structured, transparent way. This tool turns that guidance into a step-by-step selector:

- **Guided flow** — answer the four criteria questions (setting the context, time horizons, risk appetite, model uncertainty) in any order, and receive the suggested minimum scenario set with the rationale for each criterion, traced back to the guidance's Tables 1–5.
- **Worked examples** — load any of the six applications from Section 7 of the guidance (state significant development, adaptation planning, water infrastructure business cases, local government at low and moderate risk appetites, coastal hazard adaptation in national parks, agricultural impact assessment). Each shows exactly the scenarios and rationale the guidance itself states, with the four answers preloaded and editable.
- **Reference table** — the guidance's summary of criteria and suggested minimum requirements (Table 5) is reproduced on the front page.
- **Copy summary** — export the result as plain text for inclusion in project documentation.

The tool is a single self-contained HTML file with no build step, no dependencies and no data collection. Everything runs client-side.

## What it is not

> **This tool is a starting point, not the rulebook.** It reproduces the selection criteria only and returns *suggested minimums*. It is not a substitute for the full guidance or for professional judgement — always read the result alongside the [source document](https://www.environment.nsw.gov.au/publications/selecting-climate-scenarios).

The guidance itself stresses that suggested minimum requirements are "a suggested starting point rather than a complete or limiting set of scenarios", and that additional scenarios or sensitivity testing may be required where exposure, uncertainty or consequences are high.

## Fidelity to the source document

The tool reproduces the guidance's tables, principles and worked examples verbatim in substance. Where the document leaves a choice open or is silent, the tool resolves it and **discloses the resolution in the on-screen rationale** so it can be traced back to the source. The known interpretive points are:

| # | Interpretation | Basis |
|---|---|---|
| 1 | The 2060–2080 horizon (no scenario count mandated in Table 2) inherits "at least 2 SSPs, including one higher-emissions pathway" from the adjacent horizons and the §5.2 scaling principle. | Tool inference, disclosed inline |
| 2 | Where Tables 1 and 3 present the higher-emissions pathway as a choice ("SSP3-7.0 or SSP5-8.5"), the tool applies SSP3-7.0, per the §5.1 steer for physical climate risk. For non-physical contexts the basis is weaker and SSP5-8.5 remains an equal alternative. | §5.1, disclosed in rationale |
| 3 | Post-2100 selections add both SSP3-7.0 and SSP5-8.5 (Table 2 says "high- **or** very high-emissions"; the SSP5-8.5 sensitivity requirement in §7.1.1 is scoped to greatest-exposure cases). Conservative-side reading. | Table 2 + §7.1.1, disclosed |
| 4 | For mitigation decisions at a moderate risk appetite, SSP1-2.6 is kept as the primary scenario and SSP2-4.5 offered as optional sensitivity, rather than applying Table 3's literal "SSP2-4.5 and a higher-emissions pathway". | Tables 1, 2 and 5 consistently centre SSP1-2.6 for mitigation; disclosed |
| 5 | Selecting both the 2021–2040 horizon and screening-level analysis collapses the result to a single central SSP per the Table 2 note — except at a low risk appetite, where Table 5's single-scenario prohibition outranks the allowance. | Table 2 note vs Table 5; disclosed |

**Known typo correction:** the published guidance's §5.2 Principle box reads "2021–**2024**"; Table 2 and the surrounding text consistently use the IPCC 2021–2040 horizon, so the tool deliberately uses **2021–2040**.

If DCCEEW updates the guidance, these resolutions should be revisited.

## Deploying with GitHub Pages

1. Rename the HTML file to `index.html` and push it to the repository root (or a `/docs` folder).
2. In the repository: **Settings → Pages → Source**, choose **Deploy from a branch**, select `main` and `/ (root)` (or `/docs`), and save.
3. The tool will be served at `https://YOUR-USERNAME.github.io/YOUR-REPO/` within a couple of minutes.

No build step is required. Note that the copy-summary button uses the Clipboard API, which requires a secure (HTTPS) context — GitHub Pages provides this by default.

## Repository contents

```
index.html    — the entire tool (markup, styles, data model, recommendation engine)
README.md     — this file
LICENSE       — MIT
```

## Contributing

Questions, corrections and suggestions are welcome — please open an issue, or contact Dr Junjian Wang, Water Specialist, Aquifer Insight: junjian@aquiferinsight.com.au

## Licence and attribution

- **Code:** © 2026 Aquifer Insight, released under the [MIT License](LICENSE).
- **Guidance content:** contains information adapted from *Selecting climate scenarios — key criteria and principles* (June 2026, ISBN 978-1-76186-206-9, EH 2026/0172), © State of NSW and Department of Climate Change, Energy, the Environment and Water, reproduced for educational and non-commercial use with source, publisher and authorship acknowledged, per the department's [copyright terms](https://www.environment.nsw.gov.au/copyright). This project is not affiliated with or endorsed by the NSW Government.
- Built with Claude (Anthropic).
