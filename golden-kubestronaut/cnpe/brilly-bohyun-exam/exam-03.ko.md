# CNPE 예제 시험 03

[English](exam-03.en.md)

> 공개 시험 범위를 바탕으로 이 예제 시험을 위해 새로 작성한 비공식 연습 문제다. 작성에 AI를 활용했으며 저장소의 [LICENSE](../../../LICENSE)를 따른다.

CNPE(Certified Cloud Native Platform Engineer) 실습 과제 15개다. 120분 동안 풀고 각 과제의 **확인 기준**을 충족하면 표시된 점수를 부여한다.

문제에 나온 기존 리소스와 네임스페이스는 준비되어 있다고 가정한다. 기본 작업 네임스페이스는 `exam`이며 Kubernetes v1.36에 Tekton Pipelines, Kyverno, Prometheus, Jaeger가 설치되어 있다.

[Linux Foundation 시험 범위](https://training.linuxfoundation.org/certification/certified-cloud-native-platform-engineer-cnpe/), [공식 시험 안내](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-cnpe)

| 도메인 | 공식 비중 | 과제 | 배점 |
|---|---:|---:|---:|
| 플랫폼 아키텍처와 인프라 | 15% | 1–2 | 15 |
| GitOps와 지속적 전달 | 25% | 3–6 | 25 |
| 플랫폼 API와 셀프서비스 | 25% | 7–10 | 25 |
| 관측성과 운영 | 20% | 11–13 | 20 |
| 보안과 정책 적용 | 15% | 14–15 | 15 |
| **합계** | **100%** | **15** | **100** |

## 플랫폼 아키텍처와 인프라

### 1. 테넌트의 임시 저장소 상한 (7점)

`tenant`에 Deployment `thumbnail`과 `archive`가 있다. `thumbnail`의 임시 저장소 요청량과 제한을 `128Mi`, `512Mi`로, `archive`는 `64Mi`, `256Mi`로 설정한다. ResourceQuota `scratch-budget`로 네임스페이스의 임시 저장소 요청량 합계를 `1Gi`, 제한 합계를 `2Gi`로 제한한다.

**확인 기준** 두 Deployment가 Ready이고 Pod 템플릿과 quota의 네 저장소 수치가 각각 요구사항을 충족한다.

<details><summary>풀이 예시</summary>

Quota 도입 전에 기존 두 워크로드에 임시 저장소 요청과 제한을 지정하면 이후 재배포도 같은 정책을 만족한다.

```bash
kubectl -n tenant set resources deploy/thumbnail --requests=ephemeral-storage=128Mi --limits=ephemeral-storage=512Mi
kubectl -n tenant set resources deploy/archive --requests=ephemeral-storage=64Mi --limits=ephemeral-storage=256Mi
kubectl -n tenant rollout status deploy/thumbnail
kubectl -n tenant rollout status deploy/archive
kubectl -n tenant create quota scratch-budget --hard=requests.ephemeral-storage=1Gi,limits.ephemeral-storage=2Gi
kubectl -n tenant describe quota scratch-budget
```

</details>

### 2. 선점이 없는 워크로드 우선순위 (8점)

PriorityClass `batch-archive`를 값 `1000`으로 만든다. 전역 기본값으로 지정하지 않고, 이 클래스를 사용하는 Pod가 다른 Pod를 선점하지 않도록 한다. `tenant`의 Deployment `archive`에만 적용한다.

**확인 기준** 새 archive Pod의 `priorityClassName`이 `batch-archive`이고 클래스의 `preemptionPolicy`는 `Never`다. thumbnail에는 적용되지 않는다.

<details><summary>풀이 예시</summary>

`Never`를 지정하면 더 높은 스케줄링 우선순위를 갖되 다른 Pod의 선점을 유발하지 않는다.

```bash
kubectl create priorityclass batch-archive --value=1000 --preemption-policy=Never --global-default=false
kubectl -n tenant patch deploy archive --type=merge -p '{"spec":{"template":{"spec":{"priorityClassName":"batch-archive"}}}}'
kubectl -n tenant rollout status deploy/archive
kubectl -n tenant get pod -l app=archive -o custom-columns='NAME:.metadata.name,CLASS:.spec.priorityClassName'
```

</details>

## GitOps와 지속적 전달

### 3. Tekton 빌드 결과 전달용 Task (6점)

`tekton.dev/v1` Task `build-tag`를 만든다. 문자열 매개변수 `revision`을 받아 결과 `tag`에 `build-<revision>`을 기록한다. 이 단계는 로컬 빌드 태그 계산을 모델링한다.

**확인 기준** Task가 revision을 매개변수로 정의하고, 실행 시 태그가 컨테이너 로그에만 남지 않고 TaskRun result로 제공된다.

<details><summary>풀이 예시</summary>

결과 파일 경로에 값을 쓰면 Tekton이 다음 Task에서 참조할 수 있는 result로 게시한다.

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

### 4. 빌드 결과를 소비하는 파이프라인 (6점)

3번 Task를 먼저 실행하는 Pipeline `release`를 구성한다. Pipeline 매개변수 `revision`을 첫 Task에 전달한다. 둘째 Task `render`는 첫 Task의 실제 `tag` 결과를 입력받아 `deploying <tag>`를 출력한다.

**확인 기준** `render`가 첫 Task 결과를 참조하고 Pipeline이 입력값을 넘긴다. 5번 실행에서 텍스트를 확인할 수 있다.

<details><summary>풀이 예시</summary>

Task result 참조는 데이터 흐름과 실행 의존성을 함께 설정한다.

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

### 5. 파이프라인 실행과 결과 확인 (6점)

4번 Pipeline에 revision `41`을 전달해 PipelineRun `release-41`을 실행한다. 빌드 결과와 render 로그를 확인한다.

**확인 기준** PipelineRun이 성공한다. build TaskRun 결과는 `build-41`이고 render 로그에는 `deploying build-41`이 있다.

<details><summary>풀이 예시</summary>

PipelineRun 아래 TaskRun을 추적하면 결과가 예상한 경로로 전달됐는지 볼 수 있다.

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

### 6. 기존 Tekton 파이프라인에 감사 Task 연결 (7점)

4번에서 만든 Pipeline `release`에 재사용 가능한 독립 Task `release-audit`를 연결한다. 이 Task는 문자열 `task-status`를 받아 `pipeline tasks: <status>`를 출력한다. Pipeline의 기존 일반 Task를 유지하고, `finally`의 `audit`가 `taskRef`로 이 Task를 참조하게 한다. 일반 Task들의 종합 상태를 전달하고 revision `42`로 PipelineRun `release-42`를 실행한다.

**확인 기준** 별도 Task에 대한 참조가 `finally`에 있다. 예제 실행은 `pipeline tasks: Succeeded`를 출력하고, 일반 Task가 실패하는 별도 실행에서는 `pipeline tasks: Failed`를 출력한다.

<details><summary>풀이 예시</summary>

`taskRef`로 독립 Task를 재사용하고 `$(tasks.status)`로 일반 Task의 종합 상태를 넘긴다. 아래 실행에서 성공 로그를 확인한다. 실패 경로는 별도의 시험 실행에서 일반 Task를 실패시켜 확인할 수 있다. [Tekton Pipeline의 finally](https://tekton.dev/docs/pipelines/pipelines/#adding-finally-to-the-pipeline)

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

## 플랫폼 API와 셀프서비스

### 7. 미리보기 요청 API와 상태 필드 (6점)

`platform.example.org/v1`에 네임스페이스 범위 CRD `previewrequests.platform.example.org`를 만든다. Kind는 `PreviewRequest`다. `spec.owner`는 비어 있지 않아야 하고 `spec.ttlHours`는 1~24 정수여야 한다. 두 필드는 필수다. `/status` 하위 리소스와 `.status.phase`를 읽는 출력 열 `Phase`를 정의한다.

**확인 기준** CRD가 Established 상태다. API 서버는 ttlHours `25`를 거부하고, 8번의 상태를 목록에 표시할 수 있다.

<details><summary>풀이 예시</summary>

OpenAPI 스키마로 사용자 입력을 제한하고 `status` 하위 리소스로 컨트롤러의 상태 쓰기 경로를 제공한다.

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

### 8. 요청 제출과 상태 갱신 실습 (6점)

7번 API에 `review-17`을 owner `web`, ttlHours `6`으로 생성한다. 운영자 또는 컨트롤러가 하는 별도 상태 갱신을 실습하기 위해 `/status`를 사용해 phase를 `Accepted`로 기록한다.

**확인 기준** `spec`의 입력값이 유지되고 `kubectl get previewrequests` 결과의 Phase가 `Accepted`다.

<details><summary>풀이 예시</summary>

사용자가 제출하는 spec과 플랫폼이 기록하는 status를 서로 다른 API 경로에서 갱신한다.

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

### 9. 재사용 가능한 프로비저닝 Task (6점)

Tekton Task `provision-preview`를 만든다. 문자열 매개변수 `request`, `owner`를 받아 `exam`의 ConfigMap `preview-<request>`에 `data.owner`를 설정한다. 같은 요청을 다시 실행하면 기존 객체를 갱신해야 한다. 10번에서 ConfigMap의 `get`, `create`, `patch` 권한이 있는 기존 ServiceAccount `provisioner`로 실행한다.

**확인 기준** Task에 두 매개변수가 있고 동일한 이름의 객체를 생성하거나 수정할 수 있는 선언형 적용 경로가 있다.

<details><summary>풀이 예시</summary>

첫 단계는 구조화된 JSON을 만들고, 둘째 단계는 공유 볼륨에서 읽어 적용한다. 이 워크플로의 실행은 10번 TaskRun으로 명시한다.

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

### 10. 프로비저닝 반복 실행 검증 (7점)

9번 Task에서 `provisioner` 계정을 사용한다. 같은 request `review-17`에 owner `web`을 전달하는 TaskRun `preview-first`와 owner `growth`를 전달하는 TaskRun `preview-update`를 차례로 실행한다.

**확인 기준** 두 TaskRun이 성공하고 ConfigMap `preview-review-17`의 UID가 유지된다. 최종 owner는 `growth`다.

<details><summary>풀이 예시</summary>

선언형 적용은 다시 실행해도 같은 이름의 ConfigMap을 갱신한다. UID로 객체 재생성 여부를 확인할 수 있다.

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

## 관측성과 운영

### 11. Jaeger에서 실패한 span 추출 (6점)

`cnpe-system`에 Jaeger가 준비되어 있다. Jaeger는 Service `jaeger-otlp:4317`에서 TLS 없이 OTLP/gRPC를 수신하고, 작업 호스트의 `http://127.0.0.1:16686`에서 Query API를 제공한다. Collector Deployment와 Service `collector`를 만들고 OTLP/HTTP 포트 4318로 들어온 trace를 Jaeger로 전달한다. 서비스 `fulfillment-preview`에서 정상 루트 span `publish-preview`와 상태가 ERROR인 자식 span `resolve-storage-class`를 포함한 시험 trace 하나를 보낸다. Jaeger에서 같은 trace를 조회하고 실패 span의 trace ID, 이름, 상태 메시지를 JSON 객체로 `/tmp/cnpe-03-jaeger-error.json`에 저장한다.

**확인 기준** Jaeger에서 두 span이 포함된 하나의 trace를 조회할 수 있다. 파일의 `traceId`는 조회한 trace와 일치하고, `span`은 `resolve-storage-class`, `message`는 시험 trace에서 지정한 오류 메시지다.

<details><summary>풀이 예시</summary>

Collector는 OTLP/HTTP로 받아 OTLP/gRPC로 내보낸다. Jaeger Query API v3에서 trace를 조회하고 실패 상태의 span만 골라낸다. [Collector 구성](https://opentelemetry.io/docs/collector/configuration/), [Jaeger Query API](https://www.jaegertracing.io/docs/2.dev/architecture/apis/)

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

### 12. 배포 지연 서비스를 PromQL로 선별 (7점)

`cnpe-system`의 Prometheus에서 `platform_deployment_duration_seconds`를 조회하면 서비스별 최근 배포 시간이 나온다. `catalog`는 75초, `billing`은 21초다. 배포 시간이 60초를 초과한 서비스만 원래 값과 함께 반환하는 PromQL을 작성하고 `/tmp/cnpe-03-slow-deployments.promql`에 저장한다.

**확인 기준** 결과에는 `service="catalog"`와 값 `75`가 있고 billing은 없다.

<details><summary>풀이 예시</summary>

비교 연산자는 기본 동작으로 조건을 만족하는 시계열을 필터링하고 기존 샘플 값을 유지한다.

```bash
printf '%s\n' 'platform_deployment_duration_seconds > 60' > /tmp/cnpe-03-slow-deployments.promql
# Run separately: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query@/tmp/cnpe-03-slow-deployments.promql'
```

</details>

### 13. 준비 상태 프로브 장애 복구 (7점)

Deployment `dashboard`의 컨테이너는 Running 상태지만 Ready가 아니다. 이벤트에는 현재 HTTP readiness probe의 `/not-ready` 요청이 404를 반환한다고 나온다. 같은 컨테이너에서 `/`는 200을 반환한다. HTTP 방식과 80번 포트를 유지하면서 프로브를 복구한다.

**확인 기준** 프로브가 성공하여 Deployment가 Available 상태가 되고 새 Pod가 Ready다.

<details><summary>풀이 예시</summary>

기본 NGINX가 제공하는 `/` 경로를 사용한다. 기존 경로는 404를 반환한다.

```bash
kubectl describe pod -l app=dashboard
kubectl patch deploy dashboard --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/","port":80}}}]}}}}'
kubectl rollout status deploy/dashboard --timeout=120s
```

</details>

## 보안과 정책 적용

### 14. Kyverno로 Pod 팀 표기 강제 (7점)

Kyverno ClusterPolicy `require-pod-team`을 만들어 `policy-lab`에서 생성하거나 수정하는 Pod에 비어 있지 않은 `team` 레이블을 요구한다. 위반 시 admission에서 거부한다. 이 과제의 적용 범위는 Pod다.

**확인 기준** `policy-lab`의 레이블 없는 Pod와 빈 team 값은 거부된다. `team=web`이 있는 Pod는 허용되며, `exam`의 레이블 없는 Pod는 이 정책 적용 대상에서 제외된다.

<details><summary>풀이 예시</summary>

`failureAction: Enforce`를 검증 규칙에 지정하고 자동 생성 규칙을 해제해 Pod만 검사한다.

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

### 15. SBOM 라이선스 검사로 배포 차단 (8점)

ConfigMap `sbom-fixture`에 패키지 목록을 담은 `pass.json`, `fail.json` 키가 있다. 각 JSON은 `packages` 배열의 원소마다 `license` 문자열을 포함한다. Tekton Pipeline `secure-release`에서 `sbom` 매개변수로 파일을 선택한다. `packages[].license`에 `GPL-3.0-only`가 있으면 검사 Task를 실패시키고, 검사 성공 후에만 배포를 모델링하는 `publish` Task가 실행되게 한다. 두 파일로 각각 실행한다.

**확인 기준** `pass.json`은 성공하여 publish 로그를 남긴다. `fail.json`은 라이선스 검사에서 실패하고 publish TaskRun을 만들지 않는다.

<details><summary>풀이 예시</summary>

이 실습은 제공된 JSON의 단일 정책을 검사한다. `runAfter`를 사용해 검사 단계의 성공에 후속 작업을 연결한다.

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
