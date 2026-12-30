# STATUS — Tetrad

> Памятка для ИИ-агентов и разработчиков. Проверено по коду 2026-12-30 (коммит до этого файла: `bec39a5`).

## Назначение
**Tetrad** — рисование по клеточкам «как в школьной тетради». Линии прилипают к узлам сетки, заливка замкнутых областей, страницы тетради с анимацией перелистывания или бесконечное поле. Офлайн, без регистрации.
Онлайн: https://finn013.github.io/Tetrad/ · релиз `v1.0` (2026-10-31): `Tetrad.html`, `.apk`, `-Setup.exe`, `-Portable.exe`.

## Стек
Один HTML-файл (~1120 строк, ~70 КБ, местами плотный «однострочный» JS), vanilla JS + Canvas 2D. Хранение: IndexedDB `tetrad-db`, стор `kv` (ключ-значение), запасной вариант — `localStorage` с префиксом `tetrad:` (`Tetrad.html:769–792`). Интерфейс на русском.

## Карта файлов
| Файл | Что это |
|---|---|
| `Tetrad.html` | **Исходник** приложения. |
| `docs/index.html` | Копия для Pages; отличается только `<head>` (meta для iOS, манифест, apple-touch-icon, регистрация `sw.js`, строки 6–12). |
| `docs/sw.js`, `docs/manifest.webmanifest`, `docs/icon-*.png`, `docs/apple-touch-icon.png` | PWA-обвязка. |
| `assets/icon.png` | Иконка README. |

### Ориентиры в `Tetrad.html`
- Сетки: `square`, `triangle`, `hexagon` (~`:294–296`); у каждой «тетради» свои страницы (`freshNotebooks`, `nbCur`, `switchNotebook`).
- Режимы: «Тетрадь» (`inPage`, `fitPage`) и «Бесконечное поле» (масштаб сетки `gridScale` 10–200).
- Геометрия: `screenToWorld/worldToScreen`, `getAllIntersectionPoints` (с кэшем, `invalidateIntersectionCache`), `segmentIntersection`, `pointInPolygon`.
- Заливка: по контуру (`handleContourTap`) и автозаливка тапом `autoFillArea` `:563` — растровые «pixel fills», сериализуются как картинка (`serPF/hydratePF`).
- История: `saveState/undo/redo`.
- Страницы: `gotoPage/turnPage/addPage/deletePage`, анимация `animateFlip` `:935`.
- Сохранение: `fullState/applyFullState` `:1008`, `markDirty` → `saveNow` `:1073` (автосохранение с таймером), проекты `getProjects/saveProjects`.
- `initApp` `:1078` — загрузка; **миграция** со старых ключей `gridDrawing_autosave` и `gridProjects` в `localStorage`.
- Экспорт PNG страницы/поля, экспорт/импорт всех тетрадей `.json`.

## Как запустить / собрать
Открыть `Tetrad.html`. Сборки нет. Деплой: правку перенести в `docs/index.html` с сохранением PWA-`<head>`, поднять версию кэша в `docs/sw.js`, push в `main` (Pages из `/docs`).

## Что готово
Всё из README: три сетки, два режима, страницы с перелистыванием, линии (цвет/толщина/пунктир), удаление линии или отрезка, два вида заливки, undo/redo, зум/пан (колесо и два пальца), автосохранение, PNG/JSON, проекты, релизы на всех платформах. TODO/FIXME нет.

## Незавершённое / риски
- Растровые заливки хранятся как изображения внутри состояния — при большом числе заливок состояние и JSON-экспорт быстро растут.
- Ошибки и подтверждения через `alert` (`:1037`, `:1054`, `:1058`).
- Код сжат (длинные строки, короткие имена) — править аккуратно, лучше форматировать только изменяемый фрагмент, чтобы не раздувать diff.
- Тестов нет.

## Связанные репозитории
Шаблон как у CrystalNotes, FXManual, MigraineDiary, Hypervault. Общего кода нет.

## Соглашения
- Все данные — через `kvGet/kvSet`; новые ключи добавлять туда же, не напрямую в `localStorage`.
- Исходник — корневой `Tetrad.html`; `docs/index.html` — производная копия.
