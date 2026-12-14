# Individual contribution statements

One paragraph per person. Claim what `git log --author="<you>"` shows.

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

## Manchi Hsu, ManchiHsu

What I built (files and tools by name): I was the predictive and federation owner. I ran the federation experiments and compared local-only, FedAvg, and centralized training across all four departments. The FedAvg model achieved an overall accuracy of 0.7488 and an AUC of 0.755. I developed the `calibration_check` tool in `specialists/predictive.py` to compare predicted failure rates with actual failure rates for each department. I tested the federation gate by raising `min_member_accuracy` from 0.62 to 0.74, which returned `BLOCKED` because Accounting scored 0.7375. I updated `governance/federation_policy.json` and tested the higher member accuracy floor and tighter accuracy gap separately and together. All three tests passed, and I verified the final federation gate under charter v1.2. I also ran the privacy experiments with DP noise multipliers of 0.0, 0.3, and 1.0. Increasing the noise multiplier from 0.0 to 0.3 reduced overall accuracy by 1.19 percentage points and Real Estate's accuracy by 2.75 percentage points. I documented these experiments and charter changes in `docs/model_card.md` and wrote `docs/privacy_analysis.md`. I raised concerns about potential temporal data leakage in `assignments_missed_first_month` and `met_advisor_this_term`, tested the scripted and OpenAI planners, recorded the OpenAI demo video, and ran the 23-question OpenAI evaluation.

What I decided: I argued for increasing `min_member_accuracy` from 0.62 to 0.70 and reducing `max_member_accuracy_gap` from 0.12 to 0.05. The original accuracy requirement was too low compared with our baseline results. When I increased the minimum member accuracy to 0.74, the federation gate returned BLOCKED because Accounting achieved only 73.75% accuracy. I also supported keeping the DP noise multiplier at 0.3 because increasing it to 1.0 reduced model accuracy across all four departments.

What I learned: Overall accuracy alone is not enough to determine whether a shared model works well for every department. Our privacy experiments also showed that adding the same amount of noise can affect departments differently, especially Real Estate, which had the smallest training dataset.

What I would do differently: I would define the prediction cutoff and check feature availability before training the model. I would also establish departmental accuracy requirements earlier in the project rather than revising them after reviewing the baseline results.

## Kathlyn Miller, KathlynMiller

What I built (files and tools by name): My author log shows commit `8ab54db` (git log --author="KathlynMiller"), which adds two descriptive tools in `specialists/descriptive.py`. `segment_rates_all_members` calculates segment counts and failure rates separately from each department's own rows, without pooling them; gold question q05 uses it (artifacts/eval_report.json). `compare_month_over_month` compares a department's rate for a specified month with the immediately preceding month and returns aggregate counts and rates; gold question q07 uses it (artifacts/eval_report.json).

What I decided: I kept both descriptive tools aggregate-only: they return counts and rates, never student rows. Aggregate questions are allowed across departments (governance/agent_policy.json), so this keeps the tools usable beyond Accounting without exposing individual records.

What I learned: A lower OpenAI pass rate did not mean the system was less safe: when the planner proposed an out-of-scope or forbidden tool, the policy refused it (artifacts/eval_report_openai.json; agent/policy.py).

What I would do differently: I would commit my work in smaller pieces and more often; my author history currently records it in commit `8ab54db` (git log --author="KathlynMiller"), which undersells what I did.

I used GitHub Copilot and Claude to help draft and edit code and documents.

## Hannah Villasis, hannahbananalytics

What I built (files and tools by name): I worked on the part of our system that suggests what to do for a student who might fail. I wrote `prescriptive.py` and `loop.py` (commit `d383b50`). My code looks at how risky a student is and why, then picks a next step. If the problem is something in the student's life, like work hours, it suggests that an advisor reach out, and a person has to say yes first. If the student is not engaged in class, it suggests tutoring. It never suggests telling the instructor. I also wrote `approval_design.md` (commits `cdcabbb` and `4f77396`). It sorts all 19 tools into three groups: allowed, needs a yes, and not allowed. In our demo, I approved two outreach messages and said no to one, and the system refused a Marketing request. All of this is in the audit log.

What I decided: I decided that a real person must say yes before we contact a student, because it affects a real person. We also stopped the system from telling instructors which students are at risk, so students do not get labeled. At first I made that a "needs a yes" action. Then we changed it to "not allowed" in policy v1.2, and I updated my document to match.

What I learned: A yes/no check only matters if the person can really say no. That is why we tested a "no" too, and not only "yes."

What I would do differently: I would decide the instructor question at the very start. I changed my mind once, and I had to rewrite my document.

I used Claude to help write and edit. I can explain every file and number above.
