---
layout: post
title: 알프스 오두막과 집을 잇는 LoRa
date: 2026-12-07 23:04:01 +0900
created: '2026-12-07T23:04:01+09:00'
source: https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/
source_title: 'No Internet, No Problem: LoRa for an Off-Grid Alpine Hut'
author: jungseob
source_author: Jakob Maier
source_published: '2026-12-06'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 지형으로 가시선을 확인하고 창가에서 무선 연결을 시험했다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://www.jakobmaier.at/blob/media/esp32-lora/IMG_5834.webp
  alt: 알프스 오두막 LoRa 시험
---

## TL;DR

- 약 3km 떨어진 오두막과 집 사이에 가시선이 있는지 지형 데이터로 확인했다.
- 창가에서 LoRa 시험 신호를 받았다. 센서 연결과 상시 전원 설치가 다음 단계다.

## 인터넷이 없는 오두막에서 집까지

알프스의 가족 오두막은 태양광으로 전기를 얻고 인터넷이 없다. 온도와 발전량, 배터리 상태를 대시보드에서 보려면 측정값을 밖으로 보내야 한다. 부모님 집까지는 직선으로 약 3km다. 지형의 높이를 담은 데이터와 파이썬 스크립트로 두 지점 사이에 지형이 시야를 가리는 곳이 없는지 확인했다.

작은 데이터를 멀리 보내는 저전력 무선 방식인 LoRa를 골랐다. 제조사가 약 3km까지 통신할 수 있다고 설명한 868MHz 모듈을 ESP32와 연결했다. 센서가 붙으면 오두막 안에서는 ESP-NOW로 값을 모으고 집까지 LoRa로 넘길 계획이다. 집의 수신기는 Wi-Fi로 MQTT 서버에 값을 보내 대시보드에서 볼 수 있게 한다.

## 창가에서 연결을 시험하다

두 장치가 5분마다 시험 신호를 주고받도록 했다. 오두막에서 보조 배터리를 연결하자 곧바로 신호가 들어왔다. 집 쪽과 두 지점 사이에 짙은 구름이 낀 날이었다. 바깥 높은 곳에 안테나가 필요할 줄 알았지만 가시선 방향의 실내 창가에 두고도 수신했다. 이번에 확인한 것은 시험 신호의 수신이다. 실제 센서를 연결하고 상시 전원을 마련하는 일이 남았다.
