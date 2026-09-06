# Versioning and Traceability

## 문서 계약 식별

공개 API 문서는 다음 세 값을 함께 기록합니다.

1. **패키지 버전** — `pyproject.toml`의 `[project].version`
2. **소스 revision** — API가 실제로 구현된 Git commit SHA
3. **공개 import 경로** — 사용자가 import하는 안정적인 경로

현재 문서 기준은 다음과 같습니다.

| 값 | 현재 기준 |
|---|---|
| Package | `docmesh-kbms` |
| Version | `0.1.0` |
| Commit | `d8a78296262adb3baecdb1cc952495a0d8868b7b` |
| Import | `from kbms import KnowledgeManagement` |
| Source | [`kbms/facade.py`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py) |

## API traceability matrix

| 공개 API | 구현 심볼 | 기준 소스 범위 |
|---|---|---|
| facade export | `kbms.KnowledgeManagement` | [`kbms/__init__.py#L2-L4`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/__init__.py#L2-L4) |
| constructor | `KnowledgeManagement.__init__` | [`facade.py#L85-L131`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L85-L131) |
| upload | `KnowledgeManagement.upload_document` | [`facade.py#L149-L188`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L149-L188) |
| status | `KnowledgeManagement.get_pipeline_status` | [`facade.py#L297-L308`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L297-L308) |
| list | `KnowledgeManagement.list_documents` | [`facade.py#L310-L362`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L310-L362) |
| metadata | `KnowledgeManagement.get_document_metadata` | [`facade.py#L364-L405`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L364-L405) |
| content | `KnowledgeManagement.get_document_content` | [`facade.py#L407-L443`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L407-L443) |
| delete | `KnowledgeManagement.delete_document` | [`facade.py#L445-L494`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L445-L494) |
| search | `KnowledgeManagement.search` | [`facade.py#L496-L556`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L496-L556) |
| result DTO | `KnowledgeDocument`, `KnowledgeDocumentPage` | [`dms/dto.py`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/dms/dto.py) |
| pipeline DTO | `PipelineState` | [`dms/pipeline.py#L28-L35`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/dms/pipeline.py#L28-L35) |
| search DTO | `SearchHit` | [`dms/retrieval.py#L9-L18`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/dms/retrieval.py#L9-L18) |

## 변경 시 갱신 규칙

- 공개 메서드의 인자, 반환 타입, 예외, 권한 동작을 바꾸면 패키지 version과 기준 commit을 갱신합니다.
- 문서의 각 signature 옆에는 구현 파일의 pinned commit 링크를 유지합니다.
- 새 공개 API는 `kbms.__all__`와 이 페이지의 traceability matrix, [API Reference](API-Reference), [Examples](Examples)에 동시에 반영합니다.
- 내부 구현 변경으로 공개 계약이 바뀌지 않으면 문서 version을 불필요하게 올리지 않고, 기준 commit만 갱신합니다.
- 호환성이 깨지는 공개 API 변경은 major version, 호환 가능한 기능 추가는 minor version, 호환 가능한 수정은 patch version으로 구분합니다.

## 릴리스 확인 체크리스트

```bash
# source version and revision
uv run python -c 'import importlib.metadata; print(importlib.metadata.version("docmesh-kbms"))'
git rev-parse HEAD

# public export and async contract
uv run python -c 'import inspect; import kbms; from kbms import KnowledgeManagement; print(kbms.__all__); print(inspect.iscoroutinefunction(KnowledgeManagement.search))'

# verification
uv run pytest -q
uv run ruff check kbms test_kbms
```

이 체크 결과의 version, commit, public export가 위키의 현재 기준과 일치해야 합니다.
