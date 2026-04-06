# Шаблон: Ограничители agent loop (Python)

Референсные сниппеты для 4 ограничителей. Адаптируйте под ваш стек — принципы важнее синтаксиса.

## Контекст сессии агента

```python
from dataclasses import dataclass, field
from collections import Counter
from typing import Any

@dataclass
class AgentSession:
    # Guard 1: лимит итераций
    max_iterations: int = 10
    current_iteration: int = 0

    # Guard 2: лимит токенов
    max_tokens_budget: int = 100_000
    tokens_used: int = 0

    # Guard 3: лимит вызовов одного tool
    max_tool_calls_per_session: dict[str, int] = field(default_factory=lambda: {
        "get_weather": 3,
        "get_calendar": 5,
        "search_knowledge": 10,
    })
    tool_call_counts: Counter = field(default_factory=Counter)

    # Guard 4: опасные инструменты
    dangerous_tools: set = field(default_factory=lambda: {
        "place_order", "send_payment", "delete_data", "deploy"
    })

    pipeline_context: dict[str, Any] = field(default_factory=dict)
```

---

## Guard 1: лимит итераций

```python
class IterationLimitExceeded(Exception):
    pass

def check_iteration_limit(session: AgentSession) -> None:
    session.current_iteration += 1
    if session.current_iteration > session.max_iterations:
        raise IterationLimitExceeded(
            f"Достигнут максимум итераций ({session.max_iterations})."
        )

def iteration_limit_message(session: AgentSession) -> str:
    return (
        f"Ты использовал все {session.max_iterations} итераций цикла. "
        f"У тебя достаточно данных — дай финальный ответ прямо сейчас, "
        f"основываясь на том, что уже собрано. Новых tool-вызовов не будет."
    )
```

---

## Guard 2: лимит токенов

```python
class TokenBudgetExceeded(Exception):
    pass

def check_token_budget(session: AgentSession, tokens_this_call: int) -> None:
    session.tokens_used += tokens_this_call
    if session.tokens_used > session.max_tokens_budget:
        raise TokenBudgetExceeded(
            f"Бюджет токенов превышен: {session.tokens_used} / {session.max_tokens_budget}."
        )

def token_limit_message(session: AgentSession) -> str:
    return (
        f"Бюджет токенов исчерпан ({session.tokens_used}/{session.max_tokens_budget}). "
        f"Дай самый краткий финальный ответ на основе уже собранных данных. "
        f"Никаких новых tool-вызовов."
    )
```

---

## Guard 3: лимит вызовов инструмента

```python
class ToolCallLimitExceeded(Exception):
    pass

def check_tool_call_limit(session: AgentSession, tool_name: str) -> None:
    session.tool_call_counts[tool_name] += 1
    limit = session.max_tool_calls_per_session.get(tool_name, 10)
    if session.tool_call_counts[tool_name] > limit:
        raise ToolCallLimitExceeded(
            f"Tool '{tool_name}' вызван {session.tool_call_counts[tool_name]} раз, "
            f"максимум — {limit}."
        )

def tool_limit_message(session: AgentSession, tool_name: str) -> str:
    count = session.tool_call_counts[tool_name]
    limit = session.max_tool_calls_per_session[tool_name]
    return (
        f"Инструмент '{tool_name}' вызван {count} раз, максимум — {limit}. "
        f"Данные от него не изменятся. Используй то, что уже получено, "
        f"или попробуй другой инструмент. Дай финальный ответ, если достаточно."
    )
```

---

## Guard 4: Human-in-the-Loop

```python
class ApprovalRequired(Exception):
    def __init__(self, tool_name: str, params: dict, risk: str):
        self.tool_name = tool_name
        self.params = params
        self.risk = risk

def check_human_approval(
    session: AgentSession,
    tool_name: str,
    params: dict,
) -> None:
    if tool_name in session.dangerous_tools:
        raise ApprovalRequired(
            tool_name=tool_name,
            params=params,
            risk="Необратимое действие.",
        )

    # Детекция аномальных параметров
    if tool_name == "place_order":
        if params.get("quantity", 0) > 50:
            raise ApprovalRequired(
                tool_name=tool_name,
                params=params,
                risk=f"Аномальное количество: {params['quantity']} (обычно < 50).",
            )
        if params.get("total_amount", 0) > 1000:
            raise ApprovalRequired(
                tool_name=tool_name,
                params=params,
                risk=f"Сумма {params['total_amount']} выше дневного бюджета.",
            )
```

---

## Главный цикл агента с ограничителями

```python
def run_agent_loop(session: AgentSession, user_query: str) -> str:
    messages = build_initial_messages(session, user_query)

    while True:
        try:
            check_iteration_limit(session)
        except IterationLimitExceeded:
            messages.append({"role": "system", "content": iteration_limit_message(session)})
            return force_final_answer(messages)

        response = call_llm(messages)

        try:
            check_token_budget(session, response.total_tokens)
        except TokenBudgetExceeded:
            messages.append({"role": "system", "content": token_limit_message(session)})
            return force_final_answer(messages)

        if not response.tool_calls:
            return response.content  # Финальный ответ

        for tool_call in response.tool_calls:
            try:
                check_tool_call_limit(session, tool_call.name)
                check_human_approval(session, tool_call.name, tool_call.params)

                result = execute_tool(tool_call)
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": format_result(result),
                })

            except ToolCallLimitExceeded:
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": tool_limit_message(session, tool_call.name),
                })

            except ApprovalRequired as e:
                approval = request_human_approval(e)
                if approval.granted:
                    result = execute_tool(tool_call)
                    messages.append({
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": format_result(result),
                    })
                else:
                    messages.append({
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": (
                            f"Человек отклонил выполнение {tool_call.name}. "
                            f"Причина: {approval.reason}. "
                            f"Предложи альтернативу или попроси уточнения."
                        ),
                    })
```

---

## Ключевые принципы в коде

1. **Ограничители — исключения, не просто return.** Нельзя случайно проигнорировать.
2. **Сообщения модели содержат конкретику и инструкцию.**
3. **Счётчики живут в сессии.** Сессия сериализуема.
4. **Лимиты конфигурируются на запуск.** Code agent — 25 итераций, customer support — 5.
5. **Append-only messages.** Никогда не мутируйте середину списка — убивает KV-cache.
