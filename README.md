# Cookie Cats A/B Test Analysis

## Project overview

This project analyzes an A/B test in *Cookie Cats*. The first progress gate was placed at level 30 (`gate_30`, control) or level 40 (`gate_40`, treatment). The analysis compares 1-day retention, 7-day retention, and game rounds during the first 14 days after installation.

## Project files

- `analytics.ipynb` — data checks, experiment analysis, visualizations, and conclusions.
- `data/cookie_cats.csv` — source data with 90,189 player records.

## Data checks and analysis approach

The source data have no nulls or duplicate user IDs. The notebook flags 87 records where `retention_1` is true despite zero recorded rounds, and 29 analogous `retention_7` records. These are surfaced for review; they are not automatically removed because the data alone do not establish that the combinations are impossible.

The primary analysis follows the intention-to-treat principle and includes all assigned players, including those with zero recorded rounds. A separate descriptive slice of players with at least one recorded round is included as a sensitivity view. This is a post-assignment subgroup and does not prove that players reached the changed gate.

The notebook also checks the assigned group split before filtering any outcome. It reports a separate sensitivity analysis excluding the single extreme game-round value (49,854); the player remains in the primary analysis.

## Findings

The expected assignment ratio is 50/50. The raw split is 44,700 users in `gate_30` (49.56%) and 45,489 in `gate_40` (50.44%). The SRM goodness-of-fit test gives χ² = 6.9024, p = 0.00861. Check the assignment process and expected allocation before treating the product comparison as conclusive.

| Metric | `gate_30` | `gate_40` | Difference (`gate_40 - gate_30`) | 95% CI | p-value |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1-day retention | 44.82% | 44.23% | −0.59 pp | [−1.24, 0.06] pp | 0.07441 |
| 7-day retention | 19.02% | 18.20% | −0.82 pp | [−1.33, −0.31] pp | 0.00155 |
| Game rounds, median | 17 | 16 | — | — | 0.05021 (Mann–Whitney) |

Among players with at least one recorded round, the 7-day retention difference is −0.81 pp (p = 0.00259). This descriptive sensitivity result is close to the primary estimate. Excluding the single extreme value gives p = 0.05089 for the Mann–Whitney test, so the rounds result remains near the 5% threshold under either treatment of that observation.

## Conclusion and limitations

In this dataset, `gate_40` has lower observed 7-day retention, while the analysis does not find clear evidence of a difference in 1-day retention or total game rounds. The direction favors `gate_30`, but the significant SRM signal means the assignment process should be investigated before a rollout decision. The analysis does not establish why retention differs. Revenue and direct gate-exposure metrics are not available in this dataset.
