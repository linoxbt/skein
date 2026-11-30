# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

799 of 799 cases have a run (good 0, bad 346, ambiguous 453). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 0.6% | n/a | 0.6% (95% CI 0.2%–2.1%) | 86.6% | 54.0% (95% CI 48.8%–59.2%) | 32.7% | 39.7% | $0.042 | 72.1% |
| single_best | 55.6% | n/a | 28.9% (95% CI 24.4%–33.9%) | 16.7% | 0.3% (95% CI 0.1%–1.6%) | 25.8% | 17.9% | $0.008 | 82.1% |
| weighted_avg | 39.9% | n/a | 25.7% (95% CI 21.4%–30.6%) | 93.2% | 27.7% (95% CI 23.3%–32.7%) | 47.2% | 0.0% | $0.042 | 72.1% |
| cheapest | 1.1% | n/a | 1.4% (95% CI 0.6%–3.3%) | 86.6% | 54.0% (95% CI 48.8%–59.2%) | 32.2% | 39.7% | $0.041 | 74.0% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 4981 ms, p95 8073 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
