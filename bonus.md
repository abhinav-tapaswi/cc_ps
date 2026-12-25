# Operation Paris · Call the Next Meeting

**Test period** 22 February–2 March 2025, Paris local time

## 1. Network meetings

The network’s recurring meeting was **03:00 at La Defense every 48 hours**. Taxi 9 attended all ten scheduled meetings from 2 to 20 February. Its partner was taxi 426 for the first five and taxi 339 for the next five. Extending that sequence gives five dates in the test period. Both taxis are visible on three dates. On the remaining two, one taxi’s shift was cut off before 03:00.

The table lists each taxi’s `row_id` and longest stop in minutes. An **observed** meeting requires both taxis in the same zone and clock hour, each with a stop of at least 10 minutes. An **inferred** meeting follows the schedule but has only one visible participant at that hour. All rows come from `test.csv` unless marked otherwise.

| Date | Hour | Zone | Taxi 9 | Taxi 339 | Evidence |
|---|---|---|---|---|---|
| 22 Feb | 03:00 | La Defense | `23546` · 32.5 min (train) | `27166` · 36.1 min | **Observed.** Taxi 9’s overnight shift started on 21 Feb, so its record appears in `train.csv`. |
| 24 Feb | 03:00 | La Defense | `29348` · 20.2 min | `28495` · 20.5 min | **Observed.** The taxis drove only 0.79 and 0.30 km that hour. |
| 24 Feb | 05:00 | Le Marais | `29119` · 22.6 min | `30165` · 20.4 min | **Observed outside the schedule.** Both stops qualify, but three other taxis also qualified here. The records cannot establish intent. |
| 26 Feb | 03:00 | La Defense | `27403` · 23.2 min | `31525` · 22.1 min | **Observed.** The taxis drove only 0.75 and 0.84 km that hour. |
| 28 Feb | 03:00 | La Defense | `26893` · 28.6 min | Cutoff at 01:00 · `26679` | **Inferred.** Taxi 9 drove 0.99 km at the scheduled time. Taxi 339’s 03:00 record is hidden. |
| 2 Mar | 03:00 | La Defense | Cutoff at 02:00 · `29581` | `28576` · 22.4 min | **Inferred.** Taxi 339 drove 0.61 km at the scheduled time. Taxi 9’s 03:00 record is hidden. |

## 2. Prediction rows immediately before a meeting

I filtered the network taxis to rows with `to_predict = 1` and matched each timestamp plus exactly one hour to the meeting times above. Only one row matched.

- **`row_id = 29581`** — Taxi 9, 2 March at 02:00, Saint-Germain. The next hour is the inferred 03:00 meeting at La Defense. The final CatBoost model predicted **`next_hour_km = 16.24976830510649`**, exactly as recorded in `submission.csv`.

At the cutoff, taxi 9 had driven 29.19 km in the current hour and averaged 22.46 km per hour over five consecutive observations. CatBoost’s SHAP values show that these two features raised the forecast by approximately 1.00 km and 1.13 km respectively. The model had no explicit meeting indicator. It may therefore overestimate the distance if the meeting took place. Taxi 9’s median distance during the ten scheduled training meetings was just 0.625 km.

Row `26679` predicts 02:00 on 28 February, one hour too early. Both 04:00 rows before the Le Marais encounter were history rows. Taxi 339’s later stop on 2 March supports the meeting inference and was excluded from the distance prediction.
