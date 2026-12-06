```mermaid
flowchart TB
    %% Зовнішні системи та актори (поза межею MGS Lore System)
    Reader["Reader / Browser<br/>(Зовнішній актор: перегляд каталогу та таймлайну)"]
    KonamiAPI["Konami Archive API<br/>(Зовнішня система: канонічні метадані та верифікація)"]

    %% Межа системи
    subgraph SystemBoundary["MGS Lore System (Межа системи)"]
        direction TB

        %% 1. Шар UI
        subgraph UILayer["1. UI Layer (Presentation)"]
            direction TB
            WebUI["«component»<br/>Lore Web UI<br/>(Read-only: картки персонажів, хронологія ігор,<br/>індикатор has_canon_conflict; REQ-UB-01, REQ-ST-02)"]
        end

        %% 2. Шар API / Gateway
        subgraph APILayer["2. API / Gateway Layer"]
            direction TB
            SyncCtrl["«component»<br/>SyncController<br/>(REST API шлюз, валідація payload, мапінг статусів<br/>200 / 404 / 409 / 504, заголовок X-Data-Status: STALE)"]
        end

        %% 3. Шар бізнес-логіки (Services)
        subgraph ServiceLayer["3. Business Logic Layer (Services)"]
            direction TB
            SyncSvc["«component»<br/>SyncService<br/>(Оркестрація UC-2, звірка final_status,<br/>фіксація has_canon_conflict, паралельна обробка)"]
            LockCacheMgr["«component»<br/>LockCacheManager<br/>(Песимістичні блокування Lock-First,<br/>керування кешем TTL = 24h; ADR-003)"]
        end

        %% 4. Шар доступу до даних (Data Access)
        subgraph DataAccessLayer["4. Data Access Layer (Repositories)"]
            direction LR
            CharRepo["«component»<br/>CharacterRepository<br/>(findById, updateStatus)"]
            SnakeRepo["«component»<br/>SnakeRepository<br/>(syncProfile)"]
            GameRepo["«component»<br/>GameRepository<br/>(validateChronOrderUnique; REQ-UB-03)"]
        end

        %% 5. Шар збереження даних (Storage / DB)
        subgraph StorageLayer["5. Storage / Persistence Layer"]
            direction LR
            PostgresDB[("«database»<br/>PostgreSQL Database<br/>(Таблиці: Character, Snake, Game, Character_Game)")]
            RedisStore[("«storage»<br/>Redis Store<br/>(Блокування рівня запису та кеш TTL 24h)")]
        end

        %% Внутрішні зв'язки та інтерфейси
        WebUI -->|"Required / Provided: ICharacterSyncAPI<br/>(GET читання каталогу, досьє та таймлайну)"| SyncCtrl

        SyncCtrl -->|"Виклик оркестрації UC-2:<br/>syncCharacter(id, payload)"| SyncSvc

        SyncSvc -->|"Required / Provided: ILockCacheService<br/>(acquireLock, releaseLock, invalidateCache)"| LockCacheMgr

        SyncSvc -->|"Required / Provided: ILoreRepository<br/>(findById, updateStatus)"| CharRepo
        SyncSvc -->|"Required / Provided: ILoreRepository<br/>(syncProfile)"| SnakeRepo
        SyncSvc -->|"Required / Provided: ILoreRepository<br/>(validateChronOrderUnique)"| GameRepo

        CharRepo -->|"Required / Provided: ISqlStorage<br/>(SQL CRUD / SELECT)"| PostgresDB
        SnakeRepo -->|"Required / Provided: ISqlStorage<br/>(SQL UPSERT / JOIN)"| PostgresDB
        GameRepo -->|"Required / Provided: ISqlStorage<br/>(SQL UNIQUE check)"| PostgresDB

        LockCacheMgr -->|"Required / Provided: ICacheStorage<br/>(SET NX lock, GET/DEL TTL 24h)"| RedisStore
    end

    %% Зовнішні зв'язки через межу системи
    Reader -->|"HTTPS / HTML (uk-UA)<br/>Перегляд у режимі Read-only"| WebUI
    KonamiAPI -->|"Provided: ICharacterSyncAPI<br/>PUT /api/v1/characters/{id}/sync"| SyncCtrl
    SyncSvc -->|"Required: IKonamiVerificationClient<br/>Запит верифікації метаданих (timeout -> 504)"| KonamiAPI

    %% Стилізація для візуального розмежування контурів на GitHub (із контрастним текстом для темної теми)
    style SystemBoundary fill:#f8fafc,stroke:#1e293b,stroke-width:2px,stroke-dasharray: 6 4,color:#0f172a
    style UILayer fill:#eff6ff,stroke:#3b82f6,stroke-width:1px,color:#0f172a
    style APILayer fill:#f0fdf4,stroke:#22c55e,stroke-width:1px,color:#0f172a
    style ServiceLayer fill:#fefce8,stroke:#eab308,stroke-width:1px,color:#0f172a
    style DataAccessLayer fill:#fdf4ff,stroke:#a855f7,stroke-width:1px,color:#0f172a
    style StorageLayer fill:#fff1f2,stroke:#f43f5e,stroke-width:1px,color:#0f172a
    style Reader fill:#e2e8f0,stroke:#475569,stroke-width:1px,color:#0f172a
    style KonamiAPI fill:#e2e8f0,stroke:#475569,stroke-width:1px,color:#0f172a