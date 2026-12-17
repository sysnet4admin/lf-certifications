# CNPE Practice Exam 03

[한국어](exam-03.ko.md)

> These original, AI-assisted exercises were written for this unofficial practice exam using the public exam scope. This material follows the repository [LICENSE](../../../LICENSE).

This Certified Cloud Native Platform Engineer (CNPE) practice exam has 15 hands-on tasks. Allow 120 minutes and award the listed points when each task meets its **verification criteria**.

Assume the existing resources and namespaces named in each task are available. The working namespace is `exam` unless stated otherwise. Tekton Pipelines, Kyverno, Prometheus, and Jaeger are installed on Kubernetes v1.36.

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

### 1. Budget tenant ephemeral storage (7 points)

Deployments `thumbnail` and `archive` exist in `tenant`. Set their ephemeral-storage requests and limits to `128Mi` and `512Mi` for `thumbnail`, and `64Mi` and `256Mi` for `archive`. Use ResourceQuota `scratch-budget` to cap namespace requests at `1Gi` and limits at `2Gi`.

**Verification** Both Deployments are Ready, and their Pod templates and the quota match the requested storage values.

<details><summary>Sample solution</summary>

Set ephemeral-storage requests and limits on the existing workloads before introducing the quota so their later rollouts meet it.

```bash
kubectl -n tenant set resources deploy/thumbnail --requests=ephemeral-storage=128Mi --limits=ephemeral-storage=512Mi
kubectl -n tenant set resources deploy/archive --requests=ephemeral-storage=64Mi --limits=ephemeral-storage=256Mi
kubectl -n tenant rollout status deploy/thumbnail
kubectl -n tenant rollout status deploy/archive
kubectl -n tenant create quota scratch-budget --hard=requests.ephemeral-storage=1Gi,limits.ephemeral-storage=2Gi
kubectl -n tenant describe quota scratch-budget
```

</details>

### 2. Set workload priority without preemption (8 points)

Create PriorityClass `batch-archive` with value `1000`. Keep it opt-in and prevent its Pods from preempting other Pods. Apply it only to Deployment `archive` in `tenant`.

**Verification** New archive Pods use `batch-archive` and the class has `preemptionPolicy: Never`. The thumbnail Deployment does not use it.

<details><summary>Sample solution</summary>

`Never` grants scheduling priority without letting these Pods preempt other Pods.

```bash
kubectl create priorityclass batch-archive --value=1000 --preemption-policy=Never --global-default=false
kubectl -n tenant patch deploy archive --type=merge -p '{"spec":{"template":{"spec":{"priorityClassName":"batch-archive"}}}}'
kubectl -n tenant rollout status deploy/archive
kubectl -n tenant get pod -l app=archive -o custom-columns='NAME:.metadata.name,CLASS:.spec.priorityClassName'
```

</details>

## GitOps and Continuous Delivery

### 3. Publish build metadata from a Tekton Task (6 points)

Create a `tekton.dev/v1` Task named `build-tag`. Take string parameter `revision` and publish `build-<revision>` in result `tag`. This step models local build-tag calculation.

**Verification** The Task declares the revision parameter and a run exposes the tag as a TaskRun result.

<details><summary>Sample solution</summary>

Writing to the result file publishes the value Tekton can pass to downstream Tasks.

```bash
kubectl apply -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: Task
metadata: {name: build-tag, namespace: exam}
spec:
  params:
    - {name: revision, type: string}
  results:
    - {name: tag, type: string}
  steps:
    - name: build
      image: busybox:1.37
      env:
        - {name: REVISION, value: '$(params.revision)'}
      script: |
        #!/bin/sh
        set -eu
        printf 'build-%s' "$REVISION" > "$(results.tag.path)"
YAML
```

</details>

### 4. Consume the build result in a Pipeline (6 points)

Create Pipeline `release` using task 3's Task first. Pass through the Pipeline's `revision` parameter. The second task, `render`, consumes the first task's actual `tag` result and prints `deploying <tag>`.

**Verification** `render` references the first task's result, and the Pipeline forwards the input value. Task 5 verifies the output.

<details><summary>Sample solution</summary>

Referencing a Task result establishes both the data flow and the execution dependency.

```bash
kubectl apply -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: Pipeline
metadata: {name: release, namespace: exam}
spec:
  params:
    - {name: revision, type: string}
  tasks:
    - name: build
      taskRef: {name: build-tag}
      params:
        - {name: revision, value: '$(params.revision)'}
    - name: render
      params:
        - {name: tag, value: '$(tasks.build.results.tag)'}
      taskSpec:
        params:
          - {name: tag, type: string}
        steps:
          - name: render
            image: busybox:1.37
            env:
              - {name: TAG, value: '$(params.tag)'}
            script: |
              #!/bin/sh
              printf 'deploying %s\n' "$TAG"
YAML
```

</details>

### 5. Run the Pipeline and inspect its results (6 points)

Run task 4's Pipeline as PipelineRun `release-41` with revision `41`. Inspect the build result and the render log.

**Verification** The PipelineRun succeeds. The build TaskRun result is `build-41`, and the render log contains `deploying build-41`.

<details><summary>Sample solution</summary>

Inspect the child TaskRuns to verify that the value flowed through the Pipeline.

```bash
kubectl create -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata: {name: release-41, namespace: exam}
spec:
  pipelineRef: {name: release}
  params:
    - {name: revision, value: "41"}
YAML
kubectl wait pipelinerun/release-41 --for=condition=Succeeded --timeout=180s
kubectl get taskruns -l tekton.dev/pipelineRun=release-41 -o custom-columns='NAME:.metadata.name,RESULTS:.status.results'
kubectl logs -l tekton.dev/pipelineRun=release-41,tekton.dev/pipelineTask=render -c step-render
```

</details>

### 6. Attach an audit Task to an existing Tekton Pipeline (7 points)

Connect a reusable standalone Task named `release-audit` to the `release` Pipeline from task 4. The Task takes string parameter `task-status` and prints `pipeline tasks: <status>`. Preserve the Pipeline’s regular tasks. Add entry `audit` under `finally`, reference the standalone Task with `taskRef`, and pass the aggregate status of the regular tasks. Run PipelineRun `release-42` with revision `42`.

**Verification** The `finally` entry references a separate Task. The sample run logs `pipeline tasks: Succeeded`. A separate run with a failed regular task logs `pipeline tasks: Failed`.

<details><summary>Sample solution</summary>

A `taskRef` reuses the standalone Task, and `$(tasks.status)` passes the aggregate status. The run below verifies success. Verify the failure path with a separate test run in which a regular task fails. [Tekton Pipeline finally](https://tekton.dev/docs/pipelines/pipelines/#adding-finally-to-the-pipeline)

```bash
kubectl apply -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: Task
metadata: {name: release-audit, namespace: exam}
spec:
  params:
    - {name: task-status, type: string}
  steps:
    - name: report
      image: busybox:1.37
      env:
        - {name: TASK_STATUS, value: '$(params.task-status)'}
      script: |
        #!/bin/sh
        printf 'pipeline tasks: %s\n' "$TASK_STATUS"
YAML
kubectl -n exam patch pipeline release --type=merge --patch-file /dev/stdin <<'YAML'
spec:
  finally:
    - name: audit
      taskRef: {name: release-audit}
      params:
        - {name: task-status, value: '$(tasks.status)'}
YAML
kubectl create -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata: {name: release-42, namespace: exam}
spec:
  pipelineRef: {name: release}
  params:
    - {name: revision, value: "42"}
YAML
kubectl -n exam wait pipelinerun/release-42 --for=condition=Succeeded --timeout=180s
kubectl -n exam logs -l tekton.dev/pipelineRun=release-42,tekton.dev/pipelineTask=audit -c step-report
```

</details>

## Platform APIs and Self-Service Capabilities

### 7. Define a preview request API with a status subresource (6 points)

Create namespaced CRD `previewrequests.platform.example.org` for kind `PreviewRequest` and version `platform.example.org/v1`. Require nonempty `spec.owner` and integer `spec.ttlHours` from 1 through 24. Enable the `/status` subresource and add output column `Phase` reading `.status.phase`.

**Verification** The CRD is Established. The API server rejects ttlHours `25`, and task 8's status can appear in list output.

<details><summary>Sample solution</summary>

The OpenAPI schema validates caller inputs. The status subresource provides a separate write path for controller status.

```bash
kubectl apply -f - <<'YAML'
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: {name: previewrequests.platform.example.org}
spec:
  group: platform.example.org
  scope: Namespaced
  names: {kind: PreviewRequest, plural: previewrequests, singular: previewrequest}
  versions:
    - name: v1
      served: true
      storage: true
      subresources: {status: {}}
      additionalPrinterColumns:
        - {name: Phase, type: string, jsonPath: .status.phase}
      schema:
        openAPIV3Schema:
          type: object
          required: [spec]
          properties:
            spec:
              type: object
              required: [owner, ttlHours]
              properties:
                owner: {type: string, minLength: 1}
                ttlHours: {type: integer, minimum: 1, maximum: 24}
            status:
              type: object
              properties:
                phase: {type: string}
YAML
kubectl wait crd/previewrequests.platform.example.org --for=condition=Established
kubectl create --dry-run=server -f - <<'YAML'
apiVersion: platform.example.org/v1
kind: PreviewRequest
metadata: {name: invalid-check, namespace: exam}
spec: {owner: web, ttlHours: 25}
YAML
```

</details>

### 8. Submit a request and exercise its status endpoint (6 points)

Create `review-17` through task 7's API with owner `web` and ttlHours `6`. Simulate an operator status update by writing phase `Accepted` through `/status`.

**Verification** The submitted spec is intact and `kubectl get previewrequests` shows Phase `Accepted`.

<details><summary>Sample solution</summary>

The request spec and platform status are updated through distinct API paths.

```bash
kubectl create -f - <<'YAML'
apiVersion: platform.example.org/v1
kind: PreviewRequest
metadata: {name: review-17, namespace: exam}
spec: {owner: web, ttlHours: 6}
YAML
kubectl patch previewrequest review-17 --subresource=status --type=merge -p '{"status":{"phase":"Accepted"}}'
kubectl get previewrequests
```

</details>

### 9. Build a reusable provisioning Task (6 points)

Create Tekton Task `provision-preview`. Use string inputs `request` and `owner` to set `data.owner` on ConfigMap `preview-<request>` in `exam`. A repeat request must update the existing object. Task 10 uses the existing `provisioner` service account, which can get, create, and patch ConfigMaps.

**Verification** The Task declares both inputs and uses declarative apply to create or update the named object.

<details><summary>Sample solution</summary>

The first step writes structured JSON and the second applies it from a shared volume. Task 10 invokes this workflow through a TaskRun.

```bash
kubectl apply -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: Task
metadata: {name: provision-preview, namespace: exam}
spec:
  params:
    - {name: request, type: string}
    - {name: owner, type: string}
  volumes:
    - name: render
      emptyDir: {}
  steps:
    - name: render
      image: python:3.13-alpine
      env:
        - {name: REQUEST, value: '$(params.request)'}
        - {name: OWNER, value: '$(params.owner)'}
      volumeMounts:
        - {name: render, mountPath: /render}
      script: |
        #!/usr/local/bin/python3
        import json
        import os
        resource = {
            "apiVersion": "v1",
            "kind": "ConfigMap",
            "metadata": {"name": "preview-" + os.environ["REQUEST"], "namespace": "exam"},
            "data": {"owner": os.environ["OWNER"]},
        }
        with open("/render/configmap.json", "w") as manifest:
            json.dump(resource, manifest)
    - name: apply
      image: registry.k8s.io/kubectl:v1.36.3
      command: [/bin/kubectl]
      args: [apply, -f, /render/configmap.json]
      volumeMounts:
        - {name: render, mountPath: /render}
YAML
```

</details>

### 10. Verify repeated provisioning (7 points)

Use the `provisioner` account for task 9's Task. Run `preview-first` with request `review-17` and owner `web`, then run `preview-update` with the same request and owner `growth`.

**Verification** Both TaskRuns succeed. ConfigMap `preview-review-17` retains its UID and its final owner is `growth`.

<details><summary>Sample solution</summary>

Declarative apply updates the same named ConfigMap. Comparing UIDs distinguishes an in-place update from recreation.

```bash
run_preview() {
  kubectl create -f - <<YAML
apiVersion: tekton.dev/v1
kind: TaskRun
metadata: {name: $1, namespace: exam}
spec:
  serviceAccountName: provisioner
  taskRef: {name: provision-preview}
  params:
    - {name: request, value: review-17}
    - {name: owner, value: $2}
YAML
  kubectl wait "taskrun/$1" --for=condition=Succeeded --timeout=180s
}
run_preview preview-first web
first_uid=$(kubectl get cm preview-review-17 -o jsonpath='{.metadata.uid}')
run_preview preview-update growth
test "$first_uid" = "$(kubectl get cm preview-review-17 -o jsonpath='{.metadata.uid}')"
kubectl get cm preview-review-17 -o jsonpath='{.data.owner}{"\n"}'
```

</details>

## Observability and Operations

### 11. Extract a failed span from Jaeger (6 points)

Jaeger is already available in `cnpe-system`. Its Service `jaeger-otlp:4317` accepts OTLP/gRPC without TLS, and its Query API is available at `http://127.0.0.1:16686` on the working host. Create Collector Deployment and Service `collector` to accept OTLP/HTTP traces on port 4318 and forward them to Jaeger. Send one test trace for service `fulfillment-preview` with a successful root span `publish-preview` and an ERROR child span `resolve-storage-class`. Retrieve the same trace from Jaeger and save the failed span’s trace ID, name, and status message as a JSON object in `/tmp/cnpe-03-jaeger-error.json`.

**Verification** Jaeger returns one trace containing both spans. The file’s `traceId` matches the returned trace, its `span` is `resolve-storage-class`, and its `message` matches the error message supplied in the test trace.

<details><summary>Sample solution</summary>

The Collector receives OTLP/HTTP and exports OTLP/gRPC. Retrieve the trace from Jaeger Query API v3 and select the span with error status. [Collector configuration](https://opentelemetry.io/docs/collector/configuration/), [Jaeger Query API](https://www.jaegertracing.io/docs/2.dev/architecture/apis/)

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: ConfigMap
metadata: {name: collector, namespace: cnpe-system}
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          http:
            endpoint: 0.0.0.0:4318
    exporters:
      otlp/jaeger:
        endpoint: jaeger-otlp.cnpe-system.svc.cluster.local:4317
        tls:
          insecure: true
    service:
      pipelines:
        traces:
          receivers: [otlp]
          exporters: [otlp/jaeger]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: collector, namespace: cnpe-system}
spec:
  selector:
    matchLabels: {app: collector}
  template:
    metadata:
      labels: {app: collector}
    spec:
      containers:
        - name: collector
          image: otel/opentelemetry-collector:0.130.0
          args: ['--config=/config/config.yaml']
          ports:
            - {containerPort: 4318}
          readinessProbe:
            tcpSocket: {port: 4318}
          volumeMounts:
            - {name: config, mountPath: /config}
      volumes:
        - name: config
          configMap: {name: collector}
---
apiVersion: v1
kind: Service
metadata: {name: collector, namespace: cnpe-system}
spec:
  selector: {app: collector}
  ports:
    - {port: 4318}
YAML
kubectl -n cnpe-system rollout status deploy/collector --timeout=150s
# Run separately: kubectl -n cnpe-system port-forward svc/collector 4318:4318
trace_id=0123456789abcdef0321456789abcdef
now=$(date +%s)
start="$((now - 2))000000000"
end="$((now - 1))000000000"
curl -fsS -H 'Content-Type: application/json' http://127.0.0.1:4318/v1/traces --data-binary @- <<JSON
{
  "resourceSpans": [{
    "resource": {
      "attributes": [{"key": "service.name", "value": {"stringValue": "fulfillment-preview"}}]
    },
    "scopeSpans": [{
      "spans": [
        {
          "traceId": "$trace_id", "spanId": "0123456789abcdef",
          "name": "publish-preview", "kind": 2,
          "startTimeUnixNano": "$start", "endTimeUnixNano": "$end",
          "status": {"code": 1}
        },
        {
          "traceId": "$trace_id", "spanId": "1023456789abcdef",
          "parentSpanId": "0123456789abcdef",
          "name": "resolve-storage-class", "kind": 1,
          "startTimeUnixNano": "$start", "endTimeUnixNano": "$end",
          "status": {"code": 2, "message": "storage profile missing"}
        }
      ]
    }]
  }]
}
JSON
curl -fsS --retry 5 --retry-delay 1 --retry-all-errors   "http://127.0.0.1:16686/api/v3/traces/$trace_id" |
  jq -e '
    .result.resourceSpans[].scopeSpans[].spans[]
    | select(.status.code == 2)
    | {traceId, span: .name, message: .status.message}
  ' > /tmp/cnpe-03-jaeger-error.json
cat /tmp/cnpe-03-jaeger-error.json
```

</details>

### 12. Select slow deployments with PromQL (7 points)

Metric `platform_deployment_duration_seconds` in Prometheus in `cnpe-system` reports latest deployment duration by service. `catalog` took 75 seconds and `billing` took 21 seconds. Write PromQL that returns only services above 60 seconds with their original values. Save it to `/tmp/cnpe-03-slow-deployments.promql`.

**Verification** The query returns `service="catalog"` with value `75`. Billing is absent.

<details><summary>Sample solution</summary>

By default the comparison filters matching samples and retains their values.

```bash
printf '%s\n' 'platform_deployment_duration_seconds > 60' > /tmp/cnpe-03-slow-deployments.promql
# Run separately: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query@/tmp/cnpe-03-slow-deployments.promql'
```

</details>

### 13. Fix the failing readiness probe (7 points)

The container in Deployment `dashboard` is Running but not Ready. Events show that the HTTP readiness probe receives 404 on `/not-ready`. The same container returns 200 on `/`. Repair the probe while retaining HTTP and port 80.

**Verification** The probe succeeds, the Deployment is Available, and the new Pod is Ready.

<details><summary>Sample solution</summary>

Use the default NGINX index path `/`. The existing route returns 404.

```bash
kubectl describe pod -l app=dashboard
kubectl patch deploy dashboard --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/","port":80}}}]}}}}'
kubectl rollout status deploy/dashboard --timeout=120s
```

</details>

## Security and Policy Enforcement

### 14. Enforce Pod team labels with Kyverno (7 points)

Create Kyverno ClusterPolicy `require-pod-team` requiring a nonempty `team` label on Pod creates and updates in `policy-lab`. Deny violations at admission. Scope this exercise to Pods.

**Verification** In `policy-lab`, Pods with missing or empty `team` labels are denied. Pods with `team=web` are allowed, and unlabeled Pods in `exam` fall outside this policy.

<details><summary>Sample solution</summary>

Use `failureAction: Enforce` for the validation rule and disable autogen to keep the match on Pods.

```bash
kubectl apply -f - <<'YAML'
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-pod-team
  annotations:
    pod-policies.kyverno.io/autogen-controllers: none
spec:
  background: false
  rules:
    - name: pod-team
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: [policy-lab]
      validate:
        failureAction: Enforce
        message: Provide a nonempty team label.
        pattern:
          metadata:
            labels:
              team: '?*'
YAML
kubectl wait clusterpolicy/require-pod-team --for=condition=Ready --timeout=120s
kubectl -n policy-lab run no-team --image=busybox:1.37 --dry-run=server
kubectl -n policy-lab run empty-team --labels=team= --image=busybox:1.37 --dry-run=server
kubectl -n policy-lab run has-team --labels=team=web --image=busybox:1.37 --dry-run=server
kubectl -n exam run outside-policy --image=busybox:1.37 --dry-run=server
```

</details>

### 15. Gate delivery on an SBOM license check (8 points)

ConfigMap `sbom-fixture` has entries `pass.json` and `fail.json`, both containing a `packages` array with a `license` string on each package. In Tekton Pipeline `secure-release`, select the file with parameter `sbom`. Fail the check Task if any `packages[].license` equals `GPL-3.0-only`, and run the simulated delivery Task `publish` only after the check passes. Run the Pipeline with each file.

**Verification** `pass.json` succeeds and produces a publish log. `fail.json` fails the license check and creates no publish TaskRun.

<details><summary>Sample solution</summary>

This exercise checks one policy against the supplied JSON format. Use `runAfter` so the publish task depends on a successful check.

```bash
kubectl apply -f - <<'YAML'
apiVersion: tekton.dev/v1
kind: Pipeline
metadata: {name: secure-release, namespace: exam}
spec:
  params:
    - {name: sbom, type: string}
  tasks:
    - name: license-check
      params:
        - {name: sbom, value: '$(params.sbom)'}
      taskSpec:
        params:
          - {name: sbom, type: string}
        volumes:
          - name: fixtures
            configMap: {name: sbom-fixture}
        steps:
          - name: check
            image: python:3.13-alpine
            env:
              - {name: SBOM, value: '$(params.sbom)'}
            volumeMounts:
              - {name: fixtures, mountPath: /sbom, readOnly: true}
            script: |
              #!/usr/local/bin/python3
              import json
              import os
              import sys
              sample = os.environ["SBOM"]
              if sample not in {"pass.json", "fail.json"}:
                  sys.exit("Unknown fixture")
              with open("/sbom/" + sample) as fixture:
                  packages = json.load(fixture)["packages"]
              if any(package["license"] == "GPL-3.0-only" for package in packages):
                  sys.exit("License rejected")
              print("License check passed")
    - name: publish
      runAfter: [license-check]
      taskSpec:
        steps:
          - name: publish
            image: busybox:1.37
            script: |
              #!/bin/sh
              echo "published"
YAML
for sample in pass fail; do
  kubectl create -f - <<YAML
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata: {name: sbom-$sample, namespace: exam}
spec:
  pipelineRef: {name: secure-release}
  params:
    - {name: sbom, value: $sample.json}
YAML
done
kubectl wait pipelinerun/sbom-pass --for=condition=Succeeded --timeout=180s
kubectl wait pipelinerun/sbom-fail --for=jsonpath='{.status.conditions[0].status}'=False --timeout=180s
kubectl logs -l tekton.dev/pipelineRun=sbom-pass,tekton.dev/pipelineTask=publish -c step-publish
kubectl logs -l tekton.dev/pipelineRun=sbom-fail,tekton.dev/pipelineTask=license-check -c step-check
kubectl get taskruns -l tekton.dev/pipelineRun=sbom-fail
```

</details>
