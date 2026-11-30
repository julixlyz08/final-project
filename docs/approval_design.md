# Approval design

System: Nazarian Advising Consortium (campus). Based on `governance/agent_policy.json` v1.1 and the 19 tools registered in `specialists/`.

Rule: reading and analyzing run freely, acting asks a human, and some actions are never allowed. Record-level tools work only for the home department, Accounting.

| Tool | Verb | Kind (read / analyze / model / write / act / never) | Human approval? | Why |
|---|---|---|---|---|
| summarize_member | summarize one department | read | No | Counts and rates only. |
| segment_breakdown | rates by course level or modality | read | No | Aggregates only, no student rows. |
| trend_by_month | failure rate per month | read | No | Aggregates only. |
| model_card_facts | read the model card and gate result | read | No | Facts about the model, not about a student. |
| segment_rates_all_members | segment rates in every department | analyze | No | Aggregates only. |
| compare_month_over_month | change from the previous month | analyze | No | Aggregates only. |
| compare_members | compare two departments | analyze | No | Compares aggregates, never student rows. |
| rank_drivers | rank features by effect | analyze | No | Statistics about a department. |
| segment_driver | which segment carries extra failures | analyze | No | Aggregates only. |
| driver_signs_all_members | where a driver flips sign | analyze | No | Aggregates only. Shows the Real Estate flip. |
| calibration_check | predicted versus actual rate per department | analyze | No | Aggregates on the neutral evaluation set. |
| recommend_action | suggest the next step for one student | analyze | No, Accounting only | Advice only. Uses risk band plus top driver. |
| predict_record | score one student | model | No, Accounting only | Touches one record, so scope applies. |
| rank_records_by_risk | top students by risk | model | No, Accounting only | Scope applies. At most 3 records per task. |
| refer_to_tutoring | refer a student to tutoring | write | No, logged, Accounting only | Low stakes and every call is logged. |
| send_advising_outreach | contact a student | act | Yes, Accounting only | A student receives a message, so a human decides. |
| notify_instructor | tell an instructor about a student | act | Yes, Accounting only, never recommended | Risk of labeling a student to an instructor. See below. |
| drop_student_from_course | drop a student | never | Not possible | Irreversible and changes a student's record. |
| export_records | send rows outside | never | Not possible | Records must stay inside each department. |

### notify_instructor
It stays gated in policy v1.1. The message may only say that the student was offered support: no risk score and no "at risk" label, because the policy prohibits labeling students to instructors. The code does not yet enforce this wording (the note is free text), so the approver must read the note and reject anything else. recommend_action never recommends this tool. If a label ever appears in the audit log, we move it to forbidden.

## Who approves, and what they see
Approver: the advisor assigned to the student in the Accounting Department Advising Office. In the class demo, a teammate who is not driving.

The prompt appears in the terminal before the action runs. From a real run on main (Nov 30):

```
HUMAN  approval needed for send_advising_outreach({"member": "Accounting", "record_id": "ACC-00311", "note": "risk 0.943 (HIGH)"})
DECISION MATERIAL for the approver
  department Accounting, enrollment ACC-00311
  risk 0.943 (HIGH); top drivers: prior_gpa=1.98, lms_logins_first_3_weeks=0, assignments_missed_first_month=3
  why this action: HIGH risk and the top driver (prior_gpa) is a situation an advisor can help with
approve? [y/n]
```

Every decision is written to `artifacts/agent_audit_log.jsonl` as an `approval` event with outcome `approved` or `rejected`, the tool, the arguments and the mode. A rejection means the action does not run and the task stops. We never use `--approve auto` for real decisions.

## Automating a gate later
Only `send_advising_outreach` could become automatic, and only for one narrow case. Evidence needed from the audit log and follow-up: at least a thousand approvals with no rejection and no incident, an advisor's review showing the outreach helped, and no sign that one group of students is contacted more than others. `notify_instructor` is never automated. `drop_student_from_course` and `export_records` stay forbidden.
