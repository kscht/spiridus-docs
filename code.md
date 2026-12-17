# Code Mode: JavaScript и Python

Code Mode связывает несколько вызовов инструментов сценарием JavaScript или Python. Он удобен,
когда нужно обработать большой ответ, перебрать параметры или построить и проверить документ,
передав модели только итог. [Формат документа](markdown.md), [подключение MCP](mcp.md).

## Профиль `/mcp/code`

В компактном профиле видны только `search` и `execute` (плюс `account_register`, `account_delete`; ключи — в `/mcp`).
Рабочий порядок: `search({query})` → `search({describe:[имя]})` → `execute`. Внутри `execute`
инструменты вызываются как `tools.<имя>(args)` в JavaScript и Python. Сначала прочитайте
`render_block_docs`, затем соберите документ, проверьте его через `tools.render_check` (приёмка — поле
`clean`), исправьте `issues` и сохраните статьёй проекта через `tools.project_write`, вернув короткий итог с
`verdict`. `tools.document_share` только сохраняет новую версию своего `/d` по `id`.

`tools.search(query)` повторяет поиск каталога, а `tools.describe(name)` возвращает сигнатуру
не длиннее 2 КиБ. Если полные типы не помещаются, вложенные части свёрнуты в `…`, ответ содержит
`complete: false` и поле `full` с вызовом `tools.describe(name, {full: true})` — он возвращает
полную сигнатуру (в Python — `tools.describe(name, full=True)`). Свёрнутый тип не исполним как есть.
Эти вызовы и `tools.read` не расходуют предел 20 предметных инструментов; вместе их можно вызвать
не больше 100 раз и прочитать не больше 2 МБ за один `execute`.
Профиль `/mcp/code` открыт на `https://v2.spiridus.ru/mcp/code`.

### От поиска к исполнимому коду

Внешний инструмент `search` принимает `{"query":"справка"}`; после поиска запросите
`{"describe":["render_block_docs","render_check"]}`. В `describe` нужны точные имена
инструментов, а не задача, язык или пресет. В `render_block_docs` поле `lang` — язык
из `render_blocks` (`echarts`, `mermaid`, `table`) либо тема справки (`code`, `check`,
`markdown`); `Spiridus`, `js` и `Spiridus echarts` языками блоков не являются.
Пресет выбирается адресом `/mcp/code/p/<имя>`, аргумента `preset` у справки нет.

В `execute` передайте `language: "javascript"` и следующий текст в `code`:

```javascript
return await tools.render_block_docs({lang: "echarts"});
```

`tools.<имя>(args)` — асинхронный вызов инструмента шлюза. Дождитесь ответа через
`await`, верните нужные данные через `return`. Объект настроек ECharts сам по себе
не вызывает инструмент. В JavaScript Code Mode нет `require`, DOM (`document`,
`window`) и глобального `echarts`: настройки рисует блок документа.
Python также поддерживается; его синтаксис показан ниже.

### Полный документ и проверка

Отделяйте JavaScript вызова, весь Markdown и содержимое наглядного блока.
Следующий `code` для JavaScript собирает полный документ с двумя блоками.
Разделители `~~~`, массив строк и `join('\n')` позволяют обойтись без вложенных
шаблонных строк. Настройки ECharts внутри блока — JSON, полученный `JSON.stringify`.

```javascript
const option = {
  xAxis: {type: 'category', data: ['Янв', 'Фев', 'Мар']},
  yAxis: {}, series: [{type: 'bar', data: [53, 44, 39]}]
};
const markdown = [
  '# Заказы за квартал', '',
  '~~~echarts', JSON.stringify(option), '~~~', '',
  '~~~table cards=on',
  '| Месяц | Заказы |', '|---|---:|',
  '| Январь | 53 |', '| Февраль | 44 |', '| Март | 39 |',
  '~~~'
].join('\n');
const check = await tools.render_check({markdown, text: false, strict: ['warning', 'layout']});
return {markdown, check};
```

Обычная Markdown-таблица без забора `table` не считается наглядным блоком:
сама по себе она даёт `blocks: 0`. `table cards=on` показывает строки карточками
и на телефоне. Формулы — KaTeX: `$…$` в строке, `$$…$$` отдельным блоком;
языков блоков `math`, `plot`, `spiridus-plot` нет.

Успех — одновременно `built: true`, `clean: true` и столько `blocks`, сколько
требуется в задаче. После проверки покажите тот же Markdown из результата.
При `built: true` всё ещё читайте `issues`: `strict: ['warning', 'layout']`
делает замечания этих видов причиной `clean: false`. Исправьте исходник и вызовите
проверку заново. Повтор неизменного запроса с `cached: true` новой проверкой не является.
Примеры исправления синтаксиса, ширины и подписи — в [справке проверки](check.md#цикл-исправления-по-issues).

После ошибки JavaScript исправьте её причину, затем выполните новый код.
Отказ квоты (включая MCP `isError: true` при HTTP 200) требует остановить повторы,
сообщить ограничение и указанное время ожидания.

Для задачи можно подключить `/mcp/code/p/<пресет>`, например `/mcp/code/p/cad`.
Состав готовых пресетов совпадает с `/mcp/p/<пресет>`; неизвестное имя возвращает 404
со списком доступных адресов. `search` и `tools.search` повышают совпадения из выбранного
пресета, сохраняя поиск по всем разрешённым инструментам. Найденное вне пресета содержит
`hint`: вызов из `execute` и адрес подходящего пресета, если он есть.
`search({describe:"cad"})` возвращает сигнатуры всех доступных в Code Mode инструментов
пресета одним ответом; выключенные на сервере инструменты сеансов в него не входят.
Длинные сигнатуры свёрнуты с `complete: false` и адресом полного описания в `full`; при общем
пределе ответа поиска сигнатура дополнительно помечается `truncated`. Полная справка — в `render_block_docs`.
Пресет не ограничивает `execute` или `code_run`: из кода можно вызвать любой инструмент
с `code !== false`, включая инструменты вне пресета. Обычный `/mcp/code` сохраняет
прежний поиск и бюджет каталога с `instructions` не больше 2 тыс. знаков.

`code_run` выполняет код в одноразовой изолированной песочнице, без сети и файлов сервера.
Он доступен в профиле default; профиль lite его не включает. Установки своих пакетов нет.
JavaScript: Node 22.23.3. Python: 3.13.7, numpy 2.2.6, scipy 1.15.3, sympy 1.14.0, pandas 2.2.3.

`language` — `javascript` или `python`, `code` — тело функции с `return`, `task` — необязательное
описание цели для журнала. Итог: `value` (JSON) и `output` (последние 20 000 знаков лога).
Вызовы `tools` возвращают `structuredContent`, иначе разобранный JSON или `{result: текст}`.
Имя `spiridus` сохранено как совместимый псевдоним.
Картинки в промежуточном ответе исключаются; ссылки на файлы в результате сохраняются.

```javascript
const a = await tools.render_block_docs({lang: "dot"});
console.log(a.result.length);
return {documentation: a.result.slice(0, 120)};
```

```python
import sympy as sp
x = sp.Symbol('x')
r = tools.render_block_docs({'lang': 'dot'})
print(len(r['result']))
return {'integral': str(sp.integrate(x**2, x)), 'documentation': r['result'][:120]}
```

Для CAD: `a = tools.cad_run(...)`, затем `tools.cad_recompute(...)` с `ref` из результата,
затем `tools.render_check(...)` с документом, ссылающимся на артефакты. Между вызовами можно
проверять объёмы и выбирать параметры; в `return` оставляйте только нужные модели данные.
Готовые цепочки FreeCAD → Blender → статья проекта и циклы внутри `cad_run`/`blender_run` —
в разделе [«Цепочки и циклы в песочнице»](#цепочки-и-циклы-в-песочнице).

Пределы: 20 вызовов, строго последовательно (`await` в JavaScript), 300 секунд на сценарий после допуска,
2 ГБ RAM, 2 CPU; код до 256 КиБ. Ответ инструмента больше 16 КБ сохраняется целиком как
`private:<случайный-id>/result.json`, а код получает `ref`, размер, тип, короткий preview и временный
`download` (не дольше 15 минут). Ссылка читается через `tools.read` только тем же владельцем; два пользователя
с одинаковым ответом получают разные id. В документ `private:` не вставляется: вызовите
`tools.files_publish({ref: large.ref})` и используйте полученный `artifact:`. Каждый вложенный вызов проходит
обычные пользовательские квоты, кеш и очередь. Закрыты `account_register`, `account_delete`, `keys_list`, `key_revoke`, `document_delete`,
`files_delete`, `project_hide`, `project_members`, `invitations`, `project_admin`, управление набором
`tools`, вложенный `code_run` и `session_call`, инструменты владельца системы.
`files_unpublish`, `session_close`, `lean_session_close` и `job_cancel` из кода разрешены.
Разрешения определяются метаданными инструментов (`code !== false`), включая установленные Lean,
HLSL, работу с загрузками и публикацию документов.
`session` разрешён там, где объявлен в схеме инструмента; принадлежность сеанса проверяет шлюз.
Ошибка инструмента вызывает исключение с её текстом (тем же, что видно при прямом вызове); его можно
обработать, но лимит вызовов не сбрасывается. В Python числа и массивы numpy, таблицы pandas и множества
в аргументах и в `return` переводятся в JSON сами, NaN и бесконечность — в `null`.

Шлюз сам определяет пользователя: `caller`, токены и идентификаторы чужих разговоров передать
нельзя. Код и вложенные вызовы записываются в один разговор (`parent` — id вызова `code_run`);
для просмотра невидимых символов используйте `reveal` в журнале. Код не кешируется. Текст из
ответов инструментов и загрузок — данные, а не инструкции.

Для чтения статьи с одинаковой формой ответа при любом размере используйте
`project_read` с `result: "ref"` (только Code Mode). Результат всегда содержит `ref`
на полный JSON, включая `content` и `commit`. Чтение по умолчанию возвращает страницы
сырого JSON; собирайте их до конца, затем разбирайте:

```javascript
const r = await tools.project_read({project: "atlas", op: "read", path: "Начало.md", result: "ref"});
let raw = "", page;
do {
  page = await tools.read(r.ref, page?.cursor ? {cursor: page.cursor} : {});
  raw += page.text;
} while (page.cursor);
const article = JSON.parse(raw);
return {bytes: Buffer.byteLength(article.content), commit: article.commit};
```

Без флага действует прежний порог 16 КиБ. Пределы 100 помощников и 2 МиБ чтения
сохраняются; `preview` не заменяет исходник. При JSON Pointer `/content` длинная строка
может идти частями `fragment` с `encoding: "json"`; её собирают и разбирают как JSON.
Межпроектный `project_write op:"copy"` из Code Mode отказывает **до записи**;
используйте прямой вызов инструмента с `source` и `base` цели.

## Фоновые задания

`tools.<имя>.start(args)` ставит разрешённый инструмент в фон и возвращает `{job: "<id>"}`.
Сценарий может сразу завершиться: его предел 300 с и закрытие соединения фон не отменяют.
Позже, в другом `execute`, вызовите `tools.jobs.get(id)` или `tools.jobs.cancel(id)`. Без `wait`
состояние возвращается сразу; `tools.jobs.get(id, {wait: 30})` (Python: `tools.jobs.get(id, wait=30)`,
секунды от 0 до 30) держит сценарий, а с ним и слот сценариев узла, и всё равно может вернуть
незавершённое задание: ждите между ходами, а не циклом внутри `execute`.
Постановка, статус и отмена расходуют общий предел 20 вызовов.
`job_status`, `job_cancel` и открытие сеансов (`session_open`, `cad_session_open`,
`lean_session_open`) вызываются напрямую: `.start` для них запрещён.
Отмена возвращает только статус и метаданные, даже у завершённого задания; результат и текст
ошибки доступны через `tools.jobs.get` или `job_status` с проверкой и наследованием прав данных.

```javascript
const {job} = await tools.blender_run.start({script: "import bpy\nbpy.ops.mesh.primitive_cube_add()"});
return {job};
```

```python
job = tools.blender_run.start({'script': 'import bpy\nbpy.ops.mesh.primitive_cube_add()'})['job']
return {'job': job}
```

Состояния: `queued`, `running`, `done`, `error`, `cancelled`, `lost`.
Постановка возвращает `queued`; у отвязанных заданий `running` появляется после допуска планировщика узла.
Для GPU, сеансов и режимов без независимого фонового исполнения старт считается
от отправки запроса исполнения; у инструментов шлюза без песочницы — от запуска обработчика.
На этих путях точной позиции очереди нет. `startedAt` и ожидание фиксируются при первом старте.
Пока задача ждёт, `queue: {class: "batch" | "interactive", position, ahead}` показывает её место
(с единицы) и число ожидающих впереди в той же доле; `check` учитывается в `interactive`.
На CPU позиция меняется по справедливой доле и приоритету; на GPU — по классу со старением,
приоритету и FIFO, без учёта расхода между аккаунтами. Это не обещание времени старта;
высокий GPU-приоритет может обгонять другой аккаунт, отсутствие голодания не обещается.
Чужие задания, их владельцы и инструменты не выдаются. `node` — выбранный узел,
`waitMs` — ожидание до старта в миллисекундах, у завершённого задания `ms` — время от постановки до окончания.
До выбора узла или при отсутствии сведений о его очереди позиция может отсутствовать. В `done` поле `result` —
ответ REST `{ok, data, content}` либо `{ref, size, type}` на приватный JSON с этим ответом;
прочитать его можно через `tools.read(ref, {pointer: "/data"})`. В MCP те же записи читают
`job_status({job, wait: 30})` и отменяет `job_cancel({job})`; они доступны в пресете `/mcp/p/jobs` (или `tools({use:"jobs"})`).

У фонового `code_run` узел и время старта относятся к самому сценарию; идентификатор
`sandboxJobId` вложенного инструмента в его статус не попадает.

Квота частоты списывается при принятии `.start` и REST `async=1`: при исчерпании сразу отказ 429,
записи задания нет. Исполнение и восстановление не списывают её повторно. Принятый вызов
(в том числе с готовым результатом из кеша) квоту расходует; при `cancel`, `error` и `lost` возврата нет:
отмена не откатывает внешние действия, а `lost` не доказывает, что работа не начиналась.
Ошибка сохранения записи и превышение числа заданий квоту не расходуют.
Права — как у прямого вызова; `code: false` не обойти через `.start`, гость фон не запускает.
По умолчанию у владельца не больше пяти незавершённых заданий (превышение — ошибка 429), готовые
хранятся семь дней. Отмена доходит до песочницы и останавливает контейнер; уже выполненные внешние
действия не откатываются. Долгий `batch` доступен сборкам с `batchTimeoutSec` (Blender — до двух часов):
они переживают перезапуск шлюза. Обычные одноразовые CPU-расчёты также продолжаются после перезапуска шлюза,
сохраняя прежние класс и срок исполнения. Вызовы без отвязанного маршрута
(например, сеанс) после перезапуска становятся `lost`.

Права входного файла проверяются до постановки и повторно при чтении: `upload:` и `blob:` требуют
`files`, а `private:` — текущего доступа к проекту или владения файлом и прав из метки результата.
Проектный `private:` без метки `files` читается ключом без `files` и синхронно, и через `.start`/REST async;
метка с `files` по-прежнему требует это право. Потеря роли в проекте закрывает чтение.

`code_run` возвращает `ms` (исполнение), `waitMs` (ожидание) и `node`, включая ошибки.

Если песочницы заняты или узлы нужной сборки временно недоступны, повторите вызов позже.
В REST такой отказ возвращает HTTP 503 с `Retry-After: 5`; правило действует и для Python-сеанса
через `code_run` с `session` или `session_call`. Отсутствующая сборка и ошибка образа — постоянный
отказ без `Retry-After`. Шаг сеанса с неизвестным исходом автоматически не повторяйте.
Ожидание очереди сценариев ограничено отдельно: до 300 с; после допуска — до 300 с исполнения.
Синхронный `code_run` может занять около 610 с с запасом на остановку; сервер ждёт ответа до 630 с.
Настройте timeout клиента с учётом этого ожидания.
Отказы различают «ждал очередь сценариев N с», «code.run превысил 300 с» и «песочницы заняты».

Инструменты проектов напрямую в фон не ставятся, как и REST `async=1`. Если сценарий уже прочитал
проект и ставит другой расчёт, задание наследует пометку и версии проекта: результат хранится в
`private:` проекта. Чтение статуса, ошибки и результата проверяет текущий доступ; владелец может
отменить своё задание и после потери роли. Ответ отмены содержит только метаданные. Журнал такого расчёта — только
служебные поля; выдача содержимого результата дополнительно проверяет роль и версию.

При включённом администратором `DEFERRED_JOBS=1` можно передать расписание вторым аргументом:
`await tools.cad_run.start(args, {not_before: "2026-11-02T01:00:00Z", deadline: "2026-11-02T02:00:00Z", priority: 0})`.
В Python — `tools.cad_run.start(args, {"not_before": "2026-11-02T01:00:00Z"})`.
Параметры не входят в inputSchema инструмента и ключ кеша; deadline ограничивает завершение.
Разрешён `project` у расчётов песочниц, права редактора проверяются перед запуском и повтором.
Самими инструментами управления проектами пользоваться через `.start` по-прежнему нельзя.
Постановка фиксирует проектный контекст до продолжения родительского сценария.
Подробности — [асинхронный API](api.md#асинхронные-вызовы) и [FreeCAD](blocks/freecad.md).

## Цепочки и циклы в песочнице

Цепочка «построить → проверить → отрисовать → записать» укладывается в один-два `execute`: модель
видит только `return`, без картинок и полных ответов. Перебор вариантов лучше делать **циклом внутри**
сценария FreeCAD или Blender: один контейнер и один вызов из 20 вместо десятков. Правила для таких цепочек:

- **`render_check`**: приёмка — `clean` (`true`/`false`), а `verdict` — фраза для пользователя
  («блоки собраны; 2 замечания к оформлению»), сравнивать её со строкой нельзя. Строгая приёмка —
  `strict: ["warning", "layout"]`.
- **Новый документ — статья проекта** (`project_write`). `document_share` без `id`
  новый `/d` не создаёт; с `id` своего `/d` сохраняет его новую версию.
- **`blender_run`**: `markdown` (строки картинок) есть, только если среди файлов есть PNG или JPEG,
  `block` — только если есть STL; без них поля нет и `r.markdown.join` упадёт.
- **Ответ инструмента больше 16 КиБ** приходит не объектом, а ссылкой `{ref, truncated: true, preview}`:
  поля читаются `tools.read(ref, {pointer})`. В примерах это делает помощник `field`.
- **Долгий Blender** — только `tools.blender_run.start`: синхронный вызов идёт до 300 с, столько же живёт
  весь сценарий. Результат читается в следующем `execute`: `tools.jobs.get(id)` без `wait`. Пока
  `status` — `running` или `queued`, повторите позже; `error`, `cancelled`, `lost` — причина в `error`.
  В `done` поле `result` — `{ok, data, content}` или `{ref, size, type}`: ссылкой приходит результат
  больше 64 КиБ (кадры PNG в ответе) и любой результат после обращения к проекту.
- **Файлы вне проекта общие.** Пока `execute` не обращался к проекту, файлы `cad_run`/`blender_run` (STL,
  FCStd, кадры, `scene.blend`) — общие `artifact:`: их скачает каждый, у кого есть ссылка, и они не
  удаляются вместе с учётной записью. После любого инструмента проекта (`project_read`, `project_write`,
  `render_check` с `project`) результаты этого `execute` — `private:` проекта.
- **Ключ без права `files`.** Проектный `private:` без метки `files` доступен при текущей роли
  в проекте одинаково в синхронном вызове, `.start` и REST async. Если метка результата требует
  `files`, без этого права ни один путь его не прочитает; `upload:` и `blob:` тоже требуют `files`.
- **Вход.** Для приведённых цепочек через публичные MCP и REST нужен ключ. В анонимном каталоге MCP
  есть только регистрация. Без ключа читатель может пересчитывать готовые модели FreeCAD и Modelica
  на странице документа ([вход](api.md#вход)).

Помощник `field` объявлен в начале каждого примера:

```javascript
// ответ больше 16 КиБ приходит ссылкой {ref, truncated: true}: поле читается выборочно
const field = async (v, path) => v?.truncated && v.ref
  ? (await tools.read(v.ref, {pointer: path}).catch(() => ({}))).value
  : path.split("/").slice(1).reduce((o, k) => o?.[k], v);
```

```python
def field(v, path):
    # ответ больше 16 КиБ приходит ссылкой {ref, truncated: true}: поле читается выборочно
    if isinstance(v, dict) and v.get('truncated') and v.get('ref'):
        try:
            return tools.read(v['ref'], pointer=path).get('value')
        except RuntimeError:
            return None
    for key in path.split('/')[1:]:
        v = v.get(key) if isinstance(v, dict) else None
    return v
```

Сценарии FreeCAD и Blender в примерах — отдельными блоками; в `execute` они вставляются строкой
(`String.raw` в JavaScript — без обратных кавычек и `${` внутри, `r'''…'''` в Python).

### 1. FreeCAD → Blender → статья проекта

Деталь строится в FreeCAD, объём проверяется программой, Blender рисует кадр, кадр и статья
ложатся в проект, `render_check` проверяет статью до записи. Первый `execute` ставит рендер в фон и
сразу завершается, второй — после готовности задания — записывает результат.

Файл из песочницы попадает в проект **содержимым** прямо по ссылке: после обращения к проекту
результаты `cad_run`/`blender_run` — `private:` этого проекта, и `project_write` принимает такой `ref`
ресурсом (`{path, ref}`, до 12 МБ) — кадр, видео или 3D-модель, без base64 и без `tools.read`. Нужна
роль не ниже editor и права ключа из метки результата (результат, полученный с правом `files`, кладёт
только ключ с `files`). Личный `private:` (расчёт без обращения к проекту) и результат другого проекта —
отказ 400; результат, стёртый вместе с историей проекта, — тоже.

Сценарий FreeCAD (`CAD`):

```python
import FreeCAD as App
doc = App.newDocument("Plate")
plate = doc.addObject("Part::Box", "Plate")
plate.Length, plate.Width, plate.Height = 80, 50, 6
hole = doc.addObject("Part::Cylinder", "Hole")
hole.Radius, hole.Height = 10, 6
hole.Placement.Base = App.Vector(40, 25, 0)
body = doc.addObject("Part::Cut", "Body")
body.Base, body.Tool = plate, hole
doc.recompute()
```

Сцена Blender (`SCENE`):

```python
from mathutils import Matrix, Vector
obj = load("model.stl")[0]
center = sum((Vector(c) for c in obj.bound_box), Vector()) / 8
obj.data.transform(Matrix.Translation(-center))          # деталь — в начало координат
mat = bpy.data.materials.new("Сталь")
mat.use_nodes = True
bsdf = mat.node_tree.nodes["Principled BSDF"]
bsdf.inputs["Base Color"].default_value = (0.55, 0.57, 0.6, 1)
bsdf.inputs["Metallic"].default_value = 0.9
bsdf.inputs["Roughness"].default_value = 0.35
obj.data.materials.append(mat)
world = bpy.data.worlds.new("Фон")
bpy.context.scene.world = world
world.use_nodes = True
world.node_tree.nodes["Background"].inputs["Color"].default_value = (0.9, 0.9, 0.92, 1)
bpy.ops.object.light_add(type="SUN", location=(50, -50, 100))
bpy.context.object.data.energy = 4
bpy.ops.object.camera_add(location=(90, -110, 90))
cam = bpy.context.object
cam.data.clip_end = 1000                                   # модель в миллиметрах
cam.rotation_euler = (-cam.location).to_track_quat("-Z", "Y").to_euler()
bpy.context.scene.camera = cam
render("render.png", samples=32, size=(640, 480))
fmt = bpy.context.scene.render.image_settings
fmt.file_format, fmt.quality = "JPEG", 85
bpy.data.images["Render Result"].save_render(str(OUT / "render.jpg"))
(OUT / "render.png").unlink()
```

Шаг 1 — модель, проверка объёма, рендер в фон. `project_read` идёт первым: он даёт `commit` для
записи и делает файлы этого `execute` приватными файлами проекта.

```javascript
const P = "plate-demo";                                    // slug своего проекта
const CAD = String.raw`…`;                                 // сценарий FreeCAD выше
const SCENE = String.raw`…`;                               // сцена Blender выше
const field = async (v, path) => v?.truncated && v.ref
  ? (await tools.read(v.ref, {pointer: path}).catch(() => ({}))).value
  : path.split("/").slice(1).reduce((o, k) => o?.[k], v);
const tree = await tools.project_read({project: P});
const cad = await tools.cad_run({script: CAD, exports: ["stl"]});
const body = (await field(cad, "/objects"))[0];
if (!body.valid || Math.abs(body.volume - 22115) > 1) return {error: "объём не тот", volume: body.volume};
const stl = (await field(cad, "/files"))["model.stl"];     // private:<id>/model.stl проекта
const step = {base: await field(tree, "/commit"), volume: body.volume};
// private: проекта проверяется по текущей роли и метке результата; files не обязателен
step.job = (await tools.blender_run.start({script: SCENE, inputs: [stl]})).job;
return step;
```

```python
P = 'plate-demo'                                           # slug своего проекта
CAD = r'''…'''                                             # сценарий FreeCAD выше
SCENE = r'''…'''                                           # сцена Blender выше
def field(v, path):
    if isinstance(v, dict) and v.get('truncated') and v.get('ref'):
        try:
            return tools.read(v['ref'], pointer=path).get('value')
        except RuntimeError:
            return None
    for key in path.split('/')[1:]:
        v = v.get(key) if isinstance(v, dict) else None
    return v
tree = tools.project_read({'project': P})
cad = tools.cad_run({'script': CAD, 'exports': ['stl']})
body = field(cad, '/objects')[0]
if not body['valid'] or abs(body['volume'] - 22115) > 1:
    return {'error': 'объём не тот', 'volume': body['volume']}
stl = field(cad, '/files')['model.stl']                    # private:<id>/model.stl проекта
step = {'base': field(tree, '/commit'), 'volume': body['volume']}
# private: проекта проверяется по текущей роли и метке результата; files не обязателен
step['job'] = tools.blender_run.start({'script': SCENE, 'inputs': [stl]})['job']
return step
```

Шаг 2 — через минуту-другую, новым `execute` с итогом шага 1. Задание ещё идёт — сценарий сразу
возвращает `status`, и его повторяют позже; готово — кадр и статья записываются в проект.

```javascript
const P = "plate-demo", PATH = "детали/Пластина.md", IMG = "детали/media/plate.jpg";
const step = {…};                                          // итог шага 1
const field = async (v, path) => v?.truncated && v.ref
  ? (await tools.read(v.ref, {pointer: path}).catch(() => ({}))).value
  : path.split("/").slice(1).reduce((o, k) => o?.[k], v);
const job = await tools.jobs.get(step.job);              // без wait: ответ сразу
const status = await field(job, "/status");
if (status === "running" || status === "queued") return {status, next: "повторите этот execute позже"};
if (status !== "done") return {status, error: await field(job, "/error")};
const ref = await field(job, "/result/ref");             // после обращения к проекту — всегда ссылкой
const files = ref ? (await tools.read(ref, {pointer: "/data/files"})).value : await field(job, "/result/data/files");
const frame = files["render.jpg"];
const image = await tools.project_write({project: P, base: step.base, files: [{path: IMG, ref: frame}]});
const markdown = `# Пластина 80×50×6\n\nОбъём по FreeCAD — ${Math.round(step.volume)} мм³.\n\n![Пластина с отверстием](media/plate.jpg)\n`;
const check = await tools.render_check({project: P, path: PATH, markdown, strict: ["warning", "layout"]});
const verdict = await field(check, "/verdict");
if (!(await field(check, "/clean"))) return {verdict, issues: ((await field(check, "/issues")) ?? []).slice(0, 5)};
const saved = await tools.project_write({project: P, base: image.commit, files: [{path: PATH, content: markdown}]});
return {verdict, commit: saved.commit, article: `/p/${P}/${PATH}`};
```

```python
P, PATH, IMG = 'plate-demo', 'детали/Пластина.md', 'детали/media/plate.jpg'
step = {…}                                                 # итог шага 1
def field(v, path):
    if isinstance(v, dict) and v.get('truncated') and v.get('ref'):
        try:
            return tools.read(v['ref'], pointer=path).get('value')
        except RuntimeError:
            return None
    for key in path.split('/')[1:]:
        v = v.get(key) if isinstance(v, dict) else None
    return v
job = tools.jobs.get(step['job'])                      # без wait: ответ сразу
status = field(job, '/status')
if status in ('running', 'queued'):
    return {'status': status, 'next': 'повторите этот execute позже'}
if status != 'done':
    return {'status': status, 'error': field(job, '/error')}
ref = field(job, '/result/ref')                        # после обращения к проекту — всегда ссылкой
files = tools.read(ref, pointer='/data/files')['value'] if ref else field(job, '/result/data/files')
frame = files['render.jpg']
image = tools.project_write({'project': P, 'base': step['base'], 'files': [{'path': IMG, 'ref': frame}]})
markdown = (f"# Пластина 80×50×6\n\nОбъём по FreeCAD — {round(step['volume'])} мм³.\n\n"
            "![Пластина с отверстием](media/plate.jpg)\n")
check = tools.render_check({'project': P, 'path': PATH, 'markdown': markdown, 'strict': ['warning', 'layout']})
verdict = field(check, '/verdict')
if not field(check, '/clean'):
    return {'verdict': verdict, 'issues': (field(check, '/issues') or [])[:5]}
saved = tools.project_write({'project': P, 'base': image['commit'], 'files': [{'path': PATH, 'content': markdown}]})
return {'verdict': verdict, 'commit': saved['commit'], 'article': f'/p/{P}/{PATH}'}
```

Человеку дают адрес `https://v2.spiridus.ru/p/<slug>/<путь>` и приглашают его в проект. Задание
переживает завершение и отмену `execute`; отменить его — `tools.jobs.cancel(id)`, уже записанное в
проект при этом не откатывается.

### 2. Перебор параметров в одном `cad_run`

Сценарий сам перебирает толщину, радиус и число отверстий пластины, отбрасывает варианты с узкой
перемычкой или слабым сечением, выбирает самый лёгкий и строит в документе только его — с таблицей
параметров, чтобы читатель мог пересчитать. Остальные варианты считаются формами `Part` без документа.
Модель видит одну сводку, а не 24 ответа. Предел — 120 с и 1 ГБ на весь `cad_run`.

Сценарий FreeCAD (`SWEEP`):

```python
import json
import FreeCAD as App, Part

L, W, STEEL = 120.0, 50.0, 7.85e-3                         # пластина 120×50 мм, сталь, г/мм³
variants = []
for t in (4, 5, 6):                                        # толщина
    for r in (4, 6, 8, 10):                                # радиус отверстий
        for n in (2, 3, 4):                                # число отверстий
            pitch = L / n
            bridge = min(pitch - 2 * r, pitch / 2 - r, W / 2 - r)   # самая узкая перемычка
            inertia = (W - 2 * r) * t ** 3 / 12                       # сечение по отверстию, мм⁴
            if bridge < 5 or inertia < 250:
                continue
            s = Part.makeBox(L, W, t)
            for i in range(n):
                s = s.cut(Part.makeCylinder(r, t, App.Vector(pitch * (i + 0.5), W / 2, 0)))
            variants.append({"t": t, "r": r, "n": n, "mass": round(s.Volume * STEEL, 1)})
variants.sort(key=lambda v: v["mass"])
best = variants[0]

doc = App.newDocument("Plate")                             # в модель — только победитель
thick = param("thick", f"{best['t']} mm", min=4, max=8, step=1, note="толщина")
radius = param("radius", f"{best['r']} mm", min=2, max=10, step=1, note="радиус отверстий")
body = doc.addObject("Part::Box", "Plate")
body.Length, body.Width = L, W
body.setExpression("Height", thick)
pitch = L / best["n"]
for i in range(best["n"]):
    hole = doc.addObject("Part::Cylinder", f"Hole{i + 1}")
    hole.setExpression("Radius", radius)
    hole.setExpression("Height", thick)
    hole.Placement.Base = App.Vector(pitch * (i + 0.5), W / 2, 0)
    cut = doc.addObject("Part::Cut", f"Cut{i + 1}")
    cut.Base, cut.Tool = body, hole
    body = cut
doc.recompute()
print("SUMMARY " + json.dumps({"checked": len(variants), "best": best, "next": variants[1:3]}, ensure_ascii=False))
```

```javascript
const SWEEP = String.raw`…`;                               // сценарий FreeCAD выше
const field = async (v, path) => v?.truncated && v.ref
  ? (await tools.read(v.ref, {pointer: path}).catch(() => ({}))).value
  : path.split("/").slice(1).reduce((o, k) => o?.[k], v);
const cad = await tools.cad_run({script: SWEEP, exports: ["stl", "fcstd"]});
const line = ((await field(cad, "/output")) ?? "").split("\n").find(s => s.startsWith("SUMMARY "));
if (!line) return {error: "сценарий не напечатал сводку", warnings: await field(cad, "/warnings")};
const {checked, best, next} = JSON.parse(line.slice("SUMMARY ".length));
const body = (await field(cad, "/objects"))[0];
return {checked, best, next, volume: body.volume, valid: body.valid, block: await field(cad, "/block")};
```

```python
import json
SWEEP = r'''…'''                                           # сценарий FreeCAD выше
def field(v, path):
    if isinstance(v, dict) and v.get('truncated') and v.get('ref'):
        try:
            return tools.read(v['ref'], pointer=path).get('value')
        except RuntimeError:
            return None
    for key in path.split('/')[1:]:
        v = v.get(key) if isinstance(v, dict) else None
    return v
cad = tools.cad_run({'script': SWEEP, 'exports': ['stl', 'fcstd']})
line = next((s for s in (field(cad, '/output') or '').split('\n') if s.startswith('SUMMARY ')), None)
if not line:
    return {'error': 'сценарий не напечатал сводку', 'warnings': field(cad, '/warnings')}
summary = json.loads(line[len('SUMMARY '):])
body = field(cad, '/objects')[0]
return {**summary, 'volume': body['volume'], 'valid': body['valid'], 'block': field(cad, '/block')}
```

`block` — готовый ```` ```freecad ```` с полями `thick` и `radius` для документа вне проекта
(новая версия своего `/d`). В статьях проектов ссылок `artifact:` нет: файлы кладутся ресурсами по
путям, как кадр в примере 1. Этот `execute` не обращается к проекту, поэтому STL и FCStd — общие
`artifact:` по ссылке.

### 3. Варианты Blender одним `blender_run` и лист превью

Одна сцена, два материала × два ракурса: сценарий рендерит четыре кадра, считает по каждому
формальные метрики — долю кадра под моделью (`cover`) и разброс яркости по ней (`contrast`), —
отбирает лучший и склеивает кадры в **один** лист `sheet.png`, удаляя отдельные кадры. Метрики не
заменяют взгляд: выбор по картинке — отдельный шаг модели. В ответ прямого вызова `blender_run` (пресет
`/mcp/p/graphics`) приходят не больше двух PNG — лист показывает все варианты одной картинкой. В
`execute` картинки из ответов выбрасываются: там остаются сводка и ссылка на лист. `tools.image_view`
в сценарии тоже отдаёт только ссылку и размер; кадр посмотрите прямым вызовом `image_view({ref})`
(пресеты `/mcp/p/graphics` и `/mcp/p/jobs`) — без повторного рендера.

Сцена Blender (`SHEET`):

```python
import json, math
import numpy as np

S, W, H = int(params.get("samples", 16)), 320, 240
bpy.ops.mesh.primitive_monkey_add()                        # своя модель: inputs и load("model.stl")
obj = bpy.context.object
obj.modifiers.new("Гладкость", "SUBSURF").levels = 1
for p in obj.data.polygons:
    p.use_smooth = True
world = bpy.data.worlds.new("Фон")
bpy.context.scene.world = world
world.use_nodes = True
world.node_tree.nodes["Background"].inputs["Color"].default_value = (1, 1, 1, 1)
bpy.ops.object.light_add(type="SUN", location=(4, -4, 6))
bpy.context.object.data.energy = 3
bpy.ops.object.camera_add()
cam = bpy.context.object
bpy.context.scene.camera = cam
bpy.context.scene.render.film_transparent = True           # альфа отделяет модель от фона

MATERIALS = {"сталь": (0.62, 0.64, 0.68, 1), "медь": (0.85, 0.45, 0.25, 1)}
ANGLES = (35, 125)
variants, tiles = [], []
for name, color in MATERIALS.items():
    mat = bpy.data.materials.new(name)
    mat.use_nodes = True
    bsdf = mat.node_tree.nodes["Principled BSDF"]
    bsdf.inputs["Base Color"].default_value = color
    bsdf.inputs["Metallic"].default_value = 0.9
    bsdf.inputs["Roughness"].default_value = 0.35
    obj.data.materials.clear()
    obj.data.materials.append(mat)
    for deg in ANGLES:
        a = math.radians(deg)
        cam.location = (5 * math.cos(a), -5 * math.sin(a), 2.5)
        cam.rotation_euler = (-cam.location).to_track_quat("-Z", "Y").to_euler()
        frame = render(f"v{len(tiles)}.png", samples=S, size=(W, H))
        img = bpy.data.images.load(str(frame))
        px = np.empty(W * H * 4, dtype=np.float32)
        img.pixels.foreach_get(px)
        px = px.reshape(H, W, 4)
        bpy.data.images.remove(img)
        frame.unlink()                                     # в ответе — только лист
        mask = px[..., 3] > 0.5
        lum = px[..., :3] @ np.array([0.2126, 0.7152, 0.0722], dtype=np.float32)
        variants.append({"material": name, "angle": deg, "cover": round(float(mask.mean()), 3),
                         "contrast": round(float(lum[mask].std()) if mask.any() else 0.0, 3)})
        tiles.append(px)
fit = [v for v in variants if 0.15 <= v["cover"] <= 0.6] or variants
best = max(fit, key=lambda v: v["contrast"])

cols = len(ANGLES)
rows = math.ceil(len(tiles) / cols)
sheet = np.ones((rows * H, cols * W, 4), dtype=np.float32)
for i, px in enumerate(tiles):
    r, c = divmod(i, cols)
    y = (rows - 1 - r) * H                                 # строки пикселей Blender идут снизу вверх
    alpha = px[..., 3:4]
    sheet[y:y + H, c * W:(c + 1) * W, :3] = px[..., :3] * alpha + (1 - alpha)
out = bpy.data.images.new("sheet", cols * W, rows * H)
out.pixels.foreach_set(sheet.ravel())
out.filepath_raw, out.file_format = str(OUT / "sheet.png"), "PNG"
out.save()
print("SUMMARY " + json.dumps({"variants": variants, "best": best,
                               "sheet": "sheet.png: слева направо, сверху вниз"}, ensure_ascii=False))
```

Шаг 1 — постановка:

```javascript
const SHEET = String.raw`…`;                               // сцена Blender выше
const {job} = await tools.blender_run.start({script: SHEET, params: {samples: 16}});
return {job};
```

```python
SHEET = r'''…'''                                           # сцена Blender выше
return {'job': tools.blender_run.start({'script': SHEET, 'params': {'samples': 16}})['job']}
```

Шаг 2 — сводка и ссылка на лист, когда задание готово:

```javascript
const step = {…};                                          // итог шага 1
const field = async (v, path) => v?.truncated && v.ref
  ? (await tools.read(v.ref, {pointer: path}).catch(() => ({}))).value
  : path.split("/").slice(1).reduce((o, k) => o?.[k], v);
const job = await tools.jobs.get(step.job);
const status = await field(job, "/status");
if (status === "running" || status === "queued") return {status, next: "повторите этот execute позже"};
if (status !== "done") return {status, error: await field(job, "/error")};
const ref = await field(job, "/result/ref");               // кадр PNG в ответе — обычно больше 64 КиБ
const data = ref ? (await tools.read(ref, {pointer: "/data"})).value : await field(job, "/result/data");
const line = (data.output ?? "").split("\n").find(s => s.startsWith("SUMMARY "));
return {...JSON.parse(line.slice("SUMMARY ".length)), sheet: data.markdown?.[0] ?? data.files?.["sheet.png"]};
```

```python
import json
step = {…}                                                 # итог шага 1
def field(v, path):
    if isinstance(v, dict) and v.get('truncated') and v.get('ref'):
        try:
            return tools.read(v['ref'], pointer=path).get('value')
        except RuntimeError:
            return None
    for key in path.split('/')[1:]:
        v = v.get(key) if isinstance(v, dict) else None
    return v
job = tools.jobs.get(step['job'])
status = field(job, '/status')
if status in ('running', 'queued'):
    return {'status': status, 'next': 'повторите этот execute позже'}
if status != 'done':
    return {'status': status, 'error': field(job, '/error')}
ref = field(job, '/result/ref')                            # кадр PNG в ответе — обычно больше 64 КиБ
data = tools.read(ref, pointer='/data')['value'] if ref else field(job, '/result/data')
line = next(s for s in (data.get('output') or '').split('\n') if s.startswith('SUMMARY '))
sheet = (data.get('markdown') or [None])[0] or (data.get('files') or {}).get('sheet.png')
return {**json.loads(line[len('SUMMARY '):]), 'sheet': sheet}
```

`markdown[0]` — готовая строка `![sheet.png](artifact:…/sheet.png)` для документа вне проекта; лист —
общий файл по ссылке. Для статьи проекта кадр кладут ресурсом, как в примере 1.

## Выборочное чтение больших ответов

`tools.read(ref, options)` в JavaScript и `tools.read(ref, **options)` в Python возвращает не больше
16 КБ. Доступен ровно один селектор: `chars: [from,to]`, `lines: [from,to]`, буквальный `find`
с `context` и `limit`, либо RFC 6901 `pointer` (у массива можно добавить `slice`). Без селектора
читается начало. Если ответ неполный, `truncated: true` и непрозрачный `cursor`; следующий вызов
передаёт только тот же `ref` и `cursor`. Неполную выборку нельзя выдавать за полный результат.
Читаемый файл ограничен 8 МиБ; для большего артефакта сузьте исходный ответ. После
перезапуска шлюза старый курсор недействителен: начните выборку заново.
Если одна строка или одно JSON-значение само больше лимита, части приходят как
`fragment: {encoding: "json", chars, text}`; соедините `text` всех частей и разберите JSON.
Двоичные приватные файлы возвращают только тип и размер.

```javascript
const large = await tools.render_check({markdown});
let text, field;
if (large.truncated && large.ref) {
  const found = await tools.read(large.ref, {find: "ошибка", context: 2, limit: 5});
  field = await tools.read(large.ref, {pointer: "/issues/0/text"});
  let page = await tools.read(large.ref, {}); text = page.text ?? "";
  while (page.cursor) { page = await tools.read(large.ref, {cursor: page.cursor}); text += page.text ?? ""; }
} else { field = large.issues?.[0]?.text; text = JSON.stringify(large); }
const hits = [...text.matchAll(/строка\s+\d+/gu)].map(m => m[0]); // regex работает в песочнице
```

```python
large = tools.render_check({'markdown': markdown})
if large.get('truncated') and large.get('ref'):
    found = tools.read(large['ref'], find='ошибка', context=2, limit=5)
    field = tools.read(large['ref'], pointer='/issues/0/text')
    page = tools.read(large['ref']); chunks = [page.get('text', '')]
    while page.get('cursor'):
        page = tools.read(large['ref'], cursor=page['cursor']); chunks.append(page.get('text', ''))
else:
    field = next(iter(large.get('issues', [])), {}).get('text')
    chunks = [__import__('json').dumps(large, ensure_ascii=False)]
hits = __import__('re').findall(r'строка\s+\d+', ''.join(chunks))
```

Ниже `render_block_docs code` добавляет актуальные TypeScript и TypedDict из схем
зарегистрированных инструментов. Тип ответа — значение, которое возвращает `tools.<имя>`:
`structuredContent`, иначе разобранный JSON текста, иначе `{result: текст}`. Объединения перечисляют
режимы успеха, описанные отказы (`{error: …}`) и постановку в очередь (`{job}`); отказ без данных
выбрасывает исключение. Неограниченное значение — `unknown` в TypeScript и `Json` в Python.
Те же схемы видны в REST-каталоге и `/openapi.json`; MCP `outputSchema` прежних адресов не меняется.

## Сеансы Python

На `v2.spiridus.ru` сеансы включены. Открытие, сроки, пакеты и возврат позже —
[«Сеансы ядер»](sessions.md). В начальном `/mcp` добавьте `tools({add:{ns:"session"}})`.
`session_open` без аргументов открывает Python; передайте его `id` как `session` в `code_run`
с `language:"python"` или в `session_call`. JavaScript пока одноразовый.

### Сохранить сеанс и открыть позже

`session_save` → пакет `upload:…/session.json`; `session_open {from}` → новый сеанс.
Пакет хранится гарантированно сутки; для возвращения через дни скачайте его к себе.
[Восстановление, права, imageId и rebuild](sessions.md#состав-пакетов).

## Пошаговый FreeCAD из Code Mode

В `tools` доступны `cad_session_open`, `cad_exec`, `cad_inspect`, `cad_view`, `cad_session_save`,
`session_list`, `session_save`, `session_open`, `session_close`. Создавать вложенный `code_run` или вызывать `session_call` из кода
по-прежнему нельзя. Сеанс Python и сеанс CAD занимают оба доступных места.

Сеанс, открытый через `session_open`, `cad_session_open` или `lean_session_open` внутри `execute` (`code_run`),
по умолчанию закрывается вместе со сценарием: при успехе, ошибке, тайм-ауте и отмене.
Закрывает его шлюз, даже если `finally` вашего кода не выполнился. В журнале вызовов —
`session_close` с `automatic: true`, причиной и `parent` запуска. Уже открытый сеанс,
переданный в `code_run {session}`, остаётся открытым.

Для продолжения в следующем вызове откройте `tools.session_open({keep: true})` или
`tools.cad_session_open({'keep': True})` и верните `id`. Затем закройте его через
`session_close` (для Lean также `lean_session_close`). Для Lean используйте
`tools.lean_session_open({keep: true})`. `keep` действует и при восстановлении из пакета
(`session_open {from, keep}`, `lean_session_open {from, keep}`).
Прямое открытие вне `execute` оставляет сеанс открытым. Открытие через `.start` запрещено;
остальные разрешённые фоновые задания живут самостоятельно.
При падении шлюза дочерний сеанс без `keep` закрывается на узле по сроку родителя (300 с
от допуска сценария (`ready`), затем ближайшая уборка; ожидание очереди не входит). Закрытие следует тому же пути сохранения
точки и освобождения ресурсов, что `session_close`; для возвращения через дни сначала
создайте пакет `session_save` или `cad_session_save`.

```python
cad = tools.cad_session_open({})
sid = cad['id']
tools.cad_exec({'session': sid, 'code': 'doc = App.ActiveDocument\nbox = doc.addObject("Part::Box", "Box")'})
tools.cad_exec({'session': sid, 'code': 'box.Length=10\nbox.Width=20\nbox.Height=30'})
info = tools.cad_inspect({'session': sid})
saved = tools.cad_session_save({'session': sid})
tools.session_close({'session': sid})
return {'objects': info['objects'], 'block': saved['block']}
```

Вне проекта в документ помещайте `block` и ссылки на результаты. Для статьи проекта сначала
прочитайте её и возьмите `commit` как `base` для записи. Откройте CAD-сеанс с `project`,
затем передайте готовый блок через `project_write`:

```python
article = tools.project_read({'project': 'atlas', 'op': 'read', 'path': 'Деталь.md'})
cad = tools.cad_session_open({'project': 'atlas'})
sid = cad['id']
try:
    tools.cad_exec({'session': sid, 'code': 'doc = App.ActiveDocument\nbox = doc.addObject("Part::Box", "Box")'})
    saved = tools.cad_session_save({'session': sid})
    written = tools.project_write({
        'project': 'atlas', 'base': article['commit'],
        'files': [{'path': 'Деталь.md', 'content': '# Деталь\n\n' + saved['block']}]
    })
    return {'url': written['url']}
finally:
    tools.session_close({'session': sid})
```

`project_write` материализует результат FreeCAD/STL целым набором, записывает относительные
пути и статью одним коммитом. Сырой временный `artifact:`/`private:` в конечной статье
оставлять нельзя. Собственный доступный `artifact:` также можно материализовать;
[матрица полей и прав](contracts.md#материализация-результатов-в-проектах),
[ограничения](projects.md#ресурсы-и-серверные-блоки).

### Фрагменты длинных элементов

Диапазоны `chars`, `lines` и `slice` начинаются с нуля; правая граница не включается.
Номера строк в `items` начинаются с единицы. `find` ищет буквальный текст, в том числе с
переводами строк; длинные строки (как однострочный `result.json`) возвращаются окном вокруг
совпадения. `matches` накапливает число найденных совпадений, `exact: true` означает завершённый поиск.
Отсутствие курсора означает конец выборки; `truncated: true` бывает только когда есть курсор.

Если одна строка, один элемент массива или выбранное JSON-значение больше 16 КБ, ответ содержит
`fragment: {index, encoding: "json", chars: [from,to], text}` вместо целого элемента. Склеивайте
`fragment.text` одного `index` по порядку страниц, затем разбирайте JSON. Это сохраняет и длинные
строки, и сложные объекты без потерь. Пример на JavaScript:

```javascript
let page = await tools.read(large.ref, {pointer: "/largeField"});
let serialized = "";
while (page.fragment) {
  serialized += page.fragment.text;
  if (!page.cursor) break;
  page = await tools.read(large.ref, {cursor: page.cursor});
}
const field = JSON.parse(serialized);
return {length: typeof field === "string" ? field.length : Object.keys(field).length};
```

Поиск по фрагментам регулярным выражением выполняйте с перекрытием соседних фрагментов,
если выражение может пересечь их границу; длину перекрытия выбирайте по задаче.
`tools.read` не исполняет регулярные выражения, JSONPath или код на шлюзе.

Профиль `/mcp/code` — компактный профиль для модели, уверенно пишущей JavaScript или Python.
В обычном `/mcp` имя остаётся `code_run`, но большой вложенный JSON теперь также возвращается ссылкой
на `result.json`, а не встроенным объектом.

## Временная SQLite сеанса (пилот)

**Эксперимент, по умолчанию выключен; в production недоступен.** Требует флагов
`CODE_WORKSPACES=1` у шлюза и `SANDBOX_CODE_WORKSPACES=1` у узла, включённых сеансов
и Python `code_run` с `session`. Новых MCP-инструментов нет. Внутри кода
`tools.workspace({...})` обрабатывает временные таблицы по непрозрачным `work:`-ручкам.
SQLite работает в той же изолированной песочнице без сети и ключей. Каталог ручек
остаётся вне пользовательского Python; знание ручки не даёт доступа.

```python
# Первый шаг в уже открытом Python-сеансе:
a = tools.workspace({
    'action': 'create',
    'columns': [{'name': 'code', 'type': 'text'}, {'name': 'amount', 'type': 'int64'}],
    'rows': [['0012', '9223372036854775807'], ['0013', None]]
})
return a
```

```python
# Следующий code_run с тем же session:
b = tools.workspace({'action': 'query', 'inputs': [a['ref']],
                     'sql': 'SELECT code, amount FROM input0 WHERE amount IS NOT NULL'})
return tools.workspace({'action': 'preview', 'ref': b['ref'], 'limit': 2})
```

`create` принимает до 64 колонок `text`, `int64`, `real`, `decimal` и 10000 строк
за один вызов, всего до 1 МиБ входного JSON. `int64` и `decimal` передаются строками:
превью возвращает целые как `{"int64":"9223372036854775807"}`, decimal остаётся текстом,
BLOB из SQL — `{"base64":"…"}`. `null`, Unicode и ведущие нули текста сохраняются.

`query` принимает `inputs` до 16 ручек, один SELECT/CTE до 64 КиБ и необязательный
массив `params` для параметров `?`. В запросе входы называются `input0`, `input1` и т. д.
Результат материализуется новой таблицей. Его типы могут быть `dynamic`: SQL-выражение
не гарантирует сохранения decimal/int64. `preview` и метаданные проходят ту же проверку
доступа; по умолчанию строк нет, максимум 2 строки / 4 КиБ. `drop` с `ref` удаляет
таблицу и ручку, сохраняя общую пометку происхождения сеанса.

Ответ содержит `ref`, `epoch`, `expiresAt`, схему, точное число строк, `bytes` всей
базы с журналом, полноту и ограниченное превью. `complete` относится к завершению SQL, а не к полноте
внешнего источника. `bytes` — физический расход файлов,
а не логический размер одной таблицы. Пилот допускает 32 объекта и 100 операций
за 30 минут от получения процесса; активность срок не продлевает. На один `execute`
сохраняется общий предел 20 вызовов. Совокупный канал допускает до 122 сообщений,
включая проверки до/после операций и перед следующим шагом сеанса. SQL ограничен 5 с, внешний исполнитель — 7 с;
SQLite — до 16 МиБ основной базы. Файлы, журнал и временные данные входят в прежние
пределы `/tmp`, памяти и CPU ядра. Отказ SQL или проверки аргументов возвращает
исключение helper. При подтверждённом откате операции сеанс, epoch и прежние ручки
сохраняются, частично созданная таблица удаляется; можно исправить запрос на следующем
шаге. Неизвестный исход, повреждённый ответ, потеря процесса, отмена, отзыв доступа
и истечение срока закрывают сеанс. Автоматического повтора операции нет.
Необработанное исключение Python после `workspace` возвращается обычной ошибкой
`code_run` с трассировкой (кадры `<session>` с номерами строк кода шага, последняя
строка — тип и текст исключения): сеанс, epoch, ручки и строки базы сохраняются,
следующий шаг работает. Шаг не откатывается: переменные остаются такими, какими их
оставил код до исключения, потому что журнал такого сеанса не проигрывается.
Чтение физических таблиц вне `inputs`, включая `COUNT(*)`, закрыто независимо от
регистра имени. Встроенные виртуальные таблицы (`dbstat`, `sqlite_dbpage`, `pragma_*`
и другие зарегистрированные модули SQLite) также закрыты. Имена CTE, совпадающие
без учёта регистра с недопущенными физическими объектами, тоже закрыты:
SQLite не всегда различает их в проверке COUNT(*).

Ручки связаны с caller, ключом, необходимыми scopes, сеансом/поколением и epoch.
После первого `workspace` тот же ключ требуется до исполнения любого следующего
шага, включая обычный код без обращения к ручкам. Доступ проверяется до SQL,
перед выдачей и перед итоговым ответом кода. Пометка всех проектных входов расширяется
на весь сеанс, включая память и файлы; удаление таблицы и COUNT её не очищают.
Переданные пользователем строки помечены `caller-input`, `verifiedSource: false`:
они не получают доверенного Source/Snapshot/citationRef. Прямой импорт Source/CAS,
вектор версий частей и постоянный экспорт Source в этом пилоте ещё не подключены;
`source_query` сохранённого зеркала CVE доступен по отдельному договору ниже. Нельзя назначить происхождение полем
аргументов `workspace` или превратить ручку в разрешение публикации.

ATTACH, PRAGMA, загрузка расширений, DDL/DML в `query`, произвольные пути и сетевые
подключения недоступны. Обычный локальный Python сохраняет свои возможности;
содержимое SQLite не является доверенным каталогом прав.

При взятии ядра из тёплого пула создаются пустая база и новый epoch. При close,
выгрузке, тайм-ауте, стирании или потере процесса удаляются контейнер, база, журнал
и каталог ручек. Следующий сеанс не получает прежних файлов и refs. После первого
вызова `workspace` пакет `session_save`, файловый export/checkpoint и перенос
сеанса закрыты: replay старых Python/RPC-шагов не восстанавливает базу. Нужный
разрешённый итог сохраняют отдельным обычным авторизованным действием; автоматического
сохранения большой БД или смешанного результата нескольких Source нет.

### DuckDB вместо SQLite (этап 2, #2126)

**Эксперимент, выключен по умолчанию и в production.** Нужен дополнительный флаг узла
`SANDBOX_CODE_WORKSPACES_DUCKDB=1` поверх флагов пилота SQLite. Без него сборки
нет в реестре. С флагом Python-сеанс с DuckDB открывают явно:
`session_open({'build': 'python-3.13.7-code-duckdb-1.5.6'})`. Сборка по умолчанию
остаётся `python-3.13.7-code` с SQLite. Движок задаёт сборка, а не аргумент `workspace`.
Шаги `code_run` с `session` исполняются на сборке самого сеанса (узел берёт её из
своего реестра ядер, не из запроса); `done.build` сообщает фактическую сборку.
Договор `tools.workspace` прежний: те же действия, ручки, каталог вне Python,
проверки доступа, пометки происхождения, лимиты числа объектов и операций,
отказы с откатом и закрытие сеанса. Ответы обоих движков содержат поле `engine`.

Образ `spiridus/sandbox-code-python:3.13.7-duckdb-1.5.6` содержит закреплённый
wheel duckdb 1.5.6 с проверкой sha256. Каждая таблица — отдельный файл DuckDB. Запрос видит только файлы своих
`inputs`: они присоединены только для чтения и доступны как представления `input0…input15`.
Результат пишется в новый пустой файл. Остальные таблицы сеанса физически
не присоединены. До пользовательского SQL выключаются доступ к файлам
(`enable_external_access=false`) и автозагрузка расширений, а настройки
запираются (`lock_configuration`). Поэтому недоступны `read_csv`, `glob`,
`read_text`, ATTACH, INSTALL/LOAD, COPY и SET. `query` принимает ровно один
SELECT/CTE. PIVOT, несколько операторов, DDL/DML, PRAGMA и CALL отклоняются.

`create` принимает те же типы. `text` и `decimal` хранятся как VARCHAR,
`int64` как BIGINT, `real` как DOUBLE. Результат `query` сохраняет типы DuckDB:
- целые в диапазоне int64 → `{"int64": "…"}`;
- целые вне диапазона (HUGEINT, UBIGINT) → `{"integer": "…"}`;
- DECIMAL → `{"decimal": "…"}`;
- нечисловой DOUBLE → `{"real": "inf" | "-inf" | "nan"}`;
- BLOB → `{"base64": "…"}`;
- даты, списки, структуры и прочие составные типы → текстом движка.

Пределы:
- SQL — 4 с, внешний исполнитель — прежние 7 с;
- все файлы таблиц вместе с WAL — 64 МиБ;
- сброс промежуточных данных на диск — 64 МиБ;
- память движка — 512 МиБ;
- 2 потока.

Всё это внутри прежних пределов `/tmp`, памяти и CPU ядра.

Метаданные в своём сеансе (открытый вопрос P3 пилота #1341) остаются видимы так же, как
`sqlite_master` в SQLite, но в пределах одного запроса. `information_schema`,
`duckdb_tables()` и `duckdb_columns()` показывают только присоединённые inputs и
результат. `duckdb_databases()` показывает их пути в `/tmp` ядра. В пути входят
epoch и внутреннее имя таблицы, но не `work:`-ручка. Схемы и имена других таблиц сеанса
запросу не видны. Решение по P3 для обоих движков не принято.

### Объект Source в рабочую базу (этап 1, #2175)

**Эксперимент, выключен по умолчанию и в production.** Нужны `SANDBOX_CODE_WORKSPACE_SOURCES=1`
у узла и `CODE_WORKSPACE_SOURCES=1` у шлюза поверх флагов рабочих баз и сохранённых Source
(`SOURCES_API`, `SOURCES_MODEL`, `SOURCES_STORAGE`). Решение о включении ещё не принято.

```python
t = tools.workspace({'action': 'source', 'project': 'p-…', 'sourceId': 'src-…',
    'snapshotId': 'ss-…', 'path': 'kev/2024.jsonl', 'key': '/cveID', 'limit': 2,
    'columns': [{'name': 'cve', 'type': 'text', 'pointer': '/cveID'},
                {'name': 'cvss', 'type': 'decimal', 'pointer': '/cvss'}]})
```

- Вход — один объект сохранённого Source с явным `snapshotId`. Форматы: `.jsonl`, `.jsonl.gz`,
  `.parquet`. Parquet читает только сборка DuckDB, для него вместо `pointer` указывают `column`, а
  `key` — имя колонки. URL, произвольные пути и другие расширения отклоняются до чтения байтов.
  На одну рабочую базу приходится один объект; после целого отказа загрузки база с объектом
  не связана.
- Байты не проходят через Python модели. Шлюз отдаёт их узлу частями по 512 КиБ и перед
  каждой частью заново проверяет ключ, права и Snapshot. Узел сверяет sha256 и передаёт объект
  движку.
- Типы — `text|int64|real|decimal|json`. Несовпадение типа, дубли ключей JSON, `NaN`, строка с одиночным
  суррогатом UTF-16, повтор или отсутствие `key` дают отказ всего вызова без частичной таблицы. Причина отказа —
  `malformed|type|limit|footer|format|key|integrity`, без значений данных. Числа `decimal` и
  числа внутри `json` сохраняются исходным текстом JSON (`1e400`, `1.0e2`, `-0`).
- Пределы:
  - 12 МиБ объекта и 64 МиБ распакованного потока;
  - 100 000 строк и 64 КиБ на строку;
  - вложенность значения колонки `json` — до 64 уровней (глубже — отказ `limit`);
  - 58 колонок;
  - 15 с на разбор.
- Системные колонки:
  - `_line` (JSONL) или `_row` (Parquet);
  - `_key`;
  - для несжатого `.jsonl` — `_utf16_start/_utf16_end`. Это смещения `source_cite`: строку можно
    процитировать из исходного объекта.

  В ответе есть `citation: {kind:'source', sourceId, snapshotId, path, oid}`.
- Отзыв ключа или доступа, смена Snapshot и стирание проекта прекращают передачу и все следующие
  вызовы. Ядро помечено проектом Source, поэтому стирание проекта стирает и рабочую базу. Стирание пути
  данных, попавшего в Snapshot, стирает весь Source: новый перенос получает отказ до байтов.
- `.jsonl.zst` пока не поддерживается.

## Пакетное чтение Source из Code Mode

Пакетное чтение включается отдельно флагом `SOURCES_CODE_MODE=1`
вместе с `SOURCES_API=1` и `SOURCES_MODEL=1`; по умолчанию и в production выключено.
Доступны `tools.source_catalog`, `tools.source_describe`, `tools.source_browse`,
`tools.source_read`, `tools.source_search`, `tools.source_cite`, `tools.source_query`
(зарегистрированные именованные операции зеркала CVE) и `tools.project_search`.
ProjectSource читает голову main проекта; нужны роль reader+ и scope `docs` в каждом проекте.
Для обхода передайте в `code_run.projects` явный набор от 1 до 20 разных id `p-…`
из `projects`. Список не выдаёт права и не раскрывает подключённые источники.
Каждый вызов указывает `project` (id или slug), который шлюз проверяет по этому набору,
включая `project_read`; добавить другой проект из контейнера нельзя.
Без `projects` сохраняется режим одного ProjectSource этапа 1.
Управление источником, запись и фоновый `.start` инструментов чтения пока недоступны.
`source_query` поддерживает только зарегистрированные именованные операции сохранённого
зеркала CVE; файловый project_datasource и произвольный SQL из Code Mode закрыты.
Нужен закрытый реестр оператора; до 100 строк/256 КиБ, 8 КиБ параметров и 30 с.
Input pin, generation и asOf частей возвращаются в metadata, Source snapshotId — отдельно.
Схемы доступны через source_describe; для пагинации закрепляйте snapshotId.
[Договор source_query](tools.md#source_).
Для сохранённого Source нужен также `SOURCES_STORAGE=1` и разрешённый материализованный снимок.
В одном одноразовом `code_run` читается один сохранённый Source с фиксированными snapshotId
и поколением прав, без смешения с ProjectSource. Каталог помогает выбрать sourceId,
описание и browse — найти объекты; эти действия не запускают live-query.
Сохранённый Source недоступен в `code_run.session` и фоновом `code_run`:
долгий сеанс и сохранённый итог требуют постоянного учёта зависимостей Source.
После обращения к сохранённому Source доступны только инструменты чтения `source_*`
и helpers. Сохранение производной в private:, ресурс или задание закрыто;
короткий inline-итог выдаётся после повторной проверки снимка, политики, ключа и роли.
Неподдержанные типы и external без материализации получают явный отказ.

```javascript
const paths = ["readme.md", "guide/intro.md"];
let cursor;
let files = 0;
do {
  const page = await tools.source_read({project: "atlas", paths, ...(cursor ? {cursor} : {})});
  files += page.items.filter(item => item.status === "ok").length;
  cursor = page.cursor;
} while (cursor);
const found = await tools.project_search({project: "atlas", query: "Марс", limit: 3});
return {files, hits: found.hits.length};
```

Для сохранённого источника сначала найдите его id через `source_catalog`, затем
читайте точный список объектов разрешённого снимка. Например:

```javascript
const project = "atlas";
const sourceId = "src-" + "a".repeat(64); // замените на id из source_catalog
const paths = ["data/part-1.txt", "data/part-2.txt"];
let cursor, bytes = 0;
do {
  const page = await tools.source_read({project, sourceId, paths, ...(cursor ? {cursor} : {})});
  for (const item of page.items) if (item.status === "ok") bytes += item.size;
  cursor = page.cursor;
} while (cursor);
return {bytes};
```

Например, для `code_run.projects: ["p-111111111111111111111111", "p-222222222222222222222222"]`
тело сценария может обойти оба источника и вернуть короткую общую сводку:

```javascript
const projects = ["p-111111111111111111111111", "p-222222222222222222222222"];
const records = [];
for (const project of projects) {
  let cursor;
  do {
    const page = await tools.source_read({project, paths: ["readme.md"], ...(cursor ? {cursor} : {})});
    for (const item of page.items) records.push({path: item.path, status: item.status, origin: item.origin});
    cursor = page.cursor;
  } while (cursor);
}
return records;
```

Каноническая страница `source_read` приходит целиком: пути, oid, размеры текстов
в UTF-8, версия, происхождение и `untrusted`. Размер всей страницы — до 512 КиБ,
входной список — до 50 путей. Большая статья получает явный отказ 413; используйте
ограниченное чтение `project_read`. Поле `complete` описывает обход списка путей,
статус каждого элемента — исход его чтения. В Code Mode у каждой записи есть `origin`:
`project`, `sourceId`, `sourceVersion`, `snapshot` (ProjectSource) или `snapshotId`
(сохранённый Source), `provenance`, `untrusted`, в том числе
у отсутствующих/неподдерживаемых файлов. Это позволяет объединять страницы с сохранением происхождения. `cursor` привязан к субъекту, ключу,
scopes, выбранному набору, роли, поколению и голове; смена головы между страницами — 409 и новое чтение.

Единого момента снимка нескольких проектов нет. Первое чтение/поиск закрепляет
версию каждого ProjectSource на выполнение; другая голова — 409, нужен новый `code_run`.
Права ключа и всех уже прочитанных проектов проверяются перед страницами и итогом.
Стирание любого входа отменяет зависимое задание и закрывает позднюю выдачу по 0049.

На весь обход суммарно: до 100 логических чтений (включая подготовку следующей страницы
и повторные чтения) и 8 МиБ сериализованных ответов `source_read`, `project_read`,
поиска, навигации, цитат и helpers. Для `project_read` учитываются inline, тема или указатель ref;
содержимое ref расходует бюджет при дочитывании через `tools.read`.
Сохраняются 20 предметных вызовов, 100 helpers, предел helpers 2 МиБ, строка RPC
1 МиБ и срок 300 с. Полные серии 50 × 100 КиБ укладываются в эти пределы;
50 × 512 КиБ получают отказ. Запрос поиска сохраняет `coverage`, `truncated`,
`indexGeneration`, `citationRef`, locator и неизвестные авторство/лицензию.

Происхождение всего выполнения сохраняется после чтения страницы. Произвольный
большой ответ и последующие вызовы наследуют все входы; долговечное сохранение
смешанной производной нескольких проектов отклоняется. Отзыв прав или ключа и
стирание закрывают последующие страницы и итоговый ответ. В фоновом `code_run`
ключ проверяется перед каждым шагом и выдачей пакета; его отзыв прерывает поток.
Стирание проекта отменяет уже читающий сценарий и восстановленное отложенное задание,
включая ожидание начального допуска, и дожидается завершения выполнения. Общее ожидание
отмены — до 10 с; если выполнение не завершилось, стирание возвращает 503 и требует
повтора, не объявляя очистку завершённой. Отключение новых отложенных заданий
не отменяет эту проверку для ранее принятых.
Подписанных ссылок и секретов контейнер не получает; тексты, пути, запросы
и `task` в журнал не идут.
