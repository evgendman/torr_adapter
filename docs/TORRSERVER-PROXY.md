# Проксирование TorrServer и API Torr Adapter

**Статус:** проектный контракт. Пути дополнительных endpoint'ов предварительные.

## 1. Прозрачный proxy

Клиенты используют базовый URL Torr Adapter вместо URL TorrServer. Все штатные маршруты проксируются на один настроенный upstream.

Сохраняются method/path/query/body, значимые headers, status codes, ошибки, Range/Content-Range и потоковая передача. /play/{hash}/{file_id} не буферизуется целиком. Адаптер не принимает произвольный upstream URL от клиента.

## 2. Штатные маршруты TorrServer

Наблюдаемое поведение относится к MatriX.145 и должно быть проверено на установленной сборке.

| Вызов | Назначение | Поведение адаптера |
|---|---|---|
| POST /torrents, action=add | Добавить torrent | Проксировать; отметить hash; сохранить FileStats, если есть |
| POST /torrents, action=get | Статус конкретного hash | Проксировать; сохранить валидный FileStats |
| POST /torrents, action=set | Изменить title/category/poster/data | Проксировать без изменения контракта |
| POST /torrents, action=list | Полный inventory | Проксировать без добавления FileStats |
| POST /torrents, action=drop | Закрыть активный объект | Проксировать; обновить runtime state |
| POST /torrents, action=rem | Удалить torrent и DB запись | Проксировать; после успеха очистить локальный cache |
| POST /torrents, action=wipe | Удалить весь inventory | Проксировать; после успеха согласовать локальную БД |
| GET /playlist?hash=... | Playlist/metadata | Проксировать; сохранить FileStats, если присутствуют |
| GET /play/{hash}/{file_id} | Воспроизведение | Проксировать потоково; наблюдать activity |

В MatriX.145 action=get для DB-only записи может инициировать создание активного объекта и получение metadata. /playlist также может приводить к загрузке metadata. action=drop закрывает активный объект, но сохраняет DB-запись. action=rem удаляет torrent. action=list объединяет active и DB-only записи; у DB-only FileStats могут отсутствовать.

Нельзя подменять drop вызовом rem.

## 3. Собственные endpoint'ы адаптера

Предлагаемый namespace: /adapter/api/v1.

### Прочитать FileStats

**GET /adapter/api/v1/torrents/{hash}/filestats**

Возвращает только полный проверенный набор из SQLite. При cache hit не обращается к TorrServer и не активирует torrent. При miss возвращает cache-miss статус. Сохраняет исходные file ID/path/length; точную JSON-обёртку определить в API contract.

### Запустить acquisition при cache miss

**POST /adapter/api/v1/torrents/{hash}/filestats/acquire**

Ставит задание в ограниченную очередь, объединяет конкурентные запросы одного hash и при необходимости выполняет штатный upstream action=get или /playlist. Предпочтителен async 202 Accepted с ID задания.

Это не пассивный endpoint: acquisition может активировать torrent. Обязательны лимит параллелизма, дедупликация, deadline, backoff, число попыток и release после получения FileStats при отсутствии playback lease.

Для hash, уже обрабатываемого arr2torr, acquisition не должен дублировать его штатный action=get: адаптер должен захватить FileStats из этого ответа.

### Запросить release

**POST /adapter/api/v1/torrents/{hash}/release**

Это запрос lifecycle manager, а не прямое удаление. Последовательность: сериализовать операцию по hash → проверить собственные leases и hot-set → при наличии активной сессии отложить/отклонить → вызвать штатный action=drop → сохранить результат/причину.

Не опрашивать TorrServer о числе читателей перед каждым release.

### Playback start/stop

**POST /adapter/api/v1/playback/start**  
**POST /adapter/api/v1/playback/stop**

Предварительные поля: session_id, infohash, file_id (необязательно), source, timestamp. Start создаёт lease на весь infohash; Stop закрывает только эту сессию. Операции идемпотентны. Пропущенный Stop компенсируется expiry/heartbeat.

### Диагностика

**GET /adapter/api/v1/status**  
**GET /adapter/api/v1/torrents/{hash}**

Показывают cache hit/miss, acquisition state, leases, runtime state, last release и ошибки. Управляющие endpoint'ы требуют авторизации.

## 4. Размер FileStats и полный inventory

Одна JSON-запись файла содержит как минимум ID, путь и length. Грубая оценка типичной записи — около 60–140 байт, включая служебную структуру и путь. Длинные/экранированные пути могут быть больше.

| Файлов в torrent | Ориентировочный размер массива |
|---:|---:|
| 100 | 6–14 KB |
| 1 000 | 60–140 KB |
| 10 000 | 0.6–1.4 MB |

Это оценка порядка величины, не измерение конкретных раздач. Если FileStats встроить в каждый элемент action=list, объём суммируется по всем torrent'ам, для которых они сохранены. Для тысяч раздач ответ может вырасти на несколько MB и передаваться при каждом inventory запросе.

Поэтому рекомендуемая схема — хранить FileStats в SQLite адаптера и выдавать одним hash через отдельный endpoint. Не встраивать массив в TorrServer custom data и не обогащать им полный action=list. Перед кодированием измерить сериализованный объём на реальном inventory.

## 5. Release: гарантии и риски

action=drop закрывает активный объект и связанные cache/runtime структуры, сохраняя запись TorrServer DB. Это целевая операция освобождения.

Риски:
- drop может прервать активный playback;
- штатный API не предоставляет нужного дешёвого reader-count contract;
- собственные leases учитывают только клиентов, проходящих через адаптер или интегрированных явно;
- прямой доступ в обход адаптера может быть неучтён;
- RSS не обязан упасть мгновенно после освобождения Go объектов.

**MVP policy:** для torrent, добавленного через управляемый arr2torr flow, выполнить drop сразу после получения полного валидного FileStats при отсутствии playback lease. В обычной последовательности STRM ещё не создан, следовательно playback ещё не начался. Опрос читателей для этого не нужен.

Для существующих и просматриваемых torrent'ов действует leases/hot-set policy. Нельзя массово drop'ать все hash из action=list. Если клиенты могут обращаться к TorrServer напрямую, автоматический release неподтверждённых объектов отключается или ограничивается.

## 6. Запрещённые практики

- action=rem как memory release.
- FileStats в каждом элементе полного inventory без измерений.
- Параллельные acquisition jobs одного hash.
- Неограниченный get/playlist polling.
- Полная буферизация /play.
- Drop без проверки собственных leases.
- Несовместимое изменение штатного API ответа.
