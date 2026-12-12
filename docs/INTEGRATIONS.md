# Интеграции Torr Adapter

**Статус:** проектные сценарии. Изменения конфигурации и кода других сервисов — отдельные задачи после появления MVP адаптера.

## 1. Общее правило подключения

Компоненты, которые должны участвовать в lifecycle management, используют базовый URL Torr Adapter вместо прямого URL TorrServer:

- API-вызовы arr2torr;
- API-вызовы torr2strm;
- playback URL, которые генерирует torr2strm и открывает Jellyfin/Kodi;
- дополнительные клиенты, если их playback должен учитываться.

Если клиент обращается напрямую к TorrServer, адаптер не видит его playback и не может гарантировать, что собственная таблица leases отражает реальное использование torrent'а.

## 2. arr2torr

### Текущая роль

arr2torr добавляет новые torrent'ы через action=add, затем ограниченно проверяет их через action=get до получения валидного FileStats. Его собственная SQLite state machine определяет попытки, pending/terminal состояния и результат импорта.

### Предлагаемый сценарий

1. Адрес TorrServer в arr2torr заменяется адресом адаптера.
2. Все существующие штатные запросы проходят через прозрачный proxy.
3. Адаптер наблюдает action=add и фиксирует hash как недавно добавленный через управляемый import flow.
4. Если ответ add уже содержит полный валидный FileStats, адаптер сохраняет его.
5. Если нет, адаптер получает FileStats из штатных action=get ответов, которые arr2torr и так запрашивает в рамках verification.
6. После подтверждения полного FileStats адаптер освобождает активный объект штатным action=drop, но только для hash, однозначно находящегося в import-only фазе и не имеющего активных playback leases.
7. Torrent остаётся в БД TorrServer; arr2torr продолжает считать импорт успешным по своему действующему контракту.

Не следует запускать отдельный параллельный polling только ради адаптера: надо использовать уже существующие action=get ответы arr2torr.

### Маркер управляемого import flow

Нельзя считать любой action=get разрешением на drop. До реализации нужно определить надёжный способ связать запрос с конкретным клиентом и этапом процесса:
- отдельная service credential / client identity для arr2torr;
- либо служебный header, например X-Torr-Adapter-Client: arr2torr;
- либо явный adapter-side import intent, регистрируемый до add.

После полного FileStats адаптер должен знать, что hash всё ещё принадлежит незавершённой import-only фазе. При неоднозначности — сохранить FileStats, но не выполнять автоматический drop. Точный handshake согласовать с arr2torr отдельно; не привязывать release просто к факту наличия action=get.

arr2torr не должен зависеть от внутренней схемы SQLite адаптера.

## 3. torr2strm

### Текущая роль

torr2strm:
- получает актуальный inventory через action=list;
- использует FileStats из list item, если они присутствуют;
- использует собственный durable cache source_cache.json по infohash;
- при отсутствии данных использует fallback action=get и /playlist.

Существующий локальный source_cache.json сохраняется: он обеспечивает автономность сервиса и не даёт адаптеру стать единственной точкой хранения FileStats.

### Предлагаемый порядок получения структуры

1. Получить актуальный inventory через штатный action=list — source of truth о membership остаётся TorrServer.
2. Использовать FileStats из ответа list, если они есть и валидны.
3. Использовать собственный source_cache.json.
4. При отсутствии данных запросить GET /adapter/api/v1/torrents/{hash}/filestats.
5. При cache miss запросить ограниченный acquisition через adapter.
6. При недоступности адаптера или отключённой интеграции сохранить существующий fallback action=get и /playlist.

В результате полный action=list не раздувается FileStats для всех torrent'ов, повторные sync-run не активируют уже известные hash, а torr2strm остаётся работоспособным напрямую с TorrServer.

Генерируемые STRM-ссылки должны использовать внешний URL адаптера: /play/{hash}/{file_id}. Если оставить прямой TorrServer URL, playback обойдёт lifecycle manager.

## 4. Jellyfin

Jellyfin — основной источник событий о пользовательском просмотре в текущем медиасервере.

### PlaybackStart

Нужен небольшой webhook receiver, plugin или интеграционный компонент, который:
- получает playback start event;
- определяет именно реально выбранный MediaSource;
- проверяет, что source URL указывает на настроенный adapter;
- извлекает infohash и file ID из URL TorrServer playback;
- передаёт session_id, hash и file ID в POST /adapter/api/v1/playback/start.

Не идентифицировать torrent только по названию фильма или пути библиотеки. Надёжный ключ — hash из реально выбранного playback source.

Lease следует зарегистрировать до допуска release для этого hash. Сам запрос /play также виден адаптеру и может использоваться как дополнительное подтверждение активности.

### PlaybackStop

По соответствующему событию передать session_id в POST /adapter/api/v1/playback/stop. Stop закрывает только свою сессию. При нескольких одновременных просмотрах hash остаётся активным, пока не закрыт последний lease.

### Повторный запуск, пауза и seek

События паузы, seek, reconnect и повторного запуска не должны приводить к мгновенному drop. Нужны grace period, идемпотентность и expiry leases. Конкретную семантику Jellyfin events и доступные поля следует подтвердить на установленной версии Jellyfin во время реализации.

## 5. Kodi и другие клиенты

Если Kodi/Elementum открывает STRM URL адаптера, HTTP запросы идут через reverse proxy. Адаптер может наблюдать обращения к /play/{hash}/{file_id}.

Один HTTP запрос не равен всей playback-сессии: возможны Range, seek, несколько запросов и reconnect. Поэтому:
- request observation — дополнительный сигнал активности;
- lifecycle для Jellyfin опирается на явные Start/Stop;
- для Kodi и прочих клиентов нужна lease-модель на основе активности и idle timeout либо отдельная интеграция;
- при неопределённости политика должна предпочитать не сбрасывать потенциально используемый torrent.

## 6. Seerr, Radarr, Sonarr, Prowlarr и JacRed

Этим компонентам не требуется прямая интеграция с адаптером. Типовой поток остаётся прежним:

Seerr / Radarr / Sonarr / Prowlarr / JacRed → arr2torr → Torr Adapter → TorrServer

Адаптер не дублирует логику выбора релизов, ARR history, retry или blocklist. Его зона ответственности начинается на HTTP/API границе TorrServer.

## 7. Jellyfin2Torr_HotCached: возможная интеграция

Torr Adapter и Jellyfin2Torr_HotCached решают разные задачи и должны оставаться отдельными службами.

**Torr Adapter:**
- управляет активными torrent-объектами и cache TorrServer через штатный API;
- сохраняет FileStats в собственной SQLite;
- учитывает playback leases;
- решает, когда вызвать action=drop.

**HotCached:**
- имеет собственную libtorrent-сессию;
- хранит полезные pieces в собственном SSD cache;
- предварительно загружает HEAD/TAIL диапазоны выбранных media-файлов;
- управляет своими ACTIVE/PREWARM очередями и LRU;
- может получать события Jellyfin для promotion в ACTIVE.

Это два разных уровня кэширования. Данные HotCached не являются cache TorrServer, а action=drop не должен удалять или повреждать файлы HotCached.

### Возможная схема событий

Jellyfin PlaybackStart/PlaybackStop → Torr Adapter event handling → (1) lifecycle manager TorrServer и (2) опциональный callback в HotCached.

Альтернативно Jellyfin может отправлять одинаковые webhooks напрямую обоим компонентам. Выбор схемы отложен до отдельного этапа.

Для MVP адаптера HotCached не обязателен. Текущая спецификация HotCached описывает отдельный сервис. Связь между проектами должна быть отдельным этапом после проверки базового lifecycle manager.

Нужно отдельно определить реакцию HotCached на PlaybackStop: удалить запись, понизить приоритет, перевести в PREWARM или сохранить уже загруженные pieces. PlaybackStop не следует автоматически трактовать как требование удалить полезный piece cache.

## 8. Автономность и fallback

Интеграция опциональна:
- arr2torr продолжает работать по штатному TorrServer API;
- torr2strm сохраняет собственный FileStats cache и fallback;
- отсутствие HotCached никак не мешает Torr Adapter;
- отключение адаптера позволяет вернуть URL TorrServer в конфигурацию клиентов без миграции torrent DB;
- при недоступности adapter webhook playback не должен зависеть от успешной доставки события Start/Stop.

Адаптер не меняет формат STRM и правила определения категорий/качества, которыми владеет torr2strm.
