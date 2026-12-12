# Дорожная карта Torr Adapter

**Статус:** планирование. Галочки ниже отражают только документы, созданные в рамках фиксации идеи; программная реализация не начата.

## Этап 0. Зафиксировать контракт и измерить исходное поведение

- [x] Создать репозиторий и зафиксировать исходную архитектурную концепцию.
- [x] Зафиксировать отказ от форка/изменения исходников TorrServer.
- [x] Зафиксировать использование штатного action=drop, а не rem.
- [x] Разделить FileStats cache адаптера, cache TorrServer и потенциальный HotCached cache.
- [ ] Сверить endpoint semantics с установленной сборкой TorrServer.
- [ ] На тестовых hash измерить action=add, get, list, playlist, drop и rem.
- [ ] Измерить реальный JSON-размер FileStats на выборке torrent'ов разных типов.
- [ ] Измерить освобождение cache/object после drop, включая cgroup memory/RSS с задержкой GC.

**Критерий выхода:** подтверждённые API и release semantics, базовые измерения до/после, понятные риски.

## Этап 1. Минимальный reverse proxy

- [ ] Создать отдельную службу с конфигурацией единственного upstream TorrServer.
- [ ] Проксировать штатные API route без изменения контракта.
- [ ] Проксировать /play потоково, без полной буферизации.
- [ ] Корректно передавать Range, headers, status codes, ошибки и client disconnect.
- [ ] Добавить health/status и структурированные журналы.
- [ ] Защитить собственные управляющие endpoints; запретить произвольный upstream URL.

**Критерий выхода:** существующие клиенты могут временно работать через adapter без функционального отличия от прямого TorrServer.

## Этап 2. SQLite и FileStats cache

- [ ] Реализовать схему torrents, file_stats, acquisition_jobs.
- [ ] Перехватывать FileStats в успешных ответах action=add, action=get и /playlist.
- [ ] Проверять полноту, валидные/уникальные ID, безопасные относительные пути и длины.
- [ ] Сохранять набор атомарно по infohash.
- [ ] Реализовать GET /adapter/api/v1/torrents/{hash}/filestats.
- [ ] Не добавлять FileStats в полный action=list и не менять TorrServer custom data.

**Критерий выхода:** повторный FileStats cache hit возвращается из SQLite без запроса к TorrServer и без активации torrent.

## Этап 3. Acquisition coordinator и import release

- [ ] Реализовать POST .../filestats/acquire с дедупликацией заданий по hash.
- [ ] Добавить лимит параллелизма, deadline, backoff и конечное число попыток.
- [ ] Собирать FileStats из verification-запросов arr2torr вместо дублирования polling.
- [ ] Согласовать client identity/import intent с arr2torr.
- [ ] После валидного FileStats в подтверждённом import-only flow вызывать штатный action=drop.
- [ ] Выполнять release только при отсутствии собственных playback leases.
- [ ] Сохранять результат и причину drop в SQLite.

**Критерий выхода:** новый torrent добавляется/проверяется как раньше, FileStats сохраняются, активный объект освобождается, torrent остаётся в TorrServer и может быть активирован при playback.

## Этап 4. Интеграция arr2torr и torr2strm

- [ ] Переключить TorrServer URL в arr2torr на адаптер.
- [ ] Не менять state machine arr2torr без необходимости.
- [ ] Переключить API URL torr2strm на адаптер.
- [ ] Добавить чтение adapter FileStats endpoint между собственным source cache и штатным acquisition fallback.
- [ ] Сохранить автономную работу torr2strm при отключённом/недоступном адаптере.
- [ ] Формировать STRM playback URL через adapter origin.

**Критерий выхода:** повторный sync не вызывает get/playlist для hash, FileStats которых уже сохранены в adapter или локальном cache torr2strm.

## Этап 5. Playback leases и hot-set

- [ ] Добавить playback_sessions и endpoints Start/Stop.
- [ ] Реализовать Jellyfin integration, передающую фактически выбранный MediaSource, hash, file ID и session ID.
- [ ] Сериализовать playback/release операции по infohash.
- [ ] Реализовать idle grace period и hot-set с ограничением количества/TTL/LRU.
- [ ] Проверить pause, seek, reconnect и несколько параллельных сессий.
- [ ] Добавить наблюдение /play запросов как дополнительный сигнал для не-Jellyfin клиентов.
- [ ] Документировать ограничения клиентов, обходящих адаптер.

**Критерий выхода:** активный просмотр не сбрасывается, после Stop последний lease снимается, torrent удерживается/освобождается согласно проверенной политике.

## Этап 6. Возможная интеграция HotCached

- [ ] Согласовать доставку нормализованных Jellyfin playback events.
- [ ] Выбрать: HotCached получает Jellyfin webhooks напрямую или adapter пересылает события.
- [ ] Согласовать mapping infohash/file ID и ACTIVE/PREWARM state.
- [ ] Определить поведение при PlaybackStop без автоматического удаления полезного piece cache.
- [ ] Проверить peer connectivity между HotCached и TorrServer.
- [ ] Не объединять SQLite/cache HotCached и Torr Adapter без отдельного обоснования.

**Критерий выхода:** HotCached получает события и работает как отдельный libtorrent peer/cache; отключение HotCached не влияет на lifecycle manager TorrServer.

## Сквозные проверки перед production

- [ ] Прозрачность всех используемых штатных API операций.
- [ ] Воспроизведение 1080p и 4K через proxy.
- [ ] Seek, Range, reconnect, отмена stream и параллельные просмотры.
- [ ] Drop при отсутствии playback lease и повторная активация при последующем /play.
- [ ] Запрет drop при активной lease.
- [ ] Повторные Start/Stop и восстановление после пропущенного Stop.
- [ ] Одновременный запрос FileStats несколькими клиентами приводит к одному acquisition.
- [ ] Большой inventory не получает дополнительный FileStats payload.
- [ ] Недоступность адаптера/TorrServer не приводит к ложному удалению cache или torrent.
- [ ] Проверка restart/crash recovery для acquisition и release.
- [ ] Сравнение TorrServer memory/cgroup до и после серии add → FileStats → drop.
- [ ] Проверка реального RAM эффекта отдельно от логического освобождения cache в Go runtime.

## Не входит в ближайший MVP

- Изменение кода или конфигурационной модели внутреннего TorrServer.
- Собственная реализация BitTorrent-протокола и загрузка media pieces адаптером.
- Замена TorrServer как streaming engine.
- Обязательное объединение с HotCached.
- Изменение правил выбора релизов, blocklist и retry policy в ARR.
- Изменение структуры STRM, Jellyfin library или Kodi output.
