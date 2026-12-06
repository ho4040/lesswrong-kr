---
title: "[요약] 나의 AGI 안전성 연구: 2026년 회고와 2027년 계획"
date: 2026-12-04T15:11:24.914Z
draft: false
tags: ["LessWrong", "요약"]
summary: ""
original:
  title: "My AGI safety research: 2026 review, ’27 plans"
  url: "https://www.lesswrong.com/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans"
  author: "Steven Byrnes"
  date: 2026-12-04
  score: 116
mode: "summary"
license: "원문 라이선스에 따름 (LessWrong)"
---

> **원문**: [My AGI safety research: 2026 review, ’27 plans](https://www.lesswrong.com/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans)
> **작성자**: Steven Byrnes · 2026-12-04 · 👍 116
>
> 본 글은 원문이 길어 LessWrong 인기 게시글을 AI로 자동 요약한 것입니다. 전체 내용은 원문을 참고하세요.

---

**TL;DR: Steve Byrnes의 2026년 AGI 안전 연구 회고. 뇌와 유사한 모델 기반 RL 에이전트(brain-like AGI)에 대한 기술적 정렬 문제를 인간의 사회적 본능 연구를 통해 해결하려는 그의 지속적 연구 방향을 정리.**

## 1. 배경 및 위협 모델

Byrnes의 핵심 위협 모델은 2019년 이후 동일:
- 인간 지능의 "비법"은 피질 중심의 균일한 학습 알고리즘
- 이 알고리즘은 LLM과 다르고 더 강력함
- 언젠가 누군가 이를 역설계하거나 재발명할 것이고, 그때 AGI/ASI가 등장
- 이런 brain-like AGI는 모델 기반 강화학습(RL) 에이전트 범주에 속함
- 새로운 정렬 기법 없이는 기본적으로 **무자비한 소시오패스 AGI**가 등장할 것

그가 LLM이 아닌 brain-like AGI에 집중하는 이유: (외교적) 분야 간 위험 분산 필요, (비외교적) LLM 패러다임은 진짜 AGI로 가는 길이 아니라고 봄.

## 2. 핵심 연구 방향: 인간의 사회적 본능 이해

Brain-like AGI는 모델 기반 RL 시스템 + 보상 함수로 구성됨. 인간의 "타고난 동기"(innate drives)에는 사회적 본능이 포함되어 있어, 이를 깊이 이해하면 정렬 문제 해결에 도움이 될 것. 인간이 완전한 소시오패스가 아니라는 사실 자체가 흥미로운 사례 연구.

연구 흐름: 2019-2024 신경과학 집중 → 2024말-2026중반 정렬 직접 사고 → 2026년 7월 이후 다시 신경과학으로 전환.

## 3. 2026년 활동 요약

### 3.1 인간 유사 사회적 동기를 통한 정렬 연구
- **"Empowerment, corrigibility, etc. are simple abstractions"** (5월, 수상작)
- **"'Act-based approval-directed agents', for IDA skeptics"** (3월)
- **"Notes on technical alignment via human-like social drives"** (7월, 핵심 진척 보고)

### 3.2 신경과학·심리학
≈12편의 포스트 시리즈 준비 중 (불안, 해리, 성차, 알렉시티미아, 자폐 4편, 개정된 Awakening/Enlightenment 포스트 등). 2027년 리뷰에 포함 예정.

### 3.3 무자비한 소시오패스 AGI를 왜 예상해야 하는가
LLM 등장 이후 과거의 비관적 논증이 커뮤니티에서조차 잊혀지고 있어, 재설명 작업 진행:
- **"RL & search is a terrifying way to build AGI (an FAQ)"** (7월, 가장 추천)
- **"Why we should expect ruthless sociopath ASI"** (2월)
- **"Four LLM loss functions → four flavors of LLM misalignment"** (8월, 역대 최다 추천)

반대쪽으로 지나치게 간 사람들에 대한 반론: "Sympathy for both sides of the egregious misalignment debate" (6월), "Some 'coherence arguments' are two different things in a trenchcoat" (11월)

### 3.4 LLM 관련 (주 관심사 아님)
여러 LLM 관련 사이드 포스트 작성. 공통 테마: LLM RL이 주목받지만 실제로는 모방 학습(사전학습·SFT)이라는 빙산 위의 일각.

### 3.5 기존 포스트 수정
- **"New version of 'Intro to Brain-Like-AGI Safety'"** (1월)
- 2024년 "Neuroscience of human social instincts" 프리프린트 등록

### 3.6-3.7 아웃리치
- AGI/ASI가 왜 중요한지 설명하는 글들: "The brain is a machine that runs an algorithm", "What do I mean by 'Artificial General Intelligence'?" 등
- Dwarkesh 팟캐스트 언급, Doom Debates 재출연 (YouTube 16,000회 조회)
- Bay Area 방문 중 AGI 연구 리더에게 "이웃집 딸이 내일 교통사고로 죽는다면 슬프지 않겠느냐"고 설명해야 했던 초현실적 일화

## 4. 2027 계획

매년 동일: brain-like AGI 기술적 정렬 문제를 해결하거나(또는 해결 불가능함을 증명), 이를 위한 진전을 이루기. 보상 함수와 훈련 환경에 대한 의사코드, 사전 검증 가능한 측면 파악 등 포함. 즉각적 다음 단계는 §3.2의 신경과학·심리학 정리와 성격이 신경과학과 어떻게 연결되는지에 대한 더 넓은 이해.
