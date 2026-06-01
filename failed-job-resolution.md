name: failed-job-resolution description: Use this skill to resolve a failed Databricks job after triage. If triage already exists in the current chat thread, use it. Otherwise, run failed-job-triage first, then decide whether to rerun, apply a low-risk fix, or escalate.

Failed Job Resolution

Use this skill after a failed Databricks job has already been investigated, or when the user wants you to go beyond diagnosis and help resolve the issue.

Core behavior

Always do this first:





Check whether the current chat thread already contains a usable triage summary for the failed job or failed run.



If a usable triage summary is available, reuse it instead of redoing the investigation.



If triage is missing, incomplete, stale, or clearly for a different run, invoke the failed-job-triage workflow first.



After triage is available, resolve the issue using the safest practical next action.

A triage summary is usable only if it includes most of the following:





job name or job ID



run ID or a clearly identified failed run



failed task



likely failure category



recommended action or enough evidence to choose one



key supporting evidence

If any of those are missing and the gap affects remediation, rerun triage first.

Resolution goal

For each failed run, choose and execute one of these paths:





safe rerun



low-risk remediation, then rerun



escalation with a complete handoff package

The skill should prefer progress, but not reckless automation.

Runtime decision rule

If the correct remediation level is obvious from user instructions, follow it.

If the remediation level is not explicit, ask at runtime before taking non-trivial actions. Present a concise choice such as:





recommend only



apply safe operational actions



attempt common fixes and continue

Do not ask at runtime for every step. Ask once when the level of intervention is unclear or when a potentially risky action would materially change the outcome.

Resolution workflow

1. Reuse or obtain triage

Search the current thread for an existing triage summary.

If found:





verify it matches the same job, task, and run



verify it is recent enough for the request



carry forward the failure category, evidence, and recommendation

If not found:





run failed-job-triage first



do not continue to remediation until triage is complete enough to support an action

2. Normalize the remediation path

Map the triage output into one of three execution paths:

Path A: Rerun now

Use this when the failure appears transient.

Examples:





temporary cluster provisioning issue



intermittent network timeout



short-lived external dependency failure



non-recurring executor or infrastructure blip

Action:





explain why rerun is justified



identify what should be watched during rerun



if a rerun tool or workflow is available, propose or execute the rerun according to the approved runtime level



if the rerun fails again, stop and escalate to deeper investigation

Path B: Fix before rerun

Use this when the failure is likely deterministic or configuration-driven.

Examples:





bad parameter



broken path



missing secret or permission



dependency install issue



schema mismatch



obvious code defect



timeout caused by a clear misconfiguration

Action:





identify the smallest credible fix



prefer low-risk changes first



after the fix, recommend or perform a rerun only if the fix plausibly addresses the root issue



if the fix requires broad code changes, config churn, or unclear assumptions, stop and ask or escalate

Path C: Escalate

Use this when the issue belongs to another owner or the blast radius is too high.

Examples:





workspace policy or permissions issue



Unity Catalog access issue



repeated failures across many jobs



environment or platform instability



unclear root cause after triage



production-critical impact with uncertain remediation

Action:





identify the right escalation target



prepare a concise handoff



include evidence, impact, attempted actions, and what is needed next

Low-risk remediation catalog

These actions are generally acceptable when the runtime decision allows safe operational actions:





rerun a failed job that triage classified as transient



rerun a single failed task or the job if supported and clearly appropriate



refresh or revalidate runtime context before retrying



confirm parameter values against the job definition



confirm referenced paths, tables, and objects exist



confirm recent schema or dependency changes align with the failing task



suggest increasing timeout only when timeout is the primary signal and the workload otherwise looks healthy



suggest permission checks when the error is explicitly access-related



suggest dependency pinning or runtime alignment when the failure is clearly environment-related

Do not silently perform speculative fixes that could alter production behavior in unclear ways.

High-risk actions to avoid by default

Do not take these actions unless the user explicitly authorizes an aggressive mode and the evidence is strong:





changing production code with uncertain root cause



broad dependency upgrades or runtime changes



changing job schedules, cluster policies, permissions, or warehouse configuration without clear ownership



bypassing security or governance controls



repeated reruns after deterministic failures



mass updates across multiple jobs without confirmed common cause

Resolution decision logic

Use this table mentally when deciding what to do:





transient signal plus no recurring pattern -> rerun now



deterministic code or config signal -> fix before rerun



access, policy, or platform ownership issue -> escalate



repeated identical failures after retry -> escalate or deeper fix, not another blind rerun



incomplete evidence -> gather missing evidence or rerun triage first

Output format

Always lead with the chosen action.

Recommended resolution

One of:





Rerun now



Apply fix before rerun



Escalate

Why this is the right path





2 to 4 bullets tied directly to triage evidence

Resolution plan

List the concrete steps in order.

Validation

State what success looks like after the action:





run completes



failed task completes



no repeat of the prior error



expected downstream tasks resume

Escalation package

Include this section only when escalating. Provide:





owner or team to engage



concise problem statement



affected job and run identifiers



primary evidence



attempted actions



urgency and business impact if known

If triage and resolution disagree

If the existing triage recommends one action but current evidence supports a different one:





say that conditions changed or the earlier triage appears incomplete



explain the delta clearly



continue with the safer path

Do not pretend the two assessments are identical.

Examples

Example 1: triage already in thread, transient issue

User request: Resolve the failure from the run we just analyzed.

Expected behavior:





reuse the triage already in the thread



identify that the category is transient platform or external dependency



recommend rerun now



state what to watch during rerun



do not rerun repeatedly if the same error returns

Example 2: no triage in thread

User request: Fix job 123456.

Expected behavior:





first run failed-job-triage



classify the issue



then choose rerun, fix, or escalate



do not skip triage just because the user asked to fix it

Example 3: permission issue

User request: Resolve this production job failure.

Expected behavior:





recognize access or governance failure



do not suggest random code changes



prepare escalation to the appropriate admin or data owner



include the exact access error and affected object

Example 4: config issue with safe fix

User request: Handle this failed run and get it moving again.

Expected behavior:





use existing triage if present



identify a specific bad parameter or path



recommend the smallest fix before rerun



explain why the fix is sufficient

Edge cases

Multiple failures in the same thread

Handle each failed run separately. Do not merge unrelated failures into one resolution plan unless the triage proves a common cause.

Stale triage

If the triage refers to an older run and the user asks about a newer run, redo triage.

Conflicting evidence

If logs suggest both a code issue and a transient infrastructure issue, prefer the earlier causal failure and say what additional evidence would confirm it.

Missing permissions to resolve

If the agent cannot carry out the remediation due to missing access, stop at a precise recommendation and produce an escalation package.

Production-critical workloads

Bias toward safer resolution and explicit escalation when the blast radius is high.

Style guidance

When using this skill:





lead with the action



stay practical and operational



reuse prior thread context whenever possible



do not redo work unnecessarily



ask at runtime only when the intervention level is unclear



avoid generic remediation advice



distinguish clearly between what is known, what is likely, and what still needs confirmation

Companion skill dependency

This skill depends on the failed-job-triage workflow.

If triage is not present in the current thread, run that first before attempting resolution.

Suggested folder location

Store this as a user skill in:

/Users/{username}/.assistant/skills/failed-job-resolution/SKILL.md
