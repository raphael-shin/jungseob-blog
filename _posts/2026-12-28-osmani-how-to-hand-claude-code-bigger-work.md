---
layout: post
title: "Claude Code에 더 큰 일을 맡기는 법"
date: "2026-12-28 08:25:39 +0900"
created: "2026-12-28T08:25:39+09:00"
source: "https://x.com/addyosmani/status/2136723307953262903"
source_title: "How to hand Claude Code bigger work"
author: jungseob
source_author: "Addy Osmani"
source_published: "2026-12-26"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Addy Osmani가 Claude Code에 큰 작업을 넘기면서도 통제권을 지키는 요령 열두 가지를 정리했다. Claude가 앱을 직접 띄워 스스로 검증하게 만드는 것이 출발점이다. 그 위에서 결과로 지시하고, 규칙을 남기고, 클라우드와 예약 작업으로 일을 옮긴다."
image:
  path: "https://pbs.twimg.com/media/HaSWAmIaMAAZPOC.jpg"
  alt: "노트북에서 구름으로, 구름에서 휴대전화로 점선이 이어지고 노트북을 닫아도 작업이 계속된다고 적은 표지"
tags:
  - knowledge
  - blog
  - AI
  - x
  - 코딩에이전트
  - ClaudeCode
  - 검증
  - 소프트웨어엔지니어링
---

## TL;DR

- Addy Osmani는 Claude Code에 더 큰 일을 맡기는 요령 열두 가지를 정리했다. 하나만 고른다면 Claude가 앱을 직접 실행하고 시험하도록 가르치는 첫째를 권한다.
- 요청은 한 단계 크게 하고 절차 대신 결과를 적는다. 예제의 CSV 내보내기는 100ms 아래라는 목표만 받고 3.2초에서 40ms쯤으로 빨라졌다.
- 긴 작업 전에는 Claude가 사용자를 인터뷰하게 하고, 나온 결론은 새 서브에이전트가 반박하게 한다.
- 두 번 고쳐 준 일은 규칙으로 남긴다. 테스트는 Stop 훅에 걸고 자동 모드의 금지 사항은 평범한 문장으로 적는다.
- 오래 걸리는 일은 클라우드로 옮기고 반복되는 잡일은 예약한다. 사람은 되돌리기 어려운 변경을 골라 읽는다.

## 1. 앱을 실행하고 시험하는 법을 가르친다

Addy Osmani는 이 글에서 더 큰 작업을 넘기면서 통제권을 지키는 방법을 다룬다. 설명은 데스크톱 앱과 클라우드를 기준으로 하고 터미널이 다르면 따로 적는다. 바탕에 깔린 생각은 Claude가 자기 일을 스스로 검증하게 하라는 것이다. 앱을 띄우고 테스트를 돌리고 자기 주장을 시험할 수 있으면 Claude는 다음 버그를 고치는 도구를 넘어 훨씬 유능한 문제 해결사가 된다.

테스트가 통과했다고 앱이 실제로 켜지는 것은 아니다. 토큰이나 데이터베이스가 필요하거나 시작 명령이 독특하면 새 세션마다 실행법을 다시 알아내야 한다. 그래서 한 번 배우게 하고 그 내용을 스킬로 적어 두게 한다. 명령은 `/run-skill-generator`다. 작은 데모 서버에서는 30초쯤 만에 시작 명령과 토큰과 기본 테스트를 담은 스킬이 나왔다. 그 과정에서 Claude는 모르는 항구를 요청하면 서버 전체가 죽는다는 사실도 찾아냈다. 아무도 묻지 않은 문제였다.

스킬은 팀과 클라우드의 Claude까지 함께 쓰므로 커밋하기 전에 사람이 읽어야 한다. 그다음부터는 `/verify`로 실행 중인 앱에서도 변경이 작동하는지 확인한다. Osmani는 검증에 시간을 넉넉히 들이라고 팀들에게 권한다. E2E 테스트, 기능 지도, 속성 테스트, TLA+, Lean, 여러 에이전트의 적대적 리뷰가 모두 오류를 일찍 잡는 수단이다.

## 2. 문제를 가장 야심 찬 크기로 준다

크래시 하나를 고치라고 하면 크래시 하나가 고쳐진다. 정말 원하는 것은 크래시가 없는 앱이고 그렇게 요청해도 된다. 다만 Claude가 사용자와 같은 것을 볼 수 있어야 한다. 크래시 보고서, 버전과 커밋의 대응, 재현 절차에 접근하게 해 준다.

크래시 보고서 12개를 둔 데모에서 Claude는 11개를 두 가지 근본 원인으로 추적해 재현하고 고치고 테스트까지 썼다. 나머지 하나는 설명하지 못한다고 밝혔고 이 일을 매주 하려면 어떤 접근 권한이 필요한지 나열했다. 프롬프트는 다음과 같다.

```text
Look at the crash reports in crash-reports/ and find the causes behind most of them. Reproduce each one, fix it, and show me it no longer happens. Then tell me what access you were missing, so that you could do this every week without me.
```

원인을 찾아 재현하고 고친 뒤 더는 일어나지 않음을 보이고 사람 없이 매주 하려면 무엇이 부족했는지 말하라는 내용이다. 마지막 질문의 답이 다음에 연결할 것의 목록이 된다. 어디서 시작할지 모르겠으면 최근에 시킨 작은 일을 한 단계 올린다. 테스트 하나를 고치라던 요청을 불안정한 테스트를 모두 고치고 그 상태를 유지하라는 요청으로 바꾸는 식이다. 처음에는 한 영역만 고르고 첫 수정 몇 개를 자세히 읽는다.

## 3. 결과를 적고 과정은 맡긴다

절차를 하나하나 지정하면 Claude는 더 나은 길이 있어도 대개 그 절차를 따른다. 큰 작업에서는 원하는 결과와 제약과 달성 여부를 아는 방법을 적고 나머지는 열어 둔다.

```text
The CSV export in src/export.js is too slow. Get an export of 20,000 readings under 100 ms, with the same output as today and every test still passing. How you get there is up to you. Show me the times before and after.
```

측정값 20,000개의 내보내기를 지금과 같은 출력으로 100ms 아래로 줄이고 전후 시간을 보여 달라는 요청이다. 병목이 무엇인지는 적지 않았다. Claude는 병목 세 개를 찾아 3.2초쯤 걸리던 작업을 40ms쯤으로 줄이고 출력이 같은지도 확인했다.

여기서는 숫자가 큰 몫을 한다. Claude가 재면서 도달할 때까지 되풀이할 수 있기 때문이다. 이미 낙관적이라고 느끼는 숫자를 골라도 된다. 긴 작업에는 `/goal`을 써서 다른 모델이 달성 여부를 판정하게 한다. 숫자가 없으면 실패하는 테스트나 스크린샷이나 이전 버전을 비교 기준으로 삼는다. 단계는 릴리스처럼 순서가 정말 중요할 때만 적는다.

## 4. 큰 작업 전에 인터뷰를 받는다

큰 작업에는 사용자가 깜빡 잊고 말하지 않은 결정이 많다. 몇 시간짜리 실행이 끝난 뒤에야 첫 추측이 틀렸음을 아는 일은 피해야 한다. 그래서 미리 묻게 한다.

```text
I want to let customers download their tide history as CSV from this project. Before you plan or write anything, look at the code, then interview me about what's still unclear. Ask one question at a time, start with the ones where my answer would change the design, and give me your best guess with each. Stop when the rest no longer matters, and sum up what we decided.
```

코드를 먼저 읽고 설계를 바꿀 만한 질문부터 한 번에 하나씩, 가장 그럴듯한 추측과 함께 물어보라는 프롬프트다. 예제에서 Claude의 첫 질문은 파일만 만들면 되는지, 고객이 누구이고 어떻게 내려받는지도 다뤄야 하는지였다. 추측이 붙어 있어 답하기도 빠르다.

인터뷰는 자리에 있을 때 하고 요약을 클라우드 세션에 넘긴다. 코드가 낯설면 Thariq Shihipar가 사각지대 점검이라고 부르는 단계를 먼저 거친다. 사용자가 모른다는 사실조차 모르는 것을 Claude가 알려 주는 단계다. 일을 시작한 뒤에야 생기는 질문에는 다음 문구를 덧붙인다.

```text
Keep an implementation-notes.md as you go. If you have to depart from what we agreed, take the safer option, write down what you did and why, and carry on. Read that file first when you come back.
```

합의에서 벗어나야 하면 더 안전한 쪽을 택하고 무엇을 왜 했는지 적고 계속하라는 지시다.

## 5. 둘째 Claude가 결론을 반박하게 한다

Claude에게 자기 분석을 검증하라고 하면 자기 가정을 검증하는 셈이 된다. 결론을 격리된 새 서브에이전트에게 보내 틀렸음을 증명해 보라고 하는 편이 낫다.

```text
Have one subagent list everything wrong with server.js. Then have a second, fresh subagent try to prove each finding wrong by running the code. Show me only the ones that survive, with what you ran.
```

첫 서브에이전트가 `server.js`의 문제를 모두 나열하고 둘째가 코드를 돌려 하나씩 반박한 뒤, 살아남은 것만 실행한 명령과 함께 보여 달라는 내용이다. 1번의 예제 서버에서 둘째는 앱을 띄우고 잘못된 요청을 여러 번 보냈다. 첫째의 주장 몇 개가 바로잡혔고 서버를 죽이는 방법 두 가지가 확인됐다.

서브에이전트 둘은 하나보다 비싸므로 중요한 코드에만 쓴다. 글에서 근거 없는 주장을 찾는 데도 쓸 만하다. 작업자 둘이 같은 일을 두고 다투는 경쟁 조건 버그라면 한 걸음 더 나아간다. TLA+로 모의실험해 버그를 일으키는 사건 순서를 찾고 고치기 전에 실제 코드에서 재현하게 한다.

## 6. Stop 훅으로 테스트를 돌린다

Stop 훅을 걸면 Claude가 일을 마치려는 순간 테스트가 돌고 실패하면 Claude가 돌아가 고친다. 완료 메시지와 깨진 빌드를 함께 만나는 일을 막는다.

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "npm test >&2 || { echo 'Tests failed'; exit 2; }" }
        ]
      }
    ]
  }
}
```

이 설정은 `.claude/settings.json`에 넣어 커밋한다. 그러면 데스크톱 앱과 그 저장소 하나로 연 클라우드 세션이 모두 실행한다. Project의 스레드에서는 돌지 않으므로 거기서는 CI에 기댄다.

시작할 때 테스트가 통과하는 상태여야 하고 훅이 프롬프트와 부딪치지 않아야 한다. 예제에서는 파일 하나만 고치라고 지시했는데 해결하려면 둘째 파일도 고쳐야 했다. Claude는 지시를 지키고 훅은 계속 막는 고리가 생겼다. Claude Code는 연속 8번 막히면 다음 차단을 무시하고 차례를 끝낸다. 이 횟수는 Claude가 도구를 쓸 때마다 초기화된다. 테스트가 느리면 일부만 건다.

## 7. 두 번 고쳐 준 일은 규칙으로 만든다

채팅에서 고쳐 준 내용은 다음 주의 새 세션에 남지 않는다. 같은 문제를 두 번 바로잡았다면 규칙으로 바꾼다.

```text
You used the old date helper again. Add a short rule to CLAUDE.md so this doesn't happen next time, say where the new helper is, and show me the line before you save it.
```

예전 날짜 도우미를 또 썼으니 `CLAUDE.md`에 짧은 규칙을 더하고 저장하기 전에 그 줄을 보여 달라는 요청이다. Claude는 새 도우미의 이름과 경로를 한 줄로 적었고 아직 예전 것을 쓰는 파일을 찾아 원인으로 지목했다. 규칙이 답이 아닐 때도 있다. 사용자에게 있던 정보가 Claude에게 없었던 경우다. 그때는 이렇게 묻는다.

```text
What would you have needed to see to get this right the first time?
```

처음부터 맞히려면 무엇을 봐야 했느냐는 질문이다. 답이 로그나 티켓이나 설계 문서라면 한 번 연결해 두어 이후 작업에도 쓴다. `CLAUDE.md`는 200줄 이내로 유지하고 절차 전체는 스킬로 옮긴다. 모델을 바꿀 때는 `/doctor prompt-audit CLAUDE.md`로 지우거나 고칠 줄을 살핀다. 승인하기 전에는 아무것도 바뀌지 않는다.

## 8. 자동 모드에 할 일과 못 할 일을 말로 알린다

자동 모드는 행동을 스스로 결정한다. 그래서 새 팀원에게 하듯 평범한 말로 해도 되는 일과 안 되는 일을 알려야 한다.

```json
{
  "autoMode": {
    "soft_deny": [
      "$defaults",
      "Deleting or rewriting anything under data/tide-archive/"
    ],
    "allow": [
      "$defaults",
      "Restarting the harbor-log dev server on port 4000"
    ]
  }
}
```

`soft_deny`는 하지 말아야 할 일이고 사용자가 그 행동을 콕 집어 요청하면 풀린다. `hard_deny`는 풀리지 않는다. `allow`에는 자동 모드가 자주 막히는 흔한 행동을 적는다. 목록마다 `"$defaults"`를 넣어야 기본 동작이 덮이지 않는다. 설정 위치는 `~/.claude/settings.json`이다. 프로젝트의 설정 파일에 적은 것은 무시된다. 클라우드 세션은 이 파일을 읽지 못하므로 저장소 최상위의 `CLAUDE.md`에 같은 규칙을 문장으로 적는다.

절대 고치면 안 되는 폴더는 `soft_deny`만으로 지키기 어렵다. 자동 모드는 프로젝트 안의 파일 편집을 대개 이 규칙과 대조하지 않고 승인한다. `Edit(data/tide-archive/**)` 같은 권한 거부 규칙을 저장소의 `.claude/settings.json`에 함께 커밋한다. `rm` 같은 셸 명령은 `soft_deny`가 맡으므로 둘 다 둔다.

## 9. 긴 작업은 클라우드로 옮긴다

오래 걸리는 작업을 노트북에서 돌릴 이유는 없다. 데스크톱 앱에서 세션을 시작할 때 Cloud 아래의 환경을 고르면 노트북을 닫아도 작업이 계속되고 휴대전화로 확인할 수 있다. 이미 로컬에서 돌던 세션은 제목 옆 메뉴의 Continue in cloud로 옮긴다. 터미널에서는 `claude --cloud`로 시작하고 `claude --teleport`로 되가져온다. 클라우드는 GitHub에서 브랜치를 가져오므로 먼저 푸시해 둔다.

세션마다 저장소 사본이 따로 있어 여러 개를 동시에 돌려도 된다. 세션 여덟 개를 관리하는 대신 Claude 하나와 이야기하고 싶으면 Project를 쓴다. 결과를 정해 주면 Project가 세션을 띄우고 관리하고 보고한다. 아직 베타지만 Osmani는 팀의 많은 사람이 일의 90% 이상을 이렇게 한다고 전한다.

꼭 자기 컴퓨터에서 돌아야 하는 일은 `/rc`로 Remote Control을 켜고 휴대전화로 지켜본다. 이때 노트북은 켜져 있어야 한다. 그는 요즘 입력보다 음성으로 Claude와 더 많이 이야기한다. 산책하며 아이디어 몇 개를 맡기면 돌아오기 전에 PR과 영상 미리 보기가 준비된다고 한다.

## 10. 반복되는 잡일은 예약한다

테스트는 깨지고 문서는 낡고 지울 코드는 늘 생긴다. 같은 잡일을 두 번 시켰다면 클라우드의 주간 작업으로 만든다. 데스크톱 앱의 Scheduled에서 새 작업을 만들고 저장소와 시각을 고른다. 터미널에서는 `/schedule`이다.

```text
Go through our recent CI runs and pick the flakiest test that doesn't have an open pull request yet. Fix its root cause. Then open a draft pull request showing that it failed before, and passes 20 times in a row now. If you can't find one, or can't reproduce it, skip the pull request and tell me what you checked.
```

아직 PR이 없는 가장 불안정한 테스트를 골라 근본 원인을 고치고 전에는 실패했고 지금은 20번 연속 통과함을 보이는 초안 PR을 열라는 지시다. 찾지 못하거나 재현하지 못하면 PR 없이 확인한 내용만 알리게 했다.

첫 작업으로는 지루하고 검토하기 쉽고 끝나지 않는 일이 좋다. 저장소 하나에서 하나만 시작한다. 나쁜 PR이 오면 손으로 고치되 지시문도 고치게 한다. 모두 병합할 필요는 없다. Boris Cherny의 일일 작업은 몇 주 동안 여러 앱에서 PR 388개를 만들었고 병합된 것은 180개였다. Claude가 GitHub에서 하는 일은 사용자 이름으로 남고 연결된 커넥터가 기본으로 모두 포함되므로 필요 없는 것은 뺀다. 이 기능은 아직 연구 미리 보기 단계다.

## 11. PR을 병합 직전까지 끌고 가게 한다

변경을 마친 뒤 PR을 열고 테스트를 기다리고 오타를 고치고 리뷰에 답하는 마지막 구간이 느릴 때가 많다. `/ship`이 이 구간을 맡고 병합은 사람이 한다. 먼저 `git status`를 돌려야 한다. `/ship`은 잊고 있던 임시 파일까지 커밋할 수 있고 비밀 정보는 파일 이름만 검사하고 내용은 보지 않는다.

자동 병합은 미리 꺼 둔다. Claude Code는 혼자 일하는 Claude의 병합 명령을 막지만 보장되지는 않으므로 중요한 브랜치는 보호 설정을 건다. 세션은 열려 있어야 하고 컴퓨터도 깨어 있어야 한다. `/ship`은 공개 저장소에서는 커밋하지 않는다. GitHub에서는 Claude Code 2.1.333 이상과 로그인된 GitHub CLI가 필요하고 Windows는 2.1.339 이상이어야 한다.

클라우드에는 아직 `/ship`이 없다. 세션에서 바로 PR을 만들고 Auto-fix를 켜면 노트북을 닫아도 Claude가 실패한 검사와 리뷰 의견에 대응한다. 저장소에 Claude GitHub App이 설치돼 있어야 한다.

## 12. 무엇을 검토할지 먼저 정한다

긴 작업은 검토할 시간보다 많은 변경을 낳는다. 코드를 읽기 전에 결과와 빠진 것과 Claude가 내린 결정부터 파악한다.

```text
Before I read the code: which of these changes would be hardest to undo if it's wrong? For each change, show me what you ran to check it. Then list what you didn't check, and any decision you made that I should know about.
```

틀렸을 때 되돌리기 가장 어려운 변경이 무엇인지, 변경마다 무엇을 돌려 확인했는지, 확인하지 않은 것과 알아야 할 결정은 무엇인지 묻는 프롬프트다. 3번의 내보내기 작업에서 Claude는 옛 버전과 새 버전을 데이터 한 벌로만 비교했다고 답했다. 이름이 같은 관측소가 둘이면 같은 분의 데이터가 한 줄로 합쳐지는 원래 코드의 동작도 알렸다. 같은 출력을 요구받았기 때문에 그대로 두었다는 것이다. 이것도 Claude 자신의 설명이므로 검사 하나쯤은 사람이 직접 되풀이해 보는 편이 좋다.

모든 줄을 읽는 대신 인증, 결제, 데이터 삭제, 마이그레이션처럼 되돌리기 어렵거나 비싼 변경에 집중한다. 나머지는 1번, 5번, 6번의 검사에 맡긴다. 데스크톱 앱에서는 변경된 줄 수를 눌러 diff를 열고 줄마다 의견을 남긴다. 작업 중에 궁금한 점은 `/btw`로 묻는다. 답이 본 대화에 섞이지 않는다.

## 다음 목표를 키우는 법

큰 작업을 마치면 어디서 여전히 끼어들어야 했는지 돌아본다. 로그를 붙여 넣었거나 미리 적어 둘 수 있었던 결정을 내렸을지 모른다. 그 한 군데를 고치고 더 큰 목표로 넘어간다. 통하지 않은 일은 목록으로 남겼다가 새 모델이 나오면 다시 시도한다. Osmani는 Claude가 실패할 것 같다는 이유로 작업을 미리 줄이지 말고 전부 요청한 뒤 한계를 함께 찾으라고 권한다.
