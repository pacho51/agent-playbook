# Mind Map: Анатомия AI-агента

Целостная карта всех компонентов. Открывайте, когда нужно освежить общую картину.

```mermaid
mindmap
  root((AI Agent))
    Нужен ли агент
      Workflow vs Agent
      Лестница 7 ступеней
        1 Один вызов LLM
        2 Prompt Chaining
        3 Routing
        4 Parallelisation
        5 Orchestrator Workers
        6 ReAct Agent
        7 Multi-Agent
      Human in the loop
      Human on the loop
      Human out of the loop
    Pipeline
      Fail fast trade поздно
      Input stages
        Validation
        Security
        Enrichment
      Retrieval stages
        Memory
        Knowledge RAG
        Content Filtering
      Preparation
        Context Assembly
        Smart Routing
        Token Budget
      Output stages
        Generation
        Output Security
        Post-processing
      Pipeline Context
        Append only
        Сериализуемый
        Снапшоты стейджей
    System Prompt
      Role and Boundaries
      Rules priority-ordered
      Output Format
      Example
      Версионировать как код
      Статичный префикс для KV-cache
    Agent Loop
      Guards
        Iteration limit
        Token budget
        Tool call limit
        Human approval
      Проблемы
        Потеря контроля
        Взрыв стоимости
        Галлюцинации
        Фантомные вызовы
      Остановка
        Частичный результат
        Эскалация
        Повтор с другими параметрами
      KV-cache
        До 10x экономии
        Убивает timestamp
        Убивает мутация середины
        Append only в цикле
    Tools
      Имя глагол существительное
      Описание для модели
      Строгая JSON Schema
      Ошибки как инструкции
      Максимум 20 на старте
      MCP обработать все ошибки
    Observability
      С первого дня
      Каждый стейдж виден
      Каждый tool call виден
      Cache hit rate главная метрика
      Снапшоты контекста
    Антипаттерны
      50 долларов в 2.5M долларов
      58 одинаковых ответов
      Terraform destroy
      Timestamp убил кэш
      Ограничители в промпте
      Фреймворк сам разберётся
```

## Как читать карту

- **Центр** — сам агент как концепция.
- **Первый уровень** — 7 ключевых областей, которые нужно продумать в любом проекте.
- **Второй и далее уровни** — конкретные подкомпоненты и решения.

## Связанные документы

- [Decision Log](../00-start-here/decision-log.md) — по ветке «Нужен ли агент?»
- [Pipeline Checklist](../02-checklists/pipeline.md) — по ветке «Pipeline»
- [Agent Loop Checklist](../02-checklists/agent-loop.md) — по ветке «Agent Loop»
- [Tools Checklist](../02-checklists/tools.md) — по ветке «Tools»
- [Antipatterns](../05-antipatterns/README.md) — по ветке «Антипаттерны»
- [System Prompt Template](../03-templates/system-prompt.md) — по ветке «System Prompt»
