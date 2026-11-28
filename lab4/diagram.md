- :warning: == Activity-діаграма прецеденту UC-2 ==

```mermaid
flowchart TD
    subgraph Konami_API["Konami Archive API (Зовнішня система)"]
        Start(["Початок процесу"])
        API_Send["Надіслати PUT /api/v1/characters/{id}/sync"]
        API_Verify["Обробити запит верифікації метаданих"]
        API_409["Отримати 409 Conflict"]
        API_404["Отримати 404 Not Found"]
        API_504["Отримати 504 Gateway Timeout"]
        API_200["Отримати 200 OK"]
        EndNode(["Кінець процесу"])
    end

    subgraph SyncController["SyncController (HTTP-шлюз)"]
        Ctrl_Recv["Прийняти запит та валідувати payload"]
        Ctrl_409["Мапінг у HTTP 409 Conflict"]
        Ctrl_404["Мапінг у HTTP 404 Not Found"]
        Ctrl_504["Мапінг у HTTP 504 Gateway Timeout"]
        Ctrl_200["Мапінг у HTTP 200 OK (final_status, canon_conflict)"]
    end

    subgraph SyncService["SyncService (Оркестратор процесу)"]
        Svc_Start["syncCharacter(id, payload)"]
        Dec_Lock{"Блокування отримано?"}
        Svc_Err409["ConflictException: запис заблоковано"]
        Dec_Exist{"Персонажа знайдено?"}
        Svc_Err404["NotFoundException: сутність відсутня"]
        Svc_ReqVerify["Надіслати запит верифікації до API"]
        Dec_Timeout{"Відповідь отримано вчасно?"}
        Svc_Err504["GatewayTimeoutException: таймаут джерела"]
        Dec_Status{"final_status збігається?"}
        Svc_Match["verifyStatusMatch(): has_canon_conflict = false"]
        ForkBar[["Fork: паралельна обробка сутностей"]]
        Dec_Snake{"У payload є snakeProfile?"}
        JoinBar[["Join: синхронізація потоків"]]
        Svc_Ok["SyncResult(200, final_status, canon_conflict)"]
    end

    subgraph LockCacheManager["LockCacheManager (Блокування та TTL-кеш)"]
        LCM_Acq["acquireLock(id)"]
        LCM_Rel404["releaseLock(id)"]
        LCM_Rel504["releaseLock(id)"]
        LCM_Inv["invalidateCache(id) (TTL 24h)"]
        LCM_Rel200["releaseLock(id)"]
    end

    subgraph Character_Entity["Character (Сутність БД)"]
        Char_Find["findById(id)"]
        Char_Upd["updateStatus(id, status, has_canon_conflict = true)"]
    end

    subgraph Snake_Entity["Snake (Сутність БД)"]
        Snake_Sync["syncProfile(id, payload.snakeProfile)"]
    end

    subgraph Game_Entity["Game (Сутність БД)"]
        Game_Loop["validateChronOrderUnique(game.id, game.chron_order)"]
        Dec_Loop{"Усі ігри перевірено?"}
    end

    %% Ініціація та захоплення блокування (Lock-First)
    Start --> API_Send
    API_Send --> Ctrl_Recv
    Ctrl_Recv --> Svc_Start
    Svc_Start --> LCM_Acq
    LCM_Acq --> Dec_Lock

    %% Гілка 409 Conflict
    Dec_Lock -->|"Ні (false)"| Svc_Err409
    Svc_Err409 --> Ctrl_409
    Ctrl_409 --> API_409
    API_409 --> EndNode

    %% Пошук персонажа
    Dec_Lock -->|"Так (true)"| Char_Find
    Char_Find --> Dec_Exist

    %% Гілка 404 Not Found із гарантованим зняттям блокування
    Dec_Exist -->|"Ні (null)"| LCM_Rel404
    LCM_Rel404 --> Svc_Err404
    Svc_Err404 --> Ctrl_404
    Ctrl_404 --> API_404
    API_404 --> EndNode

    %% Запит верифікації та обробка таймауту (504 Gateway Timeout)
    Dec_Exist -->|"Так (знайдено)"| Svc_ReqVerify
    Svc_ReqVerify --> API_Verify
    API_Verify --> Dec_Timeout

    Dec_Timeout -->|"Ні (Timeout)"| LCM_Rel504
    LCM_Rel504 --> Svc_Err504
    Svc_Err504 --> Ctrl_504
    Ctrl_504 --> API_504
    API_504 --> EndNode

    %% Звірка канону (REQ-EV-01 / REQ-EV-02) та зведення перед Fork
    Dec_Timeout -->|"Так (відповідь є)"| Dec_Status
    Dec_Status -->|"Так (напр. MIA)"| Svc_Match
    Dec_Status -->|"Ні (напр. Deceased)"| Char_Upd
    Svc_Match --> ForkBar
    Char_Upd --> ForkBar

    %% Паралельне виконання Snake та циклу Game (REQ-UB-03)
    ForkBar --> Dec_Snake
    Dec_Snake -->|"Так"| Snake_Sync
    Dec_Snake -->|"Ні"| JoinBar
    Snake_Sync --> JoinBar

    ForkBar --> Game_Loop
    Game_Loop --> Dec_Loop
    Dec_Loop -->|"Ще є елементи"| Game_Loop
    Dec_Loop -->|"Так (true)"| JoinBar

    %% Інвалідація кешу, зняття блокування та повернення 200 OK
    JoinBar --> LCM_Inv
    LCM_Inv --> LCM_Rel200
    LCM_Rel200 --> Svc_Ok
    Svc_Ok --> Ctrl_200
    Ctrl_200 --> API_200
    API_200 --> EndNode
```