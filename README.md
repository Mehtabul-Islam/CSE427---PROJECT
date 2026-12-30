# Early Warning of Commercial Underperformance on Steam

Can we tell **before launch** whether a Steam game will sell poorly?

Many studies say yes, but they use information that only exists after launch (such as reviews and playtime), or they test on a random split. We test it honestly: no post-launch outcomes, newer games, and developers the model has never seen.

CSE427 course project, Group 2, BRAC University.

## Main findings

- **Honest testing removes most of the skill.** LightGBM's skill falls from 0.227 (random split, all features) to 0.075 (future years, new developers, launch-fixed features only).
- **The market changes fast.** Uncalibrated models trained on all past games do worse on new developers than simply repeating the 2022 results.
- **Recent data helps.** Training on the last 3 years and calibrating on 2022 gives a small but real gain for new developers: 0.041 (LightGBM, launch-fixed features) and 0.048 (Random Forest, all features).
- **A short alert list is the most useful output.** In the 10% of games the alarm is most sure about, about 98.5% stay at 50,000 owners or below. The normal rate is 92–93%.

*Skill = how much better the model's Ranked Probability Score is than a simple baseline. 0 means no better. The first finding compares with the training-set tier shares, and the third with the 2022 tier shares.*

![Leakage tax per model on the validation set](figures/fig1_leakage_tax.png)

*Validation set. Green is the skill that is left after honest testing.*

## The task

| Group | Owners | Share of games |
|---|---|---|
| 0 (low) | under 20K | 71.6% |
| 1 (middle) | 20K to 200K | 22.3% |
| 2 (high) | 200K or more | 6.0% |

We also build a yes/no alarm: will the game stay at 50,000 owners or below?

**Data:** 86,541 games, each at least 24 months old, cleaned from 155,369.

**Features:** 22 that are fixed at launch, and 74 in the full set, which adds features that can change later. Post-launch features such as reviews and playtime are banned.

**Models:** CART, Random Forest, AdaBoost, Multinomial Logistic Regression, Ordinal Logistic Regression, LightGBM, and a cumulative Explainable Boosting Machine (EBM). Each was tuned with 40 Optuna trials per split and feature set. We compare them with 3 simple baselines.

**Four tests, from easy to hard:**

| Split | What it tests |
|---|---|
| R1 | Random split |
| R2 | No developer appears in two parts |
| R3 | Train on games up to 2021, validate on 2022, test on 2023–2024 |
| R4 | The R3 test, but only developers never seen in training |

## Files

```
├── CSE427_Group_2.ipynb         full notebook with outputs
├── CSE427_Project_Report.pdf    final report
├── requirements.txt             Python tools needed
├── results/
│   ├── results_val.csv          scores of the first models
│   ├── results_tuned.csv        best settings for all 7 models
│   └── splits.json              which game is in train, validation and test
└── figures/                     the 4 result figures
```

## How to run it

The notebook is made for Google Colab.

1. Download `games.csv` (about 526 MB) from the exact version we used:
   [FronkonGames/steam-games-dataset @ 6acd684](https://huggingface.co/datasets/FronkonGames/steam-games-dataset/resolve/6acd6844251afcc943146b3c8d482c9e571062fd/games.csv)
2. In your Google Drive, open the folder `My Drive/Colab Notebooks/` and put in:
   - `games.csv`
   - `results_val.csv` and `results_tuned.csv` from the `results/` folder
3. Open the notebook in Colab and choose **Runtime → Run all**.
4. Check the file fingerprint printed by the first cell:
   `36cb7873a1603686fa0d2015248dd0c1`

The saved results let the notebook skip tuning, which takes several hours. `results_tuned.csv` must be there, or the notebook stops with an error.

**To tune everything again yourself:** delete `results_val.csv`, and delete every row of `results_tuned.csv` except the header row.

## Limitations

- Owner numbers are SteamSpy estimates in wide ranges, not exact sales.
- We removed games listed with "0 - 0" owners. Of these, 5,331 were old enough to keep, and many are probably real flops.
- Newer games had less time to gain owners, so part of the change over time may not be a real market change.
- Prices and store pages come from one snapshot in December 2026, not from launch day.
- The planned comparison of paid and free-to-play games with EBM was not done.

The full list is in the report.

## Data source

[Steam Games Dataset](https://huggingface.co/datasets/FronkonGames/steam-games-dataset) by FronkonGames (MIT license), collected from the Steam API and SteamSpy.

## Team

Md. Mehtabul Islam, Hossain Ismoth Zeanin, Raiyan Khan
