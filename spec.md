# Специфікація: модель архітектури бібліотечної системи (Component Diagram)

Модель архітектури, що збирає попередні моделі в один ланцюг: **дані** (ER із Завдання 1: AUTHOR, PUBLISHER, CATEGORY, BOOK, BOOK_COPY, READER, LOAN) → **вимоги** (Завдання 2: UC-01…UC-09, FR-01…FR-14, NFR-01…NFR-14) → **взаємодія** (Завдання 3: sequence-діаграми SC-01…SC-09) → **процес** (Завдання 4: машина станів `stateDiagram-v2` оформлення видачі, 13 станів, розгалуження `found`, `verdict`, `dueKind`, паралельні гілки `fork1`/`join1`, таймаут `insertLoan` 5 с). Діаграма — Mermaid `flowchart`: інтерфейс показано колом, **provided** — суцільна лінія від кола до компонента-постачальника, **required** — пунктирна стрілка від споживача до кола. Код — `diagrams/component.mmd`, рендер — `diagrams/component.svg`.

## 1. Межа системи

**Всередині:** Web UI, Library REST API, сервіси, Data Access, база даних PostgreSQL 14+ (NFR-14).
**Поза межею (актори):** Бібліотекар/Адміністратор, Читач (із Завдання 2); вони взаємодіють лише з Web UI.
**Поза межею (зовнішні системи):** Backup Storage (NFR-05), Monitoring (NFR-09).
**Не реалізується й на діаграмі не показано:** див. розділ 6.2.

## 2. Компоненти

| ID | Компонент | Шар | Відповідальність | UC / FR / NFR |
|---|---|---|---|---|
| C-01 | Web UI | Presentation | екрани видачі, каталогу, «мої видачі»; кроки UC-04 | UC-01…UC-07; NFR-10, 11, 12, 13 |
| C-02 | Library REST API | API/Backend | приймає HTTPS-запити, перевіряє роль і сесію, викликає сервіси, віддає `/health` | NFR-02, 03, 06, 07 |
| C-03 | LoanService | Service | сценарій видачі: перевірки FR-04, 09, 10, 08, пріоритет FR-14, розрахунок терміну, створення LOAN | UC-04, UC-05, UC-06, UC-02; FR-01…FR-14; NFR-04 |
| C-04 | CatalogService | Service | пошук книг і примірників, ведення каталогу | UC-01, UC-07; FR-03 |
| C-05 | ReaderService | Service | реєстрація читача | UC-03 |
| C-06 | AuthService | Service | автентифікація працівників, перевірка ролей | UC-08; NFR-06, 07 |
| C-07 | AuditLogService | Service | журнал створення видач (хто, коли, `loan_id`) | NFR-08 |
| C-08 | LoanPolicy | Service/конфігурація | параметри 14 днів, 1–30 днів, ліміт 5 | P-1…P-3, FR-06…FR-10 |
| C-09 | ReaderRepository | Data Access | доступ до READER | READER |
| C-10 | CatalogRepository | Data Access | доступ до BOOK, BOOK_COPY (і довідників AUTHOR, PUBLISHER, CATEGORY) | BOOK, BOOK_COPY, AUTHOR, PUBLISHER, CATEGORY |
| C-11 | LoanRepository | Data Access | доступ до LOAN, перевірка й вставка відкритої видачі | LOAN; AC-11, NFR-04 |
| C-12 | StaffRepository\* | Data Access | облікові записи працівників | **немає сутності в ER** |
| C-13 | AuditRepository\* | Data Access | запис журналу | **немає сутності в ER** |
| C-14 | PostgreSQL 14+ | Database | зберігання, транзакції, частковий унікальний індекс | NFR-14, 04, 05 |
| X-01 | Backup Storage | зовнішня система | приймає щоденні резервні копії БД | NFR-05 |
| X-02 | Monitoring | зовнішня система | опитує стан API й рахує доступність | NFR-09 |

\* позначено червоним пунктиром на діаграмі.

## 3. Інтерфейси (provided / required)

| Інтерфейс | Постачальник (provided) | Споживачі (required) | Операції | Трасується до |
|---|---|---|---|---|
| ILoanApi | C-02 API | C-01 UI | `POST /loans`, `GET /readers/{id}/loans`, `GET /loans/overdue`, `POST /loans/{id}/return` | UC-04, 02, 06, 05 |
| ICatalogApi | C-02 API | C-01 UI | `GET /books?title=`, `GET /copies/{inventory_number}`, керування каталогом | UC-01, 07 |
| IReaderApi | C-02 API | C-01 UI | `GET /readers?email=`, `POST /readers` | FR-01, UC-03 |
| IAuthApi | C-02 API | C-01 UI | `POST /auth/login`, `POST /auth/logout` | NFR-06 |
| IHealth | C-02 API | X-02 Monitoring | `GET /health` | NFR-09 |
| ILoanService | C-03 | C-02 | `findReader`, `findBookCopies`, `findCopy`, `submitLoan` → `LoanResult` (`Issued` \| `Refused(reason)` \| `Unknown` при таймауті 5 с), `listLoansByReader`, `listOverdueLoans`, `closeLoan` | SC-01…SC-09 (LS у Завданні 3); стани Issued, Refused, Unknown (Завдання 4) |
| ICatalogService | C-04 | C-02 | `searchBooks`, `saveBook`, `saveCopy` | UC-01, UC-07 |
| IReaderService | C-05 | C-02 | `registerReader` | UC-03 |
| IAuthService | C-06 | C-02 | `authenticate`, `authorize(role)` | NFR-06, 07 |
| IAuditLog | C-07 | C-03, C-06 | `record(who, action, loan_id)` | NFR-08 |
| IPolicyProvider | C-08 | C-03 | `getPolicy()` | `LP.getPolicy` у SC-01…SC-09 |
| IReaderRepository | C-09 | C-03, C-05 | `findByEmail`, `findById`, `insert` | `RR.findByEmail` (SC-01…SC-09) |
| ICatalogRepository | C-10 | C-03, C-04 | `findCopiesByTitle`, `findByInventoryNumber`, `save` | `CR.findCopiesByTitle`, `CR.findByInventoryNumber` |
| ILoanRepository | C-11 | C-03 | `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans` (виклики можуть виконуватися паралельно), `insertLoan` (кидає `DuplicateOpenLoanError`, таймаут 5 с), `closeLoan`, `findOverdue` | `LR.*` (SC-01…SC-09); `fork1` і `Inserting` (Завдання 4) |
| IStaffRepository\* | C-12 | C-06 | `findByLogin` | немає сутності |
| IAuditRepository\* | C-13 | C-07 | `append` | немає сутності |
| ISql | C-14 | C-09…C-13 | SQL, транзакції | NFR-14 |
| IBackupTarget | X-01 | C-14 | щоденне копіювання (`pg_dump`) | NFR-05 |

## 4. Залежності

| Від | Через інтерфейс | До | Підстава |
|---|---|---|---|
| C-01 Web UI | ILoanApi, ICatalogApi, IReaderApi, IAuthApi | C-02 API | `UI → LS` у SC-01…SC-09 |
| C-02 API | ILoanService, ICatalogService, IReaderService, IAuthService | сервіси | перевірка ролі перед викликом (NFR-07) |
| C-03 LoanService | IReaderRepository, ICatalogRepository, ILoanRepository, IPolicyProvider, IAuditLog | репозиторії, політика, журнал | `LS → RR/CR/LR/LP` (SC-01…SC-09); `LR.insertLoan` → `DuplicateOpenLoanError` (SC-08) |
| C-04, C-05 | ICatalogRepository, IReaderRepository | репозиторії | UC-01, UC-03, UC-07 |
| C-06 AuthService | IStaffRepository, IAuditLog | репозиторій | NFR-06 |
| C-07 AuditLogService | IAuditRepository | репозиторій | NFR-08 |
| C-09…C-13 | ISql | C-14 БД | NFR-14 |
| C-14 БД | IBackupTarget | X-01 | NFR-05 |
| X-02 Monitoring | IHealth | C-02 API | NFR-09 |

Залежності спрямовані вниз (UI → API → Services → Data Access → DB); циклів немає.

**Наслідок процесу (Завдання 4):** на `fork1` LoanService одночасно звертається до ILoanRepository (3 запити) і IPolicyProvider (1 запит), тож реалізація ILoanRepository має допускати паралельні виклики на одну видачу. Проєктне припущення: пул з'єднань з БД не менший за 40 (10 сесій за NFR-03 × 4 паралельні запити).

## 5. Діаграма

```mermaid
flowchart TB
    ACTL(["Бібліотекар / Адміністратор"]):::actor
    ACTR(["Читач"]):::actor

    subgraph SYS["МЕЖА СИСТЕМИ: Library Information System"]
        WEB["Web UI<br/>LoanUI, каталог, мої видачі"]:::comp

        ILA(("ILoanApi")):::iface
        ICA(("ICatalogApi")):::iface
        IRA(("IReaderApi")):::iface
        IAA(("IAuthApi")):::iface

        API["Library REST API<br/>контролери, перевірка ролей"]:::comp

        ILS(("ILoanService")):::iface
        ICS(("ICatalogService")):::iface
        IRS(("IReaderService")):::iface
        IAS(("IAuthService")):::iface
        IAL(("IAuditLog")):::iface
        IPO(("IPolicyProvider")):::iface

        LSV["LoanService"]:::comp
        CSV["CatalogService"]:::comp
        RSV["ReaderService"]:::comp
        ASV["AuthService"]:::comp
        AUD["AuditLogService"]:::comp
        POL["LoanPolicy<br/>конфігурація"]:::comp

        IRR(("IReaderRepository")):::iface
        ICR(("ICatalogRepository")):::iface
        ILR(("ILoanRepository")):::iface
        ISR(("IStaffRepository")):::iface
        IAR(("IAuditRepository")):::iface

        RREP["ReaderRepository"]:::comp
        CREP["CatalogRepository"]:::comp
        LREP["LoanRepository"]:::comp
        SREP["StaffRepository<br/>немає сутності в ER"]:::gap
        AREP["AuditRepository<br/>немає сутності в ER"]:::gap

        IHL(("IHealth")):::iface
        ISQL(("ISql")):::iface
        DB[("PostgreSQL 14+<br/>READER, BOOK, BOOK_COPY, LOAN,<br/>AUTHOR, PUBLISHER, CATEGORY")]:::db
    end

    EXTM["Monitoring<br/>зовнішня система"]:::ext
    IBK(("IBackupTarget")):::iface
    EXTB["Backup Storage<br/>зовнішня система"]:::ext

    ACTL --> WEB
    ACTR --> WEB

    WEB -.-> ILA & ICA & IRA & IAA
    ILA --- API
    ICA --- API
    IRA --- API
    IAA --- API
    IHL --- API
    EXTM -.-> IHL

    API -.-> ILS & ICS & IRS & IAS
    ILS --- LSV
    ICS --- CSV
    IRS --- RSV
    IAS --- ASV
    IAL --- AUD
    IPO --- POL

    LSV -.-> IPO & IAL & IRR & ICR & ILR
    CSV -.-> ICR
    RSV -.-> IRR
    ASV -.-> ISR & IAL
    AUD -.-> IAR

    IRR --- RREP
    ICR --- CREP
    ILR --- LREP
    ISR --- SREP
    IAR --- AREP

    RREP -.-> ISQL
    CREP -.-> ISQL
    LREP -.-> ISQL
    SREP -.-> ISQL
    AREP -.-> ISQL
    ISQL --- DB

    DB -.-> IBK
    IBK --- EXTB

    classDef comp fill:#e8f0fe,stroke:#3b5ea6,color:#111
    classDef iface fill:#ffffff,stroke:#333,color:#111
    classDef gap fill:#fff1f1,stroke:#c0392b,stroke-dasharray:5 3,color:#111
    classDef ext fill:#eeeeee,stroke:#777,color:#111
    classDef db fill:#fff7e0,stroke:#b8860b,color:#111
    classDef actor fill:#ffffff,stroke:#555,color:#111
```

Рендер: `diagrams/component.svg`.

## 6. Зовнішні інтеграції

### 6.1 Входять у модель

| Система | Інтерфейс | Чому | Хто ініціює |
|---|---|---|---|
| Backup Storage | IBackupTarget | NFR-05 (щоденна копія, RPO ≤ 24 год) | БД/планувальник системи |
| Monitoring | IHealth | NFR-09 (доступність ≥ 99,5%) | Monitoring |

### 6.2 Свідомо не входять (узгоджено з розділом «Поза обсягом» Завдання 2)

| Інтеграція | Чому не входить |
|---|---|
| Email/SMS-сервіс | нагадування читачам винесено за межі Завдання 2; сервіс не ініціює взаємодію |
| Платіжна система | штрафів і оплат у моделі даних немає |
| OAuth / Identity Provider | NFR-06 задає власний вхід за логіном і паролем; зовнішньої ідентифікації в вимогах немає |
| Зовнішні бази ISBN | каталог ведеться вручну (UC-07) |
| Сканери штрихкодів / RFID | технічна деталь, UC-04 виконується й вручну |

## 7. Трасування: компонент → попередні моделі

| Компонент | Дані (Завд. 1) | Вимоги (Завд. 2) | Взаємодія (Завд. 3) | Процес (Завд. 4) |
|---|---|---|---|---|
| C-01 Web UI | — | UC-01…07; NFR-10…13 | `UI` (LoanUI) | `[*] → FindReader` (UI надсилає `findReader`), `PickCopy → Submitted` (UI надсилає `submitLoan`), показ `ReaderCard`, `LoanConfirmation`, `LoanRefused` |
| C-02 REST API | — | NFR-02, 03, 06, 07 | зв'язок `UI → LS` | **у процесі немає**: процес починається в LoanService; API лише переносить ті самі повідомлення |
| C-03 LoanService | LOAN, READER, BOOK_COPY | FR-01…FR-14, NFR-04 | `LS` | FindReader, `found`, Submitted, `fork1`/`join1`, `verdict`, `dueKind`, CalcDue, Inserting |
| C-04 CatalogService | BOOK, BOOK_COPY | UC-01, UC-07, FR-03 | `LS → CR` (дублює)* | **немає**: пошук книги в процесі не змодельовано, є лише PickCopy |
| C-05 ReaderService | READER | UC-03, FR-02 | перехід у SC-05 (`opt`) | `ReaderNotFound → [*]` (реєстрація — навігація поза процесом) |
| C-06 AuthService | **немає** | NFR-06, 07, UC-08 | Background «бібліотекар автентифікований» (на діаграмах немає) | **немає** (спеціально названо в розділі 7.4 процесу) |
| C-07 AuditLogService | **немає** | NFR-08 | — | **немає** |
| C-08 LoanPolicy | **немає** | FR-06…FR-10, P-1…P-3 | `LP.getPolicy` | GetPolicy (гілка `fork1`); параметри для `verdict` 3–4 і CalcDue |
| C-09 ReaderRepository | READER | FR-01, FR-02 | `RR.findByEmail` | `FindReader → found` |
| C-10 CatalogRepository | BOOK, BOOK_COPY (+ довідники) | FR-03 | `CR.findCopiesByTitle`, `CR.findByInventoryNumber` | **немає** (як C-04) |
| C-11 LoanRepository | LOAN | FR-04, 05, 09, 10, 13; AC-11 | `LR.hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `insertLoan` | ChkCopy, ChkOverdue, ChkLimit (паралельно), Inserting |
| C-12 StaffRepository\* | **немає** | NFR-06 | — | — |
| C-13 AuditRepository\* | **немає** | NFR-08 | — | — |
| C-14 PostgreSQL | усі 7 сутностей | NFR-04, 05, 14 | «унікальний індекс» у SC-08 | Inserting: `DuplicateOpenLoanError → Refused`, таймаут 5 с → Unknown |
| X-01 Backup Storage | всі дані | NFR-05 | — | поза процесом |
| X-02 Monitoring | — | NFR-09 | — | поза процесом |

\* див. розбіжність №3 у розділі 8.2.

Стани процесу (Завдання 4, 13): FindReader, ReaderNotFound, PickCopy, Submitted, ChkCopy, ChkOverdue, ChkLimit, GetPolicy, CalcDue, Inserting, Issued, Refused, Unknown; вузли `found`, `fork1`, `join1`, `verdict`, `dueKind`.

## 8. Аудит

### 8.1 Перевірки

| Перевірка | Результат |
|---|---|
| Кожен компонент трасується до даних, вимог, взаємодії й процесу | Повністю (всі чотири моделі) трасуються C-03, C-05, C-09, C-11, C-14. Без даних: C-01, C-02 (за природою), C-08 (розбіжність). Без процесу: C-02, C-04, C-10. Лише до вимог: C-06, C-07, C-12, C-13. Лише до NFR: X-01, X-02 |
| Кожна залежність має підставу | так (розділ 4); для C-06, C-07 підставою є лише NFR |
| Межа системи | чітка: у діаграмі підграф «МЕЖА СИСТЕМИ», зовні актори й дві зовнішні системи; IHealth розміщено всередині меж, IBackupTarget — зовні |
| Provided/required визначені | для всіх 18 інтерфейсів є постачальник і споживач (розділ 3); незадіяних інтерфейсів немає |
| Узгодженість із ER | сутності READER, BOOK, BOOK_COPY, LOAN, AUTHOR, PUBLISHER, CATEGORY покриті репозиторіями; PUBLISHER, AUTHOR, CATEGORY — лише через UC-07 |
| Узгодженість із sequence | усі учасники Завдання 3 (LoanUI, LoanService, три репозиторії, LoanPolicy) мають відповідні компоненти; методи `LR.*`, `RR.findByEmail`, `CR.*` є в інтерфейсах |
| Узгодженість із процесом (Завдання 4) | усі повідомлення процесу (`findReader`, `findByEmail`, `submitLoan`, `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `getPolicy`, `insertLoan`) мають відповідні операції інтерфейсів; результат «Результат невідомий» додано в `LoanResult` (розбіжність №2) |
| Інтеграції | лише ті, що випливають із вимог (Backup, Monitoring); решта виключена з обґрунтуванням |

### 8.2 ТОП-3 розбіжності та усунення

1. **Компоненти безпеки й аудиту не мають даних у ER і не входять ні в sequence, ні в процес.** AuthService, AuditLogService, StaffRepository, AuditRepository потрібні за NFR-06/07/08, але в моделі даних немає STAFF (логін, роль, хеш пароля) і журналу; LOAN не має `staff_id`; читачі (UC-02) також без облікових даних; Завдання 3 і 4 цих компонентів не показують. *Усунення:* додати до ER сутності STAFF і AUDIT_LOG, `staff_id` у LOAN, облікові дані READER (або винести UC-02 за межі); до цього компоненти позначено як «немає сутності в ER».
2. **Процес Завдання 4 вносить поведінку, якої не було в компонентній моделі.** (а) На `fork1` чотири запити виконуються паралельно, а в Завданні 3 вони послідовні; (б) таймаут `insertLoan` 5 с веде до стану «Результат невідомий», для якого немає ні компонента, ні інтерфейсу, що його повертає; (в) процес не включає API, пошук книги (CatalogService, CatalogRepository), AuthService і AuditLogService. *Усунення:* `ILoanService.submitLoan` повертає `LoanResult` (`Issued` \| `Refused` \| `Unknown`), API відображає `Unknown` окремим статусом (наприклад, HTTP 504) і показує бібліотекарю «Результат невідомий, перевірте видачі читача»; ILoanRepository допускає паралельні виклики (пул з'єднань ≥ 40 як проєктне припущення); розбіжність (в) задокументовано, діаграму процесу не змінено, бо Завдання 4 здано.
3. **Інтеграції із завдання не відповідають вимогам.** Приклади Payment, SMS/Email, OAuth суперечать «Поза обсягом» Завдання 2 і NFR-06; єдині інтеграції, що випливають із вимог, — Backup Storage й Monitoring, але вони не мають ні сценарію, ні sequence-діаграми, ні кроку процесу. *Усунення:* показано лише Backup і Monitoring, решту винесено в розділ 6.2; за потреби додати окремі UC/сценарії для резервного копіювання й моніторингу.

Інші спостереження: LoanService у Завданні 3 сам викликає `RR.findByEmail` і `CR.findCopiesByTitle`, а CatalogService/ReaderService із тих самих репозиторіїв обслуговують UC-01/UC-03, тож логіка пошуку дублюється, хоча UC-04 включає UC-01 (include); LoanPolicy не має сховища ні в ER, ні серед зовнішніх систем, її віднесено до конфігурації застосунку.

### 8.3 Обмеження аудиту

- Перевірка — ручна, автоматичного засобу перевірки компонентної моделі немає.
- Інтерфейс-кола Mermaid не є формальними lollipop/socket із UML; провайдер і споживач розрізнено стилем ліній.
- Процес береться з Завдання 4 (машина станів); BPMN чи activity-діаграми окремо немає.
- UC-05, UC-06, UC-07, UC-08 присутні в інтерфейсах (`closeLoan`, `findOverdue`, `saveBook`, `authenticate`), але не деталізовані сценаріями.
