```mermaid
flowchart TB
    %% Зовнішні системи та актори (поза межею MGS Lore System)
    Reader["«external»<br/>Reader / Browser<br/>(Перегляд каталогу та хронології ігор)"]
    KonamiAPI["«external»<br/>Konami Archive API<br/>(Джерело канонічних метаданих та верифікації)"]

    %% Зовнішні інтерфейси (Lollipop / Required-Provided)
    ICharacterSyncAPI(("ICharacterSyncAPI"))
    IKonamiVerificationClient(("IKonamiVerificationClient"))

    %% Межа системи
    subgraph SystemBoundary["MGS Lore System (Межа системи)"]
        direction TB

        %% Порти на межі системи
        PortWeb["«port»<br/>Web HTTPS Port"]
        PortSync["«port»<br/>Sync REST Port"]
        PortVerify["«port»<br/>Verification Client Port"]

        %% 1. Шар UI
        subgraph UILayer["1. UI Layer (Presentation)"]
            direction TB
            WebUI["«component»<br/>Lore Web UI<br/>(Read-only: досьє, хронологія ігор,<br/>індикатор has_canon_conflict; REQ-UB-01, REQ-ST-02)"]
        end

        %% Контракт між UI та API шлюзом читання
        ICatalogReadAPI(("ICatalogReadAPI"))

        %% 2. Шар API / Gateway
        subgraph APILayer["2. API / Gateway Layer"]
            direction LR
            CatalogCtrl["«component»<br/>CatalogController<br/>(GET каталог, фільтрація, таймлайн,<br/>заголовок X-Data-Status: STALE; REQ-OP-01)"]
            SyncCtrl["«component»<br/>SyncController<br/>(PUT /api/v1/characters/{id}/sync,<br/>мапінг статусів 200, 404, 409, 504)"]
        end

        %% 3. Шар бізнес-логіки (Services)
        subgraph ServiceLayer["3. Business Logic Layer (Services)"]
            direction LR
            CatalogSvc["«component»<br/>CatalogService<br/>(Оркестрація UC-1: читання з кешу,<br/>фільтрація та сортування; REQ-EV-04, REQ-EV-05)"]
            SyncSvc["«component»<br/>SyncService<br/>(Оркестрація UC-2: звірка final_status,<br/>фіксація has_canon_conflict, паралельна обробка)"]
            LockCacheMgr["«component»<br/>LockCacheManager<br/>(Песимістичні блокування Lock-First,<br/>керування кешем TTL = 24h; ADR-003)"]
        end

        %% 4. Шар доступу до даних (Data Access)
        subgraph DataAccessLayer["4. Data Access Layer (Repositories)"]
            direction LR
            CharRepo["«component»<br/>CharacterRepository<br/>(findById, updateStatus, search)"]
            SnakeRepo["«component»<br/>SnakeRepository<br/>(syncProfile, findByClone)"]
            GameRepo["«component»<br/>GameRepository<br/>(validateChronOrderUnique, getTimeline; REQ-UB-03)"]
        end

        %% 5. Шар збереження даних (Storage / DB)
        subgraph StorageLayer["5. Storage / Persistence Layer"]
            direction LR
            PostgresDB[("«database»<br/>PostgreSQL Database<br/>(Character, Snake, Game, Character_Game; ADR-004)")]
            RedisStore[("«storage»<br/>Redis Store<br/>(Блокування запису та кеш TTL 24h; ADR-004)")]
        end

        %% Зв'язки портів із внутрішніми компонентами та зовнішніми інтерфейсами
        PortWeb -->|"HTTPS / HTML (uk-UA)"| WebUI
        WebUI -.->|"Required"| ICatalogReadAPI
        ICatalogReadAPI ---|"Provided"| CatalogCtrl

        SyncCtrl ---|"Provided"| PortSync
        PortSync --- ICharacterSyncAPI

        SyncSvc -.->|"Required"| PortVerify
        PortVerify -.-> IKonamiVerificationClient

        %% Внутрішні залежності між компонентами та БД (пунктир без зайвих інтерфейсів)
        CatalogCtrl -.->|"Виклик сценаріїв UC-1"| CatalogSvc
        SyncCtrl -.->|"Виклик оркестрації UC-2"| SyncSvc

        CatalogSvc -.->|"Читання кешу / перевірка STALE"| LockCacheMgr
        SyncSvc -.->|"acquireLock / releaseLock / invalidateCache"| LockCacheMgr

        CatalogSvc -.->|"Запити читання та пошуку"| CharRepo
        CatalogSvc -.->|"Фільтрація за is_clone / codename"| SnakeRepo
        CatalogSvc -.->|"Сортування за chron_order"| GameRepo

        SyncSvc -.->|"findById / updateStatus"| CharRepo
        SyncSvc -.->|"syncProfile"| SnakeRepo
        SyncSvc -.->|"validateChronOrderUnique"| GameRepo

        CharRepo -.->|"SQL"| PostgresDB
        SnakeRepo -.->|"SQL"| PostgresDB
        GameRepo -.->|"SQL"| PostgresDB

        LockCacheMgr -.->|"Redis Protocol"| RedisStore
    end

    %% Зовнішні зв'язки через межу системи
    Reader -->|"GET запити перегляду"| PortWeb
    KonamiAPI -.->|"Required: PUT sync"| ICharacterSyncAPI
    IKonamiVerificationClient ---|"Provided: верифікація"| KonamiAPI

    %% Стилізація контурів із контрастним текстом для світлої та темної тем GitHub
    style SystemBoundary fill:#f8fafc,stroke:#1e293b,stroke-width:2px,stroke-dasharray:6 4,color:#0f172a
    style UILayer fill:#eff6ff,stroke:#3b82f6,stroke-width:1px,color:#0f172a
    style APILayer fill:#f0fdf4,stroke:#22c55e,stroke-width:1px,color:#0f172a
    style ServiceLayer fill:#fefce8,stroke:#eab308,stroke-width:1px,color:#0f172a
    style DataAccessLayer fill:#fdf4ff,stroke:#a855f7,stroke-width:1px,color:#0f172a
    style StorageLayer fill:#fff1f2,stroke:#f43f5e,stroke-width:1px,color:#0f172a
    style Reader fill:#e2e8f0,stroke:#475569,stroke-width:1px,color:#0f172a
    style KonamiAPI fill:#e2e8f0,stroke:#475569,stroke-width:1px,color:#0f172a
    style PortWeb fill:#cbd5e1,stroke:#334155,stroke-width:1px,color:#0f172a
    style PortSync fill:#cbd5e1,stroke:#334155,stroke-width:1px,color:#0f172a
    style PortVerify fill:#cbd5e1,stroke:#334155,stroke-width:1px,color:#0f172a
    style ICharacterSyncAPI fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#0f172a
    style ICatalogReadAPI fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#0f172a
    style IKonamiVerificationClient fill:#fef9c3,stroke:#ca8a04,stroke-width:1.5px,color:#0f172a
```

### Трасування компонентів та залежностей до артефактів 1–4 лаб

| Елемент діаграми | Архітектурний шар / Тип | Джерела (ЛР №1–4, ADR) | Роль та трасування |
| :--- | :--- | :--- | :--- |
| `Reader / Browser` | Зовнішній актор (`«external»`) | ЛР №2 (`REQ-UB-01`, `NFR-PLATFORM-01`) | Перегляд каталогу, досьє персонажів і таймлайну в режимі read-only. |
| `Konami Archive API` | Зовнішня система (`«external»`) | ЛР №2 (`REQ-EV-01`), ЛР №3 (`ADR-001`, `diagrams.md`) | Джерело канонічних метаданих; ініціює синхронізацію та відповідає на верифікацію. |
| `PortWeb` | Порт межі системи (`«port»`) | ЛР №5 (`finalspec.md`), ЛР №2 (`NFR-LOCALE-01`) | Точка входу HTTPS-запитів читання (`uk-UA`) до веб-інтерфейсу. |
| `PortSync` | Порт межі системи (`«port»`) | ЛР №3–4 (`UC-2`), ЛР №5 (`finalspec.md`) | Вхідний REST-порт для запитів оновлення `PUT /api/v1/characters/{id}/sync`. |
| `PortVerify` | Порт межі системи (`«port»`) | ЛР №4 (`diagram.md`), ЛР №5 (`finalspec.md`) | Вихідний клієнтський порт для верифікації метаданих у зовнішньому API. |
| `Lore Web UI` | 1. UI Layer (`«component»`) | ЛР №2 (`REQ-UB-01`, `REQ-ST-02`), ЛР №3 (`ADR-002`) | Read-only інтерфейс відображення карток, хронології та прапорця `has_canon_conflict`. |
| `ICatalogReadAPI` | Інтерфейс (`Provided` / `Required`) | ЛР №2 (`UC-1`), ЛР №5 (`finalspec.md`) | Внутрішній контракт читання каталогу, фільтрації, пошуку й таймлайну для UI. |
| `CatalogController` | 2. API / Gateway (`«component»`) | ЛР №2 (`REQ-OP-01`, `NFR-PERF-01`, `NFR-RATE-01`) | Обробка публічних `GET`-запитів і додавання заголовка `X-Data-Status: STALE`. |
| `SyncController` | 2. API / Gateway (`«component»`) | ЛР №2 (`UC-2`), ЛР №3–4 (`diagrams.md`, `diagram.md`) | Реалізує `ICharacterSyncAPI`, валідує payload і мапить винятки у HTTP `200`, `404`, `409`, `504`. |
| `ICharacterSyncAPI` | Зовнішній інтерфейс (`Provided`) | ЛР №2 (`UC-2`), ЛР №3 (`diagrams.md`) | Контракт прийому запитів синхронізації метаданих від `Konami Archive API`. |
| `CatalogService` | 3. Business Logic (`«component»`) | ЛР №2 (`UC-1`, `REQ-EV-04`, `REQ-EV-05`, `REQ-OP-02`) | Бізнес-логіка вибірки з кешу або БД, фільтрації за `is_clone` і сортування за `chron_order`. |
| `SyncService` | 3. Business Logic (`«component»`) | ЛР №2 (`REQ-EV-02`), ЛР №3–4 (`diagrams.md`, `diagram.md`) | Оркестрація `UC-2`, звірка `final_status`, виставлення `has_canon_conflict`. |
| `IKonamiVerificationClient` | Зовнішній інтерфейс (`Required`) | ЛР №4 (`diagram.md`), ЛР №5 (`finalspec.md`) | Контракт запиту верифікації метаданих перед фіксацією змін (таймаут $\rightarrow$ `504`). |
| `LockCacheManager` | 3. Business Logic (`«component»`) | ЛР №2 (`REQ-ST-01`, `NFR-CACHE-01`), ЛР №3 (`ADR-003`) | Блокування Lock-First (`acquireLock`, `releaseLock` $\rightarrow$ `409`) та кеш `TTL = 24h`. |
| `CharacterRepository` | 4. Data Access (`«component»`) | ЛР №1 (`model.md`), ЛР №3–4 (`diagrams.md`, `diagram.md`) | Доступ до сутності `Character` (`findById`, `updateStatus`, пошук за ім'ям). |
| `SnakeRepository` | 4. Data Access (`«component»`) | ЛР №1 (`model.md`), ЛР №3 (`ADR-001`, `diagrams.md`) | Доступ до сутності `Snake` (`syncProfile`, фільтрація за `is_clone` і `codename`). |
| `GameRepository` | 4. Data Access (`«component»`) | ЛР №1 (`model.md`), ЛР №2 (`REQ-UB-03`), ЛР №3 (`ADR-002`) | Доступ до сутності `Game` (`validateChronOrderUnique`, вибірка хронології). |
| `PostgreSQL Database` | 5. Storage (`«database»`) | ЛР №1 (`model.md`), ЛР №5 (`ADR-004`) | Реляційне сховище таблиць `Character`, `Snake`, `Game`, `Character_Game`. |
| `Redis Store` | 5. Storage (`«storage»`) | ЛР №3 (`ADR-003`), ЛР №5 (`ADR-004`) | In-memory сховище песимістичних блокувань запису та кешу з `TTL = 24h`. |