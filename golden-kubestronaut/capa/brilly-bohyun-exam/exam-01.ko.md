# CAPA 예제 시험 01

[English](exam-01.en.md)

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

### 1. 매일 수집한 로그를 정제한 뒤 통계를 계산한다. 각 작업은 별도의 컨테이너에서 실행하며 선행 작업이 성공하면 다음 작업을 시작한다. 어떤 도구가 이 요구를 충족하는가?

- A. Argo CD
- B. Argo Workflows
- C. Argo Rollouts
- D. Argo Events

<details><summary>정답과 설명</summary>

**B**

Argo Workflows는 컨테이너로 실행할 작업과 실행 순서를 정의한다. Argo Events는 로그가 도착했을 때 이 워크플로를 시작하는 데 쓸 수 있다.

</details>

### 2. 같은 처리 절차를 어제와 오늘 한 번씩 실행했다. 오늘 실행한 작업의 단계별 상태를 확인하려면 어떤 리소스를 조회해야 하는가?

- A. `CronWorkflow`
- B. `Workflow`
- C. `WorkflowTemplate`
- D. `ClusterWorkflowTemplate`

<details><summary>정답과 설명</summary>

**B**

실행할 때마다 Workflow가 생성되고 각 단계의 상태가 기록된다. WorkflowTemplate에는 여러 번 사용할 실행 절차를 정의한다.

</details>

### 3. Workflow에 `prepare`, `train`, `pipeline` 템플릿이 있다. `pipeline`을 가장 먼저 호출하도록 지정하는 필드는 무엇인가?

- A. `spec.onExit`
- B. `metadata.generateName`
- C. `spec.serviceAccountName`
- D. `spec.entrypoint`

<details><summary>정답과 설명</summary>

**D**

`entrypoint`에 시작할 템플릿 이름을 적는다. `templates` 목록에 먼저 적었다고 먼저 실행되지는 않는다.

</details>

### 4. `steps` 템플릿에서 소스 코드를 체크아웃한 뒤 린트와 단위 테스트를 병렬로 실행하려 한다. 단계를 어떻게 묶어야 하는가?

- A. 체크아웃, 린트, 단위 테스트를 차례로 세 그룹에 나눈다
- B. 첫 그룹에 체크아웃을 두고 다음 그룹에 린트와 단위 테스트를 둔다
- C. 첫 그룹에 체크아웃과 린트를 두고 다음 그룹에 단위 테스트를 둔다
- D. 세 단계를 모두 한 그룹에 둔다

<details><summary>정답과 설명</summary>

**B**

한 그룹의 단계는 병렬로 실행할 수 있다. 그룹을 나누면 앞 그룹의 작업을 마친 뒤 다음 그룹으로 넘어간다.

</details>

### 5. 이미지 빌드는 소스 다운로드만 끝나면 시작하고, 문서 검사는 다운로드와 무관하게 실행한다. 작업별로 선행 작업을 명시하려면 어떤 템플릿 유형을 써야 하는가?

- A. `steps`
- B. `suspend`
- C. `resource`
- D. `dag`

<details><summary>정답과 설명</summary>

**D**

DAG는 작업 간 의존성을 그래프로 표현한다. `steps`에서는 같은 그룹에 속한 단계가 모두 끝나야 다음 그룹을 시작한다.

</details>

### 6. DAG에서 `build`가 성공하면 `linux`와 `mac` 테스트를 실행한다. 두 테스트는 건너뛰지 않는다. 둘 다 성공한 뒤에만 `publish`를 실행하려면 이 작업의 `dependencies`를 어떻게 설정해야 하는가?

- A. `[mac]`
- B. `[linux, mac]`
- C. `[build]`
- D. `[build, linux]`

<details><summary>정답과 설명</summary>

**B**

`linux`와 `mac`을 모두 선행 작업으로 지정하면 두 테스트가 모두 성공한 뒤에만 `publish`가 시작된다. `build`만 지정하면 테스트가 끝나기 전에 배포가 시작될 수 있다.

</details>

### 7. 분석 대상 날짜를 실행할 때마다 바꾼다. Workflow에 전달한 전역 파라미터 `date`를 여러 템플릿에서 직접 읽는 표현식은 무엇인가?

- A. `{{workflow.name}}`
- B. `{{inputs.parameters.date}}`
- C. `{{steps.date.outputs.result}}`
- D. `{{workflow.parameters.date}}`

<details><summary>정답과 설명</summary>

**D**

`workflow.parameters`는 워크플로 전체에서 참조할 수 있다. `inputs.parameters`는 해당 템플릿이 입력으로 받은 값을 가리킨다.

</details>

### 8. 같은 템플릿을 두 번 호출해 서로 다른 리전을 처리한다. 각 호출에서 `inputs.parameters.region`에 넘길 값을 어디에 지정해야 하는가?

- A. 템플릿의 `outputs.parameters`
- B. Workflow의 `metadata.labels`
- C. 각 호출의 `arguments.parameters`
- D. 각 호출의 `dependencies`

<details><summary>정답과 설명</summary>

**C**

템플릿은 `inputs`에 필요한 값을 선언하고 호출하는 쪽은 `arguments`로 실제 값을 넘긴다.

</details>

### 9. `steps` 템플릿의 `version` 단계에서 스크립트가 짧은 버전 문자열만 표준 출력으로 내보낸다. 다음 단계에서 별도 출력 파라미터를 선언하지 않고 이 값을 어떻게 읽을 수 있는가?

- A. `{{workflow.parameters.version}}`
- B. `{{steps.version.outputs.result}}`
- C. `{{steps.version.status}}`
- D. `{{tasks.version.outputs.result}}`

<details><summary>정답과 설명</summary>

**B**

스크립트의 표준 출력은 `outputs.result`에 담긴다. 단계를 참조할 때는 `steps.`로 시작하고 DAG 작업을 참조할 때는 `tasks.`로 시작한다.

</details>

### 10. 프로그램이 처리한 행 수를 `/tmp/count`에 쓰고 표준 출력에는 디버그 로그를 남긴다. 행 수만 출력 파라미터로 전달하려면 무엇을 설정해야 하는가?

- A. `value: /tmp/count`
- B. `valueFrom.jsonPath: /tmp/count`
- C. `valueFrom.path: /tmp/count`
- D. `valueFrom.path: /dev/stderr`

<details><summary>정답과 설명</summary>

**C**

`valueFrom.path`를 지정하면 파일 내용을 읽어 파라미터 값으로 쓴다. 경로 문자열 자체를 넘기면 다음 작업은 행 수를 알 수 없다.

</details>

### 11. 학습 Pod가 만든 800MB 모델 파일을 다른 노드의 평가 Pod에서 읽어야 한다. 공유 볼륨은 없고 아티팩트 저장소가 설정되어 있다. 어떤 방식이 적합한가?

- A. 모델 파일을 출력 아티팩트로 등록하고 평가 작업의 입력 아티팩트로 연결한다
- B. 파일 경로를 전역 파라미터로 넘긴다
- C. 모델 전체를 표준 출력으로 보내 `outputs.result`를 참조한다
- D. 두 Pod에 같은 이름의 `emptyDir`을 각각 만든다

<details><summary>정답과 설명</summary>

**A**

아티팩트 저장소를 거치면 서로 다른 Pod가 파일을 주고받을 수 있다. `emptyDir`은 같은 Pod 안의 컨테이너끼리 공유한다.

</details>

### 12. 빌드 컨테이너가 `/out/app`에 실행 파일을 만든다. Argo가 이 파일을 수집하도록 빌드 템플릿의 어느 항목에 경로를 지정해야 하는가?

- A. `inputs.parameters[].default`
- B. `outputs.parameters[].name`
- C. `inputs.artifacts[].path`
- D. `outputs.artifacts[].path`

<details><summary>정답과 설명</summary>

**D**

출력 아티팩트의 경로는 작업이 만든 파일의 위치다. 입력 아티팩트의 경로는 작업을 시작하기 전에 파일을 내려받을 위치다.

</details>

### 13. DAG의 `compile` 작업이 `binary`라는 아티팩트를 만들었다. 다음 작업에서 입력 아티팩트의 `from`에 어떤 값을 써야 하는가?

- A. `{{tasks.compile.outputs.parameters.binary}}`
- B. `{{tasks.binary.outputs.artifacts.compile}}`
- C. `{{steps.compile.outputs.artifacts.binary}}`
- D. `{{tasks.compile.outputs.artifacts.binary}}`

<details><summary>정답과 설명</summary>

**D**

DAG에서는 `tasks` 뒤에 아티팩트를 만든 작업의 이름을 쓰고 `outputs.artifacts` 뒤에 아티팩트 이름을 쓴다.

</details>

### 14. 세 리전의 이름을 YAML 목록으로 직접 적고 리전마다 같은 작업을 한 번씩 실행하려 한다. 어떤 반복 구문이 적합한가?

- A. `withSequence`
- B. `when`
- C. `withItems`
- D. `depends`

<details><summary>정답과 설명</summary>

**C**

`withItems`는 목록의 원소마다 템플릿을 호출한다. `withSequence`는 시작값과 끝값 등으로 수열을 생성할 때 쓴다.

</details>

### 15. 파일 검색 단계가 실행 중에 JSON 배열을 출력한다. 결과 개수는 미리 알 수 없다. 배열의 각 파일을 별도 작업으로 처리하려면 어떤 필드에 검색 결과를 넘겨야 하는가?

- A. `withSequence.count`
- B. `retryStrategy.limit`
- C. `withParam`
- D. `parallelism`

<details><summary>정답과 설명</summary>

**C**

`withParam`은 JSON 배열을 읽어 원소별로 작업을 실행한다. `parallelism`은 이미 정의된 작업 중 몇 개를 동시에 실행할지 제한한다.

</details>

### 16. 데이터 조각 100개를 모두 처리하되 한 Workflow에서 동시에 실행하는 Pod는 최대 5개로 제한해야 한다. 어떤 설정이 필요한가?

- A. `spec.parallelism: 5`
- B. `spec.activeDeadlineSeconds: 5`
- C. `withSequence.count: 5`
- D. `retryStrategy.limit: 5`

<details><summary>정답과 설명</summary>

**A**

Workflow 수준의 `parallelism`은 동시에 실행할 Pod 수를 제한한다. 반복 횟수를 5로 줄이면 나머지 조각을 처리하지 못한다.

</details>

### 17. 컨테이너 이미지에 별도 스크립트 파일을 넣지 않고 짧은 Python 코드를 YAML에 직접 작성하려 한다. 인터프리터에 코드 파일을 넘겨주는 템플릿 유형은 무엇인가?

- A. `resource`
- B. `script`
- C. `suspend`
- D. `container`

<details><summary>정답과 설명</summary>

**B**

`script`는 `source`의 코드를 임시 파일에 쓰고 지정한 명령에 파일 경로를 넘긴다. 이미지에는 Python이 설치되어 있어야 한다.

</details>

### 18. 운영자가 결과를 확인하고 실행을 재개할 때까지 다음 단계로 넘어가지 않아야 한다. 대기하는 동안 별도의 컨테이너를 실행하지 않으려면 어떤 템플릿을 써야 하는가?

- A. `script`
- B. `resource`
- C. `suspend`
- D. `containerSet`

<details><summary>정답과 설명</summary>

**C**

기간을 지정하지 않은 `suspend` 단계는 재개할 때까지 기다린다. 검토 시간을 예상해 컨테이너에서 대기할 필요가 없다.

</details>

### 19. 파일 변환 작업이 실패하더라도 임시 클라우드 리소스를 정리해야 한다. Workflow가 끝날 때 어떤 필드로 정리 템플릿을 호출하는가?

- A. `spec.entrypoint`
- B. `spec.podGC`
- C. `spec.ttlStrategy`
- D. `spec.onExit`

<details><summary>정답과 설명</summary>

**D**

종료 핸들러는 Workflow의 성공 여부와 관계없이 실행된다. `podGC`는 워크플로가 만든 Pod를 삭제하는 정책이다.

</details>

### 20. 한 네임스페이스에서 여러 팀이 공통 빌드 절차를 이름으로 참조하려 한다. 이 네임스페이스에 어떤 템플릿 리소스를 만들어야 하는가?

- A. `WorkflowTemplate`
- B. `ClusterWorkflowTemplate`
- C. `Workflow`
- D. `CronWorkflow`

<details><summary>정답과 설명</summary>

**A**

WorkflowTemplate은 네임스페이스에 속한다. 여러 네임스페이스에서 하나의 정의를 참조해야 할 때는 ClusterWorkflowTemplate을 쓸 수 있다.

</details>

### 21. 평일 새벽마다 동일한 Workflow를 새로 생성하려 한다. 어떤 리소스에서 실행 일정과 Workflow 명세를 함께 관리하는가?

- A. `ClusterWorkflowTemplate`
- B. `CronWorkflow`
- C. `WorkflowTemplate`
- D. `Workflow`

<details><summary>정답과 설명</summary>

**B**

CronWorkflow는 지정한 일정에 따라 Workflow를 생성한다. 재사용할 템플릿만 등록하면 정해진 시각에 실행되지는 않는다.

</details>

### 22. 한 단계에서 Kubernetes 매니페스트로 Job을 생성하고 Job 상태가 성공 조건을 충족할 때까지 기다리려 한다. `kubectl`을 직접 실행하지 않고 이 동작을 정의할 템플릿은 무엇인가?

- A. `dag`
- B. `suspend`
- C. `script`
- D. `resource`

<details><summary>정답과 설명</summary>

**D**

`resource` 템플릿에 생성할 리소스의 매니페스트와 `action: create`를 지정하고 `successCondition`으로 완료 여부를 판단할 수 있다.

</details>

## Argo CD

### 23. Git의 매니페스트와 배포 대상 클러스터를 하나의 배포 단위로 연결하려 한다. Argo CD에서 어떤 리소스를 정의해야 하는가?

- A. `Rollout`
- B. `Workflow`
- C. `AppProject`
- D. `Application`

<details><summary>정답과 설명</summary>

**D**

Application은 매니페스트를 가져올 위치와 적용할 대상을 지정한다. AppProject는 여러 Application에 허용할 저장소와 배포 대상 등을 제한한다.

</details>

### 24. 한 Git 저장소의 `apps/cart`와 `apps/pay`에 각각 매니페스트가 있다. 장바구니만 배포하려면 어느 필드를 `apps/cart`로 설정해야 하는가?

- A. `spec.source.targetRevision`
- B. `spec.destination.namespace`
- C. `spec.source.path`
- D. `spec.source.repoURL`

<details><summary>정답과 설명</summary>

**C**

`path`로 저장소 안의 디렉터리를 지정한다. `repoURL`은 두 애플리케이션이 공유하는 저장소 주소다.

</details>

### 25. 기본 브랜치에 새 커밋이 추가돼도 운영 환경에서는 검증한 Git 커밋을 계속 사용하려 한다. 커밋 SHA를 어디에 지정해야 하는가?

- A. `metadata.resourceVersion`
- B. `spec.source.targetRevision`
- C. `spec.destination.server`
- D. `spec.source.path`

<details><summary>정답과 설명</summary>

**B**

Git을 사용할 때 `targetRevision`에 커밋 SHA를 지정하면 해당 시점의 파일로 매니페스트를 생성한다. 브랜치를 지정하면 새 커밋을 따라간다.

</details>

### 26. Deployment 매니페스트에 네임스페이스가 없다. Application은 `argocd`에 유지해야 한다. Deployment를 배포할 네임스페이스 `shop`은 어느 필드에 지정해야 하는가?

- A. `spec.destination.name`
- B. `metadata.namespace`
- C. `spec.project`
- D. `spec.destination.namespace`

<details><summary>정답과 설명</summary>

**D**

Deployment 매니페스트에 `metadata.namespace`가 없으면 Argo CD는 `spec.destination.namespace`를 사용한다. `destination.name`은 등록된 클러스터 이름이다.

</details>

### 27. Git에서는 복제본 수를 5개로 바꿨지만 클러스터에서는 여전히 3개다. 이 필드를 비교에서 제외하지 않았다. Argo CD가 새 커밋과 클러스터 상태를 비교하면 동기화 상태는 어떻게 표시되는가?

- A. `Progressing`
- B. `OutOfSync`
- C. `Degraded`
- D. `Synced`

<details><summary>정답과 설명</summary>

**B**

원하는 상태와 실제 설정이 다르므로 OutOfSync다. 기존 Pod 세 개가 정상이어도 설정 차이는 남는다.

</details>

### 28. Deployment의 설정은 Git과 일치한다. 새 Pod 중 일부가 아직 준비되지 않았고 배포 진행 기한도 지나지 않았다. 이 Deployment의 동기화 상태(Sync)와 리소스 상태(Health)는 각각 무엇인가?

- A. `Synced / Progressing`
- B. `OutOfSync / Healthy`
- C. `Synced / Missing`
- D. `OutOfSync / Suspended`

<details><summary>정답과 설명</summary>

**A**

동기화 상태는 설정이 일치하는지 나타낸다. 리소스가 원하는 상태에 도달하는 중이면 상태 검사 결과는 Progressing일 수 있다.

</details>

### 29. Argo CD가 Git의 새 커밋을 확인한 뒤 운영자의 승인 없이 변경된 매니페스트를 적용하려면 어떤 정책을 켜야 하는가?

- A. `spec.syncPolicy.retry`
- B. `spec.ignoreDifferences`
- C. `spec.syncPolicy.automated`
- D. `spec.revisionHistoryLimit`

<details><summary>정답과 설명</summary>

**C**

자동 동기화를 켜면 새 커밋으로 인해 차이가 생겼을 때 Argo CD가 동기화를 시작할 수 있다. 재시도 설정은 이미 시작한 동기화가 실패했을 때 적용된다.

</details>

### 30. 단일 Git 저장소를 쓰는 Application에서 자동 동기화를 켰다. 새 커밋이 없어도 운영자가 클러스터에서 바꾼 이미지 태그를 Git의 값으로 되돌리려면 어떤 옵션을 추가해야 하는가?

- A. `allowEmpty: true`
- B. `CreateNamespace=true`
- C. `selfHeal: true`
- D. `prune: true`

<details><summary>정답과 설명</summary>

**C**

자체 복구(`selfHeal`)를 켜면 클러스터에서만 생긴 차이도 자동으로 바로잡는다. `prune`은 매니페스트에서 빠진 리소스를 삭제한다.

</details>

### 31. Git에서 관리하던 Service 하나를 삭제했고 다른 리소스는 남아 있다. 자동 동기화할 때 클러스터에서도 이 Service를 삭제하려면 어떤 설정이 필요한가?

- A. `allowEmpty: true`
- B. `Validate=false`
- C. `selfHeal: true`
- D. `prune: true`

<details><summary>정답과 설명</summary>

**D**

리소스 자동 삭제(Pruning)를 켜면 원하는 상태에서 빠진 리소스를 삭제한다. 다른 리소스가 남아 있으므로 빈 애플리케이션을 허용할 필요는 없다.

</details>

### 32. 대상 네임스페이스가 아직 없고 매니페스트에도 Namespace가 없다. Argo CD에 생성 권한이 있다면 어떤 동기화 옵션으로 대상 네임스페이스를 만들 수 있는가?

- A. `CreateNamespace=true`
- B. `ApplyOutOfSyncOnly=true`
- C. `ServerSideApply=true`
- D. `PruneLast=true`

<details><summary>정답과 설명</summary>

**A**

`CreateNamespace`를 켜 두면 Argo CD는 Application의 `spec.destination.namespace`에 지정한 네임스페이스가 없을 때 이를 생성한다.

</details>

### 33. Git에서 Helm 차트를 읽어 Kubernetes 매니페스트를 생성하는 Argo CD 구성 요소는 무엇인가?

- A. `argocd-applicationset-controller`
- B. `argocd-application-controller`
- C. `argocd-repo-server`
- D. `argocd-server`

<details><summary>정답과 설명</summary>

**C**

저장소 서버는 지정한 리비전과 설정에 따라 매니페스트를 생성한다. 애플리케이션 컨트롤러는 이 결과를 클러스터 상태와 비교한다.

</details>

### 34. 매니페스트는 정상적으로 생성됐다. 그러나 Argo CD가 클러스터의 실제 상태를 원하는 상태와 비교하지 않고 동기화 작업도 수행하지 않는다. 어느 구성 요소의 로그를 먼저 확인해야 하는가?

- A. `argocd-notifications-controller`
- B. `argocd-repo-server`
- C. `argocd-application-controller`
- D. `argocd-dex-server`

<details><summary>정답과 설명</summary>

**C**

애플리케이션 컨트롤러가 상태 조정(Reconciliation)을 담당한다. 매니페스트 생성에 성공해도 이 컨트롤러가 멈추면 차이를 바로잡을 수 없다.

</details>

### 35. Argo CD로 Helm 차트를 배포했다. Helm 릴리스 목록에 항목이 없는데도 리소스가 생성된 이유는 무엇인가?

- A. Argo CD가 Helm으로 매니페스트를 생성하고 직접 동기화했다
- B. Kustomize가 Helm 릴리스를 다른 네임스페이스로 옮겼다
- C. Helm이 설치 직후 릴리스 기록을 자동 삭제했다
- D. Helm이 모든 릴리스 기록을 Git 커밋에만 저장했다

<details><summary>정답과 설명</summary>

**A**

Argo CD는 `helm template`으로 차트를 렌더링한다. 이 방식에서는 Argo CD가 리소스의 수명 주기를 관리한다.

</details>

### 36. Helm 차트 저장소에서 `redis` 차트의 `18.0.0` 버전을 가져온다. `spec.source.chart`가 `redis`일 때 버전은 어느 필드에 지정해야 하는가?

- A. `spec.source.helm.releaseName`
- B. `spec.source.helm.version`
- C. `spec.source.targetRevision`
- D. `spec.source.path`

<details><summary>정답과 설명</summary>

**C**

Helm 저장소를 사용할 때 `targetRevision`은 차트 버전이다. `helm.version`은 렌더링에 사용할 Helm 버전을 가리킨다.

</details>

### 37. 차트의 기본 복제본 수는 1개다. `valueFiles`에 `base.yaml`, `prod.yaml` 순으로 파일을 지정했다. 두 파일에서 복제본 수를 각각 2개와 4개로 설정했다. 다른 곳에서 이 값을 재정의하지 않았다면 렌더링한 매니페스트의 복제본 수는 몇 개인가?

- A. 6
- B. 1
- C. 2
- D. 4

<details><summary>정답과 설명</summary>

**D**

여러 값 파일에서 같은 키를 설정하면 뒤에 지정한 파일의 값이 우선한다. 복제본 수를 합산하지 않는다.

</details>

### 38. 공통 Deployment를 유지하면서 운영 환경에서만 패치를 적용한다. `overlays/prod/kustomization.yaml`이 공통 설정과 패치를 참조한다. Application의 `source.path`는 어디를 가리켜야 하는가?

- A. `overlays/prod`
- B. `base`
- C. `overlays/prod/patch.yaml`
- D. `overlays/prod/kustomization.yaml`

<details><summary>정답과 설명</summary>

**A**

Kustomize는 지정한 디렉터리의 설정 파일을 읽어 리소스를 조합한다. 기본 디렉터리만 지정하면 운영 환경에 적용할 패치가 빠진다.

</details>

### 39. 팀의 Application이 승인된 Git 저장소에서만 매니페스트를 가져오도록 제한하려 한다. AppProject의 어느 필드에 허용 목록을 두어야 하는가?

- A. `spec.roles`
- B. `spec.sourceRepos`
- C. `spec.clusterResourceWhitelist`
- D. `spec.destinations`

<details><summary>정답과 설명</summary>

**B**

`sourceRepos`는 사용할 수 있는 저장소를 제한한다. `destinations`는 배포 대상 클러스터와 네임스페이스를 제한한다.

</details>

### 40. ConfigMap과 Deployment는 같은 동기화 단계에 속한다. ConfigMap의 `argocd.argoproj.io/sync-wave` 애너테이션(annotation)은 `"-1"`로 지정했고 Deployment에는 이 애너테이션을 지정하지 않았다. 어느 리소스를 먼저 적용하는가?

- A. ConfigMap
- B. Git에서 먼저 수정한 리소스
- C. Deployment
- D. 두 리소스를 같은 웨이브에서 적용한다

<details><summary>정답과 설명</summary>

**A**

기본 웨이브는 0이다. 같은 단계에서는 번호가 작은 웨이브부터 적용하므로 -1이 0보다 앞선다.

</details>

### 41. 새 애플리케이션 리소스를 적용하기 전에 데이터베이스 마이그레이션 Job이 성공해야 한다. 전체 동기화에서 어떤 훅을 사용해야 하는가?

- A. `PreSync`
- B. `SyncFail`
- C. `PostSync`
- D. `PostDelete`

<details><summary>정답과 설명</summary>

**A**

PreSync 훅은 일반 리소스를 적용하기 전에 실행된다. 마이그레이션이 실패하면 동기화가 중단된다.

</details>

### 42. 자동 동기화를 꺼 둔 상태에서 운영자가 `shop`의 변경 사항을 검토했다. 이제 원하는 상태를 클러스터에 적용하려면 어떤 명령을 실행해야 하는가?

- A. `argocd app diff shop`
- B. `argocd app history shop`
- C. `argocd app sync shop`
- D. `argocd app get shop --refresh`

<details><summary>정답과 설명</summary>

**C**

`sync`는 동기화를 요청한다. `--refresh`로 상태를 다시 조회해도 수동 동기화 정책에서는 변경 사항이 적용되지 않는다.

</details>

## Argo Rollouts

### 43. 기존 Deployment를 대체해 새 버전으로 보내는 트래픽 비율을 단계별로 늘리고 중간에 승인을 받으려 한다. 어떤 리소스에 Pod 템플릿과 배포 전략을 함께 정의해야 하는가?

- A. `Application`
- B. `ReplicaSet`
- C. `Rollout`
- D. `AnalysisRun`

<details><summary>정답과 설명</summary>

**C**

Rollouts 컨트롤러는 Pod 템플릿을 바탕으로 ReplicaSet을 만들고 지정한 전략에 따라 새 버전을 배포한다.

</details>

### 44. 실제 요청의 5%만 새 버전으로 보내고 오류율을 확인한 뒤 25%로 늘리려 한다. 어떤 전략이 적합한가?

- A. 요청을 복제해 새 버전에도 보내는 미러링
- B. 트래픽 라우터를 연동한 카나리 배포
- C. 활성 Service를 한 번에 전환하는 블루그린 배포
- D. 기존 Pod를 전부 종료한 뒤 새 버전을 배포하는 방식

<details><summary>정답과 설명</summary>

**B**

카나리 배포에서는 새 버전이 응답할 요청의 비율을 단계별로 바꾼다. 미러링에서는 복제한 요청의 응답을 사용자에게 돌려주지 않는다.

</details>

### 45. 복제본이 10개인 서비스에서 트래픽 라우터 없이 카나리 배포를 시작했다. `setWeight: 30` 단계에서 복제본 수 조정이 끝나면 새 버전의 Pod는 몇 개인가?

- A. 1
- B. 3
- C. 7
- D. 10

<details><summary>정답과 설명</summary>

**B**

라우터가 없으면 컨트롤러가 복제본 수를 조절해 새 버전의 비율을 지정한 가중치에 가깝게 맞춘다. 10개 중 3개가 새 버전이어도 요청의 정확히 30%를 받는다는 보장은 없다.

</details>

### 46. 카나리 단계가 `setWeight: 20`, `pause: {}`, `setWeight: 50` 순서다. 운영자가 아무 조치도 하지 않으면 두 번째 단계에서 어떻게 되는가?

- A. 즉시 안정 버전으로 되돌린다
- B. 즉시 50%로 늘린다
- C. 기본 대기 시간 30초 후 50%로 늘린다
- D. 20%에서 대기한다

<details><summary>정답과 설명</summary>

**D**

대기 시간을 생략하면 수동으로 승격할 때까지 다음 단계로 넘어가지 않는다. 자동으로 진행하려면 `duration`을 지정한다.

</details>

### 47. 블루그린 배포에서 일반 사용자에게는 기존 버전을 계속 제공하면서 QA 팀만 새 버전을 시험하려 한다. QA 요청을 받을 Service는 어느 필드에 지정해야 하는가?

- A. `previewService`
- B. `activeService`
- C. `stableService`
- D. `canaryService`

<details><summary>정답과 설명</summary>

**A**

미리 보기용 Service는 새 ReplicaSet을 가리킨다. 활성 Service는 전환하기 전까지 기존 버전을 가리킨다.

</details>

### 48. 블루그린 배포에서 새 버전이 준비되어도 운영자가 승인해야만 활성 Service를 전환하려 한다. 자동 승격 타이머는 설정하지 않았다. 어떤 설정이 필요한가?

- A. `scaleDownDelaySeconds: 60`
- B. `autoPromotionEnabled: true`
- C. `previewReplicaCount: 1`
- D. `autoPromotionEnabled: false`

<details><summary>정답과 설명</summary>

**D**

자동 승격을 끄면 전환 전에 승인을 기다린다. `scaleDownDelaySeconds`는 전환이 끝난 뒤 이전 ReplicaSet을 유지할 시간이다.

</details>

### 49. 한 네임스페이스에서 여러 Rollout이 같은 Prometheus 쿼리와 성공 조건을 재사용한다. 분석 규칙을 한 번만 정의하려면 네임스페이스 범위의 리소스 중 무엇을 만들어야 하는가?

- A. `Experiment`
- B. `AnalysisRun`
- C. `ClusterAnalysisTemplate`
- D. `AnalysisTemplate`

<details><summary>정답과 설명</summary>

**D**

AnalysisTemplate에 지표와 판정 기준을 정의한다. ClusterAnalysisTemplate은 여러 네임스페이스에서 공유할 때 쓴다.

</details>

### 50. 어제 실행한 분석이 실패했다. 당시 측정값과 최종 판정이 기록된 리소스가 아직 남아 있다면 무엇을 조회해야 하는가?

- A. `AnalysisRun`
- B. `AnalysisTemplate`
- C. `Service`
- D. `ClusterAnalysisTemplate`

<details><summary>정답과 설명</summary>

**A**

분석을 실행할 때 생성되는 AnalysisRun의 상태에 측정 결과가 남는다. 템플릿은 측정 방법과 조건을 정의한다.

</details>

### 51. 지연 시간 분석을 통과해야만 새 버전으로 보내는 트래픽 비율을 높일 수 있다. 카나리 배포에서 분석을 어디에 배치해야 하는가?

- A. 다음 `setWeight` 직전의 `analysis` 단계
- B. 승격 후 별도로 생성하는 AnalysisRun
- C. 블루그린의 `postPromotionAnalysis`
- D. 카나리 전략의 백그라운드 분석

<details><summary>정답과 설명</summary>

**A**

인라인 분석 단계에서는 결과가 나올 때까지 배포를 멈춘다. 백그라운드 분석은 다른 단계와 동시에 진행된다.

</details>

### 52. Prometheus 쿼리는 성공률을 0에서 1 사이의 값으로 반환한다. 첫 번째 결과가 99% 이상이면 성공으로 판단하려 한다. 어떤 `successCondition`을 써야 하는가?

- A. `result[0] >= 0.99`
- B. `result[0] <= 0.01`
- C. `result[0] > 0.99`
- D. `result[0] >= 99`

<details><summary>정답과 설명</summary>

**A**

99%를 비율로 나타내면 0.99다. 정확히 0.99인 값도 통과해야 하므로 등호가 필요하다.

</details>

### 53. 카나리 점검 중 결함을 발견했다. 현재 업데이트를 중단하고 안정 버전으로 트래픽을 되돌리려면 어떤 명령을 써야 하는가?

- A. `kubectl argo rollouts pause shop`
- B. `kubectl argo rollouts abort shop`
- C. `kubectl argo rollouts promote shop`
- D. `kubectl argo rollouts retry rollout shop`

<details><summary>정답과 설명</summary>

**B**

`abort`를 실행하면 배포가 중단되고 안정 버전이 다시 트래픽을 받는다. Rollout의 이미지 설정은 그대로 남는다. `pause`는 현재 단계에서 진행만 멈춘다.

</details>

## Argo Events

### 54. 외부 시스템이 HTTP POST로 주문 정보를 보낸다. 수신 경로와 포트를 지정하고 요청을 이벤트로 변환하려면 어떤 리소스가 필요한가?

- A. `Workflow`
- B. `EventSource`
- C. `Sensor`
- D. `EventBus`

<details><summary>정답과 설명</summary>

**B**

웹훅 EventSource가 요청을 받아 CloudEvents 형식으로 변환하고 EventBus에 전달한다.

</details>

### 55. 하나의 EventSource가 발행한 이벤트를 여러 Sensor가 구독한다. 이들 사이에서 이벤트를 전달하는 구성 요소는 무엇인가?

- A. `EventBus`
- B. `Trigger`
- C. `WorkflowTemplate`
- D. `ServiceAccount`

<details><summary>정답과 설명</summary>

**A**

EventBus가 발행자와 구독자를 연결한다. 각 Sensor는 구독한 이벤트를 보고 어떤 동작을 실행할지 판단한다.

</details>

### 56. 이미지 빌드가 완료됐다는 이벤트와 보안 검사를 통과했다는 이벤트가 모두 도착하면 배포 작업을 시작해야 한다. 의존성과 트리거를 함께 정의하는 리소스는 무엇인가?

- A. `CronWorkflow`
- B. `EventBus`
- C. `Sensor`
- D. `EventSource`

<details><summary>정답과 설명</summary>

**C**

Sensor는 필요한 이벤트를 의존성으로 등록하고 조건이 충족되면 트리거를 실행한다. EventBus는 이벤트를 전달한다.

</details>

### 57. EventSource `orders`에는 주문 생성 이벤트 `created`와 취소 이벤트 `cancelled`가 있다. Sensor가 주문 생성 이벤트만 구독하려면 의존성의 `eventName`에 무엇을 지정해야 하는가?

- A. `created`
- B. `orders.created`
- C. `orders`
- D. `cancelled`

<details><summary>정답과 설명</summary>

**A**

`eventSourceName`에는 리소스 이름인 `orders`를 쓰고 `eventName`에는 그 안에서 정의한 이벤트 이름을 쓴다.

</details>

### 58. 웹훅 본문의 `branch` 값이 `main`일 때만 이벤트를 받아들이려 한다. Sensor 의존성에서 어떤 필터가 적합한가?

- A. CloudEvents의 `source`를 검사하는 컨텍스트 필터
- B. 이벤트 발생 시간을 검사하는 시간 필터
- C. `body.branch`를 검사하는 데이터 필터
- D. CloudEvents의 `id`를 검사하는 컨텍스트 필터

<details><summary>정답과 설명</summary>

**C**

웹훅 본문은 이벤트 데이터에 들어간다. 컨텍스트 필터는 이벤트 식별자처럼 본문 밖의 메타데이터를 검사한다.

</details>

### 59. 파일이 업로드될 때마다 기존 WorkflowTemplate으로 새 Workflow를 제출하려 한다. Sensor에서 이 작업을 직접 지원하는 트리거 유형은 무엇인가?

- A. `log`
- B. `argoWorkflow`
- C. `kafka`
- D. `http`

<details><summary>정답과 설명</summary>

**B**

`argoWorkflow` 트리거는 Workflow 제출을 지원한다. 로그 트리거로는 이벤트를 확인할 수 있지만 작업이 시작되지는 않는다.

</details>

### 60. Sensor가 이벤트를 수신했지만 Kubernetes API가 Workflow 생성 요청에 `Forbidden`을 반환했다. 오류에 Sensor의 서비스 계정이 표시된다. 어떤 권한을 먼저 확인해야 하는가?

- A. `eventsources` 리소스를 수정할 권한(`update`)
- B. 대상 네임스페이스에서 `pods` 리소스 하나를 조회할 권한(`get`)
- C. `sensors` 목록을 조회할 권한(`list`)
- D. 대상 네임스페이스에서 `workflows` 리소스를 생성할 권한(`create`)

<details><summary>정답과 설명</summary>

**D**

Kubernetes API가 Workflow 생성 요청을 거부했다. 대상 네임스페이스에서 Sensor의 서비스 계정에 `workflows` 리소스의 `create` 권한이 있는지 확인한다.

</details>

## 참고 자료

- **1–22번**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Steps](https://argo-workflows.readthedocs.io/en/latest/walk-through/steps/), [Output Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/output-parameters/), [Exit Handlers](https://argo-workflows.readthedocs.io/en/latest/walk-through/exit-handlers/)
- **23–42번**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)
- **43–53번**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/)
- **54–60번**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Webhooks](https://argoproj.github.io/argo-events/eventsources/setup/webhook/)

## 전체 정답표

<details><summary>전체 정답표 펼치기</summary>

| 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 |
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
