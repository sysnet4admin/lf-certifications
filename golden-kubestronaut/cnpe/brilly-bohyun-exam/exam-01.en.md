# CNPE Practice Exam 01

[한국어](exam-01.ko.md)

> These original, AI-assisted exercises were written for this unofficial practice exam using the public exam scope. This material follows the repository [LICENSE](../../../LICENSE).

This Certified Cloud Native Platform Engineer (CNPE) practice exam has 15 hands-on tasks. Allow 120 minutes and award the listed points when each task meets its **verification criteria**.

Assume the existing resources and namespaces named in each task are available. The working namespace is `exam` unless stated otherwise. Argo CD, Argo Rollouts, Argo Workflows, and Prometheus are installed.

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

### 1. Tenant defaults and resource ceilings (7 points)

In `tenant`, set per-container default requests to `100m` CPU and `64Mi` memory, and default limits to `500m` CPU and `256Mi` memory. Cap aggregate requests at `1` CPU and `512Mi` memory, and cap Pods at 6. Name the resources `tenant-defaults` and `tenant-budget`.

**Verification** The two resources contain all four defaults and three ceilings. A server-side dry run of a Pod without resource settings fills in the defaults.

<details><summary>Sample solution</summary>

Use a LimitRange for per-container defaults and a ResourceQuota for namespace totals.

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-defaults
  namespace: tenant
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 100m, memory: 64Mi}
      default: {cpu: 500m, memory: 256Mi}
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-budget
  namespace: tenant
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 512Mi
    pods: "6"
YAML
kubectl -n tenant run defaults-check --image=busybox:1.37 --dry-run=server -o yaml
```

</details>

### 2. Persistent notebook storage (8 points)

Mount the `1Gi` `ReadWriteOnce` PVC `notebook-data` from the default StorageClass at `/data` in the `nginx` container of Deployment `notebook`. Write `cnpe` to `/data/proof` and restart the Deployment.

**Verification** The claim is `Bound`, and reading `/data/proof` from the replacement Pod returns `cnpe`.

<details><summary>Sample solution</summary>

Attach the claim to the Pod template so the replacement Pod uses the same volume.

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: notebook-data, namespace: exam}
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
YAML
kubectl patch deploy notebook --type=strategic -p '{
  "spec":{"template":{"spec":{
    "containers":[{"name":"nginx","volumeMounts":[{"name":"data","mountPath":"/data"}]}],
    "volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"notebook-data"}}]
  }}}}'
kubectl rollout status deploy/notebook
kubectl exec deploy/notebook -- sh -c 'echo cnpe > /data/proof'
kubectl rollout restart deploy/notebook
kubectl rollout status deploy/notebook
kubectl exec deploy/notebook -- cat /data/proof
```

</details>

## GitOps and Continuous Delivery

### 3. Argo CD automated sync (6 points)

The `default` AppProject in `argocd` allows deployments to `exam` in the local cluster. Create Application `catalog` to deploy path `argo` on branch `main` of `http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git` to `exam`. This path declares ConfigMap `catalog` with `data.track=main`. Enable automated sync, drift correction, and pruning.

**Verification** The Application is `Synced` with pruning enabled. If `data.track` on ConfigMap `catalog` is changed, the controller restores it to `main`.

<details><summary>Sample solution</summary>

`selfHeal` corrects drift without a Git change. `prune` removes managed resources deleted from Git.

```bash
kubectl apply -f - <<'YAML'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: {name: catalog, namespace: argocd}
spec:
  project: default
  source:
    repoURL: http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git
    targetRevision: main
    path: argo
  destination:
    server: https://kubernetes.default.svc
    namespace: exam
  syncPolicy:
    automated: {prune: true, selfHeal: true}
YAML
kubectl -n argocd wait application/catalog --for=jsonpath='{.status.sync.status}'=Synced --timeout=120s
kubectl patch cm catalog --type=merge -p '{"data":{"track":"drift"}}'
kubectl wait cm/catalog --for=jsonpath='{.data.track}'=main --timeout=120s
kubectl -n argocd wait application/catalog --for=jsonpath='{.status.sync.status}'=Synced --timeout=120s
```

</details>

### 4. Argo CD project boundaries (6 points)

Create AppProject `stage-delivery` in `argocd`. Allow only the Git repository from task 3 and only the local cluster's `stage` namespace. Allow the namespaced kinds Deployment, Service, and ConfigMap. Deny cluster-scoped resources. Leave the Application from task 3 on its existing project.

**Verification** The AppProject has one allowed source and one allowed destination. Its resource-kind allowlist matches the requirements.

<details><summary>Sample solution</summary>

Declare destination and kind permissions in the AppProject. Service and ConfigMap belong to the core API group.

```bash
kubectl apply -f - <<'YAML'
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata: {name: stage-delivery, namespace: argocd}
spec:
  sourceRepos: [http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git]
  destinations:
    - {server: 'https://kubernetes.default.svc', namespace: stage}
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - {group: apps, kind: Deployment}
    - {group: "", kind: Service}
    - {group: "", kind: ConfigMap}
YAML
kubectl -n argocd get appproject stage-delivery -o yaml
```

</details>

### 5. Blue/green rollout with manual approval (6 points)

Services `preview-active` and `preview-candidate` already exist and select `app: preview`. Create Rollout `preview` using both Services. Deploy the initial revision with label `app: preview`, image `nginx:1.28-alpine`, and two replicas. Then add the annotation `release: candidate` to the Pod template to start a new revision. Leave it awaiting approval.

**Verification** The active and preview Service selectors have different `rollouts-pod-template-hash` values, and the Rollout has a pause reason.

<details><summary>Sample solution</summary>

Change the template after the initial deployment to create a second revision. `autoPromotionEnabled: false` holds the new revision on the preview Service.

```bash
kubectl apply -f - <<'YAML'
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: {name: preview, namespace: exam}
spec:
  replicas: 2
  selector:
    matchLabels: {app: preview}
  template:
    metadata:
      labels: {app: preview}
    spec:
      containers:
        - {name: nginx, image: 'nginx:1.28-alpine'}
  strategy:
    blueGreen:
      activeService: preview-active
      previewService: preview-candidate
      autoPromotionEnabled: false
YAML
kubectl wait rollout/preview --for=jsonpath='{.status.phase}'=Healthy --timeout=120s
kubectl patch rollout preview --type=merge -p '{"spec":{"template":{"metadata":{"annotations":{"release":"candidate"}}}}}'
kubectl wait rollout/preview --for=jsonpath='{.status.phase}'=Paused --timeout=120s
kubectl get svc preview-active preview-candidate -o custom-columns='NAME:.metadata.name,HASH:.spec.selector.rollouts-pod-template-hash'
```

</details>

### 6. Kustomize staging overlay (7 points)

Under `/tmp/cnpe-01-kustomize`, write a Kustomize base containing Deployment `api` and a `stage` overlay. The base uses selector `app: api`, image `nginx:1.28-alpine`, and one replica. Deploy the overlay to `stage` as `stage-api` with two replicas and add `tier: staging` to its Pods.

**Verification** Both directories render with `kubectl kustomize`. Two `stage-api` Pods are Ready, and the base has no staging settings.

<details><summary>Sample solution</summary>

`labels.includeTemplates` adds the environment label to the Pods while preserving the existing Deployment selector.

```bash
work=/tmp/cnpe-01-kustomize
mkdir -p "$work"/{base,stage}
cat > "$work/base/kustomization.yaml" <<'YAML'
resources: [deployment.yaml]
YAML
cat > "$work/base/deployment.yaml" <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata: {name: api}
spec:
  replicas: 1
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
        - {name: nginx, image: 'nginx:1.28-alpine'}
YAML
cat > "$work/stage/kustomization.yaml" <<'YAML'
resources: [../base]
namespace: stage
namePrefix: stage-
replicas:
  - {name: api, count: 2}
labels:
  - pairs: {tier: staging}
    includeTemplates: true
YAML
kubectl apply -k "$work/stage"
kubectl -n stage rollout status deploy/stage-api
```

</details>

## Platform APIs and Self-Service Capabilities

### 7. Queue request API (6 points)

Create namespaced CRD `queuerequests.platform.example.org` for `platform.example.org/v1` and kind `QueueRequest`. Require `spec`, `spec.team`, and `spec.plan`. Reject empty teams and allow only `standard` or `burst` for `plan`.

**Verification** The CRD becomes `Established`. The API server reports a schema error for an invalid plan or an empty team.

<details><summary>Sample solution</summary>

The root schema also needs `required: [spec]` so a request that omits the entire spec fails validation.

```bash
kubectl apply -f - <<'YAML'
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: {name: queuerequests.platform.example.org}
spec:
  group: platform.example.org
  scope: Namespaced
  names: {plural: queuerequests, singular: queuerequest, kind: QueueRequest}
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          required: [spec]
          properties:
            spec:
              type: object
              required: [team, plan]
              properties:
                team: {type: string, minLength: 1}
                plan: {type: string, enum: [standard, burst]}
YAML
kubectl wait crd/queuerequests.platform.example.org --for=condition=Established
kubectl create --dry-run=server -f - <<'YAML'
apiVersion: platform.example.org/v1
kind: QueueRequest
metadata: {name: invalid-check, namespace: exam}
spec: {team: finance, plan: platinum}
YAML
```

</details>

### 8. Self-service request submission (6 points)

Use the API from task 7. Give ServiceAccount `queue-portal` permission to create and get individual QueueRequests in `tenant`. As that account, create `invoice-queue` with team `finance` and plan `standard`.

**Verification** The request exists. The service account can create and get requests in `tenant`. Deletion and creation in `exam` are denied.

<details><summary>Sample solution</summary>

A namespaced Role confines the portal to the tenant. The exercise verifies request submission through the API.

```bash
kubectl -n tenant create role queue-portal --verb=create,get --resource=queuerequests.platform.example.org
kubectl -n tenant create rolebinding queue-portal --role=queue-portal --serviceaccount=tenant:queue-portal
kubectl --as=system:serviceaccount:tenant:queue-portal create -f - <<'YAML'
apiVersion: platform.example.org/v1
kind: QueueRequest
metadata: {name: invoice-queue, namespace: tenant}
spec: {team: finance, plan: standard}
YAML
kubectl -n tenant get queuerequest invoice-queue
kubectl auth can-i delete queuerequests.platform.example.org -n tenant --as=system:serviceaccount:tenant:queue-portal
kubectl auth can-i create queuerequests.platform.example.org -n exam --as=system:serviceaccount:tenant:queue-portal
```

</details>

### 9. Scheduled platform reporting (6 points)

Define CronJob `usage-report` to run daily at 02:15 UTC. Skip overlapping runs and keep one successful Job in history. The existing ConfigMap `reporting` contains `report=daily-usage`. Read and print the value, then verify via manual Job `usage-report-check`.

**Verification** The CronJob matches the requested timezone, schedule, and concurrency settings. The manual Job completes and logs `daily-usage`.

<details><summary>Sample solution</summary>

`timeZone` controls how the schedule is interpreted. A manual Job checks the template immediately.

```bash
kubectl apply -f - <<'YAML'
apiVersion: batch/v1
kind: CronJob
metadata: {name: usage-report, namespace: exam}
spec:
  schedule: "15 2 * * *"
  timeZone: Etc/UTC
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: report
              image: busybox:1.37
              command: [sh, -c, 'printf "%s\n" "$REPORT"']
              env:
                - name: REPORT
                  valueFrom:
                    configMapKeyRef: {name: reporting, key: report}
YAML
kubectl create job usage-report-check --from=cronjob/usage-report
kubectl wait job/usage-report-check --for=condition=Complete --timeout=120s
kubectl logs job/usage-report-check
```

</details>

### 10. Deploy a documentation preview from a WorkflowTemplate (7 points)

The platform team offers per-team documentation previews. Create Argo WorkflowTemplate `publish-docs-preview` in `exam`. Accept `space` and `replicas` and create Deployment `docs-<space>` with image `nginx:1.28-alpine`. Use the same `app: docs-<space>` selector and Pod label. Run Workflow `publish-handbook` from the template with `space=handbook` and `replicas=2`. The `docs-publisher` service account needs permission to create Deployments and the permissions the executor uses to report its results.

**Verification** The Workflow reaches `Succeeded` and Deployment `docs-handbook` has two Ready replicas. The Deployment name and Pod label come from `space`. The service account is denied permission to modify or delete Deployments.

<details><summary>Sample solution</summary>

Argo substitutes parameters in the resource template’s `manifest` before interpreting it as a Kubernetes manifest. The unquoted replica value is interpreted as an integer. [Argo resource templates](https://argo-workflows.readthedocs.io/en/latest/walk-through/kubernetes-resources/), [Workflow RBAC](https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/)

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: ServiceAccount
metadata: {name: docs-publisher, namespace: exam}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: docs-publisher, namespace: exam}
rules:
  - apiGroups: [apps]
    resources: [deployments]
    verbs: [create]
  - apiGroups: [argoproj.io]
    resources: [workflowtaskresults]
    verbs: [create, patch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: docs-publisher, namespace: exam}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: docs-publisher}
subjects:
  - {kind: ServiceAccount, name: docs-publisher, namespace: exam}
---
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata: {name: publish-docs-preview, namespace: exam}
spec:
  serviceAccountName: docs-publisher
  entrypoint: deploy
  arguments:
    parameters:
      - {name: space}
      - {name: replicas}
  templates:
    - name: deploy
      resource:
        action: create
        manifest: |
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: {{=toJson('docs-' + workflow.parameters.space)}}
            namespace: exam
          spec:
            replicas: {{=asInt(workflow.parameters.replicas)}}
            selector:
              matchLabels:
                app: {{=toJson('docs-' + workflow.parameters.space)}}
            template:
              metadata:
                labels:
                  app: {{=toJson('docs-' + workflow.parameters.space)}}
              spec:
                containers:
                  - {name: nginx, image: 'nginx:1.28-alpine'}
YAML
kubectl create -f - <<'YAML'
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata: {name: publish-handbook, namespace: exam}
spec:
  workflowTemplateRef: {name: publish-docs-preview}
  arguments:
    parameters:
      - {name: space, value: handbook}
      - {name: replicas, value: "2"}
YAML
kubectl -n exam wait workflow/publish-handbook   --for=jsonpath='{.status.phase}'=Succeeded --timeout=180s
kubectl -n exam rollout status deploy/docs-handbook --timeout=120s
```

</details>

## Observability and Operations

### 11. Restore Prometheus scraping (6 points)

The `platform` target is down in Deployment `prometheus` in `cnpe-system`. The `prometheus.yml` file in ConfigMap `prometheus` scrapes `metrics:80/missing`, while the server exposes two `platform_ready_workers` series at `/metrics`. Keep the target address, correct the path, and load the updated configuration.

**Verification** `up{job="platform"}` returns `1`, and both `platform_ready_workers` series are queryable.

<details><summary>Sample solution</summary>

The existing ConfigMap points at `/missing`. Update it and restart Prometheus so it scrapes `/metrics`.

```bash
tmp=$(mktemp)
kubectl -n cnpe-system get cm prometheus -o jsonpath='{.data.prometheus\.yml}' |
  sed 's|/missing|/metrics|' > "$tmp"
kubectl -n cnpe-system create cm prometheus --from-file=prometheus.yml="$tmp" --dry-run=client -o yaml |
  kubectl apply -f -
rm "$tmp"
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up{job="platform"}'
```

</details>

### 12. Record the ready worker total (7 points)

After task 11, add a recording rule to the Prometheus `rules` ConfigMap that sums `platform_ready_workers` across all pools. Name the resulting series `platform:ready_workers:sum`.

**Verification** Querying the new metric returns one series with value `5` and no pool label.

<details><summary>Sample solution</summary>

`sum` aggregates the pool gauges into one total. Prometheus records the result at each rule evaluation interval.

```bash
kubectl -n cnpe-system patch cm rules --type=merge -p '{"data":{"rules.yml":"groups:\n  - name: workers\n    rules:\n      - record: platform:ready_workers:sum\n        expr: sum(platform_ready_workers)\n"}}'
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=platform:ready_workers:sum'
```

</details>

### 13. Restore Service routing (7 points)

The Pods of Deployment `storefront` are Ready and labeled `app: storefront`. The Service of the same name exposes port 80 but selects `app: storefront-old` and has no endpoints. Restore routing while preserving the Deployment and Service names and port.

**Verification** The EndpointSlice has a Ready endpoint and an in-cluster request to `http://storefront/` succeeds.

<details><summary>Sample solution</summary>

Once the Service selector matches the Pod labels, the EndpointSlice controller publishes a backing endpoint.

```bash
kubectl get pod -l app=storefront --show-labels
kubectl get svc storefront -o jsonpath='{.spec.selector}{"\n"}'
kubectl patch svc storefront --type=merge -p '{"spec":{"selector":{"app":"storefront"}}}'
kubectl get endpointslice -l kubernetes.io/service-name=storefront
kubectl run storefront-check --rm -i --restart=Never --image=busybox:1.37 -- wget -qO- http://storefront/
```

</details>

## Security and Policy Enforcement

### 14. Read access to one release note (7 points)

ServiceAccount `release-reader` and ConfigMap `release-notes` exist in `exam`. Create a Role and RoleBinding named `release-reader` so the account can read only that ConfigMap by name.

**Verification** `get` on `release-notes` is allowed. Getting another ConfigMap, listing ConfigMaps, and reading Secrets are denied.

<details><summary>Sample solution</summary>

Combine `resourceNames` with `get` to limit access to the named object.

```bash
kubectl create role release-reader --verb=get --resource=configmaps --resource-name=release-notes
kubectl create rolebinding release-reader --role=release-reader --serviceaccount=exam:release-reader
actor=system:serviceaccount:exam:release-reader
kubectl auth can-i get cm/release-notes --as="$actor"
kubectl auth can-i get cm/reporting --as="$actor"
kubectl auth can-i list cm --as="$actor"
kubectl auth can-i get secrets --as="$actor"
```

</details>

### 15. Enforce ConfigMap ownership labels (8 points)

Create ValidatingAdmissionPolicy and Binding `require-config-owner`. Require a nonempty `owner` label on ConfigMap creates and updates in namespaces labeled `cnpe-policy=enabled` and deny violations. `policy-lab` has the namespace label and `exam` does not.

**Verification** In `policy-lab`, a request without the label is denied and a request with `owner=finance` is allowed. The policy leaves `exam` outside its scope.

<details><summary>Sample solution</summary>

The policy checks the field. The binding scopes enforcement with its namespace selector.

```bash
kubectl apply -f - <<'YAML'
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: {name: require-config-owner}
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - {apiGroups: [""], apiVersions: [v1], operations: [CREATE, UPDATE], resources: [configmaps]}
  validations:
    - expression: "has(object.metadata.labels) && 'owner' in object.metadata.labels && object.metadata.labels['owner'] != ''"
      message: Provide a nonempty owner label.
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: {name: require-config-owner}
spec:
  policyName: require-config-owner
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels: {cnpe-policy: enabled}
YAML
policy=validatingadmissionpolicy/require-config-owner
generation=$(kubectl get "$policy" -o jsonpath='{.metadata.generation}')
kubectl wait "$policy" --for="jsonpath={.status.observedGeneration}=$generation" --timeout=60s
# Admission may need a moment to observe the binding.
kubectl -n policy-lab create cm ownership-check --dry-run=server
kubectl -n policy-lab create cm ownership-check --dry-run=client -o yaml |
  kubectl label --local -f - owner=finance -o yaml |
  kubectl create --dry-run=server -f -
kubectl -n exam create cm ownership-check --dry-run=server
```

</details>
