# CAPA Practice Exam 01

[한국어](exam-01.ko.md)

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

### 1. A team cleans daily logs and then computes statistics. Which tool can run each job in a separate container and start the next job when its predecessor succeeds?

- A. Argo CD
- B. Argo Workflows
- C. Argo Rollouts
- D. Argo Events

<details><summary>Answer and explanation</summary>

**B**

Argo Workflows defines container tasks and their execution order. Argo Events could trigger the workflow when logs arrive.

</details>

### 2. A pipeline ran once yesterday and once today. Which resource shows the status of each step in today's run?

- A. `CronWorkflow`
- B. `Workflow`
- C. `WorkflowTemplate`
- D. `ClusterWorkflowTemplate`

<details><summary>Answer and explanation</summary>

**B**

Each run creates a Workflow that records the state of its steps. A WorkflowTemplate stores a reusable definition.

</details>

### 3. A Workflow defines templates named `prepare`, `train` and `pipeline`. Which field selects `pipeline` as the first template to invoke?

- A. `spec.onExit`
- B. `metadata.generateName`
- C. `spec.serviceAccountName`
- D. `spec.entrypoint`

<details><summary>Answer and explanation</summary>

**D**

The entrypoint names the initial template. The order of definitions in the templates list does not determine execution order.

</details>

### 4. In a `steps` template, lint and unit tests should run in parallel after checkout. How should the steps be grouped?

- A. Put checkout, lint and unit tests in three successive groups
- B. Put checkout in the first group and both lint and unit tests in the second
- C. Put checkout and lint in the first group and unit tests in the second
- D. Put all three steps in one group

<details><summary>Answer and explanation</summary>

**B**

Steps in one group can run in parallel. The next group waits for the preceding group to finish.

</details>

### 5. An image build needs only the source download, while a documentation check runs independently. Which template type lets each task list its own prerequisites?

- A. `steps`
- B. `suspend`
- C. `resource`
- D. `dag`

<details><summary>Answer and explanation</summary>

**D**

A DAG expresses dependencies between tasks. A steps template introduces a barrier between successive groups.

</details>

### 6. In a DAG, `linux` and `mac` tests run after `build` succeeds. Neither test can be skipped. Which `dependencies` list on `publish` requires both tests to succeed?

- A. `[mac]`
- B. `[linux, mac]`
- C. `[build]`
- D. `[build, linux]`

<details><summary>Answer and explanation</summary>

**B**

Listing `linux` and `mac` makes `publish` wait for both tests to succeed. If `build` were the only dependency, publication could start before the tests finish.

</details>

### 7. The analysis date changes on each run. Which expression directly reads the global Workflow parameter `date` from multiple templates?

- A. `{{workflow.name}}`
- B. `{{inputs.parameters.date}}`
- C. `{{steps.date.outputs.result}}`
- D. `{{workflow.parameters.date}}`

<details><summary>Answer and explanation</summary>

**D**

Workflow parameters are globally accessible. Input parameters belong to the template that receives them.

</details>

### 8. Two calls to the same template process different regions. Where should each call supply the value for `inputs.parameters.region`?

- A. The template's `outputs.parameters`
- B. The Workflow's `metadata.labels`
- C. The call's `arguments.parameters`
- D. The call's `dependencies`

<details><summary>Answer and explanation</summary>

**C**

The template declares its inputs. Each caller binds those inputs to values through arguments.

</details>

### 9. A script step named `version` prints just a short version string to stdout. How can the next step in a steps template read it without declaring an output parameter?

- A. `{{workflow.parameters.version}}`
- B. `{{steps.version.outputs.result}}`
- C. `{{steps.version.status}}`
- D. `{{tasks.version.outputs.result}}`

<details><summary>Answer and explanation</summary>

**B**

Argo captures script stdout in `outputs.result`. Step references use `steps.` and DAG task references use `tasks.`.

</details>

### 10. A program writes the row count to `/tmp/count` and debug logs to stdout. What should the output parameter use to expose just the count?

- A. `value: /tmp/count`
- B. `valueFrom.jsonPath: /tmp/count`
- C. `valueFrom.path: /tmp/count`
- D. `valueFrom.path: /dev/stderr`

<details><summary>Answer and explanation</summary>

**C**

A file-backed parameter reads the contents at the specified path. Passing a literal path would give the consumer a filename instead of the count.

</details>

### 11. An evaluation Pod on another node needs an 800 MB model file from a training Pod. An artifact repository is configured and no volume is shared. How should the model be passed?

- A. Connect a model output artifact to an input artifact on the evaluation task
- B. Pass the path as a global parameter
- C. Print the entire model and read `outputs.result`
- D. Create an `emptyDir` with the same name in each Pod

<details><summary>Answer and explanation</summary>

**A**

An artifact repository transfers file contents across Pods. An `emptyDir` is local to one Pod.

</details>

### 12. A build container produces a binary at `/out/app`. Where should the build template specify the path for Argo to collect it?

- A. `inputs.parameters[].default`
- B. `outputs.parameters[].name`
- C. `inputs.artifacts[].path`
- D. `outputs.artifacts[].path`

<details><summary>Answer and explanation</summary>

**D**

An output path locates a file produced by the task. An input path specifies where to place a file before execution.

</details>

### 13. The DAG task `compile` produces an artifact named `binary`. Which value should the next task use for the input artifact's `from` field?

- A. `{{tasks.compile.outputs.parameters.binary}}`
- B. `{{tasks.binary.outputs.artifacts.compile}}`
- C. `{{steps.compile.outputs.artifacts.binary}}`
- D. `{{tasks.compile.outputs.artifacts.binary}}`

<details><summary>Answer and explanation</summary>

**D**

In a DAG, the producer's task name follows `tasks` and the artifact name follows `outputs.artifacts`.

</details>

### 14. A manifest lists three region names directly as a YAML sequence. Which loop construct runs the same task once for each name?

- A. `withSequence`
- B. `when`
- C. `withItems`
- D. `depends`

<details><summary>Answer and explanation</summary>

**C**

Each entry in `withItems` produces an invocation. A sequence generates values from a numeric range.

</details>

### 15. A discovery step emits a JSON array of filenames at runtime. Its length is unknown in advance. Which field should receive the result to process each file separately?

- A. `withSequence.count`
- B. `retryStrategy.limit`
- C. `withParam`
- D. `parallelism`

<details><summary>Answer and explanation</summary>

**C**

The JSON array supplies loop items to `withParam`. Parallelism limits concurrent execution without defining the items.

</details>

### 16. All 100 data shards must be processed, with at most five Pods running at once in this Workflow. Which setting meets the limit?

- A. `spec.parallelism: 5`
- B. `spec.activeDeadlineSeconds: 5`
- C. `withSequence.count: 5`
- D. `retryStrategy.limit: 5`

<details><summary>Answer and explanation</summary>

**A**

Workflow parallelism caps concurrent Pods. Limiting the loop to five iterations would leave shards unprocessed.

</details>

### 17. A team wants to embed a short Python program in YAML without packaging the file in an image. Which template type writes the code to a file and passes it to the interpreter?

- A. `resource`
- B. `script`
- C. `suspend`
- D. `container`

<details><summary>Answer and explanation</summary>

**B**

A script template writes its source to a temporary file and passes the path to the command. The image must provide Python.

</details>

### 18. A pipeline must wait for an operator to review results and resume execution. Which template can wait without running a dedicated container?

- A. `script`
- B. `resource`
- C. `suspend`
- D. `containerSet`

<details><summary>Answer and explanation</summary>

**C**

A suspend step with no duration waits for a resume action. No container has to sleep for an estimated review period.

</details>

### 19. Temporary cloud resources need cleanup even if file conversion fails. Which field invokes a cleanup template when the Workflow finishes?

- A. `spec.entrypoint`
- B. `spec.podGC`
- C. `spec.ttlStrategy`
- D. `spec.onExit`

<details><summary>Answer and explanation</summary>

**D**

The exit handler runs regardless of workflow success. Pod garbage collection targets workflow Pods, leaving external resources outside its scope.

</details>

### 20. Several teams in one namespace want to reference a shared build definition by name. Which namespaced template resource should they create?

- A. `WorkflowTemplate`
- B. `ClusterWorkflowTemplate`
- C. `Workflow`
- D. `CronWorkflow`

<details><summary>Answer and explanation</summary>

**A**

A WorkflowTemplate belongs to one namespace. A ClusterWorkflowTemplate can serve callers across namespaces.

</details>

### 21. A fresh Workflow should start early each weekday. Which resource combines the schedule with the Workflow specification?

- A. `ClusterWorkflowTemplate`
- B. `CronWorkflow`
- C. `WorkflowTemplate`
- D. `Workflow`

<details><summary>Answer and explanation</summary>

**B**

A CronWorkflow creates Workflows on a schedule. Registering a reusable template alone does not schedule any runs.

</details>

### 22. A step should create a Kubernetes Job from a manifest and wait for its status to meet a success condition. Which template supports this directly without a `kubectl` command?

- A. `dag`
- B. `suspend`
- C. `script`
- D. `resource`

<details><summary>Answer and explanation</summary>

**D**

A resource template accepts `action: create` and a manifest. Its `successCondition` can evaluate the resulting resource's status.

</details>

## Argo CD

### 23. Which Argo CD resource ties manifests in Git to a destination cluster as one deployment unit?

- A. `Rollout`
- B. `Workflow`
- C. `AppProject`
- D. `Application`

<details><summary>Answer and explanation</summary>

**D**

An Application specifies a source and destination. An AppProject sets boundaries such as allowed repositories and destinations for applications.

</details>

### 24. A Git repository stores manifests in `apps/cart` and `apps/pay`. Which field should be set to `apps/cart` to deploy only the cart?

- A. `spec.source.targetRevision`
- B. `spec.destination.namespace`
- C. `spec.source.path`
- D. `spec.source.repoURL`

<details><summary>Answer and explanation</summary>

**C**

The path selects a directory within the repository. Both applications share the repository URL.

</details>

### 25. Production must stay on a tested Git commit as the default branch advances. Where should the commit SHA go?

- A. `metadata.resourceVersion`
- B. `spec.source.targetRevision`
- C. `spec.destination.server`
- D. `spec.source.path`

<details><summary>Answer and explanation</summary>

**B**

A commit SHA fixes the source at a specific snapshot. A branch reference tracks its tip.

</details>

### 26. A Deployment manifest omits its namespace. The Application stays in `argocd`. Which Application field should specify `shop` for the Deployment?

- A. `spec.destination.name`
- B. `metadata.namespace`
- C. `spec.project`
- D. `spec.destination.namespace`

<details><summary>Answer and explanation</summary>

**D**

When a Deployment omits `metadata.namespace`, Argo CD uses `spec.destination.namespace`. The field `destination.name` selects a registered cluster.

</details>

### 27. Git now specifies five replicas and the cluster still has three. The field is included in comparison. Which sync status should Argo CD report after comparing the new commit?

- A. `Progressing`
- B. `OutOfSync`
- C. `Degraded`
- D. `Synced`

<details><summary>Answer and explanation</summary>

**B**

The replica counts differ, so the application is OutOfSync even if all three existing Pods are healthy.

</details>

### 28. A Deployment matches Git. Some new Pods are not ready yet, and the rollout is still within its progress deadline. Which sync and health states apply?

- A. `Synced / Progressing`
- B. `OutOfSync / Healthy`
- C. `Synced / Missing`
- D. `OutOfSync / Suspended`

<details><summary>Answer and explanation</summary>

**A**

Sync describes whether the configuration matches. Health can remain Progressing while the new Pods become ready.

</details>

### 29. After detecting a new Git commit, Argo CD should apply changed manifests without operator approval. Which policy enables this?

- A. `spec.syncPolicy.retry`
- B. `spec.ignoreDifferences`
- C. `spec.syncPolicy.automated`
- D. `spec.revisionHistoryLimit`

<details><summary>Answer and explanation</summary>

**C**

Automated sync can start a sync when a new revision produces a difference. Retry settings govern failed attempts.

</details>

### 30. Automated sync is enabled for an Application with a single Git source. An operator changes an image tag directly in the cluster. Which option restores the tag from Git without a new commit?

- A. `allowEmpty: true`
- B. `CreateNamespace=true`
- C. `selfHeal: true`
- D. `prune: true`

<details><summary>Answer and explanation</summary>

**C**

Self-healing corrects live drift at the same revision. Pruning removes resources absent from the desired manifests.

</details>

### 31. A commit removes one managed Service while retaining other resources. Which automated sync setting removes the Service from the cluster as well?

- A. `allowEmpty: true`
- B. `Validate=false`
- C. `selfHeal: true`
- D. `prune: true`

<details><summary>Answer and explanation</summary>

**D**

Pruning removes managed resources omitted from the desired state. Other resources remain, so the empty-application safeguard does not apply.

</details>

### 32. The destination namespace is missing and there is no Namespace manifest. Argo CD has creation rights. Which sync option creates the destination namespace?

- A. `CreateNamespace=true`
- B. `ApplyOutOfSyncOnly=true`
- C. `ServerSideApply=true`
- D. `PruneLast=true`

<details><summary>Answer and explanation</summary>

**A**

CreateNamespace uses the namespace specified in the Application destination and creates it if missing.

</details>

### 33. Which Argo CD component reads a Helm chart from Git and generates Kubernetes manifests?

- A. `argocd-applicationset-controller`
- B. `argocd-application-controller`
- C. `argocd-repo-server`
- D. `argocd-server`

<details><summary>Answer and explanation</summary>

**C**

The repository server renders manifests for the requested revision and options. The application controller compares them with live state.

</details>

### 34. Manifest generation succeeds, but Argo CD has stopped comparing live and desired state and performing sync operations. Which component’s logs should the operator check first?

- A. `argocd-notifications-controller`
- B. `argocd-repo-server`
- C. `argocd-application-controller`
- D. `argocd-dex-server`

<details><summary>Answer and explanation</summary>

**C**

The application controller reconciles applications. Successful rendering alone cannot correct drift when that controller stops.

</details>

### 35. Argo CD deployed a Helm chart. Why can the resources exist without a corresponding entry in the Helm release list?

- A. Argo CD used Helm to render manifests and synchronized them itself
- B. Kustomize moved the Helm release to another namespace
- C. Helm automatically deleted release history after installation
- D. Helm saved all release records exclusively in Git commits

<details><summary>Answer and explanation</summary>

**A**

Argo CD uses `helm template` for rendering and manages the resulting resources throughout their lifecycle.

</details>

### 36. An Application pulls version `18.0.0` of `redis` from a Helm repository. With `spec.source.chart` set to `redis`, which field selects the version?

- A. `spec.source.helm.releaseName`
- B. `spec.source.helm.version`
- C. `spec.source.targetRevision`
- D. `spec.source.path`

<details><summary>Answer and explanation</summary>

**C**

For a Helm repository, `targetRevision` selects the chart version. The `helm.version` field refers to the version of Helm used to render the chart.

</details>

### 37. A chart defaults to one replica. Its `valueFiles` list contains `base.yaml` followed by `prod.yaml`, setting the count to two and four respectively. With no other overrides, how many replicas are rendered?

- A. 6
- B. 1
- C. 2
- D. 4

<details><summary>Answer and explanation</summary>

**D**

For the same key, the last values file wins. Replica counts are scalar values and do not add up.

</details>

### 38. Only production needs a patch to a shared Deployment. The file `overlays/prod/kustomization.yaml` references both the base and the patch. Which source path should the Application use?

- A. `overlays/prod`
- B. `base`
- C. `overlays/prod/patch.yaml`
- D. `overlays/prod/kustomization.yaml`

<details><summary>Answer and explanation</summary>

**A**

Kustomize reads the configuration in the selected directory. Pointing directly to the base omits the production patch.

</details>

### 39. Applications in a project may fetch manifests only from approved Git repositories. Which AppProject field holds the allowlist?

- A. `spec.roles`
- B. `spec.sourceRepos`
- C. `spec.clusterResourceWhitelist`
- D. `spec.destinations`

<details><summary>Answer and explanation</summary>

**B**

Source repositories govern where manifests come from. Destinations govern which clusters and namespaces can receive them.

</details>

### 40. In the same sync phase, a ConfigMap has the `argocd.argoproj.io/sync-wave` annotation set to `"-1"`. A Deployment has no wave annotation. Which resource is applied first?

- A. ConfigMap
- B. Whichever resource was edited first in Git
- C. Deployment
- D. Both in the same wave

<details><summary>Answer and explanation</summary>

**A**

An unannotated resource belongs to wave zero. Within a phase, lower waves run first, so minus one precedes zero.

</details>

### 41. A database migration Job must succeed before new application resources are applied during a full sync. Which hook should run the Job?

- A. `PreSync`
- B. `SyncFail`
- C. `PostSync`
- D. `PostDelete`

<details><summary>Answer and explanation</summary>

**A**

PreSync hooks run before regular resources are applied. A failed migration stops the sync.

</details>

### 42. Automated sync is off. An operator has reviewed the changes for `shop`. Which command applies the desired state to the cluster?

- A. `argocd app diff shop`
- B. `argocd app history shop`
- C. `argocd app sync shop`
- D. `argocd app get shop --refresh`

<details><summary>Answer and explanation</summary>

**C**

The `sync` command requests a sync. With automated sync disabled, `--refresh` updates the comparison without applying changes.

</details>

## Argo Rollouts

### 43. A team is replacing a Deployment to shift traffic incrementally with approval gates. Which resource holds both the Pod template and the progressive delivery strategy?

- A. `Application`
- B. `ReplicaSet`
- C. `Rollout`
- D. `AnalysisRun`

<details><summary>Answer and explanation</summary>

**C**

The Rollouts controller creates ReplicaSets from the Pod template and manages the transition according to the strategy.

</details>

### 44. A service should send 5% of live requests to a new version and increase that share to 25% after checking errors. Which strategy fits?

- A. Mirroring copies of requests to the new version
- B. Canary delivery with a traffic router
- C. Blue-green delivery with one active Service switch
- D. Replacing all old Pods before starting new ones

<details><summary>Answer and explanation</summary>

**B**

Canary weights control which version serves users. Mirrored requests are copies whose responses do not reach the user.

</details>

### 45. A basic canary has ten replicas and no traffic router. Once the rollout settles at `setWeight: 30`, how many Pods run the new version?

- A. 1
- B. 3
- C. 7
- D. 10

<details><summary>Answer and explanation</summary>

**B**

Without a router the controller approximates weight with replica counts. Three of ten Pods do not guarantee exactly 30% of requests.

</details>

### 46. Canary steps are `setWeight: 20`, `pause: {}` and `setWeight: 50`. What happens at the second step without operator intervention?

- A. It reverts immediately to the stable version
- B. It moves straight to 50%
- C. It moves to 50% after a default 30 seconds
- D. It waits at 20%

<details><summary>Answer and explanation</summary>

**D**

An empty pause waits for manual promotion. A duration would let the rollout advance automatically.

</details>

### 47. During a blue-green update, users should keep seeing the current version while QA tests the new one. Which field names the Service for QA traffic?

- A. `previewService`
- B. `activeService`
- C. `stableService`
- D. `canaryService`

<details><summary>Answer and explanation</summary>

**A**

The preview Service targets the new ReplicaSet. The active Service stays on the previous version until promotion.

</details>

### 48. A blue-green rollout needs operator approval before switching the active Service even when the new version is ready. No promotion timer is set. Which setting enforces this?

- A. `scaleDownDelaySeconds: 60`
- B. `autoPromotionEnabled: true`
- C. `previewReplicaCount: 1`
- D. `autoPromotionEnabled: false`

<details><summary>Answer and explanation</summary>

**D**

Disabling automatic promotion creates a gate before switching. The scale-down delay keeps the previous ReplicaSet available after the switch.

</details>

### 49. Several Rollouts in one namespace share a Prometheus query and success criteria. Which namespaced resource should define the reusable analysis?

- A. `Experiment`
- B. `AnalysisRun`
- C. `ClusterAnalysisTemplate`
- D. `AnalysisTemplate`

<details><summary>Answer and explanation</summary>

**D**

An AnalysisTemplate defines metrics and criteria within a namespace. A ClusterAnalysisTemplate supports reuse across namespaces.

</details>

### 50. Yesterday's analysis failed. Assuming the execution record still exists, which resource contains the measurements and final verdict?

- A. `AnalysisRun`
- B. `AnalysisTemplate`
- C. `Service`
- D. `ClusterAnalysisTemplate`

<details><summary>Answer and explanation</summary>

**A**

The AnalysisRun status records results from a particular execution. Its template describes how to take and evaluate measurements.

</details>

### 51. A latency check must pass before the next increase in canary traffic. Where should the analysis run?

- A. An `analysis` step just before the next `setWeight`
- B. A separate AnalysisRun after promotion
- C. Blue-green `postPromotionAnalysis`
- D. Background analysis on the canary strategy

<details><summary>Answer and explanation</summary>

**A**

An inline analysis step blocks progression pending its result. Background analysis runs alongside the rollout steps.

</details>

### 52. A Prometheus query returns success ratios from zero to one. Which `successCondition` accepts a first result of at least 99%?

- A. `result[0] >= 0.99`
- B. `result[0] <= 0.01`
- C. `result[0] > 0.99`
- D. `result[0] >= 99`

<details><summary>Answer and explanation</summary>

**A**

The ratio for 99% is 0.99. The inclusive comparison also accepts the boundary value.

</details>

### 53. Testing uncovers a defect in an ongoing canary. Which command aborts the update and restores traffic to the stable version?

- A. `kubectl argo rollouts pause shop`
- B. `kubectl argo rollouts abort shop`
- C. `kubectl argo rollouts promote shop`
- D. `kubectl argo rollouts retry rollout shop`

<details><summary>Answer and explanation</summary>

**B**

The `abort` command restores traffic to the stable version and leaves the image in the Rollout spec unchanged. The `pause` command holds the current step.

</details>

## Argo Events

### 54. An external system posts orders over HTTP. Which resource defines the listening path and port and converts requests into events?

- A. `Workflow`
- B. `EventSource`
- C. `Sensor`
- D. `EventBus`

<details><summary>Answer and explanation</summary>

**B**

A webhook EventSource accepts requests, converts them to CloudEvents and publishes them to the EventBus.

</details>

### 55. Several Sensors subscribe to events published by one EventSource. Which component transports the events between them?

- A. `EventBus`
- B. `Trigger`
- C. `WorkflowTemplate`
- D. `ServiceAccount`

<details><summary>Answer and explanation</summary>

**A**

The EventBus connects publishers to subscribers. Each Sensor evaluates the events it receives to decide when to act.

</details>

### 56. Deployment requires both a completed image build event and a passed security check event. Which resource defines the dependencies and the trigger?

- A. `CronWorkflow`
- B. `EventBus`
- C. `Sensor`
- D. `EventSource`

<details><summary>Answer and explanation</summary>

**C**

A Sensor declares required events and fires triggers when conditions are met. The EventBus handles transport.

</details>

### 57. An EventSource named `orders` defines `created` for new orders and `cancelled` for cancellations. Which value of `eventName` makes the Sensor subscribe only to new orders?

- A. `created`
- B. `orders.created`
- C. `orders`
- D. `cancelled`

<details><summary>Answer and explanation</summary>

**A**

Set `eventSourceName` to the resource name, `orders`. The `eventName` field selects one event defined by that resource.

</details>

### 58. A Sensor should accept a webhook only when the body field `branch` equals `main`. Which dependency filter fits?

- A. A context filter on the CloudEvents `source`
- B. A time filter on the event timestamp
- C. A data filter on `body.branch`
- D. A context filter on the CloudEvents `id`

<details><summary>Answer and explanation</summary>

**C**

The webhook body is part of event data. Context filters inspect metadata such as the event identifier.

</details>

### 59. Each upload should submit a new Workflow from an existing WorkflowTemplate. Which Sensor trigger type directly supports Argo Workflow submission operations?

- A. `log`
- B. `argoWorkflow`
- C. `kafka`
- D. `http`

<details><summary>Answer and explanation</summary>

**B**

The Argo Workflow trigger supports submission. A log trigger can show the event without launching a Workflow.

</details>

### 60. A Sensor receives an event, but the Kubernetes API returns `Forbidden` when it tries to create a Workflow. The error names the Sensor's service account. Which permission should be checked first?

- A. `update` on `eventsources`
- B. `get` on `pods` in the target namespace
- C. `list` on `sensors`
- D. `create` on `workflows` in the target namespace

<details><summary>Answer and explanation</summary>

**D**

The API denied a request to create a Workflow. First check whether the Sensor’s service account has the `create` verb on `workflows` in the target namespace.

</details>

## References

- **1–22**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Steps](https://argo-workflows.readthedocs.io/en/latest/walk-through/steps/), [Output Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/output-parameters/), [Exit Handlers](https://argo-workflows.readthedocs.io/en/latest/walk-through/exit-handlers/)
- **23–42**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)
- **43–53**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/)
- **54–60**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Webhooks](https://argoproj.github.io/argo-events/eventsources/setup/webhook/)

## Answer key

<details><summary>Show the answer key</summary>

| No. | Answer | No. | Answer | No. | Answer | No. | Answer | No. | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 13 | D | 25 | B | 37 | D | 49 | D |
| 2 | B | 14 | C | 26 | D | 38 | A | 50 | A |
| 3 | D | 15 | C | 27 | B | 39 | B | 51 | A |
| 4 | B | 16 | A | 28 | A | 40 | A | 52 | A |
| 5 | D | 17 | B | 29 | C | 41 | A | 53 | B |
| 6 | B | 18 | C | 30 | C | 42 | C | 54 | B |
| 7 | D | 19 | D | 31 | D | 43 | C | 55 | A |
| 8 | C | 20 | A | 32 | A | 44 | B | 56 | C |
| 9 | B | 21 | B | 33 | C | 45 | B | 57 | A |
| 10 | C | 22 | D | 34 | C | 46 | D | 58 | C |
| 11 | A | 23 | D | 35 | A | 47 | A | 59 | B |
| 12 | D | 24 | C | 36 | C | 48 | D | 60 | D |

</details>
