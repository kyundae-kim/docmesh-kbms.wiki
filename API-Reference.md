# API Reference

## 계약 식별자

- 패키지: `docmesh-kbms`
- 문서 버전: `0.1.0`
- 기준 커밋: [`d8a78296262adb3baecdb1cc952495a0d8868b7b`](https://github.com/kyundae-kim/docmesh-kbms/tree/d8a78296262adb3baecdb1cc952495a0d8868b7b)
- facade 정의: [`kbms/facade.py#L82-L575`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L82-L575)
- 공개 export: [`kbms/__init__.py#L2-L4`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/__init__.py#L2-L4)

이 페이지의 지원 계약은 `kbms.KnowledgeManagement`와 그 공개 메서드입니다. 내부 `kbms.dms.*` 구현 클래스는 이 표의 공개 API에 포함하지 않습니다.

## 생성자

```python
KnowledgeManagement(
    *,
    engine: Engine | AsyncEngine,
    minio_client: Minio,
    bucket_name: str,
    ollama_client: Client | AsyncClient,
    milvus_client: MilvusClient | AsyncMilvusClient,
    access_policy: AccessPolicy | None = None,
    embedding_model: str = "bge-m3",
    collection_name: str = "kbms_documents",
    vector_dimension: int = 1024,
    chunk_size: int = 1000,
    overlap: int = 100,
) -> None
```

| 인자 | 설명 |
|---|---|
| `engine` | SQLAlchemy `Engine` 또는 `AsyncEngine`. async engine을 넣으면 native async provider 경로를 사용합니다. |
| `minio_client` | 원본 문서 저장용 host-owned MinIO client |
| `bucket_name` | dms-core가 사용할 bucket 이름 |
| `ollama_client` | Ollama `Client` 또는 `AsyncClient` |
| `milvus_client` | pymilvus `MilvusClient` 또는 `AsyncMilvusClient` |
| `access_policy` | dms-core 권한 정책. 기본값 `None` |
| `embedding_model` | Ollama embedding model. 기본값 `bge-m3` |
| `collection_name` | Milvus collection. 기본값 `kbms_documents` |
| `vector_dimension` | embedding vector 차원. 기본값 `1024` |
| `chunk_size` | 문자 단위 chunk 크기. 기본값 `1000` |
| `overlap` | 인접 chunk 간 문자 overlap. 기본값 `100` |

`overlap`은 0 이상이며 `chunk_size`보다 작아야 합니다. async 경로에서는 `AsyncEngine`, Ollama `AsyncClient`, Milvus `AsyncMilvusClient` 조합을 사용하세요. 동기 client를 주입하면 호환 동기 adapter가 async facade 내부에서 실행됩니다.

## 공개 메서드 추적표

모든 메서드는 `async def`입니다.

| 메서드 | 소스 | 용도 | 반환 |
|---|---|---|---|
| `upload_document` | [`facade.py#L149-L227`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L149-L227) | 원본 저장 후 텍스트 추출·chunking·embedding·Milvus 색인 | `dms.UploadDocumentResult` |
| `get_pipeline_status` | [`facade.py#L297-L308`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L297-L308) | 지식화 상태 조회 | `PipelineState | None` |
| `list_documents` | [`facade.py#L310-L362`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L310-L362) | partition 내 문서 cursor 목록 조회 | `KnowledgeDocumentPage` |
| `get_document_metadata` | [`facade.py#L364-L405`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L364-L405) | 문서 메타데이터 조회 | `KnowledgeDocument` |
| `get_document_content` | [`facade.py#L407-L443`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L407-L443) | 원본 bytes 조회 | `dms.DocumentContent` |
| `delete_document` | [`facade.py#L445-L494`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L445-L494) | dms-core 문서와 vector chunk 삭제 | provider 결과 객체 |
| `search` | [`facade.py#L496-L556`](https://github.com/kyundae-kim/docmesh-kbms/blob/d8a78296262adb3baecdb1cc952495a0d8868b7b/kbms/facade.py#L496-L556) | semantic search | `list[SearchHit]` |

## 메서드 상세

### `upload_document`

```python
async def upload_document(
    *,
    content: bytes,
    filename: str,
    content_type: str,
    title: str,
    source_uri: str,
    owner_id: str,
    partition_kind: str,
    partition_id: str,
    document_id: str | None = None,
    created_by: str | None = None,
    metadata: dict[str, Any] | None = None,
    access_context: AccessContext | None = None,
) -> UploadDocumentResult
```

`partition_kind`은 `personal` 또는 `group`이고 `partition_id`는 비어 있지 않아야 합니다. `title`과 `source_uri`도 비어 있을 수 없습니다. 원본이 먼저 저장되고, 지원되는 텍스트 MIME 타입이면 같은 content가 지식화됩니다. 지식화 실패 시 pipeline 상태를 `failed`로 기록하고 업로드한 문서를 hard-delete한 뒤 예외를 다시 발생시킵니다.

지원되는 추출 MIME 타입은 현재 구현 기준 `text/plain`, `text/markdown`, `text/html`, `application/json`입니다. 그 밖의 타입은 원본은 저장되지만 지식화할 텍스트가 없어 chunk가 생성되지 않습니다.

### `get_pipeline_status`

```python
await facade.get_pipeline_status(document_id: str) -> PipelineState | None
```

`PipelineState` 필드:

```text
document_id: str
status: str                 # uploaded | indexing | indexed | failed | deleted
chunks_count: int
error: str | None
updated_at: datetime
```

없는 문서 ID는 `None`입니다. 빈 ID는 `ValueError`입니다.

### `list_documents`

```python
await facade.list_documents(
    *,
    partition_kind: str,
    partition_id: str,
    cursor: str | None = None,
    limit: int = 100,
    access_context: AccessContext | None = None,
) -> KnowledgeDocumentPage
```

`KnowledgeDocumentPage`는 `items`, `next_cursor`, `has_more`를 가집니다. 각 `KnowledgeDocument`의 필드는 다음과 같습니다.

```text
document_id: str
filename: str
content_type: str
file_size: int
status: str
created_at: datetime
updated_at: datetime
partition_kind: str
partition_id: str
checksum: str | None
created_by: str | None
metadata: dict[str, Any]
```

### `get_document_metadata`

```python
await facade.get_document_metadata(
    document_id: str,
    *,
    partition_kind: str,
    partition_id: str,
    access_context: AccessContext | None = None,
) -> KnowledgeDocument
```

반환 타입은 `list_documents().items`의 원소와 같습니다.

### `get_document_content`

```python
await facade.get_document_content(
    document_id: str,
    *,
    partition_kind: str,
    partition_id: str,
    access_context: AccessContext | None = None,
) -> DocumentContent
```

`DocumentContent` 필드는 `document_id`, `content: bytes`, `content_type`, `filename`, `size`, `checksum`입니다.

### `delete_document`

```python
await facade.delete_document(
    document_id: str,
    *,
    partition_kind: str,
    partition_id: str,
    hard_delete: bool = False,
    access_context: AccessContext | None = None,
) -> object
```

dms-core 삭제 후 해당 document의 vector records를 삭제하고 pipeline 상태를 `deleted`로 갱신합니다. `hard_delete=True`는 dms-core에 hard delete를 요청합니다.

### `search`

```python
await facade.search(
    query: str,
    *,
    limit: int = 5,
    document_id: str | None = None,
    partition_kind: str | None = None,
    partition_id: str | None = None,
    access_context: AccessContext | None = None,
) -> list[SearchHit]
```

빈 query와 0 이하의 `limit`은 `ValueError`입니다. `SearchHit` 필드:

```text
document_id: str
chunk_index: int
text: str
score: float
start: int | None
end: int | None
source_uri: str | None
```

`access_context`를 전달하는 authorized search에서는 `partition_kind`와 `partition_id`가 모두 필요합니다. personal partition은 `access_context.user_id`와, group partition은 `access_context.groups`와 일치해야 합니다. 불일치하면 `PermissionError`입니다.

## 권한 컨텍스트

`dms.AccessContext`는 dms-core가 제공하는 타입입니다.

```python
from dms import AccessContext

context = AccessContext(
    user_id="user-001",
    tenant="tenant-001",
    groups=frozenset({"engineering"}),
    roles=frozenset({"reader"}),
)
```

문서 작업에 `access_context=context`를 전달하면 dms-core의 접근 정책과 facade의 search partition 검사가 적용됩니다.
