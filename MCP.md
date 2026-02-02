# Model Context Protocol (MCP)

## 목차
1. [개요](#개요)
2. [MCP란 무엇인가?](#mcp란-무엇인가)
3. [핵심 문제와 해결책](#핵심-문제와-해결책)
4. [아키텍처](#아키텍처)
5. [주요 컴포넌트](#주요-컴포넌트)
6. [통신 프로토콜](#통신-프로토콜)
7. [주요 기능](#주요-기능)
8. [사용 사례](#사용-사례)
9. [시작하기](#시작하기)
10. [참고 자료](#참고-자료)

---

## 개요

Model Context Protocol (MCP)은 2024년 11월 Anthropic에서 발표한 오픈소스 표준 프로토콜로, AI 애플리케이션과 외부 시스템을 연결하는 표준화된 방법을 제공합니다.

**공식 문서**: [modelcontextprotocol.io](https://modelcontextprotocol.io)  
**개발자**: David Soria Parra, Justin Spahr-Summers (Anthropic)  
**라이선스**: 오픈소스

---

## MCP란 무엇인가?

MCP는 AI 애플리케이션(Claude, ChatGPT 등)이 외부 시스템에 연결할 수 있도록 하는 개방형 표준입니다.

### 비유로 이해하기

> **"AI를 위한 USB-C"**
> 
> USB-C가 전자기기를 연결하는 표준화된 방법을 제공하듯이, MCP는 AI 애플리케이션을 외부 시스템에 연결하는 표준화된 방법을 제공합니다.

### 연결 가능한 대상

- **데이터 소스**: 로컬 파일, 데이터베이스, Google Drive, Slack 등
- **도구(Tools)**: 검색 엔진, 계산기, GitHub API 등
- **워크플로우**: 특화된 프롬프트, 비즈니스 로직 등

---

## 핵심 문제와 해결책

### 기존 문제점

1. **정보 사일로 (Information Silos)**
   - AI 모델이 데이터로부터 고립되어 있음
   - 레거시 시스템과의 통합 어려움

2. **N × M 문제**
   - M개의 AI 애플리케이션이 N개의 데이터 소스/도구와 연결되려면
   - M × N개의 개별 통합이 필요
   - 각각 커스텀 구현 필요

3. **비표준화된 통합**
   - 각 데이터 소스마다 별도의 커스텀 구현 필요
   - 중복된 개발 노력
   - 유지보수 부담 증가

### MCP의 해결책

MCP는 N × M 문제를 **M + N 문제**로 변환합니다:

- **M개의 AI 애플리케이션**: 각각 MCP 클라이언트만 구현
- **N개의 데이터 소스**: 각각 MCP 서버만 구현
- **총 M + N개의 구현**으로 모든 연결 가능

```
기존 방식: M × N 개의 통합
MCP 방식: M + N 개의 통합
```

---

## 아키텍처

MCP는 **Client-Host-Server** 아키텍처를 따릅니다. 이는 Language Server Protocol (LSP)에서 영감을 받았습니다.

### 전체 구조도

```
┌─────────────────────────────────────┐
│          Host Application           │
│  (Claude Desktop, Cursor, etc.)     │
│                                     │
│  ┌─────────┐  ┌─────────┐         │
│  │ Client1 │  │ Client2 │ ...     │
│  └────┬────┘  └────┬────┘         │
└───────┼────────────┼───────────────┘
        │            │
        │            │ (JSON-RPC)
        ▼            ▼
   ┌────────┐   ┌────────┐
   │Server1 │   │Server2 │
   │(GitHub)│   │(Slack) │
   └────────┘   └────────┘
```

### 통신 흐름

1. **사용자 상호작용**: 사용자가 Host 애플리케이션과 상호작용
2. **요청 처리**: Host가 LLM을 사용하여 요청 이해
3. **서버 선택**: 필요한 외부 기능 결정
4. **클라이언트 통신**: Client가 해당 Server와 통신
5. **도구 실행**: Server가 도구를 실행하고 데이터 반환
6. **응답 생성**: Host가 LLM을 통해 최종 응답 생성

---

## 주요 컴포넌트

### 1. Host (호스트)

**역할**: 사용자가 직접 상호작용하는 AI 애플리케이션

**예시**:
- Claude Desktop
- Cursor IDE
- Windsurf
- AI 채팅 인터페이스

**책임**:
- 여러 Client 인스턴스 생성 및 관리
- 보안 경계 유지
- 사용자 인터페이스 제공
- LLM과의 통합

### 2. Client (클라이언트)

**역할**: Host와 Server 간의 통신 관리

**특징**:
- 각 Client는 하나의 Server와 1:1 관계 유지
- Host 애플리케이션에 내장됨
- MCP 프로토콜과 Host 요구사항 사이의 번역 담당

**책임**:
- 프로토콜 협상
- 메시지 변환
- 세션 관리
- 에러 처리

### 3. Server (서버)

**역할**: 외부 시스템, 데이터 소스, 도구에 대한 접근 제공

**특징**:
- 로컬 또는 원격으로 실행 가능
- 특정 통합에 집중 (예: GitHub, PostgreSQL, 파일 시스템)
- 기존 기능의 경량 래퍼 역할

**제공 기능**:
- Resources (리소스): 데이터 및 콘텐츠
- Tools (도구): 실행 가능한 함수
- Prompts (프롬프트): 재사용 가능한 프롬프트 템플릿

**예시 MCP 서버**:
- `@modelcontextprotocol/server-github`: GitHub API 접근
- `@modelcontextprotocol/server-postgres`: PostgreSQL 데이터베이스
- `@modelcontextprotocol/server-filesystem`: 로컬 파일 시스템
- `@modelcontextprotocol/server-slack`: Slack 통합
- `@modelcontextprotocol/server-google-drive`: Google Drive

---

## 통신 프로토콜

### JSON-RPC 2.0

MCP는 메시지 형식으로 **JSON-RPC 2.0**을 사용합니다.

**특징**:
- 경량 및 상태 비저장 프로토콜
- 원격 프로시저 호출(RPC)을 위한 표준
- JSON을 사용하여 메시지 인코딩

### Transport Layer (전송 계층)

MCP는 다양한 전송 방법을 지원합니다:

#### 1. STDIO (Standard Input/Output)
- **용도**: 로컬 통합
- **특징**: 
  - Server가 Client와 같은 환경에서 실행
  - 프로세스 간 파이프 통신
  - 간단한 로컬 도구에 적합

```bash
# 예시: STDIO를 통한 MCP 서버 실행
npx -y @modelcontextprotocol/server-filesystem /path/to/files
```

#### 2. HTTP + SSE (Server-Sent Events)
- **용도**: 원격 연결
- **특징**:
  - HTTP를 통한 클라이언트 요청
  - SSE를 통한 서버 응답 및 스트리밍
  - 네트워크를 통한 통신 가능

```typescript
// 예시: SSE를 통한 MCP 서버 연결
const client = new MCPClient({
  transport: 'sse',
  url: 'http://localhost:8000/sse'
});
```

### Stateful Session Protocol

MCP는 **상태 유지 세션 프로토콜**을 제공합니다:

- 연결이 열려 있는 동안 컨텍스트 공유
- 요청 간 상태 유지
- 백앤드포스 상호작용 지원

---

## 주요 기능

### 1. Resources (리소스)

데이터 및 콘텐츠를 노출하는 방법입니다.

**예시**:
- 파일 내용
- 데이터베이스 레코드
- API 응답 데이터
- 문서 콘텐츠

**특징**:
- URI 기반 식별
- 읽기 전용 또는 읽기/쓰기
- 구독 가능 (변경 사항 알림)

### 2. Tools (도구)

LLM이 호출할 수 있는 실행 가능한 함수입니다.

**예시**:
- `search`: 웹 검색 수행
- `run_query`: 데이터베이스 쿼리 실행
- `create_file`: 파일 생성
- `send_message`: 메시지 전송

**특징**:
- JSON Schema로 정의된 입력/출력
- 동기 또는 비동기 실행
- 진행 상황 알림 지원

### 3. Prompts (프롬프트)

재사용 가능한 프롬프트 템플릿입니다.

**예시**:
- 코드 리뷰 템플릿
- 문서 요약 템플릿
- 버그 리포트 생성 템플릿

**특징**:
- 매개변수화 가능
- 컨텍스트 포함 가능
- 조직 전체에서 공유 가능

### 4. Sampling (샘플링)

Server가 LLM에 직접 완성 요청을 할 수 있습니다.

**사용 사례**:
- 에이전트 워크플로우
- 복잡한 의사결정
- 동적 프롬프트 생성

---

## 사용 사례

### 1. 개발 도구 통합

**시나리오**: AI 코드 에디터가 프로젝트 파일과 GitHub에 접근

```
Cursor IDE (Host)
  ↓
  ├─ MCP Client 1 → Filesystem Server → 로컬 파일 읽기/쓰기
  └─ MCP Client 2 → GitHub Server → PR 생성, 이슈 관리
```

**이점**:
- 코드 컨텍스트 이해 향상
- 자동 PR 생성
- 이슈 트래킹 통합

### 2. 엔터프라이즈 데이터 접근

**시나리오**: 기업 챗봇이 여러 데이터베이스에 접근

```
Enterprise Chatbot
  ↓
  ├─ PostgreSQL Server → 고객 데이터
  ├─ Slack Server → 팀 커뮤니케이션
  └─ Google Drive Server → 문서 및 파일
```

**이점**:
- 자연어로 데이터 분석
- 크로스 플랫폼 정보 통합
- 보안 경계 유지

### 3. 개인 AI 어시스턴트

**시나리오**: AI가 캘린더와 Notion에 접근

```
Claude Desktop
  ↓
  ├─ Google Calendar Server → 일정 관리
  └─ Notion Server → 노트 및 문서
```

**이점**:
- 개인화된 응답
- 실시간 정보 접근
- 작업 자동화

### 4. 크리에이티브 워크플로우

**시나리오**: AI가 Figma 디자인으로 웹앱 생성

```
Claude Code
  ↓
  ├─ Figma Server → 디자인 가져오기
  └─ Filesystem Server → 코드 파일 생성
```

---

## 시작하기

### 필수 조건

- **Python 3.10+** 또는 **Node.js 18+**
- **MCP 호환 클라이언트** (예: Claude Desktop)

### 1. Claude Desktop 설치

[Claude Desktop 다운로드](https://claude.ai/download)

### 2. MCP 서버 설치

#### 방법 1: 사전 빌드된 서버 사용

```bash
# npm을 통한 설치 (Node.js)
npx -y @modelcontextprotocol/server-filesystem /path/to/directory

# uv를 통한 설치 (Python)
uvx mcp-server-git --repository /path/to/repo
```

#### 방법 2: 직접 MCP 서버 구축

**Python SDK 사용**:

```python
# mcp_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server

# MCP 서버 생성
app = Server("my-server")

# 도구 정의
@app.tool()
def calculate_sum(a: int, b: int) -> int:
    """두 숫자의 합을 계산합니다."""
    return a + b

# 서버 실행
if __name__ == "__main__":
    stdio_server(app)
```

**TypeScript SDK 사용**:

```typescript
// server.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

// MCP 서버 생성
const server = new Server(
  {
    name: "my-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// 도구 정의
server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "calculate_sum") {
    const { a, b } = request.params.arguments;
    return {
      content: [
        {
          type: "text",
          text: String(a + b),
        },
      ],
    };
  }
});

// 서버 실행
const transport = new StdioServerTransport();
await server.connect(transport);
```

### 3. Claude Desktop 설정

Claude Desktop 설정 파일 수정:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`  
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Documents"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    }
  }
}
```

### 4. 서버 테스트

Claude Desktop를 재시작하고 다음과 같이 테스트:

```
사용자: "내 Documents 폴더에 있는 파일 목록을 보여줘"
Claude: [filesystem 서버를 통해 파일 목록 조회]
```

---

## Capability-Based Negotiation (기능 기반 협상)

MCP는 초기화 단계에서 클라이언트와 서버가 지원하는 기능을 명시적으로 선언하는 **기능 기반 협상** 시스템을 사용합니다.

### 주요 원칙

1. **명시적 선언**
   - 클라이언트는 샘플링 지원, 알림 처리 등의 기능 선언
   - 서버는 도구, 리소스, 프롬프트 등의 기능 선언

2. **상호 존중**
   - 양측은 세션 동안 선언된 기능을 존중해야 함
   - 선언되지 않은 기능은 사용 불가

3. **확장성**
   - 프로토콜 확장을 통해 추가 기능 협상 가능

### 예시

```json
// 클라이언트 기능 선언
{
  "capabilities": {
    "sampling": {},
    "experimental": {
      "customFeature": {}
    }
  }
}

// 서버 기능 선언
{
  "capabilities": {
    "tools": {},
    "resources": {
      "subscribe": true
    },
    "prompts": {}
  }
}
```

---

## 보안 고려사항

### 1. 서버 격리

- 각 MCP 서버는 독립적인 프로세스로 실행
- Host가 접근 제어 관리
- 서버 간 직접 통신 불가

### 2. 권한 관리

- Host가 어떤 서버를 사용할지 결정
- 세밀한 권한 제어 가능
- 사용자 승인 프로세스

### 3. 알려진 보안 이슈 (2025년 4월 기준)

- **프롬프트 인젝션**: 악의적인 입력을 통한 명령 조작
- **도구 권한 조합**: 여러 도구 조합으로 파일 유출 가능
- **Lookalike 도구**: 신뢰할 수 있는 도구를 흉내 내는 악의적 도구

> ⚠️ **주의**: 프로덕션 환경에서는 적절한 보안 검토 필요

---

## 생태계

### MCP 채택 현황

#### AI 플랫폼
- **Anthropic**: Claude Desktop (2024년 11월)
- **OpenAI**: ChatGPT Desktop, Agents SDK, Responses API (2025년 3월)
- **Google DeepMind**: Gemini 모델 지원 예정 (2025년 4월 발표)

#### 개발 도구
- **Zed**: 코드 에디터
- **Cursor**: AI 코드 에디터
- **Windsurf**: 개발 환경
- **Replit**: 온라인 IDE
- **Codeium**: AI 코딩 어시스턴트
- **Sourcegraph**: 코드 검색 및 인텔리전스

#### 기업 사용
- **Block**: 에이전트 시스템 구축
- **Apollo**: 시스템 통합

### SDK 및 도구

- **Python SDK**: `mcp` 패키지
- **TypeScript SDK**: `@modelcontextprotocol/sdk`
- **C# SDK**: 공식 SDK (Microsoft와 협력)
- **Go SDK**: 커뮤니티 구현

### MCP 레지스트리

- [MCP Registry](https://github.com/modelcontextprotocol/registry): 커뮤니티 구축 MCP 서버 중앙 저장소
- 서버 검색 및 설치 간소화
- API를 통한 프로그래밍 방식 접근

---

## 장점

### 개발자 관점

1. **재사용성**: 한 번 구축하면 모든 MCP 호환 클라이언트에서 사용
2. **표준화**: 일관된 인터페이스로 학습 곡선 감소
3. **모듈성**: 기능별로 서버 분리 가능
4. **확장성**: 새로운 서버 추가가 간편

### 사용자 관점

1. **풍부한 생태계**: 다양한 사전 구축 서버 활용
2. **일관된 경험**: 모든 MCP 앱에서 동일한 방식으로 작동
3. **보안**: 명확한 권한 경계
4. **유연성**: 다양한 AI 모델 및 공급자 간 전환 용이

---

## 제한사항

1. **컨텍스트 윈도우**: LLM의 컨텍스트 크기 제한
2. **로컬 실행**: 많은 서버가 로컬 실행 필요 (초기 단계)
3. **성숙도**: 아직 초기 단계로 생태계 발전 중
4. **보안**: 알려진 보안 이슈 존재

---

## 로드맵 및 미래

### 단기 목표
- 원격 프로덕션 MCP 서버 배포 툴킷
- Claude for Work 조직 전체 서버 지원
- 더 많은 사전 구축 서버

### 장기 비전
- AI 시스템이 도구 및 데이터셋 간 컨텍스트 유지
- 단편화된 통합을 지속 가능한 아키텍처로 대체
- 모든 AI 애플리케이션을 위한 범용 표준

---

## FAQ

### Q: MCP와 Function Calling의 차이는?

**Function Calling**:
- AI 애플리케이션이 각 도구를 직접 구현
- 도구마다 커스텀 통합 필요
- 재사용성 낮음

**MCP**:
- 표준화된 프로토콜을 통해 도구 노출
- 한 번 구축하면 모든 클라이언트에서 사용
- 높은 재사용성

### Q: MCP는 REST API와 어떻게 다른가?

**REST API**:
- HTTP 기반 요청/응답
- 상태 비저장
- 범용 웹 서비스

**MCP**:
- JSON-RPC 기반
- 상태 유지 세션
- AI 컨텍스트 교환에 특화
- LLM 통합을 위한 표준화된 인터페이스

### Q: MCP 서버는 항상 로컬에서 실행되나?

아니요. MCP 서버는:
- **로컬 실행**: STDIO 전송 사용
- **원격 실행**: HTTP+SSE 전송 사용
- 클라우드 인프라에 배포 가능 (예: Cloudflare Workers)

### Q: 기존 API를 MCP 서버로 변환할 수 있나?

네! 기존 API를 MCP 서버로 래핑할 수 있습니다:
1. MCP SDK로 서버 뼈대 생성
2. API 호출을 MCP 도구로 노출
3. 적절한 입력/출력 스키마 정의

---

## 예제 프로젝트

### 1. PR 리뷰 자동화

GitHub PR 변경 사항을 분석하고 Notion에 문서화:

```python
from mcp.server import Server
import github
import notion_client

app = Server("pr-reviewer")

@app.tool()
async def analyze_pr(repo: str, pr_number: int):
    # GitHub에서 PR 가져오기
    pr = github_client.get_pull_request(repo, pr_number)
    
    # Claude로 분석
    analysis = await analyze_code_changes(pr.diff)
    
    # Notion에 저장
    notion_client.create_page(analysis)
    
    return {"status": "completed", "analysis": analysis}
```

### 2. 자연어 데이터베이스 쿼리

자연어를 SQL로 변환하고 실행:

```typescript
server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "query_database") {
    const { question } = request.params.arguments;
    
    // LLM으로 SQL 생성
    const sql = await generateSQL(question);
    
    // 쿼리 실행
    const results = await db.query(sql);
    
    return { content: [{ type: "text", text: JSON.stringify(results) }] };
  }
});
```

---

## 참고 자료

### 공식 문서
- [MCP 공식 사이트](https://modelcontextprotocol.io)
- [MCP 사양](https://spec.modelcontextprotocol.io)
- [Claude MCP 문서](https://docs.claude.com/en/docs/mcp)
- [GitHub Organization](https://github.com/modelcontextprotocol)

### SDK
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)

### 서버 저장소
- [공식 MCP 서버 모음](https://github.com/modelcontextprotocol/servers)
- [MCP Registry](https://github.com/modelcontextprotocol/registry)

### 튜토리얼 및 가이드
- [MCP Quickstart Guide](https://modelcontextprotocol.io/quickstart)
- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course)
- [DataCamp MCP Tutorial](https://www.datacamp.com/tutorial/mcp-model-context-protocol)

### 블로그 및 아티클
- [Anthropic: Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- [The Verge: MCP Coverage](https://www.theverge.com/)
- [Wikipedia: Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol)

---

## 기여하기

MCP는 오픈소스 프로젝트입니다. 기여 방법:

1. **서버 구축**: 새로운 MCP 서버 개발 및 공유
2. **문서화**: 문서 개선 및 번역
3. **버그 리포트**: 이슈 제출
4. **코드 기여**: PR 제출

[기여 가이드](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/CONTRIBUTING.md)

---

## 용어집

- **Host**: 사용자가 상호작용하는 AI 애플리케이션
- **Client**: Host와 Server 간 통신을 관리하는 컴포넌트
- **Server**: 외부 시스템, 도구, 데이터에 대한 접근을 제공하는 프로그램
- **Resource**: Server가 노출하는 데이터 또는 콘텐츠
- **Tool**: LLM이 호출할 수 있는 실행 가능한 함수
- **Prompt**: 재사용 가능한 프롬프트 템플릿
- **Sampling**: Server가 LLM에 직접 완성을 요청하는 기능
- **JSON-RPC**: Remote Procedure Call을 위한 JSON 기반 프로토콜
- **STDIO**: Standard Input/Output, 로컬 프로세스 간 통신 방법
- **SSE**: Server-Sent Events, 서버에서 클라이언트로의 실시간 스트리밍
