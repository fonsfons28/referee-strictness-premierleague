# Premier League Referee Strictness Audit (2025/26 Season)

An exploratory data analysis (EDA) of all 380 matches from the 2025/26 English Premier League season investigating referee strictness, officiating styles, and potential home-vs-away booking bias.

## Project Questions
1. **Who is the strictest referee?** Does the ranking change when measuring *fouls per card* instead of raw card counts?
2. **How do officiating styles differ?** Which referees let the game flow vs. stop play frequently?
3. **Is there a home-team bias?** Do referees book away teams more harshly than home teams—and which officials show the largest gap?

---

## Key Findings *(17 Regular Referees with 10+ Matches Officiated)*

* **Strictest Referee:** **S Attwell** was the strictest regular official at roughly **4.65 fouls per card**, followed closely by **D England** (~4.98) and **M Salisbury** (~5.03).
* **Most Lenient Referee:** **C Pawson** was the most lenient regular official at roughly **7.87 fouls per card**, ahead of **M Oliver** (~7.02) and **A Madley** (~6.67).
* **Officiating Styles:**
  * *Strict & Card-Happy (Top-Right):* `[Referee Name]` (`[X.XX]` fouls/game, `[X.XX]` cards/game)
  * *Let Them Play (Bottom-Left):* `[Referee Name]` (`[X.XX]` fouls/game, `[X.XX]` cards/game)
* **Home vs. Away Bias:**
  * **16 of 17 regular referees** issued more yellow cards per game to away teams than to home teams. **M Salisbury** was the lone exception (~2.29 home vs. ~2.07 away yellows/game).
  * **Largest Away-Team Gap:** **S Hooper** showed the widest gap (~1.53 home vs. ~2.47 away yellows/game, roughly **+0.93** more yellows/game to away sides), followed closely by **T Bramall** and **P Bankes**.

---

## Visualizations

### 1. Referee Strictness Ranking (Fouls per Card)
*Lower values indicate a stricter official who reaches for a card after fewer fouls.*

![Referee Strictness](images/strictness_bar.png)

### 2. Officiating Styles (4-Quadrant Analysis)
*Dashed lines represent league averages, dividing officials into four distinct management styles.*

![Referee Styles](images/ref_styles_scatter.png)

### 3. Home vs. Away Yellow Cards per Game
*Sorted by the largest gap between away and home bookings.*

![Home vs Away Bias](images/home_away_bias.png)

---

## Methodology & Data Quality Decisions

* **Data Source:** Match-level 2025/26 Premier League dataset (`data/epl_2526.csv`) from [football-data.co.uk](https://www.football-data.co.uk/).
* **Data Audit:** Verified all 380 rows loaded cleanly with zero missing values across key match columns (`HomeTeam`, `AwayTeam`, `Referee`, `HF`, `AF`, `HY`, `AY`, `HR`, `AR`) and confirmed no duplicate referee spellings.
* **Metric Design (`Fouls_Per_Card`):** Calculated by dividing each referee's **season total fouls** by their **season total cards**, rather than averaging per-match ratios—avoiding unequal weighting of quiet vs. chaotic matches and division-by-zero errors on 0-card games.
* **Sample Size Filtering:** Filtered out part-time/guest officials with fewer than **10 matches officiated**, leaving **17 regular referees** to prevent small-sample outliers from distorting rankings.
* **Fairness Check:** Paired raw yellow card gaps (`Away_Yellows_pg - Home_Yellows_pg`) with Home vs. Away `Fouls_Per_Card` to distinguish between away teams simply committing more fouls vs. referees having a shorter fuse for away sides.

---

## Caveats & Limitations

* **Non-foul bookings:** Yellow and red cards are also issued for dissent, time-wasting, or simulation, which can slightly lower a referee's `Fouls_Per_Card` ratio.
* **Fixture assignment bias:** Senior officials are more frequently assigned high-intensity derbies and top-of-the-table fixtures, which naturally generate more cards regardless of personal strictness.
* **Single-season snapshot:** Results reflect one 380-match season; multi-season data would better separate consistent referee tendencies from single-season variance.

---

## Project Structure

```text
pl-referee-audit/
├── data/
│   └── epl_2526.csv               # 2025/26 Premier League match data
├── images/
│   ├── strictness_bar.png         # Chart 1: Fouls per Card ranking
│   ├── ref_styles_scatter.png     # Chart 2: 4-Quadrant officiating styles
│   └── home_away_bias.png         # Chart 3: Home vs. Away dumbbell chart
├── notebooks/
│   └── referee_audit.ipynb        # Full analysis and visualization notebook
└── README.md
```

---

## Tech Stack
* **Python** (isolated `.venv` virtual environment)
* **Pandas** (data cleaning, feature engineering, aggregation)
* **Matplotlib & Seaborn** (data visualization)
* **Jupyter Notebook** (interactive analysis)

---

## How to Run Locally

### Prerequisites
* **Python 3.9+** installed on your machine
* **VS Code** (with the **Python** and **Jupyter** extensions by Microsoft) or **Jupyter Notebook**

### Step 1: Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### Step 2: Create and Activate a Virtual Environment
Create an isolated `.venv` folder inside the project root:
```bash
python -m venv .venv
```

Activate it based on your operating system:
* **Windows (PowerShell / Command Prompt):**
  ```bash
  .venv\Scripts\activate
  ```
* **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```
*(You should see `(.venv)` appear at the start of your terminal prompt.)*

### Step 3: Install Required Libraries
```bash
pip install pandas matplotlib seaborn ipykernel
```

### Step 4: Run the Analysis Notebook
1. Open the main project folder in **VS Code** (`File → Open Folder...`).
2. Open `notebooks/referee_audit.ipynb`.
3. Click **Select Kernel** in the top-right corner → **Python Environments...** → select your **`.venv`** environment.
4. Click **Run All** on the top toolbar to execute every cell, reproduce all summary tables, and regenerate the charts in `images/`.

*(Alternative without VS Code: run `pip install jupyter` and launch `jupyter notebook` from the project root, then open `notebooks/referee_audit.ipynb` in your browser.)*