---
layout: post
title: "AI로 아이의 성적을 올린 방법 - 하루 15분이면 된다 (프롬프트 9개)"
date: "2026-12-26 19:16:20 +0900"
created: "2026-12-26T19:16:20+09:00"
source: "https://x.com/0xAMargheriti/status/2135676651614667105"
source_title: "How I Used AI to Help My Kid Get Better Grades - Only 15 Minutes a Day (9 Prompts)"
author: jungseob
source_author: "Antonio Margheriti (@0xAMargheriti)"
source_published: "2026-12-23"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Antonio Margheriti가 AI를 아들의 개인 교사로 쓴 방법을 아홉 단계와 프롬프트 아홉 개로 정리한 X 아티클이다. 아이는 종이로 문제를 풀고 부모가 뒤에서 AI를 다룬다. 진단 시험, 답안 전사 확인, 학습 기록, 15분 수업, 힌트 없이 풀었는지 확인하기, 글씨 연습, 주간 퀴즈, 점수 그래프 순서로 설명한다."
image:
  path: "https://pbs.twimg.com/media/HaNx4BqWAAAHDAz.png"
  alt: "A PRIVATE AI TUTOR, My son's grades went up, 15 min a day, $20 a month이라는 글자와 A+ 표시, 오른쪽으로 올라가는 막대그래프가 그려진 표지"
tags:
  - knowledge
  - blog
  - AI
  - x
  - 교육
  - 프롬프트
---

## TL;DR

- Antonio Margheriti는 AI를 아들의 개인 교사로 세웠다. 월 20달러 요금제 하나와 데스크톱 앱이면 시작할 수 있고, 수업은 하루 15분에 인쇄한 종이 두 장으로 끝난다.
- 아이는 AI를 직접 쓰지 않는다. 아이는 종이에 문제를 풀고, Margheriti가 그 사진이나 스캔을 AI에 보내 채점하고 기록한다.
- 그는 정답보다 힌트 없이 풀었는지를 본다. 35에서 8을 빼는 문제는 혼자 풀었든 힌트 두 개를 받았든 종이에 똑같이 27이 적히기 때문이다.
- AI는 점수와 실수와 힌트 기록을 학생 프로필에 쌓고, 그 기록으로 다음 수업과 토요일 퀴즈를 정한다. 같은 실수가 다시 나오면 예시만 바꾸고 난도는 그대로 둔다.
- Margheriti의 아들은 처음에 쉬운 덧셈에서도 점수를 잃었다. 지금은 집에서 보는 시험에서 거의 틀리지 않고 학교 성적도 좋지 않던 수준에서 매우 좋은 수준으로 올랐다.

## 아홉 단계로 한 일

Antonio Margheriti는 퇴근 뒤에 AI로 이것저것 만드는 사람이라고 자신을 소개한다. 그는 AI로 아들에게 수학과 글쓰기를 가르쳤고 하루 15분이면 충분했다고 말한다. 글은 그가 한 일을 아홉 줄로 먼저 요약한다. 그는 아들을 위한 AI 교사를 마련했고 집에서 짧은 시험 두 개를 보게 했다. 아이가 푼 종이의 사진이나 스캔을 AI에 보냈고 점수와 실수와 필요했던 힌트를 기록했다. 수업은 15분으로 묶고 종이 두 장을 인쇄했다. 아이가 힌트 없이 계산할 수 있는지 확인했고 헷갈리는 글자를 글씨 연습으로 바꿨다. 주간 퀴즈로 다음에 무엇을 연습할지 정했고 첫 시험과 최근 시험을 비교했다. 아홉 단계마다 그가 쓴 프롬프트가 하나씩 붙어 있다.

## 1. 개인 교사를 마련하는 법

Margheriti는 월 20달러 요금제 하나와 데스크톱 앱으로 시작할 수 있다고 안내한다. 미국에서는 그 돈으로 ChatGPT Plus에 딸린 OpenAI의 Codex나 Claude Pro에 딸린 Anthropic의 Claude Code를 쓸 수 있다. 프롬프트를 브라우저에서 먼저 시험해 보려는 사람은 ChatGPT 무료판이나 Gemini를 써도 된다.

```text
Help me set up a place to keep my child’s schoolwork. If you have access to the folder I’ve selected, create a student profile, a progress log and a folder for worksheets. If we’re just chatting, give me templates I can copy. Start by asking what my child is practicing and where they’re getting stuck.
```

아이의 학교 공부를 보관할 자리를 만들어 달라는 프롬프트다. AI가 선택한 폴더에 접근할 수 있으면 학생 프로필과 진도 기록과 학습지 폴더를 만들게 하고 채팅만 하는 경우에는 복사해 쓸 양식을 받는다. AI는 먼저 아이가 무엇을 연습하고 어디서 막히는지 묻는다.

## 2. 첫 두 시험이 보여 준 것

그는 AI에게 수학 시험 하나와 모국어 시험 하나를 만들게 하고 시험마다 답안지를 따로 받았다. 아들은 20까지의 수를 다루는 부분은 잘 풀었다. 그런데 더 쉬운 덧셈과 뺄셈 몇 문제에서 점수를 잃었다. 쓰기 문제에서는 글자를 가끔 뒤집어 썼다.

```text
Be my child’s private tutor. Ask me what they’ve been working on in math and handwriting at school. Use my answers to make two short printable tests. Give me a separate answer key for each one. Tell me what each question tests and what to watch for as my child works.
```

AI에게 아이의 개인 교사가 되어 달라고 하는 프롬프트다. AI가 학교에서 배우는 수학과 글씨 쓰기 내용을 묻고 그 답으로 인쇄할 수 있는 짧은 시험 두 개와 답안지를 만든다. 문항마다 무엇을 확인하는지, 아이가 푸는 동안 무엇을 지켜봐야 하는지도 알려 달라고 한다. 글에 실린 그림은 이 단계를 세 가지 질문으로 정리한다. 무엇을 배웠는가, 어디서 막히는가, 무엇을 연습해야 하는가이다.

## 3. 아이의 답안을 AI에 보내는 법

Margheriti는 다 푼 학습지를 사진으로 찍거나 스캔했고 둘 가운데 빠른 쪽을 골랐다. 손글씨는 AI가 채점하기 전에 전사한 내용을 확인할 필요가 있다. 아이가 g를 썼는데 AI가 d로 읽으면 감점당하는 쪽은 아이이기 때문이다.

```text
Transcribe my child’s answers from this photo or scan exactly as written. Keep the original spelling. If a character is hard to read, give me the question number and ask me what it says. Wait for me to confirm the transcript. Then compare it with the answer key and list any mistakes.
```

사진이나 스캔에 적힌 아이의 답을 쓰인 그대로 옮기라는 프롬프트다. 원래 철자를 유지하고 읽기 어려운 글자가 있으면 문항 번호를 알려 주고 무엇인지 묻게 한다. 부모가 전사 내용을 확인할 때까지 기다린 다음 답안지와 비교해 틀린 것을 나열한다.

## 4. 진도 기록에 남긴 것

그는 아들이 어디서 나아지고 어디서 아직 도움이 필요한지 보려고 컴퓨터에 간단한 데이터베이스를 만들었다. AI가 점수와 실수와 그의 메모를 아이의 프로필에 기록했다. 덕분에 그는 예전 학습지를 꺼내 아이가 같은 종류의 문제에서 여전히 힌트가 필요한지 확인할 수 있었다. 별도 파일에는 수업을 짜기 전에 프로필을 먼저 읽으라는 지시를 적어 두었다.

```text
Add the date, score, questions, answers and my notes about any hints to the student profile. Keep the previous attempts. Compare similar tasks from different days. Show me specific examples of what my child can now do independently and which mistakes keep coming up. If there isn’t enough information to compare, suggest a quick check for next time.
```

날짜와 점수와 문항과 답, 힌트에 관한 메모를 학생 프로필에 더하라는 프롬프트다. 이전 시도를 지우지 않고 서로 다른 날의 비슷한 과제를 비교하게 한다. 아이가 이제 혼자 할 수 있는 것과 되풀이되는 실수를 구체적인 예로 보여 달라고 한다. 비교할 정보가 부족하면 다음에 해 볼 짧은 확인 방법을 제안받는다.

## 5. 아이에게 한 장, 부모에게 커닝 페이퍼 한 장

아들은 문제를 받았다. Margheriti는 답과 함께 아이가 막혔을 때 던질 질문을 받았다. 수학 문제 열 쪽을 요청했을 때에도 한 쪽이 한 번의 수업이었다. 15분이 지나면 남은 것은 내일로 미뤘다.

```text
Pick one skill from the student profile. Make two separate printable A4 PDFs. Give my child a worksheet with room for answers. Give me a lesson plan with 3 minutes for a worked example, 8 minutes of guided practice and 4 minutes for my child to try a problem alone and check the answer. Include the answers and one guiding question per exercise on my sheet.
```

학생 프로필에서 기술 하나를 골라 인쇄용 A4 PDF 두 개를 따로 만들라는 프롬프트다. 아이에게는 답을 쓸 자리가 있는 학습지를 준다. 부모에게는 수업 계획을 준다. 풀이 예시를 보여 주는 데 3분, 함께 연습하는 데 8분, 아이가 혼자 한 문제를 풀고 답을 확인하는 데 4분이다. 부모용 종이에는 답과 문제마다 길잡이 질문 하나가 들어간다.

## 6. 27이라는 답이 말해 주지 않은 것

기차에 35명이 타고 있었고 8명이 내렸다. 몇 명이 남았는가. Margheriti의 커닝 페이퍼에는 아이가 막혔을 때 물을 질문 두 개가 있었다. 정확히 30명이 남으려면 몇 명이 내려야 하는가. 여덟 명 가운데 아직 몇 명이 더 내려야 하는가. 아이는 혼자 풀 수도 있고 힌트 두 개가 모두 필요할 수도 있다. 어느 쪽이든 종이에는 27이 적힌다.

```text
My child just solved 35 − 8. Ask me whether they did it independently. If they did, give me a question that gets them to explain their method. If they needed help, write a similar problem with different numbers that still requires subtracting across a multiple of ten. Keep the hints and answer on a separate sheet for me.
```

아이가 방금 35에서 8을 뺐다고 알리고 혼자 풀었는지를 AI가 부모에게 묻게 하는 프롬프트다. 혼자 풀었다면 아이가 자기 방법을 설명하게 하는 질문을 받는다. 도움이 필요했다면 수는 다르지만 똑같이 10의 배수를 넘어가며 빼야 하는 비슷한 문제를 받는다. 힌트와 답은 부모용 종이에 따로 둔다.

## 7. 본보기 없이 글자를 쓸 수 있는가

아들이 소문자 g와 d를 헷갈린다는 것을 알아챈 그는 AI에게 두 글자가 모두 들어간 문장을 요청했다. 그 가운데 하나는 번역하면 Daga가 Gabi에게 블루베리를 준다는 문장이다. 먼저 그는 아이가 윗줄까지 닿는 글자와 기준선 아래로 내려가는 글자를 가리키게 했다. 다음 날에는 p를 더했다. 12월에는 세 글자가 모두 받아쓰기에 다시 나왔다.

```text
My child mixes up lowercase “g” and “d.” Show both in handwriting on three guide lines, like a school notebook. Include faint letters to trace, space to write independently and three short sentences to copy. On a separate sheet for me, add two new sentences to read aloud and a question that helps my child spot their own mistakes.
```

학교 공책처럼 세 줄 안내선 위에 두 글자를 손글씨로 보여 달라는 프롬프트다. 따라 쓸 흐린 글자와 혼자 쓸 자리와 베껴 쓸 짧은 문장 세 개를 넣는다. 부모용 종이에는 소리 내어 읽어 줄 새 문장 두 개와 아이가 자기 실수를 스스로 찾게 돕는 질문 하나를 따로 담는다.

## 8. 복습할 때와 넘어갈 때

AI는 아이의 프로필과 진도 기록으로 검색할 수 있는 달력을 만들었다. Margheriti는 토요일마다 그 주 수업을 다루는 짧은 퀴즈를 계획했고 어려운 문제 하나를 따로 채점했다. 그렇게 하면 연습한 내용의 점수를 깎지 않으면서 아이가 새로운 것을 어떻게 다루는지 볼 수 있었다.

```text
Read the student profile and make a short quiz covering the latest lessons. Add one harder question and score it separately. Wait for me to send my child’s answers. If a mistake comes up again, change the example and keep the difficulty the same. If my child manages independently, suggest one small step up. Record the result in the profile.
```

학생 프로필을 읽고 최근 수업을 다루는 짧은 퀴즈를 만들라는 프롬프트다. 어려운 문제 하나를 더해 따로 채점하고 부모가 아이의 답을 보낼 때까지 기다린다. 같은 실수가 다시 나오면 예시를 바꾸되 난도는 그대로 둔다. 아이가 혼자 해내면 한 단계만 작게 올리자고 제안하고 결과를 프로필에 기록한다.

## 9. 결과에서 달라진 것

처음에 그의 아들은 간단한 덧셈에서도 점수를 잃었다. 최근에 집에서 본 시험에서는 거의 틀리지 않는다. 학교 성적은 예전에 좋지 않았는데 지금은 매우 좋고 때로는 뛰어나다. Margheriti는 진도 기록을 쓰는 부모라면 아래 프롬프트로 자기 아이의 결과를 그래프로 그려 보라고 권한다.

```text
Use the recorded scores to make a bar chart. Put the tests in date order and convert each score to a percentage. Show math and handwriting separately. Mark any increase in difficulty. Leave out missing scores. If there isn’t enough information for a fair comparison, tell me what else you need.
```

기록된 점수로 막대그래프를 만들라는 프롬프트다. 시험을 날짜순으로 놓고 점수를 백분율로 바꾸며 수학과 글씨 쓰기를 따로 보여 준다. 난도가 올라간 지점을 표시하고 빠진 점수는 뺀다. 공정하게 비교할 정보가 부족하면 무엇이 더 필요한지 말하게 한다.

Margheriti는 이 글에 덧붙인 게시물에서 방식의 배경을 밝힌다. 그는 새 기술에 열광하는 부모이지만 아이들이 기술을 차근차근 접하기를 바란다. 종이로 문제를 풀게 하고 아이를 AI에서 떼어 놓고 부모가 뒤에서 모든 것을 다루는 방식이 거기서 나왔다. 그가 가장 중요하게 여기는 것은 함께 한다는 점이다. 그는 아이를 태블릿과 함께 공부하라고 보내고 싶지 않았고 그 시간을 같이 보내고 싶었다.
