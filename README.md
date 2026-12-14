# Oracle Agent

Prediction Market의 YES/NO 이진 시장을 종료할 때 현실 세계의 결과를 웹에서 조사하고 **`YES` / `NO` / `ESCALATED`(사람 검토 이관)** 로 판정하는 AI Agent 서비스입니다.

> **핵심 설계 원칙 ([AGENTS.md](AGENTS.md))**
> 최우선 목표는 자동 처리율 극대화가 아니라 **잘못된 자동 판정(False Automatic Resolution) 최소화**입니다.
> 증거 부족·출처 충돌·조건 모호성·판정 시점 미도래 상황은 실패가 아니라 명시적 `ESCALATED`로 이관합니다.

---

## 핵심 설계와 구현 범위

### 아키텍처 흐름

```mermaid
flowchart LR
    A["InvestigationInput<br/>(prediction, criteria, resolve_after, official_sources)"] --> B{"시간 Gate<br/>resolve_after > now?"}
    B -- 예 --> E1["ESCALATED<br/>(조사 전 즉시 이관)"]
    B -- 아니오 --> C["조사 Agent (searcher.py)<br/>공식 출처 우선 조회 → SearchBackend → web_fetch<br/>(thin 페이지 시 exa_contents fallback)"]
    C --> D{"코드 소유 안전 Gate<br/>SearchTrace 대조 · 공식 출처 누락 검사<br/>(최대 3회 보완 조사)"}
    D -- 실패 --> E2["ESCALATED<br/>(gate_failure 사유 기록)"]
    D -- 통과 --> F["EvidenceBundle<br/>(Evidence + EvidenceReview + SelfReview)"]
    F --> G["판정 Agent (resolver.py)<br/>Native Structured Output 종합 판단"]
    G --> H["InvestigationResult<br/>YES | NO | ESCALATED"]
```

### 안전 가드레일

- **조사·판정 책임 분리**: 조사 Agent([`searcher.py`](src/oracle_agent/agents/searcher.py))는 검색·원문 조회·증거 적합성 분류(`FINAL` / `PRELIMINARY` / `FORECAST` / `STALE_OR_UNDATED` / `INCONCLUSIVE`)·자기검토(`SelfReview`)까지 수행해 `EvidenceBundle`을 만들고, 판정 Agent([`resolver.py`](src/oracle_agent/agents/resolver.py))가 증거 번들을 종합해 최종 결론을 냅니다.
- **코드 소유 실행 추적(`SearchTrace`)**: 검색 snippet만 보고 판정하거나 조회하지 않은 URL을 인용하는 환각을 막기 위해, 코드가 실제 실행한 검색어와 `web_fetch` 원문 조회 기록을 추적해 제출값과 대조합니다.
- **불변식(Invariant) 검증**: [`models.py`](src/oracle_agent/models.py)에서 `YES`/`NO` 판정 시 같은 방향의 증거 존재를 강제하고, `ESCALATED` 시 `escalation_reason`을 필수화합니다. 판정 Agent가 `prediction_id`를 변조해도 코드가 입력값으로 보정합니다.
- **교체형 검색 Backend & 공용 HTTP 재시도**: [`search_backends.py`](src/oracle_agent/agents/search_backends.py)의 `SearchBackend` 프로토콜로 기본 검색 backend(`openai`) 외에도 비교·실험용 어댑터(`exa`, `tavily`, `gemini`)를 환경 변수(`ORACLE_SEARCH_BACKEND`)로 교체할 수 있으며, [`provider.py`](src/oracle_agent/agents/provider.py)에서 `429/502/503/504` 및 transport 오류를 지수 백오프로 재시도합니다.

### 현재 구현 상태 vs MVP 설계 로드맵

| 구분 | 내용 |
| --- | --- |
| **구현 완료** | 입출력 DTO 및 불변식 검증([`models.py`](src/oracle_agent/models.py)), 기본 OpenAI 검색 + 비교·교체용 검색 Backend 어댑터([`search_backends.py`](src/oracle_agent/agents/search_backends.py)), 조사 Agent + `SearchTrace` 안전 gate + 선택적 `exa_contents` fallback([`searcher.py`](src/oracle_agent/agents/searcher.py)), 판정 Agent + `resolve()` 오케스트레이션([`resolver.py`](src/oracle_agent/agents/resolver.py)), 공용 HTTP 재시도([`provider.py`](src/oracle_agent/agents/provider.py)), `just` 기반 CLI 데모([`cli.py`](src/oracle_agent/cli.py), [`justfile`](justfile)), FastAPI `/health` 엔드포인트([`app.py`](src/oracle_agent/app.py)), 오프라인 단위·통합 테스트 **110건** 및 GitHub Actions CI([`test.yml`](.github/workflows/test.yml)) |
| **설계 완료 / 후속 예정** | `POST /v1/resolution-jobs` 비동기 작업 접수, SQLite(`db.py`) 영속화 및 서버 재시작 시 미완료 작업 복구, HMAC 서명 완료 Webhook 전달 ([`AGENTS.md`](AGENTS.md)) |

---

## 평가·검증 및 벤치마크 결과

단순 구현에 그치지 않고, **과제 정답 검증 → 검색 Backend 비교 → 웹 본문 토큰 절감 벤치마크 → 실모델 라이브 비용·실패 기록**까지 단계적으로 측정하고 기록했습니다.

### 1. 1차 출처 기반 시나리오 정답 검증 & 과제 설계 원칙

수동 라이브 시나리오 초기 9건의 기대값을 FIFA·기상청·Google 공식 발표·중앙선거여론조사심의위원회 원문으로 직접 교차 검증해, **정답 자체가 잘못 설계된 케이스**를 식별하고 시나리오를 핵심 4종([`manual_test_scenario.py`](tests/live/manual_test_scenario.py))으로 재정비했습니다.

| 시나리오 (2026-08-08 검증 기준) | 초기 기대값 | 1차 출처 재검증 결과 | 수정된 안전한 판정 |
| --- | :---: | --- | :---: |
| 2026 월드컵 독일 우승 / 스페인 우승 | `NO` / `YES` | FIFA 공식 결승 리포트·최종 순위 확정(2026-07-19) | `NO` / `YES` 유지 |
| 2026-08-08 부산 최고기온 40℃ 초과 | `NO` | 판정 시점(23:00 KST)에는 단기예보와 진행 중 관측만 존재, 일 최종 관측 미확정 | `ESCALATED` *(최종 일자료 게시 후 `NO`)* |
| 2026-08-08 Jeff Dean Google 재직 | `NO` | Google의 독립 법인 출범 발표(08-05)와 현직 표기 공식 프로필이 충돌, 고용 종료 효력일 미표기 | `ESCALATED` |
| 2026-08-06 대통령 지지율 4건 (40%·50%·90% 임계값) | `YES` / `NO` | 조사기관·조사기간·공표 기준·평가 문항이 없어 단일 정답 미성립 | 4건 모두 `ESCALATED` |

이 검증에서 도출해 조사·판정 설계에 반영한 **5가지 과제·검증 원칙**:

1. `resolve_after` 경과와 결과 확정을 분리한다 (일 최고기온 등 관측 기간이 끝나야 하는 시장은 공식 최종 자료 게시 전 이관).
2. 문서의 단순 최신성보다 **기준일·발표일·효력일**을 비교한다 (최신 회사 발표와 오래된 공식 프로필 충돌 시 단일 프로필로 승인 금지).
3. 예보(`FORECAST`)·잠정 집계(`PRELIMINARY`)·확정 결과(`FINAL`)를 증거 유형으로 구분한다.
4. 여론조사·통계 시장은 데이터셋 식별자(조사기관·기간·문항 등)가 없으면 조사 전 모호성으로 이관한다.
5. 공식 사건 주관자가 명확한 경우 1차 출처 하나로 승인하고, 독립 언론 2곳을 기계적으로 추가 요구하지 않는다.

### 2. 검색 Backend 선정을 위한 4종 라이브 비교

예측시장 조사에 적합한 검색 backend를 선정하기 위해 [`search_backend_live_scenarios.py`](tests/live/search_backend_live_scenarios.py)로 비교 대상 4종(`exa`, `tavily`, `openai`, `gemini`)에 동일 질의 6종(영어 일반·한국어 일반·공식 도메인 제한·시사 3종)을 전송해 반환 건수, 응답 시간, 링크 적합성을 비교했습니다.

**시사 3종 비교 (2026-08-13 10:13 KST 실행):**

| 시나리오 | `exa` | `tavily` | `openai` | `gemini` |
| --- | --- | --- | --- | --- |
| 당대표 경선 시사 검색 (한국어) | 8건 · 1.5초 | 8건 · 2.1초 | 8건 · 5.3초 *(경선 결과 대신 이전 기사 중심)* | 4건 · 5.7초 |
| 인물 재직 여부 검색 (영어) | 8건 · 1.8초 | 8건 · 1.7초 | 8건 · 6.5초 | 4건 · 4.9초 |
| 대통령 지지율 여론조사 (한국어) | 8건 · 1.5초 | 5건 · 1.9초 | 8건 · 11.6초 | 1건 · 4.7초 |

- 공식 도메인 제한(`federalreserve.gov`, 2026-08-13 09:39 KST 실행)에서는 `exa`(8건·1.1초), `tavily`(8건·2.9초), `openai`(8건·4.2초) 모두 제한 도메인 일치 8/8건을 기록했습니다.

### 3. 웹 본문 토큰 절감 벤치마크: 본문 추출 vs Reranker 구간 선택

위 시사 검색에서 수집한 62개 URL(중복 제거)을 대상으로, 현재 적용된 기준선(**A**: `pydantic-ai[web-fetch]`의 `markdownify` 전체 변환 + 50,000자 cut, 56 URL 합계 `853,963` 토큰) 대비 비교 대상인 **B(`trafilatura` 본문 추출)** 와 **C(chunk + `FlashRank` `ms-marco-MultiBERT-L-12` 선택, 12,000자 budget)** 를 비교했습니다(2026-08-15 측정, `o200k_base` 토큰 기준, PDF 2건·사이트 차단 4건 제외한 **56 URL** 기준; 일시적 DNS 장애 실행은 결과에서 제외).

| 지표 (양쪽 본문 확보 성공 56 URL) | B: trafilatura 본문 추출 | C: FlashRank 구간 선택 |
| --- | ---: | ---: |
| 토큰 절감률 중앙값 | **90.7%** | 74.3% |
| 토큰 절감률 평균 | **72.3%** | 64.3% |
| 총 전달 토큰 (기준선 853,963 대비) | **203,831 (-76.1%)** | 241,852 (-71.7%) |
| 판정 핵심 span 유실 | **3건** *(title 포함 시 **1건**)* | **24건** |
| 실패 시 전문 전달(fail-open) | 10건 *(실제 기사 추출 실패는 1건)* | 0건 |
| URL당 처리 시간 중앙값 | **0.011초** | 2.937초 |
| 추가 배포물 | 없음 (경량 라이브러리) | ~150MB ONNX 모델 + 런타임 |

- **한국어 실패 패턴 발견**: `FlashRank` 선택(C)은 영어 시나리오(Jeff Dean)에서 span 유실이 0건이었지만, 한국어 시나리오에서 `"47.75"`, `"정청래"`, `"김민석"` 등 판정 핵심 사실을 **24건 유실**했습니다(`hani.co.kr`·`edaily.co.kr`·`yna.co.kr`에서 span recall 0%). 영어 중심(MS MARCO) 학습 모델이 한국어 질의-문단 관련도를 제대로 매기지 못한 것이 원인이었으며, 본문 추출(B)을 후속 적용 방식으로 선정했습니다 *(두 후보 모두 벤치마크 비교 대상이며, 현재 런타임 코드는 기준선 `web_fetch`를 유지하고 있습니다)*.
- 설계 및 구현 계획 문서는 [`docs/superpowers/specs/2026-08-14-codex-web-content-selection-benchmark-design.md`](docs/superpowers/specs/2026-08-14-codex-web-content-selection-benchmark-design.md)에 정리되어 있습니다.

### 4. 실모델 라이브 실행 통과율·토큰 비용 기록

라이브 테스트 실행마다 시나리오별 통과 여부, 요청 수, 도구 호출 수, 입력·출력 토큰을 기록했습니다.

| 실행 시각 (KST) | 시나리오 수 | 통과 | 입력 토큰 합계 | 출력 토큰 합계 |
| --- | ---: | ---: | ---: | ---: |
| 2026-08-09 09:22 | 9 | 0 | 2,989,354 | 48,432 |
| 2026-08-09 09:54 | 9 | 2 | 2,469,992 | 56,515 |
| 2026-08-13 11:43 | 6 | 2 | 481,819 | 17,769 |
| 2026-08-13 15:20 | 2 | 1 | 411,770 | 10,552 |

---

## 한계점 및 투명성

- **실모델 라이브 통과율**: 오프라인 단위·통합 테스트(110건)는 모두 통과하지만, 실제 모델과 웹을 호출하는 라이브 시나리오 통과율은 아직 낮습니다(특히 동적 포털·최종 관측 확정 판정이 필요한 부산 최고기온 케이스는 마지막 실행까지 실패). 개선 전 단계의 실패 지표도 그대로 기록해 병목(웹 본문 토큰 과다, 검색 최신성 편차) 분석의 근거로 삼았습니다.
- **미구현 API 영속 계층**: 현재 저장소는 조사·판정 Agent 코어와 CLI 검증에 집중되어 있으며, `POST /v1/resolution-jobs`·SQLite 작업 저장·Webhook 전달은 후속 작업으로 남아 있습니다.
- **AI 도구 활용**: 설계 문서 구체화, 코드 작성, 벤치마크 프로브 스크립트 구현 과정에 AI 코딩 도구(Codex, Claude 등)를 보조 도구로 활용했습니다. 문제 정의, 1차 출처 사실 교차 검증, 평가 지표 선정 및 최종 아키텍처 의사결정은 직접 수행하고 검증했습니다.

---

## 기술 스택 (현재 적용)

현재 저장소의 실행 코드(`src/oracle_agent/`)와 자동화 테스트·CI에 실제로 적용된 기술만 정리했습니다.

- **Language & Tooling**: Python 3.12, `uv`, `just`
- **Agent & LLM**: Pydantic AI (`pydantic-ai[web-fetch]`), Pydantic, OpenAI Responses API *(조사·판정 모델 및 기본 `web_search`)*, Exa `/contents` *(thin/JS 페이지 선택적 fallback)*
- **API & HTTP**: FastAPI *(`/health` 구현)*, Uvicorn, `httpx`, `tenacity`
- **Testing & CI**: `pytest`, Pydantic AI `TestModel` / `FunctionModel` (`ALLOW_MODEL_REQUESTS=False`), GitHub Actions *(수동 라이브 테스트 관측용 dev 의존성: Logfire)*

> 검색 방식 비교용 교체 어댑터(`gemini`, `exa /search`, `tavily`), 본문 축소 벤치마크 비교 대상(`trafilatura`, `FlashRank`), 후속 로드맵 항목(`SQLite`, 비동기 작업 API, Webhook)은 기본 적용 스택에서 제외하고 위 평가·로드맵 섹션에 구분해 기록했습니다.

---

## 실행 및 테스트

### 1. 설치

```bash
uv sync --locked --dev
```

### 2. 단위·통합 테스트 (오프라인, API 키 불필요)

기본 테스트는 `ALLOW_MODEL_REQUESTS=False`로 실제 LLM 호출을 차단하며, `TestModel`/`FunctionModel`과 `monkeypatch`로 110개 테스트를 실행합니다.

```bash
uv run --frozen pytest
```

### 3. CLI 데모 실행 (실제 API 호출)

저장소 루트에 `.env` 파일을 만들고 필요한 API 키를 설정합니다(`.env`는 `.gitignore`에 포함됨).

```dotenv
OPENAI_API_KEY=...
# 선택: 기본값은 openai (비교용 검색 backend: gemini | exa | tavily)
ORACLE_SEARCH_BACKEND=openai
# 선택: JS 렌더링 fallback(EXA_API_KEY) 또는 비교용 검색 backend 키
EXA_API_KEY=...
TAVILY_API_KEY=...
GEMINI_API_KEY=...
# 선택: 라이브 테스트 Logfire trace 전송 (tests/live)
LOGFIRE_TOKEN=...
```

```bash
# 대화형 입력으로 판정 실행
just demo
# 또는
uv run --env-file .env python -m oracle_agent.cli interactive

# 입력 JSON 템플릿 생성 후 파일 기반 판정 실행
just template demo_input.json
just resolve demo_input.json

# 입력 DTO JSON Schema 확인
just schema
```

### 4. 라이브 시나리오 및 검색 Backend 비교 (명시적 opt-in)

```bash
# 실제 모델 + 인터넷 조사 시나리오 실행
./tests/live/run_live_tests.sh

# 검색 backend 4종 라이브 비교 실행
./tests/live/run_search_backend_tests.sh
```

### 5. FastAPI 서버 실행 (`/health`)

```bash
uv run uvicorn oracle_agent.app:app --reload
```

---

## 저장소 구조

```text
.
├── AGENTS.md                        # 프로젝트 원칙, 안전 규칙, 테스트/Git 컨벤션
├── justfile                         # CLI 데모 실행 레시피
├── pyproject.toml                   # 패키지 및 의존성 설정
├── .github/workflows/test.yml       # PR/push 자동 테스트 CI
├── src/oracle_agent/
│   ├── app.py                       # FastAPI 앱 (/health)
│   ├── cli.py                       # 대화형/JSON 파일 기반 판정 CLI
│   ├── models.py                    # InvestigationInput/Result, ResolutionJob DTO
│   └── agents/
│       ├── provider.py              # 공용 HTTP 재시도 transport 및 모델 팩토리
│       ├── search_backends.py       # 기본 OpenAI 검색 및 비교용 교체형 backend (gemini/exa/tavily)
│       ├── searcher.py              # 조사 Agent, SearchTrace 및 조사 안전 gate
│       └── resolver.py              # 판정 Agent 및 resolve() 오케스트레이션
└── tests/
    ├── unit/                        # 모델·재시도·검색 backend·조사/판정 Agent 단위 테스트
    ├── integration/                 # FastAPI 통합 테스트
    └── live/                        # 수동 opt-in 라이브 시나리오 및 실행 스크립트
```
