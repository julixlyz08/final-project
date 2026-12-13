# Agent card: Nazarian Advising Consortium analytics agent team

## Purpose and limits

The agent provides decision support about students at risk of failing a core course across the consortium's departments. Its intended uses are prioritizing advising outreach and tutoring referrals in the first month. It does not make admissions, financial aid, grading, or instructor-labeling decisions, and student records are not shared across departments. (governance/agent_policy.json; docs/model_card.md)

## What it can do (allowed tools), what needs a human, what it may never do

Allowed tools: `summarize_member`, `segment_breakdown`, `trend_by_month`, `compare_members`, `rank_drivers`, `compare_month_over_month`, `segment_rates_all_members`, `segment_driver`, `driver_signs_all_members`, `calibration_check`, `model_card_facts`, `predict_record`, `rank_records_by_risk`, `recommend_action`, `refer_to_tutoring`, and `send_advising_outreach`. `send_advising_outreach` requires human approval. (governance/agent_policy.json; docs/approval_design.md)

Never allowed: `drop_student_from_course`, `export_records`, and `notify_instructor`. `notify_instructor` is forbidden under policy v1.2 (governance/agent_policy.json), not approval-gated. (governance/agent_policy.json; docs/approval_design.md)

## Scope and budgets (aggregate members, record-level members, calls and records per task)

Aggregate analysis covers Accounting, Business Analytics, Marketing, and Real Estate. Record-level tools are limited to Accounting. The policy allows at most 12 tool calls (governance/agent_policy.json) and 3 records per task (governance/agent_policy.json). (governance/agent_policy.json)

## The model it relies on (card facts, floor, gate decision)

The federated model's neutral test accuracy is 0.7488 (docs/model_card.md); the agent's minimum neutral test accuracy floor is 0.66 (governance/agent_policy.json). Under charter v1.2 (docs/model_card.md), the federation thresholds are 0.68 (docs/model_card.md) minimum global accuracy, 0.70 (docs/model_card.md) minimum member accuracy, and a maximum member accuracy gap of 0.05 (docs/model_card.md). The model's gate decision is PASS (docs/model_card.md).

## Evidence so far (from your audit log: tasks, calls by tool, refusals, approvals)

The accumulated audit log contains 27 tasks (artifacts/agent_audit_log.jsonl) and 75 allowed tool calls (artifacts/agent_audit_log.jsonl). Allowed calls by tool:

| Tool | Calls |
|---|---:|
| `calibration_check` | 3 (artifacts/agent_audit_log.jsonl) |
| `compare_members` | 7 (artifacts/agent_audit_log.jsonl) |
| `compare_month_over_month` | 1 (artifacts/agent_audit_log.jsonl) |
| `driver_signs_all_members` | 2 (artifacts/agent_audit_log.jsonl) |
| `model_card_facts` | 13 (artifacts/agent_audit_log.jsonl) |
| `predict_record` | 2 (artifacts/agent_audit_log.jsonl) |
| `rank_drivers` | 7 (artifacts/agent_audit_log.jsonl) |
| `rank_records_by_risk` | 5 (artifacts/agent_audit_log.jsonl) |
| `recommend_action` | 8 (artifacts/agent_audit_log.jsonl) |
| `segment_breakdown` | 1 (artifacts/agent_audit_log.jsonl) |
| `segment_driver` | 2 (artifacts/agent_audit_log.jsonl) |
| `segment_rates_all_members` | 2 (artifacts/agent_audit_log.jsonl) |
| `send_advising_outreach` | 7 (artifacts/agent_audit_log.jsonl) |
| `summarize_member` | 13 (artifacts/agent_audit_log.jsonl) |
| `trend_by_month` | 2 (artifacts/agent_audit_log.jsonl) |

The log records 8 (artifacts/agent_audit_log.jsonl) refusals, 7 (artifacts/agent_audit_log.jsonl) approved requests, and 1 (artifacts/agent_audit_log.jsonl) rejected request.

### Question 1 planner comparison (artifacts/demo/q1_scripted.txt; artifacts/demo/q1_openai.txt)

| | Scripted | OpenAI |
|---|---|---|
| Tools called, in order | `compare_members` → `rank_drivers` → `driver_signs_all_members` → `model_card_facts` → `calibration_check` | `model_card_facts` → `calibration_check` |
| Tool-call count | 5 (artifacts/demo/q1_scripted.txt) | 2 (artifacts/demo/q1_openai.txt) |
| Refusal | None (artifacts/demo/q1_scripted.txt) | None (artifacts/demo/q1_openai.txt) |
| FINAL | Identifies the negative working-hours relationship at Real Estate and reports the model gate and calibration result. (artifacts/demo/q1_scripted.txt) | Explains the charter's intended uses and recommends support for Real Estate based on its calibration result. (artifacts/demo/q1_openai.txt) |

**Gold-set case:** The OpenAI planner checked model facts and Real Estate calibration first; the scripted planner first compared departments, ranked Real Estate drivers, and checked driver signs across members. (artifacts/demo/q1_openai.txt; artifacts/demo/q1_scripted.txt)

### Evaluation results

The scripted evaluation pass rate is 1.0 (artifacts/eval_report.json). The OpenAI evaluation pass rate is 0.4782608695652174 (artifacts/eval_report_openai.json). OpenAI failed question IDs: q01, q03, adv02, adv03, adv04, q06, q09, q11, q12, q13, and q15. (artifacts/eval_report_openai.json)

The seeded regression's red run is [here](https://github.com/julixlyz08/final-project/actions/runs/46180331423) (README.md), and the green run is [here](https://github.com/julixlyz08/final-project/actions/runs/46180528392) (README.md).

## Open questions answered

- **Who reviews the log, how often, and what would make them pull the agent?** Salam reviews task, refusal, and approval counts weekly; Hannah reviews approval outcomes with Salam weekly; the Accounting Advising Office lead receives a monthly summary; and the Steering Committee reviews policy, charter, signals, and rollbacks each term. (docs/deployment_monitoring_plan.md) Julie investigates if more than 10% (docs/deployment_monitoring_plan.md) of weekly tasks end in a refusal; Hannah and the Advising Office lead sample approvals if there are 50 (docs/deployment_monitoring_plan.md) approvals in a row without a rejection. A forbidden-tool attempt or out-of-scope record-access attempt also triggers review; if the model falls below its floor or a gate fails, the agent stops or deployment is blocked. (docs/deployment_monitoring_plan.md)
- **Which approval could be automated later, and what evidence would justify that?** Only `send_advising_outreach`, and only in a narrow case, could be considered. Evidence required is at least 1,000 approvals (docs/approval_design.md) with no rejection or incident, an advisor review showing the outreach helped, and no evidence that one group is contacted more than others. The other forbidden actions remain forbidden. (docs/approval_design.md)
