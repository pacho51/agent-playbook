# Agent Playbook

> Personal knowledge base для проектирования AI-агентов

---

## Философия

Этот playbook — не просто заметки. Это рабочий инструмент, который должен встречать тебя в момент проектирования, а не лежать в архиве. Каждый документ здесь написан для конкретного момента: перед стартом проекта, во время код-ревью, после инцидента в продакшене.

Материалы основаны на методологии из видео «Анатомия AI-агента» и гайдах Anthropic, OpenAI, Google и «12 факторов агента» от HumanLayer. Но главное — здесь будет накапливаться твой собственный опыт: паттерны, антипаттерны, постмортемы реальных проектов.

Playbook живёт рядом с твоими проектами через git submodule. Это позволяет использовать его как контекст в Claude Desktop/Code при работе над новым агентом и обновлять одновременно во всех проектах.

---

## Как пользоваться

### Сценарий 1: Новый проект

1. Открой [`00-start-here/decision-log.md`](./00-start-here/decision-log.md) — реши, нужен ли вообще агент.
2. Пройди [`00-start-here/before-you-start.md`](./00-start-here/before-you-start.md) — чек-лист до написания кода.
3. Изучи [`01-anatomy/mindmap.md`](./01-anatomy/mindmap.md) — освежи общую картину.
4. Скопируй нужные шаблоны из [`03-templates/`](./03-templates/) в проект.
5. Иди по чек-листам из [`02-checklists/`](./02-checklists/) во время разработки.

### Сценарий 2: Код-ревью существующего агента

1. [`05-antipatterns/README.md`](./05-antipatterns/README.md) — пройдись по списку страшилок.
2. [`02-checklists/pipeline.md`](./02-checklists/pipeline.md) — проверь, что все критичные стейджи на месте.
3. [`02-checklists/agent-loop.md`](./02-checklists/agent-loop.md) — убедись, что есть все 4 ограничителя цикла.

### Сценарий 3: Инцидент в продакшене

1. Залей постмортем в [`06-incidents/`](./06-incidents/) по шаблону пока детали свежи.
2. Проверь, не описан ли этот антипаттерн уже в [`05-antipatterns/`](./05-antipatterns/).
3. Если новый — добавь файл в `05-antipatterns/` и запись в этот README.
4. Если появилось новое правило — обнови [`00-start-here/golden-rules.md`](./00-start-here/golden-rules.md).

---

## Карта папок

| Папка | Содержимое | Когда открывать |
|---|---|---|
| [`00-start-here/`](./00-start-here/) | Decision log, чек-лист до старта, золотые правила | Перед каждым новым проектом |
| [`01-anatomy/`](./01-anatomy/) | Mind map, диаграммы pipeline, agent loop, context window | Когда нужно освежить общую картину |
| [`02-checklists/`](./02-checklists/) | Чек-листы по pipeline, agent loop, tools | Во время разработки и ревью |
| [`03-templates/`](./03-templates/) | System prompt, tool description, guards (Python + TS), pipeline context | Когда начинаешь писать код агента |
| [`04-patterns/`](./04-patterns/) | Паттерны single-agent, multi-agent, workflows | Когда выбираешь архитектуру |
| [`05-antipatterns/`](./05-antipatterns/) | Страшилки из продакшена | При ревью и после инцидентов |
| [`06-incidents/`](./06-incidents/) | Постмортемы моих инцидентов | После каждого инцидента |
| [`07-stack/`](./07-stack/) | Заметки по Claude API, OpenAI API, VS Code | При работе с конкретным инструментом |

---

## Золотые правила

Шесть принципов, которые держать в голове всегда: [`00-start-here/golden-rules.md`](./00-start-here/golden-rules.md)

---

## Как подключить к проекту через git submodule

```bash
# Добавить playbook как submodule в существующий проект
git submodule add git@github.com:pacho51/agent-playbook.git playbook

# Клонировать проект вместе с playbook
git clone --recurse-submodules git@github.com:pacho51/my-project.git

# Обновить playbook во всех проектах до последней версии
git submodule update --remote playbook
```

После подключения файлы playbook будут доступны в папке `playbook/` твоего проекта и их можно подавать как контекст в Claude Desktop/Code.
