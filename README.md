# AgenticX: Exploratory analysis with a finding

**Finding:** the apparent Bronx lag in closing street-light requests depends on how 43% of its records are interpreted. See [findings_summary.md](findings_summary.md).

## Run
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt                     # Python 3.12 or newer
jupyter nbconvert --to notebook --execute --inplace eda.ipynb
```
No paid APIs or LLMs. Figures are written to `figures/` at 300 DPI.

## Contents
- `eda.ipynb`: audit, hypotheses, comparisons, stress tests, verdicts, figures
- `findings_summary.md` (+ `.pdf`, `.docx`): two-page plain-language summary
- `data/cleaned/`: output of the Data Cleaning Pipeline
- `data/raw/`: needed because cleaning blanked close dates that preceded creation dates; see `SOURCE.md` (CC BY-SA 4.0)

To re-export after editing the summary (needs pandoc and LibreOffice):
```bash
pandoc findings_summary.md -o findings_summary.docx
soffice --headless --convert-to pdf findings_summary.docx
```
