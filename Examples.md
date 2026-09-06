# Examples

이 예제는 `docmesh-kbms==0.1.0` 및 기준 커밋 [`d8a78296262adb3baecdb1cc952495a0d8868b7`](https://github.com/kyundae-kim/docmesh-kbms/tree/d8a78296262adb3baecdb1cc952495a0d8868b7) 기준입니다.

## 1. Async facade 구성

host가 인프라 client와 engine의 생명주기를 소유합니다. 아래 예제에서는 SQLite와 Milvus Lite를 사용하지만, 운영 환경에서는 PostgreSQL·Milvus server·MinIO·Ollama endpoint로 교체할 수 있습니다.

```python
from pathlib import Path

import ollama
from minio import Minio
from pymilvus import AsyncMilvusClient
from sqlalchemy.ext.asyncio import create_async_engine

from kbms import KnowledgeManagement


engine = create_async_engine("sqlite+aiosqlite:///kbms.db")
facade = KnowledgeManagement(
    engine=engine,
    minio_client=Minio(
        "localhost:9000",
        access_key="minioadmin",
        secret_key="minioadmin",
        secure=False,
    ),
    bucket_name="kbms-documents",
    ollama_client=ollama.AsyncClient(host="http://localhost:11434"),
    milvus_client=AsyncMilvusClient(uri=str(Path("milvus.db"))),
    embedding_model="bge-m3",
    collection_name="kbms_documents",
    vector_dimension=1024,
    chunk_size=1000,
    overlap=100,
)
```

실제 실행 전 MinIO bucket, Ollama model, Milvus endpoint가 준비되어야 합니다. client 생성·종료는 애플리케이션 host가 관리합니다.

## 2. 업로드 및 지식화 상태 확인

```python
from dms import AccessContext


async def ingest() -> str:
    result = await facade.upload_document(
        content=b"Knowledge management systems organize searchable documents.",
        filename="intro.txt",
        content_type="text/plain",
        title="Knowledge management introduction",
        source_uri="https://example.com/intro",
        owner_id="user-001",
        partition_kind="personal",
        partition_id="user-001",
        created_by="user-001",
        metadata={"team": "platform"},
        access_context=AccessContext(user_id="user-001"),
    )

    status = await facade.get_pipeline_status(result.document_id)
    assert status is not None
    assert status.status == "indexed"
    return result.document_id
```

`upload_document()`은 업로드와 지식화를 모두 끝낸 뒤 반환합니다. 실패 시 pipeline에 `failed`를 기록하고 원본과 색인을 정리한 후 예외를 발생시킵니다.

## 3. 검색과 원본/메타데이터 조회

```python
async def retrieve(document_id: str) -> None:
    context = AccessContext(user_id="user-001")

    hits = await facade.search(
        "searchable document",
        limit=5,
        partition_kind="personal",
        partition_id="user-001",
        access_context=context,
    )
    for hit in hits:
        print(hit.document_id, hit.chunk_index, hit.score, hit.source_uri)
        print(hit.text)

    metadata = await facade.get_document_metadata(
        document_id,
        partition_kind="personal",
        partition_id="user-001",
        access_context=context,
    )
    print(metadata.filename, metadata.status, metadata.metadata)

    original = await facade.get_document_content(
        document_id,
        partition_kind="personal",
        partition_id="user-001",
        access_context=context,
    )
    Path(original.filename).write_bytes(original.content)
```

권한 컨텍스트를 검색에 전달하면 `partition_kind`와 `partition_id`도 반드시 전달해야 합니다. personal partition은 컨텍스트의 `user_id`와 동일해야 합니다.

## 4. cursor pagination

```python
async def list_all_documents() -> list[str]:
    cursor = None
    document_ids: list[str] = []

    while True:
        page = await facade.list_documents(
            partition_kind="personal",
            partition_id="user-001",
            cursor=cursor,
            limit=100,
            access_context=AccessContext(user_id="user-001"),
        )
        document_ids.extend(item.document_id for item in page.items)
        if not page.has_more:
            break
        cursor = page.next_cursor

    return document_ids
```

## 5. 삭제

```python
async def remove(document_id: str) -> None:
    await facade.delete_document(
        document_id,
        partition_kind="personal",
        partition_id="user-001",
        hard_delete=True,
        access_context=AccessContext(user_id="user-001"),
    )

    status = await facade.get_pipeline_status(document_id)
    assert status is not None and status.status == "deleted"
```

삭제는 dms-core 원본뿐 아니라 Milvus vector records도 제거합니다.

## 6. 전체 흐름

```python
async def main() -> None:
    document_id = await ingest()
    await retrieve(document_id)
    await remove(document_id)


# asyncio.run(main())
```

engine과 provider를 종료할 때는 host 코드에서 `await engine.dispose()` 및 각 provider가 제공하는 종료 절차를 호출하세요.
