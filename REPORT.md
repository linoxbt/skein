# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

759 of 759 cases have a run (good 0, bad 337, ambiguous 422). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 0.5% | n/a | 0.6% (95% CI 0.2%–2.1%) | 86.3% | 54.3% (95% CI 49.0%–59.5%) | 30.3% | 41.2% | $0.042 | 70.9% |
| single_best | 54.2% | n/a | 28.8% (95% CI 24.2%–33.8%) | 16.7% | 0.3% (95% CI 0.1%–1.7%) | 26.6% | 18.4% | $0.008 | 81.6% |
| weighted_avg | 41.8% | n/a | 26.1% (95% CI 21.7%–31.1%) | 93.0% | 27.6% (95% CI 23.1%–32.6%) | 45.1% | 0.0% | $0.042 | 70.9% |
| cheapest | 1.1% | n/a | 1.5% (95% CI 0.6%–3.4%) | 86.3% | 54.3% (95% CI 49.0%–59.5%) | 29.8% | 41.2% | $0.040 | 72.9% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 4969 ms, p95 8086 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
