Main goal:
побудувати UML Component Diagram архітектури системи MGS Lore DB (у синтаксисі Mermaid C4Component або flowchart з чіткою межею системи та інтерфейсами), яка об'єднує модель даних з 1 лаби (Character, Snake, Game), вимоги з 2 лаби(UC-2, REQ-UB-03, TTL 24h), компоненти взаємодії з 3 лаби(SyncController, SyncService, LockCacheManager) та поведінковий процес з 4 лаби.

Межа системи та учасники(Components & External Integrations):
- Зовнішні системи(поза межею MGS Lore System):
  - Reader/Browser: зовнішній персонаж для перегляду каталогу персонажів та хронології ігор.
  - Konami Archive API: зовнішнє джерело канонічних метаданих, яке ініціює PUT /api/v1/characters/{id}/sync та відповідає на запити верифікації.
- Внутрішні компоненти системи (всередині межі MGS Lore System):
  - UI шар: Lore Web UI(read-only інтерфейс перегляду карток персонажів, хронології ігор та індикатора has_canon_conflict за REQ-UB-01, REQ-ST-02 і ADR-002).
  - API / Gateway шар: SyncController(REST-шлюз, прийом запитів, валідація payload, мапінг винятків у HTTP-статуси 200, 404, 409, 504).
  - Шар бізнес-логіки (Services): SyncService(оркестрація UC-2, звірка final_status, паралельне оновлення профілю клона та перевірка Game.chron_order), LockCacheManager(песимістичні блокування acquireLock/releaseLock та керування TTL-кешем на 24 години).
  - Шар доступу до даних(Data Access): CharacterRepository, SnakeRepository, GameRepository(окремі репозиторії для сутностей Character, Snake, Game з 1 лаби).
  - Шар збереження даних(Storage/DB): PostgreSQL Database (основне сховище сутностей Character, Snake, Game), Redis Store(сховище блокувань та 24-годинного кешу для LockCacheManager).

Provided та Required інтерфейси:
- ICharacterSyncAPI (Provided від SyncController для Konami Archive API та Lore Web UI): методи синхронізації та читання метаданих.
- IKonamiVerificationClient (Required від SyncService до Konami Archive API): запит верифікації метаданих перед фіксацією змін.
- ILockCacheService (Provided від LockCacheManager, Required для SyncService): acquireLock, releaseLock, invalidateCache.
- ILoreRepository(Provided від CharacterRepository, SnakeRepository та GameRepository, Required для SyncService): findById, updateStatus, syncProfile, validateChronOrderUnique.
- ISqlStorage / ICacheStorage (Required від Data Access та LockCacheManager до PostgreSQL і Redis).

Головні цілі:
- Провести попереднє опитування: ші аналізує спеку і перед генерацією діаграми ставить уточнювальні запитання щодо вибору синтаксису рендеру на GitHub, розташування UI відносно межі системи та гранулярності репозиторіїв Data Access.
- Побудувати цілісну компонентну діаграму із чіткою візуальною межею системи (System Boundary), поділом на архітектурні шари (UI, API, Services, Data Access, DB), позначенням provided/required-інтерфейсів та залежностей.
- Забезпечити пряме трасування кожного компонента й залежності до артефактів 1–4 лаб без вигаданих модулів.

Вимоги та критерії прийняття:
- Чітко відокремити внутрішні компоненти системи від зовнішніх інтеграцій (Konami Archive API) за допомогою контейнера межі системи.
- Показати всі п'ять архітектурних рівнів: UI, API/Backend, Services, Data Access та БД/сховища.
- Явно позначити provided та required інтерфейси на зв'язках між компонентами (або через стандартні позначення інтерфейсів/підписи портів).
- Узгодити назви компонентів, методів та сховищ із діаграмами з 3–4 лаб та ADR (Lock-First, Redis для блокувань і TTL-кешу, PostgreSQL для сутностей).
- Забезпечити коректний рендер діаграми на GitHub без обрізання тексту та перехресного накладання ліній.