---
layout: post
title: "5 agent orchestration patterns backed by research"
date: "2026-12-23 12:10:41 +0900"
created: "2026-12-23T12:10:41+09:00"
source: "https://medium.com/google-cloud/5-agent-orchestration-patterns-backed-by-research-54be9f79171d"
source_title: "5 agent orchestration patterns backed by research"
author: jungseob
source_author: "YK Sugi (Google Cloud)"
source_published: "2026-11-20"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Google Cloud의 YK Sugi가 코딩 에이전트 팀을 감이 아니라 연구에 근거해 운영하는 패턴 다섯 가지를 정리한 글이다. 만드는 쪽과 검증하는 쪽을 나누기, 작업을 차선으로 나누기, Best of N, 모델 위원회, 검토자 팀을 각각 뒷받침하는 연구와 바로 쓸 프롬프트와 함께 소개하고 어떤 작업에 어느 패턴을 쓸지 순서도로 묶는다."
image:
  path: "https://miro.medium.com/v2/resize:fit:1200/1*I8hR0F-IX65Cf6VUJQaYFw.png"
  alt: "짙은 남색 바탕에 5 agent orchestration patterns, Backed by research, YK Sugi, Google Cloud라는 글자와 Task에서 Builder + verifier, Split into lanes, Best of N, Council of models, Team of reviewers로 갈라지는 도식이 놓인 표지"
tags:
  - knowledge
  - blog
  - AI
  - web
  - 에이전트
  - 코딩에이전트
---

## TL;DR

- YK Sugi는 많은 개발자가 에이전트 팀을 감으로 운영한다고 짚고 연구가 뒷받침하는 패턴 다섯 가지를 내놓는다. Antigravity와 Claude Code를 비롯한 어느 코딩 에이전트에서나 쓸 수 있고 패턴마다 프롬프트가 붙는다.
- 첫째는 만드는 에이전트와 검증하는 에이전트를 나누는 것이다. 모델은 자기 작업을 잘 판정하지 못하고 자기 출력을 남의 것보다 좋게 보기 때문에 검증은 새 스레드에서 한다.
- 둘째는 깔끔하게 나뉘는 작업에만 병렬을 쓰는 것이다. 겹치는 코드를 두 에이전트가 맡으면 성공률이 30%쯤 낮았고, 단계가 앞 단계에 달린 계획 벤치마크에서는 팀이 에이전트 하나보다 39%에서 70% 낮았다.
- 셋째와 넷째는 정답을 가릴 방법에 따라 갈린다. 자동 검사가 있으면 같은 과제를 여러 번 돌려 테스트가 고르게 하고, 없으면 여러 모델의 제안을 이름을 가린 채 심사해 합친다.
- 다섯째는 큰 변경에 붙이는 검토자 팀이다. 검토자마다 UX나 보안처럼 한 가지 일만 맡기며, 1995년의 사람 대상 연구에서 이런 팀은 같은 점검표를 쓴 팀보다 실수를 35%쯤 더 찾았다.

## 감으로 굴리는 에이전트 팀

Google Cloud의 YK Sugi는 질문으로 글을 연다. 많은 개발자가 에이전트 팀과 에이전트 오케스트레이션을 감으로 운영하는데 그것이 실제로 효과가 있느냐는 질문이다. 그는 연구가 뒷받침하는 패턴 다섯 가지를 소개한다. Antigravity나 Claude Code나 다른 어떤 코딩 에이전트에서도 쓸 수 있는 패턴이다. 새 애플리케이션을 만들든 오래된 코드베이스를 유지하든 연구를 하든 각 패턴이 언제 에이전트 하나를 이기는지 알려 주고 바로 쓸 수 있는 프롬프트를 붙인다. 글은 Google Cloud의 X 계정에 먼저 올라온 내용을 옮긴 것이다.

## 만드는 쪽과 검증하는 쪽을 나눈다

첫째 패턴은 에이전트 하나가 모든 것을 하게 두지 않고 만들기와 검증을 두 스레드로 나누는 것이다. 한 에이전트가 만든다. 둘째 에이전트가 새 스레드에서 결과가 요청한 일을 하는지 확인한다. 같은 스레드에서 자기 작업을 검토하는 모델은 자기가 앞서 낸 출력에 치우칠 위험이 있다.

Sugi는 모델이 자기 작업의 좋은 심판이 못 된다는 연구를 근거로 든다. 모델은 바깥의 피드백 없이는 자기 추론을 고치는 데 애를 먹고 남의 출력보다 자기 출력을 좋게 본다. 그는 이 패턴을 중요한 변경에 쓰라고 권한다. 작은 변경이거나 테스트가 피드백을 줄 때에는 자기 검토로도 괜찮다.

```text
Start one fresh subagent as a read-only verifier. Have it check whether this diff does what I asked for.
```

새 하위 에이전트 하나를 읽기 전용 검증자로 띄워 이 변경이 요청한 일을 하는지 확인하게 하라는 프롬프트다.

## 작업을 차선으로 나눈다

둘째 패턴은 작업이 깔끔하게 나뉠 때 부분마다 주인을 두는 것이다. 프런트엔드와 백엔드와 문서에 하위 에이전트를 하나씩 붙이고 같은 파일을 고치지 않게 하면서 병렬로 일하게 한다.

근거는 나눌 수 없는 작업에서 병렬이 해롭다는 연구들이다. 코딩 과제 652개를 다룬 2026년 연구에서 겹치는 코드를 맡은 두 에이전트는 한 에이전트가 두 과제를 모두 할 때보다 성공률이 30%쯤 낮았다. Google과 MIT의 연구에서는 결과가 과제의 모양에 따라 갈렸다. 독립된 부분으로 이루어진 금융 벤치마크에서 에이전트 팀은 에이전트 하나보다 최대 80.8% 높은 점수를 받았다. 단계마다 앞 단계에 의존하는 계획 벤치마크에서는 39%에서 70% 낮았다.

Sugi는 프런트엔드와 백엔드처럼 깔끔한 부분으로 나누기 어려운 작업에서는 스레드 하나가 더 잘하는 경우가 많다고 정리한다. 작은 버그 수정도 마찬가지다. 또 다른 연구에서 병렬 하위 에이전트는 그런 수정에 도움이 되지 않았다.

```text
Start three subagents in parallel: one for the frontend in web/, one for the backend in api/, and one for docs in docs/. Each one edits only files in its own folder. When all three finish, check that the parts work together.
```

하위 에이전트 셋을 병렬로 띄워 각각 `web/`의 프런트엔드, `api/`의 백엔드, `docs/`의 문서를 맡기는 프롬프트다. 각자 자기 폴더의 파일만 고치고 셋이 모두 끝나면 부분들이 함께 동작하는지 확인하게 한다.

## Best of N

셋째 패턴은 같은 과제를 병렬로 여러 번 돌리고 테스트 묶음이나 평가가 승자를 고르게 하는 것이다. DeepMind의 코딩 시스템 AlphaCode가 이렇게 동작했다. 후보 프로그램을 많이 만들어 내고 실행해서 걸러 냈고 이 방법으로 프로그래밍 대회에서 경쟁력 있는 성적을 냈다.

Sugi는 이 방식을 다룬 2024년 연구를 든다. 자동 검사가 있는 과제에서는 시도가 수천 번에 이르도록 통과율이 계속 올랐다. 실제 GitHub 이슈에서 한 모델은 한 번 시도했을 때 15.9%를 풀었고 250번 시도했을 때 56%를 풀었다. 자동 검사가 없으면 사정이 다르다. 다수결이나 채점 모델로 승자를 고르는 방식은 시도 100번쯤에서 더 나아지지 않았다.

```text
Run five subagents in parallel on Gemini 4 Hydrogen, each trying to optimize this in its own worktree. Score each attempt on the evals, pick the best one, and tell me the result.
```

Gemini 4 Hydrogen으로 하위 에이전트 다섯을 병렬로 돌려 각자 자기 워크트리에서 최적화를 시도하게 하는 프롬프트다. 시도마다 평가로 점수를 매겨 가장 좋은 것을 고르고 결과를 알려 달라고 한다.

## 모델 위원회

넷째 패턴은 여러 모델에게 독립된 제안을 받고 모델 이름을 가린 채 심사자들이 투표하게 한 다음, 가장 강한 아이디어들을 합치는 것이다. 아키텍처나 시각 디자인처럼 분명한 테스트나 자동 검사가 없을 때 쓴다.

근거로 드는 연구는 둘이다. 한 연구에서는 여러 모델의 답을 결합한 것이 프런티어 모델 하나보다 높은 점수를 받았다. 다른 연구에서는 서로 다른 모델로 꾸린 심사단이 큰 심사 모델 하나보다 사람의 판단과 잘 맞았다. Sugi는 자신의 사례도 든다. 그는 모델 위원회로 배 모양 로고를 디자인했고 두 차례를 거치며 밋밋한 첫 시안이 최종 아이콘이 됐다.

```text
Ask Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 each for one independent design. Have three fresh agents on Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 score the designs with model names hidden. Merge the best ideas into the winner.
```

Gemini 4 Carbon과 Gemini 4 Neon과 Claude Opus 5.5에게 각각 독립된 디자인을 하나씩 받는 프롬프트다. 같은 세 모델로 띄운 새 에이전트 셋이 모델 이름을 가린 채 디자인을 채점하고 가장 좋은 아이디어들을 우승작에 합치게 한다.

## 검토자 팀

다섯째 패턴은 읽기 전용 검토자 여럿을 병렬로 돌리고 각자에게 UX나 보안처럼 한 가지 일만 맡기는 것이다.

Sugi가 드는 첫 근거는 사람 검토자를 다룬 1995년의 고전적인 연구다. 구성원마다 다른 종류의 실수를 찾게 한 팀은 모두가 흔한 실수의 일반 점검표 하나를 쓴 팀보다 실수를 35%쯤 더 찾았다. 그는 AI 검토자에게서도 비슷한 양상이 나타난다고 말한다. LLM 심사자를 다룬 연구에서 역할이 서로 다른 팀은 심사자 하나보다 사람의 판단과 잘 맞았고 모두가 한 역할을 나눠 가졌을 때에는 더 나빴다.

```text
Start four read-only reviewers in parallel for UX, code simplicity, edge cases, and security. Fix what they report, then repeat with fresh reviewers until all four approve.
```

읽기 전용 검토자 넷을 병렬로 띄워 UX, 코드 단순성, 예외 상황, 보안을 하나씩 맡기는 프롬프트다. 검토자들이 보고한 것을 고친 뒤 새 검토자로 되풀이하고 넷이 모두 승인할 때까지 계속한다.

## 어느 패턴을 언제 쓰나

Sugi는 이 패턴들이 엄격한 규칙보다 조립 블록에 가깝다고 말한다. 맞는 방식대로 섞어 쓰면 된다. 그는 어느 것을 언제 쓸지 안내하는 순서도를 글 끝에 싣는다. 순서도는 작업의 성격에서 갈린다. 단순한 작업은 스레드 하나로 한다. 중간 크기의 작업에는 만드는 쪽과 검증하는 쪽을 나눈다. 독립된 부분으로 이루어진 작업은 차선으로 나눈다. 어려운 작업은 다시 둘로 갈린다. 결정적인 테스트가 있으면 Best of N을 쓰고 열린 문제이면 모델 위원회를 쓴다. 어느 길로 왔든 마지막에 변경이 큰지 묻고 크다면 검토자 팀을 붙인다.
