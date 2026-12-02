# Take-home case study 

## The question

The assignment didn't contain a question, so I did some exploratory analysis in the "MyNotebook" notebook to try to find a good question to answer. 
I found some indication of upcoding, so I went and research that in more detail in relation to septicemia DRGs to then extend this analysis to other families codes. 
Many DRGs come in severity tiers. The top tier ("with MCC", major complication or comorbidity). If a hospital places an unusually large share of its cases in the MCC tier compared with peers, that is a lead worth reviewing for payment integrity.

## Repository contents

| File | What it does |
|---|---|
| `MyNotebook.ipynb` | Exploratory analysis|
| `sepsis_upcoding.ipynb` | Main analysis |
| `requirements.txt` | Python dependencies |

Both notebooks are saved with their outputs, so they can be reviewed on GitHub without running anything.

## How to run

### 1. Get the data

The CMS files are not in the repository. The analysis is focused on the inpatient dataset. However a couple of cells reference the outpatient hospitals dataset. 
Download the 2024 CSVs and save them in a "data" folder in the same level as the notebooks. 

- [Medicare Inpatient Hospitals – by Provider and Service](https://data.cms.gov/provider-summary-by-type-of-service/medicare-inpatient-hospitals/medicare-inpatient-hospitals-by-provider-and-service) → `MUP_INP_RY26_P03_V10_DY24_PrvSvc.CSV`
- [Medicare Outpatient Hospitals – by Provider and Service](https://data.cms.gov/provider-summary-by-type-of-service/medicare-outpatient-hospitals/medicare-outpatient-hospitals-by-provider-and-service) → `MUP_OUT_RY26_P04_V10_DY24_Prov_Svc.csv` (not really used)

The notebooks expect these csvs in the data folder 

data/
├── MUP_INP_RY26_P03_V10_DY24_PrvSvc.CSV
└── MUP_OUT_RY26_P04_V10_DY24_Prov_Svc.csv


### 2. Set up the environment

Developed with Python 3.13. With [uv](https://docs.astral.sh/uv/):

```bash
uv venv
uv pip install -r requirements.txt jupyter
```

Or with pip:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt jupyter
```

Both notebooks can be run top to bottom and each notebook loads the data itself from scratch.



## AI use

I have used AI for coding suggestions, debugging and to make the presentation more aligned. 


