<!-- Собрано автоматически из публичных контрактов блоков, пакетов сеансов и профилей — правки в основном репозитории Spiridus. -->

# Контракты блоков и каталогов

## Материализация результатов в проектах

Список потребителей и разрешённых входных полей получен из манифестов блоков.
Ссылки результатов в перечисленных полях копируются целым набором через `project_write`
или `project_import`; в статье остаются относительные пути. Это поддержка **сохранённого результата**,
а разрешение свежего проектного вычисления проверяется отдельно инструментом.

| Язык | Поля результата | Входы, где допустима временная ссылка | Главный файл |
|---|---|---|---|
| `audio-check` | `result` | — | `report.json` |
| `blender-video` | `result` | — | `poster.png` |
| `bpmn` | `result` | — | `snapshot.json` |
| `comfy` | `result` | — | `image.png` |
| `digitaljs` | `result` | — | `circuit.json` |
| `font` | `file`, `compare` | `file`, `compare` | `font.ttf` |
| `freecad` | `result`, `precomputed`, `model` | `model` | `model.stl` |
| `freecad-script` | `result`, `model` | `model` | `model.stl` |
| `hdl` | `result` | — | `schematic.svg` |
| `hlsl` | `result` | — | `shader.glsl` |
| `labels` | `result` | — | `page-1.svg` |
| `lean` | `result` | — | `result.json` |
| `lesson-video` | `result` | — | `checkpoint.json` |
| `modelica` | `result`, `precomputed` | — | `result.csv` |
| `openscad` | `result` | — | `model.stl` |
| `plantuml` | `result` | — | `diagram.svg` |
| `playbook` | `result` | — | `run.json` |
| `qet` | `result` | `JSON: project` | `folio-1.svg` |
| `qiskit` | `result` | — | `circuit.svg` |
| `recipe` | `result`, `input` | `input` | `recipe.json` |
| `slang` | `result` | — | `shader.glsl` |
| `stl` | `file`; первая строка | `file`, первая строка | `model.stl` |
| `structurizr` | `result` | — | `view.svg` |
| `topology` | `source`, `layout` | — | `lab.clab.yml` |
| `tts` | `result` | — | `phrases.json` |
| `vcd` | `result`, `file`; первая строка | — | `wave.vcd` |

В статье с результатом не оставляйте `upload:` вне объявленных входов. Свою доступную публикацию
`artifact:` можно материализовать; чужой artifact в `project_write` запрещён. При импорте своего
`/d` публичные artifacts из документа копируются независимо от автора.
`private:` — только результат этого проекта, с правом чтения его версии и правами ключа из метки.
Личный private и результат другого проекта не подходят. Подробности — [проекты](projects.md#ресурсы-и-серверные-блоки).
ComfyUI допускает сохранённый результат, но **проектное вычисление ComfyUI запрещено**.

## Пакеты сеансов

Все перечисленные ядра поддержаны общим контрактом `session_save {session}` →
`upload:<id>/session.json` → `session_open {from}`. Пакет приватный, принадлежит учётной записи.
Таблица получена из контракта пакета и реестра сборок; наличие сборки на конкретном сервере
проверяйте через `sandbox_builds`. `next` выбирают явно. У QET нужна полная папка точки сохранения;
неполный пакет открыть нельзя. Остальные ядра с точками могут проиграть шаги при неполной точке.

| Вид ядра | Сборка с пакетом | Статус | Восстановление |
|---|---|---|---|
| `python` | `python-3.13.7-code` | `stable` | Проигрывание шагов |
| `freecad` | `freecad-1.1.4-timashkovy-r2` | `default` | Точка сохранения; иначе проигрывание шагов |
| `freecad` | `freecad-1.1.4-fem-elmer-26.2.1-r2` | `stable` | Точка сохранения; иначе проигрывание шагов |
| `freecad` | `freecad-1.1.4-mechanical-r2` | `stable` | Точка сохранения; иначе проигрывание шагов |
| `freecad` | `freecad-1.1.4-fem-elmer-26.2.1-batch-r2` | `stable` | Точка сохранения; иначе проигрывание шагов |
| `freecad` | `freecad-1.1.4-apt-r2` | `next` | Точка сохранения; иначе проигрывание шагов |
| `freecad` | `freecad-1.1.4-script-r1` | `next` | Точка сохранения; иначе проигрывание шагов |
| `lean` | `lean-4.34.0-widgets` | `default` | Проигрывание шагов |
| `modelica` | `openmodelica-1.27.1-session` | `next` | Точка сохранения; иначе проигрывание шагов |
| `qet` | `qelectrotech-0.200.1-dev-f4dcbcc-kernel` | `default` | Полная папка точки сохранения |
| `blender` | `blender-5.2.2-r2` | `default` | Точка сохранения; иначе проигрывание шагов |

Предметные команды открытия/сохранения и сроки — [сеансы](sessions.md).

## Каталог MCP lite

Точный список `/mcp/lite` и `/mcp/p/docs` из профиля и метаданных инструментов:

- `account_delete`
- `account_register`
- `document_share`
- `lint_check`
- `render_block_docs`
- `render_blocks`
- `render_check`
- `render_examples`
- `spiridus_feedback`

Аргументы в lite сокращены, полная проверка обработчика сохраняется:
[различия схем](arguments.md). Для записи новой статьи подключите `/mcp/p/projects`.
