# 04 - what the threshold does (sensitivity analysis; model and threshold unchanged)

| model @ threshold | t | val sens | val spec | test sens | test spec | test precision | val AUC | test AUC |
|---|---|---|---|---|---|---|---|---|
| A frozen @ 0.500 | 0.500 | 522/535 | 187/197 | 384/390 | 135/234 | 79.5% | 0.994 | 0.954 |
| A frozen @ val t | 0.700 | 509/535 | 190/197 | 379/390 | 156/234 | 82.9% | 0.994 | 0.954 |
| B finetuned @ 0.500 | 0.500 | 534/535 | 189/197 | 390/390 | 94/234 | 73.6% | 0.999 | 0.943 |
| B finetuned @ val t | 0.996 | 509/535 | 196/197 | 380/390 | 172/234 | 86.0% | 0.999 | 0.943 |

Paired bootstrap of test AUC(A) - AUC(B), 2 000 resamples: mean +0.011, 95 % CI -0.006 to +0.028.

How much information sets B's threshold: 26/535 val pneumonias fall below t = 0.996 and 1/197 val normals sit at or above it. The 26th/27th lowest val pneumonia scores are 0.9952 / 0.9960 - a single image sets the threshold. Saturated at p > 0.999: val 66.9%, test 67.0%; at p < 0.001: val 21.0%, test 5.6%.

Validation bootstrap of the threshold (2 000 resamples): 95 % range 0.9922-0.9981, median 0.9962. Applied to test, that range gives sens 380-382/390 and spec 161-180/234.

Conclusion: B is better only at its threshold; as a ranker the frozen model is at least as good. The choice stays B @ 0.996 because it was made on validation before looking at test - changing it now would be choosing on test.