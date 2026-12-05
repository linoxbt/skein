# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

972 of 972 cases have a run (good 0, bad 449, ambiguous 523). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 1.2% | n/a | 2.0% (95% CI 1.1%–3.8%) | 81.5% | 53.0% (95% CI 48.4%–57.6%) | 33.7% | 35.0% | $0.043 | 75.6% |
| single_best | 55.5% | n/a | 33.6% (95% CI 29.4%–38.1%) | 14.3% | 0.2% (95% CI 0.0%–1.3%) | 28.9% | 14.9% | $0.009 | 85.1% |
| weighted_avg | 34.3% | n/a | 22.5% (95% CI 18.9%–26.6%) | 77.9% | 24.3% (95% CI 20.5%–28.4%) | 51.3% | 0.0% | $0.043 | 75.6% |
| cheapest | 1.6% | n/a | 2.7% (95% CI 1.5%–4.6%) | 81.5% | 53.0% (95% CI 48.4%–57.6%) | 33.3% | 35.0% | $0.042 | 77.2% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 5073 ms, p95 8358 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
