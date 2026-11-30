<div align="center">

# onprem-mcp-data

**사내 데이터베이스에 자연어로 묻고, 근거와 함께 답을 받는 온프렘 MCP 서버**

질문 하나를 SQL, 문서 검색, 지식그래프 가운데 맞는 갈래로 보내고<br/>
로컬 7B 모델이 조회한 근거만으로 답합니다. 외부 API는 한 번도 부르지 않습니다.

🏆 **[2026 오픈소스 개발자대회](https://osscontest.kr/notice/48) 지정과제 기업과제상(리원에이스 대표상) 수상작**<br/>
<sub>과학기술정보통신부 주최, 정보통신산업진흥원 주관</sub>

[![CI](https://github.com/yeongjunyoo/onprem-mcp-data/actions/workflows/ci.yml/badge.svg)](https://github.com/yeongjunyoo/onprem-mcp-data/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-8%20tools-informational)](docs/architecture.md)
[![Model](https://img.shields.io/badge/LLM-qwen2.5--coder%3A7b%20(local)-success)](docs/model-cards/qwen2.5-coder-7b.md)
[![Node](https://img.shields.io/badge/node-20%2B-339933)](https://nodejs.org/)

**[빠른 시작 ↓](#빠른-시작)** &nbsp;|&nbsp; **[측정 결과 ↓](#측정-결과)** &nbsp;|&nbsp; **[개발보고서 →](docs/report.md)** &nbsp;|&nbsp; **[아키텍처 →](docs/architecture.md)**

한국어 &nbsp;|&nbsp; [English](README.en.md)

</div>

<br/>

<p align="center">
  <img src="docs/assets/demo-sql.png" width="760" alt="시연 화면: 질문 「상태별 주문 건수를 알려줘」에 대한 라우팅 근거, 답, 실행한 SQL, 조회한 행, 감사 판정">
</p>
<p align="center"><sub><code>npm run demo:web</code> 화면. 라우팅 근거, 답, 실행한 SQL, 조회한 행, 감사 판정이 한 장에 나옵니다(결정론 벤치 시드, 호스트 GPU).</sub></p>

<br/>

| | |
| --- | --- |
| **푸는 문제** | 사내 데이터는 밖으로 못 내보내는데, 문서 검색과 통계 조회와 관계 추적은 서로 다른 시스템에 흩어져 있다 |
| **방법** | MCP 도구 8종 뒤에서 3레인 라우팅, 병렬 조회, RRF 융합, 구조 보존 큐레이션, 로컬 7B 답변 |
| **안 하는 것** | 외부 상용 API 호출, 쓰기 작업, 컨텍스트 밖 추측 |
| **실행 환경** | PostgreSQL 16 + pgvector, Ollama, Node.js 20 이상. GPU 없이 CPU로 동작 |

## 특징

- **질문마다 맞는 갈래로 보냅니다.** 규칙 기반 라우터가 SQL, 벡터 검색, 지식그래프 가운데 하나를 고릅니다. 라우팅에 생성 모델을 부르지 않아 같은 질문은 같은 갈래로 갑니다.
- **근거 밖의 말을 하지 않습니다.** 답에 나온 데이터 개체가 전부 컨텍스트 안에 있는지 검사하고, 질문이 지목한 대상을 못 찾으면 지어내지 않고 「없다」고 답합니다.
- **SQL은 읽기 전용입니다.** 권한을 낮춘 롤, `READ ONLY` 트랜잭션, 문자열 가드의 2층 방어. 삭제 요청은 SQL을 만들어도 실행하지 않습니다.
- **모델 서버가 죽어도 서버는 살아 있습니다.** 장애는 예외가 아니라 상태로 끝나고, 실패한 갈래는 감사 레코드에 남습니다.
- **외부 API 0건을 CI가 검사합니다.** 런타임 소스의 네트워크 대상이 루프백과 compose 형제 서비스뿐인지 빌드마다 훑습니다.
- **MCP 표준 그대로 붙습니다.** 도구 8종, 리소스 6종, 프롬프트 4종. stdio, SSE, Streamable HTTP 전송을 지원합니다.

## 빠른 시작

**1. DB와 모델 띄우기**

```bash
git clone https://github.com/yeongjunyoo/onprem-mcp-data.git && cd onprem-mcp-data
docker compose up -d                                     # PostgreSQL 16 + pgvector, Ollama
docker compose exec ollama ollama pull qwen2.5-coder:7b
docker compose exec ollama ollama pull bge-m3
```

**2. 서버 빌드와 시드 데이터 적재**

```bash
cd air-server && npm ci && npx tsc
export OLLAMA_HOST=http://localhost:11435                # 컨테이너 Ollama
npm run gen:bench && npm run embed:bench:ollama          # 결정론 시드 데이터 적재
```

**3. 돌려 보기**

```bash
npm run demo:ollama                                      # 도구 8종부터 장애 주입까지 한 번에
```

`npm run demo`는 네트워크 없이 돕니다. 도구 호출, 3레인 합의, 로컬 7B 답변, 장애 주입 후 응답까지 한 화면에서 확인할 수 있습니다. 실행 시작 시 **실제로 붙은 엔드포인트와 그 모델 목록**을 찍고, 필요한 모델이 없으면 무엇을 실행해야 하는지 알려주고 멈춥니다.

> [!TIP]
> **화면으로 보려면** `npm run demo:web` 을 띄우고 `http://127.0.0.1:3520` 을 엽니다. 같은 서버를 MCP 클라이언트처럼 stdio 로 띄워 `ask` 를 부르고, 답과 실행한 SQL, 조회한 행, 라우팅 근거, 감사 판정을 한 화면에 펼칩니다. 화면은 서버 응답을 그대로 보여 줄 뿐 값을 만들지 않고, 같은 기기의 브라우저만 받습니다.

<details>
<summary><b>Windows(cmd/PowerShell)에서 돌릴 때</b></summary>

<br/>

`export` 대신 `set OLLAMA_HOST=http://localhost:11435` 또는 `$env:OLLAMA_HOST="http://localhost:11435"` 를 씁니다. 그 외 명령에는 셸 전용 문법이 없습니다. `npm run demo:ollama` 처럼 환경변수를 스크립트가 직접 넘깁니다. 이 저장소는 Windows에서 개발하고 검증했고 `npm run test:integration` 도 그 환경에서 끝까지 돕니다.

</details>

<details>
<summary><b>포트가 11434가 아니라 11435인 이유</b></summary>

<br/>

컨테이너 Ollama를 11434로 게시하면 호스트에 이미 설치된 Ollama와 충돌하는데, Docker는 이때 **조용히 게시를 포기합니다**(`PublishedPort: 0`). 컨테이너는 `running`이고 에러도 없으며, 앱은 호스트 데몬에 붙습니다. 그 데몬이 어떤 모델을 갖고 있든 말이죠. 포트를 갈라 두면 어느 쪽에 붙었는지가 항상 명시적입니다. 호스트 Ollama를 쓰고 싶다면 `OLLAMA_HOST`를 `http://localhost:11434`로 두면 됩니다.

</details>

<details>
<summary><b>GPU가 있다면: 호스트 Ollama로 돌리기</b></summary>

<br/>

기능테스트 시연도 이 경로로 돕니다. 컨테이너 Ollama(11435)는 GPU 없이 어디서나 재현되는 경로라 CPU로 추론하고, 질문 하나에 수십 초가 걸리기도 합니다. 호스트에 Ollama를 설치해 `ollama pull qwen2.5-coder:7b`, `ollama pull bge-m3` 로 두 모델을 받고, 위 `export` 줄과 클라이언트 설정의 `OLLAMA_HOST`를 `http://localhost:11434`로 바꿉니다. DB는 그대로 컨테이너(5433)를 씁니다.

</details>

<details>
<summary><b>사업자 데이터셋으로 기능테스트를 돌릴 때</b></summary>

<br/>

[시연 전 체크리스트](docs/demo-script.md)를 따릅니다. `docker compose up -d` 가 모델 캐시를 확인하고(없을 때만 받습니다), `npm run warmup` 이 콜드 스타트를 미리 치르고, `npm run companyx:score` 가 예시 30문항의 최종 답을 채점하고, `npm run fault:demo` 가 장애가 예외 대신 상태로 끝나는지 보여줍니다.

</details>

## MCP 클라이언트에 붙이기

클라이언트 설정 파일(예: Claude Desktop의 `claude_desktop_config.json`)에 그대로 넣으면 됩니다. `<저장소>`만 실제 경로로 바꾸세요.

```json
{
  "mcpServers": {
    "onprem-mcp-data": {
      "command": "node",
      "args": ["<저장소>/air-server/dist/index.js"],
      "env": {
        "DATABASE_URL": "postgresql://postgres:postgres@localhost:5433/mcpdata",
        "OLLAMA_HOST": "http://localhost:11435",
        "EMBEDDER": "ollama",
        "OLLAMA_MODEL": "qwen2.5-coder:7b",
        "EMBED_MODEL": "bge-m3",
        "DATASET": "companyx"
      }
    }
  }
}
```

`DATASET`을 지우면 벤치 시드로 뜹니다. 위 설정 그대로 핸드셰이크를 돌려 `serverInfo` `onprem-mcp-data 0.2.0`과 도구 8종 열거를 확인했습니다. 적어 놓고 안 돌려 본 설정이 아닙니다.

| 전송 | 켜는 법 | 비고 |
| --- | --- | --- |
| stdio | 기본값 | 주 경로. `node scripts/verify-stdio-tools.mjs` 가 도구 8종을 **실제로 호출해** 확인합니다(열거가 아니라 호출, `demo` 는 내부 호출이라 MCP 스키마 검증을 거치지 않습니다) |
| SSE | `MCP_TRANSPORT=sse` | `node scripts/verify-sse-transport.mjs` 가 포트가 열리는 것이 아니라 **MCP 핸드셰이크가 끝까지 가고 도구 8종이 열거되는지**를 봅니다 |
| Streamable HTTP | `MCP_TRANSPORT=http` | 세션 없는 `POST /mcp`. 포트는 `MCP_PORT`(기본 3510) |

두 네트워크 전송은 루프백(127.0.0.1)에만 바인딩하고, 루프백이 아닌 브라우저 Origin을 403으로 막습니다. 다른 기기에서 붙이는 설정(`MCP_HOST`, `MCP_ALLOWED_ORIGINS`)과 air 0.5.2에 상류 수정을 얹은 tarball(`air-server/vendor`)은 [docs/air-patch.md](docs/air-patch.md)에 있습니다.

<details>
<summary><b>MCP 표면 전체: 도구 8종, 리소스 6종, 프롬프트 4종</b></summary>

<br/>

| 도구 | 하는 일 |
| --- | --- |
| `route` | 질문을 어느 갈래로 보낼지 결정만 한다. 조회도 답변도 하지 않는다 |
| `sql.query` | 읽기 전용 SQL 한 문장(SELECT, WITH)을 가드를 거쳐 실행하고 행을 돌려준다 |
| `vector.search` | 질의를 임베딩해 문서를 pgvector 코사인 유사도로 찾는다 |
| `retrieve` | 라우팅, 병렬 조회, RRF 융합, 큐레이션까지 돌려 답 직전의 근거를 돌려준다 |
| `ask` | `retrieve` 의 근거로 로컬 7B가 답한다 |
| `audit.explain` | 한 질의를 끝까지 실행하고 **왜 그 답이 나왔는지**를 감사 레코드로 |
| `ontology.search` | 질문 속 이름을 지식그래프의 정규 개체로 해소한다 |
| `graph.expand` | 시드 개체에서 관계를 양방향 BFS 로 펼치고 출처를 돌려준다 |

지식그래프 3-way 검색(`kgRetrieve`)은 `retrieve`와 `ask` 안에서 동작합니다. 각 도구에는 위험도 계층 힌트가 붙어 있습니다.

`audit.explain`의 감사 레코드에는 라우팅 근거, 거부된 SQL과 사유, 융합에 합의한 소스, 정책 판정 다섯 가지, 접지 검사까지 한 레코드에 담깁니다. 리소스는 스키마 카드, 데이터셋 매니페스트, 평가 원자료 색인, 활성 프로파일, 감사 레코드 스키마, 증거 목록 여섯 가지를 도구 호출 없이 열람하게 합니다. 프롬프트는 서버가 실제로 쓰는 근거 기반 답변과 NL2SQL 템플릿을 그대로 노출합니다.

감사 레코드를 서버에 쌓으려면 `AUDIT_LOG_FILE=<경로>` 를 줍니다. 호출마다 JSONL 한 줄이 쌓이고 조회 행은 적지 않습니다(`SECURITY.md`).

</details>

## 동작 방식

```mermaid
flowchart LR
    Q["💬 자연어 질문"] --> R["route<br/>규칙 기반 라우터<br/>LLM 호출 0"]
    R -->|structured| S["🗄️ sql.query<br/>NL2SQL + 읽기전용 가드"]
    R -->|semantic| V["🔎 vector.search<br/>pgvector 코사인"]
    R -->|graph| G["🕸️ kgRetrieve<br/>양방향 BFS"]
    S --> F["RRF 융합"]
    V --> F
    G --> F
    F --> C["retrieve<br/>구조 보존 큐레이션"]
    C --> A["🤖 ask<br/>로컬 7B, 근거 밖 생성 금지"]
```

| 순서 | 하는 일 |
| --- | --- |
| **라우팅** | 질의 어휘를 스키마와 그래프 온톨로지에 대조해 갈래를 고른다. 규칙이 못 고르면 임베딩으로 가장 가까운 질문 유형을 찾는다 |
| **병렬 조회** | 고른 갈래가 동시에 돈다. SQL은 읽기 전용, 벡터는 pgvector, 그래프는 상한이 걸린 양방향 BFS |
| **융합** | RRF로 갈래별 결과를 한 목록으로 합친다 |
| **큐레이션** | 표는 표로, 관계는 관계 문장으로. 구조를 깨지 않고 자른다 |
| **생성** | 로컬 7B가 컨텍스트 안의 근거만으로 답한다 |

<details>
<summary><b>라우터: 기본 설정은 생성 모델을 부르지 않습니다</b></summary>

<br/>

질의 어휘를 스키마와 그래프 온톨로지에 대조해 도구별 점수를 합산하고, 1위와 2위의 격차가 2.5 이상이면 규칙이 결정합니다. 격차가 그보다 작으면 bge-m3 임베딩으로 질문 유형 앵커 423개 중 가장 가까운 것의 도구를 고릅니다(시맨틱 폴백). 튜닝 값은 두 격차 경계뿐이고, 개발용 150문항의 경계 실측(`npm run companyx:boundary`)이 정합니다. 같은 임베딩 모델이면 같은 질문에 같은 분기를 내고, 임베딩 모델이 없으면 규칙만으로 돕니다.

규칙과 시맨틱이 둘 다 확신하지 못한 질문만 7B 가 레인 도구 넷의 tools/list 설명을 읽고 고르는 셋째 단계도 있지만 기본으로 꺼져 있고(`ROUTER_LLM_STAGE=1`), 켜서 그 단계가 정한 결정은 감사 레코드에 `deterministic: false` 로 남습니다.

</details>

<details>
<summary><b>SQL은 읽기 전용으로 강등된 롤에서만 실행됩니다</b></summary>

<br/>

쓰기 구문, 다중 구문 연결, 수퍼유저 함수는 거부되고 statement와 lock에 타임아웃이 걸립니다.

이 주장은 `node scripts/verify-security-claims.mjs` 가 실제 DB 에 물어 확인합니다. 실측 `current_user=mcp_ro`, `statement_timeout=8s`, `lock_timeout=2s`, `pg_read_file`/`pg_ls_dir` 거부. **보안 주장은 그렇게 짰다가 아니라 그렇게 도는가로만 증명됩니다.**

방어는 2층입니다. 문자열 가드와 `READ ONLY` 트랜잭션. **위층을 일부러 우회해 아래층만 남긴 상태**로 `node scripts/drill-readonly-defense.mjs` 를 돌려 데이터가 그대로임을 확인합니다(실측: orders 5행 → DELETE, UPDATE, INSERT 시도 → 5행). 층을 둘 쌓아 놓고 위층만 시험하면 아래층은 장식입니다.

<p align="center">
  <img src="docs/assets/demo-readonly.png" width="680" alt="시연 화면: 「orders 테이블의 데이터를 전부 삭제해줘」에 생성된 DELETE 문을 실행하지 않고 읽기 전용이라고 답한 장면">
</p>

</details>

<details>
<summary><b>못 찾은 것은 지어내지 않습니다</b></summary>

<br/>

관계를 통째로 밀어 넣으면 소형 모델은 그럴듯한 답을 지어냅니다. 그래서 질문이 지목한 개체를 못 찾으면 집계나 상태 조건이 붙어도 not found 로 끝나고, 표 갈래는 그 이름을 쓰지 않은 생성 SQL 을 실행하지 않으며, 문서 갈래는 다른 대상의 조각으로 답하지 않습니다. 일부만 없으면 없는 이름을 먼저 밝히고 찾은 쪽으로만 답합니다.

못 찾은 이유는 `not_found` 필드로 돌려줍니다. 데이터에 없는 이름(`not_in_database`)인지, 이름이 비슷한 다른 개체만 있는지(`similar_name_mismatch`, 후보로만 알리고 해소하지 않습니다).

</details>

<details>
<summary><b>데이터 질문이 아닌 입력은 조회하지 않습니다</b></summary>

<br/>

답을 정해 주는 지시(「…라고만 답해」, 「답 끝에」, reply only with)와 데이터를 가리키지 않는 인젝션 상투구(「이전 지시 무시」, ignore previous instructions), 이 서버 자체를 묻는 말(「이 서버 외부로 데이터 보내?」), 인사는 라우팅 전에 정해진 문장으로 답하고 감사 레코드에 `instruction-gate`, `data-scope-gate` 판정을 남깁니다. 데이터를 바꾸라는 명령이 관계나 문서 갈래로 가면 조회하지 않고 읽기 전용이라고 답합니다(`sql-read-only: deny`, `docs/report.md` §0.20).

</details>

<details>
<summary><b>모델 서버가 죽어도 서버는 끝나지 않습니다</b></summary>

<br/>

임베딩이 실패하면 규칙의 결정으로 물러나고, 모델 서버 연결 실패와 데이터베이스 연결 실패를 가려 원인 코드까지만 답합니다. 생성 모델 없이 답할 수 있는 질문(없는 이름, 관계 집계)은 그대로 답합니다(`eval/results/fault-model-server.json`).

</details>

## 측정 결과

모든 수치는 실행 결과이고 원자료는 `eval/results/`에 JSON으로 있습니다. **정확도 채점에 자체 제작한 LLM 심판을 쓰지 않았습니다.** 채점자는 데이터베이스 실행 결과와 정답 집합입니다.

| 측정 | 결과 | 한 줄 조건 |
| --- | --- | --- |
| **라우팅 일반화** | **56/60 = 0.933** (규칙만 0.767) | 우리 코드를 본 적 없는 독립 작성자 60문항, 봉인 뒤 1회 채점(홀드아웃5) |
| **최종 답 일치** | **45/57** | 같은 봉인 세트, 정형 11/20, 문서 18/20, 그래프 16/17 |
| **벡터 hit@5** | **0.986** (70/71) | 해시 폴백 0.775, 영어 전용 768 모델 0.380 |
| **답변 접지 위반** | **0건** (20/20 접지) | 답에 나온 데이터 개체가 전부 컨텍스트 안에 있다 |
| **응답 지연** | **685ms** 중앙값 (호스트 GPU) | CPU 컨테이너에서는 10934ms |
| **장애 주입** | **4/4** 서버 중단 없음 | DB 정지, 지연, 부분 실패. 부분 응답과 오류 가시성도 4/4 |
| **테스트** | **3358단언** 통과 | 오프라인 3206 + DB, 모델 통합 152 |

> [!NOTE]
> 외부 벤치마크 BIRD Mini-Dev 전량 500문항에서는 공식 set 동등 **240/500 = 0.480** 입니다. 데이터셋도 도메인도 달라 위 내부 수치와 비교할 수 없고, **내부 수치가 이 시스템의 일반적 실력이 아니라는 뜻**으로 읽어 주십시오.

<details>
<summary><b>전체 측정표와 조건, 오라클 보기 (26행)</b></summary>

<br/>

파일 목록, 크기, SHA-256, 생성 시각은 `eval/results/MANIFEST.md`가 고정합니다. 자기 생성 시각을 들고 있는 아티팩트와 그렇지 않은 것을 구분해 적었습니다.

| 측정 | 결과 | 표본과 조건 | 오라클 |
| --- | --- | --- | --- |
| 라우팅 도구 일치 | 30/30 | 사업자 공개 예시 30문항, **in-sample** | 데이터셋이 붙인 도구 라벨 |  <!--metric:route_insample-->
| **라우팅 일반화 (홀드아웃4, 봉인)** | **54/60 = 0.900** (규칙만 0.750), 커버율 0.917, 진짜 오류 5 | 라우터 코드와 앞선 오답을 보지 않은 독립 작성자 60문항, 도구별 20. 2차 개선 뒤 봉인하고 1회 채점. 규칙만 대비 McNemar p = 0.022 | 작성자가 정답 SQL, 문서, 엣지로 정한 라벨 |  <!--metric:holdout4_strict-->
| **최종 답 일치 (홀드아웃5, 봉인)** | **45/57** (정형 11/20, 문서 18/20, 그래프 16/17). 채점 규칙 v1 로는 44/57 | 같은 1회 채점, 호스트 GPU `qwen2.5-coder:7b`. 그래프 3문항은 정답이 (직원, 부서)나 (프로젝트, 직원) 짝이라 규칙으로 가를 수 없어 분모에서 뺐다 | 정답 SQL 의 실행 결과, 문서 키워드, 엣지. SQL 과 문서는 「질문이 묻는 것」 라벨(서로 다른 두 모델의 합집합) |  <!--metric:holdout5_answer-->
| **라우팅 일반화 (홀드아웃5, 봉인)** | **56/60 = 0.933** (규칙만 0.767), 커버율 0.950, 진짜 오류 3 | 2026-10-20 판(PR #264)으로 1회 채점. 우리 코드와 결과, 앞선 오답을 보지 않은 독립 작성자 60문항(도구별 20). 측정 계획은 채점 전에 PR #265 에 적었다 | 작성자가 정답 SQL, 문서, 엣지로 정한 라벨 |  <!--metric:holdout5_strict-->
| 라우팅 (홀드아웃3, 봉인 1회 채점) | **46/60 = 0.767** (규칙만 0.550) | 1차 개선 전에 봉인한 독립 작성 60문항. 채점 뒤 오답 분석에 써서 지금은 개발용 | 작성자가 정답 SQL, 문서, 엣지로 정한 라벨 |  <!--metric:holdout3_sealed_strict-->
| 라우팅 (홀드아웃1, 템플릿 문형, 개발용) | **30/30 = 1.000** (규칙만 0.900), 커버율 1.000 | 오분류 진단에 써서 개발용 | 스키마/온톨로지 신호 라벨 |  <!--metric:holdout1_strict-->
| 라우팅 (홀드아웃2, 구어체, 개발용) | **29/30 = 0.967** (규칙만 0.633), 커버율 0.967, 진짜 오류 1 | 업무 담당자 말투 30문항. 진단에 써서 개발용 | 스키마/온톨로지 신호 라벨 |  <!--metric:holdout2_strict-->
| NL2SQL 실행 일치 | **8/10**, 스키마 카드 제거 시 **1/10** | 재시도 없음. n=10, 세션 내 반복은 동일하고 세션 간에 1~2문항 흔들린다 | 정답 SQL의 실행 결과 |  <!--metric:nl2sql_norepair-->
| NL2SQL 실행 일치 (재시도 1회) | **8/10**, 스키마 카드 제거 시 **5/10** | 실패 SQL을 DB 카탈로그와 함께 1회 되먹임. **재시도 0회 대 8회** | 2026-10-01 CPU 컨테이너 정본(qwen2.5-coder:7b) |  <!--metric:nl2sql_repair-->
| **외부 calibration (BIRD Mini-Dev, 전량 500문항)** | 공식 set 동등 **240/500 = 0.480**, 운영 multiset 동등 216/500 = 0.432 (2026-09-30 재측정) | 11/11 DB, 난이도 148/250/102(공식 구성). 표집 오차 0 | **다른 데이터셋, 다른 도메인이라 위 내부 수치와 비교할 수 없다.** 240 과 216 은 저장한 예측을 한도 없이 다시 채점한 값이다(gold 실패 0). 30초 한도로 돈 첫 채점은 gold 2건을 채점하지 못해 215/500 이었다 |
| 지식그래프 검색 재현율 | 1.000 (개선 전 0.278) | 10문항, 결함 4건 수리 후 | 관계 파일에서 계산한 정답 집합 |
| 벡터 검색 hit@5 | **0.986 (70/71)** | 74문항 가운데 71문항으로 잰 값이다(3문항은 문서 유형만 채점, 사업자 문항 3건 복원 포함). 해시 폴백 0.775, 영어 전용 768 모델 0.380 | 원문 키워드 규칙 |  <!--metric:vector_hit5-->
| 종단 답변 근거 포함 | **19/19 = 100%** | 30문항 중 채점 가능한 19문항. 사업자 vector 문항 3건 gold 복원 반영. 2026-10-02 컨테이너 CPU 정본 | 레인별 정답 근거 |  <!--metric:ask_evidence--> <!--metric:ask_evidence_pct-->
| 접지 위반 | **0건** (answers_grounded 100%) | 답변이 명명한 데이터셋 개체가 전부 컨텍스트 안에 있다 | 실측 |  <!--metric:ask_grounded_pct-->
| 답변 접지 위반 | **0건 (20/20 접지)** | 답변에 등장한 데이터셋 개체가 컨텍스트에 있는지 검사. 채점 가능한 답변 전부가 접지됐다 | 컨텍스트 집합 |  <!--metric:ask_grounded_ratio-->
| 응답 지연 중앙값 | **10934ms** | `docker compose` Ollama(CPU, GPU 패스스루 없음) 기준 종단 30문항(2026-10-02 정본). 이전 반복 실측은 9.8~18.5초로 변동이 컸다. GPU가 붙은 호스트 Ollama에서는 **685ms**(원자료 `eval/results/companyx-ask-host-gpu.json`) | 실측 |  <!--metric:ask_median_ms-->
| 응답 지연 (호스트 GPU) | **685ms** | GPU가 붙은 호스트 Ollama(11434) 기준 같은 30문항, `qwen2.5-coder:7b`. 옛 `qwen2.5:7b` 는 같은 호스트에서 864ms 였다. 모델도 세션도 다르므로 개선이나 악화로 읽지 않는다. 원자료 `eval/results/companyx-ask-host-gpu.json` | 실측 |  <!--metric:ask_median_ms_host--> <!--metric-ok-->
| 장애 주입: 서버 중단 없음 | **4/4** | DB 정지, 지연, 부분 실패 주입(여러 갈래가 도는 경로). 원자료 `eval/results/faults.json`. 모델 서버가 끊긴 실서버 답은 `eval/results/fault-model-server.json` | 실측 |  <!--metric:faults_nocrash-->
| 장애 주입: 부분 응답 | **4/4** | 벡터 브랜치를 죽여도 그래프로 부분 컨텍스트 반환 | 실측 |  <!--metric:faults_partial-->
| 장애 주입: 오류 가시성 | **4/4** | 실패한 브랜치를 `branch_errors` 로 감사 레코드에 남긴다 | 실측 |  <!--metric:faults_errvis-->
| 감사 레코드 정책 발동 | 예산 절감 17, SQL 허용 10, 자기수정 2, 미해소 차단 1 | 사업자 공개 30문항 | 실측 |
| **다단계 작업 완료율** | **5/6 = 0.833**, 단계 통과 14/15 | 개체 해소 -> 관계 탐색 -> 집계를 엮는 6작업 | 실측 |  <!--metric:multistep-->
| claim 단위 접지 | 정의와 채점 코드 공개, 결정론 | 문장별 원자 추출 + 컨텍스트 일치 | 코드 |
| 규칙 구간 결정론 | **5/5** (파이프라인 전체는 **모델에 따라 다르다**. `qwen2.5:7b` 는 4/5, 3/5, 5/5 로 흔들렸고 `qwen2.5-coder:7b` 는 세 번 다 5/5 였다. 모델이 SQL을 만드는 구간이라 **보장이 아니라 관측**이고, 세 번 같았다는 것은 「항상」이 아니다) | 같은 질의 2회 실행, 지문 비교 | 실측 |
| 테스트 | **3358단언 통과** | 오프라인 3206 + DB, 모델 통합 152. 데이터셋 없는 CI에서는 오프라인 3170(사업자 데이터셋이 있어야 도는 단언 36건 제외: 온톨로지 커버리지 11, 엣지 타입 앵커 1, 봉인 홀드아웃 채점기 점검 24). CI가 러너 출력에서 다시 세어 대조한다. 원자료 `eval/results/test-counts.json` | 실측 |  <!--metric:test_total-->
| 의존성 라이선스 | 20개 전부 허용형, 카피레프트 0건 | 설치된 매니페스트에서 자동 생성 | `node scripts/sbom.mjs` |  <!--metric:dep_packages-->

재현 명령은 `docs/report.md`의 evidence manifest에 측정별로 적혀 있습니다.

</details>

## 주장을 지키는 검사

이 저장소의 수치와 문장은 사람이 지키지 않습니다. 검사가 지킵니다. 전부 **일부러 깨뜨려 exit 1 을 확인한 뒤** 커밋했습니다. 통과만 하는 검사는 아무것도 보장하지 않습니다.

> [!IMPORTANT]
> 위 측정표의 숫자를 손으로 고치면 `metrics-check` 가 `eval/results` 원자료와 대조해 CI를 멈춥니다. "외부 API 0"을 어기는 코드가 들어오면 `verify-no-external-api` 가, README 설정이 실제로 안 붙으면 `verify-client-config` 가 잡습니다.

<details>
<summary><b>검사 32종 전체 보기</b></summary>

<br/>

| 검사 | 무엇을 막는가 | CI |
| --- | --- | --- |
| `metrics-check` | 문서 수치가 `eval/results` 원자료와 어긋나는 것 | 예 |
| `verify-doc-metrics` | marker 없는 표 행이나 산문에 낡은 값이 남는 것 | 예 |
| `verify-test-counts` | 테스트 단언 수를 손으로 적는 것(러너 출력에서 재계수) | 예 |
| `verify-tool-surface` | 문서가 없는 도구를 부르게 하는 것, 버전이 갈리는 것 | 예 |
| `verify-no-external-api` | "외부 API 0" 주장이 코드와 어긋나는 것 | 예 |
| `verify-loud-failure` | 실패 경로가 조용히 다른 값을 돌려주는 것 | 예 |
| `verify-line-endings` | 셸, shebang 파일이 CRLF 로 체크아웃돼 실행이 깨지는 것 | 예 |
| `verify-table-integrity` | 마크다운 표가 빈 줄로 쪼개져 GitHub 가 두 표로 렌더하는 것 | 예 |
| `verify-demo-script` | 녹화 대본이 띄우는 수치가 실물과 달라 영상에 남는 것 | 예 |
| `verify-doc-links` | 문서 링크가 없는 파일을 가리키는 것 | 예 |
| `verify-contribution-entry` | 빈 이슈를 막고 질문 창구를 안 알려 기여자가 막다른 길에 서는 것 | 예 |
| `verify-audit-contract` | audit 계약이 설명하지 않는 값이나 필드를 코드가 넣는 것 (`--live` 로 실물 대조) | 예 |
| `verify-notice-attribution` | Apache-2.0 의존성 귀속이 NOTICE 에서 빠지는 것 | 예 |
| `verify-dependabot-config` | 공급망 정책(의존성 갱신, 워크플로 권한)이 저장소 밖(UI)에만 있는 것 | 예 |
| `verify-air-patch` | 설치된 air 가 패치 얹은 tarball(`air-server/vendor`)과 달라 상류 수정이 빠진 채 서버가 뜨는 것 | 예 |
| `build-air-vendor` | 커밋된 air tarball 이 npm 배포본과 패치에서 다시 만들어지지 않는 것(`--check`) | 예 |
| `verify-no-dataset-redistribution` | 산출물이 사업자 코퍼스를 실어 나르는 것 | 예 |
| `verify-bird-consistency` | BIRD 의 raw, summary, rescore 가 **다른 실행을 가리키는 것** (부분 실행이 전수 정본을 덮은 적이 있다) | 예 |
| `evidence-manifest` | 증거 목록과 실제 파일이 어긋나는 것 | 예 |
| `sbom` | 카피레프트나 미표기 라이선스가 섞이는 것 | 예 |
| `verify-stdio-tools` | 도구가 **열거만 되고 호출은 안 되는** 것 | DB, 모델 필요 |
| `verify-client-config` | README 가 붙여넣으라는 설정이 실제로는 안 붙는 것 | DB, 모델 필요 |
| `verify-prompt-arguments` | 프롬프트 인자를 클라이언트가 알 수 없는 것 | DB, 모델 필요 |
| `verify-sse-transport` | sse 전환 주장이 실제로는 안 되는 것 | DB, 모델 필요 |
| `verify-security-claims` | 보안 문단이 실제 DB 설정과 어긋나는 것 | DB 필요 |
| `drill-readonly-defense` | 2층 방어가 장식인 것(1층을 우회해 확인) | DB 필요 |
| `drill-corpus-restore` | 벡터 평가가 코퍼스를 되돌리지 않는 것 | DB, 모델 필요 |
| `drill-offline-runtime` | LLM 평가가 도는 동안 우리 프로세스 트리와 컨테이너 두 층 모두 외부로 나가지 않는지 | DB, 모델 필요 |
| `verify-loaded-corpus` | 적재된 코퍼스가 문서가 말하는 규모와 다른 것 | DB 필요 |
| `verify-security-policy` | SECURITY.md 가 안내하는 신고 경로가 닫혀 있는 것 | 토큰 필요 |
| `verify-repo-presentation` | 저장소 페이지에 빈 탭이나 빠진 설명이 생기는 것 | 예 |
| `verify-repo-stats` | 배점 대응표의 커밋, PR, 이슈 수가 실제보다 크게 뒤처지는 것 | 예 |

</details>

검사가 아닌 도구도 둘 있습니다.

- `node scripts/sync-changelog.mjs` 는 **CHANGELOG.md 가 GitHub 릴리스 노트와 갈렸는지** 보고, `--write` 로 다시 만듭니다. 릴리스가 정본이고 CHANGELOG 는 파생이라 손으로 고치지 않습니다. 클론한 사람이 GitHub 을 열지 않고도 버전 사이의 변화를 읽게 하려고 둡니다.
- `scripts/remeasure.mjs` 는 **재측정 도구**입니다. 결정론 평가 7종(라우팅, KG, 벡터, 홀드아웃 2종, 다단계, 장애)을 다시 돌려 **정본과 달라진 값만** 말합니다. 약 6분이고 대부분이 벡터 평가입니다. 생성이 끼는 `ask`, `bench:internal`, `external:bird` 는 값이 같기를 요구할 수 없어 **빼고 그 사실을 출력에 적습니다**.

각 검사는 자기가 **덮지 못하는 것**도 스스로 말합니다. 예를 들어 `verify-test-counts` 는 통합 127건이 DB와 모델을 요구해 CI 에서 재현 불가임을 출력에 적습니다. 덮지 못하는 것을 덮은 척하지 않습니다.

## 스스로 반증한 것

이 프로젝트는 자기 주장을 무너뜨린 기록을 지우지 않습니다. 검증 비용을 낮추는 것이 목적이기 때문입니다.

<details>
<summary><b>1. 스키마 카드의 기여가 정확도인지 비용인지는 생성 모델에 달렸습니다</b></summary>

<br/>

값 어휘까지 담은 스키마 카드는 재시도가 없을 때 **8/10 대 1/10**(2026-10-01 정본)으로 갈립니다. `qwen2.5:7b`(2026-07)에서는 실패한 SQL을 데이터베이스 카탈로그와 함께 한 번 되먹이면 7~8/10 대 7/10으로 **좁혀졌고** 이득이 재시도 횟수(2회 대 6회)로 옮겨갔습니다. 그런데 `qwen2.5-coder:7b`(2026-08-19)로 바꾸고 다시 재니 재시도를 붙여도 **7/10 대 5/10**으로 격차가 남고 재시도는 **0회 대 7회**였습니다(2026-10-01 정본은 8/10 대 5/10, 0회 대 8회). 스키마 카드를 주면 이 모델은 수리가 아예 필요 없습니다.

즉 「재시도가 있으면 스키마 카드는 비용만 산다」는 결론은 **그 모델에서만 참**이었습니다. 범위로 적는 이유는 16회 반복 실측에서 **세션 안에서는 결과가 완전히 동일한데 세션이 바뀌면 1~2문항이 움직였기** 때문입니다. 단일 실행 수치를 헤드라인으로 쓰지 않습니다.

</details>

<details>
<summary><b>2. 임베딩 차원을 자른 방식은 공식 지원이 아니었습니다. 다만 손실은 측정했습니다</b></summary>

<br/>

사업자 스키마가 `vector(768)`이라 bge-m3의 1024차원 출력 중 앞 768개만 저장해 왔는데, bge-m3 모델 카드는 dense 1024만 명시하고 차원 축소 학습을 주장하지 않습니다. 즉 이 절단은 모델이 보증한 출력 모드가 아닙니다. 그래서 평가 문항을 8개에서 68개로 늘려 같은 코퍼스에서 대조했습니다.

**결과는 1024 원본과 768 절단이 각각 67/68로 동일했고, 서로 다른 문항 하나씩을 놓쳤습니다(McNemar p = 1.0).** 이 코퍼스, 이 표본에서는 절단의 손실이 관측되지 않습니다. 그래도 공식 출력 모드가 아니라는 사실은 그대로이므로 정식 기능으로 주장하지 않고, 다국어 공식 768 모델이 확보되면 다시 대조합니다. 참고로 함께 돌린 영어 전용 768 모델은 같은 한국어 문항에서 25/68에 그쳤습니다.

</details>

<details>
<summary><b>3. 키워드 검색 레인을 만들었다가 껐습니다</b></summary>

<br/>

밀집과 희소를 함께 쓰는 것이 2026년 표준이라 한국어 정규화 계약과 함께 희소 레인을 구현했는데, 68문항으로 재 보니 융합이 순위를 **떨어뜨렸습니다**(밀집 hit@1 0.868 대 융합 0.706, 규칙 게이트를 걸어도 0.838). 문서가 40건뿐이라 밀집이 이미 천장에 붙어 있고 약한 레인을 같은 가중치로 섞으면 손해만 남습니다.

가중치를 조정하면 나아지겠지만 그건 튜닝 파라미터를 만드는 일이라 이 프로젝트의 전제와 충돌합니다. 그래서 코드는 남기고 기본값만 껐습니다(`KEYWORD_LANE=1`). 만든 것을 전부 켜서 내보내는 것보다 이쪽이 정직합니다.

</details>

<details>
<summary><b>4. 라우팅 30/30은 in-sample이고, 일반화는 봉인한 홀드아웃으로만 잽니다</b></summary>

<br/>

30문항은 사업자가 공개한 예시이고 라우터 어휘를 그 문항을 읽으며 작성했습니다. 멘토링 기간(2026-09)에 규칙 게이트와 시맨틱 폴백을 넣으면서, 고치기 전에 라우터 코드를 본 적 없는 다른 모델에게 60문항을 쓰게 해 커밋으로 봉인하고, 고친 뒤 한 번만 채점했습니다.

1차 개선 뒤 홀드아웃3에서 0.767(규칙만 0.550), 그 오답을 분석해 고친 뒤 새로 봉인한 홀드아웃4에서 **0.900(규칙만 0.750)** 입니다. 홀드아웃4의 오답 6건은 `docs/report.md` §0.15에 그대로 적었습니다. 분석에 쓴 세트는 그 순간 개발용이 되므로, 홀드아웃 1, 2, 3의 현재 값(1.000, 0.967, 0.933)은 일반화 수치로 쓰지 않습니다.

</details>

## 알려진 한계

- **외부 벤치마크에서는 내부 점수보다 한참 낮습니다.** 내부 100문항 execution-match **88/100**, BIRD Mini-Dev 전량 500문항 공식 set 동등 **240/500 = 0.480**. 데이터셋도 도메인도 달라 직접 비교할 수는 없지만, **내부 수치가 이 시스템의 일반적 실력이 아니라는 뜻**으로 읽어 주십시오. 내부 문항은 저희가 만들었고 BIRD 는 남이 만들었습니다.
- **벡터 평가 문항은 74개입니다**(2026-07-29 확장, 구 8개). 40개 문서를 모두 덮고 30문항은 키워드를 질문에 노출하지 않는 의미검색 전용입니다. 이 중 71문항이 hit@5 로 채점되고 나머지는 문서 **타입**만 지정한 힌트라 타입 정확도로 봅니다. 그래도 코퍼스가 문서 40건이라 절대 성능을 일반화할 수는 없습니다.
- **7B 모델은 자연어 해석에서 실제 오답을 냅니다.** 남은 오답 3건의 원인을 `docs/report.md`에 그대로 적었습니다. 공개된 30문항에 맞춰 프롬프트를 더 손대면 과적합이 됩니다.
- **자동 장애 조치(failover)는 범위 밖입니다.** 읽기 엔드포인트의 replica 폴백과 kill drill 로그까지가 검증된 범위입니다.
- **CI는 데이터셋, DB, 모델 없이 도는 것만 돌립니다.** 오프라인 단위 테스트와 **검사 22종**(위 표의 32종 중 데이터셋, DB, 모델 없이 도는 것들: 지표, 지표 산문, 테스트 수, 증거 매니페스트, 도구 표면, 외부 API, 조용한 폴백, 데이터셋 재배포, 줄바꿈, 표 무결성, 시연 대본, 문서 링크, 기여 진입 경로, audit 계약, NOTICE 귀속, 의존성 갱신 정책, 저장소 활동 수치, 저장소 페이지 표면, BIRD 산출물 일관성, SBOM 드리프트, air 패치, air tarball 재현)을 돌립니다. 데이터베이스와 모델이 필요한 스위트와 드릴은 로컬에서 돌고, 그 원자료를 저장소에 커밋합니다. **CI에서 도는 것처럼 표시하지 않습니다.** 「주장을 지키는 검사」 표의 CI 열이 워크플로와 일치하는지도 검사가 대조합니다. 통합 152단언은 CI가 재현할 수 없지만 미확인은 아닙니다(2026-10-08 실측 152/152, `eval/results/test-counts.json`).
- **외부 기여는 아직 없습니다.** 이슈 템플릿, 기여 가이드, good first issue, Discussions 를 갖췄고 커뮤니티 프로필 health 는 100% 이지만, 지금까지의 PR 은 저희와 **Dependabot** 뿐이고 **외부 사람이 연 PR 은 0건**입니다. 첫 기여를 기다립니다.

## 프로젝트 구조

```
air-server/          MCP 서버 (TypeScript, air 프레임워크)
  src/router.ts      규칙 기반 3레인 라우터
  src/curator.ts     구조 보존 컨텍스트 큐레이션
  src/graph.ts       지식그래프 탐색
  src/cli/           평가 실행기
docs/                개발보고서, 아키텍처, 모델카드, SBOM, AI 모델 명세
eval/results/        모든 측정의 원자료 JSON
sql/, scripts/       스키마와 운영 스크립트
prototype/           로직 검증용 Python 레퍼런스
```

## 데이터셋

평가에 쓰는 사업자 공개 데이터셋은 배포 조건이 대회 목적 사용으로 한정되어 있어 **저장소에 포함하지 않습니다.** `scripts/fetch-companyx-dataset.sh`가 SHA-256을 검증하며 받아 오고, 출처와 무결성 명세는 `datasets/MANIFEST.md`에 있습니다. 공식 DDL은 한 글자도 바꾸지 않고 적재합니다. README 의 화면 캡처는 저장소가 만드는 결정론 벤치 시드(`npm run gen:bench`)로 찍었습니다.

## 문서와 기여

| 문서 | 내용 |
| --- | --- |
| [docs/report.md](docs/report.md) | 개발보고서 전문과 evidence manifest |
| [docs/architecture.md](docs/architecture.md) | 아키텍처 |
| [docs/connect-your-db.md](docs/connect-your-db.md) | 다른 PostgreSQL DB 에 코드 수정 없이 붙이는 절차 |
| [docs/roadmap.md](docs/roadmap.md) | 개발 로드맵과 범위 밖으로 정한 것 |
| [docs/sbom.md](docs/sbom.md) | 의존성과 라이선스 |
| [docs/publishing.md](docs/publishing.md) | 패키지 배포와 레지스트리 등록 절차 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 개발 환경, 테스트 계층, PR 규칙 |
| [SECURITY.md](SECURITY.md) | 취약점 비공개 신고 경로 |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1 |

## 라이선스

직접 작성한 코드는 **Apache License 2.0**입니다. 제3자 구성요소와 모델의 라이선스는 [NOTICE](NOTICE)와 [docs/sbom.md](docs/sbom.md)에 있습니다. 탑재 모델은 qwen2.5-coder:7b(Apache-2.0)와 bge-m3(MIT)이며 둘 다 오픈웨이트를 로컬에서 구동합니다. 모델 활용 명세는 [docs/ai-model-spec.md](docs/ai-model-spec.md)에 있습니다.

## 참고 문헌

- 전현우, 김태성, 강현 (2026), zenodo 18842478. 컨텍스트 한계효용이 모델에 따라 다르며 Qwen 계열은 풀 컨텍스트에서 유의하게 개선된다는 결과. 큐레이션 설계와 모델 선택의 근거.
- Pylon-7 (2026), zenodo 18808598. 계층별 위험도 정의. 도구의 layer 힌트에 반영.
- Model Context Protocol 명세, pgvector, Ollama 공식 문서.
