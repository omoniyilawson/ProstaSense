# Model training

Empty until real, ethics-approved clinical data is available. When it exists, it should follow this schema (binary-encoded, one row per patient):

| column | type | notes |
|---|---|---|
| age | int | |
| psa | float | ng/mL |
| family_history | 0/1 | father or brother affected |
| abnormal_dre | 0/1 | |
| prior_negative_biopsy | 0/1 | |
| cancer_found | 0/1 | ground truth — biopsy outcome |

Never commit real patient data to this repo, even de-identified. `.gitignore` blocks `*.csv` at the repo root for this reason — keep real datasets outside version control (or in a private, access-controlled data store) and only commit code.

Planned first script: `train_model.py` — logistic regression baseline via scikit-learn, matching the variable set in `track-a-software/web-prototype/risk_readout.html`.
