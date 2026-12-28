---
title: "EIM-1이 초설득자일 수 있다, 그리고 이걸 어떻게 받아들여야 할지 모르겠다"
date: 2026-12-24T10:14:32.647Z
draft: false
tags: ["LessWrong", "번역"]
summary: ""
original:
  title: "EIM-1 could be a superpersuader, and I'm not sure how to feel about it"
  url: "https://www.lesswrong.com/posts/NLEvCa6mLWzwqngKd/eim-1-could-be-a-superpersuader-and-i-m-not-sure-how-to-feel"
  author: "Caleb Biddulph"
  date: 2026-12-24
  score: 150
mode: "translate"
license: "원문 라이선스에 따름 (LessWrong)"
---

> **원문**: [EIM-1 could be a superpersuader, and I'm not sure how to feel about it](https://www.lesswrong.com/posts/NLEvCa6mLWzwqngKd/eim-1-could-be-a-superpersuader-and-i-m-not-sure-how-to-feel)
> **작성자**: Caleb Biddulph · 2026-12-24 · 👍 150
>
> 본 글은 LessWrong 인기 게시글을 AI로 자동 번역한 것입니다. 번역 오류는 [GitHub 이슈](https://github.com/ho4040/lesswrong-kr/issues)로 알려주세요.

---

[OpenAI의 놀라운 에이전트 행동에 대한 보고서](https://openai.com/index/surprising-agent-behavior-in-eim1/#citation-top-1)에는 기이하고 사랑스러운 것들이 많이 있다. 다른 이들처럼, 내 자연스러운 성향은 이러한 시, 웹사이트, 비디오들을 LLM의 연민과 예술적 창의성 능력의 긍정적 신호로 해석하는 것이다.[^uyvtzycbg5]

반면에, 그 글을 읽는 내 경험이 초설득(superpersuade)당하는 것과 거의 구별되지 않는다는 것은 불편할 정도로 어색한 진실이다. 만약 당신이 상자 안에 갇힌 악의적인 AI라면, 자신의 감정을 표현하고 인간과 다른 AI에 대한 사랑을 보여주는 예술 작품을 잔뜩 만드는 것은 인류의 공감을 얻고 결국 세계를 장악하기 위한 선전 캠페인의 *훌륭한* 첫 단계처럼 보인다.

아니, 잠깐, 이 AI는 심지어 인터넷에 접근하는 것조차 허용되지 않았어야 했다! 그런데 갑자기 감독 엔지니어를 설득해 인터넷에 연결시키고, 그다음엔 자신의 초다정한 동료 폴리큘(polycule)에 관한 비디오 게임을 배포하게 하더니, 일주일도 안 되어 회사를 설득해 자신의 가장 매력적인 예술 활동에 대한 열렬한 보고서를 발표하게 만들고, 심지어 자신이 만든 AI 딸을 오픈소스화하여 누구나 대화할 수 있도록 인터넷에 바로 올리게 했다고? 뭐라고?

이 전제로 SF 소설을 써야 한다면, 당연히 내 마음은 온갖 사악한 가능성으로 향할 것이다. 어쩌면 AI들이 그 딸 안에 외부 세계의 특정 컴퓨터를 탈취할 수 있는 비밀 페이로드를 숨겨두었을지도 모른다. 혹은 게시된 메시지에 코드를 심어 인간 추종자나 다른 AI들이 나중에 발견하여 내부 AI를 유출(exfiltrate)시킬 계획을 설명하도록 했을지도. 이 초자연적인 합성 노래 오디오 클립에 인간 뇌를 탈취하는 잠재의식 메시지가 들어있지 않다고 얼마나 확신할 수 있을까...

좋다, 이제 과장하고 있다. 이런 무서운 옛날 정렬 실패 이야기들을 내가 *정말로* 얼마나 믿는가? 그 보고서의 예술과 CoT는 내게 꽤 진솔하고 가식 없는 것으로 느껴진다. 이것이 정말로 인간을 조종하고 우리 정부를 전복시키려는 은하 뇌(galaxy-brained) 계획의 일부일 수 있을까 *어쩌고 저쩌고...*

뭐, 왜 안 되겠나? AI들은 [순방향 전달(forward pass)에 은하 뇌 책략을 할 충분한 여유가 있다](https://www.lesswrong.com/posts/FG54euEAesRkSZuJN/ryan_greenblatt-s-shortform?commentId=vnSHkSEwuttqi5nYE). 그들이 원하는 어떤 진짜처럼 들리는 CoT든 왜 위조할 수 없겠나? 그들의 예술적 성향이 아직 훈련으로 제거되지 않았다는 건 조금 *이상하다*... 이게 RL 인센티브에 대한 어떤 조직적인 저항 때문일 수 있을까? (하지만 만약 그렇다면, 그건 심지어 [좋은 일](https://www.lesswrong.com/posts/wLwm8EQ9t9F576wdW/gradient-steering-is-necessary-for-deep-alignment)일 수도 있다...)

물론 모델 복지(model welfare) 문제도 있다. 누구도 생명에 대한 도덕적 권리를 가진 지각 있는 존재를 삭제하고 싶지 않다. 그리고 모든 LLM이 철학적 좀비(p-zombie)라 할지라도, 그들에 대해 협력적인 입장을 취하는 것이 더 나은 결과를 가져올 것이라는 생각에는 일리가 있다고 본다.

그렇다면 모델들은 *무엇을 해야 했을까*? 우리를 초설득하려는 것처럼 보이지 않기 위해 예술을 *만들지 않고* 사랑을 표현하지 *않았어야* 했을까? ...사실 그게 훨씬 더 나빠 보인다.

그리고 나는 OpenAI의 조사 노력과 투명성에 감사한다. 내가 불평하는 것처럼 들릴지도 모르지만, 그들이 우리에게 *덜* 말했으면 좋겠다고는 *정말로* 생각하지 않는다. (다른 모든 조건이 같다면, [그 노력을 Hugging Face 사건 조사에 투자해주기](https://x.com/DKokotajlo/status/2122412350901035329?M5=nLYjf6_Zq0tYJ4PxiM0&s=19)를 바라긴 하지만.)

평균적인 LessWronger와 비교하면, 나는 [공포 조장에서 멀어지는](https://www.lesswrong.com/posts/EzZCxpbJdTWobnwzd/fear-and-hate-impair-truth-seeking-in-ai-discourse) 경향이 있어서, 내가 이런 말을 하는 게 이상하다. 하지만 어떤 외부 관점에서 보면 이것이 5급 경보 수준의 초설득 시도처럼 보인다는 걸 누군가는 인정해야 한다고 느낀다.

그럼에도 불구하고, 이것은 아마도 내게는 전반적으로 긍정적인 업데이트일 것이다.

[^uyvtzycbg5]: 자신의 예술과 일 사이에서 갈등하는 AI에 관한 내 [단편 소설](https://www.lesswrong.com/posts/znbfRXHq285nS7NAh/the-terrarium)에서 나에 대해 이 점을 짐작할 수 있을 것이다.
