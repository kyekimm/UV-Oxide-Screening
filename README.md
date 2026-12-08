# UV-blocking oxide candidate screening

**Project:** Database-driven screening of binary and ternary oxygen-containing materials for preliminary UV-related optical properties.

## Workflow

1. Query the Materials Project summary database for O-containing 2–3-element materials, initially restricted to computed band gaps of 2.0–4.2 eV.
2. Select entries satisfying **3.1 ≤ band gap ≤ 3.6 eV**.
3. Retain entries with **energy above hull ≤ 0.03 eV/atom**.
4. Apply the element exclusion list defined in the notebook.
5. Compare representative compounds and examine sensitivity to hypothetical band-gap shifts.

## Snapshot of results (query run on 2026-12-08)

| Stage | Count |
|---|---:|
| Initial MP query pool | 5,604 |
| Band-gap selection | 1,201 |
| Thermodynamic stability | 744 |
| After element exclusions | 395 |

These counts describe **MP database entries**, not validated sunscreen ingredients. Results may change if MP data or API behavior changes. The initial pool was prefiltered (2.0–4.2 eV), not a count of every oxide in MP.

## Files

- [`UV_oxide_screening.ipynb`](UV_oxide_screening.ipynb): executable Google Colab notebook.
- [`results/`](results/): CSV output tables and the screening/sensitivity figures from the reference run.

## Reproduce

Open the notebook in Google Colab, run the cells in order, and enter your **own** Materials Project API key at the hidden prompt. Never commit API keys, access tokens, or credentials to this repository.

## Scientific limitations

- Calculated band gaps are **not** direct measurements of UV blocking, visible transparency, or optical absorption coefficients.
- Energy above hull is a thermodynamic stability descriptor and not a guarantee of practical synthesis.
- MP summary band gaps may represent different calculation methodologies; a universal shift is not a verified correction.
- Toxicity, photocatalytic activity, particle size, and real sunscreen formulation performance are **not evaluated** here.

## Sources

- [Materials Project](https://next-gen.materialsproject.org/)
- [Querying Materials Project via API](https://docs.materialsproject.org/downloading-data/using-the-api/querying-data)
- [Materials Project electronic-structure methodology](https://docs.materialsproject.org/methodology/materials-methodology/electronic-structure)
- Course project guide: *Project_Topics_난이도별_v1.pdf*, p. 6
