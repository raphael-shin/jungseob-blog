---
layout: post
title: "RSS는 여전히 통한다, 리더와 도구와 표준 152개를 모은 RSS Universe"
date: "2026-12-06 11:44:58 +0900"
created: "2026-12-06T11:44:58+09:00"
source: "https://toolbox.rss.here.now/"
source_title: "The RSS Universe — Readers, Tools & Standards"
author: jungseob
source_author: "The RSS Universe (독립 운영 디렉터리)"
source_published: "2026-12-05"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "RSS Universe는 RSS 리더, 피드 생성기, 모니터링 도구, 디렉터리, 표준을 모은 살아 있는 목록이다. 2026년 12월 5일 기준 앱과 도구 152개를 14개 범주로 나누고 짧은 설명과 가격 메모와 링크를 붙였다. 순위가 아니라 실용 색인이다."
image:
  path: "https://here.now/og/proud-hollow-p79v.jpg"
  alt: "The RSS Universe 첫 화면"
tags:
  - knowledge
  - blog
  - AI
  - web
  - RSS
  - 도구
  - 오픈소스
  - 생산성
---

## TL;DR

- RSS Universe는 RSS 리더, 피드 생성기, 모니터링 도구, 디렉터리, 표준을 계속 갱신하는 목록이다. 2026년 12월 5일 기준 앱과 도구 152개를 14개 범주에 담았고 모든 링크가 살아 있는지 확인했다.
- 리더는 세 갈래다. 설치 없이 브라우저에서 읽는 호스팅형이 21개, 직접 돌리는 자체 호스팅형이 17개, 데스크톱과 모바일 앱이 31개다.
- 피드가 없는 곳에서 피드를 만드는 도구가 한 축이다. RSSHub는 5,000개 넘는 인스턴스로 수백 개 플랫폼을 피드로 바꾸고 Kill the Newsletter!는 뉴스레터를 Atom 피드로 바꾼다.
- 피드는 읽는 데서 끝나지 않는다. 페이지 변경 감시, 이메일 발송, 소셜 자동 게시, Mastodon 연동까지 피드를 입력으로 쓰는 도구가 범주마다 있다.
- 바탕에는 열린 표준이 있다. RSS 2.0, Atom, JSON Feed, 구독 목록을 옮기는 OPML, 실시간 푸시를 위한 WebSub, 팟캐스트를 확장하는 Podcasting 2.0이다.

## 실용 색인

RSS는 여전히 통한다. RSS Universe는 지금 나와 있는 것을 모은 목록이다. RSS 리더, 피드 생성기, 모니터링 도구, 디렉터리, 표준을 계속 갱신하며 싣는다. 항목마다 짧은 설명과 가격 메모와 직접 링크가 붙어 쓸 만한 것을 찾도록 돕는다. 2026년 12월 5일 갱신 기준으로 앱과 도구가 152개이고 범주가 14개이며 모든 링크가 살아 있는지 확인했다. 독립적으로 운영하는 살아 있는 디렉터리다. 순위가 아니라 실용 색인이고 모든 항목은 자리를 얻을 만해서 실렸다. 12월 5일 갱신에서 새로 들어온 것은 iPhone용 리더 Lede 하나다. RSS는 사용자의 데이터를 한 번도 팔지 않은 가장 오래된 소셜 네트워크다.

## 리더 세 갈래

웹과 호스팅형 리더는 설치할 것 없이 브라우저에서 읽고 어디서나 동기화한다. 21개가 실렸다. Feedly는 가장 큰 호스팅형 리더이고 깔끔하고 빠르며 모니터링과 조사를 돕는 AI가 붙어 있다. 무료로 100개 소스까지 쓴다. Inoreader는 파워 유저의 선택이다. 규칙, 키워드 알림, 전체 본문 검색, 뉴스레터를 RSS로 바꾸는 기능이 있고 무료로 150개 소스까지 쓴다. NewsBlur는 학습 필터로 피드를 길들이고 글을 공유하는 소셜 층이 있다. Feedbin은 빠르고 차분한 유료 리더이고 월 5달러다. 뉴스레터를 RSS로 바꾸는 이메일 주소도 만들어 준다. The Old Reader는 Google Reader의 정신적 후계자다. Readwise Reader는 나중에 읽기와 RSS를 한 앱에 담고 하이라이트와 검색과 AI 메모를 얹었다. 2026년 8월에 나온 Birchfeed는 Google Reader, FreshRSS, Fever 방식을 모두 말하는 동기화 서비스라서 쓰던 앱이 그대로 돈다. SereneReader는 일부러 빼는 리더다. 광고 AI 요약, 알고리즘 추천, 추적 픽셀이 없다.

자체 호스팅 리더는 17개다. Miniflux는 미니멀리스트의 꿈이다. Go 바이너리 하나와 PostgreSQL로 돌고 텍스트 중심 화면에 모바일 클라이언트를 위한 Fever와 Google Reader API를 갖췄다. 메모리는 100MB쯤 쓴다. FreshRSS는 가장 인기 있는 PHP 자체 호스팅 리더이고 범주, 태그, 필터, 통계, 웹훅, 확장을 지원한다. Tiny Tiny RSS는 플러그인 체계를 갖춘 베테랑이다. Yarr는 바이너리 하나에 SQLite를 내장했다. Fusion은 Yarr의 더 젊은 형제이고 AI 기능을 일부러 하나도 싣지 않는다. 2026년에 나온 FeedFerret은 규칙 엔진, 웹훅, ntfy와 Telegram 알림을 갖춘 다중 사용자 리더다. Hotaru는 항목마다 신호와 사실과 과장을 점수로 매긴다.

데스크톱과 모바일 리더가 31개로 가장 많다. NetNewsWire는 Mac과 iOS의 무료 리더 가운데 표준이다. iCloud로 동기화하거나 Feedbin, Feedly, Inoreader, FreshRSS에 연결한다. Reeder는 Mac과 iOS의 디자인 기준이고 새 타임라인형 앱은 RSS를 팟캐스트, YouTube, Mastodon, Bluesky와 한 흐름에 섞는다. Android에는 Material You 디자인의 Read You, 기기 안에서만 도는 Feeder, 작고 친근한 Capy Reader가 있다. Linux에는 GNOME용 NewsFlash와 KDE의 Akregator가 있다. Newsboat는 터미널 리더다. Fluent Reader는 Windows, macOS, Linux에서 도는 리더다. 이메일 클라이언트 Thunderbird에도 피드 기능이 들어 있다. 새로 나온 Current는 읽지 않은 개수 대신 강처럼 흐르는 화면을 쓰고 소스마다 다른 속도로 글이 낡는다. Slow Feeds는 구독을 게시 빈도로 정렬해 조용한 블로그가 묻히지 않게 한다.

팟캐스트 리더는 5개다. AntennaPod는 계정 없이 쓰는 완전히 열린 Android 팟캐스트 플레이어다. Podverse와 gPodder도 오픈소스다.

## 피드를 만들고 바꾸는 도구

피드 생성과 변환 도구는 15개다. RSSHub는 세계에서 가장 큰 RSS 네트워크이고 5,000개 넘는 인스턴스가 수백 개 플랫폼을 피드로 바꾼다. RSS-Bridge는 피드가 없는 사이트의 피드를 만드는 PHP 도구이고 YouTube, Mastodon, Telegram, Reddit 등 400개 넘는 브리지가 있다. RSS.app과 FetchRSS는 상용 생성기다. FetchRSS는 페이지에서 원하는 블록을 눌러 고르면 피드 주소를 준다. Kill the Newsletter!는 이메일 주소를 하나 내주고 거기로 온 뉴스레터를 Atom 피드 항목으로 바꾼다. newsfeed.email과 emailtofeed.com도 같은 일을 한다. Mailbrew는 반대로 뉴스레터와 피드를 정해진 시간의 이메일 한 통으로 묶는다. Huginn은 감시하고 긁고 변환해 피드를 내보내는 자체 호스팅 자동화 에이전트다. snugrss는 CSS 선택자로 웹사이트를 RSS 2.0 피드로 긁는 Rust 명령줄 도구다. Pintxøs는 낚시성 제목을 중립적인 제목과 100단어 요약으로 다시 쓴다.

## 감시, 게시, 탐색

모니터링과 알림 도구는 9개다. changedetection.io는 페이지와 피드와 JSON의 변경을 지켜보고 Discord, Slack, Telegram, 이메일 등 85개 넘는 채널로 알린다. 직접 돌리거나 클라우드로 쓴다. Distill은 페이지의 어느 부분이든 지켜보는 상용 서비스다. Blogtrottr는 피드를 이메일로 보낸다. IFTTT와 Zapier는 새 피드 항목을 다른 앱의 동작으로 잇는다. dlvr.it은 피드를 일정에 맞춰 소셜 네트워크에 올린다. Feed Canary는 피드가 사라지거나 깨지면 이메일로 알리고 주소가 200을 돌려주는지만이 아니라 XML이나 JSON이 실제로 해석되는지 확인한다.

소셜 교차 게시 도구는 5개다. FeedEcho는 피드의 새 항목을 Mastodon, Bluesky, micro.blog, 이메일로 내보내는 자체 호스팅 도구다. MastoFeed는 피드를 Mastodon 계정에 곧바로 잇는다. RSS Parrot은 방향이 반대다. 사이트를 알려 주면 새 글마다 게시하는 Mastodon 계정을 만든다. Micro.blog는 자기 도메인에 쓰면 여러 곳으로 퍼뜨린다.

Mastodon과 페디버스 범주에는 13개가 실렸다. Mastodon의 모든 계정과 태그 페이지는 이미 RSS 피드를 낸다. 프로필 주소 끝에 .rss를 붙이면 된다. Bridgy Fed는 페디버스와 열린 웹과 Bluesky를 잇는 다리이고 피드가 있는 개인 사이트가 팔로우할 수 있는 페디버스 계정으로 나타난다. Friendica는 RSS를 일급으로 다루는 페디버스 플랫폼이다.

검색과 발견 도구는 6개다. Feedle은 블로그와 팟캐스트 검색 엔진이고 검색 하나하나가 구독할 수 있는 RSS 피드다. Feedbagel은 발행자 11,000곳과 피드 61,000개를 담은 열린 디렉터리다. Marginalia는 작고 독립적이고 흥미로운 웹을 일부러 우대하는 검색 엔진이다. 큐레이션 목록과 디렉터리도 6개가 있다. Awesome RSS는 고전적인 링크 모음이다. awesome-rss-feeds-list는 접속을 확인한 피드 2,000개 이상을 30개 범주로 나눠 OPML 파일로 준다. RSS Directory는 RSS 피드를 내는 블로그와 뉴스 사이트와 저널 48,000곳 이상을 주제별로 정리했다.

나중에 읽기 도구는 8개다. Instapaper는 원조 서비스이고 지금도 운영된다. Wallabag과 Readeck은 자체 호스팅형이다. RSS-Librarian과 Feedlynx는 저장한 글을 자기만의 피드로 바꿔 쓰던 리더로 들어오게 한다. Karakeep은 자동 태그와 전체 본문 검색을 갖춘 북마크 도구다.

## 표준과 개발 도구

표준과 형식 항목은 11개다. RSS 2.0 명세는 RSS Advisory Board가 관리하고 이 단체는 피드 검증기도 제공한다. Atom은 RFC 4287로 정의됐고 RSS보다 엄밀하게 명세된 사촌이다. JSON Feed는 같은 생각을 XML 없이 담은 형식이고 지금 버전은 1.1이다. OPML은 모든 리더가 구독 목록을 가져오고 내보낼 때 쓰는 개요 형식이라서 피드를 옮겨 다닐 수 있다. WebSub은 실시간 피드 푸시를 위한 W3C 표준이고 글이 올라오는 순간 허브가 구독자에게 알린다. Podcasting 2.0은 자막, 챕터, 후원 등을 위해 피드를 확장하는 열린 RSS 네임스페이스이고 하위 호환된다. Podcast Index는 열린 무료 팟캐스트 피드 색인이자 검색 API다. W3C Feed Validator와 JSON Feed Validator로 피드를 내보내기 전에 검증한다.

라이브러리와 개발 도구는 9개다. feedparser는 Python의 범용 피드 파서이고 표준 답이다. SimplePie는 PHP 피드 파서다. python-feedgen은 Python에서 Atom과 RSS 2.0 피드를 만든다. rss2json은 어떤 피드든 JSON으로 바꾸는 무료 API다. Feedsweep은 피드 항목 안의 HTML을 정리하는 JavaScript 라이브러리다. Feedletter는 피드나 Markdown 폴더를 이메일 뉴스레터로 바꾼다. 브라우저 확장은 5개다. RSSHub Radar는 방문한 사이트의 RSS 피드와 RSSHub 경로를 찾아 준다. iOS용 RSSBud와 Android용 RSSAid가 같은 일을 한다. Want My RSS는 Firefox에 RSS 감지를 되살린다.
