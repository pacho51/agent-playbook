# Agent Loop: Цикл агента с ограничителями

Это то, что происходит внутри Stage 9 Generation для настоящих агентов (ReAct). Именно здесь ломаются чаще всего.

```mermaid
flowchart TD
    Start([Start Agent Loop]) --> Init[Initialize Session<br/>counters, limits, budget]

    Init --> G1{Guard 1:<br/>Iteration<br/>Limit?}
    G1 -->|exceeded| Stop1[🛑 Force Final Answer<br/>iteration_limit_message]
    G1 -->|OK| LLM[Call LLM]

    LLM --> G2{Guard 2:<br/>Token<br/>Budget?}
    G2 -->|exceeded| Stop2[🛑 Force Final Answer<br/>token_limit_message]
    G2 -->|OK| Decide{LLM Decision}

    Decide -->|final answer| End([Return Response])
    Decide -->|tool call| G3{Guard 3:<br/>Tool Call<br/>Limit?}

    G3 -->|exceeded| ToolErr[⚠️ Tool Limit Message<br/>to model]
    ToolErr --> AddMsg[Add to context]
    AddMsg --> G1

    G3 -->|OK| G4{Guard 4:<br/>Dangerous or<br/>Anomalous?}

    G4 -->|yes| Human[🧑 Human Approval]
    Human -->|approved| Exec[Execute Tool]
    Human -->|rejected| Rejected[⚠️ Rejection Message<br/>to model]
    Rejected --> AddMsg

    G4 -->|no| Exec
    Exec --> Result[Add Result to Context<br/>APPEND ONLY]
    Result --> G1

    style Init fill:#e2e3e5
    style G1 fill:#fff3cd,stroke:#ffc107
    style G2 fill:#fff3cd,stroke:#ffc107
    style G3 fill:#fff3cd,stroke:#ffc107
    style G4 fill:#fff3cd,stroke:#ffc107
    style LLM fill:#f8d7da,stroke:#dc3545
    style Exec fill:#d1ecf1,stroke:#17a2b8
    style Stop1 fill:#f5c6cb,stroke:#721c24
    style Stop2 fill:#f5c6cb,stroke:#721c24
    style Human fill:#d4edda,stroke:#28a745
    style End fill:#d4edda,stroke:#28a745
```

## 4 ограничителя

| Guard | Что защищает | Значение по умолчанию |
|---|---|---|
| **1. Iteration Limit** | От бесконечного цикла (58 одинаковых ответов) | Code: 25 / Support: 5 / Simple: 5 |
| **2. Token Budget** | От $2.5M счетов | Подбирается по экономике кейса |
| **3. Tool Call Limit** | От зацикленных вызовов одного инструмента | Per-tool: 3-10 |
| **4. Human Approval** | От Terraform Destroy | Все необратимые действия + аномалии |

**Главное правило:** ограничители **в коде**, не в промпте.

---

## KV-cache в цикле

**До 10× экономии** при правильной работе с кэшем.

**Убивают KV-cache:**
- ❌ Timestamp / UUID в начале system prompt
- ❌ Мутация середины контекста
- ❌ Разный порядок ключей в JSON

**Правильно:**
- ✅ Append-only во время цикла
- ✅ Статичный префикс
- ✅ При переполнении — пересобирать целиком (compaction)

---

## Связанные документы

- [Agent Loop Checklist](../02-checklists/agent-loop.md) — подробный чек-лист.
- [Guards Python Template](../03-templates/guards-python.md) — код-сниппеты всех 4 ограничителей.
- [Guards TypeScript Template](../03-templates/guards-typescript.md) — порт на TypeScript.
- [Antipatterns](../05-antipatterns/README.md) — истории, где отсутствие ограничителей стоило $$$.
