# Predicting upsets against ATP top-20 players

CT4101 Machine Learning project, University of Galway. Anna Kramska, 26100706

## Question
When a top-20 player plays someone ranked at least 20 places below them, can the result be predicted before the match?

## Data
"ATP Tennis 2000-2026 Daily update" (version 1209) from Kaggle, which pulls its data from tennis-data.co.uk. License: CC0 Public Domain.

https://www.kaggle.com/datasets/dissfya/atp-tennis-2000-2023daily-pull

The CSV isn't included in the repo. 
Download it from the link above, make a `data` folder, and save it there as `atp_tennis.csv`.


- ## Files
- `data/` - where the CSV goes
- `notebooks/1_data_exploration.ipynb` - data audit, preprocessing, models, test results, error analysis and conclusion
- `reports/final_report.pdf` - final report
- `reports/figures/` - confusion matrices saved from the notebook
-  `reports/demo_video.mov` - 5 minute demo video
- `requirements.txt` - packages used


## How to run
Python 3.14.4. In Terminal, from this folder:

```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Then open `notebooks/1_data_exploration.ipynb` and click Kernel > Restart Kernel and Run All Cells.


## Assistance
I used Claude during my work for Milestones 2 and 4 to understand what each milestone required, set up my environment, check that I met each requirement, and help make sure I included everything in my report. Claude also suggested some model settings, which I checked against the Week 6 and 7 slides. I mainly relied on CT4101 lecture slides from Weeks 1 to 7 to write and structure the code. I also used the official pandas and scikit-learn docs linked in the slides as resources for writing the code. I verified all my work by running everything myself and checking all the outputs.