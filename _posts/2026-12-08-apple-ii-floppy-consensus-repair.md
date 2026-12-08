---
layout: post
title: 여러 번 읽어 Apple II 플로피 복구하기
date: 2026-12-08 23:00:22 +0900
created: '2026-12-08T23:00:22+09:00'
source: https://norsewanderer.com/blog/BlogDSK7.html
source_title: 'Trust No Single Read: Consensus Repair'
author: jungseob
source_author: Michael Heilemann
source_published: unknown
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 읽기 실패를 걸러낸 뒤 같은 디스크의 판독 결과를 합친다.
tags:
- knowledge
- blog
- web
- software-engineering
---

## TL;DR

- 같은 디스크를 반복해서 읽고 실패로 보이는 섹터를 표결에서 제외한다.
- 재판독이 충분했던 61장 가운데 57장에서 일부 판독이 놓친 섹터를 되찾았다.

## 읽지 못한 섹터를 표결에서 빼기

Apple II 디스크를 읽을 때 쓰는 ADT Pro는 실패한 섹터를 256바이트의 0으로 채운다. 빈 섹터도 같은 모습일 수 있다. 그래서 같은 위치에서 반복 패턴만 나온 판독을 제외하고 나머지를 비교한다. 다섯 번 읽어 두 번 실패했다면 세 판독만 표결에 참여한다. 값이 갈린 바이트는 가장 많이 나온 값을 쓰고 위치를 남긴다.

합치기 전에 같은 물리 디스크를 읽었는지 확인해야 한다. WordPerfect 작업 디스크와 AppleWorks 데이터 디스크는 목록이 비슷해 처음 검사에서 같은 그룹에 들어갔다. 둘을 합치자 이미지가 손상됐다. 그래서 후보를 찾은 뒤 디스크 내용 전체를 다시 대조한다. 복제 방지 때문에 부팅 트랙만 읽힌 이미지처럼 내용이 거의 없으면 따로 검사한다.

## 복구 결과와 남은 섹터

재판독이 충분했던 61장에는 판독 기록 560개가 있었다. 그중 57장에서 일부 판독이 놓친 섹터를 다른 판독으로 채웠고 총 1,936개를 복구했다. 모든 판독이 채움 패턴이면 파일시스템에서 해당 섹터의 용도를 확인한다. 파일이 쓰는 자리면 복구 불가로, 빈 공간이면 빈 섹터로 분류한다. 파일시스템이 없으면 두 경우를 구분할 수 없다.
