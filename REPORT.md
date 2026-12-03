# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

919 of 919 cases have a run (good 0, bad 422, ambiguous 497). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 1.3% | n/a | 2.1% (95% CI 1.1%–4.0%) | 81.1% | 54.0% (95% CI 49.3%–58.7%) | 32.3% | 35.8% | $0.043 | 74.8% |
| single_best | 54.1% | n/a | 31.8% (95% CI 27.5%–36.3%) | 16.7% | 0.2% (95% CI 0.0%–1.3%) | 29.5% | 15.8% | $0.009 | 84.2% |
| weighted_avg | 35.7% | n/a | 23.0% (95% CI 19.2%–27.2%) | 77.5% | 25.4% (95% CI 21.4%–29.7%) | 49.3% | 0.0% | $0.043 | 74.8% |
| cheapest | 1.7% | n/a | 2.8% (95% CI 1.6%–4.9%) | 81.1% | 54.0% (95% CI 49.3%–58.7%) | 31.9% | 35.8% | $0.042 | 76.4% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 5024 ms, p95 8158 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
