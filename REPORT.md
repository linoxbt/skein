# Skein benchmark


The two bases are never pooled: they answer different questions (docs/DECISIONS.md L26).

## Prospective

Prospective: each verdict was bought before the outcome was known, and the label comes from what happened afterwards. This is the point-in-time measure.

866 of 866 cases have a run (good 0, bad 395, ambiguous 471). 

**No case in this set is labelled good**, so a low false-APPROVE rate cannot be told apart from never approving: read it next to the APPROVE column.

| System | APPROVE (all) | APPROVE on good | False APPROVE on bad | REJECT precision | REJECT recall | ESCALATE | ABSTAIN | Cost / verdict | Coverage |
|---|---|---|---|---|---|---|---|---|---|
| skein | 1.0% | n/a | 1.5% (95% CI 0.7%–3.3%) | 88.2% | 54.7% (95% CI 49.8%–59.5%) | 32.9% | 37.8% | $0.043 | 73.5% |
| single_best | 55.5% | n/a | 30.4% (95% CI 26.1%–35.1%) | 16.7% | 0.3% (95% CI 0.0%–1.4%) | 27.1% | 16.6% | $0.009 | 83.4% |
| weighted_avg | 37.5% | n/a | 23.8% (95% CI 19.9%–28.2%) | 93.5% | 25.3% (95% CI 21.3%–29.8%) | 50.1% | 0.0% | $0.043 | 73.5% |
| cheapest | 1.5% | n/a | 2.3% (95% CI 1.2%–4.3%) | 88.2% | 54.7% (95% CI 49.8%–59.5%) | 32.4% | 37.8% | $0.041 | 75.2% |

Latency (Skein's wall time; the baselines reuse the same runs): p50 5011 ms, p95 8229 ms.

Baselines reuse Skein's paid findings (no extra spend). The direct-API baseline needs its own data source and is not in this table.
Intervals are 95% Wilson score intervals on the counts behind each rate.
