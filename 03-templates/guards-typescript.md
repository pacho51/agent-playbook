# Шаблон: Ограничители agent loop (TypeScript)

Порт Python-шаблона на TypeScript. Те же 4 ограничителя, тот же принцип — ограничители в коде, не в промпте.

## Контекст сессии агента

```typescript
interface ToolCallLimits {
  [toolName: string]: number;
}

interface AgentSession {
  // Guard 1: лимит итераций
  maxIterations: number;
  currentIteration: number;

  // Guard 2: лимит токенов
  maxTokensBudget: number;
  tokensUsed: number;

  // Guard 3: лимит вызовов одного tool
  maxToolCallsPerSession: ToolCallLimits;
  toolCallCounts: Record<string, number>;

  // Guard 4: опасные инструменты
  dangerousTools: Set<string>;

  pipelineContext: Record<string, unknown>;
}

function createAgentSession(overrides?: Partial<AgentSession>): AgentSession {
  return {
    maxIterations: 10,
    currentIteration: 0,
    maxTokensBudget: 100_000,
    tokensUsed: 0,
    maxToolCallsPerSession: {
      get_weather: 3,
      get_calendar: 5,
      search_knowledge: 10,
    },
    toolCallCounts: {},
    dangerousTools: new Set(["place_order", "send_payment", "delete_data", "deploy"]),
    pipelineContext: {},
    ...overrides,
  };
}
```

---

## Guard 1: лимит итераций

```typescript
class IterationLimitExceeded extends Error {
  constructor(public readonly session: AgentSession) {
    super(`Достигнут максимум итераций (${session.maxIterations}).`);
    this.name = "IterationLimitExceeded";
  }
}

function checkIterationLimit(session: AgentSession): void {
  session.currentIteration += 1;
  if (session.currentIteration > session.maxIterations) {
    throw new IterationLimitExceeded(session);
  }
}

function iterationLimitMessage(session: AgentSession): string {
  return (
    `Ты использовал все ${session.maxIterations} итераций цикла. ` +
    `У тебя достаточно данных — дай финальный ответ прямо сейчас, ` +
    `основываясь на том, что уже собрано. Новых tool-вызовов не будет.`
  );
}
```

---

## Guard 2: лимит токенов

```typescript
class TokenBudgetExceeded extends Error {
  constructor(public readonly session: AgentSession) {
    super(
      `Бюджет токенов превышен: ${session.tokensUsed} / ${session.maxTokensBudget}.`
    );
    this.name = "TokenBudgetExceeded";
  }
}

function checkTokenBudget(session: AgentSession, tokensThisCall: number): void {
  session.tokensUsed += tokensThisCall;
  if (session.tokensUsed > session.maxTokensBudget) {
    throw new TokenBudgetExceeded(session);
  }
}

function tokenLimitMessage(session: AgentSession): string {
  return (
    `Бюджет токенов исчерпан (${session.tokensUsed}/${session.maxTokensBudget}). ` +
    `Дай самый краткий финальный ответ на основе уже собранных данных. ` +
    `Никаких новых tool-вызовов.`
  );
}
```

---

## Guard 3: лимит вызовов инструмента

```typescript
class ToolCallLimitExceeded extends Error {
  constructor(
    public readonly toolName: string,
    public readonly count: number,
    public readonly limit: number
  ) {
    super(`Tool '${toolName}' вызван ${count} раз, максимум — ${limit}.`);
    this.name = "ToolCallLimitExceeded";
  }
}

function checkToolCallLimit(session: AgentSession, toolName: string): void {
  session.toolCallCounts[toolName] = (session.toolCallCounts[toolName] ?? 0) + 1;
  const limit = session.maxToolCallsPerSession[toolName] ?? 10;
  const count = session.toolCallCounts[toolName];
  if (count > limit) {
    throw new ToolCallLimitExceeded(toolName, count, limit);
  }
}

function toolLimitMessage(session: AgentSession, toolName: string): string {
  const count = session.toolCallCounts[toolName] ?? 0;
  const limit = session.maxToolCallsPerSession[toolName] ?? 10;
  return (
    `Инструмент '${toolName}' вызван ${count} раз, максимум — ${limit}. ` +
    `Данные от него не изменятся. Используй то, что уже получено, ` +
    `или попробуй другой инструмент. Дай финальный ответ, если достаточно.`
  );
}
```

---

## Guard 4: Human-in-the-Loop

```typescript
interface ApprovalRequiredError {
  name: "ApprovalRequired";
  toolName: string;
  params: Record<string, unknown>;
  risk: string;
}

function isApprovalRequired(error: unknown): error is ApprovalRequiredError {
  return (
    typeof error === "object" &&
    error !== null &&
    (error as ApprovalRequiredError).name === "ApprovalRequired"
  );
}

function checkHumanApproval(
  session: AgentSession,
  toolName: string,
  params: Record<string, unknown>
): void {
  if (session.dangerousTools.has(toolName)) {
    throw {
      name: "ApprovalRequired",
      toolName,
      params,
      risk: "Необратимое действие.",
    } satisfies ApprovalRequiredError;
  }

  // Детекция аномальных параметров
  if (toolName === "place_order") {
    const quantity = params["quantity"] as number | undefined;
    const totalAmount = params["total_amount"] as number | undefined;

    if (quantity !== undefined && quantity > 50) {
      throw {
        name: "ApprovalRequired",
        toolName,
        params,
        risk: `Аномальное количество: ${quantity} (обычно < 50).`,
      } satisfies ApprovalRequiredError;
    }

    if (totalAmount !== undefined && totalAmount > 1000) {
      throw {
        name: "ApprovalRequired",
        toolName,
        params,
        risk: `Сумма ${totalAmount} выше дневного бюджета.`,
      } satisfies ApprovalRequiredError;
    }
  }
}
```

---

## Главный цикл агента с ограничителями

```typescript
interface ToolCall {
  id: string;
  name: string;
  params: Record<string, unknown>;
}

interface LLMResponse {
  content: string;
  toolCalls: ToolCall[];
  totalTokens: number;
}

interface Message {
  role: "user" | "assistant" | "tool" | "system";
  content: string;
  tool_call_id?: string;
}

async function runAgentLoop(
  session: AgentSession,
  userQuery: string
): Promise<string> {
  const messages: Message[] = buildInitialMessages(session, userQuery);

  while (true) {
    // Guard 1: итерации
    try {
      checkIterationLimit(session);
    } catch (e) {
      if (e instanceof IterationLimitExceeded) {
        messages.push({ role: "system", content: iterationLimitMessage(session) });
        return await forceFinalAnswer(messages);
      }
      throw e;
    }

    const response: LLMResponse = await callLLM(messages);

    // Guard 2: токены
    try {
      checkTokenBudget(session, response.totalTokens);
    } catch (e) {
      if (e instanceof TokenBudgetExceeded) {
        messages.push({ role: "system", content: tokenLimitMessage(session) });
        return await forceFinalAnswer(messages);
      }
      throw e;
    }

    if (response.toolCalls.length === 0) {
      return response.content; // Финальный ответ
    }

    for (const toolCall of response.toolCalls) {
      try {
        // Guard 3: лимит вызовов
        checkToolCallLimit(session, toolCall.name);
        // Guard 4: опасные действия
        checkHumanApproval(session, toolCall.name, toolCall.params);

        const result = await executeTool(toolCall);
        messages.push({
          role: "tool",
          tool_call_id: toolCall.id,
          content: formatResult(result),
        });
      } catch (e) {
        if (e instanceof ToolCallLimitExceeded) {
          messages.push({
            role: "tool",
            tool_call_id: toolCall.id,
            content: toolLimitMessage(session, toolCall.name),
          });
        } else if (isApprovalRequired(e)) {
          const approval = await requestHumanApproval(e);
          if (approval.granted) {
            const result = await executeTool(toolCall);
            messages.push({
              role: "tool",
              tool_call_id: toolCall.id,
              content: formatResult(result),
            });
          } else {
            messages.push({
              role: "tool",
              tool_call_id: toolCall.id,
              content:
                `Человек отклонил выполнение ${toolCall.name}. ` +
                `Причина: ${approval.reason}. ` +
                `Предложи альтернативу или попроси уточнения.`,
            });
          }
        } else {
          throw e;
        }
      }
    }
  }
}
```

---

## Ключевые принципы

1. **Ограничители — исключения (`throw`), не просто `return`.** Нельзя случайно проигнорировать в глубоком стеке.
2. **Сообщения модели содержат конкретику и инструкцию.** Не «Ошибка», а «Вызвано N раз из M, используй собранные данные».
3. **Счётчики живут в сессии.** Сессия сериализуема — агент можно остановить и возобновить.
4. **Лимиты конфигурируются на запуск.** Code agent — 25 итераций, customer support — 5.
5. **Append-only messages.** Никогда не мутируйте `messages` в середине — убивает KV-cache.
6. **Строгая типизация.** TypeScript-типы отлавливают несоответствия на этапе компиляции, а не в продакшене.
