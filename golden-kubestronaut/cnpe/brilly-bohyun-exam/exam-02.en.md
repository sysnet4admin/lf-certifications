# CNPE Practice Exam 02

[한국어](exam-02.ko.md)

> These original, AI-assisted exercises were written for this unofficial practice exam using the public exam scope. This material follows the repository [LICENSE](../../../LICENSE).

This Certified Cloud Native Platform Engineer (CNPE) practice exam has 15 hands-on tasks. Allow 120 minutes and award the listed points when each task meets its **verification criteria**.

Assume the existing resources and namespaces named in each task are available. The working namespace is `exam` unless stated otherwise. Flux, Argo Rollouts, Crossplane v2, OpenCost, and Prometheus are installed.

[Linux Foundation exam domains](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineer-cnpe/), [Official exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-cnpe)

| Domain | Official weight | Tasks | Points |
|---|---:|---:|---:|
| Platform Architecture and Infrastructure | 15% | 1–2 | 15 |
| GitOps and Continuous Delivery | 25% | 3–6 | 25 |
| Platform APIs and Self-Service Capabilities | 25% | 7–10 | 25 |
| Observability and Operations | 20% | 11–13 | 20 |
| Security and Policy Enforcement | 15% | 14–15 | 15 |
| **Total** | **100%** | **15** | **100** |

## Platform Architecture and Infrastructure

### 1. Query OpenCost allocations and right-size requests (7 points)

The OpenCost API is available at `http://127.0.0.1:9003` on the working host. Aggregate the last seven days of allocation costs by namespace. Save one object with `tenant`’s `cpuCost`, `ramCost`, and `totalCost` to `/tmp/cnpe-02-tenant-cost.json`. Deployment `invoice` in `tenant` requests `1000m` CPU and `512Mi` memory per replica. Last week’s p95 usage was `120m` and `190Mi`. Apply the team’s headroom targets of `180m` CPU and `256Mi` memory. Retain two replicas and the `768Mi` memory limit.

**Verification** The file contains one object with the three cost fields for `tenant` from an API response grouped by namespace over seven days. The Deployment matches the requested resource settings, and two replicas are Ready.

<details><summary>Sample solution</summary>

Query OpenCost `/allocation` with `window=7d` and `aggregate=namespace`. Use the supplied p95 usage and team headroom to choose requests. [OpenCost Allocation API](https://opencost.io/docs/integrations/api/#allocation-api)

```bash
allocation=$(curl -fsSG http://127.0.0.1:9003/allocation   --data-urlencode 'window=7d'   --data-urlencode 'aggregate=namespace')
jq -e '
  [.data[] | .tenant // empty]
  | if length == 1 then
      .[0] | {cpuCost, ramCost, totalCost}
    else
      error("expected one tenant allocation")
    end
' > /tmp/cnpe-02-tenant-cost.json <<< "$allocation"
kubectl -n tenant set resources deploy/invoice --requests=cpu=180m,memory=256Mi --limits=memory=768Mi
kubectl -n tenant rollout status deploy/invoice
kubectl -n tenant get deploy invoice -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
```

</details>

### 2. Protect availability during voluntary disruptions (8 points)

Create PodDisruptionBudget `gateway` in `tenant` so at least two of the Deployment's three replicas remain available during voluntary disruptions. Match the existing Deployment's Pods.

**Verification** When all three Pods are Ready, the PDB reports three expected Pods and one allowed disruption.

<details><summary>Sample solution</summary>

`minAvailable: 2` controls voluntary disruptions through the Eviction API.

```bash
kubectl -n tenant rollout status deploy/gateway
kubectl apply -f - <<'YAML'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: gateway, namespace: tenant}
spec:
  minAvailable: 2
  selector:
    matchLabels: {app: gateway}
YAML
kubectl -n tenant get pdb gateway
```

</details>

## GitOps and Continuous Delivery

### 3. Register a Flux Git source (6 points)

Create GitRepository `platform` in `flux-system`. The repository `http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git` has `main` and `release` branches. Reconcile `main` at 30-second intervals.

**Verification** The GitRepository is Ready and its artifact revision refers to branch `main`.

<details><summary>Sample solution</summary>

Source Controller publishes a snapshot of the Git branch as an artifact.

```bash
kubectl apply -f - <<'YAML'
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata: {name: platform, namespace: flux-system}
spec:
  interval: 30s
  url: http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git
  ref: {branch: main}
YAML
kubectl -n flux-system wait gitrepository/platform --for=condition=Ready --timeout=120s
kubectl -n flux-system get gitrepository platform -o jsonpath='{.status.artifact.revision}{"\n"}'
```

</details>

### 4. Order infrastructure and application reconciliation (6 points)

Using task 3's GitRepository, create Kustomizations `platform-infra` and `platform-apps` in `flux-system`. Use paths `./infra` and `./apps` respectively, both targeting `exam` at 30-second intervals with pruning. Apply apps after infrastructure is Ready.

**Verification** Both objects become Ready and the apps object references the infrastructure dependency. ConfigMaps `platform-settings`, `release-settings`, and `retired-settings` exist in `exam`.

<details><summary>Sample solution</summary>

`dependsOn` tells Flux to wait for the prerequisite Kustomization's Ready condition.

```bash
kubectl apply -f - <<'YAML'
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata: {name: platform-infra, namespace: flux-system}
spec:
  interval: 30s
  path: ./infra
  prune: true
  targetNamespace: exam
  sourceRef: {kind: GitRepository, name: platform}
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata: {name: platform-apps, namespace: flux-system}
spec:
  interval: 30s
  path: ./apps
  prune: true
  targetNamespace: exam
  sourceRef: {kind: GitRepository, name: platform}
  dependsOn:
    - {name: platform-infra}
YAML
kubectl -n flux-system wait kustomizations/platform-infra kustomizations/platform-apps --for=condition=Ready --timeout=150s
kubectl get cm platform-settings release-settings retired-settings
```

</details>

### 5. Promote the release branch and prune retired resources (6 points)

Observe the three ConfigMaps from task 4. Git branch `release` sets `release-settings.data.track` to `release` and omits the declaration for `retired-settings`. Promote GitRepository `platform` and let Flux reconcile both changes.

**Verification** The artifact revision is on `release`, and `release-settings.data.track` is `release`. `retired-settings` is removed and `platform-settings` remains.

<details><summary>Sample solution</summary>

Changing the source causes the Kustomizations to apply the new artifact. Pruning removes the managed object absent from the new branch.

```bash
kubectl -n flux-system patch gitrepository platform --type=merge -p '{"spec":{"ref":{"branch":"release"}}}'
kubectl wait cm/release-settings --for=jsonpath='{.data.track}'=release --timeout=150s
kubectl wait cm/retired-settings --for=delete --timeout=150s
kubectl -n flux-system get gitrepository platform
kubectl get cm platform-settings
```

</details>

### 6. Canary rollout with an approval checkpoint (7 points)

Create Rollout `recommendations` with four replicas, label `app: recommendations`, and image `nginx:1.28-alpine`. Deploy the initial revision. For subsequent revisions, configure a 25% canary followed by an indefinite pause. Add annotation `release: candidate` to the Pod template to trigger the update. Use the default replica-based strategy.

**Verification** The Rollout is Paused and the canary ReplicaSet has one Ready replica.

<details><summary>Sample solution</summary>

Without a traffic router, Rollouts implements the weight through replica counts. A 25% canary for four replicas uses one replica.

```bash
kubectl apply -f - <<'YAML'
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: {name: recommendations, namespace: exam}
spec:
  replicas: 4
  selector:
    matchLabels: {app: recommendations}
  template:
    metadata:
      labels: {app: recommendations}
    spec:
      containers:
        - {name: nginx, image: 'nginx:1.28-alpine'}
  strategy:
    canary:
      steps:
        - setWeight: 25
        - pause: {}
YAML
kubectl wait rollout/recommendations --for=jsonpath='{.status.phase}'=Healthy --timeout=150s
kubectl patch rollout recommendations --type=merge -p '{"spec":{"template":{"metadata":{"annotations":{"release":"candidate"}}}}}'
kubectl wait rollout/recommendations --for=jsonpath='{.status.phase}'=Paused --timeout=150s
kubectl get rs -l app=recommendations
```

</details>

## Platform APIs and Self-Service Capabilities

### 7. Define a Crossplane self-service API (6 points)

Create Crossplane v2 XRD `workspaces.platform.example.org`. Kind `Workspace` is namespaced. Serve `v1alpha1` and make it referenceable by Compositions. Require `spec.tier` with values `dev` or `prod`. Set default Composition `workspace-settings`.

**Verification** The `Workspace` API is discoverable, and a server-side dry run with tier `gold` is rejected.

<details><summary>Sample solution</summary>

The definition is cluster-scoped. Its generated Workspace API uses the `Namespaced` scope.

```bash
kubectl apply -f - <<'YAML'
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata: {name: workspaces.platform.example.org}
spec:
  group: platform.example.org
  scope: Namespaced
  names: {kind: Workspace, plural: workspaces}
  defaultCompositionRef: {name: workspace-settings}
  versions:
    - name: v1alpha1
      served: true
      referenceable: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [tier]
              properties:
                tier: {type: string, enum: [dev, prod]}
YAML
kubectl wait crd/workspaces.platform.example.org --for=create --timeout=120s
kubectl wait crd/workspaces.platform.example.org --for=condition=Established --timeout=120s
kubectl api-resources --api-group=platform.example.org
kubectl create --dry-run=server -f - <<'YAML'
apiVersion: platform.example.org/v1alpha1
kind: Workspace
metadata: {name: invalid-check, namespace: exam}
spec: {tier: gold}
YAML
```

</details>

### 8. Compose settings from a request (6 points)

Create Composition `workspace-settings` for task 7's Workspace. Use the installed `function-patch-and-transform` to produce ConfigMap `<XR name>-settings` in the XR's namespace and populate `data.tier` from `spec.tier`.

**Verification** The pipeline uses the specified Function. The ConfigMap created by task 9 has the correct name, namespace, and tier.

<details><summary>Sample solution</summary>

ConfigMaps have no Ready condition. This exercise uses `readinessChecks: [{type: None}]` for the composed resource.

```bash
kubectl apply -f - <<'YAML'
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata: {name: workspace-settings}
spec:
  compositeTypeRef: {apiVersion: platform.example.org/v1alpha1, kind: Workspace}
  mode: Pipeline
  pipeline:
    - step: settings
      functionRef: {name: function-patch-and-transform}
      input:
        apiVersion: pt.fn.crossplane.io/v1beta1
        kind: Resources
        resources:
          - name: settings
            base:
              apiVersion: v1
              kind: ConfigMap
            readinessChecks:
              - {type: None}
            patches:
              - type: FromCompositeFieldPath
                fromFieldPath: metadata.name
                toFieldPath: metadata.name
                transforms:
                  - type: string
                    string: {type: Format, fmt: '%s-settings'}
              - {type: FromCompositeFieldPath, fromFieldPath: metadata.namespace, toFieldPath: metadata.namespace}
              - {type: FromCompositeFieldPath, fromFieldPath: spec.tier, toFieldPath: data.tier}
YAML
kubectl get composition workspace-settings
```

</details>

### 9. Submit and update a tenant Workspace (6 points)

Use tasks 7–8. Give ServiceAccount `workspace-client` create, get, and patch access to Workspaces in `tenant`. As that account, create Workspace `analytics` at tier `dev`. After observing the composed resource, patch the request to tier `prod`.

**Verification** `analytics` is Ready and `tenant/analytics-settings` moves from `dev` to `prod`. The service account lacks ConfigMap write access.

<details><summary>Sample solution</summary>

The caller changes the XR declaration. Crossplane reconciles the derived settings.

```bash
kubectl -n tenant create role workspace-client --verb=create,get,patch --resource=workspaces.platform.example.org
kubectl -n tenant create rolebinding workspace-client --role=workspace-client --serviceaccount=tenant:workspace-client
actor=system:serviceaccount:tenant:workspace-client
kubectl --as="$actor" create -f - <<'YAML'
apiVersion: platform.example.org/v1alpha1
kind: Workspace
metadata: {name: analytics, namespace: tenant}
spec: {tier: dev}
YAML
kubectl -n tenant wait workspace/analytics --for=condition=Ready --timeout=120s
kubectl -n tenant get cm analytics-settings -o jsonpath='{.data.tier}{"\n"}'
kubectl -n tenant --as="$actor" patch workspace analytics --type=merge -p '{"spec":{"tier":"prod"}}'
kubectl -n tenant wait cm/analytics-settings --for=jsonpath='{.data.tier}'=prod --timeout=120s
kubectl -n tenant auth can-i patch configmaps --as="$actor"
```

</details>

### 10. Extend the Composition for an existing request (7 points)

After task 9, extend the Composition with a second ConfigMap named `<XR name>-support`. Keep the settings ConfigMap. Place the new ConfigMap in the XR's namespace with `data.channel` set to `platform-help`.

**Verification** `tenant/analytics-support` appears without recreating the XR. `analytics-settings` still has tier `prod`.

<details><summary>Sample solution</summary>

An XR with the automatic CompositionRevision policy follows Composition updates. Keep the original composed resource key in the pipeline input.

```bash
kubectl patch composition workspace-settings --type=json --patch '[
  {"op":"add","path":"/spec/pipeline/0/input/resources/-","value":{
    "name":"support","base":{"apiVersion":"v1","kind":"ConfigMap","data":{"channel":"platform-help"}},
    "readinessChecks":[{"type":"None"}],
    "patches":[
      {"type":"FromCompositeFieldPath","fromFieldPath":"metadata.name","toFieldPath":"metadata.name",
       "transforms":[{"type":"string","string":{"type":"Format","fmt":"%s-support"}}]},
      {"type":"FromCompositeFieldPath","fromFieldPath":"metadata.namespace","toFieldPath":"metadata.namespace"}
    ]
  }}
]'
kubectl -n tenant wait --for=create cm/analytics-support --timeout=150s
kubectl -n tenant get cm analytics-support analytics-settings -o yaml
```

</details>

## Observability and Operations

### 11. Record the deployment success ratio (6 points)

Prometheus in `cnpe-system` scrapes `platform_deployments_total{result="success"}` with value 18 and `platform_deployments_total{result="failed"}` with value 2. Add recording rule `platform:deployment_success:ratio` to ConfigMap `rules`, dividing cumulative successes by the total across both results. Prometheus loads the `*.yml` keys as rule files.

**Verification** The recorded series returns a single value of `0.9`.

<details><summary>Sample solution</summary>

The fixture contains 18 successes and two failures. The sums remove labels so the two aggregate series can be divided.

```bash
kubectl -n cnpe-system patch cm rules --type=merge -p '{"data":{"rules.yml":"groups:\n  - name: delivery\n    rules:\n      - record: platform:deployment_success:ratio\n        expr: sum(platform_deployments_total{result=\"success\"}) / sum(platform_deployments_total)\n"}}'
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=platform:deployment_success:ratio'
```

</details>

### 12. Alert on sustained queue backlog (7 points)

`platform_queue_depth` reports 12 for queue `invoices` and 2 for `reports`. Add Prometheus alert `PlatformQueueBacklog` with `severity=warning` after the depth stays above 10 for 15 seconds. Preserve task 11’s recording rule.

**Verification** Only the `invoices` queue is firing. The `reports` queue is absent from the alert and the recording rule still exists.

<details><summary>Sample solution</summary>

`for` requires the condition to persist before firing. Inspect alert state in Prometheus.

```bash
kubectl -n cnpe-system patch cm rules --type=merge --patch-file /dev/stdin <<'YAML'
data:
  queue.yml: |
    groups:
      - name: queue
        rules:
          - alert: PlatformQueueBacklog
            expr: platform_queue_depth > 10
            for: 15s
            labels:
              severity: warning
YAML
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsS http://127.0.0.1:9090/api/v1/alerts
```

</details>

### 13. Recover scheduling and a stale service address (7 points)

Deployment `report-indexer` in `exam` is Pending and its scheduler events show `Insufficient memory`. It currently requests `100m` CPU and `64Gi` of memory. Preserve the CPU request and reduce the memory request to `192Mi`. Deployment `reconcile-worker` in the same namespace makes an HTTP request to `REPORTS_URL` during startup. Its logs show a lookup failure for `report-cache.batch.svc.cluster.local`. The environment variable comes from the matching key in Secret `reporting-connection`. The working backend is Service `reports-api` in namespace `data-services`, serving `/` on port 80. Restore the connection while preserving other Secret keys and the Deployment’s Secret reference.

**Verification** Both Deployments become Available and the new worker logs `reports endpoint reachable`. The Secret URL points to the new Service and the other keys remain intact.

<details><summary>Sample solution</summary>

Adjust the memory request the scheduler uses. Patch the single Secret key and restart the worker so the replacement Pods read the updated environment variable.

```bash
kubectl -n exam describe pod -l app=report-indexer
kubectl -n exam logs deploy/reconcile-worker --previous || kubectl -n exam logs deploy/reconcile-worker
kubectl -n exam set resources deploy/report-indexer --requests=cpu=100m,memory=192Mi
kubectl -n exam patch secret reporting-connection --type=merge --patch-file /dev/stdin <<'YAML'
stringData:
  REPORTS_URL: http://reports-api.data-services.svc.cluster.local:80/
YAML
kubectl -n exam rollout restart deploy/reconcile-worker
kubectl -n exam rollout status deploy/report-indexer --timeout=120s
kubectl -n exam rollout status deploy/reconcile-worker --timeout=120s
worker_pod=$(kubectl -n exam get pods -l app=reconcile-worker \
  --sort-by=.metadata.creationTimestamp -o name | tail -1)
kubectl -n exam logs "$worker_pod"
```

</details>

## Security and Policy Enforcement

### 14. Enforce Restricted Pod Security (7 points)

Enforce the Kubernetes Restricted Pod Security profile in `policy-lab`, pinning the policy version to `v1.36`. Verify that a default BusyBox Pod is rejected and a compliant Pod using the same image passes a server-side dry run.

**Verification** The two enforcement labels are correct, and the noncompliant and compliant requests are denied and allowed respectively.

<details><summary>Sample solution</summary>

Set the UID, seccomp profile, privilege escalation setting, and capability drops required for the Restricted profile.

```bash
kubectl label ns policy-lab pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.36
kubectl -n policy-lab run noncompliant --image=busybox:1.37 --dry-run=server
kubectl create --dry-run=server -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata: {name: compliant, namespace: policy-lab}
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: busybox
      image: busybox:1.37
      command: [sleep, "60"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities: {drop: [ALL]}
YAML
```

</details>

### 15. Remove Secret access from the observer account (8 points)

ServiceAccount `observer` in `exam` uses Role `observer` through RoleBinding `observer`. The Role currently grants get, list, and watch for Pods and Secrets. Preserve the existing binding and Pod permissions while removing Secret access.

**Verification** The account can read and watch Pods. Getting and listing Secrets are denied.

<details><summary>Sample solution</summary>

Narrow the rules in the bound Role to keep the service account and binding intact.

```bash
kubectl patch role observer --type=merge -p '{"rules":[{"apiGroups":[""],"resources":["pods"],"verbs":["get","list","watch"]}]}'
actor=system:serviceaccount:exam:observer
kubectl auth can-i get pods --as="$actor"
kubectl auth can-i list pods --as="$actor"
kubectl auth can-i watch pods --as="$actor"
kubectl auth can-i get secrets --as="$actor"
kubectl auth can-i list secrets --as="$actor"
```

</details>
