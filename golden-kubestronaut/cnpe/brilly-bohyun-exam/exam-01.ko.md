# CNPE 예제 시험 01

[English](exam-01.en.md)

> 공개 시험 범위를 바탕으로 이 예제 시험을 위해 새로 작성한 비공식 연습 문제다. 작성에 AI를 활용했으며 저장소의 [LICENSE](../../../LICENSE)를 따른다.

CNPE(Certified Cloud Native Platform Engineer) 실습 과제 15개다. 120분 동안 풀고 각 과제의 **확인 기준**을 충족하면 표시된 점수를 부여한다.

문제에 나온 기존 리소스와 네임스페이스는 준비되어 있다고 가정한다. 기본 작업 네임스페이스는 `exam`이며 Argo CD, Argo Rollouts, Argo Workflows, Prometheus가 설치되어 있다.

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

### 1. 테넌트 기본 리소스와 상한 (7점)

`tenant`에 컨테이너별 기본 요청량(CPU `100m`, 메모리 `64Mi`)과 기본 제한(CPU `500m`, 메모리 `256Mi`)을 설정한다. 전체 요청량은 CPU `1`과 메모리 `512Mi`로 제한하고, Pod는 최대 6개를 허용한다. 두 리소스 이름은 `tenant-defaults`, `tenant-budget`이다.

**확인 기준** 리소스 명세에 네 기본값과 세 상한이 있고, 리소스 설정이 없는 Pod를 서버 측 dry-run으로 생성하면 기본값이 채워진다.

<details><summary>풀이 예시</summary>

컨테이너 기본값은 LimitRange, 네임스페이스 합계는 ResourceQuota로 적용한다.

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

### 2. 재시작 후에도 유지되는 작업 데이터 (8점)

Deployment `notebook`의 `nginx` 컨테이너에 기본 StorageClass를 사용하는 `1Gi` 크기의 `ReadWriteOnce` PVC `notebook-data`를 `/data`에 마운트한다. 파일 `/data/proof`에 `cnpe`를 기록하고 Deployment를 재시작한다.

**확인 기준** PVC가 `Bound`이고 롤아웃 후 새 Pod에서 `/data/proof`를 읽으면 `cnpe`가 출력된다.

<details><summary>풀이 예시</summary>

PVC를 Pod 템플릿에 연결하면 교체된 Pod도 같은 볼륨을 사용한다.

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

## GitOps와 지속적 전달

### 3. Argo CD 자동 동기화 (6점)

`argocd`에 로컬 클러스터의 `exam`으로 배포할 수 있는 `default` AppProject가 있다. Application `catalog`를 만들고 Git 저장소 `http://git.cnpe-system.svc.cluster.local/cgi-bin/git/platform.git`의 `main` 브랜치 `argo` 경로를 `exam`으로 배포한다. 이 경로에는 `data.track=main`인 ConfigMap `catalog`가 선언되어 있다. 자동 동기화, 라이브 변경 자동 복구, Git에서 제거된 리소스의 자동 정리를 활성화한다.

**확인 기준** Application은 `Synced` 상태이고 자동 정리가 활성화되어 있다. ConfigMap `catalog`의 `data.track`을 임의 값으로 변경하면 컨트롤러가 `main`으로 복구한다.

<details><summary>풀이 예시</summary>

`selfHeal`이 Git 변경 없이 발생한 드리프트를 되돌리고, `prune`은 Git에서 제거된 관리 대상 리소스를 정리한다.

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

### 4. Argo CD 프로젝트의 배포 경계 (6점)

`argocd`에 AppProject `stage-delivery`를 만든다. 3번의 Git 저장소만 허용하고, 현재 클러스터의 `stage`만 배포 대상으로 허용한다. 클러스터 범위 리소스를 제외하고 네임스페이스 범위 리소스 중 Deployment, Service, ConfigMap만 허용한다. 3번 Application의 프로젝트는 유지한다.

**확인 기준** AppProject의 source와 destination에 각각 허용 항목이 하나이고, 리소스 종류의 allowlist가 요구사항과 일치한다.

<details><summary>풀이 예시</summary>

AppProject에서 배포 대상과 리소스 종류의 권한을 선언한다. Service와 ConfigMap은 core API 그룹에 있다.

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

### 5. 수동 승인을 거치는 블루/그린 배포 (6점)

Service `preview-active`와 `preview-candidate`가 이미 있고 둘 다 `app: preview`를 선택한다. 두 Service를 사용하는 Rollout `preview`를 만든다. `app: preview`, `nginx:1.28-alpine`, 복제본 2개로 첫 버전을 배포하고, 이후 Pod 템플릿에 `release: candidate` 애너테이션(annotation)을 추가해 새 리비전을 만든다. 새 리비전을 승인 대기 상태로 둔다.

**확인 기준** active와 preview Service의 `rollouts-pod-template-hash` 셀렉터가 서로 다르고 Rollout에 일시 정지 사유가 있다.

<details><summary>풀이 예시</summary>

첫 배포 이후에 템플릿을 바꿔야 두 리비전을 비교할 수 있다. `autoPromotionEnabled: false`는 새 리비전을 preview에 둔다.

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

### 6. Kustomize 스테이징 오버레이 (7점)

`/tmp/cnpe-01-kustomize`에 `api` Deployment를 포함하는 Kustomize base와 `stage` 오버레이를 작성한다. base는 `app: api` 셀렉터와 `nginx:1.28-alpine`, 복제본 1개를 사용한다. 오버레이는 `stage` 네임스페이스에 `stage-api` 이름으로 복제본 2개를 배포하고 Pod에 `tier: staging`을 추가한다.

**확인 기준** `kubectl kustomize`로 각각 렌더링할 수 있다. `stage-api` Pod 2개가 Ready이고 base에는 스테이징 설정이 없다.

<details><summary>풀이 예시</summary>

`labels.includeTemplates`를 사용하면 기존 Deployment 셀렉터의 의미를 유지하면서 Pod에 환경 레이블을 추가할 수 있다.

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

## 플랫폼 API와 셀프서비스

### 7. 큐 서비스 요청 API (6점)

`platform.example.org/v1`에 네임스페이스 범위 CRD `queuerequests.platform.example.org`를 만든다. Kind는 `QueueRequest`다. `spec`, `spec.team`, `spec.plan`은 필수다. `team`은 빈 문자열을 거부하고 `plan`은 `standard`, `burst` 중 하나다.

**확인 기준** CRD가 `Established` 상태이고, 잘못된 plan 값이나 빈 team으로 생성하면 API 서버가 스키마 오류를 반환한다.

<details><summary>풀이 예시</summary>

루트 스키마에도 `required: [spec]`를 선언해야 `spec` 전체를 생략한 요청을 거부한다.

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

### 8. 셀프서비스 요청 제출 (6점)

7번 API를 사용한다. `tenant`의 ServiceAccount `queue-portal`에 해당 네임스페이스에서 QueueRequest의 생성과 단건 조회 권한을 준다. 이 계정으로 `invoice-queue`를 생성한다. 팀은 `finance`, plan은 `standard`다.

**확인 기준** 요청 객체가 생성되어 있고 서비스 계정은 `tenant`에서 생성과 조회가 가능하다. 요청 삭제와 `exam`에서의 요청 생성은 거부된다.

<details><summary>풀이 예시</summary>

네임스페이스 Role을 사용해 포털의 접근 범위를 테넌트로 제한한다. 이 과제는 요청을 API에 저장하는 흐름까지 검증한다.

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

### 9. 정기 플랫폼 보고 작업 (6점)

매일 UTC 02:15에 실행되는 CronJob `usage-report`를 정의한다. 실행이 겹치면 다음 실행을 건너뛰고 성공 기록은 1개만 유지한다. 기존 ConfigMap `reporting`에는 `report=daily-usage`가 있다. 이 값을 읽어 출력하고 수동 Job `usage-report-check`로 검증한다.

**확인 기준** CronJob의 시간대, 일정, 동시 실행 설정이 맞고 수동 Job이 완료되어 로그에 `daily-usage`를 남긴다.

<details><summary>풀이 예시</summary>

`timeZone`은 일정 해석 기준을 명시하고, 수동 실행은 다음 예약 시각까지 기다리지 않고 Job 템플릿을 검증한다.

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

### 10. WorkflowTemplate으로 문서 미리보기 배포 (7점)

플랫폼 팀이 팀별 문서 미리보기를 제공한다. `exam`에 Argo WorkflowTemplate `publish-docs-preview`를 작성한다. 실행 시 `space`와 `replicas`를 받아 `docs-<space>` Deployment를 생성한다. 이미지 `nginx:1.28-alpine`을 사용하고 Deployment 셀렉터와 Pod 레이블에 같은 `app: docs-<space>`를 지정한다. 이 템플릿을 Workflow `publish-handbook`에서 `space=handbook`, `replicas=2`로 실행한다. Workflow 실행 계정 `docs-publisher`는 Deployment 생성 권한과 Argo 실행 결과 기록에 필요한 권한만 가져야 한다.

**확인 기준** Workflow가 `Succeeded`이고 `docs-handbook` Deployment의 복제본 2개가 Ready다. Deployment 이름과 Pod 레이블이 `space` 입력에서 결정되고, 실행 계정의 Deployment 수정과 삭제는 거부된다.

<details><summary>풀이 예시</summary>

리소스 템플릿의 `manifest`는 매개변수를 대입한 뒤 Kubernetes 매니페스트로 해석된다. 복제본 수를 따옴표 없이 대입하면 정수 필드로 전달된다. [Argo 리소스 템플릿](https://argo-workflows.readthedocs.io/en/latest/walk-through/kubernetes-resources/), [Workflow RBAC](https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/)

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

## 관측성과 운영

### 11. Prometheus 스크레이프 복구 (6점)

`cnpe-system`의 Deployment `prometheus`에서 `platform` 타깃이 다운 상태다. ConfigMap `prometheus`의 `prometheus.yml`은 `metrics:80/missing`을 스크레이프하지만 이 서버는 `/metrics`에서 `platform_ready_workers` 시계열 두 개를 노출한다. 타깃 주소는 유지하고 스크레이프 경로를 수정한 뒤 설정을 다시 로드한다.

**확인 기준** `up{job="platform"}` 값이 `1`이고 `platform_ready_workers` 시계열 두 개가 조회된다.

<details><summary>풀이 예시</summary>

기존 ConfigMap은 `/missing`을 사용한다. 설정 파일을 수정한 후 재시작하면 `/metrics`를 스크레이프한다.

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

### 12. 준비된 워커 수의 기록 규칙 (7점)

11번을 완료한 뒤 Prometheus의 `rules` ConfigMap에 모든 pool의 `platform_ready_workers`를 합산하는 기록 규칙을 작성한다. 결과 시계열 이름은 `platform:ready_workers:sum`이다.

**확인 기준** 새 시계열을 조회하면 pool별 레이블 없이 값 `5`인 시계열 하나가 반환된다.

<details><summary>풀이 예시</summary>

`sum`으로 풀별 게이지를 전체 합으로 집계한다. Prometheus는 규칙 평가 주기마다 결과를 기록한다.

```bash
kubectl -n cnpe-system patch cm rules --type=merge -p '{"data":{"rules.yml":"groups:\n  - name: workers\n    rules:\n      - record: platform:ready_workers:sum\n        expr: sum(platform_ready_workers)\n"}}'
kubectl -n cnpe-system rollout restart deploy/prometheus
kubectl -n cnpe-system rollout status deploy/prometheus
# In a separate terminal, reopen: kubectl -n cnpe-system port-forward deploy/prometheus 9090:9090
# Allow a scrape and evaluation cycle before querying.
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=platform:ready_workers:sum'
```

</details>

### 13. Service 라우팅 장애 복구 (7점)

Deployment `storefront`의 Pod는 Ready이며 `app: storefront` 레이블이 있다. 같은 이름의 Service는 포트 80을 제공하지만 `app: storefront-old`를 선택해 엔드포인트가 없다. Deployment와 Service의 이름 및 포트를 유지하며 라우팅을 복구한다.

**확인 기준** EndpointSlice에 Ready 엔드포인트가 있고, 클러스터 안에서 `http://storefront/` 요청이 성공한다.

<details><summary>풀이 예시</summary>

Service 셀렉터가 Pod 레이블과 일치하면 EndpointSlice 컨트롤러가 연결할 주소를 등록한다.

```bash
kubectl get pod -l app=storefront --show-labels
kubectl get svc storefront -o jsonpath='{.spec.selector}{"\n"}'
kubectl patch svc storefront --type=merge -p '{"spec":{"selector":{"app":"storefront"}}}'
kubectl get endpointslice -l kubernetes.io/service-name=storefront
kubectl run storefront-check --rm -i --restart=Never --image=busybox:1.37 -- wget -qO- http://storefront/
```

</details>

## 보안과 정책 적용

### 14. 릴리스 노트 전용 읽기 권한 (7점)

`exam`에 ServiceAccount `release-reader`와 ConfigMap `release-notes`가 있다. 같은 이름의 Role과 RoleBinding을 만들어 이 계정이 `release-notes`만 이름으로 읽을 수 있게 한다.

**확인 기준** `release-notes`의 `get`이 허용되고 다른 ConfigMap 단건 조회, ConfigMap 목록 조회, Secret 조회는 모두 거부된다.

<details><summary>풀이 예시</summary>

`resourceNames`와 단건 `get`을 함께 써서 범위를 특정 객체 한 개로 제한한다.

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

### 15. ConfigMap 소유자 레이블 강제 (8점)

ValidatingAdmissionPolicy와 Binding `require-config-owner`를 만든다. `cnpe-policy=enabled`인 네임스페이스에서 ConfigMap을 생성하거나 수정할 때 빈 값이 아닌 `owner` 레이블을 요구하고 위반 요청은 거부한다. `policy-lab`에는 이 네임스페이스 레이블이 있고 `exam`에는 없다.

**확인 기준** `policy-lab`에서 레이블이 없는 요청은 거부하고 `owner=finance`가 있는 요청은 허용한다. `exam`에서는 이 정책이 적용되지 않는다.

<details><summary>풀이 예시</summary>

정책은 필드를 검사하고 Binding의 namespaceSelector가 강제 적용 범위를 좁힌다.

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
