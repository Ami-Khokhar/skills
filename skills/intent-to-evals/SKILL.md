---
name: intent-to-evals
description: Turn agreed user intent and examples into repeatable evals using executable code graders or LLM graders with explicit decision rules.
---

# Intent to evals

## Work with clarify-intent

If the conversation already contains a confirmed intent, use the latest accepted output, the user's reason for preferring it, and any cases they distinguished. Go straight to designing checks.

If the intended output is fuzzy, invoke [clarify-intent](../clarify-intent/SKILL.md). Follow its rounds with the user. Resume eval design when the user confirms the example and the purpose it serves. Turn confirmed distinctions into grading criteria. Treat incidental details of a mockup as implementation choices unless the user said they matter.

If designing or testing a grader exposes a new ambiguity, return to clarify-intent with the specific output whose verdict is unclear. For example, if a seller mockup uses “Viewed,” show a version using a checkmark when deciding whether the literal label matters. Use the user's feedback to revise the affected check and rerun it on the accepted example and a near miss.

## Design the checks

Give each check a realistic input, the evidence available to the grader, and a precise pass condition. Include a near miss that would change the verdict. Keep separate requirements independently gradable. Mark a failure as disqualifying only when the agreed intent warrants it.

Use a code grader for mechanically decidable properties. Deliver the executable assertion or function, its input format, and a failure message showing expected and observed values. For example, given opened seller IDs and rendered rows, compare each row's visited state to membership in the opened set. A case containing both opened and unopened sellers catches an implementation that marks every row visited.

Use an LLM grader when meaning or judgment matters. Deliver the actual grader prompt. Supply the task, relevant source facts, candidate output, and rubric. Define each verdict through observable evidence, allow equivalent wording, and ask for a verdict plus the evidence behind it. Define what to return when required evidence is missing. For a relative preference, compare candidates blind and allow a tie.

For example, a decision-request grader could say: “The project brief says release approval is pending. Inspect the opening sentence. Pass if it asks the recipient to decide whether the release may proceed. Fail if it only reports pending approval or asks for a general update. Return the verdict and quote the phrase supporting it. If the brief is missing, return insufficient evidence.” A separate case should cover a routine update if the user's intent also specifies that situation.

## Link graders to the decision record

Use the same intent document as clarify-intent. When starting with agreed intent from a conversation, capture the decision, its purpose, the sample and supporting user feedback there first. Mark any inferred preference as provisional.

For each grader record its decision ID, why the check measures that decision, the evidence for its pass boundary, its runnable location or exact prompt, and its labeled cases. Distinguish user-approved labels from agent predictions. Record disagreements during verification and what changed as a result. If a verdict depends on an unconfirmed preference, take that case back to the user through clarify-intent.

## Verify the checks

Run each check on an example the user accepts and on a plausible near miss.
For an LLM grader, repeat the same labeled cases under fixed settings and compare verdicts across runs and against the labels. Revise ambiguous rubric language and retest on fresh examples.
Try to produce something the check rewards that the user would reject.
Use any disagreement to refine the check or clarify the intended outcome.
Keep a criterion under human review while its automated check is unreliable.

## Improve against a stable target

Save the agreed intent, runnable checks or evaluator prompts, and the rule
for keeping a revision. Use the existing version as the baseline when one
exists. For new work, use the first candidate.

After each revision, run the same checks under the same conditions. Report
what improved, what regressed, and a concrete failure to guide the next edit.
For variable scores, measure normal variation before treating a gain as real.
Use fresh cases to confirm a candidate and the agreed rule to keep or reject it.

If the user's vision changes or a check proves misleading, update the check
and re-evaluate the baseline before comparing revisions again.

When iterative improvement is requested, record each candidate revision, the change and why it might help, the grader and case-set versions, the baseline and candidate verdicts, and the reason to keep or revert. Use held-out cases and preserve required checks when selecting a winner. Stop at the agreed target or iteration budget. If the intent changes, link the new decision and score both candidates against the revised target.
