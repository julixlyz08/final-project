# Privacy analysis

## What the federation protects
The Nazarian Advising Consortium uses federated learning to train a shared course failure prediction model across Accounting, Business Analytics, Marketing, and Real Estate without requiring departments to exchange individual student records during federated training.

The data loader in `fl/consortium.py` maintains separate training datasets for each department. During federated training, departments contribute model updates rather than raw student records. The current charter enables secure aggregation, clipping at 2.0, and a DP noise multiplier of 0.3 to reduce privacy risks associated with model updates.

The centralized model is used only as an experimental benchmark on the synthetic dataset and is not the proposed deployment approach.

## What it does not protect (Week 6)
Federated learning does not eliminate all privacy and security risks. Model updates may reveal sensitive information through gradient reconstruction attacks, particularly when training batches or participating datasets are small. Secure aggregation is intended to reduce the coordinator's visibility into individual member updates, but it does not prevent every form of information leakage.

A malicious member could also attempt to poison the shared model by submitting manipulated updates. Clipping limits the magnitude of updates but does not guarantee protection against model poisoning. Membership inference attacks against the final model remain another potential risk.

Although DP noise is enabled, our experiments do not establish a formal differential privacy guarantee because a privacy budget (epsilon and delta) has not been reported. The current implementation should therefore be treated as a demonstration of privacy controls rather than proof of production-level privacy protection.

## The control you implemented and its measured cost
We compared three DP noise multipliers while keeping secure aggregation enabled and the minimum member accuracy fixed at 0.62. The results are recorded in docs/model_card.md.
| Department | DP 0.0 | DP 0.3 | DP 1.0 | Accuracy Change (0.0 to 0.3) |
| --- | ---: | ---: | ---: | ---: |
| Accounting | 75.00% | 73.75% | 65.75% | -1.25 pp |
| Business Analytics | 75.75% | 76.00% | 68.25% | +0.25 pp |
| Marketing | 75.75% | 74.75% | 70.50% | -1.00 pp |
| Real Estate | 77.75% | 75.00% | 67.75% | -2.75 pp |
| Overall | 76.06% | 74.88% | 68.06% | -1.19 pp |

Increasing the DP noise multiplier from 0.0 to 0.3 reduced overall accuracy by 1.19 percentage points. Real Estate experienced the largest decline of 2.75 percentage points, while Business Analytics showed a slight improvement of 0.25 percentage points
At a noise multiplier of 1.0, overall accuracy declined to 68.06%, and all four departments performed worse than their local-only models. Although this configuration passed under the earlier charter with a 62% member accuracy floor, its reported results would not satisfy the current 70% member accuracy floor
The consortium currently uses a DP noise multiplier of 0.3 as a compromise between privacy protection and predictive performance. Under charter v1.2, run d8b3e7d1 achieved an overall accuracy of 74.88%, a minimum member accuracy of 73.75%, and a member accuracy gap of 2.25 percentage points. The federation gate passed all checks. 

## Residual risk and who accepts it
Residual risks include gradient reconstruction, membership inference, model poisoning, and potential exposure of sensitive information through individual predictions or audit logs. Real Estate requires particular attention because it has only 140 training records and experienced the largest accuracy decline when moderate DP noise was introduced.

We recommend that the consortium governance committee and participating department representatives review and formally accept these residual risks before any real-world deployment. The predictive specialist should monitor model performance and privacy-related trade-offs, while the governance lead should oversee compliance with the federation charter and access restrictions.

The current results are based on synthetic data. Before deployment with real student records, the consortium should verify the secure aggregation implementation, establish a formal privacy budget, review access controls, and assess privacy risks for each participating department.