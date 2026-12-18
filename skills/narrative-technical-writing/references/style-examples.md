# Style examples

These examples illustrate composition only. Their software behavior is
hypothetical; do not reuse them as evidence about a real system.

## English: component inventory and architectural explanation

### Disconnected inventory

> The request service accepts jobs. The scheduler assigns workers. The worker
> pool executes tasks. The result store keeps outputs.

The names are present, but the reader must infer why the components interact and
what happens over time.

### Connected explanation

> Accepting a job does not mean the system can execute it immediately: all
> workers may already be busy. The scheduler therefore holds accepted jobs until
> a worker becomes available. When it assigns a job, the worker pool runs the
> task and sends its result to the store. This separation lets the system
> acknowledge work before execution finishes, but it also means the caller must
> distinguish acceptance from completion.

The explanation introduces each mechanism when the preceding constraint makes it
relevant, then ends with a consequence for the caller.

## Russian: телеграфный список и связное объяснение

### Разрозненные факты

> Сервис принимает задания. Планировщик выбирает исполнителя. Пул запускает
> задачи. Хранилище сохраняет результат.

Факты точны, но читателю приходится самому восстанавливать порядок работы и
связь между компонентами.

### Связное объяснение

> Принятое задание не всегда можно запустить сразу: все исполнители могут быть
> заняты. Поэтому планировщик удерживает задание, пока один из них не
> освободится. Затем пул запускает задачу и передаёт результат в хранилище.
> Система может подтвердить приём раньше, чем завершится выполнение, поэтому
> вызывающему коду важно различать «задание принято» и «задание выполнено».

Здесь каждое новое звено становится понятным из предыдущего: ограничение
объясняет роль планировщика, а асинхронное завершение — различие между двумя
состояниями для вызывающего кода.

## Keep technical tension honest

Weak:

> Everything worked perfectly until a catastrophic partial result arrived.

Better:

> The simple model assumes a task either succeeds completely or fails. In
> practice, a worker can finish some steps before a later step fails. The system
> must then report partial progress without presenting the task as complete.

The second version derives the complication from an actual class of behavior;
dramatic language adds no explanatory value.
