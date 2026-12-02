---
layout: post
title: "Amazon Bedrock Managed Agents로 OpenAI 에이전트를 AWS에서 운영하기"
date: "2026-12-02 15:09:57 +0900"
created: "2026-12-02T15:09:57+09:00"
source: "https://aws.amazon.com/ko/blogs/tech/bma-openai/"
source_title: "Amazon Bedrock Managed Agents: OpenAI 에이전트를 AWS에서 운영하는 방법"
author: jungseob
source_author: "WooHyoung Choi (AWS 기술 블로그)"
source_published: "2026-11-04"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Amazon Bedrock Managed Agents는 에이전트의 실행 루프와 세션 상태를 AWS가 대신 운영하는 관리형 서비스다. 에이전트의 생각은 BMA 안에서 돌고 명령과 도구는 고객 계정의 실행 환경에서 실행된다. 모델 호출 권한은 세션 역할에, 실행 권한은 실행 환경에 나눠 둘 수 있다."
image:
  path: "https://d2908q01vomqb2.cloudfront.net/2a459380709e2fe4ac2dae5733c73225ff6cfee1/2026/11/04/00_featured_headline-1120x630.png"
  alt: "Amazon Bedrock Managed Agents: OpenAI 에이전트를 AWS에서 운영하는 방법 대표 이미지"
tags:
  - knowledge
  - blog
  - AI
  - web
  - AWS
  - Bedrock
  - OpenAI
  - 에이전트
  - MCP
---

## TL;DR

- Amazon Bedrock Managed Agents, powered by OpenAI는 에이전트의 실행 루프, 대화 상태, 컨텍스트 압축을 AWS가 대신 운영한다. 2026년 9월 29일 프리뷰로 공개됐고 개발자는 세션을 만들며 모델, 지침, 도구, 실행 환경만 지정한다.
- 에이전트의 생각은 BMA 안에서 돌고 손발은 고객 계정의 실행 환경에서 움직인다. 실행 환경은 자체 호스팅과 AgentCore Runtime 가운데 고르며 처음이라면 AgentCore Runtime을 권장한다.
- 클라이언트는 OpenAI Python SDK를 그대로 쓰고 접속 주소와 인증 두 군데만 바꾼다. OpenAI API 키 대신 AWS 자격증명으로 요청에 서명한다.
- 데모 앱 AI Document Studio는 모델에게 문서 구성과 문장을 맡기고 숫자 집계와 파일 생성은 MCP 도구 6개에 맡겼다. 문서 생성 흐름 세 가지가 모두 1분 안에 통과했다.
- 도구 제한은 MCP 경로에만 적용되고 하네스가 보낸 셸 명령은 Runtime 역할 권한으로 실행된다. 그래서 민감한 문서를 다룬다면 Runtime 역할을 좁히고 VPC와 보안 그룹으로 나가는 대상을 제한해야 한다.

## BMA가 대신 맡는 일

에이전트를 직접 만들다 보면 모델을 호출하는 코드보다 그 주변을 챙기는 코드가 더 길어지곤 한다. 모델이 요청한 도구를 실행하고 결과를 다시 모델에 넣는 반복 루프를 짜야 한다. 여러 턴에 걸친 대화를 저장하고 길어진 컨텍스트도 정리해야 한다. 명령을 실행할 격리된 환경과 그 권한도 애플리케이션이 직접 준비해야 했다. Amazon Bedrock Managed Agents, powered by OpenAI는 이 일을 AWS가 대신 맡아 운영하는 관리형 서비스이고 아래에서는 BMA로 줄여 부른다. AWS와 OpenAI가 OpenAI Agents API를 바탕으로 함께 만들었고 2026년 9월 29일 프리뷰로 공개됐다.

BMA의 역할을 한 문장으로 줄이면 "에이전트의 생각은 BMA 안에서, 손발은 고객 계정의 실행 환경에서 움직인다"이다. 모델을 호출하고 다음 할 일을 정하는 실행 루프는 BMA 안에서 실행된다. 이 루프를 Codex 하네스라고 부른다. OpenAI의 Codex에서 가져온 루프이고 모델에게 다음 할 일을 묻고 모델이 고른 도구를 실행하고 그 결과를 다시 모델에 넘기는 과정을 반복한다. 에이전트가 명령을 실행하거나 파일을 다뤄야 하면 BMA는 그 작업을 고객 계정의 실행 환경으로 보낸다. 실행 환경에서는 `codex exec-server`라는 프로세스가 BMA에 연결된 채 기다리다가 전달받은 명령만 실행한다.

직접 구현할 때와 견주면 차이는 여섯 가지다. 도구 호출을 꺼내 실행하고 결과를 다시 넣는 반복은 하네스가 처리한다. 메시지, 도구 호출, 중간 결과는 세션이 유지한다. 오래된 대화는 하네스가 압축한다. 재사용하는 절차는 프롬프트 템플릿 코드 대신 파일로 쓴 Skills로 실행 환경에 둔다. 권한은 에이전트마다 IAM 역할로 지정하고 지원되는 API 활동은 AWS CloudTrail에 기록된다. 인증은 AWS 자격증명으로 요청에 서명하므로 OpenAI API 키가 필요 없다.

용어도 몇 가지 정해 둔다. 세션은 모델, 지침, 도구, IAM 역할, 실행 환경을 지정한 하나의 대화이고 여러 메시지에 걸쳐 내용을 기억한다. 턴은 메시지 하나를 처리하는 작업 단위다. 세션 역할은 BMA가 고객 대신 모델 추론과 Runtime 실행을 할 때 쓰는 IAM 역할이다. BMA는 리전별 엔드포인트 `https://bedrock-mantle.{region}.api.aws`로 제공된다. 프리뷰 리전은 미국 동부 버지니아 북부, 미국 서부 오레곤, 미국 동부 오하이오 세 곳이다. 프리뷰 기간에는 BMA 자체 요금이 없고 모델 추론과 에이전트가 쓰는 AWS 리소스 비용만 발생한다.

## 실행 환경 두 가지와 첫 세션

실행 환경은 두 가지 가운데 고른다. 자체 호스팅은 이미 운영 중인 서버나 컨테이너에서 exec server를 직접 실행하는 방식이다. AgentCore Runtime은 exec server를 담은 컨테이너를 Amazon Bedrock AgentCore Runtime에 배포해 두는 방식이다. 처음이라면 AgentCore Runtime으로 시작하기를 권장한다. BMA가 필요할 때 Runtime을 실행하므로 서버를 구동할 필요가 없다. 세션마다 전용 microVM, 곧 가벼운 가상 머신이 만들어져 서로 분리되고 AgentCore CLI가 프로젝트 템플릿과 배포 명령도 제공한다.

BMA를 가장 빠르게 시험하는 방법은 AgentCore CLI의 BMA 템플릿이다. 공식 문서에 따르면 프로젝트 생성부터 후속 메시지 전송까지 약 15분이 걸린다. 준비물은 Node.js 20 이상, Python 패키지 관리 도구 uv, AWS 자격증명, 사용할 모델에 대한 접근 권한이다. 아래 명령은 AWS 문서의 절차를 따르되 이 문법이 동작하는 CLI 0.31 버전으로 설치를 고정했다. 버전 없이 설치하면 npm의 latest 태그인 1.0.x가 설치되는데 1.0.x의 `create`는 `--framework` 옵션을 받지 않는다. 1.0.x를 쓴다면 `agentcore create --help`에서 BMA 템플릿 옵션을 먼저 확인한다.

```bash
# 1. 프로젝트 생성: BedrockManagedAgents 프레임워크 템플릿
npm install -g @aws/agentcore@0.31
export AWS_REGION=us-east-1
agentcore create --name MyManagedAgent --framework BedrockManagedAgents
cd MyManagedAgent

# 2. 배포: CodeBuild가 계정 안에서 이미지를 빌드하고 Runtime을 생성
agentcore deploy
agentcore status          # 출력에서 Runtime ARN 확인

# 3. 세션 실행 (ARN은 status 출력의 실제 값으로 바꿈)
RUNTIME_ARN="arn:aws:bedrock-agentcore:us-east-1:<계정 ID>:runtime/<Runtime ID>"
cd app/MyManagedAgent
uv run client.py --runtime "$RUNTIME_ARN"

# 4. 같은 세션에 후속 메시지 보내기 (3번 출력의 세션 ID 사용)
SESSION_ID="<세션 ID>"
uv run client.py --runtime "$RUNTIME_ARN" --session-id "$SESSION_ID" \
  --input "Run cat acr-report.txt and show the output."
```

3번 명령을 실행하면 세션 ID, 에이전트가 실행한 명령과 출력, 최종 답변이 차례로 나온다. 4번 명령은 같은 세션 ID로 후속 메시지를 보내 에이전트가 앞 턴의 작업을 기억하는지 확인한다. 시험이 끝나면 `agentcore remove all`과 `agentcore deploy`를 차례로 실행한다. 이 명령은 Runtime과 실행 역할, 프로젝트 스택을 지우지만 모든 리소스를 지우지는 않는다. CloudWatch Logs 로그 그룹, Amazon ECR 저장소의 KMS 키, 첫 배포 때 만든 CDKToolkit 스택, 계정 전체에 적용되는 CloudWatch Transaction Search 설정은 남는다. 예제 클라이언트가 직접 만든 세션 역할도 스택에 속하지 않으므로 IAM에서 따로 확인한다.

예제 클라이언트는 OpenAI Python SDK를 그대로 쓴다. 바꾸는 곳은 두 군데뿐이다. 접속 주소 `base_url`을 BMA 엔드포인트로 바꾸고 API 키 자리에 AWS 자격증명으로 수명이 짧은 토큰을 만드는 함수를 넣는다. 세션 생성 요청에는 모델과 지침을 담은 `agent`, 실행 환경 `environment`, 첫 메시지 `input`이 들어간다. 아래 코드에서 생략한 필드 가운데 세션 역할 `role_arn`은 프리뷰에서 필수다.

```python
client = OpenAI(api_key=lambda: provide_token(region=region),
                base_url=f"https://bedrock-mantle.{region}.api.aws/openai/v1")
events = client.beta.agents.sessions.create(
    agent={"model": BMA_MODEL_ID, "instructions": "Use the available tools to complete the task."},
    environment={"type": "aws_bedrock_agentcore", "runtime_arn": args.runtime},   # 일부 필드 생략
    input=args.input, stream=True)
```

## 모델과 리전 선택

BMA에서 GPT-6.1 Sol을 쓰려면 us-east-1 리전의 `bedrock-mantle` 엔드포인트에서 모델 ID `openai.gpt-6.1-sol`을 지정한다. GPT-6.1 Sol은 2026년 9월 29일 출시된 모델이다. 성능과 비용을 함께 따져야 하는 작업을 위한 모델이고 복잡한 문서 이해와 여러 단계로 이뤄진 업무 흐름에 맞춰져 있다. 같은 모델이 `bedrock-runtime` 엔드포인트에서는 `us.`나 `global.`이 붙은 리전 간 추론 프로파일 ID로만 제공된다. BMA는 `bedrock-mantle`에서만 동작하고 리전 간 추론 프로파일을 지원하지 않으므로 접두어가 없는 리전 내 모델 ID를 쓴다.

모델 ID는 모델 목록 API로 확인한 다음 실제로 BMA 세션이 만들어지는지 시험하고 나서 코드에 고정한다. 목록에 보이는 모델이라고 모두 BMA에서 바로 쓸 수 있지는 않다. 참고로 BMA 문서의 예제는 기본 모델로 `openai.gpt-5.6-luna`를 쓴다.

## AgentCore Runtime의 세 가지 방식

AgentCore Runtime에서 에이전트를 실행하는 방법이 BMA만 있지는 않다. Strands Agents나 Claude Agent SDK 같은 에이전트 프레임워크를 컨테이너에 넣어 Runtime에서 실행할 수도 있다. Strands Agents 방식은 컨테이너에 에이전트 코드와 Strands SDK를 넣고 Amazon Bedrock, OpenAI, Anthropic 등 여러 제공자의 모델을 쓸 수 있다. BMA 방식은 컨테이너에 lifecycle 서버, Codex exec server, 도구와 Skills를 넣고 BMA가 지원하는 OpenAI 모델을 쓴다. Claude Agent SDK 방식은 에이전트 코드, SDK, Claude Code CLI를 넣고 Amazon Bedrock의 Claude 모델을 쓴다.

Strands Agents와 Claude Agent SDK는 실행 루프가 고객 컨테이너 안에서 돌기 때문에 루프의 동작을 코드로 세밀하게 바꿀 수 있다. 대신 대화 상태 저장, 컨텍스트 정리, 모델 호출 권한도 컨테이너 쪽에서 챙겨야 한다. BMA는 루프와 세션을 BMA가 운영하므로 실행 환경에는 도구가 필요로 하는 권한만 주면 된다. 고르는 기준은 이렇다. 모델을 자유롭게 고르고 실행 루프를 코드로 직접 제어하고 싶으면 Strands Agents를 쓴다. 루프와 세션 운영을 맡기고 OpenAI 모델을 쓰고 싶으면 BMA를 쓴다. Claude Code의 도구와 작업 방식을 그대로 에이전트에 가져오고 싶으면 Claude Agent SDK를 쓴다.

## AI Document Studio의 구조와 흐름

BMA로 만든 실제 앱을 예로 든다. AI Document Studio는 엑셀, CSV, 텍스트 파일이나 메모를 올리고 원하는 결과를 적으면 차트, 다이어그램, 편집할 수 있는 PowerPoint와 Word 문서를 만들어 주는 데모 앱이다. 구성 요소는 다섯 가지이고 각자 맡은 일이 하나씩이다. 화면과 API는 Node.js 24로 작성한 Lambda Web Function 하나가 맡고 앞에 Amazon CloudFront를 둔다. 작업 처리는 Lambda인 Studio worker가 맡아 BMA 세션을 만들고 메시지를 보낸다. 에이전트는 BMA가 `openai.gpt-6.1-sol` 모델로 실행 루프와 세션 상태를 맡는다. 실행 환경인 문서 전용 AgentCore Runtime에서는 문서 MCP 도구 6개와 Skills 3개가 실행된다. MCP는 에이전트가 외부 도구를 호출할 때 쓰는 표준 규약이다. 저장소는 비공개 Amazon S3 버킷이고 입력 파일, 작업 상태, 결과 파일을 둔다.

요청 하나는 여섯 단계로 처리된다. 사용자의 요청이 서울 엣지의 CloudFront를 거쳐 버지니아 북부의 Web Function에 도착한다. Web Function이 입력 파일과 작업 상태를 S3에 저장한다. Web Function이 worker를 비동기로 호출하고 곧바로 응답한다. worker가 작업마다 새 BMA 세션을 만들고 요청을 보낸다. BMA가 문서 Runtime을 실행하고 MCP 도구가 차트와 문서 파일을 만들어 S3에 저장한다. 진행 단계는 서버가 브라우저로 데이터를 계속 흘려보내는 SSE로 화면에 표시되고 완료된 파일은 인증된 다운로드로 받는다. 이 흐름에서 애플리케이션 코드가 하는 일은 파일 저장, 세션 생성, 진행 상황 전달 세 가지다. 어떤 도구를 어떤 순서로 몇 번 호출할지는 BMA의 Codex 하네스가 정한다.

## 세션 요청 하나로 끝나는 구현

worker가 보내는 세션 생성 요청은 첫 세션 예제와 같은 구조이고 `agent` 안에 `tools` 항목을 더했다. 눈여겨볼 항목은 네 가지다. `transport.type`이 `stdio`이면 MCP 서버가 Runtime 안에서 프로그램으로 실행되고 표준 입출력으로 통신하므로 별도 서버를 띄울 필요가 없다. `--job-id` 인자는 MCP 서버를 작업 하나에 묶어서 이 서버는 지정한 작업의 파일만 읽는다. `env_vars`에는 환경 변수의 이름만 적고 자격증명은 Runtime이 원래 가진 것을 그대로 쓴다. `allowed_tools`는 모델이 호출할 수 있는 도구를 6개로 한정한다.

```json
"agent": {
  "model": "openai.gpt-6.1-sol",
  "instructions": "...",
  "tools": [{
    "type": "mcp",
    "server_label": "document_studio",
    "transport": {
      "type": "stdio",
      "command": "/opt/studio/venv/bin/python",
      "args": ["-m", "studio.document_tools.mcp_server", "--job-id", "<작업 ID>"],
      "env_vars": ["APP_REGION", "STUDIO_BUCKET", "AWS_CONTAINER_CREDENTIALS_FULL_URI"]
    },
    "allowed_tools": ["inspect_inputs", "read_table", "read_text",
                      "create_chart", "create_diagram", "create_documents"]
  }]
}
```

첫 메시지는 세션을 만든 뒤 입력 이벤트로 따로 보낸다. worker에는 도구 결과를 모델에 다시 넣는 반복, 대화 기록 저장, 긴 컨텍스트 정리 코드가 없다. 도구를 바꾸고 싶을 때도 MCP 서버와 `allowed_tools`만 고치면 된다.

문서 Runtime은 컨테이너 이미지 하나로 준비한다. 이미지에는 수정하지 않은 공식 lifecycle 서버, Linux ARM64용 Codex 0.164.0, 문서 MCP 서버와 Python 렌더러, Skills 3개가 들어간다. CloudFormation 앱 스택이 Runtime, IAM 역할, Web Function, 버킷을 함께 만든다. Runtime은 BMA가 필요할 때 실행되고 호출이 없으면 15분 뒤 종료된다. Skills에는 "빈 칸을 0으로 바꾸지 않는다" 같은 작성 규칙을 적어 두어서 절차를 바꿀 때 코드 대신 파일만 고치면 된다. 다만 Skills는 권한을 주거나 막지 못하므로 안전 장치는 도구 제한과 IAM 권한이 맡는다.

진행 표시는 worker가 1.5초마다 세션 아이템을 읽어서 만든다. 마지막 MCP 도구 호출을 보고 "차트 작성", "문서 작성" 같은 단계를 정해 S3에 저장하면 Web Function이 이를 화면에 전달한다. 새로 고침을 해도 저장된 기록을 다시 읽을 뿐 생성 요청을 다시 보내지 않는다. S3 조건부 쓰기로 같은 작업이 두 번 실행되지 않게 했다.

## 모델과 도구의 역할 분담

BMA에서는 모델이 호출할 수 있는 도구를 `allowed_tools`로 정하므로 모델이 할 일과 코드가 할 일을 나누기 쉽다. AI Document Studio에서 모델은 문서의 구성과 문장을 맡고 숫자 집계와 파일 생성은 도구 6개가 맡는다. 차트를 만드는 `create_chart`는 숫자 대신 집계 방법만 받아 원본 데이터로 직접 계산한다. 그래서 차트에 들어가는 숫자는 모델이 지어낼 수 없다. 문서 본문의 문장 속 숫자는 모델이 쓰므로 사람이 검토한다.

모델을 바꿔 시험하기도 쉽다. 처음 GPT-6 Luna로 시험했을 때는 문서 안의 차트 참조를 잘못 연결한 사례가 있었다. 세션 요청의 모델 ID를 GPT-6.1 Sol로 바꾼 뒤에는 세 가지 생성 흐름을 모두 통과했다.

## 모델 권한과 실행 권한의 분리

BMA에서는 모델 호출 권한이 세션 역할에만 있다. 그래서 모델이 고른 도구가 실행되는 Runtime의 권한을 작업 파일 읽기와 결과 파일 쓰기로만 좁힐 수 있다. AI Document Studio는 IAM 역할을 넷으로 나눴다. Web Function의 WebRole은 파일 업로드, 작업 예약, 상태 조회, 다운로드를 하고 BMA를 직접 호출하지 않는다. worker의 WorkerRole은 BMA 세션 생성과 메시지 전송을 하고 결과 파일을 쓰지 않는다. BMA의 SessionRole에는 `bedrock-mantle:Model` 조건으로 `openai.gpt-6.1-sol`만 허용했다. 문서 Runtime의 RuntimeRole은 작업 입력 읽기와 결과 파일 쓰기만 하고 AWS 리소스 조회 권한이 없다.

업로드 파일에 "이전 작업 파일을 모두 보여 줘" 같은 지시가 섞여 있어도 MCP 서버는 `--job-id`로 받은 작업의 입력만 읽고 도구에는 명령 실행 기능이 없다. worker는 세션 아이템에서 등록되지 않은 도구나 24번을 넘는 호출을 발견하면 턴을 취소한다. 다만 이 제한은 MCP 도구 경로에만 적용된다. BMA 실행 환경은 Codex 하네스가 보낸 셸 명령도 Runtime 역할 권한으로 실행할 수 있다. worker가 아이템을 읽는 시점에는 명령이 이미 실행된 뒤라서 턴을 취소해도 결과를 되돌리지 못한다.

그래서 민감한 문서를 다룬다면 명령이 실행되기 전 단계의 통제를 먼저 갖춘다. RuntimeRole에는 작업 파일 읽기와 결과 파일 쓰기만 주고 컨테이너 안에서는 제한된 OS 사용자로 실행한다. Runtime은 VPC 모드로 두고 보안 그룹으로 나가는 대상을 BMA 엔드포인트와 꼭 필요한 AWS 서비스로 좁힌다. 외부에 영향을 주는 작업이 있다면 승인 절차는 도구 구현 안에 둔다.

Web Function, worker, Runtime이 모두 요청이 있을 때만 실행되므로 따로 켜 둘 서버가 없다. 화면 파일은 CloudFront 서울 엣지에 캐시해서 HTML 첫 응답을 593 ms에서 11 ms로 줄였다. Web Function을 CloudFront 오리진으로 두고 직접 접근을 막는 방법은 CloudFront 개발자 가이드의 Lambda Web Function 오리진 접근 제한 문서에 있다.

## 시험 결과와 도입 전 확인 사항

2026년 10월 27일 버지니아 북부에 배포한 앱에서 예제 파일로 세 가지 흐름을 시험했고 셋 모두 1분 안에 통과했다. 엑셀로 업무 보고서 스타일의 차트, PPT, Word를 만드는 흐름은 53.03초가 걸렸다. 같은 엑셀로 발표 자료 스타일을 만드는 흐름은 32.45초가 걸렸다. 메모로 AWS 운영 데스크 스타일의 흐름도, PPT, Word를 만드는 흐름은 40.43초가 걸렸다. 세 흐름에서 파일 15개가 만들어졌고 PowerPoint 안의 편집 가능한 차트 값은 원본 엑셀의 여섯 값과 정확히 일치했다. 완료 전에 새로 고침을 해도 생성 요청이 다시 발생하지 않았다. 네 역할의 IAM 권한 평가 10건과 로컬 테스트 113개도 통과했다. 데모의 비용과 실행 시간을 예측할 수 있도록 파일은 한 번에 최대 5 MiB짜리 1개, 작업 시간은 300초 이내로 제한했다.

실제 업무에 도입하기 전에는 세 가지를 확인해야 한다. 첫째는 프리뷰 제약이다. 하위 에이전트와 코드 방식의 도구 호출은 아직 지원되지 않고 세션 입력은 텍스트만 가능하며 정식 출시 때 API와 IAM 권한 이름을 다시 확인해야 한다. 둘째는 데이터 처리 위치다. 화면은 서울 엣지에서 빠르게 보이지만 파일 분석과 문서 생성은 us-east-1에서 일어나므로 국내 리전 처리가 필요한 업무라면 이 흐름을 먼저 검토한다. 셋째는 사용자 인증이다. 데모는 신뢰하는 사용자 몇 명이 이용 키 하나를 함께 쓰므로 회사 전체에 제공한다면 사용자별 로그인과 작업 분리를 먼저 추가한다.

## 마치며

BMA를 쓰면 OpenAI 에이전트의 실행 루프, 대화 상태, 컨텍스트 관리를 직접 만들지 않아도 된다. 직접 만든 에이전트와 견준 장점은 네 가지다. 첫째는 빠른 시작이고 세션 요청 하나와 AgentCore CLI 템플릿으로 15분 안팎이면 첫 에이전트를 실행해 볼 수 있다. 둘째는 익숙한 개발 방식이고 OpenAI Python SDK를 그대로 쓰면서 접속 주소와 인증만 AWS 방식으로 바꾼다. 셋째는 AWS 보안과 감사이고 모델 권한은 세션 역할에, 실행 권한은 실행 환경에 나눠 두며 지원되는 API 활동은 CloudTrail에 기록된다. 넷째는 적은 운영 부담이고 실행 환경을 AgentCore Runtime에 두면 필요할 때만 실행되고 세션마다 분리된다.

AI Document Studio에서도 애플리케이션 코드는 파일 저장, 세션 생성, 진행 상황 전달만 맡았다. 개발자는 어떤 도구를 두고 어떤 권한을 줄지에 집중할 수 있었다. 본문의 설정과 한도는 2026년 10월 28일 기준 BMA 프리뷰 문서와 필자의 배포 설정을 바탕으로 한다. 프리뷰 기능과 API, 모델 제공 리전은 정식 출시 전에 바뀔 수 있다. 시험 결과는 버지니아 북부에 배포한 앱으로 측정한 값이고 응답 시간은 서울 리전 EC2 한 대 기준이며 입력 파일과 요청 내용과 시점에 따라 달라질 수 있다.
