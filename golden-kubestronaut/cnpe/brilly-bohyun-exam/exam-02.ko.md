# CNPE 예제 시험 02

[English](exam-02.en.md)

> 공개 시험 범위를 바탕으로 이 예제 시험을 위해 새로 작성한 비공식 연습 문제다. 작성에 AI를 활용했으며 저장소의 [LICENSE](../../../LICENSE)를 따른다.

CNPE(Certified Cloud Native Platform Engineer) 실습 과제 15개다. 120분 동안 풀고 각 과제의 **확인 기준**을 충족하면 표시된 점수를 부여한다.

문제에 나온 기존 리소스와 네임스페이스는 준비되어 있다고 가정한다. 기본 작업 네임스페이스는 `exam`이며 Flux, Argo Rollouts, Crossplane v2, OpenCost, Prometheus가 설치되어 있다.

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

### 1. OpenCost 비용 할당 조회와 요청량 조정 (7점)

작업 호스트의 `http://127.0.0.1:9003`에서 OpenCost API를 사용할 수 있다. 최근 7일의 할당 비용을 네임스페이스별로 집계하고, `tenant`의 `cpuCost`, `ramCost`, `totalCost` 한 건을 `/tmp/cnpe-02-tenant-cost.json`에 저장한다. `tenant`의 Deployment `invoice`는 복제본당 CPU `1000m`, 메모리 `512Mi`를 요청하지만 지난주 사용량 p95는 `120m`, `190Mi`였다. 이 사용량에 팀이 정한 여유를 반영한 요청량 `180m`, `256Mi`를 적용한다. 복제본 2개와 메모리 제한 `768Mi`를 유지한다.

**확인 기준** 7일 구간을 네임스페이스 단위로 집계한 API 응답에서 `tenant`의 세 비용 필드가 JSON 객체 하나로 저장되어 있다. Deployment의 요청량과 메모리 제한이 요구사항에 맞고 복제본 2개가 Ready 상태다.

<details><summary>풀이 예시</summary>

OpenCost의 `/allocation`에서 `window=7d`, `aggregate=namespace`로 조회한다. 문제에 주어진 사용량 p95와 팀의 여유분을 적용해 요청량을 조정한다. [OpenCost Allocation API](https://opencost.io/docs/integrations/api/#allocation-api)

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

### 2. 자발적 중단 중 가용성 유지 (8점)

`tenant`의 `gateway` 복제본 3개 중 최소 2개를 자발적 중단 동안 유지하도록 같은 이름의 PodDisruptionBudget을 만든다. 셀렉터는 기존 Deployment의 Pod에 맞춘다.

**확인 기준** 세 Pod가 모두 Ready일 때 PDB의 `expectedPods`는 3, `disruptionsAllowed`는 1이다.

<details><summary>풀이 예시</summary>

`minAvailable: 2`는 Eviction API를 통한 자발적 중단을 조절한다.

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

## GitOps와 지속적 전달

### 3. Flux Git 소스 등록 (6점)

`flux-system`에 GitRepository `platform`을 만든다. 저장소 `http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git`에는 `main`과 `release` 브랜치가 있다. `main`을 30초마다 확인하도록 한다.

**확인 기준** GitRepository가 Ready이고 artifact revision이 `main` 브랜치를 가리킨다.

<details><summary>풀이 예시</summary>

Source Controller는 Git 브랜치의 스냅샷을 artifact로 제공한다.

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

### 4. Flux 인프라와 앱 적용 순서 (6점)

3번 GitRepository를 사용해 `flux-system`에 Kustomization `platform-infra`와 `platform-apps`를 만든다. 경로는 각각 `./infra`와 `./apps`, 배포 네임스페이스는 `exam`이다. 둘 다 간격 30초, `prune` 활성화로 설정하고 앱은 인프라가 Ready일 때 적용한다.

**확인 기준** 둘 다 Ready이고 앱의 의존성이 인프라를 가리킨다. `exam`에 `platform-settings`, `release-settings`, `retired-settings` ConfigMap이 생성된다.

<details><summary>풀이 예시</summary>

`dependsOn`은 Flux가 선행 Kustomization의 Ready 조건을 확인하게 한다.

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

### 5. Git 브랜치 승격과 정리 (6점)

4번의 세 ConfigMap을 확인한다. Git의 `release` 브랜치는 `release-settings`의 `data.track` 값이 `release`이고 `retired-settings`의 선언이 없다. GitRepository `platform`을 승격하고 Flux가 두 변경을 반영하도록 한다.

**확인 기준** artifact revision은 `release`, `release-settings.data.track`은 `release`다. `retired-settings`는 제거되고 `platform-settings`는 유지된다.

<details><summary>풀이 예시</summary>

Git 소스가 변경되면 Kustomization이 새 artifact를 적용한다. `prune`은 새 브랜치에서 사라진 관리 대상을 삭제한다.

```bash
kubectl -n flux-system patch gitrepository platform --type=merge -p '{"spec":{"ref":{"branch":"release"}}}'
kubectl wait cm/release-settings --for=jsonpath='{.data.track}'=release --timeout=150s
kubectl wait cm/retired-settings --for=delete --timeout=150s
kubectl -n flux-system get gitrepository platform
kubectl get cm platform-settings
```

</details>

### 6. 검토 지점이 있는 카나리 배포 (7점)

복제본 4개의 Rollout `recommendations`를 만들고 초기 버전을 정상 배포한다. `app: recommendations`와 `nginx:1.28-alpine`을 사용한다. 다음 리비전에 25% 카나리를 적용한 뒤 수동 승인까지 멈추게 하고, Pod 템플릿에 `release: candidate` 애너테이션(annotation)을 추가해 새 배포를 시작한다. 외부 트래픽 라우터 없이 진행한다.

**확인 기준** Rollout이 Paused 상태이고 카나리 ReplicaSet에는 준비된 복제본 1개가 있다.

<details><summary>풀이 예시</summary>

트래픽 라우터를 설정하지 않으면 Rollouts가 복제본 수로 비중을 근사한다. 복제본 4개의 25%는 1개다.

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

## 플랫폼 API와 셀프서비스

### 7. Crossplane 셀프서비스 API 정의 (6점)

Crossplane v2 XRD `workspaces.platform.example.org`를 만든다. Kind `Workspace`는 네임스페이스 범위이며 `v1alpha1`을 제공하고 Composition에서 참조할 수 있게 한다. `spec.tier`를 필수로 두고 `dev`와 `prod`만 허용한다. 기본 Composition 이름은 `workspace-settings`다.

**확인 기준** `Workspace` API가 발견되고 `gold` tier에 대한 서버 측 dry-run이 거부된다.

<details><summary>풀이 예시</summary>

XRD는 클러스터 범위의 정의이며 생성되는 Workspace API에는 `Namespaced` 범위를 지정한다.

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

### 8. 요청을 설정 리소스로 변환 (6점)

7번 Workspace를 위한 Composition `workspace-settings`를 만든다. 설치된 `function-patch-and-transform`을 사용해 XR과 같은 네임스페이스에 이름이 `<XR 이름>-settings`인 ConfigMap을 생성한다. ConfigMap의 `data.tier`는 `spec.tier` 값을 따른다.

**확인 기준** Pipeline에 해당 Function이 등록되어 있고, 9번 요청을 만들었을 때 이름, 네임스페이스, tier가 요구사항과 일치한다.

<details><summary>풀이 예시</summary>

ConfigMap에는 Ready 조건이 없다. 이 실습에서는 `readinessChecks: [{type: None}]`으로 해당 리소스의 준비 여부를 처리한다.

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

### 9. 테넌트의 Workspace 요청과 갱신 (6점)

7~8번을 사용한다. `tenant`의 ServiceAccount `workspace-client`에 해당 네임스페이스 Workspace의 생성, 조회 및 패치 권한을 부여한다. 이 계정으로 `analytics` Workspace를 tier `dev`로 요청한다. 구성된 리소스를 확인한 뒤 요청 tier를 `prod`로 바꾼다.

**확인 기준** `analytics`가 Ready이고 `tenant/analytics-settings`의 `data.tier` 값이 `dev`에서 `prod`로 바뀐다. 서비스 계정은 ConfigMap 수정 권한이 없다.

<details><summary>풀이 예시</summary>

사용자는 XR의 선언을 변경하고 Crossplane이 파생 설정을 조정한다.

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

### 10. 기존 셀프서비스 요청에 새 기본 리소스 적용 (7점)

9번까지 마친 후 Composition에 둘째 ConfigMap `<XR 이름>-support`를 추가한다. 기존 settings ConfigMap은 유지하고, 새 ConfigMap을 XR과 같은 네임스페이스에 배치한다. `data.channel` 값은 `platform-help`로 설정한다.

**확인 기준** 기존 XR을 다시 만들지 않아도 `tenant/analytics-support`가 생성되고 `analytics-settings`의 tier는 `prod`로 유지된다.

<details><summary>풀이 예시</summary>

자동 CompositionRevision 정책을 사용하는 XR은 Composition 변경을 따라간다. 파이프라인 입력에서 첫 번째 리소스 키를 유지한다.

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

## 관측성과 운영

### 11. 배포 성공 비율 기록 (6점)

`cnpe-system`의 Prometheus가 `platform_deployments_total{result="success"}` 18건과 `platform_deployments_total{result="failed"}` 2건을 수집한다. 현재 카운터 누계의 성공 건수를 전체 건수로 나누는 기록 규칙 `platform:deployment_success:ratio`를 ConfigMap `rules`에 추가한다. Prometheus는 여기에 저장된 `*.yml` 파일을 규칙으로 읽는다.

**확인 기준** 기록 규칙 결과가 단일 값 `0.9`다.

<details><summary>풀이 예시</summary>

제공된 샘플은 성공 18건과 실패 2건을 담는다. 두 `sum`으로 레이블을 제거해 분자와 분모를 스칼라처럼 대응시킨다.

```bash
kubectl -n cnpe-system patch cm rules --type=merge -p '{"data":{"rules.yml":"groups:\n  - name: delivery\n    rules:\n      - record: platform:deployment_success:ratio\n        expr: sum(platform_deployments_total{result=\"success\"}) / sum(platform_deployments_total)\n"}}'
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=platform:deployment_success:ratio'
```

</details>

### 12. 지속되는 큐 적체 알림 (7점)

현재 `platform_queue_depth`는 `invoices` 큐가 12이고 `reports` 큐가 2다. 10 초과가 15초 동안 계속되면 `severity=warning`으로 발화하는 Prometheus 경보 `PlatformQueueBacklog`를 추가한다. 11번 기록 규칙도 유지한다.

**확인 기준** `invoices` 큐만 firing 상태이고 `reports` 큐는 경보에 포함되지 않는다. 기록 규칙도 여전히 존재한다.

<details><summary>풀이 예시</summary>

`for`는 임계값 초과가 이어지는지 확인한다. 이 클러스터의 경보 상태는 Prometheus에서 확인한다.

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

### 13. 예약 실패와 잘못된 서비스 주소 복구 (7점)

`exam`의 Deployment `report-indexer`는 Pending이며 스케줄러 이벤트에 `Insufficient memory`가 나타난다. 현재 요청량은 CPU `100m`, 메모리 `64Gi`다. CPU 요청량을 유지하면서 메모리 요청량을 `192Mi`로 조정한다. 같은 네임스페이스의 `reconcile-worker`는 시작 시 `REPORTS_URL`에 HTTP 요청을 보내며, 로그에 `report-cache.batch.svc.cluster.local` 이름 조회 실패가 보인다. 이 변수는 Secret `reporting-connection`의 같은 이름 키에서 온다. 정상 백엔드는 네임스페이스 `data-services`의 Service `reports-api`이며 포트 80의 `/`에 응답한다. Secret의 나머지 키와 Deployment의 환경 변수 참조를 유지하면서 연결을 복구한다.

**확인 기준** 두 Deployment가 Available이고 새 worker 로그에 `reports endpoint reachable`이 있다. Secret의 URL은 새 Service를 가리키고 기존 다른 키가 유지된다.

<details><summary>풀이 예시</summary>

첫 장애는 스케줄러가 보는 메모리 요청량을 조정해 해결한다. 둘째 장애는 Secret의 해당 키만 갱신한 뒤 worker를 롤아웃해 새 환경 변수를 읽게 한다.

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

## 보안과 정책 적용

### 14. 테넌트의 Restricted Pod Security (7점)

`policy-lab`에 Kubernetes Pod Security Admission의 Restricted 프로필을 강제한다. 버전은 `v1.36`에 고정한다. 기본 BusyBox Pod가 거부되고 Restricted 조건을 갖춘 동일 이미지의 Pod가 서버 측 dry-run을 통과하는지 확인한다.

**확인 기준** 네임스페이스에 enforce 레이블 두 개가 정확히 설정되어 있다. 비준수 요청은 거부되고 준수 요청은 허용된다.

<details><summary>풀이 예시</summary>

Restricted 요구사항을 만족하도록 UID, seccomp, 권한 상승 제한 및 capability 제거를 명시한다.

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

### 15. 관측 계정의 Secret 접근 제거 (8점)

`exam`의 ServiceAccount `observer`는 RoleBinding `observer`를 통해 같은 이름의 Role을 사용한다. 이 Role은 현재 Pod와 Secret에 `get`, `list`, `watch`를 허용한다. 기존 RoleBinding과 Pod 권한을 유지하고 Secret 권한을 제거한다.

**확인 기준** 계정으로 Pod 조회와 watch가 가능하고 Secret의 get과 list는 거부된다.

<details><summary>풀이 예시</summary>

같은 RoleBinding이 가리키는 Role의 규칙만 좁히면 배포된 서비스 계정 연결을 유지할 수 있다.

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
