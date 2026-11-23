# Проверенный выпуск документации

Выпуск: `2026-11-23.1`. Исходники: `6172009f845443f09c76a664133789ec1c5dc49b`.

Хеши всех файлов и публичных контрактов — в [release-manifest.json](release-manifest.json).
Manifest задаёт ожидаемое состояние; подтверждение сервера выполняется отдельно перед публикацией.

## Будущие возможности

Перечисленные сущности описаны для будущего использования и **не подтверждены в production**:

- `block:lesson-video` — [описание](tools.md#сеансы-gui-preview)
- `block:recipe` — [описание](tools.md#рецепты-yaml-v1-профиль-next)
- `consumer:lesson-video` — [описание](tools.md#сеансы-gui-preview)
- `consumer:recipe` — [описание](tools.md#recipe_run)
- `markdown:transclusion` — [описание](markdown.md#встраивание-своего-фрагмента)
- `preset:sources` — [описание](tools.md#source_)
- `profile:/mcp/code/p/sources` — [описание](mcp.md#выбор-адреса)
- `profile:/mcp/p/sources` — [описание](mcp.md#выбор-адреса)
- `rest:DELETE /api/v1/git/projects/{slug}/sessions/{session}` — [описание](git-access.md#договор-транспорта-и-пределы)
- `rest:GET /api/v1/git/projects/{slug}/sessions/{session}/objects` — [описание](git-access.md#договор-транспорта-и-пределы)
- `rest:GET /api/v1/git/projects/{slug}/sessions/{session}/objects/{oid}` — [описание](git-access.md#договор-транспорта-и-пределы)
- `rest:POST /api/v1/git/projects/{slug}/sessions` — [описание](git-access.md#договор-транспорта-и-пределы)
- `rest:POST /api/v1/git/projects/{slug}/sessions/{session}/resource` — [описание](git-access.md#договор-транспорта-и-пределы)
- `tool:codes_recognize` — [описание](tools.md#распознавание-маркировок-next)
- `tool:gui_cancel` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_checkpoint` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_describe` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_input` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_session_open` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_snapshot` — [описание](tools.md#сеансы-gui-preview)
- `tool:gui_wait` — [описание](tools.md#сеансы-gui-preview)
- `tool:netlab_run` — [описание](tools.md#сетевые-лаборатории)
- `tool:project_datasource` — [описание](tools.md#project_datasource)
- `tool:project_search` — [описание](tools.md#проекты)
- `tool:project_stats` — [описание](tools.md#проекты)
- `tool:project_suggestions` — [описание](tools.md#проекты)
- `tool:recipe_exchange` — [описание](tools.md#recipe_exchange)
- `tool:recipe_run` — [описание](tools.md#recipe_run)
- `tool:source_attach` — [описание](tools.md#source_)
- `tool:source_browse` — [описание](tools.md#source_)
- `tool:source_cache` — [описание](tools.md#source_)
- `tool:source_catalog` — [описание](tools.md#source_)
- `tool:source_cite` — [описание](tools.md#source_)
- `tool:source_describe` — [описание](tools.md#source_)
- `tool:source_manage` — [описание](tools.md#source_)
- `tool:source_query` — [описание](tools.md#source_)
- `tool:source_read` — [описание](tools.md#source_)
- `tool:source_search` — [описание](tools.md#source_)
- `tool:source_snapshot` — [описание](tools.md#source_)
- `tool:source_write` — [описание](tools.md#source_)
