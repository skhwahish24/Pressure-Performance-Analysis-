Pressure Performance Analysis - Rajasthan Royals

SupeRR Selector Season 2 | Round 1: Identify the Most Reliable Players Under Pressure

A data-driven system that measures how batters and bowlers perform in high-pressure match situations compared with their own normal performance, using IPL and T20I ball-by-ball data from 2022 onwards.

Live dashboard: https://pressure-performance.streamlit.app/

Final Top 10 Rankings
Rank	Top 10 Batters	Top 10 Bowlers
1	Vaibhav Sooryavanshi	Allah Ghazanfar
2	Reeza Hendricks	Sufiyan Muqeem
3	Tim David	Mohammad Nawaz
4	Shreyas Iyer	Tim Southee
5	Liam Livingstone	Josh Hazlewood
6	Glenn Phillips	Abrar Ahmed
7	Ryan Rickelton	Prasidh Krishna
8	Naman Dhir	Adil Rashid
9	Fakhar Zaman	Saim Ayub
10	Glenn Maxwell	Noor Ahmad

Players are ranked by their average rank across three pressure thresholds (T1, T2, T3). Bowlers must qualify in at least 2 of the 3 thresholds.

How Pressure Is Defined

For every legal delivery, the match situation is rebuilt: score, wickets fallen, target, runs required, balls remaining, required run rate (RRR), innings phase and knock-out status.

Batting pressure: chasing with RRR above 9.0, 3 or fewer wickets in hand, death overs (16-20), or knock-out matches.

Bowling pressure: defending in the death overs, defending in a close chase (RRR of 9.0 or below), facing a set partnership above 30 runs, or knock-out matches.

Three thresholds are used to test how stable the rankings are:

Threshold	Meaning	Chase RRR	Wickets in hand	Overs
T1	Moderate pressure	above 8.0	4 or fewer	15-20
T2	Standard benchmark	above 9.0	3 or fewer	16-20
T3	Extreme / crunch pressure	above 10.0	2 or fewer	17-20

All thresholds also include knock-out matches. In the full dataset, 91,435 of 200,961 deliveries (45.5%) meet at least one pressure condition under the standard benchmark. This is a high share, which is why the stricter T3 test is used.

How Players Are Rated

Batters

Rating = 0.50 x (100 + min(35, Pressure SR - Baseline SR))
       + 0.50 x (Adjusted Pressure SR / League Expected SR x 100)

The first part compares a batter with their own normal strike rate (the improvement is capped at +35 so one very low baseline cannot dominate). The second part compares them with the league average in the same situation.

Bowlers

Rating = 0.55 x Economy Score + 0.25 x Wickets-per-Ball Score + 0.20 x Dot-ball Score

A bowler's pressure economy must also be better than the league expected economy to enter the top 10.

Fairness Rules
Minimum sample (batters): 200 pressure balls and 200 baseline balls.
Minimum sample (bowlers): 200 pressure balls, 150 baseline balls and 6 pressure spells.
Players below these limits go to a watch list and are not ranked.
Shrinkage: small samples are pulled toward the league average (Bayesian shrinkage, k = 100 balls).
IPL and T20I: each player is compared with the average of the same competition type.
T20I opponent strength: balls against top-tier teams are weighted 1.0 and balls against associate teams 0.75.
Players are grouped by player ID, not by name. Super overs are excluded.
An IPL-only top 10 is produced as a cross-check.
Dashboard Pages
Overview & Hidden Gems
Top 10 Batters
Top 10 Bowlers
Clutch Map (normal vs pressure performance)
Pressure Timeline (powerplay, middle, death)
Player Head-to-Head
Methodology & Formulas
Limitations
Pressure thresholds are analyst choices, tested with three levels rather than proven from the data.
The data has no fielding or dropped-catch information.
Several ranked players (for example Muqeem, Nawaz, Abrar Ahmed, Hendricks, Fakhar Zaman) have no IPL balls in the supplied dataset, so their ratings rely on T20I data only.
Vaibhav Sooryavanshi has a smaller sample (251 pressure balls) and qualified in 2 of the 3 thresholds.
Indian domestic tournaments are not in the dataset.
A large share of balls (45.5%) meets at least one pressure condition.
Repository Files
app.py              Streamlit dashboard
requirements.txt    Python libraries
final_batters.csv   Final batter results
final_bowlers.csv   Final bowler results
phase_data.csv      Phase-wise pressure data
assets/rr_logo.png  Team logo

The raw competition files are not included in this repository.

Run Locally

Use Python 3.12.

pip install -r requirements.txt
streamlit run app.py

Then open http://localhost:8501 in your browser.

Tech Stack

Python, pandas, Plotly, Streamlit. Hosted on Streamlit Community Cloud.

Halla Bol!
