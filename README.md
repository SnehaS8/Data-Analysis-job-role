# Data Analyst Job Postings — SQL + Pandas Exploration

A weekend project exploring the Glassdoor **"Data Analyst Jobs"** dataset
(2,253 US-based postings, scraped ~2020) using SQLite/SQL for aggregation
and window functions, and pandas for text mining, correlation analysis,
and visualization.

## Project structure

```
.
├── analysis.ipynb        # Main notebook: cleaning, SQL, pandas, charts
├── data/
│   └── DataAnalyst.csv   # Source dataset
├── output/
│   └── data_analyst.db   # SQLite DB built from the cleaned dataframe
├── charts/                # Saved PNG charts
│   ├── 01_top_skills.png
│   ├── 02_salary_by_seniority.png
│   ├── 03_posting_trend.png
│   ├── 04_skill_heatmap.png
│   └── 05_remote_vs_onsite.png
└── README.md
```

## A note on dates

This dataset has **no posting-date field**. To still practice
`strftime()` / month-over-month SQL, the notebook generates a
**synthetic `posting_date`** column (randomly spread across a 12-month
window, seeded for reproducibility). Chart 3 and the MoM query should be
read as a **technique demo**, not a real seasonality signal — everything
else (titles, salaries, locations, skills) is the real scraped data.

## Questions asked

1. What job titles show up most often, and how do they cluster by seniority?
2. Where do data analysts get paid the most (and where is that signal reliable vs. noisy)?
3. Which tools/skills are mentioned most in postings, and does mentioning them correlate with higher pay?
4. How common is remote work, and does it pay differently?
5. What do unusually high-paying postings have in common?

## What I found

### Titles & seniority
"Data Analyst" (plain) dominates with 405 postings — nearly 3x the next
most common title ("Senior Data Analyst," 90). Bucketing all titles into
Junior/Mid/Senior via a SQL `CASE WHEN`, **Senior roles average ~$74K**,
**Mid ~$72K**, and **Junior ~$66K** — a real but modest seniority premium,
suggesting many "Senior" titles in this market are more about scope/title
inflation than dramatically different pay bands.

### Location
Filtering to locations with more than 5 postings (to drop noisy one-off
samples), the **Bay Area dominates the top of the pay table**: San Jose
($109K avg), Cupertino ($106K), Santa Clara ($105K), and Sunnyvale ($103K)
lead, all well above the overall average (~$72K). San Francisco itself
($99K avg, 119 postings) is the largest hub by volume. Broomfield, CO is
the only non-California location to crack the top 15.

### Skills in demand
| Skill | % of postings |
|---|---|
| SQL | **62%** |
| Excel | **60%** |
| Python | 28% |
| Tableau | 28% |
| R | 19% |
| AWS | 12% |
| Power BI | 11% |

SQL and Excel are clearly table stakes — appearing in roughly 6 of every
10 postings, far ahead of any single BI tool.

### Skill mentions vs. salary
| Skill | Avg salary (mentioned) | Avg salary (not mentioned) | Difference |
|---|---|---|---|
| Python | $74,734 | $71,093 | **+$3,641** |
| Tableau | $74,244 | $71,317 | +$2,926 |
| R | $73,398 | $71,819 | +$1,579 |
| SQL | $71,796 | $72,648 | -$851 |
| Excel | $71,667 | $72,810 | -$1,143 |
| AWS | $69,451 | $72,495 | -$3,044 |
| Power BI | $68,454 | $72,577 | -$4,123 |

Interestingly, the **ubiquitous skills (SQL, Excel) show roughly flat or
slightly negative salary association**, while **Python, Tableau, and R —
the less-universal skills — correlate with a modest salary premium**
(+$1.5K to +$3.6K). This lines up with basic labor-market logic: skills
everyone has don't differentiate pay, but skills that are still somewhat
specialized do. AWS and Power BI show a *negative* association, likely
because those postings skew toward lower-paid IT-support/BI-analyst roles
rather than causal effects of the tools themselves.

### Remote vs. on-site
Only **176 of 2,252 postings (~8%)** mention "remote" in the description
— this was a pre-2020-pandemic-normalization dataset, so remote work was
still the exception. Remote-mentioned postings pay slightly *more* on
average ($73,261 vs. $72,027), but have a noticeably *lower* average
company rating (2.8 vs. 3.2) — small sample size (176) means this should
be treated as a loose signal, not a strong conclusion.

### Outliers
Using the IQR rule, **139 postings (6.2%)** fall outside $24,250–$114,250.
All of the high-salary outliers are capped at exactly $150,000 (the
dataset's max), suggesting Glassdoor's salary-estimate model has a ceiling
rather than these reflecting genuinely unique compensation. These
high-salary postings skew toward **Information Technology** (36.7% vs.
25.3% overall) and are concentrated in Bay Area cities (Santa Clara, San
Jose, Menlo Park), reinforcing the location finding above.

##  takeaways

1. **SQL and Excel are the baseline, not the differentiator.** They appear
   in ~60% of postings each — more than any other tool — confirming they
   belong at the top of any data analyst resume. But because almost
   everyone has them, they don't show up as a salary premium; they're the
   price of entry, not a competitive edge.

2. **Python, Tableau, and R are where the (modest) pay premium lives.**
   Each adds roughly $1.5K–$3.6K to average advertised salary. If choosing
   where to invest learning time beyond SQL/Excel, this data suggests
   Python and Tableau are reasonable next picks — both for demand (28%
   of postings each) and for the salary association.

3. **Location dominates salary far more than any individual skill.** The
   gap between a San Jose posting (~$109K avg) and the overall average
   (~$72K) is roughly 5x larger than the biggest single-skill salary
   difference (~$3.6K for Python). For anyone optimizing for compensation,
   *where* the job is matters more than *which BI tool* it asks for.


- Salaries are Glassdoor's **estimated ranges**, not confirmed offers, and
  appear to be capped at $150K — likely compressing high-end outliers.
- "Remote" detection is a simple text-match on the job description and
  will under/over-count depending on phrasing.
- The seniority bucketing (`CASE WHEN` on title keywords) is a heuristic —
  e.g. "Data Analyst II" is bucketed as Senior due to "II", which may not
  always reflect actual seniority.
- `posting_date` is **synthetic** (see note above) — do not use Chart 3 or
  the monthly trend query for any real-world inference.


```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```

This regenerates `output/data_analyst.db` and all PNGs in `charts/`.
