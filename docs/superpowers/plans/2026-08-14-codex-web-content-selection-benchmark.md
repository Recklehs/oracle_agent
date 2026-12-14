# Codex 웹 콘텐츠 선택 수동 벤치마크 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 실제 URL의 Pydantic safe fetch 기준선과 FlashRank 원문 passage 선택 결과를 비교하고 token 절감·필수 span 보존 지표를 남기는 수동 CLI를 만든다.

**Architecture:** `tests/live/codex_web_content_selection_benchmark.py` 한 파일이 입력, 안전한 조회, 순수 chunk/선택 로직, 지표 계산과 보고서 출력을 모두 소유한다. 운영 패키지를 import하거나 수정하지 않고 Pydantic AI public `web_fetch_tool`을 직접 구성하며, FlashRank와 tiktoken은 `uv run --with` 실행에서만 주입한다.

**Tech Stack:** Python 3.12, Pydantic AI `web_fetch_tool`, FlashRank `ms-marco-MultiBERT-L-12`, tiktoken `o200k_base`, 표준 라이브러리 `argparse`, `asyncio`, `json`, `pathlib`, `time`.

## Global Constraints

- 생성 파일은 `tests/live/codex_web_content_selection_benchmark.py` 하나뿐이다.
- `src/`, `pyproject.toml`, 운영 prompt와 Agent 설정은 변경하지 않는다.
- 파일명은 `test_*.py` 패턴을 사용하지 않아 일반 `pytest`에서 수집되지 않아야 한다.
- 웹 조회는 public `web_fetch_tool(allow_local_urls=False)`만 사용하고 private SSRF API나 별도 HTTP fetch를 사용하지 않는다.
- 선택 결과는 원문 chunk를 그대로 연결하며 요약·재서술하지 않는다.
- 실행 보고서만 `tests/live/report/codex-web-content-selection-<timestamp>/` 아래에 생성한다.

---

### Task 1: 독립 수동 벤치마크 CLI

**Files:**
- Create: `tests/live/codex_web_content_selection_benchmark.py`

**Interfaces:**
- Consumes: 반복 가능한 `--url`, 필수 `--query`, 반복 가능한 `--required-span`, 선택적인 `--budget-chars`, `--chunk-chars`, `--model-name`, `--report-dir`, `--self-check` CLI 인자
- Produces: `main() -> int`, `_chunk_markdown(text: str, max_chars: int) -> list[str]`, `_select_ranked_chunks(chunks: list[str], rankings: list[dict[str, object]], budget_chars: int) -> tuple[str, list[int], list[float]]`, `_span_metrics(original: str, selected: str, spans: list[str]) -> dict[str, object]`

- [ ] **Step 1: 파일 상단에 prototype 질문과 실행 계약 작성**

  module docstring에 "safe fetch 뒤의 FlashRank passage 선택이 핵심 span을 보존하면서 token을 줄이는가"를 질문으로 명시하고 다음 실행 예를 포함한다.

  ```bash
  uv run --with flashrank --with tiktoken \
    python tests/live/codex_web_content_selection_benchmark.py \
    --url "https://www.python.org/downloads/release/python-3130/" \
    --query "Python 3.13.0 release date" \
    --required-span "Python 3.13.0"
  ```

- [ ] **Step 2: pure chunk와 span 측정 함수 구현**

  `_chunk_markdown`은 빈 줄 경계로 block을 만들고, 긴 block은 줄 경계와 마지막 수단인 고정 길이로 나눈 뒤 `max_chars` 이하의 인접 block을 합친다. 빈 chunk를 만들지 않고 입력 순서를 유지한다.

  `_normalize_for_match`는 `" ".join(text.casefold().split())`을 반환한다. `_span_metrics`는 다음 key를 반환한다.

  ```python
  {
      "status": "evaluated" | "not_evaluated" | "no_spans_in_baseline",
      "required_count": int,
      "present_in_baseline_count": int,
      "preserved_count": int,
      "recall": float | None,
      "missing_from_baseline": list[str],
      "dropped_by_selection": list[str],
      "details": list[dict[str, object]],
  }
  ```

- [ ] **Step 3: ranking 결과에서 budget 내 원문 chunk 선택 구현**

  FlashRank passage의 `id`를 원래 chunk index로 사용한다. score 내림차순으로 각 hit와 앞뒤 한 chunk를 후보에 넣되 `"\n\n"` separator를 포함한 직렬화 길이가 `budget_chars`를 넘는 후보는 건너뛴다. 선택된 index를 정렬해 원문 순서로 연결하고 선택 score 통계를 계산할 수 있도록 hit score 목록을 반환한다.

- [ ] **Step 4: 안전한 fetch와 URL별 benchmark 구현**

  파일 전역 tool은 운영 설정과 같은 다음 public 구성으로 만든다.

  ```python
  _WEB_FETCH_TOOL = web_fetch_tool(
      max_content_length=50_000,
      allow_local_urls=False,
      timeout=15,
      max_download_bytes=10 * 1024 * 1024,
  )
  ```

  `_benchmark_url`은 fetch, chunk, rerank를 각각 `time.perf_counter()`로 측정한다. `BinaryContent`는 `status="binary"`, 예외는 `status="error"`로 기록하고 다른 URL 처리는 계속한다. textual 결과에는 다음 지표를 포함한다.

  ```python
  {
      "url": str,
      "title": str,
      "status": "ok",
      "fetch_seconds": float,
      "chunk_seconds": float,
      "rerank_seconds": float,
      "original_chars": int,
      "selected_chars": int,
      "char_reduction_ratio": float,
      "original_bytes": int,
      "selected_bytes": int,
      "original_estimated_tokens": int,
      "selected_estimated_tokens": int,
      "token_reduction_ratio": float,
      "tokenizer": "o200k_base",
      "total_chunks": int,
      "selected_chunks": int,
      "selected_chunk_ratio": float,
      "score_min": float | None,
      "score_max": float | None,
      "score_mean": float | None,
      "baseline_truncated": bool,
      "required_spans": dict[str, object],
  }
  ```

- [ ] **Step 5: CLI와 보고서 출력 구현**

  `Ranker` cache는 `$XDG_CACHE_HOME/oracle-agent/flashrank` 또는 `Path.home() / ".cache/oracle-agent/flashrank"`를 사용한다. 실행별 디렉터리에 `summary.md`, `metrics.json`, `<번호>-original.md`, `<번호>-selected.md`를 기록한다. 콘솔에는 URL별 token 절감률, span recall, 세 단계 지연과 보고서 경로를 출력한다.

- [ ] **Step 6: built-in synthetic self-check 구현 및 실행**

  `--self-check`는 모델을 생성하거나 네트워크를 호출하지 않고 다음을 assert한다.

  ```python
  chunks = ["intro", "decisive fact", "context", "noise"]
  rankings = [{"id": 1, "score": 0.9, "text": "decisive fact"}]
  selected, indices, _ = _select_ranked_chunks(chunks, rankings, 100)
  assert indices == [0, 1, 2]
  assert selected == "intro\n\ndecisive fact\n\ncontext"
  assert _span_metrics(selected, selected, ["DECISIVE   FACT"])["recall"] == 1.0
  ```

  Run:

  ```bash
  uv run --with flashrank --with tiktoken \
    python tests/live/codex_web_content_selection_benchmark.py --self-check
  ```

  Expected: `self-check: PASS`, exit code 0, 모델 download와 네트워크 요청 없음.

### Task 2: 수집 격리와 실제 URL 검증

**Files:**
- Verify: `tests/live/codex_web_content_selection_benchmark.py`
- Generate: `tests/live/report/codex-web-content-selection-<timestamp>/`

**Interfaces:**
- Consumes: Task 1의 CLI
- Produces: pytest collection 결과와 서로 다른 유형의 공개 URL benchmark 보고서

- [ ] **Step 1: 일반 pytest 수집에서 제외됐는지 확인**

  Run:

  ```bash
  uv run pytest --collect-only -q
  ```

  Expected: 출력된 node ID에 `codex_web_content_selection_benchmark.py`가 없다.

- [ ] **Step 2: Python 공식 릴리스 페이지 실행**

  Run:

  ```bash
  uv run --with flashrank --with tiktoken \
    python tests/live/codex_web_content_selection_benchmark.py \
    --url "https://www.python.org/downloads/release/python-3130/" \
    --query "Python 3.13.0 final release date and release status" \
    --required-span "Python 3.13.0"
  ```

  Expected: `status=ok`, original/selected token과 절감률이 기록되고 required span recall이 1.0이다.

- [ ] **Step 3: Federal Reserve 공식 성명 페이지 실행**

  Run:

  ```bash
  uv run --with flashrank --with tiktoken \
    python tests/live/codex_web_content_selection_benchmark.py \
    --url "https://www.federalreserve.gov/newsevents/pressreleases/monetary20241218a.htm" \
    --query "December 18 2024 FOMC federal funds target range decision" \
    --required-span "4-1/4 to 4-1/2 percent"
  ```

  Expected: `status=ok`, required span recall이 1.0이고 `summary.md`, `metrics.json`, 원문과 선택 Markdown이 생성된다.

- [ ] **Step 4: 결과와 변경 범위 검토**

  Run:

  ```bash
  git status --short
  git diff --check
  ```

  Expected: `src/`와 `pyproject.toml`에 Codex 작업의 변경이 없고 새 benchmark 파일만 구현 변경으로 나타난다. 기존 사용자 변경은 그대로 보존한다.
