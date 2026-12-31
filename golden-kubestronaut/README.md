# 골든 쿠버스트로넛(Golden Kubestronaut) 자격증별 자료

[English](#english)

골든 쿠버스트로넛을 취득한 최보현 님([@Brilly-Bohyun](https://github.com/Brilly-Bohyun))이 자격증별 예제 문제와 학습 자료를
정리하는 폴더입니다. 인프런 강의 [쿠버네티스, MCP 등 자격증 잘 준비하는 법 (CKA, CKS ... MCPA)](https://inf.run/RSfkC)의
섹션 3 영상과 함께 사용합니다.

## 구조

자격증마다 폴더를 두고 예제 문제는 그 아래 `brilly-bohyun-exam/`에 둡니다.

```
golden-kubestronaut/
├── capa/
│   └── brilly-bohyun-exam/
│       ├── exam-01.en.md
│       ├── exam-01.ko.md
│       ├── exam-02.en.md
│       ├── exam-02.ko.md
│       ├── exam-03.en.md
│       └── exam-03.ko.md
├── cgoa/
│   ├── cgoa-guide-ko.pdf
│   └── brilly-bohyun-exam/
│       ├── exam-01.en.md
│       ├── exam-01.ko.md
│       ├── exam-02.en.md
│       ├── exam-02.ko.md
│       ├── exam-03.en.md
│       └── exam-03.ko.md
├── cnpa/
│   ├── cnpa-guide-ko.pdf
│   └── brilly-bohyun-exam/
│       ├── exam-01.en.md
│       ├── exam-01.ko.md
│       ├── exam-02.en.md
│       ├── exam-02.ko.md
│       ├── exam-03.en.md
│       └── exam-03.ko.md
└── cnpe/
    ├── cnpe-guide-ko.pdf
    └── brilly-bohyun-exam/
        ├── exam-01.en.md
        ├── exam-01.ko.md
        ├── exam-02.en.md
        ├── exam-02.ko.md
        ├── exam-03.en.md
        └── exam-03.ko.md
```

## CAPA 자료

- CAPA 예제 시험 01 (60문항), [한국어](capa/brilly-bohyun-exam/exam-01.ko.md), [영어](capa/brilly-bohyun-exam/exam-01.en.md)
- CAPA 예제 시험 02 (60문항), [한국어](capa/brilly-bohyun-exam/exam-02.ko.md), [영어](capa/brilly-bohyun-exam/exam-02.en.md)
- CAPA 예제 시험 03 (60문항), [한국어](capa/brilly-bohyun-exam/exam-03.ko.md), [영어](capa/brilly-bohyun-exam/exam-03.en.md)

### 예제 시험 검토

- 문제 작성에 참여한 AI가 정답과 해설을 가리고 보기 순서를 섞은 영어 문제지로 180문항을 다시 풀었습니다. 세트마다 60문항 모두 정답표와 일치했습니다.
- 180문항의 정답과 해설을 Argo와 Kubernetes 등의 공식 문서와 대조했습니다. 한영판의 조건과 보기 순서를 확인하고 118문항에서 질문, 보기 또는 해설을 다듬었습니다. 정답은 바뀌지 않았습니다.

## CGOA 자료

- [CGOA 시험 안내 (슬라이드 PDF)](cgoa/cgoa-guide-ko.pdf)
- CGOA 예제 시험 01 (60문항), [한국어](cgoa/brilly-bohyun-exam/exam-01.ko.md), [영어](cgoa/brilly-bohyun-exam/exam-01.en.md)
- CGOA 예제 시험 02 (60문항), [한국어](cgoa/brilly-bohyun-exam/exam-02.ko.md), [영어](cgoa/brilly-bohyun-exam/exam-02.en.md)
- CGOA 예제 시험 03 (60문항), [한국어](cgoa/brilly-bohyun-exam/exam-03.ko.md), [영어](cgoa/brilly-bohyun-exam/exam-03.en.md)

### 예제 시험 검토

- 문제 작성에 참여한 AI가 정답과 해설을 가리고 보기 순서를 섞은 영어 문제지로 180문항을 다시 풀었습니다. 세트마다 60문항 모두 기존 정답표와 일치했습니다.
- 한영판의 정답과 해설을 OpenGitOps, Kubernetes, Argo CD, Flux 등 관련 공식 문서와 대조했습니다. 조건이 모호한 보기와 설명을 포함해 17문항을 다듬고 다시 풀었습니다. 정답은 바뀌지 않았습니다.

## CNPA 자료

- [CNPA 시험 안내 (슬라이드 PDF)](cnpa/cnpa-guide-ko.pdf)
- CNPA 예제 시험 01 (85문항), [한국어](cnpa/brilly-bohyun-exam/exam-01.ko.md), [영어](cnpa/brilly-bohyun-exam/exam-01.en.md)
- CNPA 예제 시험 02 (85문항), [한국어](cnpa/brilly-bohyun-exam/exam-02.ko.md), [영어](cnpa/brilly-bohyun-exam/exam-02.en.md)
- CNPA 예제 시험 03 (85문항), [한국어](cnpa/brilly-bohyun-exam/exam-03.ko.md), [영어](cnpa/brilly-bohyun-exam/exam-03.en.md)

### 예제 시험 검토

- 정답과 해설을 가리고 보기 순서를 섞은 영어 문제지로 255문항을 다시 풀었습니다. 세트마다 85문항 모두 기존 정답표와 일치했습니다. 재풀이는 문제 작성에 참여한 AI가 별도 단계로 진행했습니다.
- 한국어와 영어 해설을 대조하고 문항별 설명을 CNCF, Kubernetes, OpenGitOps, DORA 등 관련 공식 문서와 비교했습니다. 검토 결과를 14문항의 문제, 보기 또는 해설에 반영했습니다.

## CNPE 자료

- [CNPE 시험 안내 (슬라이드 PDF)](cnpe/cnpe-guide-ko.pdf)
- CNPE 예제 시험 01 (실습 과제 15개), [한국어](cnpe/brilly-bohyun-exam/exam-01.ko.md), [영어](cnpe/brilly-bohyun-exam/exam-01.en.md)
- CNPE 예제 시험 02 (실습 과제 15개), [한국어](cnpe/brilly-bohyun-exam/exam-02.ko.md), [영어](cnpe/brilly-bohyun-exam/exam-02.en.md)
- CNPE 예제 시험 03 (실습 과제 15개), [한국어](cnpe/brilly-bohyun-exam/exam-03.ko.md), [영어](cnpe/brilly-bohyun-exam/exam-03.en.md)

## 안내

- 시험 범위를 바탕으로 직접 만든 예제 문제이며 실제 시험 문제가 아닙니다.
- 리눅스 재단과 CNCF의 공식 자료가 아닙니다.
- 라이선스는 저장소의 [LICENSE](../LICENSE)를 따릅니다.

## English

Practice questions and study notes for each certification in the Golden Kubestronaut program, maintained by
Bohyun Choi ([@Brilly-Bohyun](https://github.com/Brilly-Bohyun)), who holds the Golden Kubestronaut title.
They accompany section 3 of the Inflearn course above.

- Each certification has its own folder, with practice questions under `brilly-bohyun-exam/`.
- CAPA practice exam 01 (60 questions), [English](capa/brilly-bohyun-exam/exam-01.en.md), [Korean](capa/brilly-bohyun-exam/exam-01.ko.md).
- CAPA practice exam 02 (60 questions), [English](capa/brilly-bohyun-exam/exam-02.en.md), [Korean](capa/brilly-bohyun-exam/exam-02.ko.md).
- CAPA practice exam 03 (60 questions), [English](capa/brilly-bohyun-exam/exam-03.en.md), [Korean](capa/brilly-bohyun-exam/exam-03.ko.md).
- The AI that helped write the CAPA exams retook all 180 questions in English with answers and explanations hidden and options shuffled. All 60 answers in each set matched the key. A review of the answers and explanations against official Argo and Kubernetes documentation, along with a comparison of the Korean and English versions, led to revisions in 118 questions. The answer keys remained unchanged.
- [CGOA exam guide slides (Korean PDF)](cgoa/cgoa-guide-ko.pdf).
- CGOA practice exam 01 (60 questions), [English](cgoa/brilly-bohyun-exam/exam-01.en.md), [Korean](cgoa/brilly-bohyun-exam/exam-01.ko.md).
- CGOA practice exam 02 (60 questions), [English](cgoa/brilly-bohyun-exam/exam-02.en.md), [Korean](cgoa/brilly-bohyun-exam/exam-02.ko.md).
- CGOA practice exam 03 (60 questions), [English](cgoa/brilly-bohyun-exam/exam-03.en.md), [Korean](cgoa/brilly-bohyun-exam/exam-03.ko.md).
- The AI that helped write the CGOA exams retook all 180 questions in English with answers and explanations hidden and options shuffled. All 60 answers in each set matched the key. A review of both language versions against official documentation led to revisions in 17 questions. All 17 were retested and the keys remained unchanged.
- [CNPA exam guide slides (Korean PDF)](cnpa/cnpa-guide-ko.pdf).
- CNPA practice exam 01 (85 questions), [English](cnpa/brilly-bohyun-exam/exam-01.en.md), [Korean](cnpa/brilly-bohyun-exam/exam-01.ko.md).
- CNPA practice exam 02 (85 questions), [English](cnpa/brilly-bohyun-exam/exam-02.en.md), [Korean](cnpa/brilly-bohyun-exam/exam-02.ko.md).
- CNPA practice exam 03 (85 questions), [English](cnpa/brilly-bohyun-exam/exam-03.en.md), [Korean](cnpa/brilly-bohyun-exam/exam-03.ko.md).
- The AI that helped write the questions retook all 255 with the answer key and explanations hidden and the choices shuffled. All answers matched the keys. Comparing the explanations in both languages with official documentation led to revisions in 14 questions.
- [CNPE exam guide slides (Korean PDF)](cnpe/cnpe-guide-ko.pdf).
- CNPE practice exam 01 (15 hands-on tasks), [English](cnpe/brilly-bohyun-exam/exam-01.en.md), [Korean](cnpe/brilly-bohyun-exam/exam-01.ko.md).
- CNPE practice exam 02 (15 hands-on tasks), [English](cnpe/brilly-bohyun-exam/exam-02.en.md), [Korean](cnpe/brilly-bohyun-exam/exam-02.ko.md).
- CNPE practice exam 03 (15 hands-on tasks), [English](cnpe/brilly-bohyun-exam/exam-03.en.md), [Korean](cnpe/brilly-bohyun-exam/exam-03.ko.md).
- These are original practice questions based on the exam domains, not actual exam questions.
- Not official Linux Foundation or CNCF material.
- Licensed under the repository [LICENSE](../LICENSE).
