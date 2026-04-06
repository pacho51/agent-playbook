# Pipeline: Полный конвейер обработки запроса

Все 11 стейджей с направлением потока данных. Главный принцип — **Fail fast, trade поздно**: дешёвые проверки первыми, дорогой LLM-вызов последним.

```mermaid
flowchart TD
    Start([User Request]) --> S1

    subgraph CHEAP["💰 Дешёвая зона — отсекаем мусор"]
        S1[1. Input Validation<br/>пустые строки, мусор, язык]
        S2[2. Input Security<br/>prompt injection, jailbreak]
    end

    subgraph CONTEXT["📚 Сбор контекста"]
        S3[3. Query Enrichment<br/>обогащение окружением]
        S4[4. Memory Retrieval<br/>профиль, предпочтения]
        S5[5. Knowledge Retrieval<br/>RAG, база знаний]
        S6[6. Content Filtering<br/>фильтр грязных данных]
    end

    subgraph PREP["⚙️ Подготовка"]
        S7[7. Context Assembly<br/>сборка окна, бюджет токенов]
        S8[8. Smart Routing<br/>выбор модели]
    end

    subgraph EXPENSIVE["💸 Дорогая зона"]
        S9[9. Generation<br/>LLM вызов / Agent Loop]
    end

    subgraph OUT["✅ Выход"]
        S10[10. Output Security<br/>PII, утечки, политики]
        S11[11. Post-processing<br/>формат, JSON validation]
    end

    S1 -->|валидно| S2
    S1 -->|мусор| Reject1[❌ Reject<br/>0 центов]
    S2 -->|безопасно| S3
    S2 -->|инъекция| Reject2[❌ Block]

    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    S8 --> S9
    S9 --> S10
    S10 --> S11
    S11 --> End([Response to User])

    style CHEAP fill:#d4edda,stroke:#28a745
    style CONTEXT fill:#d1ecf1,stroke:#17a2b8
    style PREP fill:#fff3cd,stroke:#ffc107
    style EXPENSIVE fill:#f8d7da,stroke:#dc3545
    style OUT fill:#e2e3e5,stroke:#6c757d
    style Reject1 fill:#f8d7da,stroke:#dc3545
    style Reject2 fill:#f8d7da,stroke:#dc3545
```

## Экономика fail-fast

Пример для агента с 1M запросов в месяц и 5% мусора:

| Подход | Стоимость |
|---|---|
| Без валидации: 50k мусорных запросов × $0.05 | **$2 500 / месяц** |
| С валидацией: 50k × ~$0 | **$0 / месяц** |

Один `if` с regex в Stage 1 экономит $2 500/мес.

---

## Pipeline Context — поток данных

```mermaid
flowchart LR
    CTX[(Pipeline<br/>Context)]

    S1[Validation] -->|+validated_input| CTX
    S2[Security] -->|+security_flags| CTX
    S3[Enrichment] -->|+enriched_query| CTX
    S4[Memory] -->|+memories| CTX
    S5[Knowledge] -->|+knowledge| CTX
    S6[Filter] -->|+filtered| CTX
    S7[Assembly] -->|+prompt| CTX
    S8[Routing] -->|+model| CTX
    S9[Generation] -->|+response| CTX
    S10[OutSec] -->|+safety| CTX
    S11[Post] -->|+final| CTX

    CTX -.->|snapshot| LOG[(Logs/<br/>Storage)]

    style CTX fill:#fff3cd,stroke:#ffc107,stroke-width:3px
    style LOG fill:#e2e3e5,stroke:#6c757d
```

**Правила:** каждый стейдж **добавляет**, не удаляет. Контекст сериализуемый. Снапшот после каждого стейджа → observability без боли.

---

## Связанные документы

- [Pipeline Checklist](../02-checklists/pipeline.md) — чек-лист по каждому из 11 стейджей.
- [Pipeline Context Template](../03-templates/pipeline-context.md) — код-шаблон контекста.
- [Agent Loop Diagram](./agent-loop.md) — что происходит внутри Stage 9 для агентов.
