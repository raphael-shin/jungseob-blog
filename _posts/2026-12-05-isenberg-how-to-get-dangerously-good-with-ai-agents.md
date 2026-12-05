---
layout: post
title: "AI 에이전트를 위험할 만큼 잘 쓰는 법, 모델 둘레에 짓는 일곱 가지"
date: "2026-12-05 14:22:23 +0900"
created: "2026-12-05T14:22:23+09:00"
source: "https://x.com/gregisenberg/status/2128546860163879229"
source_title: "How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)"
author: jungseob
source_author: "Greg Isenberg"
source_published: "2026-12-03"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "앞서가는 사람들은 같은 모델을 쓰되 모델 둘레에 구성을 갖고 있다. 브리프, 메모리 폴더, 스킬, 평가, 취향 파일, 여러 에이전트 운영, 도구 연결과 일정까지 일곱 부분을 복사해 쓸 프롬프트와 파일과 함께 설명한다."
image:
  path: "https://pbs.twimg.com/media/HYodiixXkAAIgGf.jpg"
  alt: "How to get dangerously good with AI agents 대표 이미지"
tags:
  - knowledge
  - blog
  - AI
  - x
  - 에이전트
  - 프롬프트
  - 스킬
  - 평가
  - 맥락엔지니어링
  - 생산성
---

## TL;DR

- 진짜 우위를 얻는 사람들은 같은 모델을 쓰되 모델 둘레에 구성을 갖고 있다. 브리프를 주는 방식, 에이전트가 읽는 메모리, 되풀이하는 일의 지시문, 그것이 통하는지 시험하는 방법이다.
- 좋은 프롬프트는 대부분 좋은 브리프 쓰기다. 목표, 맥락, 완료의 모습, 피할 것, 검증 방법을 적고 시작 전에 질문을 다섯 개까지 하게 하면 생각의 구멍을 싸게 찾는다.
- 메모리는 에이전트가 무엇이든 하기 전에 읽는 평범한 텍스트 파일 폴더다. 스킬은 일 하나를 위한 한 쪽짜리 지시문이고 에이전트와 한 번 해 본 뒤 배운 것을 적게 해서 만든다.
- 평가가 가장 중요한 부분이다. 실제 사례 스무 개쯤과 합격 또는 불합격 질문으로 채점하고 한 번에 하나만 바꿔 점수가 오를 때만 남기며 이 순환을 에이전트에게 통째로 맡길 수 있다.
- 일곱 부분은 모두 같은 동작이다. 머릿속에만 있던 것을 에이전트가 읽을 수 있는 곳에 적는 것이고 그 파일은 도구보다 오래 간다. 하나만 한다면 오늘 메모리 폴더를 만든다.

## 우위는 모델 둘레의 구성에 있다

이것은 AI 에이전트를 쓰고 거기서 더 많은 것을 얻기 위한 안내서다. 회사를 시작하거나 채용되고 싶거나 연봉을 올리고 싶다면 아마 지금 배울 가장 중요한 기술이다. 이 글의 끝까지 남아 있으면 아마 99.9%의 사람보다 AI를 더 잘 쓸 수 있게 된다.

대부분의 사람은 AI를 매일 쓰면서도 그것이 할 수 있는 일의 일부만 얻는다. 채팅을 열고 질문을 치고 괜찮은 답을 얻고 넘어간다. 진짜 우위를 얻는 사람들은 같은 모델을 쓴다. 그들이 가진 것은 모델 둘레의 구성이다. 모델에게 브리프를 주는 방식, 모델이 읽을 수 있는 메모리, 되풀이하는 일을 위해 적어 둔 지시문, 그 가운데 어느 것이 통하는지 시험하는 방법이다.

내가 이상하게 느끼는 것은 이것이 얼마나 설명되지 않는가다. 메모리 시스템을 짓고 자기 스킬을 쓰고 평가를 돌려야 한다는 말은 듣는데 아무도 어떻게 하는지 보여 주지 않는다. 그래서 내가 0에서 시작한다면 원했을 안내서를 썼다. 일곱 부분이고 부분마다 복사해 쓸 수 있는 프롬프트와 파일이 딸려 있다.

모두가 가운데에 같은 모델을 두고 시작한다. 그 아래에 브리프, 메모리, 스킬, 평가, 취향 다섯 상자가 있다. 브리프는 원하는 것, 메모리는 아는 것, 스킬은 일하는 방식, 평가는 확인하는 방식, 취향은 좋은 것이 무엇인지다. 이 다섯이 안내서의 처음 다섯 부분이고 마지막 두 부분은 그것을 더 많이 돌리는 일을 다룬다.

## 먼저 에이전트가 살 곳을 고른다

에이전트 도구에는 두 종류가 있고 이 안내서는 어느 쪽에도 통한다. 첫째 종류는 자기 컴퓨터의 파일 폴더 안에서 돈다. Claude Code와 Codex가 이렇게 동작하고 Hermes Agent와 OpenClaw처럼 직접 호스팅하는 오픈소스 선택지도 그렇다. 모든 파일이 보이고 전부 git에 둘 수 있으며 같은 폴더에 서로 다른 모델을 붙일 수 있다. 이 안내서의 예는 대부분 이 종류를 위해 썼다.

둘째 종류는 클라우드에서 돌고 노트북을 닫아도 켜져 있다. 지금 가장 많이 이야기되는 것은 Grok Bot이고 내가 개인적으로 가장 좋아하는 것이기도 하다. 봇마다 역할을 주면 봇은 자기 메모리를 유지한다. 봇은 클라우드 컴퓨터에서 일하고 여러 봇을 그룹 채팅에 넣으면 서로 일을 넘긴다.

Grok Bot 쪽으로 가도 이 안내서의 부분들은 깔끔하게 대응한다. 내가 AGENTS.md에 넣는 규칙은 봇의 설명에 들어간다. 메모리 폴더는 봇의 메모리가 된다. 알아 둘 점은 봇마다 자기 메모리를 유지하고 스킬은 모든 봇이 공유한다는 것이다. 그래서 당신과 사업에 대한 사실은 필요한 봇마다 주거나 모두가 읽는 공유 파일에 둬야 한다. 일정은 루틴이라고 부른다. 여섯째 부분의 병렬 구성은 그룹 채팅이 된다. 일을 나눠 주는 봇 하나와 확인만 하는 봇 하나를 둔다.

나라면 이 결정에 오래 쓰지 않겠다. 매일 열게 될 것을 고르겠다. 기술에 익숙하지 않다면 클라우드 봇이 시작하기 더 쉽다. 어느 쪽을 고르든 메모리와 스킬과 평가는 평범한 파일로 사본을 두겠다. 더 나은 것이 나오면 옮길 수 있기 때문이다.

## 1. 신입 사원에게 하듯 브리프를 준다

좋은 프롬프트 작성은 대부분 좋은 브리프 쓰기다. 한 줄을 치고 평범한 답을 받으면 사람들은 대개 모델을 탓한다. 하지만 모델이 가진 것은 그 한 줄뿐이었다. 똑똑한 사람에게 출근 첫날 프로젝트를 넘긴다고 생각해 보라. 무엇을 원하고 왜 중요한지, 끝난 모습이 무엇인지, 무엇을 멀리해야 하는지 말해 줄 것이다. 에이전트에게도 같은 것이 필요하다. 매번 같은 방식으로 적어 두면 도움이 된다.

```text
Goal: [what I want, and why it matters]
Context: [who this is for, what already exists, files to read first]
Done looks like: [the exact output, the format, the length]
Avoid: [mistakes I've seen before, things I don't want]
Check your work: [how to test it before you show me]

Before you start, ask me up to five questions about anything unclear.
```

이 브리프의 마지막 줄이 나머지 전부보다 많은 일을 한다. 에이전트가 시작하기 전에 질문하면 고치는 비용이 아직 쌀 때 당신 생각의 구멍을 찾는다. 실제 작업에 채운 틀은 이런 모습이다.

```text
Goal: Write the November investor update. Two investors are deciding on the bridge round this month, so it needs to be clear and accurate.
Context: Read brain/projects/fundraise.md and the last three updates in updates/. The numbers are in metrics/november.csv.
Done looks like: One email under 300 words. Numbers first, then two wins, one problem and one ask.
Avoid: Adjectives about growth. Any number that isn't in the CSV. The "exciting month" opening I rejected last time.
Check your work: Every number matches the CSV. Then read it once as a skeptical investor and tell me what they'd push back on.

Before you start, ask me up to five questions about anything unclear.
```

큰 일이라면 계획도 요청하고 일이 시작되기 전에 승인하겠다. 문체가 중요하면 좋아하는 예 하나와 견딜 수 없는 예 하나를 보여 준다. 예는 형용사보다 빨리 가르친다. 브리프가 충분히 분명한지 확신이 없으면 다른 맥락이 전혀 없는 똑똑한 인턴에게 건넨다고 상상해 보라. 인턴이 그 종이만으로 일을 할 수 있으면 에이전트도 할 수 있다.

틀이 자연스러워지면 더할 것이 몇 가지 있다. 나라면 브리프를 타자로 치지 않고 말로 하겠다. 대부분의 사람은 칠 때는 한 줄을 쓰고 말할 때는 2분을 이야기한다. 그 2분에 에이전트에게 없던 맥락이 들어 있다. 브리프는 지저분하게 나와도 된다. 말한 것을 틀에 맞게 정리해서 다시 보여 달라고 에이전트에게 요청하면 된다.

피할 것 아래에 넣을 가장 쓸모 있는 것은 이미 해 봤지만 통하지 않은 것이다. 지난주에 거절한 같은 아이디어를 에이전트가 다시 내미는 일을 막는다. 에이전트는 기본적으로 당신에게 동의한다. 그러니 일부러 반대를 요청하겠다. 계획을 보여 준 뒤에 이 프로젝트가 자기 것이라면 무엇을 다르게 하겠는지, 내가 무엇을 놓치고 있는지 묻는다. 그 답이 계획보다 나을 때가 많다.

결과가 빗나가면 출력을 손으로 고치고 넘어가고 싶어진다. 나라면 돌아가서 브리프를 고치고 다시 돌리겠다. 몇 분이 더 걸리지만 나아진 브리프는 다음에 필요할 때도 남아 있다. 브리프는 모두 폴더에 저장하겠다. 계속 다시 쓰는 브리프가 어떤 스킬을 써야 하는지 알려 준다.

## 2. 메모리를 준다

메모리가 없으면 세션마다 0에서 시작하고 하루의 놀랄 만큼 큰 부분을 자기를 다시 설명하는 데 쓴다. 메모리 시스템은 복잡하게 들리지만 에이전트가 무엇이든 하기 전에 읽는 평범한 텍스트 파일의 폴더다. 파일 몇 개로 시작할 수 있다.

```text
brain/
  AGENTS.md: the rules (read these files first, never overwrite, always add the date)
  me.md: who I am, how I make decisions, what I care about
  voice.md: how I write, with examples I love and examples I hate
  facts.md: true things about me and the company that agents may say
  decisions.md: what I decided, when, and why
  people/: one page per person I work with
  projects/: one page per project (the goal, the status, what we've tried)
```

가장 중요한 파일은 AGENTS.md다. 나머지 전부를 어떻게 쓸지 에이전트에게 알려 주기 때문이다. 대부분의 에이전트 도구는 세션을 시작할 때마다 이런 파일을 찾는다. Claude Code는 CLAUDE.md라고 부르고 다른 많은 도구는 AGENTS.md를 쓴다. 자기 도구가 어떤 이름을 기대하는지 확인하라.

```text
Before any task, read me.md, voice.md and facts.md.
If the task names a person or a project, read their page too.
Never delete anything in this folder. Add new facts with today's date.
If two files disagree, tell me and ask which one is right.
If you're unsure whether something is true, ask me instead of guessing.
```

폴더는 git에 두어 모든 변경에 이력이 남게 하겠다. 노트로 읽고 싶으면 Obsidian으로 열 수 있다. 폴더를 채우는 가장 빠른 길은 말하는 것이다. 20분 동안 자신과 사업에 대한 질문에 소리 내어 답하고 에이전트가 말한 것을 알맞은 파일로 정리하게 한다. 어디서 시작할지 모르겠으면 에이전트가 대화를 이끌게 한다.

```text
Interview me so you can fill in me.md, voice.md and facts.md.
Ask one question at a time and wait for my answer.
Start with what the business does and who it's for, then how I make decisions, then what I never want said about us.
Stop after 25 questions and write the files.
```

당신을 이미 묘사하는 자료도 여러 해 치가 쌓여 있다. 나라면 에이전트에게 보낸 이메일을 가리키고 실제 문장을 예로 인용해서 voice.md를 쓰게 하겠다. 통화 녹취록, 옛 제안서, 지난 게시물도 같은 방식으로 쓸 수 있다. 그 뒤에는 폴더가 계속 자라야 하고 그렇지 않으면 낡는다. 그래서 작업마다 같은 요청으로 끝내겠다.

```text
Before you finish, update the brain. What did you learn about me, this project or this person that you'd want to know next time? Add it to the right file with today's date. If something in there is now wrong, fix it and say what changed.
```

같은 말을 되풀이하지 않게 되면 통하고 있는 것이다. 에이전트에게 같은 것을 두 번 말해야 한다면 폴더에 무언가 빠져 있다는 신호다.

두 가지 습관이 폴더를 오래 건강하게 지킨다. 첫째는 파일마다 한 쪽쯤으로 유지하는 것이다. 에이전트는 작업마다 이 파일들을 읽는다. 파일이 길어질수록 그 안의 무언가를 놓칠 가능성이 커진다. 한 쪽을 넘으면 둘로 나누겠다. 둘째는 매주 하는 청소다. 사실은 낡고 파일들은 서로 어긋나기 시작하기 때문이다.

```text
Read every file in brain/. List anything that looks out of date, anything two files disagree about, and anything that's written down twice.
Ask me about each one before you change it.
```

하루 중에 떠오르는 생각을 위한 inbox.md 파일도 더하겠다. 무언가 떠오를 때마다 거기에 말로 넣고 하루가 끝나면 에이전트가 새 줄을 알맞은 파일로 정리한다.

메모리는 한 세션 안에서도 중요하다. 세션이 길어질수록 옛 지시와 막다른 길과 도구 출력이 쌓이고 답이 나빠진다. 사람들은 이것을 컨텍스트 부패라고 부른다. 해법은 자연스럽게 느껴지는 것보다 훨씬 자주 새 세션을 시작하는 것이다. 새 세션이 지난 세션이 멈춘 곳에서 이어 갈 수 있어야만 이 방법이 통한다.

```text
We're going to continue this in a new session. Write handoff.md with:
- what we decided, and why
- what's finished and what's left
- the files that matter
- what we tried that didn't work
Keep it under one page.
```

나라면 작업 하나에 세션 하나를 쓰겠다. 에이전트가 같은 말을 되풀이하거나 앞서 말한 것을 잊기 시작하면 새 세션을 연다. 작업 중간의 조사는 에이전트에게 하위 에이전트를 보내 읽게 하고 짧은 보고서를 들고 오게 하겠다. 하위 에이전트가 읽은 것은 모두 주 세션 밖에 남고 요약만 돌아온다.

## 3. 자기 스킬을 쓴다

스킬은 일 하나를 위한 한 쪽짜리 지시문이고 평범한 영어로 쓴다. 동료에게 작업을 설명할 수 있으면 스킬을 쓸 수 있다. 다만 나라면 빈 종이에서 시작하지 않겠다. 에이전트와 그 일을 한 번 하고 결과가 맞을 때까지 고쳐 주고 그런 다음 배운 것을 적어 달라고 하는 편이 훨씬 쉽다.

```text
Turn what we just did into a skill. Include:
- when to use it
- the steps, in order
- the checks to run before calling it finished
- every mistake I corrected you on today
Keep it to one page and save it as skills/[name]/SKILL.md.
```

주간 팀 업데이트를 예로 들면 대략 이런 것이 돌아온다.

```text
---
name: weekly-update
description: Write the weekly team update. Use when I ask for "the weekly update" or "Friday's update".
---
1. Read projects/ for anything that changed this week.
2. Pull the numbers from metrics/this-week.csv. Never estimate a number, because people forward this email.
3. Write it in this order: numbers, wins, problems, what I need.
4. Keep it under 250 words and follow voice.md.

Before you finish:
- Every number matches the CSV.
- No sentence starts with "Excited to share".

Mistakes to avoid:
- Nov 14: listed a deal as closed when it was only verbal. Count signed deals only.
- Nov 21: used last week's CSV. Check the date on the file first.
```

맨 위의 설명이 가장 공들일 곳이다. 에이전트는 그 줄만 보고 스킬을 쓸지 정한다. 그러니 그 일을 요청할 때 소리 내어 하는 말로 쓰겠다. 첫 판은 틀리는 곳이 있을 것이고 괜찮다. 틀릴 때마다 고쳐 주면 그 교정이 파일의 새 줄이 된다. 대여섯 번 돌린 뒤에는 당신이 하는 방식대로 일을 한다.

좋은 첫 스킬은 가장 싫어하는 주간 작업이다. 차이를 바로 느끼기 때문이다. 거기서부터 매일 하는 작업과 당신만 할 줄 아는 작업을 더하겠다. 스킬 하나는 일 하나로 유지하는 것이 좋다. 주간 업데이트도 쓰고 청구서도 보내는 스킬은 둘 다 못하기 쉽다. 스킬마다 끝난 모습이 무엇인지 적어 두면 에이전트가 언제 멈출지 안다.

스킬은 폴더일 수도 있고 추가 파일이 스킬을 좋게 만들 때가 많다. 마음에 든 출력 예 세 개는 규칙 한 문단보다 에이전트에게 더 많이 가르친다. 틀이나 짧은 스크립트도 거기에 둘 수 있다. 단계에 이유도 적겠다. 숫자를 절대 추정하지 말라는 것은 에이전트가 따를 수 있는 규칙이다. 사람들이 이 이메일을 전달하기 때문에 숫자를 절대 추정하지 말라고 쓰면 에이전트는 당신이 생각하지 못한 상황에서도 좋은 판단을 내린다.

스킬이 완성됐는지 알아보려면 앞선 대화가 전혀 없는 새 세션을 열고 그 일을 요청한다. 스킬만 가지고 결과가 맞게 돌아오면 준비된 것이다. 채팅에서 맥락을 더하고 있다면 그 맥락은 파일에 들어가야 한다. 다른 사람이 공개한 스킬을 읽어 보는 것도 가치가 있다. 그들의 일은 당신 일과 다르니 내용을 베끼지는 않겠다. 하지만 스킬을 어떻게 짜는지에서 많이 배울 수 있다.

## 4. 평가로 시험한다

이것이 가장 중요한 부분이다. 그리고 말이 기술적으로 들려서 사람들이 건너뛰는 부분이기도 하다. 평가는 에이전트를 위한 시험이다. 훌륭한 답이 어떤 모습인지 이미 아는 일을 주고 돌아온 것을 채점한다. 그런 다음 구성에서 하나를 바꾸고 시험을 다시 돌린다. 점수가 올랐을 때만 그 변경을 남긴다.

우리 대부분은 이것을 건너뛰고 느낌으로 에이전트를 판단한다. 프롬프트를 돌리고 답이 괜찮아 보이면 넘어간다. 무언가를 바꾸고 나서 더 좋아졌는지 나빠졌는지 알 수 없게 되기 전까지는 그 방식이 통한다. 첫 평가는 오후 한나절이면 지을 수 있고 나라면 스킬 하나를 중심으로 짓겠다.

시험을 하나라도 쓰기 전에 에이전트가 해 온 일을 읽는다. 그 일을 돌린 최근 서른 번을 열고 중간에 밟은 단계까지 세션 전체를 본다. 하나마다 합격이나 불합격을 적고 무엇이 잘못됐는지 한 줄을 쓴다. 가장 덜 화려한 단계다. 평가를 가장 잘하는 사람들은 이것이 가장 중요한 단계라고 말한다. 서른 세션을 보면 같은 실패 네댓 가지가 되풀이되는 것이 보인다. 그 실패가 시험이 무엇을 잡아야 하는지 알려 준다.

먼저 이미 한 일에서 실제 사례를 스무 개쯤 모은다. 답한 이메일, 고친 버그, 반응이 좋았던 게시물 같은 것이다. 사례마다 입력과 훌륭한 결과가 어떤 모습이었는지 저장한다. 사례 하나는 작은 폴더가 될 수 있다.

```text
evals/weekly-update/cases/2026-10-17/
  input.md: what I asked for, plus the files it needed
  great.md: the version I ended up sending
  notes.md: why this one was good
```

사례의 적어도 3분의 1은 어려운 것으로 채우겠다. 에이전트가 과거에 틀린 것 몇 개도 넣는다. 사례가 모두 쉬우면 전부 통과하고 아무것도 배우지 못한다. 다음으로 결과를 채점할 방법이 필요하다. 어떤 검사는 스크립트로 충분할 만큼 단순하다. 길이, 필수 사실, 코드가 테스트를 통과하는지 같은 것이다. 나머지에는 둘째 모델을 심판으로 쓸 수 있다.

```text
You are grading [type of work].
Here is the input, the output, and an example of a great answer.

Answer each question with PASS or FAIL and one sentence of reasoning:
1. Is every fact and number correct?
2. Does it follow voice.md?
3. Does it avoid [the failure I see most often]?
4. Would I send this without editing it?

Be strict. If you're unsure, it's a FAIL.
```

나라면 합격과 불합격을 쓰고 1에서 5까지의 척도는 쓰지 않겠다. 5점 가운데 3점은 무엇을 고쳐야 하는지 알려 주지 않는다. 두 심판이 3점의 뜻에 합의하는 일도 드물다. 예 아니요 질문은 세 개에서 여섯 개 사이가 잘 통한다. 질문 하나하나는 세션을 읽을 때 본 실패에서 나와야 한다. 한 번 실행의 점수는 통과한 검사의 비율이다.

심판에는 일을 한 모델과 다른 모델을 쓰겠다. 모델은 자기 출력에 너그러운 경향이 있기 때문이다. 심판을 믿기 전에 자신과 견줘 본다. 결과 열 개를 손으로 채점하고 심판의 점수와 비교한다. 둘이 어긋나는 곳에서는 대체로 일치할 때까지 채점 기준을 다시 쓴다.

글과 디자인에 잘 통하는 둘째 채점 방식도 있다. 어느 쪽이 어느 쪽인지 말하지 않고 옛 출력과 새 출력을 심판에게 건네 어느 것이 더 나은지와 이유를 묻는다. 둘 가운데 고르는 일은 하나를 채점하는 일보다 모델에게도 사람에게도 쉽다. 사례와 채점기가 갖춰지면 프롬프트 하나로 전체를 돌릴 수 있다.

```text
Run the [name] skill on every case in evals/[name]/cases.
Grade each result with evals/[name]/grader.md, using a different model.
Write a table of scores to evals/[name]/results/[today].md.
List the three worst cases and explain why each one failed.
Then suggest one change to the skill that would fix the most failures.
```

거기서부터 순서는 단순하다. 스킬에서 하나를 바꾸고 다시 돌리고 점수가 오르면 변경을 남긴다. 실제 일에서 에이전트가 틀리면 그 예를 사례에 더해 다음에는 잡히게 한다. 매끄럽게 돌기 시작하면 매일 밤 돌도록 일정을 잡을 수 있다.

몇 가지 세부가 숫자를 더 믿을 만하게 만든다. 에이전트는 같은 답을 두 번 주지 않는다. 그래서 사례마다 세 번 돌리고 퍼진 정도를 보겠다. 한 번은 통과하고 다음에는 실패하는 스킬에는 평균이 감출 문제가 있다. 점수 옆에는 비용과 시간도 적겠다. 점수를 조금 올리고 청구액을 두 배로 만드는 변경은 남길 가치가 없을 수 있다. 그리고 조정하는 동안 절대 보지 않는 사례 다섯 개를 따로 떼어 두겠다. 몇 주마다 그것을 돌려 스킬이 그 일을 더 잘하게 됐는지 확인한다. 스무 개의 예에만 능숙해진 것이 아닌지 보는 것이다.

같은 시험은 무엇을 지울지도 잘 알려 준다. 구성에는 시간이 지나며 여분의 단계가 쌓인다. 둘째 검토 단계나 누군가 몇 달 전에 더한 긴 규칙 파일 같은 것이다. 어떤 단계를 켜고 평가를 돌린 뒤 끄고 다시 돌리면 그 단계가 제 몫을 하는지 금방 안다. 새 모델이 나오면 시험을 다시 돌려 당신 일에 더 나은지 직접 볼 수 있다.

시험을 믿게 되면 순환 전체를 에이전트에게 넘길 수 있다. 일의 느낌을 바꾸는 단계다. 당신이 자리에 없어도 스킬이 계속 나아지기 때문이다. 이 패턴은 Andrej Karpathy가 에이전트에게 모델의 훈련 코드를 개선하게 하는 데 쓴 뒤로 인기를 얻었고 스킬 파일에도 똑같이 잘 통한다.

구성은 일부러 좁게 잡는다. 에이전트는 파일 하나만 고칠 수 있고 그것은 스킬이다. 개선할 숫자는 하나이고 그것은 합격률이다. 한 번에 하나만 바꾸고 평가를 돌린다. 숫자가 오르면 변경을 남기고 오르지 않으면 되돌린다. 에이전트는 평가를 돌려 합격률을 기록하고 실패를 읽어 가장 흔한 것을 고르고 스킬 파일에서만 하나를 바꾸고 다시 돌리는 순환을 최대 스무 번 돈다. 당신 없이 이 순환을 돌고 바꿀 수 있는 것은 스킬뿐이다.

```text
Your job is to improve skills/weekly-update/SKILL.md.
That is the only file you may edit. Never touch the cases or the grader.

Repeat this up to 20 times:
1. Run the eval and record the pass rate.
2. Read the failures and pick the most common one.
3. Make one small change to the skill that should fix it.
4. Run the eval again. If the pass rate went up, commit the change. If it didn't, undo it.
5. Add a line to evals/weekly-update/log.md saying what you tried and what happened.

Stop early if the pass rate reaches 95 percent. Then run the five held-back cases once and report the result.
```

나라면 퇴근하기 전에 시작해 두고 다음 날 아침에 기록을 읽겠다. 이 프롬프트의 두 규칙이 순환을 정직하게 지킨다. 에이전트가 사례나 채점기를 고칠 수 있으면 스킬을 더 좋게 만들어야 할 때 시험을 더 쉽게 만들 수 있다. 그래서 그것들은 잠가 둔다. 그리고 끝에 돌리는 따로 떼어 둔 사례가 스킬이 정말 나아졌는지 예만 익혔는지 알려 준다.

## 5. 취향과 주도성을 기른다

모두가 같은 모델을 쓸 수 있으면 많은 출력이 비슷해 보이기 시작한다. 여전히 사람을 가르는 것은 훌륭한 일과 평범한 일을 구별할 수 있는지와 어떤 문제를 쫓기로 정하는지다. 취향은 적을 수 있어서 기르기 더 쉬운 쪽이다.

```text
taste.md
  Work I love: five examples, with one line each on why
  Work I hate: five examples, with one line each on why
  Always: [things I want in everything]
  Never: [things I cut every time]
  The bar: I'd put my name on this and send it to someone I respect
```

이 파일은 거절을 거치며 좋아진다. 무언가를 거절할 때마다 이유를 한 문장으로 써서 파일에 더한다. 한 달 뒤에는 당신의 진짜 의견 수십 개가 담기고 에이전트는 시작하기 전에 그것을 전부 읽는다. 취향을 처음부터 묘사하기는 어렵다. 그러니 비교가 그 일을 하게 하겠다. 에이전트에게 같은 것의 다섯 가지 판을 요청하고 보낼 것을 하나 고르고 나머지가 왜 졌는지 한 문장으로 말한다. 그 문장들이 파일에 들어간다.

다른 사람이 만든 것 가운데 내가 만들었으면 좋았을 것을 모으는 폴더도 두겠다. 스크린숏 하나와 무엇이 좋은지 한 줄이면 충분하다. 에이전트는 시작하기 전에 폴더 전체를 읽을 수 있다. 파일에 이력이 쌓이면 에이전트에게 무엇이 보이는지 물을 수 있다.

```text
Read taste.md and the last 20 things I approved or rejected.
Tell me what my rules seem to be, including any I haven't written down.
Show me the evidence for each one.
```

대개 자기도 몰랐던 규칙을 한두 개 찾게 된다. 그 파일을 검토자 에이전트에게도 건네겠다. 기준을 쥔 사람이 당신 혼자가 아니게 하기 위해서다.

```text
You are my editor. Read taste.md first.
Review this work against it and give me a verdict: ship, fix, or start over.
For each thing that misses the bar, quote the line and name the rule it breaks.
Do not rewrite anything. Just tell me what's wrong.
```

주도성은 파일에 담기 더 어렵지만 연습할 수 있다. 내가 시작할 습관은 일하면서 짜증 나는 모든 것의 목록을 계속 적는 것이다. 무언가 느리거나 손이 가거나 고장 나 있으면 한 줄을 더한다. 그리고 일주일에 한 번 시간을 가장 많이 잡아먹은 것을 골라 그날 오후에 에이전트가 해결책을 짓게 한다. 그 목록은 들리는 것보다 중요하다. 많은 사람이 훌륭한 도구를 갖고도 그것을 겨눌 대상이 바닥난다. 진짜 짜증 마흔 개를 적어 둔 사람에게는 그 문제가 없다.

다른 습관은 첫 번째 거절을 받아들이지 않는 것이다. 에이전트가 무언가 할 수 없다고 말하면 그 답을 받아들이기 전에 거기에 이르는 다른 길 세 가지를 요청한다. 도움이 되는 것이 하나 더 있다. 에이전트가 묻지 않고 해도 되는 일을 미리 정해 두는 것이다. AGENTS.md에 짧은 목록을 두겠다. 쉽게 되돌릴 수 있는 것처럼 혼자 내려도 되는 결정과, 돈을 쓰거나 고객에게 보내지는 것처럼 늘 당신에게 오는 결정이다. 목록이 없는 에이전트는 모든 것을 묻는 경향이 있고 그것이 모델보다 당신을 더 느리게 만든다.

## 6. 에이전트를 여럿 돌린다

이쯤이면 당신의 구성은 사업을 알고 당신이 하는 방식대로 일하고 나아지고 있을 때 그것을 보여 줄 수 있다. 자연스러운 다음 단계는 에이전트를 한 번에 여럿 돌리는 것이다.

처음 시도라면 서로 의존하지 않는 작업 세 개에 브리프 세 개를 쓰겠다. 에이전트마다 자기 작업 공간을 받는다. 코드라면 별도의 git 워크트리이고 다른 것이라면 별도의 폴더다. 다른 연구소의 모델로 도는 검토자가 결과마다 취향 파일과 평가에 비춰 확인하고 그 뒤에 당신이 본다. 당신 몫은 요약을 읽고 무엇을 승인하고 돌려보내고 취소할지 정하는 것이다. 관리자 에이전트가 일을 나눠 주고 에이전트 셋이 각자의 워크트리에서 일하고 다른 모델이 확인하고 당신에게 닿는 것은 요약 하나뿐이다.

워크트리를 써 본 적이 없다면 하나하나가 자기 브랜치에 있는 프로젝트의 별도 사본이다. 그래서 에이전트 셋이 서로의 파일을 건드리지 않고 동시에 고칠 수 있다.

```text
git worktree add ../myapp-pricing-page -b pricing-page
git worktree add ../myapp-onboarding -b onboarding
git worktree add ../myapp-bug-412 -b bug-412
```

병렬로 가장 잘 되는 작업은 결승선이 분명하고 뒤에 평가가 있는 것이다. 흐릿하고 판단이 많이 드는 작업은 당신이 앉아 있는 세션에 남기겠다. 에이전트 하나에게 다른 에이전트를 관리하는 일을 줄 수 있다.

```text
Read brain/AGENTS.md and the three briefs in briefs/today/.
Start one agent per brief, each in its own worktree.
When an agent finishes, run the matching eval and the taste review.
Send me one summary: what shipped, what failed, and what needs my decision.
Do not ask me anything until all three are finished or stuck.
```

에이전트 두세 개로 시작하겠다. 돌기 시작하면 모자라는 것은 그들이 만든 것을 검토할 당신의 시간이다. 자기 한계는 하나씩 더해 봐야만 찾는다. 묶어서 검토하면 크게 도움이 된다. 에이전트가 끝날 때마다 확인하면 생각할 틈이 없다. 그러니 에이전트마다 진행 상황을 기록 파일에 쓰게 하고 하루에 두 번 전부를 보겠다.

이미 써 둔 브리프를 모아 둔 백로그 폴더도 도움이 된다. 에이전트는 들쭉날쭉한 시간에 끝난다. 백로그가 있으면 관리자가 당신을 기다리지 않고 다음 일을 나눠 줄 수 있다. 채우기 좋은 때는 하루의 끝이다. 일이 아직 머릿속에 있을 때 말로 채운다. 모든 작업에 가장 좋은 모델이 필요하지도 않다. 가장 강한 모델은 계획과 검토에 쓰고 그 사이의 대부분의 일에는 더 빠르고 싼 모델을 쓰겠다.

머지않아 점심 전에 사용 한도에 닿고 더 낼지 고민하게 된다. 내가 물을 질문은 에이전트가 한도를 기다리는지 당신을 기다리는지다. 당신을 기다리고 있다면 구독을 하나 더해도 아무것도 바뀌지 않고 더 나은 브리프가 바꾼다. 정말로 한도를 기다리고 있다면 먼저 둘째 연구소의 요금제를 더하겠다. 검토자가 만드는 쪽과 다른 모델이 되게 하기 위해서다. 그다음에 일을 가장 많이 하는 쪽의 좌석을 늘리겠다. 최상위 요금제는 하나에 한 달 몇백 달러다. 열두 개를 쌓으면 실제로 큰 청구서가 된다. 그만큼 분명하게 적힌 일이 나눠 줄 준비가 되어 있을 때만 수지가 맞는다.

무엇에 돈을 내게 되든 메모리와 스킬과 평가는 자기 폴더의 평범한 파일로 두겠다. 가장 좋은 모델은 계속 바뀐다. 평범한 파일이면 그때 가장 좋은 모델을 당신이 지은 모든 것에 겨눌 수 있다.

## 7. 도구를 연결하고 일정에 올린다

여기까지는 에이전트가 당신이 시킬 때만 일하고 폴더 안에 있는 것만 안다. 마지막 단계는 에이전트가 당신의 일이 있는 곳에 닿고 스스로 시작하게 하는 것이다.

도구는 한 번에 하나씩 연결하겠다. 이메일과 캘린더의 읽기 전용 접근에서 시작한다. 대부분의 에이전트 도구에는 이를 위한 플러그인이나 커넥터 목록이 있다. 그 가운데 다수는 MCP라는 표준을 쓰므로 무언가를 직접 지을 일은 드물다. 연결할 때마다 에이전트에게 작은 시험 작업을 주고 결과를 확인한 뒤에 다음 것을 더한다. 그런 다음 당신 없이 일어나야 할 일 하나를 고른다. 아침 브리핑이 좋은 첫 일이다.

```text
Every weekday at 7:30, read my inbox and my calendar.
Send me a briefing with:
- the three emails that need a reply from me, with a draft for each
- today's meetings, with one line of prep for each
- anything from yesterday that's still open
Draft only. Do not send anything.
```

통하는 패턴은 작업을 손으로 한 번 하고 스킬로 저장하고 그 스킬을 일정에 올리는 것이다. Grok Bot은 이것을 루틴이라고 부른다. Grok Bot은 당신이 브라우저에서 작업을 한 번 하는 것을 지켜보고 본 것에서 스킬 초안을 쓸 수도 있다. 지시문 쓰기가 맞지 않는 사람에게 좋은 지름길이다.

내가 둘째로 만들 루틴은 밤마다의 검토다. 구성 전체가 시간이 지나며 나아지게 만드는 것이 이 루틴이다. 하루가 끝날 때 에이전트가 그날의 세션을 읽고 당신이 고쳐 준 것, 두 번 요청한 것, 손으로 했지만 스킬이 될 수 있는 일을 찾는다. 그런 다음 메모리와 스킬의 변경을 제안한다.

```text
Every night at 11, read today's sessions.
List every correction I made, anything I had to ask for twice, and any job I did more than once.
For each one, propose an exact change to a memory file or a skill.
Put the proposals in brain/proposed/[date].md. Do not change the real files. I'll approve them in the morning.
```

어떤 사람들은 이것을 꿈꾸기라고 부른다. 제안을 읽는 데는 아침에 몇 분이 든다. 그리고 모든 것을 직접 갱신해야 한다고 기억할 필요가 없어진다. 순환은 하루에 한 번 돈다. 낮에 에이전트와 일하면 세션이 모두 저장되고 밤의 검토가 교정과 되풀이된 요청을 찾고 메모리와 스킬의 변경을 제안하고 아침에 당신이 승인한다. 당신 몫은 제안을 승인하거나 거절하는 몇 분이다.

에이전트가 스스로 행동할 수 있게 되면 두 규칙이 더 중요해진다. 비밀번호와 카드 번호는 도구의 금고나 비밀번호 관리자에 넣고 절대 채팅에 넣지 않는다. 그리고 보내기, 결제, 삭제처럼 되돌릴 수 없는 것은 에이전트의 지시문에 먼저 물어보라는 규칙을 둔다. 새 루틴은 모두 처음 두어 주 동안 초안 모드로 두겠다. 에이전트가 일을 준비하고 보내기는 당신이 누른다. 에이전트의 초안에 열 번 연속으로 동의하고 나면 그 루틴은 당신 없이 돌게 둘 수 있다.

## 지름길: 에이전트가 이것을 설치하게 한다

위의 모든 것을 손으로 지을 수 있고 그렇게 하면 더 잘 이해한다. 하지만 시작하는 가장 빠른 길은 에이전트가 당신과 함께 설치하게 하는 것이다. 고른 도구에 이것을 붙여 넣는다.

```text
I want to set up a working system for my agents. Do it with me one step at a time, and wait for my answer before you move on.

1. Create a folder called brain/ with AGENTS.md, me.md, voice.md, facts.md, decisions.md, taste.md and inbox.md, plus the folders people/, projects/, skills/, evals/ and briefs/.
2. Write AGENTS.md with these rules: read me.md, voice.md and facts.md before any task. Never delete anything. Date every new fact. Ask me before doing anything that can't be undone.
3. Interview me to fill in me.md, voice.md and facts.md. Ask one question at a time, 25 at most.
4. Ask me which weekly task I like least. Do it with me once, then save it as a skill in skills/.
5. Ask me for ten past examples of that task. Build an eval for it in evals/, with a folder per case and a grader made of pass or fail questions.
6. Run the eval once and show me the pass rate.
7. Ask me for five things I love and five I can't stand, and write taste.md from my answers.
8. If this tool can schedule work, set up a morning briefing that only drafts, and a nightly review that writes its proposals to brain/proposed/.

After each step, tell me what you made and where it is. If you can't do a step in this tool, say so and tell me how to do it by hand.
```

이 프롬프트 앞에 이 안내서 전체를 붙여 넣으면 도움이 된다. 에이전트가 단계마다 뒤에 있는 이유를 알고 당신이 왜냐고 물을 때 설명할 수 있다.

## 마치기 전에

이것을 한자리에서 다 읽었다면 아마 많게 느껴질 것이다. 실제로는 텍스트 파일 몇 개와 습관 몇 가지다. 순서대로 만들 필요도 없고 한꺼번에 만들 필요도 없다.

내가 인상 깊게 보는 것은 이 안내서의 모든 부분이 같은 동작이라는 점이다. 머릿속에만 살던 것을 꺼내 에이전트가 읽을 수 있는 곳에 적는다. 무엇을 원하는지, 무엇을 아는지, 일을 어떻게 하는지, 좋은 것이 어떤 모습인지가 그런 것이다. 하다 보면 쉬워지기도 한다. 첫 스킬은 시간이 걸리고 열째는 빨리 끝난다. 그때쯤이면 메모리 폴더와 취향 파일이 설명의 많은 부분을 대신 해 주기 때문이다. 그리고 파일은 도구보다 오래 간다. 몇 달 뒤에는 더 나은 모델이 나오고 아마 그것을 돌릴 더 나은 앱도 나온다. 당신이 적어 둔 것은 거기서도 전부 통한다.

나는 대부분의 사람이 AI를 매일 쓰면서도 그것이 할 수 있는 일의 일부만 얻는다는 말로 시작했다. 그 틈이 있는 까닭은 주로 채팅 창에서 동작하는 구성까지 가는 길을 사람들이 혼자 알아내도록 내버려 뒀기 때문이라고 생각한다. 우위를 가진 사람들은 다른 모두와 같은 모델을 쓴다. 이제 당신은 그들이 그 둘레에 무엇을 지었는지 안다. 이 안내서에서 하나만 한다면 오늘 메모리 폴더를 만들라. 그것이 있으면 나머지가 모두 쉬워진다.
