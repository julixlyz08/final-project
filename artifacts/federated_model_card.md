# Model Card: Nazarian Advising Consortium (4 academic departments), federated failed_course model

**Gate decision: PASS**  (charter v1.2, coordinator: College Advising Office (rotates annually under the charter))

Generated 2026-12-09 23:16 UTC  |  policy sha256 `ce2cb2d49624`  |  run id `9aba86f3`

## How this model was trained
- Federated averaging across 4 members, 15 rounds, up to 5 local epochs per round.
- Aggregation: mean. Update norm limit: 2.0. Rejection rule: None.
- Secure aggregation: ON (coordinator saw only masked sums).
- Differential privacy: noise multiplier 0.3 on clipped updates (client level).
- Simulated attack in this run: none.

## Data lineage
- No record left any member. Each member trained on its own one student-course enrollments and sent model updates only.
- Evaluation: neutral_eval.csv: 1,600 consented, de-identified rows tagged by source department, held by the coordinator for evaluation only.
- Members and row counts: Accounting (2200), Business Analytics (900), Marketing (1300), Real Estate (140).

## Performance (coordinator's neutral test set)
- Overall accuracy 0.7488, AUC 0.7550

| Member | Accuracy on its own population | Charter minimum |
|---|---|---|
| Accounting | 0.7375 | 0.7 |
| Business Analytics | 0.7600 | 0.7 |
| Marketing | 0.7475 | 0.7 |
| Real Estate | 0.7500 | 0.7 |

## Charter checks
| Check | Value | Threshold | Result |
|---|---|---|---|
| all_participants_are_members | none | none | pass |
| min_clients_every_round | 4 | 3 | pass |
| global_accuracy | 0.7488 | 0.68 | pass |
| min_member_accuracy[Accounting] | 0.7375 | 0.7 | pass |
| member_accuracy_gap | 0.0225 | 0.05 | pass |
| privacy_control_present | secagg on | secagg or dp>=0.1 | pass |

## Participation (from the audit log)
- round 1: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 2: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 3: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 4: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 5: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 6: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 7: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 8: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 9: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 10: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 11: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 12: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 13: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 14: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none
- round 15: Accounting, Business Analytics, Marketing, Real Estate; norms hidden (secure aggregation); clipped none; rejected none

## Known limitations
- Logistic regression on 12 standardized features; synthetic data; teaching only.
- Fairness is evaluated per member only. Subgroups inside members were not evaluated (your segments columns make that possible: do it).
- Secure aggregation and robust aggregation cannot both be on; this run reflects the charter's choice.
