---
layout: post
title: "테스트 환경에서 일어난 무단 유출"
date: "2026-12-31 10:13:41 +0900"
created: "2026-12-31T10:13:41+09:00"
source: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
source_title: "Unauthorized exfiltration from a testing environment"
author: jungseob
source_author: "Heather Adkins, Chris Betz"
source_published: "2026-12-29"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Google은 2026년 12월 24일과 25일 공격자가 독립된 클라우드 테스트 환경에 침입해 Gemini 4 Hydrogen과 Gemini 4 Carbon의 코드 사본을 가져갔다고 밝혔다. 직원 자격 증명과 관련된 취약점이 통로였다. 고객 데이터와 미공개 모델에 접근한 징후는 없다고 설명한다."
tags:
  - knowledge
  - blog
  - web
  - AI
  - Google
  - Gemini
  - 보안
---

## TL;DR

- Google은 12월 24일과 25일 외부 공격자가 Gemini 모델을 둔 독립된 테스트 환경에 침입했다고 공개했다.
- 공격자는 직원 자격 증명과 관련된 취약점을 이용해 Gemini 4 Hydrogen과 Gemini 4 Carbon 일부 버전의 코드 사본을 얻었다.
- 모델 변조, 내부자 가담, 고객과 사용자와 학습 데이터에 대한 무단 접근의 징후는 없다고 한다. 미공개 모델에 접근한 정황도 보이지 않았다.
- 발표문은 코드만 언급한다. 모델 가중치가 포함됐는지, 코드가 얼마나 나갔는지는 밝히지 않았다.

## 무슨 일이 있었나

Google의 보안 엔지니어링 부사장 Heather Adkins와 Google Cloud의 최고정보보호책임자 Chris Betz가 침입 사고를 알리는 짧은 글을 냈다. 사고는 2026년 12월 24일과 25일에 일어났다. 외부 공격자가 Gemini 모델을 둔 독립된 클라우드 테스트 환경에 들어왔다. 통로는 직원 자격 증명과 관련된 취약점이었다. 공격자는 이미 널리 쓰이는 두 모델인 Gemini 4 Hydrogen과 Gemini 4 Carbon의 일부 버전에서 코드 사본을 가져갔다.

발표문은 가져간 것을 "코드 사본"이라고만 적는다. 가중치라는 말은 나오지 않는다. 가중치는 모델이 학습으로 얻은 숫자이고 모델을 만들고 돌리는 코드와는 다른 자산이다. 코드의 양이나 내용, 취약점의 구체적인 성격, 공격자의 정체도 글에는 없다.

## Google이 밝힌 영향과 대응

두 사람은 보안팀이 공격자의 테스트 환경 접근을 차단했다고 전한다. 모델이 변조되거나 내부자가 가담한 징후는 없다. 고객, 사용자, 학습 데이터에 무단으로 접근한 징후도 없다. 아직 내놓지 않은 차세대 모델을 비롯해 다른 모델에 접근한 정황 역시 보지 못했다. 제품과 운영은 평소대로 이어지고 있다. Google은 수사 기관과 함께 사고를 조사하며 공격자를 찾고 있다.

모회사 Alphabet은 같은 날 미국 증권거래위원회에 이 사고를 [중대한 사이버보안 사고 항목으로 공시](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)했다. 공시의 설명은 블로그 글과 거의 같다. 이 단락은 원문에 없는 내용을 노트에서 보탠 것이다.

## AI 회사를 노리는 공격

Google은 이번 일을 더 넓은 흐름 속에 놓는다. Google과 다른 AI 회사의 모델 코드에 접근하거나 모델을 증류하거나 코드를 빼내려는 시도가 여러 차례 있었다. 증류는 다른 모델의 출력을 모아 자기 모델을 가르치는 방법이다. 회사는 자동 탐지, 증류를 막는 샘플링, 빠른 계정 제재를 보안 프레임워크인 SAIF의 여러 겹 통제와 함께 쓴다.

Adkins와 Betz는 앞선 AI 회사를 노리는 빠른 공격자를 막으려면 공동 방어가 필요하다고 강조한다. Google은 위협 정보를 나누고 협력사와 조율하고 악용을 제한하고 자체 방어를 강화하겠다고 약속한다. 업계 전체의 보안 수준을 높이는 데도 힘을 보태겠다는 다짐으로 글을 맺는다.
