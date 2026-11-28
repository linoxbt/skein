# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

719 of 719 cases have a run (good 0, bad 317, ambiguous 402). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 0.6% | n/a | 0.6% (95% CI 0.2%–2.3%) | 85.3% | 53.0% (95% CI 47.5%–58.4%) | 28.9% | 43.1% | $0.041 | 69.6% |
| single_best | 53.7% | n/a | 29.0% (95% CI 24.3%–34.2%) | 16.7% | 0.3% (95% CI 0.1%–1.8%) | 26.0% | 19.5% | $0.008 | 80.5% |
| weighted_avg | 42.6% | n/a | 27.8% (95% CI 23.1%–32.9%) | 92.0% | 25.2% (95% CI 20.8%–30.3%) | 45.3% | 0.0% | $0.041 | 69.6% |
| cheapest | 1.1% | n/a | 1.6% (95% CI 0.7%–3.6%) | 85.3% | 53.0% (95% CI 47.5%–58.4%) | 28.4% | 43.1% | $0.040 | 71.7% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 4944 ms, p95 8093 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
