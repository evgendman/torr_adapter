# Архитектура Torr Adapter

**Статус:** проектная концепция, не описание существующей реализации.

## 1. Место в системе

Все клиенты TorrServer используют адрес адаптера вместо прямого адреса upstream TorrServer. Адаптер принимает запросы, проксирует штатные маршруты и обслуживает собственные endpoint'ы из SQLite.

**arr2torr / torr2strm / Jellyfin / Kodi → Torr Adapter → TorrServer**  
**Torr Adapter → собственная SQLite (FileStats, leases, jobs, lifecycle state)**

Адаптер имеет один настроенный upstream. Он не должен принимать адрес upstream от HTTP-клиента и превращаться в открытый proxy.

## 2. Зоны ответственности

**TorrServer** остаётся неизменённым. Он хранит torrent membership, получает BitTorrent metadata, управляет активными torrent-объектами/cache и обслуживает воспроизведение.

**Torr Adapter**:
- прозрачно проксирует штатный API и stream endpoint'ы;
- извлекает FileStats из штатных ответов, когда они уже получены;
- хранит полный FileStats inventory по infohash в собственной БД;
- выдаёт FileStats отдельно, без активации TorrServer при cache hit;
- координирует cache-miss acquisition, не допуская дублирующих запросов одного hash;
- регистрирует playback leases;
- принимает решения о drop, grace period и hot-set;
- ведёт диагностику и метрики.

Адаптер не скачивает media payload и не заменяет TorrServer как streaming engine.

## 3. Основные подсистемы

### Reverse proxy

Штатные запросы передаются upstream с сохранением method, path, query, body, значимых headers, status codes, ошибок, Range/Content-Range и потоковой семантики.

Маршрут /play/{hash}/{file_id} проксируется потоково. Нельзя целиком буферизовать media response или менять поведение seek/range. JSON API ответы можно ограниченно разбирать для извлечения FileStats, не меняя ответ клиенту.

### FileStats cache

Ключ — полный нормализованный infohash. Хранить полный проверенный список и исходные id, path, length. Не перенумеровывать и не менять сортировку: file ID участвует в URL /play/{hash}/{file_id}.

Набор должен иметь признак полноты/валидности и версию формата. Частичный набор не выдаётся как готовый FileStats.

### Acquisition coordinator

При cache miss несколько клиентов не должны одновременно активировать один torrent. Coordinator:
- дедуплицирует задания по infohash;
- ограничивает глобальный параллелизм;
- использует deadline, backoff и конечное число попыток;
- различает ошибку hash и общую ошибку upstream;
- сохраняет незавершённое состояние;
- по завершении сохраняет FileStats и передаёт hash lifecycle manager.

В MatriX.145 нет пассивного FileStats endpoint для DB-only записи. При первом cache miss адаптер всё ещё должен получить структуру обычным upstream-путём (action=get или /playlist), который может активировать torrent. Выигрыш адаптера — в том, что после первого успешного получения структура сохраняется и повторно не извлекается.

### Lifecycle manager

| Состояние | Значение | Действие |
|---|---|---|
| ACQUIRING | Torrent активирован для metadata/FileStats | Получить и сохранить структуру, затем release при отсутствии lease |
| PLAYBACK_ACTIVE | Есть активная playback lease | Не выполнять автоматический drop |
| HOT_IDLE | Просмотр завершён, torrent удерживается для быстрого повторного доступа | TTL/LRU/лимит количества |
| DROPPED | Активный объект TorrServer закрыт, DB-запись сохранена | При следующем обращении TorrServer активирует его заново |

Это внутренние состояния адаптера, не новые состояния TorrServer.

### Playback leases

У каждой сессии есть уникальный session_id, infohash и, при необходимости, file ID. Start/Stop идемпотентны. Активность любого файла защищает весь infohash от drop. Несколько пользователей/сессий одного torrent учитываются независимо.

Основной источник Start/Stop — интеграция Jellyfin. Наблюдение HTTP /play — дополнительный сигнал. Один HTTP запрос не всегда равен пользовательской сессии: есть Range, seek, reconnect и паузы. Для клиентов без webhook нужна консервативная lease/idle timeout policy.

### Hot-set manager

После PlaybackStop torrent может оставаться активным в ограниченном наборе недавно просматривавшихся раздач. Ограничители: максимальное число объектов, idle TTL, LRU по последнему фактическому просмотру, исключение активных leases.

Числовые значения выбираются измерениями реальной RAM-нагрузки. Это управление количеством удерживаемых активных объектов, а не уменьшение CacheSize; менять per-torrent CacheSize без отдельного теста 4K playback не требуется.

## 4. Сквозные сценарии

### Новый import: add → FileStats → drop

1. arr2torr посылает action=add через адаптер.
2. Адаптер отмечает hash как добавленный управляемым путём и наблюдает ответ.
3. Если ответ содержит полный валидный FileStats, адаптер сохраняет его.
4. Иначе существующий bounded action=get verification от arr2torr проходит через адаптер; адаптер извлекает FileStats из этого ответа. Не запускается параллельный опрос.
5. После успешной проверки адаптер выполняет штатный action=drop, если playback lease отсутствует и hash ещё находится в import-only фазе.
6. Torrent остаётся в БД TorrServer. torr2strm получает FileStats из SQLite адаптера.

На этом этапе STRM ещё не создан, поэтому обычный playback не должен начаться. Запрашивать у TorrServer число читателей не требуется. Защита обеспечивается собственным учётом состояний и условием, что media-клиенты используют адаптер. Прямой неконтролируемый доступ к TorrServer — отдельный риск.

### Существующий hash без локального FileStats

Read-only FileStats endpoint сначала проверяет SQLite. При cache hit FileStats возвращаются без запроса к TorrServer. При cache miss клиент может запросить acquisition. Coordinator запускает единственную ограниченную upstream-процедуру, сохраняет результат, затем освобождает объект, если lease отсутствует. Первая acquisition старой записи всё ещё может активировать TorrServer; последующие запросы обслуживаются локально.

### Начало просмотра

Jellyfin сообщает Start с session ID и реально выбранным MediaSource. Интеграция проверяет URL адаптера, извлекает infohash/file ID и регистрирует lease. Затем /play/{hash}/{file_id} проксируется к TorrServer. Если объект был dropped, TorrServer штатно активирует его.

Регистрация lease должна быть сериализована с release по infohash, чтобы избежать гонки: playback не должен начаться между проверкой lease и upstream drop.

### Окончание просмотра

Jellyfin посылает Stop с тем же session ID. Закрывается только эта lease. Если другие leases остаются, torrent активен. После последней сессии он попадает в HOT_IDLE либо ставится на отложенный release; TTL/LRU управляет дальнейшим drop.

## 5. SQLite: логическая модель

- **torrents:** infohash, first/last seen, добавлен ли через адаптер, runtime state, last played/released, причина release.
- **file_stats:** infohash, исходный file ID, ordinal, path, length. Уникальность (infohash, file_id); полный набор публикуется атомарно.
- **playback_sessions:** session ID, infohash, file ID, source, start/stop/expiry state.
- **acquisition_jobs:** infohash, state, attempts, deadline, timestamps, last error; одно активное задание на hash.

SQLite — только вспомогательная БД. Torrent membership остаётся у TorrServer.

## 6. Синхронизация и восстановление

- Успешный action=rem очищает локальные FileStats/leases только после подтверждения upstream.
- После action=wipe локальный cache согласуется с результатом wipe.
- Один неудачный action=list не считается подтверждением исчезновения torrent.
- При API/network error данные не удаляются как будто torrent исчез.
- Неполные FileStats не выдаются.
- Незавершённые jobs и leases восстанавливаются с expiry/deadline.
- Ошибка drop не должна удалять FileStats.
- Потерянный Stop не должен навечно удерживать объект: нужен lease expiry/heartbeat.

## 7. Метрики

Собирать: cache hits/misses, acquisitions в очереди и в работе, upstream calls вызванные acquisition, активные leases, число объектов по runtime state, успешные/неуспешные drop, время add→FileStats→release, SQLite size, объём FileStats, RSS/cgroup TorrServer до/после drop и спустя интервалы.

Логическое освобождение объектов/cache и фактическое изменение RSS измерять раздельно.
