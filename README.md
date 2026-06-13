# NBA Draft Pick Value: A Winner's Curse Analysis

An analysis of which NBA draft pick slots consistently over or underperform their historically expected career output.

## Motivation

The NBA draft is one of the most consequential decisions a franchise makes. Teams invest enormous resources into scouting and selecting players, yet certain pick slots consistently disappoint relative to historical expectations. This project fits an expected output curve across pick slots and identifies where actual career production diverges most from what that draft position typically delivers.

## Data Sources

- **Basketball Reference** -- draft data for 19 classes (2000-2018), exported as CSV by year
- **RealGM** -- historical salary cap figures by year (used for salary normalization, retained in dataset for reference)

## Methods

VORP (Value Over Replacement Player) was selected as the primary career value metric. It is cumulative, context-adjusted, and measured against a replacement-level baseline, making it well suited for evaluating draft picks over full careers.

An exponential decay curve was fit to mean VORP by pick slot using scipy. The residual between actual and expected VORP identifies which pick positions consistently over or underperform their historical baseline.

## Key Findings

- Pick #3 is the strongest overperformer in the draft (+7.8 residual)
- Pick #2 is the worst value pick in the entire draft (-7.4 residual), with a median VORP of just 2.5
- Underperformance clusters at picks 2, 6, 8, and 12
- Late first round picks (25-30) consistently beat expectations
- Biggest busts: Kwame Brown, Anthony Bennett, Greg Oden, Darko Milicic, Markelle Fultz
- Biggest steals: Stephen Curry (pick #7), Kawhi Leonard (pick #15), Jimmy Butler (pick #30)

## How to Run

1. Clone the repository
2. Install dependencies: `pip install pandas numpy matplotlib scipy`
3. Run all cells in `nba_draft_value.ipynb`