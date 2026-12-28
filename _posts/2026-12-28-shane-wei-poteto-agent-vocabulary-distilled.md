---
layout: post
title: "끝났다! poteto도 '증류'당할 운명을 피하지 못했다"
date: "2026-12-28 18:18:21 +0900"
created: "2026-12-28T18:18:21+09:00"
source: "https://x.com/szw666888/status/2137357470221943044"
source_title: "完了！！土豆姐（@poteto）也逃不过被“蒸馏”的命运"
author: jungseob
source_author: "shane wei (@szw666888)"
source_published: "2026-12-28"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "shane wei가 Lauren Tan(poteto)이 AI 에이전트에게 쓰는 말 43개와 소원 빌기식 프롬프트, pstack 플러그인의 핵심 원칙을 정리했다. 그는 극단적인 주문만 외워서는 기적이 나오지 않으며 타입, 테스트, 형식 증명 같은 결정론적 제약이 받쳐 줘야 한다고 강조한다."
tags:
  - knowledge
  - blog
  - AI
  - x
  - 에이전트
  - 프롬프트
  - 검증
---

## TL;DR

- shane wei는 Lauren Tan(poteto)이 AI 에이전트에게 쓰는 말 43개를 엔지니어링 용어와 게임 디자인 용어로 나눠 뜻을 달았다.
- Tan의 소원 빌기식 프롬프트는 100배 빠르게 만들라는 식의 극단적인 목표를 준다. 안목이 충분하면 원하는 결과만 말해도 된다.
- shane wei가 꼽는 진짜 핵심은 주문이 아니라 검증이다. 타입, 테스트, 형식 증명 같은 결정론적 제약이 있어야 소원이 결과로 이어진다.
- pstack의 원칙은 네 가지로 요약된다. 검증부터 갖추고, 이해를 맞추고, 반복되는 실수를 강제 규칙으로 굳히고, 모델이 습관을 익히면 플러그인을 없앤다.

## 말버릇까지 증류하다

shane wei는 Craftsail의 공동 창업자로 AI 에이전트를 주로 다룬다. 그는 "감자 누나"라고 부르는 Lauren Tan(@poteto)도 결국 증류를 피하지 못했다고 농담한다. 증류는 큰 모델의 지식을 작은 모델로 옮기는 기법인데 여기서는 한 사람의 노하우를 뽑아냈다는 뜻이다.

출발점은 그가 인용한 Vineer의 글이다. Vineer는 Tan이 에이전트에게 쓰는 영어 표현 43개를 설명 없이 모아 올렸다. shane wei는 여기에 뜻을 달고 Tan의 프롬프트 원문과 오픈소스 플러그인 pstack의 원칙을 더했다.

## 엔지니어링, 검증, 재촉의 말

첫 묶음은 에이전트에게 일을 시키고 증거를 요구하는 말이다. `empirically prove / boot and verify`는 Vineer의 목록에 없고 shane wei가 더한 것이다.

```text
shift left                    오류를 발견하면 검사를 곧바로 앞 단계로 옮긴다
empirical                     된다고 말만 하지 말고 실증한다
empirically prove /
  boot and verify             실제로 띄워 돌려 보고 검증한다
restate in your own words     목표와 문제를 에이전트가 자기 말로 다시 말하게 한다
implicit invariants           암묵적 불변식
implicit state machines       암묵적 상태 기계
lint rule                     린트 규칙
deterministic checks          결정론적 검사
formal verification           형식 검증
property based testing        속성 기반 테스트
fuzzing                       퍼징(무작위 입력으로 하는 테스트)
gardening                     코드베이스를 정기적으로 정리해 에이전트가 다루기
                              쉽고 토큰을 덜 쓰게 한다
swarm it                      여러 에이전트를 한꺼번에 투입한다
megacook                      맹렬하게 결과를 쏟아 낸다
effort max                    연산량을 최대로 올린다
make no mistakes              실수하지 않는다
maximum entropy               최대 엔트로피
```

불변식은 프로그램이 도는 동안 늘 참이어야 하는 조건이다. 속성 기반 테스트는 정해 둔 예시 몇 개 대신 많은 입력에서 어떤 성질이 늘 성립하는지 확인한다. 이 묶음에는 `shift left`처럼 일하는 방식을 정하는 말과 `megacook`처럼 기세를 올리는 말이 섞여 있다.

## 소원 빌기식 프로그래밍

shane wei는 Tan의 유명한 프롬프트를 소원 빌기식 프로그래밍이라고 부른다. Tan의 표현으로는 프롬프트가 조금 망상처럼 느껴져야 한다. 모델에게 극단적인 목표를 그대로 던지는 것이다.

```text
your prompts should feel a little delusional

make this 100x faster
delete half the codebase without breaking anything
turn every bug we've ever fixed into a property test
find all implicit invariants, formally prove them or find counterexamples
```

차례로 100배 빠르게 만들어라, 아무것도 망가뜨리지 말고 코드베이스의 절반을 지워라, 지금까지 고친 모든 버그를 속성 테스트로 바꿔라, 암묵적 불변식을 모두 찾아 형식적으로 증명하거나 반례를 찾아라는 뜻이다. 안목이 충분히 좋다면 원하는 결과만 말하고 방법은 모델에게 맡겨도 된다. 그가 든 예는 세 가지다.

```text
make it really fast
this shit keeps breaking
needs to support 1,000 concurrent players
```

아주 빠르게 만들어라, 이 망할 것이 자꾸 고장 난다, 동시 접속자 1,000명을 버텨야 한다는 말이다. 앞의 네 가지가 목표를 극단까지 밀어붙인다면 이 셋은 바라는 결과나 불만만 던진다. 어떻게 풀지는 모델이 찾아야 한다.

## 게임 디자인의 말

나머지 27개는 대형 게임의 디자인과 수치 설계에서 쓰는 전문 용어다. shane wei는 에이전트를 몰아붙여 세부의 질감을 끌어올릴 때 쓰는 말이라고 소개한다. 원문은 짧은 번역만 달았으므로 아래의 분류와 풀이는 이 노트에서 보탠 것이다.

```text
[조작과 타격감]
favor the shooter             판정이 애매하면 쏜 쪽에 유리하게 처리
bullet magnetism              총알이 표적 쪽으로 살짝 끌리는 보정
hit confirmation              맞혔다는 것을 알려 주는 반응
air strafing                  공중에서 방향을 틀며 속도를 얻는 움직임
momentum preservation         동작이 바뀌어도 관성을 유지
input buffering               조금 일찍 누른 입력을 기억했다가 실행
weight transfer               몸이나 차체의 무게 중심 이동
drift forgiveness             드리프트 실수를 너그럽게 처리
active ragdolls               물리 법칙에 따라 움직이며 자세를 잡는 캐릭터

[소리와 화면]
sound occlusion               벽 등에 가려진 소리를 다르게 처리
audio prioritization          중요한 소리를 먼저 들려줌
audio ducking                 중요한 소리가 날 때 다른 소리를 낮춤
silhouette readability        윤곽만 보고도 무엇인지 알아보는 정도
diegetic ui                   게임 세계 안에 녹아든 UI

[공간과 흐름]
the 40 second rule            40초 법칙
visual weenies                멀리서 시선을 끄는 길잡이 구조물
sightlines                    시선이 닿는 선을 설계해 이끌기
systemic interactions         시스템끼리 맞물려 생기는 상호작용
ai director                   상황에 맞춰 긴장과 흐름을 조절하는 AI
invisible tutorial            가르치는 티가 나지 않는 안내

[보상과 균형]
loot gradient                 전리품 가치의 단계적 변화
variable ratio rewards        몇 번 만에 나올지 모르는 보상
pity timer                    일정 횟수 안에 보상을 보장
economy sink                  게임 속 재화를 회수하는 장치
encumbrance                   소지품 무게에 따른 제약
rubber banding                뒤처진 쪽이 따라붙게 하는 보정
oneshot protection            한 방에 죽지 않게 하는 보호
```

## 소원을 받쳐 주는 것은 검증이다

shane wei는 많은 사람이 소원 같은 말만 보고 거꾸로 이해한다고 지적한다. AI에게 100배 빠르게 하라고 두어 번 외친다고 기적이 나오지는 않는다. Tan이 만든 일곱 층의 엔지니어링 목록에서 프롬프트와 글로 쓴 규칙은 맨 아래에 있다. 소원을 실제로 받쳐 주는 것은 실증 검증과 타입, 테스트, 형식 증명 같은 결정론적 제약이다.

Tan이 공개한 pstack은 이런 습관을 담은 플러그인이다. 중심 진입점은 `/poteto-mode`이고 `/reframe`, `/sharpen`, `/correct`, `/no-comments`, `/create-verification-skill` 같은 스킬을 곁들여 쓴다. shane wei는 써 본 뒤 핵심을 네 가지로 추렸다.

첫째, 검증 능력을 먼저 갖춘다. 에이전트에게 손과 눈을 달아 준 다음에 자율성을 넓힌다. 둘째, 일을 시작하기 전에 에이전트가 목표를 자기 말로 다시 말하게 해 이해를 맞춘다. 린트, 단위 테스트, 형식 검사로 쓸 수 있는 규칙은 되도록 `AGENTS.md`의 글로만 남겨 두지 않는다.

셋째, 평소에 `/correct`로 되풀이되는 실수를 저장소 차원의 강제 규칙으로 굳힌다. 여기에 samwise 같은 정원사 봇을 붙여 코드베이스를 정기적으로 정리한다. 넷째, pstack은 사라지는 플러그인이다. 모델이 이런 엔지니어링 습관을 스스로 익힐수록 플러그인은 작아지고 마지막에는 필요 없어지는 것이 목표다. 그는 이 글을 저장해 두었다가 에이전트를 다루다 막힐 때 꺼내 베껴 쓰라고 권한다.
