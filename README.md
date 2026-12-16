# The Impact of 9/11 on U.S. Long-Distance Travel: ARIMA vs. LSTM

**Course:** OPAN 6603 Advanced Machine Learning & AI, Georgetown MSBA (December 2026)
**Team:** Tariq Firozvi and Lucas Reveco Tardio

## The question
How much did September 11, 2001 change U.S. air, rail and car travel, and how long did the effect last? To answer that, we forecast what travel *would have been* without 9/11 (the counterfactual) and compare it to what actually happened.

## What we did
- Used monthly U.S. travel data for air, rail and car, January 1990 to April 2004 (172 months).
- Split the data at September 2001. Models were fit on 1990–1998, tuned on a 12-month validation window, and scored on the 24 months just before 9/11.
- **Removed 12-month seasonality** (peaks in August, low in February) and took logs, so the models predict monthly percent changes.
- Compared **ARIMA** (9 specifications per mode, chosen by RMSE) with an **LSTM** (12-month sliding window, averaged across 3 seeds).
- Ran a **sensitivity check** to rule out the 2001 recession as the cause.

## Key findings
| | Result |
|---|---|
| **Best model** | ARIMA, with test MAPE of Air 3.06%, Car 1.38%, Rail 5.21%. It was more accurate, easier to explain, and has uncertainty bands, so the LSTM serves as a cross-check |
| **Air** | A deep, lasting drop: **31.8% below the counterfactual in Sept 2001**, and about **15.5% below over 32 months (≈313 billion passenger-miles)** |
| **Car** | Dipped **3.3%** in Sept 2001, then back to normal by October |
| **Rail** | No measurable impact |
| **Recession check** | Before Sept 2001 the forecast gaps were under 1%, so the drop came from 9/11, not the recession |

## Files
| File | Contents |
|---|---|
| `Sept11_Travel_Analysis.ipynb` | Full analysis with outputs |
| `Sept11Travel.csv` | Monthly air, rail and car travel, 1990–2004 |

**Run it:** put both files in one folder and run the notebook. Requires pandas, statsmodels, sktime, matplotlib and TensorFlow/Keras.

*AI use: as disclosed in the notebook, Claude helped with debugging and feedback. The analysis and conclusions are the team's own.*
