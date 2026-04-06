# Шаблон: Pipeline Context (контекст пайплайна)

> Контекст пайплайна — это **кровь** вашего агента. Каждый стейдж читает что нужно, добавляет свои результаты.
>
> **Принцип: accumulate, don't delete.**

## Зачем это нужно

1. **Observability.** Любой инцидент → открываете снапшот контекста → видите, что пошло не так.
2. **Recovery.** Агент упал на 7-м стейдже → загружаете контекст и продолжаете с 8-го.
3. **Тестирование.** Сохраняете контекст продакшн-запроса → прогоняете через обновлённый пайплайн локально.
4. **Отладка.** «Почему ответ мусорный?» → «RAG вернул 0 документов» — без этого только гадания.

## Требования

- [ ] **Сериализуемый.** JSON-совместимый, без живых объектов.
- [ ] **Накопительный.** Каждый стейдж добавляет, не удаляет.
- [ ] **Снапшот на любом стейдже.**
- [ ] **Валидируется схемой.**

---

## Схема контекста (Python / Pydantic)

```python
from pydantic import BaseModel, Field
from typing import Any
from datetime import datetime

class StageResult(BaseModel):
    stage_name: str
    started_at: datetime
    finished_at: datetime | None = None
    status: str  # "success" | "skipped" | "error"
    output: dict[str, Any] = Field(default_factory=dict)
    error: str | None = None
    tokens_used: int = 0
    cost_usd: float = 0.0

class PipelineContext(BaseModel):
    request_id: str
    session_id: str
    user_id: str | None = None
    created_at: datetime
    raw_input: str

    stages: list[StageResult] = Field(default_factory=list)

    validated_input: str | None = None
    security_flags: list[str] = Field(default_factory=list)
    enriched_query: str | None = None
    retrieved_memories: list[dict] = Field(default_factory=list)
    retrieved_knowledge: list[dict] = Field(default_factory=list)
    filtered_knowledge: list[dict] = Field(default_factory=list)
    assembled_prompt: list[dict] | None = None
    selected_model: str | None = None
    llm_response: dict | None = None
    final_output: str | None = None

    total_tokens: int = 0
    total_cost_usd: float = 0.0
    cache_hits: int = 0
    cache_misses: int = 0

    def add_stage(self, result: StageResult) -> None:
        """Append-only: never mutate past stages."""
        self.stages.append(result)
        self.total_tokens += result.tokens_used
        self.total_cost_usd += result.cost_usd

    def snapshot(self) -> str:
        return self.model_dump_json(indent=2)
```

---

## Использование в пайплайне

```python
def run_pipeline(raw_input: str, user_id: str) -> str:
    ctx = PipelineContext(
        request_id=generate_id(),
        session_id=get_session(),
        user_id=user_id,
        created_at=datetime.utcnow(),
        raw_input=raw_input,
    )

    ctx = stage_validate_input(ctx)
    save_snapshot(ctx, stage="validate")

    ctx = stage_input_security(ctx)
    ctx = stage_enrich_query(ctx)
    ctx = stage_memory_retrieval(ctx)
    ctx = stage_knowledge_retrieval(ctx)
    ctx = stage_content_filtering(ctx)
    ctx = stage_context_assembly(ctx)
    ctx = stage_smart_routing(ctx)
    ctx = stage_generation(ctx)
    ctx = stage_output_security(ctx)
    ctx = stage_post_processing(ctx)

    save_snapshot(ctx, stage="final")
    return ctx.final_output
```

---

## Золотые правила работы с контекстом

1. **Append-only.** Новые стейджи добавляют данные, не переписывают старые.
2. **Сохраняйте снапшот после каждого значимого стейджа.**
3. **Контекст ≠ окно модели.** Context Assembly берёт из него только нужное и укладывает в бюджет токенов.
4. **Контекст сериализуемый → агента можно остановить и возобновить.**
5. **Строгая схема.** Это и защита от багов, и фундамент для recovery.
