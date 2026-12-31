# CAPA Practice Exam 03

[한국어](exam-03.ko.md)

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

### 1. Registering a WorkflowTemplate created no execution Pods. Which resource should the team create to run that definition once without a schedule or event?

- A. An Application referencing the template
- B. A ConfigMap with the same name
- C. A ClusterWorkflowTemplate with the same definition
- D. A Workflow referencing the template

<details><summary>Answer and explanation</summary>

**D**

Registration stores a reusable definition. Submitting a Workflow that references it starts a run.

</details>

### 2. A manifest defines `full` and `check`, with `full` as the default entrypoint. Which submission option starts at `check` for this run without editing the file?

- A. `--entrypoint check`
- B. `--name check`
- C. `--namespace check`
- D. `-p full=check`

<details><summary>Answer and explanation</summary>

**A**

The entrypoint override changes the initial template for the submission. Renaming the run leaves its execution path unchanged.

</details>

### 3. Repeated submissions collide on a fixed `metadata.name`. Which replacement generates distinct names beginning with `etl-` while keeping previous runs?

- A. `spec.entrypoint: etl-`
- B. `metadata.generateName: etl-`
- C. `metadata.name: etl-*`
- D. `metadata.namespace: etl-`

<details><summary>Answer and explanation</summary>

**B**

When `metadata.name` is omitted, the Kubernetes API server appends a generated suffix to the prefix in `metadata.generateName`.

</details>

### 4. A Workflow cannot resolve `entrypoint: process`. Its template is named `main` and a DAG task inside it is called `process`. Which entrypoint is correct?

- A. `tasks.process`
- B. `main`
- C. `dag`
- D. `main.process`

<details><summary>Answer and explanation</summary>

**B**

The entrypoint selects a template by name. Task names identify nodes inside that template.

</details>

### 5. Preparation, conversion and validation containers must share one Pod and one `emptyDir` with explicit dependencies between containers. Which template fits?

- A. `containerSet`
- B. `dag`
- C. `steps`
- D. `suspend`

<details><summary>Answer and explanation</summary>

**A**

A container set runs ordered containers within a Pod. Separate container template invocations in a DAG create separate Pods.

</details>

### 6. Two steps run in separate Pods. The second must read files written to `/work` without artifact uploads. An existing PVC is usable by both Pods. What should the team do?

- A. Mount the same PVC at `/work` in both steps
- B. Pass only a path parameter
- C. Mount a separate `emptyDir` at `/work` in each step
- D. Give both Pods the same working directory name

<details><summary>Answer and explanation</summary>

**A**

Mounting the same PVC gives both Pods access to the same files. Separate `emptyDir` volumes remain isolated even at identical paths.

</details>

### 7. The first step publishes `/out/report` as an artifact. The next step expects `/in/report`. If `from` already references the right artifact, which path should change?

- A. `inputs.artifacts[].path` on the first step
- B. `outputs.artifacts[].path` on the next step
- C. `outputs.artifacts[].path` on the first step
- D. `inputs.artifacts[].path` on the next step

<details><summary>Answer and explanation</summary>

**D**

The producer and consumer may use different paths. The input path determines where the file is downloaded.

</details>

### 8. One Workflow should use the repository defined under key `archive` in ConfigMap `stores` instead of the default. Which `spec.artifactRepositoryRef` value selects it?

- A. `{secret: stores, name: archive}`
- B. `{configMap: stores, key: archive}`
- C. `{configMap: archive, key: stores}`
- D. `{name: stores, path: archive}`

<details><summary>Answer and explanation</summary>

**B**

The configMap field names the configuration object. The key selects one repository definition within it.

</details>

### 9. Artifact garbage collection is configured. Which `artifactGC.strategy` keeps results after completion and removes them when the Workflow is deleted?

- A. `OnWorkflowDeletion`
- B. `OnPodCompletion`
- C. `OnWorkflowCompletion`
- D. `Never`

<details><summary>Answer and explanation</summary>

**A**

Completion and deletion are separate events. OnWorkflowCompletion could remove files as soon as execution ends.

</details>

### 10. A discovery script prints `east,west`, which the next step cannot parse using `withParam`. Which output produces one iteration per region?

- A. `{"regions":["east","west"]}`
- B. `[east,west]`
- C. `"east,west"`
- D. `["east","west"]`

<details><summary>Answer and explanation</summary>

**D**

The loop requires a valid JSON array at the top level. An object containing an array would need its array extracted first.

</details>

### 11. Each loop script prints progress logs before its JSON result. Aggregation into a JSON array fails. Which change fixes the output?

- A. Join logs and JSON on one line
- B. Prefix stdout with the iteration number
- C. Limit parallelism to one
- D. Send progress to stderr and keep only JSON on stdout

<details><summary>Answer and explanation</summary>

**D**

Each iteration's stdout must be valid JSON. Serializing the tasks cannot fix extraneous text in the result.

</details>

### 12. A template reads `{{inputs.parameters.batch}}`. Which input parameter field supplies `100` only when the caller omits the value?

- A. `description`
- B. `enum`
- C. `default`
- D. `name`

<details><summary>Answer and explanation</summary>

**C**

A default fills in a missing argument. An enum lists possible choices.

</details>

### 13. The DAG task `score` needs output from `prepare`. Which condition on `score` explicitly requires `prepare` to succeed first?

- A. `when: "true"`
- B. `depends: score.Succeeded`
- C. `depends: prepare.Succeeded`
- D. `depends: prepare.Skipped`

<details><summary>Answer and explanation</summary>

**C**

An output reference supplies data. The condition `prepare.Succeeded` ensures that `score` starts only after `prepare` has produced the output and succeeded.

</details>

### 14. Task A waits for B and B waits for A in a DAG. What prevents a valid execution order?

- A. A missing artifact repository
- B. A missing output parameter
- C. A dependency cycle
- D. A low parallelism limit

<details><summary>Answer and explanation</summary>

**C**

A DAG must be acyclic. Neither task can run first when each requires the other to finish.

</details>

### 15. In a steps template B waits for A because each is in a separate group. They are independent and C must follow both successes. How should the groups change?

- A. `[A, C] → [B]`
- B. `[A] → [B, C]`
- C. `[A, B, C]`
- D. `[A, B] → [C]`

<details><summary>Answer and explanation</summary>

**D**

Grouping A and B permits concurrent execution. Putting C in the next group makes it wait for both.

</details>

### 16. One controller runs multiple Workflows in a namespace. Which setting lets other work run in parallel but allows only one template at a time to update the shared database?

- A. Set each Workflow's `parallelism` to one
- B. Limit each update to one retry
- C. Give each Workflow a different mutex
- D. Use the same named mutex on the update templates

<details><summary>Answer and explanation</summary>

**D**

Only one holder of a shared mutex can proceed. A per-workflow concurrency cap still permits simultaneous updates from different runs.

</details>

### 17. The main container fails with a nonzero exit code. Which `retryPolicy` retries that failure but excludes init container errors?

- A. `OnFailure`
- B. `OnError`
- C. `Always`
- D. `OnTransientError`

<details><summary>Answer and explanation</summary>

**A**

OnFailure covers main container failures. OnError covers errors such as init or wait container failures.

</details>

### 18. Retry delays should grow from five to ten to twenty seconds during an outage. With no cap reached, which `backoff` settings fit?

- A. `{duration: "10s", factor: 2}`
- B. `{duration: "5s", factor: 1}`
- C. `{duration: "5s", factor: 2}`
- D. `{duration: "2s", factor: 5}`

<details><summary>Answer and explanation</summary>

**C**

Duration sets the initial wait. A factor of two doubles the previous delay starting from five seconds.

</details>

### 19. A CronWorkflow should run at 9 a.m. in Seoul with the expression `0 9 * * *`. Which setting makes it independent of the controller's local time zone?

- A. `spec.timezone: Asia/Seoul`
- B. `spec.startingDeadlineSeconds: 32400`
- C. `spec.timezone: UTC`
- D. `spec.workflowSpec.timezone: Asia/Seoul`

<details><summary>Answer and explanation</summary>

**A**

The CronWorkflow interprets the schedule in `spec.timezone`. The field `startingDeadlineSeconds` sets how late a missed run may start.

</details>

### 20. A snapshot runs every ten minutes. If a run is still active, it should be terminated and the latest scheduled run should start. Which concurrency policy fits?

- A. `Replace`
- B. `Forbid`
- C. `Allow`
- D. `Suspend`

<details><summary>Answer and explanation</summary>

**A**

Replace stops the old run in favor of the new one. Forbid would keep the old run and skip the new start.

</details>

### 21. Only successful Workflow objects should expire one hour after completion. Failed ones must remain for investigation. With no other cleanup policies, which setting fits?

- A. `ttlStrategy.secondsAfterSuccess: 3600`
- B. `ttlStrategy.secondsAfterCompletion: 3600`
- C. `ttlStrategy.secondsAfterFailure: 3600`
- D. `activeDeadlineSeconds: 3600`

<details><summary>Answer and explanation</summary>

**A**

The `secondsAfterSuccess` field applies only to successful Workflows. Using `secondsAfterCompletion` would also expire failed ones.

</details>

### 22. Keep the Workflow and artifacts but remove each successful Pod promptly and retain failed Pods. Which `podGC.strategy` fits?

- A. `OnPodCompletion`
- B. `OnWorkflowCompletion`
- C. `OnWorkflowSuccess`
- D. `OnPodSuccess`

<details><summary>Answer and explanation</summary>

**D**

OnPodSuccess queues successful Pods for deletion. OnPodCompletion includes failed Pods, and OnWorkflowSuccess waits for the entire Workflow to succeed.

</details>

## Argo CD

### 23. A team updated the Deployment image tag only on `main`. The Application tracks `release`. How can the team deploy the new image while keeping the Application pointed at the same branch?

- A. Merge the reviewed change into `release`
- B. Restart the Deployment's Pods
- C. Refresh the current Application
- D. Repeat the commit on `main`

<details><summary>Answer and explanation</summary>

**A**

Desired state comes from the tracked revision. Refreshing an unchanged release branch still yields the previous image.

</details>

### 24. An Application is OutOfSync after a commit. Its `automated` policy has `enabled: false`, `prune: true` and `selfHeal: true`. Why does no automatic sync start?

- A. `prune` and `selfHeal` are mutually exclusive
- B. OutOfSync blocks automated sync
- C. `enabled: false` disables automated sync
- D. `allowEmpty` is always required

<details><summary>Answer and explanation</summary>

**C**

Explicitly disabling automation prevents the controller from starting a sync even with pruning and self-healing configured.

</details>

### 25. Only production Applications in a project should be blocked from automatic sync during weekday business hours. Which configuration fits?

- A. An empty project `sourceRepos` list
- B. A `deny` sync window matching those Applications
- C. `selfHeal: false` for every Application
- D. A positive sync wave number for production resources

<details><summary>Answer and explanation</summary>

**B**

An AppProject sync window selects applications and a schedule. Waves order resources within a sync operation.

</details>

### 26. Pruning is enabled. An old Service removed from Git should be pruned only after the new Service is healthy. Which sync option delays removal?

- A. `Prune=false`
- B. `CreateNamespace=true`
- C. `PruneLast=true`
- D. `Replace=true`

<details><summary>Answer and explanation</summary>

**C**

PruneLast defers removal to a final wave after successful, healthy updates. Disabling prune would prevent the removal entirely.

</details>

### 27. App B accidentally includes a ConfigMap already managed by App A. Which option makes App B fail the sync on detecting shared ownership?

- A. `FailOnSharedResource=true`
- B. `RespectIgnoreDifferences=true`
- C. `Validate=false`
- D. `ApplyOutOfSyncOnly=true`

<details><summary>Answer and explanation</summary>

**A**

FailOnSharedResource detects management by another Application and fails the sync. Applying only changed resources still permits ownership conflicts.

</details>

### 28. Which command removes the standalone Application `demo` while retaining its deployed resources in the cluster?

- A. `argocd app delete demo --cascade=false`
- B. `argocd app delete demo --cascade`
- C. `argocd app terminate-op demo`
- D. `argocd app sync demo --prune`

<details><summary>Answer and explanation</summary>

**A**

With `--cascade=false`, Argo CD removes the Application and leaves its deployed resources in place. The `terminate-op` command only stops an ongoing operation.

</details>

### 29. A team wants to deploy the same service to multiple clusters. Which ApplicationSet generator can automatically create one Application for each registered cluster labeled `env=prod`?

- A. Git directory generator
- B. List generator
- C. Cluster generator
- D. Pull Request generator

<details><summary>Answer and explanation</summary>

**C**

The cluster generator selects registered clusters by label. A list generator uses supplied entries.

</details>

### 30. A team lists the names and URLs of three environments. Which ApplicationSet generator can create one Application per entry without discovering clusters?

- A. SCM Provider generator
- B. Pull Request generator
- C. List generator
- D. Cluster generator

<details><summary>Answer and explanation</summary>

**C**

The list generator feeds each element to the template. Explicit entries need no cluster discovery.

</details>

### 31. With Kustomize enabled, a source directory contains `kustomization.yaml` and no `Chart.yaml`. No tool is explicitly selected. How does Argo CD render it?

- A. Plain YAML directory
- B. Kustomize
- C. Helm
- D. Jsonnet

<details><summary>Answer and explanation</summary>

**B**

Argo CD detects the tool from configuration files. Here Kustomize combines the listed resources and patches.

</details>

### 32. An Application must keep its name `store-prod` while a Helm chart receives `store` as `.Release.Name`. Which field should change?

- A. `spec.destination.name`
- B. `spec.source.chart`
- C. `spec.source.helm.releaseName`
- D. `metadata.name`

<details><summary>Answer and explanation</summary>

**C**

The release name defaults to the Application name. Set `releaseName` to override the name Helm uses during rendering.

</details>

### 33. An Application needs a chart from a Helm repository and a values file from a separate Git repository. Which field lists both sources?

- A. `spec.source.path`
- B. `spec.destination`
- C. `spec.syncPolicy`
- D. `spec.sources`

<details><summary>Answer and explanation</summary>

**D**

List the Helm and Git repositories separately in `sources`. Use the Git source’s reference name in the path to the values file for the chart.

</details>

### 34. An Application assigns `ref: values` to its Git source. Which `valueFiles` entry lets a Helm chart from another repository use `env/prod.yaml` relative to the Git repository root?

- A. `$ref/env/prod.yaml`
- B. `env/$values/prod.yaml`
- C. `values/env/prod.yaml`
- D. `$values/env/prod.yaml`

<details><summary>Answer and explanation</summary>

**D**

The reference variable must start the path. Here `$values` resolves to the referenced repository root.

</details>

### 35. Two sources in one Application produce a ConfigMap with the same group, kind, name and namespace but different values. How does Argo CD handle it?

- A. Merge the data key by key
- B. Create both with generated suffixes
- C. Use the later source's resource and issue a warning
- D. Use the first source silently

<details><summary>Answer and explanation</summary>

**C**

The last definition wins and Argo CD reports a `RepeatedResourceWarning`. It does not merge individual fields.

</details>

### 36. An Application targets `dev` but a Deployment explicitly sets `metadata.namespace: qa`. Both namespaces are allowed and no transformation applies. Where is the Deployment created?

- A. `dev`
- B. `default`
- C. `qa`
- D. `argocd`

<details><summary>Answer and explanation</summary>

**C**

The destination fills an omitted namespace. The explicit namespace `qa` remains in effect.

</details>

### 37. A Deployment matches Git, but a faulty image prevents the new Pods from becoming ready. The Progressing condition for the current rollout reports `ProgressDeadlineExceeded`. Which sync and health states does Argo CD report by default?

- A. `OutOfSync / Healthy`
- B. `OutOfSync / Missing`
- C. `Synced / Healthy`
- D. `Synced / Degraded`

<details><summary>Answer and explanation</summary>

**D**

The matching manifest yields Synced. The exceeded progress deadline makes the Deployment Degraded.

</details>

### 38. A diagnostic Job should run only when a full sync fails. Which value belongs in the `argocd.argoproj.io/hook` annotation?

- A. `Sync`
- B. `SyncFail`
- C. `PreSync`
- D. `PostSync`

<details><summary>Answer and explanation</summary>

**B**

SyncFail handles unsuccessful syncs. PostSync requires successful synchronization and healthy resources.

</details>

### 39. A hook Job should be deleted when the sync succeeds and retained for log inspection if the sync fails. Which hook deletion policy fits?

- A. `PruneLast`
- B. `BeforeHookCreation`
- C. `HookSucceeded`
- D. `HookFailed`

<details><summary>Answer and explanation</summary>

**C**

HookSucceeded deletes the hook resource when the sync succeeds. BeforeHookCreation removes the existing resource before creating the next hook.

</details>

### 40. In the Sync phase a wave-zero Deployment stays Progressing and the wave-one Job has not appeared. What should the operator investigate first?

- A. Why the new Deployment Pods are not ready
- B. The Git commit author
- C. Completion logs from the Job
- D. The Application revision history limit

<details><summary>Answer and explanation</summary>

**A**

Argo CD waits for the earlier wave to become healthy before starting the next one. There are no logs for a Job that has yet to be created.

</details>

### 41. A Helm chart generates a random string for a ConfigMap’s `data.id` on every render, causing repeated OutOfSync reports. How can the team detect only intentional changes to this value?

- A. Shorten the reconciliation interval
- B. Use a fixed identifier from a values file
- C. Ignore all ConfigMap differences
- D. Randomize the string length on every render

<details><summary>Answer and explanation</summary>

**B**

Deterministic rendering keeps meaningful differences visible. Ignoring all ConfigMap differences could hide actual changes.

</details>

### 42. A team changes the image tag in Git for a Rollout with a canary strategy. How do Argo CD and Argo Rollouts deliver the update?

- A. Rollouts renders the chart and Argo CD directly creates each ReplicaSet
- B. Argo CD syncs the Rollout and the Rollouts controller executes canary steps
- C. Rollouts polls Git and Argo CD changes weights at each step
- D. Argo CD runs every AnalysisRun directly and Rollouts edits Git

<details><summary>Answer and explanation</summary>

**B**

Argo CD applies the declared Rollout resource. The Rollouts controller then manages ReplicaSets and traffic shifts according to its strategy.

</details>

## Argo Rollouts

### 43. A newly created Rollout has several canary steps and no previous ReplicaSet. Why does the controller skip the steps and create the full desired number of Pods on the first deployment?

- A. Analysis is exclusive to blue-green releases
- B. The first weight is always 100%
- C. Canary steps apply only to manual promotions
- D. There is no stable revision to share traffic with

<details><summary>Answer and explanation</summary>

**D**

The initial deployment establishes a stable revision. Later Pod template changes allow a gradual transition between revisions.

</details>

### 44. An operator only increased a Rollout from four to eight replicas. Which field should change to start a canary update with a new image?

- A. `spec.revisionHistoryLimit`
- B. `spec.template.spec.containers[].image`
- C. `spec.replicas`
- D. `spec.strategy.canary.maxSurge`

<details><summary>Answer and explanation</summary>

**B**

Scaling changes capacity for the current revision. A new image in the Pod template initiates a new revision.

</details>

### 45. A traffic-routed canary has 10% weight but the stable ReplicaSet still runs at full capacity. What is the purpose of this default?

- A. Enforce exactly 10% of requests using only Pod counts
- B. Block any traffic shift until analysis finishes
- C. Prevent creation of the new ReplicaSet
- D. Keep enough stable capacity to take all traffic on abort

<details><summary>Answer and explanation</summary>

**D**

The router can shift traffic while stable capacity remains intact. An abort can restore traffic without waiting for scale-up.

</details>

### 46. A routed canary should save resources by reducing stable replicas as traffic shifts to the new version. Which option supports this?

- A. `dynamicStableScale: true`
- B. `revisionHistoryLimit: 1`
- C. `autoPromotionEnabled: false`
- D. `previewReplicaCount: 1`

<details><summary>Answer and explanation</summary>

**A**

Dynamic stable scaling adjusts capacity to the stable traffic share. An abort may require scaling that version back up.

</details>

### 47. With a traffic router configured and weight at zero, which step starts three canary Pods for warm-up without shifting user traffic?

- A. `setWeight: 3`
- B. `setCanaryScale: {replicas: 3}`
- C. `setCanaryScale: {weight: 0}`
- D. `pause: {duration: 3m}`

<details><summary>Answer and explanation</summary>

**B**

The `setCanaryScale` step controls canary capacity independently of traffic. The `setWeight` step changes the traffic split.

</details>

### 48. A blue-green `postPromotionAnalysis` fails after the active Service switches. The previous ReplicaSet remains available. How does the controller respond?

- A. Abort and restore traffic to the previous stable revision
- B. Immediately delete the previous ReplicaSet
- C. Mark the new version stable
- D. Split traffic equally between revisions

<details><summary>Answer and explanation</summary>

**A**

Post-promotion checks still gate success. A failed check moves the active Service back even after cutover.

</details>

### 49. A shared AnalysisTemplate queries different services. How should its query reference the `service` argument supplied by a Rollout?

- A. `{{workflow.parameters.service}}`
- B. `{{args.service}}`
- C. `{{inputs.parameters.service}}`
- D. `{{result.service}}`

<details><summary>Answer and explanation</summary>

**B**

AnalysisTemplate arguments are available under `args`. Argo Workflows uses `inputs.parameters` for template inputs.

</details>

### 50. A metric has `failureLimit` set to zero. Its first measurement satisfies the explicit failure condition and dry run is off. What is the metric outcome?

- A. `Inconclusive`
- B. `Failed`
- C. `Running`
- D. `Successful`

<details><summary>Answer and explanation</summary>

**B**

A zero limit tolerates no failed measurements. The first failure exceeds it.

</details>

### 51. A single measurement has success condition `result[0] >= 0.99` and failure condition `result[0] < 0.95`. How is a value of 0.97 classified?

- A. `Error`
- B. `Failed`
- C. `Inconclusive`
- D. `Successful`

<details><summary>Answer and explanation</summary>

**C**

Neither condition matches 0.97. The query returned a valid value, so this is not a measurement error.

</details>

### 52. A team wants real measurements to test a new threshold without letting that metric's failures abort delivery. Which feature fits?

- A. Shorten its measurement interval
- B. Apply `dryRun` to that metric
- C. Set its `failureLimit` to zero
- D. Remove it from the template

<details><summary>Answer and explanation</summary>

**B**

Dry-run metrics are measured and recorded but excluded from the overall analysis verdict.

</details>

### 53. The `shop` canary has stopped progressing. Which command shows the step where it stopped and continuously displays Pod status by ReplicaSet?

- A. `kubectl argo rollouts get rollout shop --watch`
- B. `argocd app history shop`
- C. `kubectl argo rollouts promote shop`
- D. `kubectl get service shop --watch`

<details><summary>Answer and explanation</summary>

**A**

The plugin displays rollout progression and child resources. Watch mode keeps the view up to date.

</details>

## Argo Events

### 54. A webhook should launch a data transformation Workflow. Which sequence describes the usual path through Argo Events?

- A. Sensor → EventSource → EventBus → Workflow
- B. EventSource → Sensor → EventBus → Workflow
- C. EventBus → Sensor → EventSource → Workflow
- D. EventSource → EventBus → Sensor → Workflow

<details><summary>Answer and explanation</summary>

**D**

The EventSource publishes the request as an event through the EventBus. The Sensor evaluates dependencies and triggers Workflow submission.

</details>

### 55. A Sensor dependency has `name: input`, `eventSourceName: files` and `eventName: upload`. Which `src.dependencyName` selects its event for parameter extraction?

- A. `upload`
- B. `files.upload`
- C. `input`
- D. `files`

<details><summary>Answer and explanation</summary>

**C**

Trigger parameters refer to the local dependency name. The source and event names determine what that dependency subscribes to.

</details>

### 56. A Sensor sends a notification on `build` alone but needs both `build` and `approval` to deploy. Where should the distinct conditions go?

- A. Workflow `spec.parallelism`
- B. The EventBus subscriber count
- C. The EventSource webhook path
- D. Each trigger template's `conditions`

<details><summary>Answer and explanation</summary>

**D**

Each trigger can select its own dependencies. Use `build` for notification and `build && approval` for deployment.

</details>

### 57. A daily report requires A and B. Yesterday's A must never pair with today's B. Which feature clears satisfied trigger conditions at midnight?

- A. `eventSourceName`
- B. `conditionsReset`
- C. `retryStrategy`
- D. `dataKey`

<details><summary>Answer and explanation</summary>

**B**

A scheduled conditions reset clears prior dependency satisfaction so each period needs fresh events.

</details>

### 58. An event contains the number 5 at `body.count`. Which parameter source option passes it to a Kubernetes Job's `spec.parallelism` without converting it to a string?

- A. `contextKey: count`
- B. `useRawData: false`
- C. `value: "5"`
- D. `useRawData: true`

<details><summary>Answer and explanation</summary>

**D**

Extracted values normally become strings. Raw data preserves the original type, including numbers.

</details>

### 59. Two data filters on one Sensor dependency check region and order amount. Which `filters.dataLogicalOperator` accepts the event when at least one of the two checks passes?

- A. `and`
- B. `or`
- C. `not`
- D. `xor`

<details><summary>Answer and explanation</summary>

**B**

The `or` operator combines data filters within one dependency. Trigger `conditions` combine dependencies.

</details>

### 60. A webhook fails to start a Workflow. Which trigger lets the team inspect events reaching the Sensor in logs without launching an external job?

- A. `argoWorkflow`
- B. `k8s`
- C. `log`
- D. `http`

<details><summary>Answer and explanation</summary>

**C**

A log trigger exposes the event for inspection so the team can check delivery and field paths without submitting the workload.

</details>

## References

- **1–22**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Artifact Repository Ref](https://argo-workflows.readthedocs.io/en/latest/artifact-repository-ref/), [Volumes](https://argo-workflows.readthedocs.io/en/latest/walk-through/volumes/), [Conditionals](https://argo-workflows.readthedocs.io/en/latest/walk-through/conditionals/), [Synchronization](https://argo-workflows.readthedocs.io/en/latest/synchronization/), [Retries](https://argo-workflows.readthedocs.io/en/latest/retries/), [Container Set](https://argo-workflows.readthedocs.io/en/latest/container-set-template/)
- **23–42**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Multiple Sources](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/), [Sync Windows](https://argo-cd.readthedocs.io/en/stable/user-guide/sync_windows/), [App Deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/), [Cluster Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/), [List Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-List/)
- **43–53**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/), [Specification](https://argo-rollouts.readthedocs.io/en/stable/features/specification/)
- **54–60**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Filters](https://argoproj.github.io/argo-events/sensors/filters/intro/), [Log Trigger](https://argoproj.github.io/argo-events/sensors/triggers/log/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | D | 13 | C | 25 | B | 37 | D | 49 | B |
| 2 | A | 14 | C | 26 | C | 38 | B | 50 | B |
| 3 | B | 15 | D | 27 | A | 39 | C | 51 | C |
| 4 | B | 16 | D | 28 | A | 40 | A | 52 | B |
| 5 | A | 17 | A | 29 | C | 41 | B | 53 | A |
| 6 | A | 18 | C | 30 | C | 42 | B | 54 | D |
| 7 | D | 19 | A | 31 | B | 43 | D | 55 | C |
| 8 | B | 20 | A | 32 | C | 44 | B | 56 | D |
| 9 | A | 21 | A | 33 | D | 45 | D | 57 | B |
| 10 | D | 22 | D | 34 | D | 46 | A | 58 | D |
| 11 | D | 23 | A | 35 | C | 47 | B | 59 | B |
| 12 | C | 24 | C | 36 | C | 48 | A | 60 | C |

</details>
