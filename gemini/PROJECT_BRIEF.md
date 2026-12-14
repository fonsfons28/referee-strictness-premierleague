# Quest 1: Premier League Referee Strictness Audit

## Core Questions
1. Who is the strictest referee? Does the ranking change between **cards per game** and **fouls per card**?
2. Who lets the game flow vs. blows the whistle constantly?
3. Do referees punish away teams more harshly than home teams, and who has the biggest gap?

## Data & Layout
- **Source:** football-data.co.uk -> England Football Results -> 2025/26 Premier League (`E0.csv`, 380 matches)
- **Libraries:** `pandas`, `matplotlib`, `seaborn`, `jupyter`
- **Key columns:** `HomeTeam`, `AwayTeam`, `Referee`, `HF`, `AF`, `HY`, `AY`, `HR`, `AR`
- **Folder structure:**
  - `data/epl_2526.csv`
  - `notebooks/referee_audit.ipynb`
  - `README.md`

## Milestones
- [ ] **Milestone 1 — Load & Inspect:** Confirm 380 rows (watch for blank trailing rows), check missing values, and verify unique referee names for typos or extra spaces.
- [ ] **Milestone 2 — Feature Engineering:** Create `Total_Fouls`, `Total_Yellows`, `Total_Reds`, and `Total_Cards`. Group by `Referee` to compute matches officiated, fouls per game, cards per game, and **fouls per card** (`sum(fouls) / sum(cards)` — do not average per-match ratios).
- [ ] **Milestone 3 — Filter Sample Size:** Apply a minimum threshold (e.g., 10+ matches officiated) and document how many referees were excluded and why.
- [ ] **Milestone 4 — Home vs. Away Bias:** Compare league-wide and per-referee home vs. away fouls, yellow cards, yellow card gap (`Away_Yellows_pg - Home_Yellows_pg`), and home vs. away fouls per card.
- [ ] **Milestone 5 — Visuals:** Create 3 charts with takeaway titles, labeled axes, and league-average reference lines:
  1. Horizontal bar chart ranked by **Fouls per Card**.
  2. Labeled scatter plot (**Fouls per game** vs. **Cards per game**) with 4 style quadrants.
  3. Grouped bar or dumbbell chart of **Home vs. Away yellow cards per game**, sorted by gap.
- [ ] **Milestone 6 — Verdict & Caveats:** Summarize key findings with exact numbers and note at least 2 dataset limitations (e.g., non-foul cards like dissent/time-wasting, rare red cards, high-stakes fixture assignments).

## Optional Bonus Quests
- Compare **2023/24**, **2024/25**, and **2025/26** to test whether referee strictness stays consistent across seasons.
- Compare **2020/21** (empty stadiums) against **2025/26** to inspect changes in away-team yellow cards.