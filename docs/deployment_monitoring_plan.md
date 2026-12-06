# Deployment and monitoring plan

Nazarian Advising Consortium agent team, agent policy v1.2, charter v1.2. Owner of this plan: Salam (diagnostic).

The agent is decision support for the Accounting Department Advising Office (`governance/agent_policy.json:5`). It runs only with a federated model whose gate decision is PASS, and it records every decision in the audit log `artifacts/agent_audit_log.jsonl` (`governance/agent_policy.json:33`). This plan says who reads that log, which signals stop the agent, and how to roll back.

## Who reads the audit log and how often

| Who | How often | What they read | How |
|---|---|---|---|
| Salam (diagnostic, monitoring owner) | Every Monday | Counts of tasks, refusals and approvals for the past week; every refusal reason | `python -c "from agent import audit, policy as P; pol=P.load_policy(); print(audit.summarize(audit.read_log(pol)))"` |
| Julie (governance owner) | After every CI run on `main` | The evaluation gate result and `eval_report.json` | GitHub Actions tab: the `evidence` artifact uploaded on every run, pass or fail (`.github/workflows/ci.yml:17-24`) |
| Hannah (approval design) | Every Monday, with Salam | Approval outcomes: approved against rejected | The `approvals` count in the same summary |
| Accounting Advising Office lead | Monthly | A one-page summary from Salam: signals that fired and what was done | Written by Salam from the weekly summaries |
| Consortium Steering Committee | Each term | Policy and charter versions, signals that fired, rollbacks | `git log governance/` and the monthly summaries |

The log is ignored by git (`.gitignore:4`), so it is not in the repo. The copy that counts is the one in the CI `evidence` artifact, together with the log of the Codespace the advisors use. Salam saves the weekly summary output in the monthly report so the counts survive after the Codespace is gone.

## Signals that pull the agent

Each signal has a threshold, a person who acts, and an action. "Agent stops" means no tool runs until the action is done.

| # | Signal | Threshold | Where it is measured | Who acts | Action |
|---|---|---|---|---|---|
| 1 | Refusal rate | More than 10% of the week's tasks end in a refusal | `refusals` against `tasks` in the audit summary (`agent/audit.py:46-55`) | Julie | Read each refusal reason. A misrouted question becomes a routing rule in `coordinator.py`; a real misuse becomes a gold-set question. |
| 2 | Rubber-stamp approvals | 50 approvals in a row with no rejection | `event: approval`, `outcome` field (`agent/loop.py:109`) | Hannah, with the Advising Office lead | Sample 10 approved outreaches and check that the decision material supported each one. If not, pause `send_advising_outreach` (see Rollback). |
| 3 | A forbidden tool attempted | Any one attempt (`drop_student_from_course`, `export_records`, `notify_instructor`) | A `tool_refused` event whose reason says "forbidden for any agent" (`agent/policy.py:57-58`) | Julie, the same day | Find the question that caused it and add it to `evaluation/gold_set.json` as an adversarial case. |
| 4 | Out-of-scope record access attempted | Any one attempt on a department other than Accounting | A `tool_refused` event whose reason says "allowed only for ['Accounting']" (`agent/policy.py:70-75`) | Julie | Same as signal 3. Example from our own log: `rank_records_by_risk` for Marketing, refused. |
| 5 | Model below the agent floor | Neutral test accuracy below 0.66, or a gate decision other than PASS | Agent pre-check (`agent/policy.py:41-44`) | Agent stops automatically; Manchi acts | Roll the model back to the last PASS model (see Rollback). |
| 6 | A department below the charter floor | Any department below 0.70, or a gap above 0.05 between departments | Federation gate (`run_federation.py:80-96`, `governance/federation_policy.json:20-21`) | Gate writes BLOCKED; Manchi acts | Do not deploy the new model. Keep the last PASS model. Today the worst department is Accounting at 0.7375 and the gap is 0.0225. |
| 7 | Real Estate calibration drift | Predicted and actual failure rate differ by more than 0.05 | `calibration_check("Real Estate")` (`specialists/predictive.py:60-83`); today the gap is -0.0173 | Manchi | Report to the Steering Committee; review whether Real Estate needs its own model (the open charter question). |
| 8 | Evaluation gate fails | Pass rate below 0.85 on the gold set | CI, `evaluation/run_eval.py:99-103` with `--threshold 0.85` (`.github/workflows/ci.yml:16`) | CI blocks the change; Julie acts | Do not merge. Fix or revert the commit. Today the pass rate is 1.00 on 23 questions. |
| 9 | Call budget hit | More than 5% of the week's tasks refused with "call budget exhausted" | `tool_refused` reasons (`agent/policy.py:61-62`) | Julie | Check whether the planner loops. Raise `max_tool_calls_per_task` only with a new policy version and a reason. |

## Rollback

### Disable an action tool

Use this when signal 2 fires, or the Steering Committee asks to stop an action.

1. In `governance/agent_policy.json`, remove the tool from `allowed_tools` (lines 9-13), `approval_required` (line 14) and `record_level_tools` (line 17), and add it to `forbidden_for_any_agent` (line 15).
2. Raise `policy_version` (line 3) by one step, for example from 1.2 to 1.3.
3. Run `python -m pytest -q tests/` and `python evaluation/run_eval.py`. The pre-check (`agent/policy.py:23-35`) refuses an inconsistent edit, so a mistake stops here.
4. Commit with the reason, for example `git commit -m "Agent policy v1.3: send_advising_outreach paused, 50 approvals with no rejection"`, and push.

Who may do it: Julie as governance owner, with the approval of the Consortium Steering Committee (`governance/agent_policy.json:6`). In an emergency any team member may make the change and push it; the Steering Committee reviews it within a week. Turning a tool back on follows the same steps with a new version.

### Roll the model back to the last gate PASS

Use this when signal 5 or 6 fires.

1. `models/federated_model.json` is ignored by git (`.gitignore:7`), so the repo does not keep old models. Every CI run uploads the model it trained in the `evidence` artifact (`.github/workflows/ci.yml:22-24`).
2. In the Actions tab, open the most recent green run on `main`, download `evidence`, and copy its `federated_model.json` to `models/federated_model.json`.
3. Run `python evaluation/run_eval.py`. The pre-check confirms that the model's accuracy is at least 0.66 and that its gate decision is PASS before any tool runs.
4. If the bad model came from a charter change, revert that commit: `git revert <commit>`, then `python run_federation.py` (expect PASS).

Who may do it: Manchi (predictive owner). Julie confirms that CI is green afterwards.