# Fit is Not Invariance: Backtested Fit, Rationality, and Regime Change — a Methodological Critique of Calibration-first Modelling

**Samuel Inman-Altass** · Working paper, 2026 · [Read the paper (PDF)](https://drive.google.com/file/d/1f9XJbCzgflBXDC97EK4tym7XOtmx796u/view)

## In brief

Economic models are often judged by how well they match the past, through calibration and backtesting. This paper argues that a good fit to history is not evidence that a model will still hold when policy, institutions or expectations change, which is exactly when it is relied on most. It names the difference the *invariance gap* and sets out practical ways to test for it and report it.

## Approach

- **The distinction:** Vernon Smith's constructivist and ecological forms of rationality, used to separate how well a model fits within one regime from whether its behavioural mechanism carries over to another.
- **A formal statement:** the mapping from policy inputs to outcomes is allowed to change over time, so a backtest shows only that some mapping fits the past.
- **A protocol:** a six-step validation checklist and a minimum reporting standard for models used for policy, built on two checks: *transport versus refit* (the fitted mapping applied unchanged to a new regime, against one re-estimated on it) and whether the policy-relevant signs and rankings stay stable across regimes.
- **Illustrations:** the Asian Financial Crisis and bargaining experiments, where the same signals lead to different behaviour as norms, credibility and constraints shift.
- **A constructive alternative:** a population modelled as a mixture of behavioural types whose weights shift with the environment, so that policy conclusions are stated as conditional on the regime; a worked example shows a policy coefficient changing sign purely because the mix of types changes.

## Demonstration

A reproducible demonstration on public US data (FRED: the federal funds rate, consumer prices and industrial production), fitted on 1985–2007 and tested on 2010–2019:

- For industrial production growth, the effect of a change in the policy rate carries over at a one-month horizon, but not at six or twelve months, where its sign flips once the mapping is re-estimated.
- For inflation, the mapping fails the transport test at every horizon reported.

## Files

| File | What it is |
|---|---|
| `Replication package.ipynb` | Reproduces the paper's Appendix B: the transport-versus-refit protocol on FRED data, with its tables and rolling-coefficient figures |

## Running it

Open `Replication package.ipynb` in Jupyter and run it from the top. In its `SETTINGS (EDITABLE)` block, set `RUN_TAG` and `OUTCOME` to `'g'` for industrial production growth (Table and Figure B1), then set both to `'pi'` and run it again for inflation (Table and Figure B2). Results are written to `jem_protocol_out_g/` and `jem_protocol_out_pi/`.

## Licence and citation

© 2026 Samuel Inman-Altass. All rights reserved: you may read and cite this work, but not copy, reuse or republish it without permission (see [`LICENSE`](LICENSE)). To cite it, use **Cite this repository** on this page.
