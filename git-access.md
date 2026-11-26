# Git-доступ к проекту

На этом этапе доступны clone/fetch только на чтение. Возможность поставляется за флагом
`PROJECTS_GIT_READ=1`, по умолчанию выключена; это описание приёмочного режима,
а не объявление включения в production. Push относится к следующему этапу.
Прямого доступа к внутреннему хранилищу нет ни у кого, включая владельца проекта.

## Ключ одного проекта

Владелец, админ и редактор могут создать отдельный ключ на
[странице ключей](https://v2.spiridus.ru/api/keys), войдя основным ключом учётной записи.
Выберите только `git:read`, укажите slug одного проекта (до 80 символов), подтвердите предупреждение
о локальных копиях. Срок по умолчанию — **90 суток**; продление — выпуском нового ключа.
Бессрочный git-ключ и сочетание git с `mcp`, `rest`, `files` или `docs` не принимаются.
`git:write` без `git:read` не разрешает чтение; запись на этом этапе отсутствует.
Когда наборы изменений включены, ключ можно дополнительно сузить до одного открытого
набора (id `cs-…`): такой ключ не создаёт и не видит другие наборы.
Reader, гость, публичная страница и link-ссылка git-историю не открывают.

**Локальные клоны не стираются при erase, отзыве ключа или роли.** На диске остаются
история `.git`, reflog, рабочие файлы, кеш ресурсов и резервные копии. Уже переданные
внешнему агенту байты тоже нельзя отозвать. Предупреждение показывается до выпуска
ключа и при первом clone. Для чувствительных проектов используйте шифрование диска
и управляемое рабочее место; git не даёт гарантии удалённого уничтожения копий.

Сохраните ключ в системном хранилище через настроенный Git credential helper для
HTTPS-адреса проекта (`https://v2.spiridus.ru/p/<slug>`, `credential.useHttpPath=true`,
username `spiridus`, password — отдельный git-ключ). Используйте интерфейс менеджера
учётных данных или ввод через stdin команды `git -c credential.useHttpPath=true credential approve`.
Не включайте ключ в URL, командную строку, конфигурацию Git или разговор с моделью.
Helper получает его из credential helper и отправляет только заголовком точному шлюзу;
перенаправления и куки не используются.
На Windows Git Credential Manager из Git for Windows хранит ключ в диспетчере учётных данных Windows.
В сеансе OpenSSH со входом по ключу это хранилище недоступно, поэтому сохраняйте ключ при обычном входе в систему.

## Установка и clone

Клиент `git-remote-spiridus` — один бинарник Go, дополнительно нужен Git; `git-lfs`
не требуется. Следующий подписанный выпуск 0.1.1 готовится для Linux amd64 и Windows amd64.
Страница скачивания после публикации lead:
[git-remote-spiridus 0.1.1](https://v2.spiridus.ru/downloads/git-remote-spiridus/0.1.1/).
Ключ закреплён ниже; команды скачивания начнут работать после публикации выпуска lead. Linux arm64, macOS (обе архитектуры) и Windows arm64 в этот
выпуск не входят: подтверждена только их кросс-сборка. Публикация клиента сама по себе
не включает Git-доступ в production.

Обновление — только явной заменой проверенного бинарника; автоматического обновления
из клона нет. Сначала проверьте подпись SHA256SUMS и хеш выбранного бинарника по
инструкции ниже. Сохраните рядом `LICENSE`, `NOTICE` и `THIRD_PARTY_NOTICES.txt` из того же выпуска.
Лицензия клиента — Apache-2.0 начиная с выпуска 0.1.1.

Положите доверенный бинарник в `PATH` под именем `git-remote-spiridus`
(`git-remote-spiridus.exe` на Windows), затем:

```sh
git clone spiridus::https://v2.spiridus.ru/p/<slug>
cd <slug>
git fetch origin
```

В локальном Git сохраняются точные серверные коммиты `main` и достижимая история
с тенями авторов и указателями ресурсов. В рабочей копии ресурсы текущего checkout
становятся настоящими файлами, прежние байты не скачиваются заранее. Общие ссылки
`project:` и `spiridus-source:` сохраняются ссылками и не разворачивают чужие проекты.
Офлайн-показ таких ссылок в стороннем редакторе может быть недоступен.

До первого checkout helper настраивает свой `filter.lfs.process` и приоритетные
атрибуты только в этом клоне. Проект не выбирает команды фильтров, hooks или textconv.
Локальные шаблоны с hooks, внешний `core.hooksPath` и собственные `info/attributes`
останавливают настройку до fetch; для первого clone используйте пустой локальный
шаблон Git. Исключения для статей, политик видимости и тем соответствуют серверу.
Локальный `git add` ресурса сохраняет его в кеш и формирует канонический указатель
без сетевого запроса. Это ещё не даёт возможности отправить изменения на сервер.

На Windows Markdown в рабочей копии получает окончания строк CRLF (`core.eol=native`) и при
`core.autocrlf=false`. Индекс и история хранят LF, `git status` остаётся чистым. Чтобы рабочая копия
тоже была с LF, задайте оба параметра: `core.autocrlf=false` и `core.eol=lf`. При `core.autocrlf=true`
(установка Git for Windows по умолчанию) `core.eol=lf` не действует. Ресурсы при checkout не преобразуются.

Связанные рабочие деревья (`git worktree`) используют общие настройки, атрибуты,
Git-объекты и кеш ресурсов в `git-common-dir`; fetch доступен из каждого дерева.
Фильтр получает точный коммит из поля `treeish` протокола Git и проверяет эту версию
даже при наличии байтов в кеше. Если Git не передал коммит, материализация завершается
ошибкой; для восстановления файла укажите версию явно: `git checkout HEAD -- <путь>`.

Явный clone без материализации ресурсов (синтаксис POSIX shell):

```sh
SPIRIDUS_SKIP_RESOURCES=1 git clone spiridus::https://v2.spiridus.ru/p/<slug>
```

При этом в рабочей копии остаются указатели. В обычном режиме недоступная или
удалённая версия, неверный размер либо SHA-256 приводят к ненулевому checkout;
последняя доступная версия вместо запрошенной не подставляется. Фильтр запрашивает
разрешение на точный указатель и путь даже при наличии байтов в локальном кеше.
Подписанная ссылка ресурса действует не более пяти минут; ключ Spiridus на неё
не передаётся. Уже полученная ссылка может действовать до конца своего срока.

## Публичные исходники и сверка сборки

По решению от 25.11.2026 исходники клиента публикуются в
[kscht/spiridus-git](https://github.com/kscht/spiridus-git) под Apache-2.0.
Публикацию снимка и тегов выполняет сопровождающий вручную; до первой публикации
репозиторий может быть пустым. Путь модуля — `spiridus.ru/git-remote-spiridus`.
После публикации снимка, тега и страницы обнаружения Go можно установить исходники:

```sh
GOPROXY=direct go install spiridus.ru/git-remote-spiridus@<tag>
```

Установка из исходников сама по себе не проверяет подпись бинарного выпуска.
Для сверки сначала проверьте подпись `SHA256SUMS` доверенным ключом по инструкции
ниже, скачайте `RELEASE.json` из того же каталога и проверьте его SHA-256 по этому
манифесту. Поле `commit` — полный исходный коммит, `go` — точная версия компилятора,
`platforms` — опубликованные ОС и архитектуры.

В публичном снимке `snapshot-manifest.json` содержит `sourceCommit` и SHA-256 файлов.
Его `sourceCommit` должен совпасть с `RELEASE.json.commit`; хеш публичного коммита
GitHub будет другим, поскольку история основного репозитория не переносится.
Возьмите этот снимок, сверьте хеши его файлов и используйте компилятор из `go`
(сейчас Go 1.25.3). Для нужных `GOOS`/`GOARCH` из `platforms` выполните:

```sh
GOTOOLCHAIN=local CGO_ENABLED=0 go build -mod=readonly -buildvcs=false -trimpath -ldflags='-s -w' -o git-remote-spiridus .
```

Сравните SHA-256 полученного бинарника с проверенным `SHA256SUMS` выпуска.
Если байты расходятся, выясните причину до использования: подпись подтверждает
выпуск, а самостоятельная сборка требует совпадения исходников и параметров.

## Доверенный ключ выпуска

Ключ выпуска Ed25519, первый выпуск 0.1.0.

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOY9gmV9nnhzs8zSH+2d9kQ8ZE+JVHLFml+a8B9RCtKx spiridus-git-client-release
```

SHA256-отпечаток: `SHA256:KbODELy0P3dgagvHAzOOvO29oUYPcq0nEDCTPXQDxrg`.
В исходном коде клиента: файл `release-key.pub`.
Не берите ожидаемый отпечаток из скачанного SHA256SUMS или из того же каталога
бинарника: при подмене каталога можно заменить и ключ, и подпись.
Сверьте первое закрепление с владельцем через уже доверенный канал, сохраните ключ
для следующих выпусков. SSH-подпись проверяет происхождение выпуска; собственный
ключ проекта не является сертификатом Authenticode или Apple Developer.

Подписывается точный файл `SHA256SUMS`, namespace `spiridus-git-client-release`,
identity `spiridus-release`. В манифест входят бинарники, лицензии, открытый ключ,
страница и `RELEASE.json` с исходным коммитом и компилятором. Проверка использует
OpenSSH с `ssh-keygen -Y` (8.2+); на Windows подходит OpenSSH из Git for Windows,
отдельный minisign не нужен. Ошибка подписи, ключа или хеша означает: файл не запускать.

## Проверка на Linux amd64

Из нового пустого каталога, до установки (POSIX shell):

```sh
set -eu
base=https://v2.spiridus.ru/downloads/git-remote-spiridus/0.1.1
binary=git-remote-spiridus-0.1.1-linux-amd64
for file in "$binary" SHA256SUMS SHA256SUMS.sig release-key.pub RELEASE.json LICENSE NOTICE THIRD_PARTY_NOTICES.txt; do
  curl --fail --silent --show-error --proto '=https' --output "$file" "$base/$file"
done
awk 'NR != 1 || $1 != "ssh-ed25519" { exit 1 } END { if (NR != 1) exit 1 }' release-key.pub
expected='SHA256:KbODELy0P3dgagvHAzOOvO29oUYPcq0nEDCTPXQDxrg'
actual=$(ssh-keygen -lf release-key.pub -E sha256 | awk '{print $2}')
[ "$actual" = "$expected" ] || { echo 'Отпечаток ключа не совпал' >&2; exit 1; }
printf 'spiridus-release namespaces="spiridus-git-client-release" %s\n' \
  "$(cat release-key.pub)" > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I spiridus-release \
  -n spiridus-git-client-release -s SHA256SUMS.sig < SHA256SUMS
# Проверяем именно выбранный файл и лицензию, а не любой найденный хеш.
for file in "$binary" RELEASE.json LICENSE NOTICE THIRD_PARTY_NOTICES.txt; do
  line=$(awk -v name="$file" '$2 == name { print }' SHA256SUMS)
  if [ "$(printf '%s\n' "$line" | wc -l)" -ne 1 ] || [ -z "$line" ]; then
    echo 'Неверный состав SHA256SUMS' >&2; exit 1
  fi
  printf '%s\n' "$line" | sha256sum --strict -c -
done
mkdir -p "$HOME/.local/bin"
install -m 0755 "$binary" "$HOME/.local/bin/git-remote-spiridus"
```

Добавьте `$HOME/.local/bin` в `PATH`, если его там нет. Сохранённый доверенный ключ
можно использовать повторно; при изменении отпечатка сначала проверьте уведомление о ротации.

## Проверка на Windows amd64 (PowerShell)

Git for Windows уже установлен. Работайте в новом пустом каталоге; путь к
`ssh-keygen.exe` при нестандартной установке замените своим. Проверка подписи
использует файл команд `cmd`, чтобы PowerShell 5.1 не перекодировал SHA256SUMS
и правильно обрабатывался путь к OpenSSH с пробелами.

```powershell
$ErrorActionPreference = 'Stop'
$base = 'https://v2.spiridus.ru/downloads/git-remote-spiridus/0.1.1'
$binary = 'git-remote-spiridus-0.1.1-windows-amd64.exe'
$sshKeygen = 'C:\Program Files\Git\usr\bin\ssh-keygen.exe'
foreach ($file in @($binary, 'SHA256SUMS', 'SHA256SUMS.sig', 'release-key.pub', 'RELEASE.json', 'LICENSE', 'NOTICE', 'THIRD_PARTY_NOTICES.txt')) {
  Invoke-WebRequest -UseBasicParsing -Uri "$base/$file" -OutFile $file
}
$expected = 'SHA256:KbODELy0P3dgagvHAzOOvO29oUYPcq0nEDCTPXQDxrg'
$fingerprint = & $sshKeygen -lf release-key.pub -E sha256
if ($LASTEXITCODE -ne 0 -or ($fingerprint -split '\s+')[1] -cne $expected) {
  throw 'Отпечаток ключа не совпал'
}
$key = [IO.File]::ReadAllText((Join-Path $PWD 'release-key.pub')).Trim()
if ($key -cnotmatch '^ssh-ed25519 [A-Za-z0-9+/]+={0,2}(?: [^\r\n]+)?$') {
  throw 'Нужен один открытый ключ Ed25519'
}
[IO.File]::WriteAllText((Join-Path $PWD 'allowed_signers'),
  "spiridus-release namespaces=`"spiridus-git-client-release`" $key`n",
  [Text.Encoding]::ASCII)
$verify = '@"{0}" -Y verify -f allowed_signers -I spiridus-release -n spiridus-git-client-release -s SHA256SUMS.sig < SHA256SUMS' -f $sshKeygen
[IO.File]::WriteAllText((Join-Path $PWD 'verify-release.cmd'), $verify + "`r`n", [Text.Encoding]::ASCII)
& cmd.exe /d /c verify-release.cmd
if ($LASTEXITCODE -ne 0) { throw 'Подпись выпуска не прошла проверку' }
foreach ($file in @($binary, 'RELEASE.json', 'LICENSE', 'NOTICE', 'THIRD_PARTY_NOTICES.txt')) {
  $pattern = '^([0-9a-f]{64})  ' + [regex]::Escape($file) + '$'
  $lines = @(Get-Content -LiteralPath SHA256SUMS | Where-Object { $_ -cmatch $pattern })
  if ($lines.Count -ne 1) { throw 'Неверный состав SHA256SUMS' }
  $hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $file).Hash.ToLowerInvariant()
  if ($hash -cne $lines[0].Substring(0, 64)) { throw 'SHA-256 не совпал' }
}
# Только после успешной проверки:
$installDir = Join-Path $env:LOCALAPPDATA 'Spiridus Git'
New-Item -ItemType Directory -Force -Path $installDir | Out-Null
Copy-Item -LiteralPath $binary -Destination (Join-Path $installDir 'git-remote-spiridus.exe')
Copy-Item -LiteralPath LICENSE, NOTICE, THIRD_PARTY_NOTICES.txt -Destination $installDir
```

Добавьте каталог `%LOCALAPPDATA%\Spiridus Git` в пользовательский `PATH` через
«Переменные среды» Windows, затем откройте новую консоль. Для обновления повторите
скачивание и обе проверки и явно замените файл.

## SmartScreen и Gatekeeper

Windows может показать «Система Windows защитила ваш компьютер» или «Неизвестный
издатель»: своей SSH-подписи недостаточно для репутации SmartScreen, Authenticode в
первом выпуске нет. После успешной проверки подписи и SHA-256 можно выбрать
«Подробнее» → «Выполнить в любом случае». Если файл помечен как скачанный и Windows
его блокирует, после тех же проверок откройте «Свойства» файла → «Разблокировать»
либо выполните `Unblock-File -LiteralPath <путь-к-проверенному-файлу>` в PowerShell.
Не отключайте SmartScreen целиком; если политика компьютера запрещает запуск,
обратитесь к администратору. Графическое предупреждение в приёмке не проверялось:
бинарник Windows передавался через scp.

Для macOS в первом выпуске файлов нет; сборки Linux/Windows на ней не запускаются.
Будущий выпуск без Developer ID и нотаризации может остановить Gatekeeper. Только
после проверки будущего macOS-выпуска: один раз запустите его, затем «Системные
настройки» → «Конфиденциальность и безопасность» → «Всё равно открыть» и подтвердите.
Не отключайте Gatekeeper целиком и не снимайте quarantine рекурсивно. Этот порядок
не означает, что macOS принята или поддерживается текущим выпуском.

## Ротация ключа выпуска

Плановая смена объявляется заранее в этой справке: старый и новый отпечатки,
дата перехода, первый выпуск с новым ключом, уведомление с подписями обоих ключей.
Проверьте уведомление сохранённым старым ключом через `ssh-keygen -Y verify`
с теми же identity/namespace и точными байтами уведомления на stdin, затем новым.
Новый ключ закрепляется в справке и репозитории до выпуска; старый открытый ключ
и сведения о его выпусках остаются для истории. Подписи старых файлов не меняются.

При раскрытии старого закрытого ключа справка явно сообщает отзыв и затронутые
версии. Подпись отозванным ключом не подтверждает новый ключ; его отпечаток нужно
сверить с владельцем через независимый доверенный канал. После этого скачайте
новый выпуск, проверьте подпись и SHA-256 и замените клиент вручную.

## Добровольная локальная очистка

Из каталога клона сначала посмотрите объём собственного кеша, затем при желании удалите:

```sh
git-remote-spiridus cleanup
git-remote-spiridus cleanup --apply
```

Удаляется только проверенный кеш `.git/spiridus/objects`. Рабочие файлы, история,
refs, reflog и резервные копии сохраняются; команда не удостоверяет уничтожение
всех копий. Неизвестные файлы или символьная ссылка на месте кеша останавливают очистку.

## Договор транспорта и пределы

Версия протокола — `1`. Только HTTPS, отдельный Bearer-ключ с `git:read`;
обычные MCP/REST этим ключом закрыты. Начало передачи:
`POST /api/v1/git/projects/{slug}/sessions`, тело
`{"protocol":1,"operation":"clone"}` либо `operation:"fetch"`.
Ответ закрепляет `session`, `head`, один `refs/heads/main`, формат объектов,
`total`, `bytes`, `expiresAt` и предупреждение. Пустой проект имеет `head:null` и пустой список.

- `GET /api/v1/git/projects/{slug}/sessions/{session}/objects` (параметр `?cursor=0`) — страница
  `{objects:[{oid,type,size}], next, complete, total}`. Следующий cursor берётся из `next`;
  `complete:true` подтверждает полноту. Произвольного списка oid от клиента нет.
- `GET /api/v1/git/projects/{slug}/sessions/{session}/objects/{oid}` — точные байты
  объекта из манифеста, с `Content-Length` и `X-Spiridus-Object-Type`.
- `POST /api/v1/git/projects/{slug}/sessions/{session}/resource` — `path`, канонический
  `pointer`, обязательный точный `commit` checkout из снимка. Удалённая версия даёт
  отказ, даже если другая версия содержит тот же указатель. Ответ: `url`, `expiresAt`, `sha256`,
  `size`, `commit`; индекс ресурсов, удаление версии и текущее право проверяются заново.
- `DELETE /api/v1/git/projects/{slug}/sessions/{session}` — завершение и итог аудита.

Сессия живёт пять минут, одновременно до двух на ключ и восьми на шлюз; на шлюзе
не более двух выдач объектов или подписей ресурсов одновременно. Манифест — до 200 000 объектов, столько
же суммарно во всех сохранённых манифестах; страница до 4096 записей и 4 МиБ.
Более крупный разрешённый объект передаётся отдельно. Сумма несжатых байтов Git —
не выше `PROJECTS_MAX_GIT_BYTES` (по умолчанию 50 МиБ), объём повторной выдачи
также учитывается. Подписи ресурсов ограничены общим бюджетом ресурсов проекта
(по умолчанию 1 ГиБ); предел одного ресурса берётся из установки. Это не новые
квоты хранения поверх квот проекта. Клиент этого выпуска ограничивает Git 50 МиБ,
ресурс — 64 МиБ и работает с применяемым движком форматом SHA-1.

Нет успешного ответа с усечённым составом. Чужие/служебные refs, недостижимые
объекты, другая область ключа и потеря роли дают общий отказ, без раскрытия данных.
429 означает занятость, 507 — бюджет, 503 — недоступность зависимости. Отзыв во
время передачи прекращает её; erase меняет поколение и закрывает прежний снимок.

Закрытый журнал проекта содержит начало/завершение clone/fetch, отказы, тень участника,
id ключа/сессии, поколение доступа, голову и счётчики выдачи. Ключи, пути, содержимое, пользовательские
сообщения коммитов и подписанные URL в него не записываются. Отзыв ключа устойчиво
пишется во внешний реестр и проигрывается до открытия API после restore. Выключение
git не выключает отзыв и восстановление. Это учёт выдачи, не доказательство прочтения
или уничтожения локального клона.
