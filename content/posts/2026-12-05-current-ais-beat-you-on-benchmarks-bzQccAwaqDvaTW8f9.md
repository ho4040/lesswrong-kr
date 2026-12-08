---
title: "현재 AI는 벤치마크에서 당신을 이긴다"
date: 2026-12-05T02:35:17.626Z
draft: false
tags: ["LessWrong", "번역"]
summary: ""
original:
  title: "Current AIs beat you on benchmarks"
  url: "https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks"
  author: "Fabien Roger"
  date: 2026-12-05
  score: 81
mode: "translate"
license: "원문 라이선스에 따름 (LessWrong)"
---

> **원문**: [Current AIs beat you on benchmarks](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks)
> **작성자**: Fabien Roger · 2026-12-05 · 👍 81
>
> 본 글은 LessWrong 인기 게시글을 AI로 자동 번역한 것입니다. 번역 오류는 [GitHub 이슈](https://github.com/ho4040/lesswrong-kr/issues)로 알려주세요.

---

현재 AI들은 벤치마크에서 당신을 이깁니다.  
하지만 1000배 속도로 실행되는 당신의 복사본 수조 개는 세계를 장악할 수 있을지도 모릅니다.  
따라서 저는 (거의 갱신되지 않는) 벤치마크에 의존하는 속도 조절(pacing) 제안에 회의적입니다.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796434410/lexical_client_uploads/vjfmjwgvg1quxpodyimf.png)

*이것은 제 개인적 견해이며, 제 고용주의 견해를 대변하지 않습니다.*

AI 대 인간
---------

AI는 꽤 오래 전부터 다음 토큰 예측에서 인간을 압도적으로 능가해 왔습니다. GPT-3는 [상당한 격차로](https://arxiv.org/pdf/2212.11281) 모든 인간을 압도합니다.

AI는 또한 우리가 측정할 수 있는 대부분의 것에서 초인간적인 수준이 되기 시작했습니다. GPT-6.2 Astra와 비견될 만한 ECI를 얻으려면, 당신은 아마도 (Astra처럼) 다음을 해야 할 것입니다:

*   수십 년간 미해결로 남아 있던 몇 가지 에르되시 문제를 풀어야 함
*   프로그래밍 대회에서 최상위 인간들과 견줄 만한 점수를 받아야 함
*   매우 큰 소프트웨어 프로젝트나 긴 비디오 게임 클리어처럼 AI가 아직 그다지 잘하지 못하는 것들에서도 괜찮게 해야 함

하지만 1000배 속도로 실행되는 당신의 복사본 수조 개가 매우 광범위하게 배치된다면 세계를 장악할 수 있을 것입니다. 어떤 정신이 높은 perplexity를 가지거나 낮은 ECI를 가진다는 것은 그것이 인류를 무력화할 능력이 없다는 강력한 증거가 아닙니다.

(이 비교는 완전히 공정하지는 않습니다. 1000배 속도로 실행되는 당신의 복사본 수조 개는 실제로 에르되시 문제를 꽤 잘 풀 수 있을 테니까요. 하지만 저는 그 분산+가속화된 버전의 당신과 비교하더라도 많은 벤치마크에서 실제로 초인간적인 AI가 그리 멀지 않았다고 생각합니다. 저는 1000배 속도로 실행되는 저의 수조 개 복사본이 한 달 안에 밀레니엄 상 문제를 풀 수 있을 것이라고는 생각하지 않습니다.)

상관관계 깨뜨리기
-----------------

낮은 벤치마크 성능을 보이는 위험한 AI를 얻는 한 가지 사소한 방법은 샌드배깅하거나 벤치마크를 [조작하는](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) 것입니다.

그러나 조작이 없더라도 저는 지능 폭발 기간 동안 벤치마크가 우리를 저버릴 가능성이 높다고 의심합니다. 진화가, 우리를 그런 일들에 서툴게 만들려고 시도조차 하지 않으면서도, 다음 토큰 예측과 수학 문제 해결에 극도로 서툰 강력한 정신을 만들어내는 훈련 알고리즘을 찾아낼 수 있다면, AI가 AI 연구에 충분히 능숙해지면 그런 알고리즘을 찾으려는 동기를 가진 AI 보조 인간들도 GPU에서 작동하는 그런 알고리즘을 성공적으로 찾아낼 것이라고 저는 의심합니다.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796436233/lexical_client_uploads/h516acfootdjraevcniq.png)

일부 벤치마크는 조작하기 어렵지 않나요? 어떤 의미에서는 그렇지만, 그것들은 잘못된 방향으로 조작하기 어렵습니다: 다음 토큰 예측에 *정말* 뛰어나다면 세계를 장악할 능력이 있을 가능성이 높지만, 그 반대가 참인 벤치마크를 찾기는 매우 어렵습니다:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796436124/lexical_client_uploads/dmmqym9ii0n5sbidiahx.png)

속도 조절
--------

이것은 능력 측정에 기반한 모든 속도 조절 체제가 실패할 운명이라는 뜻일까요? 아마도 아닙니다: 규제 당국이 당신이 내부적으로 진행 상황을 어떻게 추적하는지에 대한 모든 세부 사항을 알게 되면, 그들은 아마도 당신의 능력이 얼마나 빠르게 발전하고 있는지, 당신의 AI가 모든 것에서 압도적으로 초인간적이 되기 시작하는지에 대해 어느 정도 판단할 수 있을 것입니다. 하지만 이는 다음을 의미합니다:

1.  AI 기업들이 기술 트리의 동일한 부분을 추구하게 될 만큼 충분한 확산이 일어나지 않는 한, AI 기업들 간의 능력 비교에 어려움을 겪을 수 있습니다;
2.  "[검증하기 사소한 어떤 조건]을 충족하지 못하면 더 똑똑한 AI 구축을 중단하라"와 같은 단순한 규칙에서조차 규제 당국의 판단에 크게 의존해야 할 가능성이 높습니다.

하지만 이런 문제가 없는 속도 조절 제안들도 있습니다. 예컨대 컴퓨팅 상한선, 배포 지연, 혹은 그냥 모든 AI R&D를 금지하는 것 등입니다.

그러한 속도 조절 체제에서도 능력에 대한 투명성은 여전히 규제 당국과 대중에게 정보를 제공하는 데 매우 유용하며, 위험과 능력 벤치마크 간의 상관관계를 깨뜨리는 것을 몇몇 조 달러짜리 기업들의 핵심 우선순위로 삼지 않는다면 그 상관관계가 깨질 위험은 더 낮아질 것입니다.
