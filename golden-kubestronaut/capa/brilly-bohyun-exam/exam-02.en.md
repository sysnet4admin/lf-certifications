# CAPA Practice Exam 02

[한국어](exam-02.ko.md)

> These are original, AI-assisted practice questions based on the public exam scope. This is an unofficial practice exam.
> This material follows the repository [LICENSE](../../../LICENSE).

This practice exam for the Certified Argo Project Associate (CAPA) has 60 questions.
Choose the best answer to each question. Set aside 90 minutes and keep the answer key closed until you finish.
[Linux Foundation multiple-choice exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)

## Domains and weights

Question counts approximate the published domain weights.
[Linux Foundation CAPA exam page](https://training.linuxfoundation.org/certification/certified-argo-project-associate-capa/)

| Domain | Official weight | Questions | Question numbers |
|---|---:|---:|---|
| Argo Workflows | 36% | 22 | 1–22 |
| Argo CD | 34% | 20 | 23–42 |
| Argo Rollouts | 18% | 11 | 43–53 |
| Argo Events | 12% | 7 | 54–60 |
| **Total** | **100%** | **60** | **1–60** |

## Argo Workflows

### 1. In a DAG, `b` and `c` start after `a` succeeds. Task `d` depends only on `b`. Task `b` has succeeded while `c` is still running. With no concurrency limit, which task can start now?

- A. `d`
- B. `b`
- C. `a`
- D. No new task

<details><summary>Answer and explanation</summary>

**A**

The only prerequisite for `d` is `b`. Since `b` succeeded, `d` can start while `c` is still running.

</details>

### 2. A DAG has two independent branches. Which setting under `dag` lets the other branch keep scheduling tasks after one branch fails?

- A. `failFast: false`
- B. `suspend: true`
- C. `failFast: true`
- D. `parallelism: 1`

<details><summary>Answer and explanation</summary>

**A**

A DAG normally stops scheduling new tasks on failure. Disabling fail-fast lets independent branches finish.

</details>

### 3. The main container of `test` exits nonzero and the DAG task is marked Failed. Which `depends` condition selects only that outcome for diagnostics?

- A. `test.Succeeded`
- B. `test.Failed`
- C. `test.Errored`
- D. `test.Skipped`

<details><summary>Answer and explanation</summary>

**B**

Failed covers an unsuccessful task exit. Errored covers execution errors unrelated to the task's exit code.

</details>

### 4. Deployment requires `build` to succeed. The `scan` task must either succeed or be skipped because its `when` condition is false. Which `depends` expression allows deployment in exactly those cases?

- A. `build.Succeeded && scan.Succeeded`
- B. `build.Succeeded && scan.Omitted`
- C. `build.Succeeded || scan.Skipped`
- D. `build.Succeeded && (scan.Succeeded || scan.Skipped)`

<details><summary>Answer and explanation</summary>

**D**

The build must succeed and either scan outcome is acceptable. A false `when` yields Skipped, while an unmet `depends` yields Omitted.

</details>

### 5. A load step should run only if a validation step returns `valid`. Which field on the load step evaluates that comparison?

- A. `onExit`
- B. `withItems`
- C. `when`
- D. `arguments`

<details><summary>Answer and explanation</summary>

**C**

The step evaluates `when` against the earlier output and skips execution when the condition is false.

</details>

### 6. An entry in `withItems` is `{region: east, size: 3}`. Which expression passes only the current entry's region?

- A. `{{workflow.region}}`
- B. `{{inputs.region}}`
- C. `{{item.region}}`
- D. `{{item}}`

<details><summary>Answer and explanation</summary>

**C**

The item represents the whole object. Selecting its region key returns just the name.

</details>

### 7. A `withSequence` loop sets `start: "3"` and `end: "6"`. With no failures or retries, how many times is the template invoked?

- A. 6
- B. 7
- C. 4
- D. 3

<details><summary>Answer and explanation</summary>

**C**

The range includes both endpoints, so the invocations correspond to 3, 4, 5 and 6.

</details>

### 8. Each script in a loop step named `map` prints one JSON object. What does `{{steps.map.outputs.result}}` provide once the loop completes?

- A. A list of script exit codes
- B. Only the last object
- C. The number of successful iterations
- D. A JSON array of the results

<details><summary>Answer and explanation</summary>

**D**

Argo aggregates the loop results into an array for downstream steps. Each iteration must emit valid JSON for this aggregation.

</details>

### 9. A task retries every failure with `retryStrategy.limit` set to `"2"`. If it keeps failing with no deadline, how many attempts are possible including the first?

- A. 1
- B. 4
- C. 2
- D. 3

<details><summary>Answer and explanation</summary>

**D**

The limit counts retries. Two retries follow the initial attempt.

</details>

### 10. A multi-step Workflow has a total runtime budget of 15 minutes from its start. Which setting enforces that budget?

- A. Workflow `spec.activeDeadlineSeconds: 900`
- B. `spec.parallelism: 15`
- C. `activeDeadlineSeconds: 900` on each container template
- D. `spec.ttlStrategy.secondsAfterCompletion: 900`

<details><summary>Answer and explanation</summary>

**A**

A workflow deadline covers the run as a whole. Separate 15-minute budgets for successive steps can exceed the total.

</details>

### 11. An exit handler sends different notifications for successful and failed runs. Which variable gives it the overall outcome?

- A. `{{workflow.name}}`
- B. `{{workflow.duration}}`
- C. `{{pod.name}}`
- D. `{{workflow.status}}`

<details><summary>Answer and explanation</summary>

**D**

The exit handler can use workflow status to distinguish Succeeded, Failed and Error outcomes.

</details>

### 12. Which option on `argo submit job.yaml` overrides the global parameter `region` with `west` for this run?

- A. `--entrypoint west`
- B. `-n west`
- C. `--name west`
- D. `-p region=west`

<details><summary>Answer and explanation</summary>

**D**

The parameter flag supplies a value at submission time. The namespace flag selects where the Workflow is created.

</details>

### 13. Teams across a cluster need one build definition they can reference from every namespace without copying it. Which resource should hold it?

- A. `Workflow`
- B. `ClusterWorkflowTemplate`
- C. `WorkflowTemplate`
- D. `CronWorkflow`

<details><summary>Answer and explanation</summary>

**B**

A ClusterWorkflowTemplate has cluster scope. A WorkflowTemplate is referenced within its namespace.

</details>

### 14. One DAG task needs only the `lint` template from the namespaced WorkflowTemplate `tools` in the same namespace. Which reference belongs on the task?

- A. `templateRef: {name: tools, template: lint}`
- B. `templateRef: {name: lint, template: tools}`
- C. `template: tools`
- D. `workflowTemplateRef: {name: tools}`

<details><summary>Answer and explanation</summary>

**A**

The `templateRef.name` field identifies the WorkflowTemplate. The `templateRef.template` field selects the template inside it.

</details>

### 15. A new Workflow should use an existing WorkflowTemplate's entrypoint and complete execution plan. Which field in the Workflow spec references it?

- A. `entrypoint`
- B. `templateRef`
- C. `artifactRepositoryRef`
- D. `workflowTemplateRef`

<details><summary>Answer and explanation</summary>

**D**

A Workflow uses `workflowTemplateRef` to reference a full workflow definition. A step or task uses `templateRef` to invoke one template.

</details>

### 16. An hourly CronWorkflow should skip a scheduled start if the previous run is active and let that run finish. Which `concurrencyPolicy` fits?

- A. `Allow`
- B. `Forbid`
- C. `Parallel`
- D. `Replace`

<details><summary>Answer and explanation</summary>

**B**

Forbid suppresses an overlapping start. Replace terminates the existing run to start a new one.

</details>

### 17. An operator wants to stop new scheduled starts without pausing running Workflows. Which setting should change?

- A. `spec.successfulJobsHistoryLimit: 0`
- B. `spec.suspend: true` on the CronWorkflow
- C. `spec.workflowSpec.suspend: true`
- D. `spec.concurrencyPolicy: Replace`

<details><summary>Answer and explanation</summary>

**B**

Suspending the schedule prevents new Workflows from being created. The nested workflowSpec controls the generated Workflows themselves.

</details>

### 18. A precompressed file is going to S3. Which output artifact setting avoids adding a tar archive or another layer of compression?

- A. `archive: {none: {}}`
- B. `archiveLogs: false`
- C. `archive: {tar: {compressionLevel: 0}}`
- D. `optional: true`

<details><summary>Answer and explanation</summary>

**A**

The none strategy preserves the file as supplied. A compression level of zero still produces a tar archive.

</details>

### 19. DAG task `extract` publishes the row count as output parameter `rows` and the file as artifact `table`. Only logs go to stdout. Which reference passes the count without reading the file?

- A. `{{steps.extract.outputs.parameters.rows}}`
- B. `{{tasks.extract.outputs.artifacts.table}}`
- C. `{{tasks.extract.outputs.result}}`
- D. `{{tasks.extract.outputs.parameters.rows}}`

<details><summary>Answer and explanation</summary>

**D**

Read the named value under `outputs.parameters`. For this task, `outputs.result` would return the logs written to stdout.

</details>

### 20. Different Workflows store `report.csv` in one bucket. Which value keeps object keys distinct even if a Workflow is later recreated with the same name?

- A. `{{workflow.serviceAccountName}}`
- B. `{{workflow.namespace}}`
- C. `{{workflow.uid}}`
- D. `{{workflow.name}}`

<details><summary>Answer and explanation</summary>

**C**

A recreated object receives a new UID even if its name is reused. A UID in the path separates the runs.

</details>

### 21. Workflow Pods must call the Kubernetes API as service account `reports`. With no template overrides, which Workflow field selects it?

- A. `spec.serviceAccountName`
- B. `metadata.namespace`
- C. `spec.imagePullSecrets`
- D. `spec.nodeSelector`

<details><summary>Answer and explanation</summary>

**A**

The service account name selects the Pod identity. RBAC must grant that identity the required permissions.

</details>

### 22. Workflow `batch` is suspended for approval. Which command continues the same execution?

- A. `argo resume batch`
- B. `argo resubmit batch`
- C. `argo get batch`
- D. `argo stop batch`

<details><summary>Answer and explanation</summary>

**A**

Resume continues the suspended run. Resubmit creates another Workflow from the previous specification.

</details>

## Argo CD

### 23. A team stores the desired state in Git. Argo CD periodically compares it with the cluster. What lets Argo CD check for a new commit before the next reconciliation cycle?

- A. The Application retry interval
- B. Automatic pruning
- C. A Deployment readiness probe
- D. A push webhook from the Git provider to Argo CD

<details><summary>Answer and explanation</summary>

**D**

The webhook prompts Argo CD to refresh affected applications. The sync policy determines whether changes get applied.

</details>

### 24. A webhook prompts Argo CD to detect a difference between a new commit and the cluster. Sync is manual and nobody requests it. What happens?

- A. All existing resources are removed
- B. Argo CD applies the commit immediately
- C. The app shows OutOfSync and live resources stay unchanged
- D. Argo CD reverts the Git commit

<details><summary>Answer and explanation</summary>

**C**

Refreshing updates the comparison. Applying manifests under a manual policy requires a sync request.

</details>

### 25. An Application should target a registered cluster by its name `east` instead of its API server URL. Which field under `spec.destination` should be set?

- A. `namespace`
- B. `name`
- C. `project`
- D. `server`

<details><summary>Answer and explanation</summary>

**B**

Use `name` for a registered cluster name and `server` for its API endpoint.

</details>

### 26. Project `dev` may deploy to the development cluster but must exclude production. Which AppProject setting controls this?

- A. `spec.sourceRepos`
- B. `spec.sourceNamespaces`
- C. `spec.destinations`
- D. `spec.namespaceResourceBlacklist`

<details><summary>Answer and explanation</summary>

**C**

Destinations allow specific cluster and namespace combinations. Source namespaces concern where Application objects may reside.

</details>

### 27. An application may create any namespaced resource, but Namespace is the only cluster-scoped kind it should manage. Which AppProject list should allow Namespace?

- A. `namespaceResourceBlacklist`
- B. `clusterResourceWhitelist`
- C. `sourceRepos`
- D. `namespaceResourceWhitelist`

<details><summary>Answer and explanation</summary>

**B**

A Namespace object itself has cluster scope. Lists for namespaced resources govern objects inside namespaces.

</details>

### 28. A Git path contains only plain YAML manifests. Which setting includes files in all nested directories as well as the selected directory?

- A. `spec.source.helm.skipCrds: false`
- B. `spec.source.path: "**"`
- C. `spec.syncPolicy.automated.prune: true`
- D. `spec.source.directory.recurse: true`

<details><summary>Answer and explanation</summary>

**D**

Directory applications read files directly under the selected path by default. Recursion includes subdirectories.

</details>

### 29. A Git repository contains `Chart.yaml` and `templates/` under `charts/shop`. Which source settings select that chart without a separate Helm repository?

- A. Git URL and `chart: charts/shop`
- B. Git URL and `path: charts/shop/templates`
- C. Git URL and `path: charts/shop/Chart.yaml`
- D. Git URL and `path: charts/shop`

<details><summary>Answer and explanation</summary>

**D**

A Git-hosted chart uses its root directory as the path. The chart field selects a chart by name from a Helm repository.

</details>

### 30. The same Helm key is set to `blue` via `valueFiles`, `green` via `valuesObject` and `red` via `parameters`. Which value wins?

- A. `red`
- B. `blue`
- C. `null`
- D. `green`

<details><summary>Answer and explanation</summary>

**A**

Of these three settings, `parameters` has the highest priority. Removing that override would leave the value from `valuesObject`.

</details>

### 31. Optional environment-specific Helm values files should apply when present. Which option skips missing files while allowing rendering to continue?

- A. `skipSchemaValidation: true`
- B. `ignoreMissingValueFiles: true`
- C. `passCredentials: true`
- D. `skipCrds: true`

<details><summary>Answer and explanation</summary>

**B**

Missing value files are omitted from the Helm invocation. Skipping schema checks would still leave a missing file reference.

</details>

### 32. A Kustomize Application needs an image tag override without editing the shared base. Which field handles it?

- A. `spec.source.kustomize.nameSuffix`
- B. `spec.source.targetRevision`
- C. `spec.source.helm.parameters`
- D. `spec.source.kustomize.images`

<details><summary>Answer and explanation</summary>

**D**

The images override selects a replacement tag for an image. Target revision chooses the source revision.

</details>

### 33. Which Kustomize setting adds `qa-` to the beginning of resource names?

- A. `namePrefix: qa-`
- B. `namespace: qa-`
- C. `commonLabels: {env: qa-}`
- D. `nameSuffix: qa-`

<details><summary>Answer and explanation</summary>

**A**

A prefix goes before the name and a suffix follows it. Labels leave names unchanged.

</details>

### 34. Automated sync and pruning are enabled. A commit leaves zero desired resources and the automatic deletion is blocked. Which automated policy setting permits this intentional removal?

- A. `PruneLast=true`
- B. `allowEmpty: true`
- C. `CreateNamespace=true`
- D. `selfHeal: true`

<details><summary>Answer and explanation</summary>

**B**

Argo CD normally prevents automatic deletion of all resources when the desired set becomes empty. Setting `allowEmpty` permits this when `prune` is enabled.

</details>

### 35. An HPA keeps adjusting a Deployment's replica count. Which entry under `ignoreDifferences` in `jsonPointers` excludes only that field during comparison?

- A. `/spec/template`
- B. `/status/replicas`
- C. `/spec/replicas`
- D. `/spec`

<details><summary>Answer and explanation</summary>

**C**

The HPA adjusts the desired count in spec.replicas. Ignoring all of spec could hide differences such as image changes.

</details>

### 36. An Application lists `spec.replicas` for an existing Deployment in `ignoreDifferences`. Which sync option also preserves the live replica count when syncing an image update?

- A. `PruneLast=true`
- B. `RespectIgnoreDifferences=true`
- C. `CreateNamespace=true`
- D. `Validate=false`

<details><summary>Answer and explanation</summary>

**B**

By default, the exclusion affects only comparison. With this option, Argo CD also preserves the ignored field when applying changes to an existing resource.

</details>

### 37. Only a few of several thousand resources change. Which option reduces API server load by applying only out-of-sync resources during synchronization?

- A. `ApplyOutOfSyncOnly=true`
- B. `PruneLast=true`
- C. `Validate=false`
- D. `Replace=true`

<details><summary>Answer and explanation</summary>

**A**

With `ApplyOutOfSyncOnly` enabled, Argo CD skips resources that already match the desired state. Sync hooks still run.

</details>

### 38. An integration test Job should run after a successful sync once all application resources are healthy. Which hook fits?

- A. `PreSync`
- B. `Sync`
- C. `SyncFail`
- D. `PostSync`

<details><summary>Answer and explanation</summary>

**D**

PostSync waits for successful synchronization and healthy resources. Sync hooks run during application of the regular resources.

</details>

### 39. A PreSync Job has wave 5 and a regular Sync resource has wave -2. Which runs first in a full sync, and why?

- A. The Sync resource because negative waves precede hooks
- B. Both concurrently because their phases differ
- C. The PreSync Job because phase takes precedence
- D. The Sync resource because its wave is lower

<details><summary>Answer and explanation</summary>

**C**

Argo CD orders by phase first. Wave numbers order resources within a phase.

</details>

### 40. A PreSync Job runs during full syncs but did not run when an operator selectively synced one Deployment. Why?

- A. Jobs require a negative wave
- B. Selective sync skips hooks
- C. PreSync runs only in automated syncs
- D. Deployments cannot be used with hooks

<details><summary>Answer and explanation</summary>

**B**

Selecting only the Deployment for sync skips hooks. Run a full sync if the migration hook is required.

</details>

### 41. Which command shows a line-by-line comparison of live and desired manifests for `cart` before applying changes?

- A. `argocd app delete cart`
- B. `argocd app sync cart`
- C. `argocd app diff cart`
- D. `argocd app history cart`

<details><summary>Answer and explanation</summary>

**C**

Diff compares the manifests. History lists past deployments.

</details>

### 42. Git still specifies a faulty image tag. Automated sync and self-healing are on. What change will keep the service on its previous version?

- A. Patch only the live Deployment
- B. Delete only the new Pods
- C. Commit a change restoring the previous image tag in Git
- D. Refresh only the Application status

<details><summary>Answer and explanation</summary>

**C**

With self-healing enabled, Argo CD brings the cluster back to the state specified in Git. If you roll back only in the cluster, Argo CD can reapply the faulty tag.

</details>

## Argo Rollouts

### 43. Validation of a blue-green revision has finished. What does the controller change to send production requests to the new ReplicaSet?

- A. The active Service selector
- B. The preview Service port
- C. The cluster's default DNS domain
- D. The image in each existing Pod

<details><summary>Answer and explanation</summary>

**A**

The controller updates the active selector to target Pods from the new ReplicaSet. The previous Pods retain their original image.

</details>

### 44. Some nodes still have old routing rules just after a blue-green switch. Which field keeps the previous ReplicaSet running briefly?

- A. `scaleDownDelaySeconds`
- B. `progressDeadlineSeconds`
- C. `minReadySeconds`
- D. `autoPromotionSeconds`

<details><summary>Answer and explanation</summary>

**A**

Delaying scale-down lets previous Pods handle requests during rule propagation. The automatic promotion timer applies before the switch.

</details>

### 45. A blue-green service normally needs 20 replicas. Preview tests need just two new Pods, with full capacity required for promotion. Which setting fits?

- A. `scaleDownDelaySeconds: 2`
- B. `revisionHistoryLimit: 2`
- C. `previewReplicaCount: 2`
- D. `spec.replicas: 2`

<details><summary>Answer and explanation</summary>

**C**

The preview count limits preview capacity. Changing the desired replica count would also reduce capacity after promotion.

</details>

### 46. A check against the preview Service must pass before the active Service switches. There is no promotion timer. Which blue-green field should hold this analysis?

- A. `prePromotionAnalysis`
- B. `autoPromotionSeconds`
- C. `postPromotionAnalysis`
- D. `previewService`

<details><summary>Answer and explanation</summary>

**A**

Pre-promotion analysis checks the ready revision before cutover. Post-promotion analysis starts after the switch.

</details>

### 47. A canary reaches `pause: {duration: 2m}`. With no other gates or intervention, what happens?

- A. It waits indefinitely for promotion
- B. It aborts after two minutes
- C. It advances after two minutes
- D. It advances after two seconds

<details><summary>Answer and explanation</summary>

**C**

The suffix m denotes minutes. A timed pause expires automatically.

</details>

### 48. Rollout `shop` is at the first manual gate. Which command advances it while preserving later checks and pauses?

- A. `kubectl argo rollouts promote shop --full`
- B. `kubectl argo rollouts promote shop`
- C. `kubectl argo rollouts get rollout shop`
- D. `kubectl argo rollouts abort shop`

<details><summary>Answer and explanation</summary>

**B**

The `promote` command clears the current pause. Adding `--full` skips the remaining steps and analysis.

</details>

### 49. A four-replica service needs a 5% routing weight independent of the canary Pod count. Which configuration supports that?

- A. Only a basic Service and replica ratios
- B. Setting `maxSurge` to 5%
- C. Setting `maxUnavailable` to 5%
- D. Integration with a supported traffic router

<details><summary>Answer and explanation</summary>

**D**

A router separates the traffic split from replica counts. No whole number of Pods out of four represents 5%.

</details>

### 50. Error rates should be checked throughout the canary without blocking progression on each measurement. Where should the analysis be defined?

- A. `spec.strategy.blueGreen.postPromotionAnalysis`
- B. `spec.strategy.canary.analysis`
- C. `spec.strategy.blueGreen.prePromotionAnalysis`
- D. `spec.strategy.canary.steps[].analysis`

<details><summary>Answer and explanation</summary>

**B**

Analysis directly under the canary strategy runs in the background. An analysis step waits for a result at that point.

</details>

### 51. Rollouts in different namespaces must share a single analysis definition. Which resource should they reference?

- A. `ClusterAnalysisTemplate`
- B. `ClusterWorkflowTemplate`
- C. `AnalysisRun`
- D. `AnalysisTemplate`

<details><summary>Answer and explanation</summary>

**A**

ClusterAnalysisTemplate provides a cluster-wide definition. Each execution records measurements in its own AnalysisRun.

</details>

### 52. A metric has `count: 5` and `interval: 1m`. With no early termination, what measurement schedule does this specify?

- A. One measurement at a five-minute interval
- B. One measurement per minute indefinitely
- C. Five measurements one minute apart
- D. Five measurements per second for one minute

<details><summary>Answer and explanation</summary>

**C**

Count specifies the number of measurements. Interval specifies the spacing between them.

</details>

### 53. A canary must pass an inline analysis before moving to the next step. What happens if the analysis ends in `Inconclusive`?

- A. It immediately aborts as a failure
- B. It deletes the analysis template
- C. It promotes automatically
- D. It pauses progression

<details><summary>Answer and explanation</summary>

**D**

An inconclusive verdict pauses the rollout for a decision. A failed analysis would abort it.

</details>

## Argo Events

### 54. A Sensor declares `build` and `scan` dependencies and omits trigger `conditions`. Only a `build` event has arrived. What happens?

- A. It fires immediately
- B. It waits for `scan` too
- C. It rejects the `build` event
- D. It waits for a second `build` event

<details><summary>Answer and explanation</summary>

**B**

The default combines dependencies with AND. Repeating one event cannot satisfy the other dependency.

</details>

### 55. Either a `push` event or a `manual` event should start a job. These are Sensor dependency names. Which trigger condition fits?

- A. `push`
- B. `manual`
- C. `push && manual`
- D. `push || manual`

<details><summary>Answer and explanation</summary>

**D**

OR accepts either dependency. AND requires both events.

</details>

### 56. Webhook event data is `{"body":{"tag":"v2"}}`. Which `src.dataKey` extracts `v2` for a trigger parameter?

- A. `context.tag`
- B. `body.tag`
- C. `tag`
- D. `data.body.tag`

<details><summary>Answer and explanation</summary>

**B**

A `dataKey` starts at the root of the event data. The `tag` field is under `body`, so the path needs no extra `data` prefix.

</details>

### 57. A trigger should put a value extracted from an event into the first global parameter of a submitted Workflow. Which `dest` path fits?

- A. `spec.arguments.parameters.0.name`
- B. `spec.arguments.parameters.1.value`
- C. `spec.arguments.parameters.0.value`
- D. `metadata.name`

<details><summary>Answer and explanation</summary>

**C**

Array indices start at zero. Targeting value preserves the parameter name.

</details>

### 58. A webhook may omit `body.region`. Which field alongside `src.dataKey` supplies `east` as a fallback when the key is missing?

- A. `operation`
- B. `src.dependencyName`
- C. `src.value`
- D. `dest`

<details><summary>Answer and explanation</summary>

**C**

If the key is missing, `src.value` supplies a fallback. The `dest` field specifies where to write the result.

</details>

### 59. Which setting passes the CloudEvents metadata field `id` as a tracking parameter instead of reading the payload?

- A. `dataKey: body.id`
- B. `contextKey: id`
- C. `dependencyName: id`
- D. `dataKey: id`

<details><summary>Answer and explanation</summary>

**B**

A context key reads event metadata. A data key searches the event data, including the payload.

</details>

### 60. A Sensor creates a Workflow successfully. A task Pod then receives a ConfigMap access error naming its service account. Which identity needs its read permissions checked?

- A. The Workflow task Pod's account
- B. The EventBus account
- C. The Sensor account
- D. The EventSource account

<details><summary>Answer and explanation</summary>

**A**

Submission and execution can use different identities. The task Pod of the created Workflow made the ConfigMap request.

</details>

## References

- **1–22**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Enhanced Depends](https://argo-workflows.readthedocs.io/en/latest/enhanced-depends-logic/), [Variables](https://argo-workflows.readthedocs.io/en/latest/variables/), [Retries](https://argo-workflows.readthedocs.io/en/latest/retries/), [Cluster Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/cluster-workflow-templates/)
- **23–42**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Diffing](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/), [Directory](https://argo-cd.readthedocs.io/en/stable/user-guide/directory/), [Webhooks](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/)
- **43–53**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/), [Specification](https://argo-rollouts.readthedocs.io/en/stable/features/specification/)
- **54–60**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Argo Workflow Trigger](https://argoproj.github.io/argo-events/sensors/triggers/argo-workflow/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 13 | B | 25 | B | 37 | A | 49 | D |
| 2 | A | 14 | A | 26 | C | 38 | D | 50 | B |
| 3 | B | 15 | D | 27 | B | 39 | C | 51 | A |
| 4 | D | 16 | B | 28 | D | 40 | B | 52 | C |
| 5 | C | 17 | B | 29 | D | 41 | C | 53 | D |
| 6 | C | 18 | A | 30 | A | 42 | C | 54 | B |
| 7 | C | 19 | D | 31 | B | 43 | A | 55 | D |
| 8 | D | 20 | C | 32 | D | 44 | A | 56 | B |
| 9 | D | 21 | A | 33 | A | 45 | C | 57 | C |
| 10 | A | 22 | A | 34 | B | 46 | A | 58 | C |
| 11 | D | 23 | D | 35 | C | 47 | C | 59 | B |
| 12 | D | 24 | C | 36 | B | 48 | B | 60 | A |

</details>
