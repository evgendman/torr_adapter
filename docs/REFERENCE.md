# Исходные репозитории и технические основания

Документ фиксирует исходный код и проектные материалы, использованные при формировании архитектуры Torr Adapter. Ссылки на TorrServer закреплены за исследованной версией MatriX.145; ссылки на собственные проекты указывают на их основные ветки и могут изменяться вместе с разработкой.

## 1. TorrServer upstream

Репозиторий: [YouROK/TorrServer](https://github.com/YouROK/TorrServer)  
Исследованная версия: [MatriX.145](https://github.com/YouROK/TorrServer/tree/MatriX.145)

Ключевые исходники:

- [server/web/api/torrents.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/web/api/torrents.go) — обработка штатных actions add/get/set/rem/list/drop/wipe.
- [server/torr/apihelper.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/torr/apihelper.go) — GetTorrent, SetTorrent, RemTorrent, ListTorrent и DropTorrent.
- [server/torr/torrent.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/torr/torrent.go) — создание активного torrent, GotInfo, Status, Close и drop.
- [server/torr/storage/torrstor/storage.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/torr/storage/torrstor/storage.go) — карта cache объектов.
- [server/torr/storage/torrstor/cache.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/torr/storage/torrstor/cache.go) — инициализация и закрытие cache.
- [server/torr/state/state.go](https://github.com/YouROK/TorrServer/blob/MatriX.145/server/torr/state/state.go) — TorrentStatus, Data и FileStats модели.

### Зафиксированные наблюдения

1. action=get для DB-only записи способен создать активный torrent и запустить получение metadata. Поэтому его нельзя считать пассивным read-only API.
2. action=drop закрывает активный объект и связанные cache/runtime ресурсы, сохраняя torrent-запись в БД TorrServer.
3. action=rem удаляет torrent-запись и не является альтернативой drop для освобождения ресурсов.
4. action=list возвращает inventory, но DB-only записи не обязательно имеют верхнеуровневый FileStats.
5. В MatriX.145 нет готового штатного endpoint для чтения FileStats из сохранённого metainfo без активации torrent.
6. Освобождение объектов Go не означает обязательного мгновенного возврата всей памяти операционной системе.

Эти наблюдения следует повторно проверить на реально установленной сборке до включения автоматического release.

## 2. arr2torr

Репозиторий: [evgendman/arr2torr](https://github.com/evgendman/arr2torr)

Материалы:
- [src/importer.py](https://github.com/evgendman/arr2torr/blob/main/src/importer.py) — текущая реализация add и FileStats verification.
- [docs/TORRENT-LIFECYCLE.md](https://github.com/evgendman/arr2torr/blob/main/docs/TORRENT-LIFECYCLE.md) — жизненный цикл импорта и проверка FileStats.
- [docs/ARCHITECTURE.md](https://github.com/evgendman/arr2torr/blob/main/docs/ARCHITECTURE.md) — архитектура импортёра.

Текущая логика использует action=add, проверяет ответ, а при необходимости выполняет ограниченную последовательность action=get. Именно эти штатные ответы можно наблюдать в Torr Adapter и использовать для наполнения общего FileStats cache, не добавляя отдельный параллельный опрос.

Будущая интеграция должна отдельно определить identity/import intent. Сам факт action=get недостаточен для вывода, что объект безопасно сбросить.

## 3. torr2strm

Репозиторий: [evgendman/torr2strm](https://github.com/evgendman/torr2strm)

Материалы:
- [torr2strm.py](https://github.com/evgendman/torr2strm/blob/main/torr2strm.py) — текущая логика чтения inventory и FileStats.
- [docs/ARCHITECTURE.md](https://github.com/evgendman/torr2strm/blob/main/docs/ARCHITECTURE.md) — source of truth, fallback и собственный FileStats cache.

Текущая архитектура torr2strm уже имеет локальный durable cache FileStats по infohash и fallback через штатные TorrServer endpoint'ы. Интеграция адаптера должна быть дополнительным источником между local cache и штатным acquisition fallback, а не заменой локального cache.

Источник данных о наличии torrent остаётся TorrServer через action=list. FileStats могут приходить из локального cache адаптера, но SQLite адаптера не должна подменять TorrServer inventory.

## 4. Jellyfin2Torr_HotCached

Репозиторий: [evgendman/Jellyfin2Torr_HotCached](https://github.com/evgendman/Jellyfin2Torr_HotCached)

Материалы:
- [SPECIFICATION.ru.md](https://github.com/evgendman/Jellyfin2Torr_HotCached/blob/main/SPECIFICATION.ru.md) — назначение, очереди, prewarm/active политика и интеграция Jellyfin.
- [ROADMAP.ru.md](https://github.com/evgendman/Jellyfin2Torr_HotCached/blob/main/ROADMAP.ru.md) — этапы реализации.
- [TEST_PLAN.ru.md](https://github.com/evgendman/Jellyfin2Torr_HotCached/blob/main/TEST_PLAN.ru.md) — план испытаний.

HotCached — самостоятельный BitTorrent peer/cache на базе libtorrent, предназначенный для получения выбранных pieces и помощи потоковому воспроизведению. Он не должен объединяться с cache TorrServer или с FileStats DB адаптера.

Предполагаемая связь с Torr Adapter — нормализованные PlaybackStart/PlaybackStop events. Доставка событий может быть прямой из Jellyfin в оба сервиса либо через adapter callback. Это отложенное направление, не требование MVP.

## 5. Интерпретация ссылок

Ссылки на upstream TorrServer закреплены за MatriX.145, потому что именно эта версия была исследована. Ссылки на собственные репозитории указывают на main и отражают текущее состояние на дату подготовки концепции; при будущей работе следует сначала проверить актуальный release/tag и код, а не полагаться только на старое описание.
