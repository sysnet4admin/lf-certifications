# CAPA 예제 시험 03

[English](exam-03.en.md)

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

### 1. 팀이 WorkflowTemplate을 등록했지만 실행 Pod가 생기지 않았다. 일정이나 이벤트 없이 이 정의로 한 번만 실행하려면 어떤 리소스를 추가로 생성해야 하는가?

- A. 템플릿을 참조하는 Application
- B. 같은 이름의 ConfigMap
- C. 같은 내용의 ClusterWorkflowTemplate
- D. 템플릿을 참조하는 Workflow

<details><summary>정답과 설명</summary>

**D**

WorkflowTemplate을 등록하면 실행 절차가 저장된다. 이 정의를 참조하는 Workflow를 제출해야 실제 실행이 시작된다.

</details>

### 2. 매니페스트에 `full`과 `check` 템플릿이 있고 기본 진입점은 `full`이다. 파일을 수정하지 않고 이번 제출에서만 `check`로 시작하려면 어떤 옵션을 써야 하는가?

- A. `--entrypoint check`
- B. `--name check`
- C. `--namespace check`
- D. `-p full=check`

<details><summary>정답과 설명</summary>

**A**

`--entrypoint`는 제출할 Workflow의 시작 템플릿을 바꾼다. 실행 이름을 바꿔도 시작 지점은 그대로다.

</details>

### 3. `metadata.name`을 고정한 채 같은 매니페스트를 여러 번 제출하자 이름이 충돌했다. 기존 실행을 보존하면서 매번 `etl-`로 시작하는 이름을 자동으로 만들려면 어떤 필드로 교체해야 하는가?

- A. `spec.entrypoint: etl-`
- B. `metadata.generateName: etl-`
- C. `metadata.name: etl-*`
- D. `metadata.namespace: etl-`

<details><summary>정답과 설명</summary>

**B**

`metadata.name`을 생략하고 `metadata.generateName`에 접두사를 지정하면 Kubernetes API 서버가 뒤에 접미사를 붙여 이름을 만든다.

</details>

### 4. Workflow를 제출했지만 `entrypoint: process`와 일치하는 템플릿을 찾지 못했다. 템플릿 이름은 `main`이고 그 안의 DAG 작업 이름이 `process`다. 진입점을 어떻게 수정해야 하는가?

- A. `tasks.process`
- B. `main`
- C. `dag`
- D. `main.process`

<details><summary>정답과 설명</summary>

**B**

진입점에는 실행할 템플릿의 이름을 지정한다. DAG의 작업 이름은 그 템플릿 안에서 작업을 구별할 때 쓴다.

</details>

### 5. 준비, 변환, 검증 컨테이너를 하나의 Pod에서 실행하고 같은 `emptyDir`을 공유하려 한다. 컨테이너 간 의존성도 정의하려면 어떤 템플릿이 적합한가?

- A. `containerSet`
- B. `dag`
- C. `steps`
- D. `suspend`

<details><summary>정답과 설명</summary>

**A**

`containerSet`을 쓰면 여러 컨테이너를 한 Pod에 배치하고 실행 순서를 지정할 수 있다. DAG에서 개별 컨테이너 템플릿을 호출하면 서로 다른 Pod가 생성된다.

</details>

### 6. 두 단계가 서로 다른 Pod에서 실행된다. 첫 단계가 `/work`에 쓴 파일을 둘째 단계가 직접 읽어야 하며 아티팩트 업로드는 금지됐다. 기존 PVC를 두 Pod에서 사용할 수 있다면 어떻게 해야 하는가?

- A. 두 단계에 같은 PVC를 `/work`로 마운트한다
- B. 파일 경로만 입력 파라미터로 넘긴다
- C. 각 단계에 별도 `emptyDir`을 `/work`로 마운트한다
- D. 두 Pod의 작업 디렉터리 이름만 맞춘다

<details><summary>정답과 설명</summary>

**A**

두 Pod에 같은 PVC를 마운트하면 같은 파일을 읽을 수 있다. 각 Pod에 별도의 `emptyDir`을 만들면 경로가 같아도 파일은 공유되지 않는다.

</details>

### 7. 앞 단계가 `/out/report`를 출력 아티팩트로 저장했다. 다음 단계는 파일을 `/in/report`에서 읽어야 한다. `from`이 올바른 아티팩트를 참조하고 있다면 어느 경로를 바꿔야 하는가?

- A. 앞 단계의 `inputs.artifacts[].path`
- B. 다음 단계의 `outputs.artifacts[].path`
- C. 앞 단계의 `outputs.artifacts[].path`
- D. 다음 단계의 `inputs.artifacts[].path`

<details><summary>정답과 설명</summary>

**D**

앞 단계에서 파일을 만든 위치와 다음 단계에서 읽는 위치는 달라도 된다. 파일을 내려받을 위치는 다음 단계의 입력 경로에 지정한다.

</details>

### 8. ConfigMap `stores`의 `archive` 키에 아티팩트 저장소를 정의했다. 이 Workflow에서만 기본 저장소 대신 해당 저장소를 사용하려 한다. `spec.artifactRepositoryRef`에 어떤 값을 넣어야 하는가?

- A. `{secret: stores, name: archive}`
- B. `{configMap: stores, key: archive}`
- C. `{configMap: archive, key: stores}`
- D. `{name: stores, path: archive}`

<details><summary>정답과 설명</summary>

**B**

`configMap`에는 ConfigMap 이름을 지정하고 `key`에는 그 안에서 저장소 설정을 찾을 키를 지정한다.

</details>

### 9. 아티팩트 정리 기능이 설정된 환경이다. 실행이 끝난 뒤에도 결과 파일을 유지하고 Workflow를 삭제할 때 파일을 지우려면 어떤 `artifactGC.strategy`를 선택해야 하는가?

- A. `OnWorkflowDeletion`
- B. `OnPodCompletion`
- C. `OnWorkflowCompletion`
- D. `Never`

<details><summary>정답과 설명</summary>

**A**

Workflow가 완료되는 시점과 리소스를 삭제하는 시점은 다르다. `OnWorkflowCompletion`을 쓰면 실행이 끝나자마자 결과가 삭제될 수 있다.

</details>

### 10. 목록을 만드는 스크립트가 `east,west`를 출력하자 다음 단계에서 `withParam`이 이 값을 파싱하지 못했다. 두 리전을 각각 한 번씩 처리하려면 무엇을 출력해야 하는가?

- A. `{"regions":["east","west"]}`
- B. `[east,west]`
- C. `"east,west"`
- D. `["east","west"]`

<details><summary>정답과 설명</summary>

**D**

`withParam`은 유효한 JSON 배열을 요구한다. 배열이 객체 안에 들어 있으면 객체 전체를 그대로 넘겨서는 안 된다.

</details>

### 11. 반복 단계의 각 스크립트가 JSON 결과 앞에 진행 로그를 출력한다. 다음 단계에서 결과를 JSON 배열로 모으지 못했다. 이 문제를 어떻게 해결해야 하는가?

- A. 모든 로그와 JSON을 한 줄로 합친다
- B. 표준 출력 앞에 반복 번호를 추가한다
- C. 반복 작업의 동시 실행 수를 1로 줄인다
- D. 진행 로그는 표준 오류로 보내고 표준 출력에는 JSON만 남긴다

<details><summary>정답과 설명</summary>

**D**

반복할 때마다 표준 출력 전체가 유효한 JSON이어야 한다. 로그와 결과가 섞이면 실행 순서를 바꿔도 파싱에 실패한다.

</details>

### 12. 템플릿에서 `{{inputs.parameters.batch}}`를 참조한다. 호출자가 값을 생략했을 때만 `100`을 사용하려면 입력 파라미터의 어느 필드를 설정해야 하는가?

- A. `description`
- B. `enum`
- C. `default`
- D. `name`

<details><summary>정답과 설명</summary>

**C**

`default`는 호출자가 값을 넘기지 않았을 때 사용한다. `enum`은 선택할 수 있는 값의 목록을 나타낸다.

</details>

### 13. DAG의 `score` 작업에 `prepare`의 출력값이 필요하다. `prepare`가 성공해야만 `score`를 실행하려면 어떤 조건을 추가해야 하는가?

- A. `when: "true"`
- B. `depends: score.Succeeded`
- C. `depends: prepare.Succeeded`
- D. `depends: prepare.Skipped`

<details><summary>정답과 설명</summary>

**C**

출력값을 참조하는 것과 실행 순서를 지정하는 것은 별개다. `prepare.Succeeded`를 지정하면 `prepare`가 결과를 만들고 성공한 뒤에 `score`를 시작한다.

</details>

### 14. 작업 A가 B를 기다리고 B도 A를 기다리도록 DAG를 작성했다. 실행 순서를 정할 수 없는 근본 원인은 무엇인가?

- A. 아티팩트 저장소 누락
- B. 출력 파라미터 누락
- C. 순환 의존성
- D. 낮은 병렬 실행 한도

<details><summary>정답과 설명</summary>

**C**

DAG에는 순환이 없어야 한다. 두 작업 모두 상대 작업이 끝나야 시작할 수 있으므로 어느 쪽도 먼저 실행할 수 없다.

</details>

### 15. `steps`에서 A와 B를 서로 다른 그룹으로 두었더니 B가 A를 기다린다. 두 작업은 독립적이고 C는 둘 다 성공한 뒤에 실행해야 한다. 그룹을 어떻게 바꿔야 하는가?

- A. `[A, C] → [B]`
- B. `[A] → [B, C]`
- C. `[A, B, C]`
- D. `[A, B] → [C]`

<details><summary>정답과 설명</summary>

**D**

A와 B를 같은 그룹에 두면 병렬로 실행할 수 있다. 다음 그룹에 있는 C는 두 작업이 모두 끝날 때까지 기다린다.

</details>

### 16. 같은 컨트롤러가 한 네임스페이스에서 여러 Workflow를 실행한다. 다른 작업은 병렬로 실행하되 같은 데이터베이스를 갱신하는 템플릿만 한 번에 하나씩 실행하려면 어떻게 해야 하는가?

- A. 각 Workflow의 `parallelism`을 1로 설정한다
- B. 각 갱신 작업의 재시도 횟수를 1로 설정한다
- C. 각 Workflow에 서로 다른 뮤텍스를 설정한다
- D. 갱신 템플릿에 같은 이름의 뮤텍스를 설정한다

<details><summary>정답과 설명</summary>

**D**

같은 뮤텍스를 쓰면 한 작업이 잠금을 해제할 때까지 나머지 작업이 기다린다. Workflow마다 병렬 실행 수를 제한해도 서로 다른 Workflow 간의 경합은 막지 못한다.

</details>

### 17. 주 컨테이너가 0이 아닌 종료 코드로 실패했을 때는 재시도하되 초기화 컨테이너에서 오류가 발생했을 때는 재시도하지 않으려 한다. 어떤 `retryPolicy`가 적합한가?

- A. `OnFailure`
- B. `OnError`
- C. `Always`
- D. `OnTransientError`

<details><summary>정답과 설명</summary>

**A**

OnFailure를 설정하면 주 컨테이너가 실패했을 때 재시도한다. 초기화 컨테이너나 대기 컨테이너에서 오류가 났을 때 재시도하려면 OnError를 쓴다.

</details>

### 18. 일시적인 장애가 계속될 때 재시도 간격을 5초, 10초, 20초 순으로 늘리려 한다. 상한에 걸리지 않는다면 어떤 `backoff` 설정이 필요한가?

- A. `{duration: "10s", factor: 2}`
- B. `{duration: "5s", factor: 1}`
- C. `{duration: "5s", factor: 2}`
- D. `{duration: "2s", factor: 5}`

<details><summary>정답과 설명</summary>

**C**

첫 대기 시간은 `duration`으로 정하고 이후에는 `factor`를 곱한다. 5초에서 시작해 두 배씩 늘려야 한다.

</details>

### 19. CronWorkflow를 매일 서울 시각 오전 9시에 실행해야 한다. 크론 표현식은 `0 9 * * *`로 유지한다. 컨트롤러의 현지 시간대와 무관하게 실행하려면 무엇을 지정해야 하는가?

- A. `spec.timezone: Asia/Seoul`
- B. `spec.startingDeadlineSeconds: 32400`
- C. `spec.timezone: UTC`
- D. `spec.workflowSpec.timezone: Asia/Seoul`

<details><summary>정답과 설명</summary>

**A**

CronWorkflow는 `spec.timezone`에 지정한 시간대로 일정을 해석한다. `startingDeadlineSeconds`는 예정 시각을 놓쳤을 때 몇 초까지 늦게 시작할 수 있는지 정한다.

</details>

### 20. 10분마다 현재 상태를 수집한다. 이전 Workflow가 아직 실행 중이면 이를 종료하고 가장 최근 일정에 해당하는 Workflow를 시작해야 한다. 어떤 동시 실행 정책이 필요한가?

- A. `Replace`
- B. `Forbid`
- C. `Allow`
- D. `Suspend`

<details><summary>정답과 설명</summary>

**A**

Replace는 기존 실행을 새 실행으로 교체한다. Forbid는 이전 실행을 유지하고 새 일정은 건너뛴다.

</details>

### 21. 성공한 Workflow는 완료 1시간 뒤에 자동으로 삭제하고 실패한 Workflow는 조사할 수 있도록 남겨야 한다. 다른 정리 정책이 없다면 어떤 설정이 적합한가?

- A. `ttlStrategy.secondsAfterSuccess: 3600`
- B. `ttlStrategy.secondsAfterCompletion: 3600`
- C. `ttlStrategy.secondsAfterFailure: 3600`
- D. `activeDeadlineSeconds: 3600`

<details><summary>정답과 설명</summary>

**A**

`secondsAfterSuccess`는 성공한 Workflow에만 적용된다. `secondsAfterCompletion`을 쓰면 실패한 Workflow도 삭제 대상이 된다.

</details>

### 22. Workflow 리소스와 아티팩트는 유지하면서 성공한 작업의 Pod만 가급적 빨리 삭제하려 한다. 실패한 Pod는 남겨야 한다. 어떤 `podGC.strategy`가 적합한가?

- A. `OnPodCompletion`
- B. `OnWorkflowCompletion`
- C. `OnWorkflowSuccess`
- D. `OnPodSuccess`

<details><summary>정답과 설명</summary>

**D**

OnPodSuccess는 성공한 Pod만 정리 대상으로 삼는다. OnPodCompletion은 실패한 Pod도 포함하고 OnWorkflowSuccess는 Workflow 전체가 성공할 때까지 기다린다.

</details>

## Argo CD

### 23. 팀이 `main` 브랜치에서만 Deployment의 이미지 태그를 변경했다. Application이 지금처럼 `release` 브랜치를 추적하도록 두고 새 이미지를 배포하려면 무엇을 해야 하는가?

- A. 검토한 변경을 `release`에 반영한다
- B. Deployment의 Pod를 재시작한다
- C. 현재 Application을 새로 고친다
- D. `main`에 같은 커밋을 한 번 더 만든다

<details><summary>정답과 설명</summary>

**A**

원하는 상태는 추적 중인 리비전에서 가져온다. `release`가 그대로라면 다시 조회해도 새 이미지가 매니페스트에 나타나지 않는다.

</details>

### 24. Git에 새 커밋이 있고 Application은 OutOfSync다. `automated`에 `enabled: false`, `prune: true`, `selfHeal: true`가 함께 있다. 왜 자동 동기화가 시작되지 않는가?

- A. `prune`과 `selfHeal`은 함께 쓸 수 없다
- B. OutOfSync일 때는 자동 동기화가 차단된다
- C. `enabled: false`가 자동 동기화를 끈다
- D. `allowEmpty`가 항상 필요하다

<details><summary>정답과 설명</summary>

**C**

`enabled: false`를 명시하면 리소스 자동 삭제와 자체 복구를 켜 두어도 Argo CD가 자동 동기화를 시작하지 않는다.

</details>

### 25. 평일 업무 시간에는 특정 프로젝트의 운영 Application만 자동 동기화를 막고 다른 시간에는 허용하려 한다. 어떤 설정이 적합한가?

- A. 프로젝트의 빈 `sourceRepos` 목록
- B. 해당 Application을 선택하는 `deny` 동기화 시간대
- C. 모든 Application의 `selfHeal: false`
- D. 운영 리소스의 동기화 웨이브 번호를 양수로 설정

<details><summary>정답과 설명</summary>

**B**

AppProject에서 동기화 시간대(Sync Window)를 설정할 때 일정과 적용 대상을 지정할 수 있다. 웨이브는 한 번의 동기화 안에서 순서를 정한다.

</details>

### 26. 새 Service가 정상 상태가 된 다음에만 Git에서 제거한 이전 Service를 삭제해야 한다. 리소스 자동 삭제(Pruning)가 켜져 있다면 어떤 동기화 옵션을 추가해야 하는가?

- A. `Prune=false`
- B. `CreateNamespace=true`
- C. `PruneLast=true`
- D. `Replace=true`

<details><summary>정답과 설명</summary>

**C**

`PruneLast`를 설정하면 다른 웨이브가 성공하고 리소스가 정상 상태가 된 뒤 마지막 웨이브에서 이전 Service를 삭제한다. `Prune=false`는 삭제 자체를 막는다.

</details>

### 27. App A가 이미 관리하는 ConfigMap을 App B에도 실수로 추가했다. App B가 이 리소스를 덮어쓰지 않고 동기화에 실패하도록 하려면 어떤 옵션을 켜야 하는가?

- A. `FailOnSharedResource=true`
- B. `RespectIgnoreDifferences=true`
- C. `Validate=false`
- D. `ApplyOutOfSyncOnly=true`

<details><summary>정답과 설명</summary>

**A**

`FailOnSharedResource`는 다른 Application이 관리하는 리소스를 발견하면 동기화를 실패로 처리한다. 차이가 있는 리소스만 적용해도 소유권 충돌은 남는다.

</details>

### 28. 독립적으로 생성한 Application `demo`만 삭제하고 그동안 배포한 리소스는 클러스터에 남기려 한다. 어떤 명령이 적합한가?

- A. `argocd app delete demo --cascade=false`
- B. `argocd app delete demo --cascade`
- C. `argocd app terminate-op demo`
- D. `argocd app sync demo --prune`

<details><summary>정답과 설명</summary>

**A**

`--cascade=false`를 지정하면 Application만 삭제하고 배포한 리소스는 남긴다. `terminate-op`은 진행 중인 작업만 중단한다.

</details>

### 29. 여러 클러스터에 같은 서비스를 배포하려 한다. 등록된 클러스터 중 `env=prod` 레이블이 붙은 클러스터마다 Application을 하나씩 자동으로 생성하려면 어떤 ApplicationSet 생성기를 써야 하는가?

- A. Git directory generator
- B. List generator
- C. Cluster generator
- D. Pull Request generator

<details><summary>정답과 설명</summary>

**C**

Cluster 생성기는 등록된 클러스터 정보를 사용하고 레이블 셀렉터로 대상을 좁힌다. List 생성기는 직접 제공한 항목을 사용한다.

</details>

### 30. 팀이 세 환경의 이름과 URL을 목록으로 제공했다. 클러스터 정보를 조회하지 않고 이 목록으로 환경마다 Application을 하나씩 만들려 한다. 어떤 ApplicationSet 생성기가 적합한가?

- A. SCM Provider generator
- B. Pull Request generator
- C. List generator
- D. Cluster generator

<details><summary>정답과 설명</summary>

**C**

List 생성기는 `elements`에 적은 각 항목을 템플릿에 전달한다. 목록을 직접 관리하므로 클러스터를 검색할 필요가 없다.

</details>

### 31. Kustomize를 활성화한 기본 구성에서 소스 디렉터리에 `kustomization.yaml`이 있고 `Chart.yaml`은 없다. 별도 도구를 지정하지 않았다면 어떤 방식으로 매니페스트를 생성하는가?

- A. 일반 YAML 디렉터리
- B. Kustomize
- C. Helm
- D. Jsonnet

<details><summary>정답과 설명</summary>

**B**

Argo CD는 설정 파일 이름으로 생성 도구를 감지한다. 이 경로에서는 Kustomize가 설정에 나열된 리소스와 패치를 조합한다.

</details>

### 32. Application 이름은 `store-prod`로 유지하면서 Helm 차트의 `.Release.Name`에 `store`를 전달해야 한다. 어느 필드를 변경해야 하는가?

- A. `spec.destination.name`
- B. `spec.source.chart`
- C. `spec.source.helm.releaseName`
- D. `metadata.name`

<details><summary>정답과 설명</summary>

**C**

기본 릴리스 이름은 Application 이름이다. `releaseName`으로 렌더링에 사용할 이름만 재정의할 수 있다.

</details>

### 33. 외부 Helm 저장소의 차트와 별도 Git 저장소의 값 파일을 하나의 Application에서 함께 사용하려 한다. 두 저장소를 나열하는 필드는 무엇인가?

- A. `spec.source.path`
- B. `spec.destination`
- C. `spec.syncPolicy`
- D. `spec.sources`

<details><summary>정답과 설명</summary>

**D**

`sources`에 Helm 저장소와 Git 저장소를 각각 등록한다. Helm 차트에 적용할 값 파일의 경로를 지정할 때 Git 저장소에 부여한 참조 이름을 쓴다.

</details>

### 34. Application의 Git 소스에 `ref: values`를 지정했다. 값 파일의 경로는 저장소 루트 기준으로 `env/prod.yaml`이다. 다른 저장소의 Helm 차트에 이 파일을 적용하려면 `valueFiles`에 무엇을 넣어야 하는가?

- A. `$ref/env/prod.yaml`
- B. `env/$values/prod.yaml`
- C. `values/env/prod.yaml`
- D. `$values/env/prod.yaml`

<details><summary>정답과 설명</summary>

**D**

경로 맨 앞에 `$`와 참조 이름을 붙인다. `$values`는 참조한 저장소의 루트를 가리킨다.

</details>

### 35. 한 Application의 두 소스가 각각 ConfigMap을 생성한다. 두 ConfigMap의 그룹, 종류, 이름, 네임스페이스는 같지만 값이 서로 다르다. Argo CD는 이 경우 어떻게 처리하는가?

- A. 두 ConfigMap의 데이터를 키별로 병합한다
- B. 각 ConfigMap에 접미사를 붙여 둘 다 생성한다
- C. 뒤에 나열한 소스의 리소스를 사용하고 경고를 표시한다
- D. 앞에 나열한 소스의 리소스만 사용하고 경고를 생략한다

<details><summary>정답과 설명</summary>

**C**

동일한 리소스가 여러 소스에서 나오면 마지막 정의가 우선하고 `RepeatedResourceWarning`이 표시된다. 두 ConfigMap을 필드별로 병합하지 않는다.

</details>

### 36. Application의 배포 대상은 `dev`인데 Deployment 매니페스트에는 `metadata.namespace: qa`가 명시되어 있다. 두 곳 모두 배포가 허용되고 별도 변환은 없다. Deployment는 어디에 생성되는가?

- A. `dev`
- B. `default`
- C. `qa`
- D. `argocd`

<details><summary>정답과 설명</summary>

**C**

매니페스트에 네임스페이스를 지정하지 않은 경우에만 배포 대상의 네임스페이스를 사용한다. 명시된 `qa`가 그대로 적용된다.

</details>

### 37. Deployment의 설정은 Git과 일치하지만 잘못된 이미지 때문에 새 Pod가 준비되지 않았다. 현재 배포의 Progressing 조건에 `ProgressDeadlineExceeded`가 기록됐다. Argo CD의 기본 검사에서 동기화 상태(Sync)와 리소스 상태(Health)는 각각 무엇인가?

- A. `OutOfSync / Healthy`
- B. `OutOfSync / Missing`
- C. `Synced / Healthy`
- D. `Synced / Degraded`

<details><summary>정답과 설명</summary>

**D**

매니페스트는 일치하므로 Synced다. 배포가 기한 내에 진행되지 못해 상태 검사에서는 Degraded로 판정한다.

</details>

### 38. 전체 동기화가 실패했을 때만 진단 정보를 수집하는 Job을 실행하려 한다. `argocd.argoproj.io/hook` 애너테이션(annotation)에 어떤 값을 지정해야 하는가?

- A. `Sync`
- B. `SyncFail`
- C. `PreSync`
- D. `PostSync`

<details><summary>정답과 설명</summary>

**B**

SyncFail 훅은 동기화 실패 시 실행된다. PostSync는 동기화와 상태 검사를 통과했을 때 실행된다.

</details>

### 39. 동기화에 성공하면 훅으로 실행한 Job을 삭제하고 실패하면 로그를 확인할 수 있도록 남겨야 한다. 어떤 훅 삭제 정책이 적합한가?

- A. `PruneLast`
- B. `BeforeHookCreation`
- C. `HookSucceeded`
- D. `HookFailed`

<details><summary>정답과 설명</summary>

**C**

HookSucceeded는 동기화에 성공하면 훅 리소스를 삭제한다. BeforeHookCreation은 다음 훅을 만들기 전에 기존 리소스를 삭제한다.

</details>

### 40. 같은 Sync 단계에서 웨이브 0의 Deployment가 계속 Progressing이고 웨이브 1의 Job이 아직 생성되지 않았다. 무엇을 먼저 확인해야 하는가?

- A. Deployment의 새 Pod가 준비되지 않는 이유
- B. Git 저장소의 커밋 작성자
- C. Job의 완료 로그
- D. Application의 배포 이력 보관 개수

<details><summary>정답과 설명</summary>

**A**

Argo CD는 앞선 웨이브의 리소스가 정상 상태에 도달할 때까지 다음 웨이브를 시작하지 않는다. 아직 Job을 생성하지 않았으므로 확인할 실행 로그도 없다.

</details>

### 41. Helm 차트를 렌더링할 때마다 ConfigMap의 `data.id`에 임의의 문자열을 새로 생성한다. 이 때문에 동기화 상태가 계속 OutOfSync로 표시된다. 이 값을 의도적으로 바꿀 때만 차이를 감지하려면 어떻게 해야 하는가?

- A. 상태 조정 주기를 짧게 한다
- B. 값 파일에서 지정한 고정 식별자를 사용한다
- C. ConfigMap의 모든 차이를 비교에서 제외한다
- D. 매번 다른 길이의 임의 문자열을 생성한다

<details><summary>정답과 설명</summary>

**B**

같은 입력에서 같은 매니페스트가 나와야 의미 있는 차이를 구별할 수 있다. ConfigMap 전체를 무시하면 실제 변경도 놓친다.

</details>

### 42. 팀이 카나리 전략을 사용하는 Rollout의 이미지 태그를 Git에서 변경했다. Argo CD와 Argo Rollouts를 함께 사용할 때 어떤 순서로 배포가 진행되는가?

- A. Rollouts가 차트를 렌더링하고 Argo CD가 각 ReplicaSet을 직접 생성한다
- B. Argo CD가 Rollout을 동기화하고 Rollouts 컨트롤러가 카나리 단계를 차례로 실행한다
- C. Rollouts 컨트롤러가 Git을 조회하고 Argo CD가 가중치를 단계별로 바꾼다
- D. Argo CD가 모든 AnalysisRun을 직접 실행하고 Rollouts가 Git을 수정한다

<details><summary>정답과 설명</summary>

**B**

Argo CD는 Git에 선언한 Rollout 리소스를 적용한다. 이후 ReplicaSet과 트래픽 전환은 Rollouts 컨트롤러가 배포 전략에 따라 관리한다.

</details>

## Argo Rollouts

### 43. 카나리 단계가 여러 개 설정된 Rollout을 처음 생성했다. 이전 ReplicaSet은 없다. 컨트롤러가 카나리 단계를 건너뛰고 처음부터 목표 복제본 수만큼 Pod를 생성하는 이유는 무엇인가?

- A. 분석은 블루그린 배포에서만 가능하기 때문이다
- B. 첫 번째 단계의 가중치가 항상 100%이기 때문이다
- C. 카나리 단계는 수동 승격에만 쓰이기 때문이다
- D. 트래픽을 나눌 기존 안정 버전이 없기 때문이다

<details><summary>정답과 설명</summary>

**D**

처음 배포한 버전이 이후 배포의 기준이 된다. Pod 템플릿을 변경하면 기존 버전에서 새 버전으로 단계적으로 전환할 수 있다.

</details>

### 44. 기존 Rollout의 복제본 수만 4개에서 8개로 늘렸다. 새 이미지로 카나리 업데이트를 시작하려면 어느 필드를 변경해야 하는가?

- A. `spec.revisionHistoryLimit`
- B. `spec.template.spec.containers[].image`
- C. `spec.replicas`
- D. `spec.strategy.canary.maxSurge`

<details><summary>정답과 설명</summary>

**B**

복제본 수만 바꾸면 같은 버전의 규모가 달라진다. Pod 템플릿의 이미지를 바꾸면 새 리비전의 배포가 시작된다.

</details>

### 45. 트래픽 라우터를 연동한 카나리 배포에서 가중치는 10%인데 안정 버전의 복제본 수는 그대로다. 기본 설정에서 안정 버전의 복제본 수를 유지하는 이유는 무엇인가?

- A. Pod 수만으로 요청 비율을 정확히 10%로 고정한다
- B. 분석이 끝날 때까지 모든 트래픽 전환을 금지한다
- C. 새 ReplicaSet 생성을 막는다
- D. 배포를 중단하면 안정 버전이 즉시 전체 트래픽을 받을 수 있게 한다

<details><summary>정답과 설명</summary>

**D**

라우터가 요청 비율을 제어하므로 안정 버전의 규모를 유지해도 일부 요청은 새 버전으로 간다. 중단할 때는 별도로 증설할 필요가 없다.

</details>

### 46. 트래픽 라우터를 연동해 카나리 배포를 한다. 새 버전으로 보내는 트래픽 비중이 커질수록 안정 버전의 복제본을 줄여 자원을 절약하려 한다. 어떤 옵션이 적합한가?

- A. `dynamicStableScale: true`
- B. `revisionHistoryLimit: 1`
- C. `autoPromotionEnabled: false`
- D. `previewReplicaCount: 1`

<details><summary>정답과 설명</summary>

**A**

`dynamicStableScale`은 안정 버전이 받는 트래픽에 맞춰 규모를 조절한다. 중단할 때는 안정 버전의 규모를 다시 늘려야 할 수 있다.

</details>

### 47. 트래픽 라우터를 연동했다. 사용자 요청을 보내기 전에 카나리 Pod 3개를 미리 실행하되 트래픽 가중치는 0으로 유지하려면 어떤 단계를 사용해야 하는가?

- A. `setWeight: 3`
- B. `setCanaryScale: {replicas: 3}`
- C. `setCanaryScale: {weight: 0}`
- D. `pause: {duration: 3m}`

<details><summary>정답과 설명</summary>

**B**

`setCanaryScale`로 트래픽과 별개로 새 버전의 규모를 지정할 수 있다. `setWeight`는 라우터가 보낼 트래픽 비율을 바꾼다.

</details>

### 48. 블루그린 배포에서 활성 Service가 새 버전으로 전환된 후 `postPromotionAnalysis`가 실패했다. 이전 ReplicaSet이 남아 있다면 컨트롤러는 어떻게 대응하는가?

- A. 배포를 중단하고 이전 안정 버전으로 트래픽을 되돌린다
- B. 이전 ReplicaSet을 즉시 삭제한다
- C. 새 버전을 안정 버전으로 확정한다
- D. 두 버전에 트래픽을 절반씩 나눈다

<details><summary>정답과 설명</summary>

**A**

승격 후 분석도 배포 성공 여부를 결정한다. 전환이 끝났더라도 분석이 실패하면 활성 Service를 이전 버전으로 되돌린다.

</details>

### 49. 하나의 AnalysisTemplate을 사용하되 서비스마다 Prometheus 쿼리의 대상을 다르게 지정하려 한다. Rollout이 넘긴 `service` 인자를 템플릿의 쿼리에서 어떻게 참조해야 하는가?

- A. `{{workflow.parameters.service}}`
- B. `{{args.service}}`
- C. `{{inputs.parameters.service}}`
- D. `{{result.service}}`

<details><summary>정답과 설명</summary>

**B**

AnalysisTemplate의 인자는 `args`로 참조한다. `inputs.parameters`는 Argo Workflows의 템플릿에서 쓰는 표현이다.

</details>

### 50. 분석 지표의 `failureLimit` 값을 0으로 설정했다. 첫 측정 결과가 명시한 실패 조건을 충족했고 모의 실행은 꺼져 있다. 이 지표는 어떻게 판정되는가?

- A. `Inconclusive`
- B. `Failed`
- C. `Running`
- D. `Successful`

<details><summary>정답과 설명</summary>

**B**

0은 실패를 한 번도 허용하지 않는다는 뜻이다. 첫 실패부터 허용 범위를 초과한다.

</details>

### 51. 한 번만 측정하는 분석에서 성공 조건은 `result[0] >= 0.99`, 실패 조건은 `result[0] < 0.95`다. 측정값이 0.97이면 이 측정의 결과는 무엇인가?

- A. `Error`
- B. `Failed`
- C. `Inconclusive`
- D. `Successful`

<details><summary>정답과 설명</summary>

**C**

0.97은 성공 조건도 실패 조건도 충족하지 않는다. 쿼리는 정상적으로 값을 반환했으므로 실행 오류도 아니다.

</details>

### 52. 새 지표의 판정 기준을 검증하려 한다. 실제 측정값을 기록하면서 이 지표가 실패해도 배포를 계속하려면 어떤 기능을 써야 하는가?

- A. 해당 지표의 측정 간격을 단축
- B. 해당 지표에만 `dryRun` 적용
- C. 해당 지표의 `failureLimit` 값을 0으로 설정
- D. 해당 지표를 템플릿에서 삭제

<details><summary>정답과 설명</summary>

**B**

모의 실행으로 설정한 지표도 실제로 측정하고 결과를 기록한다. 다만 분석의 최종 성공 여부를 결정할 때는 제외한다.

</details>

### 53. `shop`의 카나리 배포가 어느 단계에서 멈췄는지 확인하고 ReplicaSet별 Pod 상태도 계속 관찰하려 한다. 어떤 명령이 적합한가?

- A. `kubectl argo rollouts get rollout shop --watch`
- B. `argocd app history shop`
- C. `kubectl argo rollouts promote shop`
- D. `kubectl get service shop --watch`

<details><summary>정답과 설명</summary>

**A**

Rollouts 플러그인의 `get rollout`은 배포 단계와 하위 리소스를 보여 준다. `--watch`를 붙이면 변경 사항도 이어서 확인할 수 있다.

</details>

## Argo Events

### 54. 웹훅을 받은 뒤 데이터 변환 Workflow를 시작해야 한다. 이때 이벤트는 일반적으로 Argo Events의 각 구성 요소를 어떤 순서로 거치는가?

- A. Sensor → EventSource → EventBus → Workflow
- B. EventSource → Sensor → EventBus → Workflow
- C. EventBus → Sensor → EventSource → Workflow
- D. EventSource → EventBus → Sensor → Workflow

<details><summary>정답과 설명</summary>

**D**

EventSource가 요청을 이벤트로 발행하고 EventBus가 전달한다. Sensor는 의존성을 확인한 뒤 트리거로 Workflow를 제출한다.

</details>

### 55. Sensor의 의존성에 `name: input`, `eventSourceName: files`, `eventName: upload`가 있다. 이 이벤트에서 값을 추출하려면 트리거 파라미터의 `src.dependencyName`에 무엇을 써야 하는가?

- A. `upload`
- B. `files.upload`
- C. `input`
- D. `files`

<details><summary>정답과 설명</summary>

**C**

트리거는 Sensor 안에서 정의한 의존성 이름을 참조한다. EventSource 이름과 이벤트 이름으로 해당 의존성이 구독할 이벤트를 지정한다.

</details>

### 56. Sensor에 트리거가 두 개 있다. 알림은 `build` 이벤트만 오면 보내고 배포는 `build`와 `approval`이 모두 도착해야 시작한다. 조건을 각각 어디에 지정해야 하는가?

- A. Workflow의 `spec.parallelism`
- B. EventBus의 구독자 수
- C. EventSource의 웹훅 경로
- D. 각 트리거 템플릿의 `conditions`

<details><summary>정답과 설명</summary>

**D**

트리거마다 필요한 의존성을 다르게 조합할 수 있다. 알림에는 `build`, 배포에는 `build && approval`을 지정한다.

</details>

### 57. 매일 A와 B 이벤트가 모두 오면 보고서를 만든다. 전날의 A와 오늘의 B를 한 쌍으로 처리하지 않도록 자정마다 이미 충족된 조건을 초기화해야 한다. 어떤 기능을 써야 하는가?

- A. `eventSourceName`
- B. `conditionsReset`
- C. `retryStrategy`
- D. `dataKey`

<details><summary>정답과 설명</summary>

**B**

`conditionsReset`에 초기화 일정을 지정하면 이전 주기에 충족한 의존성이 다음 주기로 넘어가지 않는다.

</details>

### 58. 이벤트 데이터의 `body.count`가 숫자 5다. 이를 Kubernetes Job의 `spec.parallelism`에 문자열로 변환하지 않고 전달하려면 어떤 파라미터 옵션이 필요한가?

- A. `contextKey: count`
- B. `useRawData: false`
- C. `value: "5"`
- D. `useRawData: true`

<details><summary>정답과 설명</summary>

**D**

기본적으로 추출한 값은 문자열로 전달된다. `useRawData`를 켜면 숫자를 비롯해 각 값의 원래 자료형을 유지할 수 있다.

</details>

### 59. Sensor 의존성의 데이터 필터 두 개가 각각 리전과 주문 금액을 검사한다. 둘 중 적어도 하나를 통과하면 이벤트를 허용하려 한다. 이때 `filters.dataLogicalOperator`에 어떤 값을 써야 하는가?

- A. `and`
- B. `or`
- C. `not`
- D. `xor`

<details><summary>정답과 설명</summary>

**B**

`or`를 지정하면 같은 의존성의 데이터 필터 중 하나만 통과해도 된다. 트리거의 `conditions`는 서로 다른 의존성을 조합할 때 쓴다.

</details>

### 60. 웹훅을 보냈지만 Workflow가 시작되지 않는다. 외부 작업을 실행하지 않고 Sensor가 수신한 이벤트의 내용을 로그로 확인하려면 어떤 트리거가 가장 적합한가?

- A. `argoWorkflow`
- B. `k8s`
- C. `log`
- D. `http`

<details><summary>정답과 설명</summary>

**C**

로그 트리거로 이벤트 내용을 확인하면 수신 여부와 파라미터 경로를 점검할 수 있다. 실제 작업을 제출할 필요가 없다.

</details>

## 참고 자료

- **1–22번**, [Core Concepts](https://argo-workflows.readthedocs.io/en/latest/workflow-concepts/), [Workflow Fields](https://argo-workflows.readthedocs.io/en/latest/fields/), [DAG](https://argo-workflows.readthedocs.io/en/latest/walk-through/dag/), [Artifacts](https://argo-workflows.readthedocs.io/en/latest/walk-through/artifacts/), [Parameters](https://argo-workflows.readthedocs.io/en/latest/walk-through/parameters/), [Loops](https://argo-workflows.readthedocs.io/en/latest/walk-through/loops/), [Workflow Templates](https://argo-workflows.readthedocs.io/en/latest/workflow-templates/), [Cron Workflows](https://argo-workflows.readthedocs.io/en/latest/cron-workflows/), [Artifact Repository Ref](https://argo-workflows.readthedocs.io/en/latest/artifact-repository-ref/), [Volumes](https://argo-workflows.readthedocs.io/en/latest/walk-through/volumes/), [Conditionals](https://argo-workflows.readthedocs.io/en/latest/walk-through/conditionals/), [Synchronization](https://argo-workflows.readthedocs.io/en/latest/synchronization/), [Retries](https://argo-workflows.readthedocs.io/en/latest/retries/), [Container Set](https://argo-workflows.readthedocs.io/en/latest/container-set-template/)
- **23–42번**, [Application Specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/), [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/), [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/), [Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/), [Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/), [Sync Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/), [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), [Multiple Sources](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/), [Sync Windows](https://argo-cd.readthedocs.io/en/stable/user-guide/sync_windows/), [App Deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/), [Cluster Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/), [List Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-List/)
- **43–53번**, [Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/), [Blue-Green](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/), [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/), [Traffic Management](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/), [Getting Started](https://argo-rollouts.readthedocs.io/en/stable/getting-started/), [Specification](https://argo-rollouts.readthedocs.io/en/stable/features/specification/)
- **54–60번**, [EventSource](https://argoproj.github.io/argo-events/concepts/event_source/), [EventBus](https://argoproj.github.io/argo-events/concepts/eventbus/), [Sensor](https://argoproj.github.io/argo-events/concepts/sensor/), [Triggers](https://argoproj.github.io/argo-events/concepts/trigger/), [Data Filters](https://argoproj.github.io/argo-events/sensors/filters/data/), [Trigger Conditions](https://argoproj.github.io/argo-events/sensors/trigger-conditions/), [Parameterization](https://argoproj.github.io/argo-events/tutorials/02-parameterization/), [Service Accounts](https://argoproj.github.io/argo-events/service-accounts/), [Filters](https://argoproj.github.io/argo-events/sensors/filters/intro/), [Log Trigger](https://argoproj.github.io/argo-events/sensors/triggers/log/)

## 전체 정답표

<details><summary>전체 정답표 펼치기</summary>

| 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 | 번호 | 정답 |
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
