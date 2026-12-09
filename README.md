<div align="center">

# 🏏 Pressure Performance Analysis
### Who delivers when the match is on the line?

**Rajasthan Royals | SupeRR Selector Season 2 | Round 1**

[![Open Live Dashboard](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://pressure-performance.streamlit.app/)

**👉 [Click here to open the live dashboard](https://pressure-performance.streamlit.app/) 👈**

*Halla Bol!* 💗

</div>

---

## 🎯 The Idea in Simple Words

Some players stay calm and score or defend well when the game is tense. Others struggle.
This project uses **IPL and T20I ball-by-ball data (2022 onwards)** to find out who is **most reliable under pressure**, by comparing each player's pressure performance with their own normal performance.

---

## 🏆 Final Top 10

| Rank | 🏏 Top 10 Batters | 🎯 Top 10 Bowlers |
|:---:|---|---|
| 🥇 1 | Vaibhav Sooryavanshi | Allah Ghazanfar |
| 🥈 2 | Reeza Hendricks | Sufiyan Muqeem |
| 🥉 3 | Tim David | Mohammad Nawaz |
| 4 | Shreyas Iyer | Tim Southee |
| 5 | Liam Livingstone | Josh Hazlewood |
| 6 | Glenn Phillips | Abrar Ahmed |
| 7 | Ryan Rickelton | Prasidh Krishna |
| 8 | Naman Dhir | Adil Rashid |
| 9 | Fakhar Zaman | Saim Ayub |
| 10 | Glenn Maxwell | Noor Ahmad |

> Players are ranked by their **average rank across 3 pressure levels** (moderate, standard, extreme). Bowlers must qualify in at least 2 of the 3.

### 💡 Two quick examples (real numbers from the data)
- **Tim David** scored at a strike rate of **191.7 under pressure**, against **151.3 in normal play**.
- **Allah Ghazanfar** conceded **7.36 runs per over under pressure**, against **9.57 in normal play**.

---

## 🖱️ How to Use the Dashboard

| Page | What you can do |
|---|---|
| 👑 Overview & Hidden Gems | See the big numbers and lesser-known stars |
| 🏏 Top 10 Batters | See each batter's pressure vs normal numbers |
| 🎯 Top 10 Bowlers | See each bowler's pressure vs normal numbers |
| ⚡ Clutch Map | Players above the line are better under pressure |
| ⏳ Pressure Timeline | See balls faced or bowled in powerplay, middle and death overs |
| ⚔️ Player Head-to-Head | Pick two players and compare them |
| 📖 Methodology & Formulas | Read exactly how everything was calculated |

---

## ⚙️ What Counts as "Pressure"?

**For batters:** chasing with a required run rate above 9, 3 or fewer wickets in hand, the death overs (16 to 20), or a knock-out match.

**For bowlers:** bowling in the death overs, defending in a close chase, facing a long partnership (above 30 runs), or a knock-out match.

We tested **3 levels** so the results do not depend on one choice:

| Level | Meaning | Required run rate | Wickets in hand | Overs |
|:---:|---|:---:|:---:|:---:|
| T1 | Moderate | above 8.0 | 4 or fewer | 15-20 |
| T2 | Standard | above 9.0 | 3 or fewer | 16-20 |
| T3 | Extreme | above 10.0 | 2 or fewer | 17-20 |

All levels also include knock-out matches.

---

## 🧮 How Players Are Scored

**Batters**
```
Rating = 0.50 x (100 + min(35, Pressure SR - Baseline SR))
       + 0.50 x (Adjusted Pressure SR / League Expected SR x 100)
```

**Bowlers**
```
Rating = 0.55 x Economy Score + 0.25 x Wickets-per-Ball Score + 0.20 x Dot-ball Score
```

Every player is compared **with their own normal level** and **with the league average** in the same situation.

---

## ⚖️ Keeping It Fair

- ✅ **Enough balls:** batters need 200 pressure balls and 200 normal balls; bowlers need 200 pressure balls, 150 normal balls and 6 pressure spells.
- ✅ **Small samples are pulled toward the average**, so lucky short spells do not win.
- ✅ **IPL and T20I** are each compared with their own competition average.
- ✅ **T20I opponent strength:** balls against top teams count 1.0, against associate teams 0.75.
- ✅ **Cross-check:** an IPL-only top 10 was also produced.
- ✅ Players are matched by player ID, not by name. Super overs are excluded.

---

## ⚠️ Limitations (Being Honest)

- The pressure levels are analyst choices, tested at three strengths.
- 45.5% of all balls meet at least one pressure condition, which is a large share.
- The data has no fielding or dropped-catch information.
- Several ranked players have no IPL balls in the dataset, so their ratings use T20I data only.
- Vaibhav Sooryavanshi has a smaller sample (251 pressure balls) and qualified in 2 of the 3 levels.
- Indian domestic tournaments are not in the data.

---

## 📁 Files in This Repository

| File | What it is |
|---|---|
| `app.py` | The dashboard |
| `requirements.txt` | Python libraries needed |
| `final_batters.csv` | Final batter results |
| `final_bowlers.csv` | Final bowler results |
| `phase_data.csv` | Powerplay, middle and death over data |
| `assets/rr_logo.png` | Team logo |

The organisers' raw data files are not included.

---

## 💻 Run It on Your Own Computer

Use Python 3.12.

```
pip install -r requirements.txt
streamlit run app.py
```

Then open http://localhost:8501

---

<div align="center">

**Built with Python, pandas, Plotly and Streamlit**

🏏 *Halla Bol!* 💗

</div>
