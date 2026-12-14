# Codex 웹 콘텐츠 선택 수동 벤치마크 설계

- 작성일: 2026-08-14
- 목적: Pydantic AI의 안전한 웹 조회 결과에서 FlashRank로 질문 관련 원문 구간만
  선택했을 때의 token 절감과 핵심 정보 보존 여부를 실제 URL로 측정한다.
- 성격: 운영 반영 전 아이디어 검증용 throwaway prototype

## 범위

이번 단계에서는 `tests/live/codex_web_content_selection_benchmark.py`만 추가한다.
`src/`, `pyproject.toml`, 운영 prompt와 Agent 설정은 변경하지 않는다. 일반 `pytest`가
수집하는 `test_*.py` 이름을 사용하지 않으며, 사용자가 명시적인 CLI 명령으로만 실행한다.

FlashRank와 token 계산기는 프로젝트 의존성에 추가하지 않는다. 다음처럼 `uv --with`로
수동 실행할 때만 설치하고 기존 uv cache를 재사용한다.

```bash
uv run \
  --with flashrank \
  --with tiktoken \
  python tests/live/codex_web_content_selection_benchmark.py \
  --url "https://example.com/page" \
  --query "판정 질문과 종료 조건" \
  --required-span "반드시 보존되어야 하는 문장"
```

여러 URL과 `--required-span`을 반복해서 전달할 수 있다. 모델 이름, chunk 크기와 반환
글자 budget은 실험을 위해 CLI 인자로 바꿀 수 있지만 기본값을 제공한다.

## 데이터 흐름

1. 사용자 URL을 Pydantic AI의 public `web_fetch_tool`로 조회한다. 운영 코드의 private
   fetch 함수나 `pydantic_ai._ssrf`를 import하지 않는다.
2. textual 결과의 Markdown을 기준선으로 보관한다. PDF 등 `BinaryContent`는 선택을
   시도하지 않고 비교 불가 상태로 기록한다.
3. Markdown을 제목·문단·표 경계를 우선해 제한 길이 chunk로 나눈다.
4. FlashRank `ms-marco-MultiBERT-L-12`로 `--query`와 각 chunk의 관련도를 계산한다.
5. 높은 score의 chunk부터 반환 budget을 채우고 바로 앞뒤 chunk를 함께 포함한다.
6. 선택된 chunk를 원문 순서로 복원한다. 내용을 요약하거나 다시 쓰지 않는다.
7. 기준선과 선택 결과를 비교하고 콘솔 및 보고서 파일로 기록한다.

## 출력과 지표

실행마다 `tests/live/report/codex-web-content-selection-<timestamp>/`를 만들고 다음을
저장한다.

- `summary.md`: URL별 사람이 읽는 비교 요약
- `metrics.json`: 후속 집계에 사용할 구조화된 전체 지표
- `<번호>-original.md`: Pydantic fetch 기준선
- `<번호>-selected.md`: FlashRank 선택 결과

URL별 지표는 다음을 포함한다.

- fetch, chunking, reranking 소요 시간
- 기준선·선택 결과의 글자 수와 UTF-8 byte 수
- tiktoken 기반 추정 token 수와 token 절감률
- 전체·선택 chunk 수와 선택 비율
- 선택 score의 최솟값·최댓값·평균
- 각 `--required-span`이 기준선과 선택 결과에 존재하는지
- 기준선에 존재한 required span 중 선택 결과가 보존한 비율
- 기준선에도 없던 span과 선택 과정에서 누락된 span 목록
- Pydantic fetch가 `[Content truncated]`를 반환했는지
- text가 아닌 결과 또는 fetch 실패 상태

required span을 지정하지 않은 실행은 보존율을 평가하지 않고 `not_evaluated`로 명시한다.
span 비교는 대소문자 차이와 연속 공백 차이를 무시한다.

## 오류 처리

- 한 URL의 조회나 선택이 실패해도 다른 URL 측정은 계속하고 URL별 오류를 보고서에 남긴다.
- selector가 빈 결과를 반환하면 선택 실패로 기록하며 전문을 선택 결과인 것처럼 꾸미지 않는다.
- 모델 download가 실패하면 실행을 실패시키고 재실행 명령을 안내한다.
- 보고서는 성공한 데이터와 실패 상태를 모두 저장한다.

## 검증과 판정 기준

일반 pytest에는 새 파일이 수집되지 않는지 `pytest --collect-only`로 확인한다. 네트워크와
모델 download 없이 실행 가능한 built-in synthetic self-check로 chunk 순서, budget,
required-span 계산을 확인하고, 실제 공개 URL 최소 두 개로 end-to-end 실행을 확인한다.

이 prototype은 방법을 자동 승인하지 않는다. 다음 조건을 함께 확인해 사용자가 운영 반영
후보를 선택한다.

- 기준선에 존재하는 필수·반대 증거 span 보존율 100%
- 최종 선택 본문이 원문 문장을 변경하지 않음
- 긴 문서 추정 token 수의 유의미한 감소
- 허용 가능한 fetch와 reranking 지연

조건을 만족한 뒤에도 운영 반영은 별도 작업으로 진행하며, 이 prototype에서 `src/`를
자동 수정하거나 코드를 복사하지 않는다.
