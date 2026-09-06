# docmesh-kbms Wiki

문서 지식화 시스템 `docmesh-kbms`의 공개 API와 실행 예제입니다.

## 현재 문서 기준

| 항목 | 값 |
|---|---|
| 패키지 버전 | `0.1.0` |
| 기준 소스 커밋 | [`d8a7829`](https://github.com/kyundae-kim/docmesh-kbms/tree/d8a78296262adb3baecdb1cc952495a0d8868b7b) |
| 공개 import 경로 | `kbms.KnowledgeManagement` |
| API 방식 | 모든 facade 작업은 `async`이며 `await`로 호출 |
| 지원 Python | `>=3.11` |

> 이 위키의 API 문서는 위 기준 커밋의 소스와 함께 버전을 식별합니다. 다른 커밋을 사용하는 경우 해당 커밋의 `pyproject.toml` 버전과 API 소스를 함께 확인하세요.

## 문서 목록

- [API Reference](API-Reference) — 생성자, 공개 메서드 7개, 인자·반환 DTO·예외·권한 규칙
- [Examples](Examples) — 비동기 초기화, 업로드/검색/조회/삭제 전체 흐름
- [Versioning and Traceability](Versioning-and-Traceability) — 버전 식별 규칙과 소스 추적표

## 공개 API 경계

패키지 루트의 지원 공개 API는 `kbms.__all__`로 선언된 `KnowledgeManagement` 하나입니다. `kbms.dms`의 클래스는 구현 구성요소이며, 별도 공개 호환성 계약이 필요한 경우가 아니면 직접 사용하지 않습니다.

`KnowledgeManagement`는 host가 생성한 SQLAlchemy engine, MinIO client, Ollama client, Milvus client를 주입받습니다. client의 생성·종료와 트랜잭션 `commit`/`rollback`은 host가 담당합니다.

## 빠른 시작

```python
from kbms import KnowledgeManagement

# 구성과 전체 실행 예제는 [Examples](Examples)를 참조하세요.
```

## 검증 명령

```bash
uv run pytest -q
uv run ruff check kbms test_kbms
```
