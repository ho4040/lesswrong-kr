---
title: "[요약] 알리바바의 B300이 중국에 있다고?"
date: 2026-12-10T18:00:01.074Z
draft: false
tags: ["LessWrong", "요약"]
summary: ""
original:
  title: "Are Alibaba's B300s in China?"
  url: "https://www.lesswrong.com/posts/HEDCE4bbWJymkg4yv/are-alibaba-s-b300s-in-china"
  author: "agg"
  date: 2026-12-10
  score: 123
mode: "summary"
license: "원문 라이선스에 따름 (LessWrong)"
---

> **원문**: [Are Alibaba's B300s in China?](https://www.lesswrong.com/posts/HEDCE4bbWJymkg4yv/are-alibaba-s-b300s-in-china)
> **작성자**: agg · 2026-12-10 · 👍 123
>
> 본 글은 원문이 길어 LessWrong 인기 게시글을 AI로 자동 요약한 것입니다. 전체 내용은 원문을 참고하세요.

---

**TL;DR: 알리바바 등 중국 기업들은 미국 수출 규제 대상인 NVIDIA Blackwell GPU(B200/B300/GB200/GB300 등)를 "L20D" 같은 가짜 이름으로 위장해 운용 중이며, 공개된 GitHub 저장소의 프로파일 로그·커널 벤치마크 메타데이터를 통해 그 존재와 위치(울란차부 데이터센터)까지 추적 가능하다.**

## 발견: "L20D"는 사실 B300이다

저자는 중국 저장소에서 반복적으로 등장하는 "L20D"라는 이름의 GPU에 주목했다. L20은 미국에서 판매되는 L40보다 1/3 낮은 성능의 평범한 GPU인데, L20D는 훨씬 강력했다.

알리바바의 [RTP-LLM](https://github.com/alibaba/rtp-llm) 저장소의 PyTorch 프로파일 트레이스를 보면:

- **totalGlobalMem: 287.4 GB** (B300의 288 GB에 근접)
- **computeMajor: 10, computeMinor: 3** → NVIDIA 공식 문서상 B300 시리즈
- **148 SMs**

이는 명백한 **B300 SXM6**다. 사실 알리바바 자신들이 핸드오프 문서에 "실험 머신은 각각 8×B300이며, 머신 이름 L20D는 L20 GPU를 의미하지 않는다"고 직접 명시했다. 오픈소스 커널 튜닝 에이전트 Atrex의 docstring에도 "B300이 L20D로 **민감화 처리(desensitized)** 되어 보고된다"고 적혀 있다.

## 위장 코드 전체 매핑

같은 방식으로 저자는 다음 매핑을 확인했다:

- **L20D** → B300 SXM6
- **L20C** → B200
- **L20B** → GB300
- **L20A** → GB200
- **L20X** → H200
- **L20Y** → H800
- **L20Z** → H100
- **H20D, H20Z** → H200
- **B30Z** → B300
- **B20Z** → B200 (가끔 B300)
- **H20G** → B300
- **M403** → H200

## 위치 추적: 울란차부(Ulanqab)

커널 벤치마크 JSON에는 GPU UUID와 PCI 버스 ID가 포함돼 있다. 저자는 UUID로 동일 저장소를 역검색해 **호스트명**까지 찾아냈다:

`agate-l20d-asi-wlcb-lj-01-1-0-v1-tct5f-worker-d7da-worker-5n694`

20개 프로파일, 87개 UUID를 교차 분석해 호스트명을 해독:

- **agate**: Atrex Kernel Agent의 GPU 게이트웨이
- **l20d**: 위장된 "GPU 타입"
- **asi**: 내부 컨테이너 매니저
- **wlcb**: 사이트 = 울란차부(Wulanchabu)
- **lj-01**: Lingjun 클러스터 01

`wlcb`가 울란차부라는 것은 여러 증거로 확증된다:
- 알리바바가 링크한 대시보드 `asi_wlcb_ai_infra_lj_01`의 사이트 코드 `na130`은 알리바바 공식 문서상 울란차부
- Uptime Institute는 해당 시설을 "Alibaba (Ulanqab-NA130) Building-A Data Center"로 명시
- rtp-llm 저장소의 README에는 GLM-5.3 추론 보정 파일 `l20d_wlcb_zhipu`가 WLCB에서 운용된다고 기록

또한 메모리 클럭 × 버스 폭 계산 시 **7672 GB/s**로, 미국 수출 규제 상한 6500 GB/s를 초과한다.

## 결론

단순한 검색만으로도 중국 본토에 있는 12개 이상의 중국 기업 소유 Blackwell GPU(B200/B300/GB300)들을 식별할 수 있다. 수출 통제 우회 정황이 공개 저장소에 **놀라울 정도로 많이** 노출되어 있으며, 위장을 수행하는 측의 보안 의식이 매우 허술하다는 것이 저자의 결론이다.
