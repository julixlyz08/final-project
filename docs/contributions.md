# Individual contribution statements

One paragraph per person. Claim what `git log --author="<you>"` shows.

## <Name>, <GitHub username>
What I built (files and tools by name):
What I decided (a charter or policy line I argued for, and why):
What I learned:
What I would do differently:

## Julie Loyez, julixlyz08

What I built (files and tools by name): I was the governance and CI owner. I switched the template to the campus consortium (`config.py`, `governance/federation_policy.json`) and replaced the hospital gold set with campus questions after CI failed at 0.38. I grew the gold set to 23 questions with 7 adversarial ones (`evaluation/gold_set.json`) and added `policy_override` support to `evaluation/run_eval.py`, so we could test a budget overrun and a model-floor breach. I ran the seeded regression (removing `rank_drivers` turned CI red at 0.74, and the revert turned it green again). In `coordinator.py` I added the campus routing and wrote the system prompt for the OpenAI planner. I kept the agent policy up to date through v1.2, recorded the three scripted demo traces, ran the leakage test on its own branch, did the clean evidence run for the audit log, and rewrote the README.

What I decided: I argued for forbidding `notify_instructor` in policy v1.2. The data card prohibits labeling students to instructors, and an "approval required" rule would still have allowed it whenever someone clicked yes. I also set the CI threshold at 0.85. That allows three failures out of 23, because some answers can shift without anything being broken, but it still catches the 0.74 regression.

What I learned: The policy file did more work than the prompt. The OpenAI planner asked for too many records and switched departments until I fixed the prompt, but the policy refused those calls every time, even before the fix.

What I would do differently: I would clear the audit log from the start and run the evidence tasks in a set order. Our first log mixed weeks of testing and could not be used for the report.

## Md Abdus Salam, salam-msbana

What I built (files and tools by name): I owned the diagnostic lens. I added two diagnostic tools, `segment_driver` and `driver_signs_all_members` (`specialists/diagnostic.py`). `driver_signs_all_members` is the tool that showed working hours going with less failure only at Real Estate (negative 0.117 against positive 0.080 to 0.096 elsewhere), which became our cross-lens demo question. I wrote the risk register (`docs/risk_register.md`, 14 rows, 6 specific to agents, each mitigation pointing to a file and a line) and the deployment and monitoring plan (`docs/deployment_monitoring_plan.md`, who reads the log, 9 signals with thresholds and owners, and the rollback steps). I updated both after policy v1.2 forbade `notify_instructor`, and added the leakage row for `met_advisor_this_term`. In the report I wrote Section 2 and the risks and monitoring part of Section 7.

What I decided: I set the rubber-stamp signal at 50 approvals in a row with no rejection, because a gate that is never used to say no is not a control.

What I learned: When I switched my Codespace to the campus consortium, the charter pre-check stopped the run because the charter still listed the hospital members. That showed me what a governance check is for: it catches a mistake before any training happens, not after.

What I would do differently: I would separate test runs from real runs in the audit log from the start, so the refusal rate signal can be read without explaining it.
