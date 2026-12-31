# CAPA 예제 시험 02

[English](exam-02.en.md)

> 공개 시험 범위를 바탕으로 AI를 활용해 만든 연습 문제다. 실제 시험 문항이 아니며 출제 내용을 보장하지 않는다.
> 리눅스 재단(Linux Foundation)과 CNCF의 공식 자료가 아니다. 라이선스는 저장소의 [LICENSE](../../../LICENSE)를 따른다.

CAPA(Certified Argo Project Associate) 예제 시험 60문항이다.
문항마다 가장 알맞은 답 하나를 고른다. 맨 아래 정답표를 가리고 90분을 정해 두고 풀면 된다.
[Linux Foundation 객관식 시험 안내](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-mc)

## 도메인과 비중

공식 비중에 가깝게 문항 수를 배분했다.
[Linux Foundation CAPA 공식 페이지](https://training.linuxfoundation.org/certification/certified-argo-project-associate-capa/)

| 도메인 | 공식 비중 | 문항 수 | 문항 번호 |
|---|---:|---:|---|
| Argo Workflows | 36% | 22 | 1–22 |
| Argo CD | 34% | 20 | 23–42 |
| Argo Rollouts | 18% | 11 | 43–53 |
| Argo Events | 12% | 7 | 54–60 |
| **합계** | **100%** | **60** | **1–60** |

## Argo Workflows

### 1. DAG에서 `a`가 성공하면 `b`와 `c`가 시작되고 `d`는 `b`에만 의존한다. `b`는 성공했지만 `c`는 아직 실행 중이다. 동시 실행에 제한이 없다면 어떤 작업을 새로 시작할 수 있는가?

- A. `d`
- B. `b`
- C. `a`
- D. 새로 시작할 수 있는 작업이 없다

<details><summary>정답과 설명</summary>

**A**

`d`가 기다리는 유일한 작업은 `b`다. `b`가 성공했으므로 `c`가 끝나기 전에도 `d`를 시작할 수 있다.

</details>

### 2. DAG의 두 분기가 서로 독립적이다. 한쪽에서 작업이 실패해도 다른 쪽의 남은 작업은 시작할 수 있어야 한다. `dag`에 무엇을 설정해야 하는가?

- A. `failFast: false`
- B. `suspend: true`
- C. `failFast: true`
- D. `parallelism: 1`

<details><summary>정답과 설명</summary>

**A**

기본적으로 DAG는 실패를 감지하면 새 작업을 시작하지 않는다. `failFast`를 끄면 독립적인 분기는 끝까지 진행할 수 있다.

</details>

### 3. DAG에서 `test`의 주 컨테이너가 0이 아닌 종료 코드로 끝나 작업이 Failed 상태가 됐다. 이 경우에만 진단 작업을 실행할 `depends` 조건은 무엇인가?

- A. `test.Succeeded`
- B. `test.Failed`
- C. `test.Errored`
- D. `test.Skipped`

<details><summary>정답과 설명</summary>

**B**

Failed는 작업 자체의 실패를 나타낸다. 컨테이너 종료 코드와 무관한 실행 오류는 Errored로 구분한다.

</details>

### 4. 배포하려면 `build`가 반드시 성공해야 한다. `scan`은 성공하거나 `when` 조건에 따라 건너뛰어도 된다. 어떤 `depends` 표현식이 적합한가?

- A. `build.Succeeded && scan.Succeeded`
- B. `build.Succeeded && scan.Omitted`
- C. `build.Succeeded || scan.Skipped`
- D. `build.Succeeded && (scan.Succeeded || scan.Skipped)`

<details><summary>정답과 설명</summary>

**D**

`build`는 반드시 성공해야 한다. `scan`은 성공하거나 `when` 조건이 거짓이어서 건너뛴 경우(Skipped)만 허용한다. `depends`를 충족하지 못한 경우는 Omitted다.

</details>

### 5. 데이터 검증 단계가 `valid`를 반환할 때만 적재 단계를 실행한다. `steps`에서 적재 단계의 어느 필드에 반환값을 비교하는 조건을 적어야 하는가?

- A. `onExit`
- B. `withItems`
- C. `when`
- D. `arguments`

<details><summary>정답과 설명</summary>

**C**

`when`에서 앞 단계의 출력을 비교한다. 조건이 거짓이면 적재 단계를 건너뛴다.

</details>

### 6. `withItems`의 원소가 `{region: east, size: 3}`이다. 현재 원소의 리전 이름만 넘기려면 어떤 값을 써야 하는가?

- A. `{{workflow.region}}`
- B. `{{inputs.region}}`
- C. `{{item.region}}`
- D. `{{item}}`

<details><summary>정답과 설명</summary>

**C**

`item`은 현재 원소 전체다. 객체의 특정 값은 키 이름을 덧붙여 읽는다.

</details>

### 7. `withSequence`에 `start: "3"`과 `end: "6"`을 지정했다. 실패나 재시도가 없다면 템플릿을 몇 번 호출하는가?

- A. 6
- B. 7
- C. 4
- D. 3

<details><summary>정답과 설명</summary>

**C**

시작값과 끝값을 모두 포함하므로 3, 4, 5, 6에 대해 한 번씩 호출한다.

</details>

### 8. 반복 단계 `map`의 각 스크립트가 JSON 객체 하나씩을 표준 출력에 썼다. 반복이 모두 끝난 뒤 `{{steps.map.outputs.result}}`로 어떤 값을 읽을 수 있는가?

- A. 스크립트의 종료 코드 목록
- B. 마지막 반복의 객체 하나
- C. 성공한 반복 횟수
- D. 각 반복의 결과를 모은 JSON 배열

<details><summary>정답과 설명</summary>

**D**

반복 작업의 결과를 배열로 모아 다음 단계에 전달할 수 있다. 각 반복의 표준 출력이 유효한 JSON이어야 한다.

</details>

### 9. 작업이 실패할 때마다 재시도하도록 설정하고 `retryStrategy.limit` 값을 `"2"`로 지정했다. 계속 실패하고 시간 제한이 없다면 최초 실행까지 합쳐 최대 몇 번 시도하는가?

- A. 1
- B. 4
- C. 2
- D. 3

<details><summary>정답과 설명</summary>

**D**

`limit`에는 재시도 횟수를 지정한다. 최초 실행 한 번에 재시도 두 번을 더한다.

</details>

### 10. 여러 단계로 이루어진 Workflow의 전체 실행 시간을 시작 시점부터 15분으로 제한해야 한다. 어느 설정이 적합한가?

- A. Workflow의 `spec.activeDeadlineSeconds: 900`
- B. `spec.parallelism: 15`
- C. 각 컨테이너 템플릿의 `activeDeadlineSeconds: 900`
- D. `spec.ttlStrategy.secondsAfterCompletion: 900`

<details><summary>정답과 설명</summary>

**A**

Workflow에 기한을 지정하면 전체 실행에 적용된다. 각 단계에 15분씩 허용하면 전체 실행 시간은 15분을 넘을 수 있다.

</details>

### 11. 종료 핸들러에서 실행이 성공했을 때와 실패했을 때 알림 내용을 달리하려 한다. 어떤 변수를 참조해야 하는가?

- A. `{{workflow.name}}`
- B. `{{workflow.duration}}`
- C. `{{pod.name}}`
- D. `{{workflow.status}}`

<details><summary>정답과 설명</summary>

**D**

종료 핸들러에서는 `workflow.status`로 Succeeded, Failed, Error 등의 결과를 확인할 수 있다.

</details>

### 12. 이번 실행에서만 전역 파라미터 `region`을 `west`로 바꾸려 한다. `argo submit job.yaml` 명령에 어떤 옵션을 추가해야 하는가?

- A. `--entrypoint west`
- B. `-n west`
- C. `--name west`
- D. `-p region=west`

<details><summary>정답과 설명</summary>

**D**

`-p`는 제출할 때 파라미터 값을 지정한다. `-n`은 Workflow를 생성할 네임스페이스를 선택한다.

</details>

### 13. 여러 팀이 공통 빌드 절차를 복사하지 않고 클러스터의 모든 네임스페이스에서 참조하려 한다. 어떤 리소스에 이 절차를 정의해야 하는가?

- A. `Workflow`
- B. `ClusterWorkflowTemplate`
- C. `WorkflowTemplate`
- D. `CronWorkflow`

<details><summary>정답과 설명</summary>

**B**

ClusterWorkflowTemplate은 클러스터 범위의 리소스다. WorkflowTemplate은 같은 네임스페이스에서 참조한다.

</details>

### 14. DAG 작업과 같은 네임스페이스에 WorkflowTemplate `tools`가 있다. 이 리소스에서 `lint` 템플릿만 호출하려면 작업에 어떤 참조를 넣어야 하는가?

- A. `templateRef: {name: tools, template: lint}`
- B. `templateRef: {name: lint, template: tools}`
- C. `template: tools`
- D. `workflowTemplateRef: {name: tools}`

<details><summary>정답과 설명</summary>

**A**

`templateRef.name`은 외부 리소스 이름이고 `templateRef.template`은 그 안에서 호출할 템플릿 이름이다.

</details>

### 15. 새 Workflow가 기존 WorkflowTemplate의 진입점과 전체 실행 절차를 그대로 사용한다. `spec`에서 어떤 필드로 이 리소스를 참조해야 하는가?

- A. `entrypoint`
- B. `templateRef`
- C. `artifactRepositoryRef`
- D. `workflowTemplateRef`

<details><summary>정답과 설명</summary>

**D**

`workflowTemplateRef`로 전체 명세를 가져올 수 있다. 한 단계에서 특정 템플릿만 가져올 때는 `templateRef`를 쓴다.

</details>

### 16. CronWorkflow를 매시간 실행한다. 이전 실행이 끝나지 않았으면 이번 일정은 건너뛰고 이전 실행을 유지해야 한다. 어떤 `concurrencyPolicy`가 적합한가?

- A. `Allow`
- B. `Forbid`
- C. `Parallel`
- D. `Replace`

<details><summary>정답과 설명</summary>

**B**

Forbid는 실행이 겹칠 때 새 Workflow를 만들지 않는다. Replace는 기존 실행을 종료하고 새로 시작한다.

</details>

### 17. CronWorkflow의 예약 실행을 잠시 중단하되 이미 실행 중인 Workflow는 끝까지 진행해야 한다. 어느 값을 바꿔야 하는가?

- A. `spec.successfulJobsHistoryLimit: 0`
- B. CronWorkflow의 `spec.suspend: true`
- C. `spec.workflowSpec.suspend: true`
- D. `spec.concurrencyPolicy: Replace`

<details><summary>정답과 설명</summary>

**B**

CronWorkflow의 일정을 일시 중지하면 새 Workflow가 생성되지 않는다. 내부 `workflowSpec`의 설정은 생성되는 Workflow 자체에 적용된다.

</details>

### 18. S3에 이미 압축된 파일을 저장한다. Argo가 출력 아티팩트를 다시 tar로 묶거나 압축하지 않게 하려면 어떤 설정을 써야 하는가?

- A. `archive: {none: {}}`
- B. `archiveLogs: false`
- C. `archive: {tar: {compressionLevel: 0}}`
- D. `optional: true`

<details><summary>정답과 설명</summary>

**A**

`none`은 파일을 그대로 저장한다. tar의 압축 수준을 0으로 설정해도 tar 형식으로 묶는 과정은 남는다.

</details>

### 19. DAG의 `extract` 작업은 행 수를 출력 파라미터 `rows`에 담고 파일을 아티팩트 `table`로 저장한다. 표준 출력에는 로그만 남긴다. 파일을 읽지 않고 행 수만 넘기려면 무엇을 참조해야 하는가?

- A. `{{steps.extract.outputs.parameters.rows}}`
- B. `{{tasks.extract.outputs.artifacts.table}}`
- C. `{{tasks.extract.outputs.result}}`
- D. `{{tasks.extract.outputs.parameters.rows}}`

<details><summary>정답과 설명</summary>

**D**

`outputs.parameters` 아래에서 이름으로 행 수를 참조한다. 이 작업에서 `outputs.result`를 읽으면 표준 출력에 남긴 로그가 나온다.

</details>

### 20. 서로 다른 Workflow가 같은 버킷에 `report.csv`를 저장한다. 같은 이름으로 Workflow를 다시 만들어도 실행마다 경로가 달라야 한다. 객체 키에 어떤 값을 넣어야 하는가?

- A. `{{workflow.serviceAccountName}}`
- B. `{{workflow.namespace}}`
- C. `{{workflow.uid}}`
- D. `{{workflow.name}}`

<details><summary>정답과 설명</summary>

**C**

리소스를 다시 생성하면 이름은 같아도 UID는 달라진다. 실행별 UID를 경로에 넣으면 이전 결과를 덮어쓰지 않는다.

</details>

### 21. Workflow의 작업 Pod가 `reports` 서비스 계정으로 Kubernetes API를 호출해야 한다. 개별 템플릿에 별도 설정이 없을 때 어느 필드를 지정해야 하는가?

- A. `spec.serviceAccountName`
- B. `metadata.namespace`
- C. `spec.imagePullSecrets`
- D. `spec.nodeSelector`

<details><summary>정답과 설명</summary>

**A**

`serviceAccountName`은 Pod가 사용할 서비스 계정을 정한다. 필요한 API 권한은 해당 계정에 별도로 부여해야 한다.

</details>

### 22. Workflow `batch`가 승인 단계에서 대기 중이다. 새로 만들지 않고 이어서 실행하려면 어떤 명령을 써야 하는가?

- A. `argo resume batch`
- B. `argo resubmit batch`
- C. `argo get batch`
- D. `argo stop batch`

<details><summary>정답과 설명</summary>

**A**

`resume`은 대기 중인 실행을 재개한다. `resubmit`은 이전 명세를 바탕으로 새 Workflow를 만든다.

</details>

## Argo CD

### 23. 팀은 원하는 상태를 Git에 기록한다. Argo CD는 이를 클러스터의 실제 상태와 주기적으로 비교한다. 다음 상태 조정 주기까지 기다리지 않고 새 커밋을 감지하려면 무엇을 구성해야 하는가?

- A. Application의 재시도 간격
- B. 리소스 자동 삭제(Pruning)
- C. Deployment의 준비 상태 프로브
- D. Git 제공자가 Argo CD로 보내는 푸시 웹훅

<details><summary>정답과 설명</summary>

**D**

Argo CD는 웹훅을 받으면 관련 애플리케이션의 상태를 다시 확인한다. 변경 사항을 실제로 적용할지는 동기화 정책에 달려 있다.

</details>

### 24. Argo CD가 웹훅을 받고 새 커밋에 기록된 상태와 클러스터의 실제 상태가 다름을 확인했다. 수동 동기화 정책이고 아무도 동기화를 요청하지 않았다면 어떤 결과가 예상되는가?

- A. 기존 리소스가 모두 삭제된다
- B. 새 커밋이 즉시 적용된다
- C. OutOfSync로 표시되고 기존 리소스는 유지된다
- D. Git 커밋이 자동으로 취소된다

<details><summary>정답과 설명</summary>

**C**

상태를 다시 확인하는 일과 매니페스트를 적용하는 일은 별개다. 수동 정책에서는 동기화 요청이 있어야 적용된다.

</details>

### 25. 등록된 클러스터의 API 서버 주소 대신 클러스터 이름 `east`를 사용하려 한다. `spec.destination`에서 어떤 필드를 설정해야 하는가?

- A. `namespace`
- B. `name`
- C. `project`
- D. `server`

<details><summary>정답과 설명</summary>

**B**

`name`은 등록한 클러스터 이름을 받는다. `server`는 API 서버 주소로 대상을 지정할 때 쓴다.

</details>

### 26. `dev` 프로젝트에서 운영 클러스터에 배포하지 못하게 하되 개발 클러스터에는 배포를 허용한다. 어떤 AppProject 설정이 필요한가?

- A. `spec.sourceRepos`
- B. `spec.sourceNamespaces`
- C. `spec.destinations`
- D. `spec.namespaceResourceBlacklist`

<details><summary>정답과 설명</summary>

**C**

배포를 허용할 클러스터와 네임스페이스 조합을 `destinations`에 지정한다. `sourceNamespaces`에는 Application을 생성할 수 있는 네임스페이스를 지정한다.

</details>

### 27. 네임스페이스 범위의 리소스는 모두 허용하고 클러스터 범위에서는 Namespace만 허용하려 한다. AppProject의 어떤 목록에 Namespace를 추가해야 하는가?

- A. `namespaceResourceBlacklist`
- B. `clusterResourceWhitelist`
- C. `sourceRepos`
- D. `namespaceResourceWhitelist`

<details><summary>정답과 설명</summary>

**B**

Namespace 자체는 클러스터 범위 리소스다. 네임스페이스 범위의 허용 목록은 그 안에 생성되는 리소스에만 적용된다.

</details>

### 28. Git에 일반 YAML 파일만 있다. 지정한 디렉터리와 모든 하위 디렉터리에서 매니페스트를 읽으려면 어떤 값을 설정해야 하는가?

- A. `spec.source.helm.skipCrds: false`
- B. `spec.source.path: "**"`
- C. `spec.syncPolicy.automated.prune: true`
- D. `spec.source.directory.recurse: true`

<details><summary>정답과 설명</summary>

**D**

일반 디렉터리 방식을 쓰면 기본적으로 지정한 경로 바로 아래의 파일만 읽는다. 재귀 탐색을 켜면 하위 디렉터리도 포함한다.

</details>

### 29. Git의 `charts/shop`에 `Chart.yaml`과 `templates/`가 있다. 별도 Helm 저장소 없이 이 차트를 배포할 때 `spec.source`에 어떤 조합을 써야 하는가?

- A. Git URL과 `chart: charts/shop`
- B. Git URL과 `path: charts/shop/templates`
- C. Git URL과 `path: charts/shop/Chart.yaml`
- D. Git URL과 `path: charts/shop`

<details><summary>정답과 설명</summary>

**D**

Git에서 차트를 가져올 때는 차트의 루트 디렉터리를 지정한다. `chart`는 Helm 저장소에서 차트 이름으로 가져올 때 쓴다.

</details>

### 30. Helm 차트에서 같은 키에 서로 다른 값을 지정했다. `valueFiles`에는 `blue`, `valuesObject`에는 `green`, `parameters`에는 `red`를 지정했다. 렌더링할 때 어떤 값이 적용되는가?

- A. `red`
- B. `blue`
- C. `null`
- D. `green`

<details><summary>정답과 설명</summary>

**A**

세 방식 중 `parameters`의 우선순위가 가장 높다. 이 항목을 제거하면 `valuesObject`의 값이 적용된다.

</details>

### 31. 환경별 Helm 값 파일이 있으면 적용하고 없어도 렌더링을 계속해야 한다. 누락된 파일만 건너뛰려면 어떤 옵션이 필요한가?

- A. `skipSchemaValidation: true`
- B. `ignoreMissingValueFiles: true`
- C. `passCredentials: true`
- D. `skipCrds: true`

<details><summary>정답과 설명</summary>

**B**

`ignoreMissingValueFiles`를 켜면 존재하지 않는 값 파일을 Helm에 넘기지 않는다. 스키마 검증을 꺼도 누락된 파일 문제는 해결되지 않는다.

</details>

### 32. Kustomize를 사용하는 Application에서 공통 설정 파일을 수정하지 않고 이미지 태그만 재정의하려 한다. 어느 필드를 써야 하는가?

- A. `spec.source.kustomize.nameSuffix`
- B. `spec.source.targetRevision`
- C. `spec.source.helm.parameters`
- D. `spec.source.kustomize.images`

<details><summary>정답과 설명</summary>

**D**

`images`에 이미지 이름과 새 태그를 지정할 수 있다. `targetRevision`은 매니페스트를 가져올 Git 리비전을 선택한다.

</details>

### 33. Kustomize가 관리하는 리소스 이름 앞에 일괄적으로 `qa-`를 붙여야 한다. 어떤 설정이 적합한가?

- A. `namePrefix: qa-`
- B. `namespace: qa-`
- C. `commonLabels: {env: qa-}`
- D. `nameSuffix: qa-`

<details><summary>정답과 설명</summary>

**A**

`namePrefix`는 이름 앞에 붙고 `nameSuffix`는 이름 뒤에 붙는다. 레이블은 이름을 바꾸지 않는다.

</details>

### 34. 자동 동기화와 리소스 자동 삭제(`prune`)를 켰다. 새 커밋에서 관리 대상이 0개가 되자 자동 삭제가 차단됐다. 의도적으로 마지막 리소스까지 삭제하려면 어떤 자동 동기화 옵션을 켜야 하는가?

- A. `PruneLast=true`
- B. `allowEmpty: true`
- C. `CreateNamespace=true`
- D. `selfHeal: true`

<details><summary>정답과 설명</summary>

**B**

기본 보호 장치는 원하는 리소스가 하나도 없을 때 전체 삭제를 막는다. `prune`과 함께 `allowEmpty`를 켜야 이 경우에도 삭제할 수 있다.

</details>

### 35. HPA가 Deployment의 복제본 수를 계속 조절한다. 동기화 상태를 비교할 때 이 필드만 무시하려면 `ignoreDifferences`의 `jsonPointers`에 무엇을 추가해야 하는가?

- A. `/spec/template`
- B. `/status/replicas`
- C. `/spec/replicas`
- D. `/spec`

<details><summary>정답과 설명</summary>

**C**

HPA는 `spec.replicas` 값을 바꿔 목표 복제본 수를 조절한다. `/spec` 전체를 제외하면 이미지 변경 같은 차이까지 놓칠 수 있다.

</details>

### 36. 기존 Deployment의 `spec.replicas`를 `ignoreDifferences`에 등록했다. 이미지 변경을 동기화할 때도 현재 복제본 수를 Git에 지정한 값으로 덮어쓰지 않으려면 어떤 옵션을 추가해야 하는가?

- A. `PruneLast=true`
- B. `RespectIgnoreDifferences=true`
- C. `CreateNamespace=true`
- D. `Validate=false`

<details><summary>정답과 설명</summary>

**B**

기본 설정에서는 Git과 클러스터의 상태를 비교할 때만 해당 필드의 차이를 무시한다. 이 옵션을 켜면 이미 존재하는 리소스에 변경을 적용할 때도 해당 필드를 덮어쓰지 않는다.

</details>

### 37. 리소스 수천 개 중 일부만 변경된다. 동기화할 때 차이가 있는 리소스만 적용해 API 서버 부하를 줄이려면 무엇을 설정해야 하는가?

- A. `ApplyOutOfSyncOnly=true`
- B. `PruneLast=true`
- C. `Validate=false`
- D. `Replace=true`

<details><summary>정답과 설명</summary>

**A**

`ApplyOutOfSyncOnly`를 켜면 이미 원하는 상태와 일치하는 리소스는 다시 적용하지 않는다. 이 옵션을 사용해도 동기화 훅은 실행된다.

</details>

### 38. 동기화가 성공하고 모든 애플리케이션 리소스가 정상 상태가 된 뒤 통합 테스트 Job을 실행하려 한다. 어떤 훅이 적합한가?

- A. `PreSync`
- B. `Sync`
- C. `SyncFail`
- D. `PostSync`

<details><summary>정답과 설명</summary>

**D**

PostSync는 동기화가 성공하고 리소스가 정상 상태가 될 때까지 기다린다. Sync 훅은 일반 리소스를 적용하는 단계에서 실행된다.

</details>

### 39. PreSync Job의 웨이브가 5이고 일반 Sync 리소스의 웨이브가 -2다. 전체 동기화에서 어느 쪽을 먼저 처리하며 그 이유는 무엇인가?

- A. 음수 웨이브가 훅보다 우선이므로 Sync 리소스
- B. 단계가 다르므로 동시에 실행한다
- C. 단계가 우선이므로 PreSync Job
- D. 번호가 작으므로 Sync 리소스

<details><summary>정답과 설명</summary>

**C**

실행 순서를 정할 때는 동기화 단계를 먼저 따진다. 웨이브 번호는 같은 단계 안에서만 비교한다.

</details>

### 40. 전체 동기화에서는 실행되던 PreSync Job이 Deployment 하나만 선택해 동기화할 때 실행되지 않았다. 그 이유는 무엇인가?

- A. Job에는 음수 웨이브가 필수다
- B. 리소스를 선택해 동기화할 때는 훅이 실행되지 않는다
- C. PreSync는 자동 동기화에서만 실행된다
- D. Deployment는 훅을 지원하지 않는다

<details><summary>정답과 설명</summary>

**B**

Deployment 하나만 지정해 동기화하면 훅은 실행되지 않는다. 마이그레이션 훅이 필요하다면 전체 동기화를 실행해야 한다.

</details>

### 41. `cart`를 동기화하기 전에 클러스터의 리소스와 적용할 매니페스트가 어느 줄에서 다른지 확인하려 한다. 어떤 명령을 써야 하는가?

- A. `argocd app delete cart`
- B. `argocd app sync cart`
- C. `argocd app diff cart`
- D. `argocd app history cart`

<details><summary>정답과 설명</summary>

**C**

`diff`는 변경할 내용을 비교해서 보여 준다. `history`는 이전 배포 이력을 보여 준다.

</details>

### 42. Git의 매니페스트에 잘못된 이미지 태그가 남아 있다. Argo CD의 자동 동기화와 자체 복구가 켜져 있다. 이전 버전을 계속 사용하려면 무엇을 변경해야 하는가?

- A. 클러스터의 Deployment만 수정한다
- B. 새 버전의 Pod만 삭제한다
- C. Git에서 이전 이미지 태그로 되돌리는 커밋을 만든다
- D. Application 상태만 새로 고친다

<details><summary>정답과 설명</summary>

**C**

자체 복구가 켜져 있으면 Argo CD는 클러스터의 설정을 Git에 맞춘다. 클러스터에서만 이전 버전으로 되돌리면 Argo CD가 잘못된 태그를 다시 적용할 수 있다.

</details>

## Argo Rollouts

### 43. 블루그린 배포에서 새 버전 검증이 끝났다. 기존 사용자 요청을 새 ReplicaSet으로 전환할 때 컨트롤러가 변경하는 것은 무엇인가?

- A. 활성 Service의 셀렉터
- B. 미리 보기용 Service의 포트
- C. 클러스터의 기본 DNS 도메인
- D. 기존 Pod의 컨테이너 이미지

<details><summary>정답과 설명</summary>

**A**

컨트롤러는 활성 Service가 새 ReplicaSet의 Pod를 선택하도록 셀렉터를 갱신한다. 기존 Pod의 이미지를 제자리에서 바꾸지 않는다.

</details>

### 44. 블루그린 전환 직후 일부 노드에 이전 라우팅 규칙이 남아 있다. 이전 ReplicaSet을 축소하기까지 얼마나 기다릴지 정하는 필드는 무엇인가?

- A. `scaleDownDelaySeconds`
- B. `progressDeadlineSeconds`
- C. `minReadySeconds`
- D. `autoPromotionSeconds`

<details><summary>정답과 설명</summary>

**A**

새 라우팅 규칙이 전파되는 동안 이전 Pod가 요청을 처리할 수 있도록 축소를 늦춘다. 자동 승격 시간은 전환 전에 적용된다.

</details>

### 45. 평소 복제본은 20개지만 블루그린 배포의 사전 검증에는 새 Pod 2개만 쓰려 한다. 승격 시에는 원래 규모로 늘려야 한다. 어떤 설정이 적합한가?

- A. `scaleDownDelaySeconds: 2`
- B. `revisionHistoryLimit: 2`
- C. `previewReplicaCount: 2`
- D. `spec.replicas: 2`

<details><summary>정답과 설명</summary>

**C**

`previewReplicaCount`는 미리 보기 단계의 규모를 정한다. `spec.replicas`를 줄이면 승격 후의 목표 규모도 줄어든다.

</details>

### 46. 활성 Service를 전환하기 전에 미리 보기용 Service에 요청을 보내 응답을 검증한다. 자동 승격 타이머는 설정하지 않았다. 검사를 통과한 뒤에만 전환하려면 어느 필드에 분석을 설정해야 하는가?

- A. `prePromotionAnalysis`
- B. `autoPromotionSeconds`
- C. `postPromotionAnalysis`
- D. `previewService`

<details><summary>정답과 설명</summary>

**A**

승격 전 분석은 새 버전이 준비된 뒤 트래픽을 전환하기 전에 실행된다. 승격 후 분석은 실제 전환 이후에 시작된다.

</details>

### 47. 카나리 배포 중 `pause: {duration: 2m}` 단계에 도달했다. 다른 대기 조건이 없고 운영자가 개입하지 않으면 어떻게 되는가?

- A. 승격 명령을 무기한 기다린다
- B. 2분 뒤 배포를 중단한다
- C. 2분 뒤 다음 단계로 진행한다
- D. 2초 뒤 다음 단계로 진행한다

<details><summary>정답과 설명</summary>

**C**

`m`은 분을 뜻한다. 지정한 시간이 지나면 일시 중지가 자동으로 해제된다.

</details>

### 48. `shop`이 첫 번째 수동 승인 단계에서 기다리고 있다. 이후의 분석과 승인 단계는 그대로 거치려면 어떤 명령을 실행해야 하는가?

- A. `kubectl argo rollouts promote shop --full`
- B. `kubectl argo rollouts promote shop`
- C. `kubectl argo rollouts get rollout shop`
- D. `kubectl argo rollouts abort shop`

<details><summary>정답과 설명</summary>

**B**

일반 승격은 현재 대기를 해제한다. `--full`을 지정하면 남은 단계와 분석을 건너뛴다.

</details>

### 49. 복제본이 4개인 서비스에서 카나리 Pod 수와 무관하게 라우팅 가중치를 5%로 지정하려 한다. 어떤 구성이 필요한가?

- A. 기본 Service와 복제본 비율만 사용
- B. `maxSurge`를 5%로 설정
- C. `maxUnavailable`을 5%로 설정
- D. 지원되는 트래픽 라우터 연동

<details><summary>정답과 설명</summary>

**D**

라우터를 연동하면 Pod 수와 별개로 카나리에 보낼 요청의 비율을 정할 수 있다. 복제본이 4개라면 카나리 Pod 수만 조절해서는 이 비율을 5%로 맞출 수 없다.

</details>

### 50. 카나리 배포 중 오류율을 계속 측정하되 매번 측정이 끝날 때까지 기다리지 않고 다음 단계로 넘어가려 한다. 어디에 분석을 정의해야 하는가?

- A. `spec.strategy.blueGreen.postPromotionAnalysis`
- B. `spec.strategy.canary.analysis`
- C. `spec.strategy.blueGreen.prePromotionAnalysis`
- D. `spec.strategy.canary.steps[].analysis`

<details><summary>정답과 설명</summary>

**B**

카나리 전략 바로 아래의 분석은 백그라운드에서 실행된다. 단계 목록에 넣으면 해당 단계에서 결과를 기다린다.

</details>

### 51. 네임스페이스가 서로 다른 Rollout들이 하나의 분석 정의를 공유해야 한다. 어떤 리소스를 참조해야 하는가?

- A. `ClusterAnalysisTemplate`
- B. `ClusterWorkflowTemplate`
- C. `AnalysisRun`
- D. `AnalysisTemplate`

<details><summary>정답과 설명</summary>

**A**

ClusterAnalysisTemplate은 클러스터 범위에 정의된다. 각 실행의 측정 결과는 별도의 AnalysisRun에 기록된다.

</details>

### 52. 지표 하나를 `count: 5`, `interval: 1m`으로 설정했다. 조기 종료 조건을 충족하지 않으면 어떤 간격으로 몇 번 측정하는가?

- A. 5분 간격으로 총 1회
- B. 1분 간격으로 무기한
- C. 1분 간격으로 총 5회
- D. 1분 동안 매초 5회

<details><summary>정답과 설명</summary>

**C**

`count`는 총 측정 횟수이고 `interval`은 측정 사이의 간격이다. 측정 횟수와 전체 소요 시간은 다르다.

</details>

### 53. 카나리 배포에서 인라인 분석 결과에 따라 다음 단계로 진행할지 결정한다. 분석의 최종 상태가 `Inconclusive`라면 배포는 어떻게 되는가?

- A. 즉시 실패로 처리하고 배포를 중단한다
- B. 분석 템플릿을 삭제한다
- C. 다음 단계로 자동 승격한다
- D. 배포를 일시 중지한다

<details><summary>정답과 설명</summary>

**D**

분석 결과만으로 성공이나 실패를 확정할 수 없으므로 배포를 멈추고 판단을 기다린다. Failed로 끝나면 배포를 중단한다.

</details>

## Argo Events

### 54. Sensor에 `build`와 `scan` 두 의존성이 있고 트리거의 `conditions`를 생략했다. 지금까지 `build` 이벤트만 도착했다면 어떻게 되는가?

- A. 즉시 트리거를 실행한다
- B. `scan` 이벤트도 기다린다
- C. `build` 이벤트를 거부한다
- D. 두 번째 `build` 이벤트를 기다린다

<details><summary>정답과 설명</summary>

**B**

기본 조건은 모든 의존성의 논리곱이다. 같은 종류의 이벤트가 두 번 와도 다른 의존성을 충족하지 못한다.

</details>

### 55. `push`와 `manual` 중 어느 이벤트가 와도 작업을 실행해야 한다. 두 이름은 Sensor의 의존성 이름이다. 어떤 트리거 조건이 적합한가?

- A. `push`
- B. `manual`
- C. `push && manual`
- D. `push || manual`

<details><summary>정답과 설명</summary>

**D**

논리합은 둘 중 하나만 충족해도 참이다. 논리곱은 두 종류의 이벤트가 모두 필요하다.

</details>

### 56. 웹훅의 이벤트 데이터가 `{"body":{"tag":"v2"}}`이다. 트리거 파라미터의 `src.dataKey`에 어떤 경로를 지정해야 `v2`를 읽을 수 있는가?

- A. `context.tag`
- B. `body.tag`
- C. `tag`
- D. `data.body.tag`

<details><summary>정답과 설명</summary>

**B**

`dataKey`는 이벤트 데이터의 루트에서 시작한다. 여기서는 `body` 안에 `tag`가 있으므로 `data`를 한 번 더 붙이지 않는다.

</details>

### 57. Workflow를 제출할 때 첫 번째 전역 파라미터에 이벤트에서 읽은 값을 넣으려 한다. 트리거 파라미터의 `dest`에 어떤 경로를 써야 하는가?

- A. `spec.arguments.parameters.0.name`
- B. `spec.arguments.parameters.1.value`
- C. `spec.arguments.parameters.0.value`
- D. `metadata.name`

<details><summary>정답과 설명</summary>

**C**

배열 인덱스는 0부터 시작한다. `name`을 바꾸면 파라미터 이름이 달라지므로 `value`에 값을 넣는다.

</details>

### 58. 웹훅에서 `body.region`은 선택 항목이다. 이 항목이 없을 때만 `east`를 기본값으로 사용하려 한다. 트리거 파라미터에서 `src.dataKey`와 함께 어떤 필드를 설정해야 하는가?

- A. `operation`
- B. `src.dependencyName`
- C. `src.value`
- D. `dest`

<details><summary>정답과 설명</summary>

**C**

키를 찾지 못하면 `src.value`를 기본값으로 사용할 수 있다. `dest`는 값을 기록할 대상 경로다.

</details>

### 59. 이벤트의 본문 대신 CloudEvents 메타데이터의 `id`를 추적용 파라미터로 전달하려 한다. 어떤 설정이 적합한가?

- A. `dataKey: body.id`
- B. `contextKey: id`
- C. `dependencyName: id`
- D. `dataKey: id`

<details><summary>정답과 설명</summary>

**B**

`contextKey`는 이벤트의 컨텍스트에서 값을 읽는다. `dataKey`는 본문 등 이벤트 데이터 안에서 값을 찾는다.

</details>

### 60. Sensor가 Workflow를 정상적으로 만들었지만 Workflow의 작업 Pod가 ConfigMap을 읽지 못한다. 오류에는 작업 Pod의 서비스 계정이 나온다. 어느 계정의 읽기 권한을 점검해야 하는가?

- A. Workflow의 작업 Pod가 사용하는 계정
- B. EventBus의 계정
- C. Sensor의 계정
- D. EventSource의 계정

<details><summary>정답과 설명</summary>

**A**

Workflow를 제출하는 주체와 작업을 실행하는 주체는 다를 수 있다. ConfigMap을 조회한 쪽은 이미 생성된 Workflow의 Pod다.

</details>

## 참고 자료

- **1–22번**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Enhanced Depends](https://argo-workflows.readthedocs.io/en/latest/enhanced-depends-logic/), [Variables](https://argo-workflows.readthedocs.io/en/latest/variables/), [Retries](https://argo-workflows.readthedocs.io/en/latest/retries/), [Cluster Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/cluster-workflow-templates/)
- **23–42번**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Diffing](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/), [Directory](https://argo-cd.readthedocs.io/en/stable/user-guide/directory/), [Webhooks](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/)
- **43–53번**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/), [Specification](https://argo-rollouts.readthedocs.io/en/stable/features/specification/)
- **54–60번**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Argo Workflow Trigger](https://argoproj.github.io/argo-events/sensors/triggers/argo-workflow/)

## 전체 정답표

<details><summary>전체 정답표 펼치기</summary>

| 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 |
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
