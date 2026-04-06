# Context Window: Слои контекстного окна

Что именно видит модель при вызове — и как это собирается из разных источников.

## Слои окна (снизу вверх)

```mermaid
flowchart BT
    subgraph WINDOW["📦 Context Window (то, что видит модель)"]
        direction TB
        L1[1 System Prompt<br/>фундамент, СТАТИЧНЫЙ]
        L2[2 Knowledge RAG<br/>документы, факты]
        L3[3 Memory<br/>профиль, история]
        L4[4 Tools<br/>описания инструментов]
        L5[5 Conversation History<br/>предыдущие сообщения]
        L6[6 Current User Query<br/>текущий запрос]

        L1 --> L2 --> L3 --> L4 --> L5 --> L6
    end

    style L1 fill:#d4edda,stroke:#28a745,stroke-width:3px
    style L2 fill:#d1ecf1,stroke:#17a2b8
    style L3 fill:#d1ecf1,stroke:#17a2b8
    style L4 fill:#fff3cd,stroke:#ffc107
    style L5 fill:#e2e3e5,stroke:#6c757d
    style L6 fill:#f8d7da,stroke:#dc3545
```

## Token Budget — как укладываться

| Слой | Приоритет | Стратегия при переполнении |
|---|---|---|
| 1. System Prompt | 🔴 Критично | Никогда не обрезать. Если не помещается — переписать короче. |
| 2. Knowledge (RAG) | 🟡 Высокий | Top-K + порог релевантности. Лишнее выбросить. |
| 3. Memory | 🟡 Высокий | Только релевантное текущему запросу. |
| 4. Tools | 🔴 Критично | Не обрезать описания. Вместо этого — routing по группам. |
| 5. History | 🟢 Средний | Sliding window / summarisation / compaction. |
| 6. Query | 🔴 Критично | Никогда не обрезать. |

## KV-cache: что можно и нельзя

**Правила кэша:**

1. **Начало окна = статично.** Никаких timestamp, uuid, session_id в system prompt.
2. **Append-only во время цикла.** Никогда не мутируйте прошлые сообщения.
3. **Стабильный порядок ключей в JSON.** Для вас объект тот же, для кэша — другая строка.
4. **При переполнении — compaction целиком, а не по кусочкам.**

## Важное различие

**Pipeline Context** ≠ **Context Window**.

- **Pipeline Context** — всё, что накопилось в пайплайне (результаты стейджей, метаданные, счётчики). Сериализуется целиком.
- **Context Window** — то, что **реально подаётся модели** на конкретном вызове. Собирается из Pipeline Context через Stage 7 с учётом бюджета токенов.

**Аналогия:** повар держит 20 ингредиентов (Pipeline Context), но в блюдо (Context Window) кладёт только нужные.

---

## Связанные документы

- [Pipeline Diagram](./pipeline.md) — где живёт Context Assembly.
- [Pipeline Context Template](../03-templates/pipeline-context.md) — как устроен сам контекст.
- [System Prompt Template](../03-templates/system-prompt.md) — как писать первый слой окна.
