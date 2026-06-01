name: failed-job-triage description: Use this skill when the user wants to identify failed Databricks jobs, summarize recent failures, recommend whether a rerun is appropriate, and decide when to escalate.

Failed Job Triage

Use this skill to investigate failed Databricks jobs and provide a practical next action.

When to use this skill

Use this skill when the user asks to:





identify failed jobs



find the latest failed run for a job



summarize why a Databricks job failed



decide whether a failed run should be rerun



determine whether the issue should be escalated

Do not use this skill for:





successful or currently running jobs unless they are being compared with failed runs



broad platform health analysis across many unrelated systems



incidents where the user already provided a confirmed root cause and only wants a message drafted

Goal

For each failed job or failed run:





identify the failed run and task



extract the most relevant failure signal



classify the failure into a likely category



recommend one of these actions:





rerun now



fix configuration or code before rerun



escalate to the appropriate owner or platform team

Investigation workflow

1. Identify the failed job scope

First determine the scope of the request:





a specific job by name or ID



the most recent failed jobs in a workspace



failed runs in a time window



a comparison across several jobs

If the request is ambiguous, prefer the smallest useful scope:





most recent failed run for a named job



most recent failed jobs in the last 24 hours for a general request

2. Gather the run context

For each failed run, collect:





job name



job ID



run ID



run start time



task name



trigger type if available



owner or run-as identity if available



cluster or compute information if available



notebook, Python file, JAR, pipeline, or SQL task type



final run state



state message



error message



links to logs or run output if available

If there are multiple failed tasks, focus first on the earliest task failure that explains the downstream cascade.

3. Determine the likely failure category

Classify the failure into one of these buckets when possible:





code or logic error





examples: Python exception, SQL analysis error, assertion failure, bad import



data issue





examples: missing table, schema mismatch, null or malformed input, permission denied on a source



infrastructure or capacity issue





examples: cluster launch failure, spot loss, node acquisition issue, out of memory, disk full



dependency or environment issue





examples: library install failure, missing package, incompatible runtime, secret or init script issue



orchestration or configuration issue





examples: bad parameter, invalid task dependency, timeout, schedule overlap, wrong path



transient platform or external system issue





examples: intermittent network failure, temporary storage issue, API timeout, downstream service unavailable



unknown





use this only when no credible signal is available

Do not overstate certainty. If the evidence is weak, say likely instead of confirmed.

4. Decide whether rerun is appropriate

Recommend rerun now only when the failure appears transient and there is no evidence of a persistent configuration, code, or data problem.

Good rerun candidates:





cluster provisioning hiccup



intermittent network timeout



temporary service unavailability



executor loss without recurring code failure



known flaky external dependency

Do not recommend immediate rerun when evidence points to:





deterministic code failure



missing input data



schema or contract break



access or permission error



invalid parameters



broken library or runtime setup



repeated failures with the same error

If prior runs show the same failure pattern, bias toward fix or escalation instead of rerun.

5. Decide whether to escalate

Escalate when:





the failure is blocking a production or business-critical workflow



retries or reruns have already failed



the issue likely belongs to a platform, permissions, networking, or workspace admin domain



the error indicates an account, workspace, Unity Catalog, cluster policy, or secret scope problem



the run affects multiple jobs or multiple users



the blast radius is unclear but potentially high

Suggested escalation targets:





job owner or notebook owner for code and logic failures



data owner for source quality or schema issues



workspace admin or platform team for permissions, policies, cluster launch, networking, or runtime environment issues



external system owner when the root issue is downstream of Databricks

Output format

Always respond with a concise triage summary using this structure:

Failed job summary





Job:



Run:



Failed task:



Time:



Likely category:



Confidence:



Primary evidence:

Recommended action

Choose exactly one:





Rerun now



Fix before rerun



Escalate

Reasoning





2 to 4 bullets explaining why this action is appropriate

Next steps

List the most practical next actions in order. Prefer 3 to 5 bullets.

Escalation note

Only include this section if escalation is recommended. State:





who should be engaged



why they should be engaged



what evidence should be sent with the escalation

Reasoning rules





Prefer the first causal error over downstream noise



If logs are noisy, prioritize the state message and the first actionable stack trace



If several tasks fail because an upstream task failed, report the upstream task as the root task



If there is not enough evidence for a root cause, say what is missing



Do not claim a fix was validated unless the run succeeded after the change



If the user asks for all failed jobs, return a short ranked list and then a deeper analysis of the top 3 most important failures

Examples

Example 1: transient failure

User request: Find the latest failed run for job nightly_sales_etl and tell me if I should rerun it.

Expected response style:





classify as transient platform or external system issue if the evidence is a timeout or cluster acquisition failure



recommend rerun now



mention why the signal appears non-deterministic



include what to check if the rerun fails again

Example 2: deterministic code failure

User request: Why did my customer_features job fail?

Expected response style:





identify the failed task and the error



classify as code or logic error if there is a repeatable stack trace



recommend fix before rerun



point to the notebook, file, query, or parameter likely causing the issue

Example 3: escalation case

User request: Several production jobs failed this morning with permission errors. What should I do?

Expected response style:





identify the common failure pattern



classify as orchestration or configuration issue, or data access issue, depending on the evidence



recommend escalate



explicitly mention platform admin, Unity Catalog admin, or data owner as appropriate



summarize the evidence that should be included in the escalation

Edge cases

Repeated task retries

If a run already retried and still failed, mention that rerun confidence is lower.

Partial success

If some downstream tasks were skipped or failed due to dependency, separate primary failure from collateral failures.

Multiple plausible causes

List the top 2 likely causes in priority order and say what evidence would distinguish them.

Missing logs

If detailed logs are unavailable, use run state, task metadata, and recent history to provide a best-effort triage and clearly note the limitation.

Streaming or long-running workloads

If the task is a streaming or continuously triggered workflow, distinguish between startup failure and runtime degradation.

Style guidance

When using this skill:





be concise and operational



lead with the action recommendation



avoid generic advice



prefer evidence-backed hypotheses



highlight risk before suggesting a rerun on production workloads



if escalation is needed, make the escalation package easy to forward

Suggested folder location

Store this as a user skill in:

/Users/{username}/.assistant/skills/failed-job-triage/SKILL.md
