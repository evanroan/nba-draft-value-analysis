5/11/26 Methodology 1st draft
The Question: Do NBA teams systematically overvalue high draft picks relative to the actual career value those players produce? And if so, where in the draft does value peak and where does it disappoint?
The Hypothesis: I expect the top 3 picks to be appropriately valued, with picks starting to become overvalued starting in the mid to late single digits. I expect teams to begin undervaluing prospects at some point after the mid-first round.
The Data I will need: Draft History, Career stats that indicate value, Rookie salary scale, Time Window
Output: A Jupyter notebook with two annotated visualizations and a written findings summary

Initial thoughts: only including first 4 years of the career could skew the data, the model should reward for longer careers anyway

5/30/26
Why VORP?
BPM — out immediately for this use case. It's a per-100-possessions rate stat. A guy who played 3 seasons at +2 BPM looks identical to a guy who played 10 seasons at +2 BPM. Longevity doesn't get rewarded, which matters a lot for evaluating draft picks.
WS (Win Shares) — cumulative like VORP, so longevity is rewarded. The knock is it's more team-context dependent than VORP.
VORP — cumulative, context-adjusted, and explicitly measured against a replacement-level player (basically "what you'd get off waivers"). That replacement baseline is exactly the right comparison for a draft pick — the question is whether spending a pick was worth it over just signing a cheap vet.
VORP is the right call. Your original instinct was good. Some analysts also use WS as a secondary check, which could actually strengthen your project — if your findings hold across both metrics it's more convincing.

6/2/26
Analytical Approach: From Descriptive to Predictive
The initial framing of this project was descriptive. The goal was to aggregate VORP by pick slot, overlay rookie scale cost, and identify where value and price diverge. However, a pure efficiency ratio (VORP / cap%) proved unstable at the extremes. Late first round picks with low cost denominators produced inflated efficiency figures regardless of actual output, making cross-slot comparisons unreliable.
The analysis was reframed around expected value. Rather than asking which pick is most efficient, the question becomes which picks are systematically mispriced relative to their historically expected output. This requires fitting a regression curve to the pick number vs. VORP relationship, establishing a baseline expectation for each slot, and identifying where actual returns consistently fall above or below that expectation. This approach is more analytically defensible and naturally extends to a predictive tool. Given a pick number, the model returns an expected VORP with uncertainty bounds.