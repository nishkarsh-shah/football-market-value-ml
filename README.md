# Football Market Value ML

Predicts football player market value in € millions from player profiles, season performance and past valuations across seven European leagues, and tests it on seasons the model never saw. An exploratory project, not a production valuation system.

| Test error (MAE) | Compared with the first model | Leagues | Test seasons |
|:---:|:---:|:---:|:---:|
| **€3.29M** | 59.9% lower (€8.19M to €3.29M on the same 8,255 rows) | 7 | 2023/24 to 2025/26 |

## Results

| Model | What changed | Test MAE |
| --- | --- | ---: |
| Median baseline | Predict the training-set median for every player | €9.80M |
| V1 | Linear regression on age, appearances, goals, assists and minutes | €8.16M |
| V2 | Log-transformed target | €7.53M |
| Last season's value, copied | Baseline, on the rows with a previous-season value | €4.26M |
| V3 | Added previous-season market value | €3.72M |
| V4 | Random Forest using the V3 features | **€3.29M** |

MAE is the average gap between the predicted and the real value. V3 and V4 use only rows with a known previous-season value, and V1 scores €8.19M on those same rows.

- **Last season's value did most of the work.** It cut the error from €7.58M to €3.72M on the same rows.
- **The Random Forest adds a smaller gain on top,** 11.6% lower than the linear model with the same inputs.
- **The most expensive players are still hard.** Contracts, wages, reputation and transfer demand are not in the data.

## How it works

1. Load player, appearance and valuation data with pandas, and turn dates into football seasons.
2. Keep player-seasons with an appearance in England, Spain, Italy, Germany, France, Portugal or the Netherlands, and add up appearances, goals, assists and minutes across competitions.
3. Add profile information, league labels and age at the start of the season.
4. Keep the latest valuation in each season, in millions of euros, and keep player-seasons with at least 450 minutes.
5. Split by time: train on 2016/17 to 2022/23, test on 2023/24 to 2025/26.

## Limitations

- Valuation timing is treated as an approximate end-of-season value. Possible leakage across time has not been fully redesigned.
- The league label uses the latest top-7 appearance in a season, which simplifies things for players who move leagues.
- The features do not include contracts, wages, reputation, transfer demand or injuries.
- V1 can predict negative values, and V3 and V4 can overestimate superstar values.
- Results come from one time-based split. They are not a general benchmark.

## Data

Three compressed CSV files (`players`, `appearances`, `player_valuations`) from the [`dcaribou/transfermarkt-datasets`](https://github.com/dcaribou/transfermarkt-datasets) project, which names Transfermarkt as the source. The files are large, so Git ignores them. The upstream data is not continuously refreshed, so results can change if the files are updated.

## Run it

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
bash scripts/download_data.sh
```

Then run `football_market_value.ipynb` in Jupyter or VS Code. To download by hand, see the commands in the script.

## Repository structure

```text
.
├── football_market_value.ipynb  complete analysis and model comparison
├── scripts/download_data.sh     downloads the required datasets
└── requirements.txt
```

**Tools:** Python, pandas, NumPy, scikit-learn, Jupyter. Next steps: position and club context, better valuation timing, contract and transfer features.
