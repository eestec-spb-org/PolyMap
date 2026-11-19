# Архитектура PolyMap

## 1. Принцип разделения

Монорепозиторий. Верхние папки соответствуют контейнерам C4, папки внутри приложений — доменам из реестра требований (CAT, FIND, ROUTE, MAP, ISSUE, COMMENT, PRODUCT, SCHEDULE).

Один домен называется одинаково во всех частях: заявки — это `issues/` в веб-карте, в кабинете, на сервере и в тестах.

## 2. Контейнеры (C4 level 2, текст)

1. Веб-карта — `apps/visitor` (Expo + React Native Web, MapLibre GL JS)
2. Локальные карты — IndexedDB на устройстве посетителя (`apps/visitor/src/offline`)
3. Кабинет сопровождения — `apps/admin` (публикация карт, стол заявок)
4. Сервер приложения — `apps/api` (FastAPI)
5. База данных — PostgreSQL (каталог, версии зданий, заявки, события)
6. Хранилище карт и материалов — файловое, доступ через `apps/api/app/storage.py`
7. Инструмент подготовки карт — `tools/map-builder` (IfcOpenShell)
8. Внешние: репозиторий зданий `bonsai-ifc-workspace`, Bonsai в Blender, Расписание СПбПУ (последующий релиз)

## 3. Структура репозитория

```text
polymap/
├── apps/
│   ├── visitor/          # веб-карта; позже Android/iOS из того же кода
│   ├── admin/            # кабинет сопровождения
│   └── api/              # сервер приложения
├── packages/             # общий TypeScript для visitor и admin
│   ├── navigation/       # поиск и маршрутизация, без React
│   ├── map-data/         # типы и чтение пакета здания
│   ├── map-style/        # стиль и слои MapLibre
│   └── api-client/       # клиент, сгенерированный из OpenAPI
├── contracts/            # схема пакета здания, openapi.json
├── tools/map-builder/    # IFC → пакет здания
├── e2e/                  # Playwright по процессам P01–P05
├── infra/                # docker-compose, nginx
└── docs/                 # C4, требования, ADR
```

Модели зданий здесь не хранятся: master-модели лежат в `bonsai-ifc-workspace` (`buildings/<id>/model/current/*.ifc`).

## 4. Внутри приложений

- `apps/visitor/app/`: маршруты Expo Router, файл = URL (`/building/<id>`, `/place/<id>`, `/route?from=&to=`).
- `apps/visitor/src/features/<домен>/`: экраны и хуки домена — `catalog`, `search`, `routing`, `issues`, `metrics`.
- `apps/visitor/src/map/`, `apps/visitor/src/offline/`: единственные места с платформенным кодом (`*.web.tsx` / `*.native.tsx`).
- `apps/admin/src/pages/`: экраны, собранные из `features/` — `auth`, `publishing`, `versions`, `issues`, `metrics`.
- `apps/api/app/modules/<компонент C3>/`: `router.py` → `service.py` → `models.py`, плюс `schemas.py`. Модули: `access`, `catalog`, `versions`, `publishing`, `issues`, `metrics`; позже `comments`, `schedule`.
- `tools/map-builder/map_builder/`: шаги по C3 — `load` → `checks` → `extract` → `review` → `package`.

## 5. Пакет здания

Центральный артефакт: его собирает `map-builder`, публикует `api`, скачивает и хранит `visitor`.

```text
nik@3/
├── manifest.json     # id здания, версия, хэши файлов, исходная модель
├── *.geojson         # IMDF: building, level, unit, opening, amenity, occupant, relationship
└── graph.json        # граф проходов
```

Формат описан в `contracts/building-package/schema.json`. TypeScript-типы и Pydantic-модели генерируются из него командой `pnpm gen`.

## 6. Ключевые архитектурные решения

- Поиск и маршрут считаются в браузере (`packages/navigation`), поэтому работают и на локальной карте.
- Пакет здания заменяется целиком по версии здания: на устройстве не бывает частично обновлённой карты (НФТ-003).
- Пакет генерируется из IFC и хранится отдельно от master-модели.
- Выбранное место хранится в URL: ссылка на место (ФТ-012) и сохранение выбора при масштабировании (ФТ-018) не требуют отдельной логики.
- Модули сервера обращаются друг к другу только через `service.py`, как на C3.
- API разделено на `/api/public/*` (без входа, для веб-карты) и `/api/admin/*` (через `access`).

## 7. Используемые технологии

- Веб-карта: TypeScript, React Native + Expo, React Native Web, Expo Router, MapLibre GL JS, позже MapLibre React Native.
- Данные карт: IMDF/GeoJSON, IndexedDB.
- Кабинет: React + TypeScript.
- Сервер: FastAPI + Pydantic, PostgreSQL + SQLAlchemy + Alembic.
- Подготовка карт: IfcOpenShell, IDS, IfcDiff, IfcClash.
- Тесты: Playwright + реальные устройства (Safari на iPhone, Chrome на Android).
- Монорепозиторий: pnpm workspaces (TypeScript), uv (Python).
