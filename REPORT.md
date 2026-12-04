# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

959 of 959 cases have a run (good 0, bad 441, ambiguous 518). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 1.3% | n/a | 2.0% (95% CI 1.1%–3.8%) | 81.2% | 52.8% (95% CI 48.2%–57.4%) | 34.0% | 34.8% | $0.043 | 75.6% |
| single_best | 55.4% | n/a | 33.6% (95% CI 29.3%–38.1%) | 14.3% | 0.2% (95% CI 0.0%–1.3%) | 28.8% | 15.1% | $0.009 | 84.9% |
| weighted_avg | 34.5% | n/a | 22.7% (95% CI 19.0%–26.8%) | 77.5% | 24.3% (95% CI 20.5%–28.5%) | 51.1% | 0.0% | $0.043 | 75.6% |
| cheapest | 1.7% | n/a | 2.7% (95% CI 1.6%–4.7%) | 81.2% | 52.8% (95% CI 48.2%–57.4%) | 33.6% | 34.8% | $0.042 | 77.2% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 5057 ms, p95 8104 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
