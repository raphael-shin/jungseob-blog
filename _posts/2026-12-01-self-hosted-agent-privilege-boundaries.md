---
layout: post
title: 홈 서버 에이전트의 권한 나누기
date: 2026-12-01 23:06:00 +0900
created: '2026-12-01T23:06:00+09:00'
source: https://kudmitry.com/articles/self-hosted-software-development-factory/
source_title: Self-hosted software development factory
author: jungseob
source_author: Dmitry Kudryavtsev
source_published: '2026-11-29'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 개발·배포·예약 작업의 권한을 분리했다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://kudmitry.com/articles/self-hosted-software-development-factory/cover.png
  alt: 홈 서버 개발 환경
---

## TL;DR

- 배포 비밀키를 CI에서 분리했다.
- 예약 작업의 변경은 하네스가 중개한다.

## 프로젝트와 권한을 나눠 운영하기

나는 노트북의 에이전트 작업을 집의 상시 가동 서버로 옮겼다. 프로젝트마다 가상 머신을 두고 망가져도 자동으로 다시 만들도록 구성했다. 개발 환경과 지원 서비스는 VLAN, 즉 논리적으로 분리한 네트워크에 배치했다. 필요한 연결만 허용하고 외부 코드를 실행하는 CI 러너도 따로 격리했다. 에이전트가 개발 환경을 장악해도 서비스 관리 영역까지 접근하지 못하게 하려는 선택이었다.

코드 검사는 Forgejo에서 수행하지만 배포는 Semaphore로 옮겼다. 배포 키를 CI에 보관하면 에이전트가 워크플로를 만들어 유출할 수 있기 때문이다. Semaphore는 내가 검토한 main 브랜치의 작업을 받아 배포한다. 악성 코드가 검토를 통과해 배포되는 위험까지 없애지는 못한다. API 비밀키는 별도 프록시에 두고 가상 머신에는 저장하지 않았다. 환경 생성은 cloud-init과 Ansible을 묶은 kamino로 자동화했다.

이슈 작업은 tmux 세션으로 실행해 직접 개입할 수 있게 했다. 외부 입력을 읽는 예약 작업은 더 제한한다. sudo와 Forgejo 접근이 없는 별도 사용자로 실행하고 변경 요청은 tipoca가 확인한 뒤 대신 수행한다. 가상 머신을 버려도 지식이 남도록 짧은 기억은 AGENTS.md에, 긴 내용은 docs에 저장한다. 이제 무거운 작업을 원격 환경에 맡기고 노트북에 계속 매여 있지 않아도 된다.
