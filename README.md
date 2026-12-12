# Experiment Lab

Would I ship a search change that lifted click-through rate by 6.5%? In the [search experiment](reports/case_4_search_ctr.md), I’d hold it. Bounce rate climbed from 11.09% to 12.59%, and the largest gain in click-through rate was among frequent searchers.

I built this Python toolkit to work through decisions like that. The search data is synthetic. I used the public Hillstrom email experiment for two other cases so I could compare conversion and spend for the same 64,000 customers.

## Four experiments

| Analysis | Data | What I’d take away |
| --- | --- | --- |
| [Email conversion](reports/case_1_hillstrom_conversion.md) | Hillstrom | Pooling both email groups, conversion rose from 0.57% to 1.07%. That works out to about five extra conversions per 1,000 customers. |
| [Spend per customer](reports/case_2_hillstrom_spend.md) | Hillstrom | After adjusting for prior spend with CUPED, estimated lift was \$0.59 per customer. The bootstrap interval ran from \$0.36 to \$0.81. |
| [Repeated checks](reports/case_3_sequential_peeking.md) | Synthetic | At the fifth of eight looks, the p-value reached 0.049. It missed both sequential thresholds, so I’d keep running the experiment. |
| [Search click-through rate](reports/case_4_search_ctr.md) | Synthetic | I’d investigate what happens after a click before rolling this out. The smaller effect among light searchers is a lead for follow-up. |

[Decision memo](reports/decision_memo.md) · [Methods](reports/methods_appendix.md) · [Notebook](notebooks/experiment_walkthrough.ipynb) · [Figures](reports/figures/)

## Rebuild the reports

Run these commands from the repository root with Python 3.11+ and Make in a Unix-like shell.

```bash
make setup
make test
make demo
```

`make setup` creates `.venv`. The demo downloads and prepares [Hillstrom](scripts/download_data.py) in `data/raw/` on the first run, generates the two [synthetic cases](scripts/generate_synthetic_data.py) in `data/synthetic/`, and rewrites the reports and figures in `reports/`.

## Analyze another experiment

The case definitions in [scripts/run_demo.py](scripts/run_demo.py) show how to pass a new dataset to [the analysis code](src/exp/report.py). Use one row per user with `user_id`, `variant` (`control` or `treatment`), and `timestamp`. Supply an outcome column for binary or continuous metrics, or both counts for a ratio such as `clicks` over `impressions`. Add a pre-period metric, segment, or guardrail columns when available.

I check [assignment and missing data](src/exp/sanity.py) before reading the [effect estimates](src/exp/metrics.py). The [power calculations](src/exp/power.py) cover sample size and minimum detectable effects. The [decision helpers](src/exp/sequential.py) compare Bonferroni and O’Brien–Fleming thresholds and estimate Bayesian probabilities and expected loss for binary outcomes.
