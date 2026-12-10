DEFENSE — Завдання 5: Архітектура (Component)
Намір і критерії (1–2 речення):
Зробити компонентну діаграму архітектури системи MGS Lore DB у синтаксисі Mermaid (flowchart TB) на основі сутностей з 1 лаби (типу Character, Snake, Game), вимог з 2 лаби (UC-1, UC-2, REQ-EV-04, REQ-EV-05, REQ-OP-01, REQ-OP-02, REQ-UB-01, REQ-UB-03, REQ-ST-02, TTL 24h) та компонентів з 3-4 лаб (SyncController, SyncService, LockCacheManager). Критерії: чітка межа системи (System Boundary), порти на межі , поділ на 5 шарів (UI, API, Services, Data Access, Storage),інтерфейси-кружечки для зовнішніх контрактів, пунктирні залежності всередині, визначені provided/required-інтерфейси, зовнішні інтеграції та  таблиця трасування до минулих лаб.

Топ-3 розбіжності (spec ↔ артефакт) + коміт-виправлення:
•У початковій версії spec.md (коміт c1d8fbe) для Lore Web UI згадувалося ручне розв'язання конфліктів канону, хоча в діаграмі (коміт 6645797) інтерфейс зроблено у режимі read-only з індикацією has_canon_conflict для узгодженості з вимогами 2 лаби(REQ-UB-01, REQ-ST-02) та ADR-002. Оновив опис UI у spec.md у its_a_final_lab5/finalspec.md у коміті e1098a2.
•У початковій специфікації (c1d8fbe) шар Data Access описувався як один узагальнений LoreRepository, а в діаграмі(6645797) його розбили на три окремі репозиторії(CharacterRepository, SnakeRepository, GameRepository) під виклики методів зі sequence/activity діаграм 3-4 лаб. Уточнив це та прибрав дубль зовнішнього учасника у its_a_final_lab5/finalspec.md у коміті e1098a2.
•Після рев'ю PR #3 у its_a_final_lab5/finalspec.md(коміт d5f14c7) додав шлях читання для UC-1(CatalogController, CatalogService), таблицю Character_Game і виправив «зовнішній персонаж» на «зовнішній актор» для Reader/Browser. У коміті d12f3ab оновив its_a_final_lab5/diagram.md за Темою 11: додав порти на межі, інтерфейси-кружечки лише для зовнішніх контрактів (ICatalogReadAPI, ICharacterSyncAPI, IKonamiVerificationClient), внутрішні зв'язки оформив пунктиром -.->, закрив блок коду Mermaid і додав таблицю трасування.

https://share.gemini.google/NWLlsJHmSfWy

Ключове рішення — які альтернативи зважив і чому обрав цю (ADR):
1. Обрав стандартний Mermaid flowchart TB із вкладеними підграфами замість експериментального C4Component, бо цей синтаксис стабільно рендериться в GitHub із контрастним текстом(color:#0f172a) для темної теми і дозволяє чітко показати порти та вузли інтерфейсів.
2. Оформив у its_a_final_lab5/ADR-004.md(коміт b6d8179) вибір сховищ: гібрид PostgreSQL Database(для реляційних таблиць) + Redis Store(для блокувань Lock-First і кешу TTL 24h) замість монолітного PostgreSQL(pg_advisory_lock + таблиця кешу), щоб зменшити затримку блокувань і не навантажувати основну БД фоновим очищенням кешу.
3. Виніс за межу системи зовнішніх учасників зі стереотипом «external» (Reader/Browser і Konami Archive API) через порти PortWeb, PortSync, PortVerify, а внутрішні залежності між контролерами, сервісами (SyncService, CatalogService, LockCacheManager), репозиторіями та БД оформив пунктиром -.-> без зайвих інтерфейсів.

Перевірка — узгодженість із усім ланцюгом моделей (як перевірив):
Перевірив рендер оновленої діаграми та таблиці трасування на GitHub у PR #3(усі підписи читаються, межа системи й стрілки відображаються рівно).Звірив таблиці БД на діаграмі(Character, Snake, Game, Character_Game) зі схемою з розділу 1 lab2/mgs_lore_db_requirements.md та розширенням ER-моделі з lab1/model.md(де Snake–Game було описано як M:N без окремої проміжної таблиці та без has_canon_conflict). Звірив запит верифікації до Konami Archive API та таймаут 504 із діаграмою діяльності Завдання 4(PR #2), а базовий потік синхронізації та блокувань із діаграмами послідовності Завдання 3(PR #1) та ADR-001..004.

Здача: (а) посилання на GitHub PR; (б) цей заповнений DEFENSE https://github.com/D1rtyJesus/OP2/pull/3
Попередні PR для звірки: https://github.com/D1rtyJesus/OP2/pull/1 , https://github.com/D1rtyJesus/OP2/pull/2 
