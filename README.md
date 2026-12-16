# What If We: Explain Concentration By Pressure

### Urban mobility and quality of life in London: the case of Stratford

New open-ups and new landmark destinations attract people. But when demand grows faster than stations and trains can handle, travelling experience gets worse, and the pressure may be squeezed out to nearby places.

## Hypothesis model

- **Concentration:** Improved access or new facilities might be associated with increased local flows.
- **Pressure turning point:** Once seats full, crowding makes travel feel sharply worse.
- **Redistribution:** When under pressure, demand shifts to nearby stations.
- **Management spillovers:** Crowd management may relieve it while increasing pressure elsewhere.
- **Recurrent cycle:** New Concentration emerge.

## Unevenly, in London

Across all Underground stations, typical-weekday entries + exits grew by 22% between 2007 and 2017. More recently, weekday entries + exits across the whole network fell to 25% of the 2019 level in 2020 and reached 91% by 2025. Change was uneven across London: in 2025, Zones 1 and 2 were furthest below 2019 (0.89 and 0.86), while Zones 5–6 were above it (1.10).

![London-wide weekday demand by fare zone compared with 2019](figures/part0a_london_by_zone.png)

Growth was not equally divided between stations either. Among 238 Underground stations, Stratford acquired both the largest increase in typical-weekday entries + exits between 2007 and 2017 (+101,000) and the largest growth rate (×2.29, against 22% for London).

![The ten Underground stations with the largest growth, 2007–2017](figures/part0b_station_growth.png)

## Stratford, more than doubled

Typical-day use of Stratford Underground station, the fastest-growing, more than doubled between 2007 and 2017. The largest jump came between 2010 and 2011, the year Westfield Stratford City opened.

![Stratford Underground station entries and exits, 2007–2017](figures/part1_stratford_growth.png)

## Everyday pressure, including neighbours

On a typical day in 2025, Stratford is still below its 2019 level (about 0.7–0.9×), while Hackney Wick is well above (1.4–1.8×).

![Typical-day demand at five stations compared with 2019](figures/part2_station_trends.png)

Shown on a map, year by year (circle colour = compared with 2019, circle size = number of people):

![Animated map of the five stations, 2018–2025](figures/part2_map.gif)

## Packed morning peak

On a typical 2025 weekday between 08:00 and 09:00, Central line and Elizabeth line trains leaving Stratford for central London run with all seats taken. Using a recent London crowding valuation (Yap, Wong & Cats 2023), a 10-minute ride feels like approximately 16 minutes on the Central line and about 24 minutes on the Elizabeth line, against 10–11.5 minutes off-peak. With the average of earlier studies, the figures are about 13 and 17 minutes.

![How long a 10-minute ride leaving Stratford feels, 2025](figures/part3_train_crowding.png)

## Event days, small stations stressed

On the 15 days of 2025 when a nearby station was busiest, compared with usual, the station reached 1.8–5.6× its usual level, while Stratford rose to 1.0–1.5×. The extremum was Sunday 18 May, the day of the Hackney Half Marathon: Hackney Wick had 5.6× its usual Sunday use. In absolute numbers, though, Stratford still took much more extra current that day (about 51,000 against 39,000 at Hackney Wick).

![Stratford compared with the busiest nearby station on the 15 busiest days of 2025](figures/part4_busiest_days.png)

## Forecasting the next weeks

RNN, LSTM, GRU networks were trained to predict each station's footfall for the next day based on the previous days, with 162 settings tried per station. On July–November 2026, the best model at each station was 10–26% more accurate than repeating last week (by RMSE). Errors were about 6% at Stratford, 9% at Stratford International and 14–18% at the three small stations. All recorded values were kept, including event peaks and closure days. Forecasts run until the end of February 2027.

![Daily footfall and forecast to the end of February 2027, five stations](figures/part5_forecast.png)

## Match-day alerts

Each day is marked green, yellow, orange or red by how far footfall was above its usual level (below 1.2×, 1.2–1.5×, 1.5–2×, 2× or more). On West Ham home match days, Stratford High Street and Pudding Mill Lane usually reach orange or red, while Stratford usually stays green or yellow. All 10 home matches to February 2027 are expected to be orange at those two stations. On 66 event days tested, a nearby station rose more than Stratford, but Stratford still took about 80% of the extra passengers.

![Footfall compared with usual on match and event days, five stations](figures/part6_match_day_alerts.png)

## Data sources

| Dataset | Publisher | Licence |
|---|---|---|
| Underground station entry/exit counts, 2007–2017 | Transport for London, via the [London Datastore](https://data.london.gov.uk/dataset/london-underground-performance-reports-em8qy) | Open Government Licence v2.0 |
| NUMBAT 2018–2025 (modelled typical days) | Transport for London, [crowding.data.tfl.gov.uk](https://crowding.data.tfl.gov.uk/) | [TfL Transport Data Service terms](https://tfl.gov.uk/corporate/terms-and-conditions/transport-data-service) |
| Station footfall, 2023 and 2025–2026 | Transport for London, [network demand data](https://tfl.gov.uk/corporate/publications-and-reports/network-demand-data) | TfL Transport Data Service terms |
| Event calendar (West Ham home matches and 2025 events) | Compiled from public sources | — |
| Background map | © OpenStreetMap contributors | Open Database Licence (ODbL) |

Crowding valuation: Yap, M., Wong, H. & Cats, O. (2023). Public transport crowding valuation in a post-pandemic era. *Transportation*. [doi:10.1007/s11116-023-10420-1](https://doi.org/10.1007/s11116-023-10420-1)

---

Powered by TfL Open Data. Contains public sector information licensed under the Open Government Licence v2.0. Map data © OpenStreetMap contributors (ODbL). Not endorsed by Transport for London. Text and figures: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), non-commercial use only (see [`LICENSE`](LICENSE)).
