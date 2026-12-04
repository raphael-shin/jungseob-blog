---
layout: post
title: "코드베이스의 비정형 텍스트는 부채다, 지우고 평가로 증명하는 프롬프트"
date: "2026-12-04 16:31:24 +0900"
created: "2026-12-04T16:31:24+09:00"
source: "https://x.com/poteto/status/2128595523787431957"
source_title: "here's a prompt you can try"
author: jungseob
source_author: "Lauren Tan (@poteto)"
source_published: "2026-12-03"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "코드베이스에 있는 에이전트용 비정형 텍스트는 대부분 부채이고 평가를 돌려 보면 모델 성능을 해칠 수 있다. 텍스트를 실행 가능한 코드, 타입, 린트, 테스트로 바꾸고 남은 텍스트가 컨텍스트 창 값을 하는지 블라인드 제거 실험으로 증명하는 프롬프트를 싣는다."
tags:
  - knowledge
  - blog
  - AI
  - x
  - 코딩에이전트
  - 에이전트
  - 맥락엔지니어링
  - 평가
  - 프롬프트
---

## TL;DR

- 코드베이스에 있는 비정형 텍스트는 전부는 아니어도 대부분 부채라는 생각이 점점 든다. 평가를 돌려 보면 그 텍스트가 모델 성능을 해칠 수 있다는 데 놀랄 수 있다.
- 코드에서 뻔히 드러나게 만들어 텍스트가 필요 없게 하는 편이 훨씬 낫다. 프롬프트는 에이전트용 텍스트를 실행 가능한 코드, 타입, 린트, 테스트로 최대한 바꾸게 한다.
- 주장마다 세 갈래로 나눈다. 코드나 타입을 되풀이하면 지우고, 기계적으로 강제할 수 있으면 검사로 바꾼 뒤 지우고, 줄일 수 없는 판단만 간결할 때 남길 후보로 둔다.
- 남은 지시문과 스킬은 블라인드 제거 실험을 거친다. 전체, 도메인 한정, 최소 루트 지시문 세 조건을 조건마다 새 격리 환경에서 세 번씩 돌리고 가지치기 규칙은 돌리기 전에 정해 둔다.
- 되풀이되는 실패는 새 글이 아니라 테스트나 린트로 바꾼다. 미리 정한 규칙을 통과하지 못한 텍스트는 전부 지운다.

## 비정형 텍스트는 부채다

코드베이스에 있는 비정형 텍스트는 전부는 아니어도 대부분 부채라는 생각이 점점 든다. 규율 있게 하려면 평가를 돌려야 한다. 그 텍스트가 모델 성능을 해칠 수 있다는 것을 보고 놀랄 수 있다. 코드에서 뻔히 드러나게 만들어서 텍스트가 필요 없게 하는 편이 훨씬 낫다.

## 써 볼 프롬프트

써 볼 수 있는 프롬프트가 있다. 큰 지시는 두 가지다. 먼저 이 저장소에서 에이전트가 읽는 비정형 텍스트를 모두 감사한다. 대상은 AGENTS.md, 스킬, Cursor 규칙, 아키텍처와 명세 마크다운 문서다. 그 가운데 가능한 한 많은 것을 실행 가능한 코드, 타입, 린트, 테스트로 바꾼다. 그런 다음 어떤 텍스트가 실제로 컨텍스트 창을 차지할 값을 하는지 경험적으로 증명한다.

첫 단계는 목록 만들기다. 문서, 규칙, 스킬 파일을 하나도 빼지 않고 바이트 크기와 함께 나열하고 주장마다 세 갈래로 나눈다. 코드나 타입을 되풀이하는 주장은 지운다. 기계적으로 강제할 수 있는 주장은 린터, 컴파일러 검사, 타입이 있는 API, 테스트로 바꾼 뒤 그 글을 지운다. 줄일 수 없는 판단은 남길 후보이고 간결할 때만 남긴다.

둘째 단계는 쳐 내고 강제하기다. 강제할 수 있는 규칙을 먼저 CI와 린트와 테스트로 옮기고 죽은 글을 지운다. 루트 지시문은 자동 검사가 잡지 못하는 것만 남도록 줄인다.

셋째 단계는 남은 지시문과 스킬을 그대로 두기 전에 블라인드 제거 실험을 돌리는 것이다. 이 저장소의 실제 작업 가운데 대표적인 것을 한두 개 고르고 객관적인 채점 기준과 스트레스 테스트를 붙인다. 돌리기 전에 가지치기 규칙을 미리 등록한다. 예를 들면 큰 텍스트 묶음의 중앙값이 작은 묶음을 2점 이상 이기지 못하면 큰 묶음을 버린다는 식이다. 시험 대상 텍스트만 다른 깨끗한 커밋에서 조건마다 새 격리 환경으로 세 번씩 반복한다. 조건 A는 지금의 지시문과 스킬 전체다. 조건 B는 도메인에 한정한 지시문이다. 조건 C는 최소한의 루트 지시문뿐이고 스킬과 추가 문서는 0개다. 실행 기록을 감사해 누출을 찾는다. 어떤 파일이 실제로 열렸고 어떤 파일이 시스템 프롬프트에 앉아 있기만 했는지 확인한다. 채점은 블라인드 처리한 변경 내용과 빌드 산출물만으로 한다. 브랜치 이름, SHA, 메모를 지우고 별도의 심판 모델과 자동 탐침 테스트를 쓴다.

넷째 단계는 보고다. 점수표를 내고 한 번도 열리지 않은 문서와 스킬이 무엇인지, 추가 텍스트가 어디서 해가 됐고 어디서 도움이 됐는지 밝힌다. 미리 등록한 가지치기 규칙을 통과하지 못한 것은 전부 지운다. 되풀이되는 실패 양상은 새 글이 아니라 테스트나 린트로 바꾼다.

원문 프롬프트는 다음과 같다.

```text
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```
