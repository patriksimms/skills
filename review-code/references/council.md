# Council review

By default, GPT-6.3 Astra and Gemini 4 Neon independently review the same change. Use the caller's chosen panel if specified.

`council` asks for unanimous approval. `council 9` asks every reviewer to reach at least 9/10. Accept targets from 1 to 10. Ask for a numerical score in both modes.

## Run a round

In T3 Code, check `orchestrator_capabilities` and launch each reviewer with `delegate_task`, role `review`, and explicit `target.providerInstanceId` and `target.model` from the catalog. Check the actual provider and model against the requested panel before counting a score. If the panel cannot run, report the gap and ask before substituting anyone.

Start fresh reviewers in parallel. Give each the Standards and Spec briefs and the evidence and risk rules from the parent skill, plus the same pinned scope, intent, standards, spec, relevant visual evidence, and check results. Include the actual WIP changes if the reviewer cannot see them in its checkout. Keep other reviewers' conclusions private during the round.

Ask each reviewer to:

- Review both Standards and Spec independently. Do not edit, post, or start more reviewers.
- Return a score out of 10, an explicit approval or request for changes, and concrete reasons for deductions. Apply the review skill's evidence threshold and severity rules.
- Flag redundant tests. Request additional coverage only for a realistic regression that existing checks miss.

## Reach consensus

Wait for the whole panel. Verify findings against the reviewed code, merge duplicates, and keep any substantiated blocker even if only one reviewer caught it.

Consensus requires a score from every panel member on the same revision, no verified blockers, and either unanimous approval for plain `council` or every score meeting the requested target for `council N`. Never average scores or carry an earlier score forward.

If consensus is missing, give reviewers concrete counterevidence for disputed findings. When fixes are authorized, have the owner address confirmed issues in one batch and rerun relevant checks. If the caller's review budget allows another round, start fresh reviewers with the same panel, updated scope, prior findings, and evidence. Reassess the changed behavior and open points, then score the result again.

Stop at consensus, the caller's review limit, or when no new evidence or authorized fix can change the outcome. Never expand scope for points. If further changes are needed in a read-only review, return the disagreements to the caller.

## Report

In Verification, show a table with one row per model and one column per round. Identify each reviewed revision or WIP snapshot. Record actual scores as `8/10` or `no score` when missing. State the target, whether consensus was reached, and any unresolved objections. Keep the final blocker verdict separate from consensus.
