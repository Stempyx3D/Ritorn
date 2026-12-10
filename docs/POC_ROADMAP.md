# Ritorn — PoC Roadmap

**Статус:** план технічної валідації, 10.12.2026. Усі PoC заплановані, не виконані. Порядок і методика нижче не затверджують стек, фізичну схему, числові пороги або остаточний MVP.

## 1. Мета та джерела

Перевірити найбільш ризиковані технічні припущення до основної розробки. Власник продукту затверджує рішення за результатами доказів, а не за назвою бібліотеки або успішним запуском демонстрації.

Канонічні вимоги: [DECISIONS.md](DECISIONS.md) (Q01–Q43), [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md), [PRD](Music_Player_PRD_v1.0.md), [Architecture](ARCHITECTURE_v1.0.md), [Data Model](DATA_MODEL_v1.0.md), [Sync Spec](SYNC_SPEC_v1.0.md), [AGENTS.md](../AGENTS.md).

Інваріанти: Windows/Android/iOS — цілі MVP, macOS пізніше; офлайн-відтворення без акаунта; фізичні аудіофайли не змінювати; спільний дозволений медіаіндекс пристрою та приватні дані профілів; Metadata Sync незалежний від Audio Transfer; LAN/Remote P2P лише за явним запитом між власними авторизованими пристроями. Relay аудіотрафіку, постійне хмарне зберігання аудіо, автоматичне передавання й перекодування поза поточним MVP. Не послаблювати SYNC-01/02, TRACK-03/04 або ізоляцію заради проходження PoC.

## 2. Послідовність і залежності

| ID | PoC | Залежність для повного висновку | Статус |
| --- | --- | --- | --- |
| POC-01 | Windows AudioEngine | Немає; старт першим | Planned |
| POC-02 | Cross-platform feasibility | Досвід POC-01 для Windows bridge; мобільні build spikes незалежні | Planned |
| POC-03 | Listening Statistics & queue behavior | Події POC-01/02; durable recovery спільно з POC-04 | Planned |
| POC-04 | Storage & Isolation | Build/runtime з POC-02; ранній SQLite spike незалежний | Planned |
| POC-05 | Track Matching | Медіаформати та локальна ідентичність POC-01/02/04 | Planned |
| POC-06 | Audio Transfer | Для повного end-to-end: POC-02/04/05; мережевий spike почати раніше | Planned |
| POC-07 | Metadata Sync | POC-04/05 для локального контракту; серверні атомарність/RLS spikes незалежні | Planned |
| POC-08 | Artwork | POC-04/05 для кешу та identity; POC-07 для приватного cloud lifecycle | Planned |

Це порядок отримання доказів, не жорсткий водоспад. POC-06 не залежить від завершення POC-07: signaling/auth можна перевірити окремим тестовим harness. POC-07 не повинен чекати передачі аудіо. Ранній network spike і перевірка доступу до macOS/Xcode для iOS зменшують ризик пізніх блокерів. Наявність середовища iOS не припускається: за відсутності позначити Blocked/Not run, не заміняти реальною перевіркою на Windows.

## 3. Спільна методика та правила доказів

- Перед кожним PoC: коротка специфікація з вимогами, альтернативами, точними командами, сценаріями, критеріїв pass/fail і межами експерименту. Відділити обов'язкові продуктові інваріанти від вимірюваних, ще не погоджених порогів.
- Використовувати окрему гілку та мінімальний прототип; шлях і структуру обрати в завданні PoC. Не створювати production schema, не розгортати публічну інфраструктуру й не перетворювати прототип на production без рев'ю.
- Фіксувати commit SHA, дату, версії ОС/SDK/JDK/компілятора/бібліотек, CPU/RAM/архітектуру, конфігурацію debug/release, параметри запуску, версії залежностей і ліцензії, тестові дані та seed. Для A/B — однакові fixture, сценарії й умови; окремо cold/warm запуск.
- Використовувати синтетичні чи дозволені до поширення аудіофайли відповідно до [fixture policy](../tests/fixtures/audio/README.md). Записати джерело, ліцензію, формат, тривалість, checksum; не додавати особисті бібліотеки, ключі чи токени. Не використовувати реальні акаунти/production дані. Backend тести — локальний або явно дозволений ізольований тестовий проєкт.
- Для вимірювань зберігати сирі результати, одиниці, метод, кількість повторів, median/p95 за достатньої вибірки, розкид та обмеження; не вигадувати SLA. Обсяг вибірки, бюджети ресурсів і числові критерії запропонувати в специфікації та затвердити окремо.
- Кожен сценарій: Pass / Fail / Blocked / Not run; із посиланням на evidence, очікуваним і фактичним результатом. Не трактувати відсутність crash у короткому запуску як доведену стабільність. Ручні тести документувати окремо від автоматичних.
- Необов'язкові функції (gapless, WAV PCM, умовний EQ, trailing silence) оцінювати окремо від критичних вимог; не вважати їх відсутність автоматичним провалом основного PoC.

## 4. POC-01 — Windows AudioEngine

**Мета:** порівняти libmpv та LibVLC в однаковому Kotlin/JVM harness; перевірити native bridge, декодування, події та доставку залежностей. Вимоги: Q14–Q15, Q20–Q21, AUDIO-01–07, STAT-01; Architecture §5.

**Кандидати:** libmpv (JNI/JNA/FFM — варіанти bridge) і LibVLC (сумісна JVM-обгортка або мінімальний bridge). Не обирати переможця до вимірювань.

**Тестова матриця:**
- MP3 CBR/VBR, FLAC, AAC/M4A з різними підтримуваними параметрами; WAV PCM і gapless як окремі дослідження. Unicode/довгі шляхи, недоступний/пошкоджений/підмінений файл, від'єднання носія. Не підміняти аудіо за назвою.
- Load/play/pause/resume/stop, seek вперед/назад/до меж, зміна треку, повтор, природний completion, зміна аудіопристрою, медіаклавіші; помилки, release/dispose і багаторазовий init. Черга та sleep timer можуть бути мінімальними harness-командами, не production UI.
- Логи реального стану й позиції: відрізнити seek, pause, buffering, interruption, natural end та load failure. Перевірити доступність сигналів для POC-03, а не затверджувати інтерфейс подій.
- Виміряти startup, time-to-audio, seek latency/error, CPU, RAM, стабільність і ресурси після циклів init/dispose; фіксувати метод оцінки фактичного звучання. Перевірити basic EQ on/off і збереження параметрів як умовний P1, окремо від основного playback.
- Пакування на чистому Windows середовищі: DLL/ABI/архітектура, відсутні залежності, portable/runtime distribution, ліцензії конкретних збірок, декодерів, обгорток і транзитивних компонентів; зафіксувати вимоги до розповсюдження, а не обирати ліцензію Ritorn.

**Gate:** наявні порівнювані результати обох кандидатів або відтворювані докази блокера одного; базові формати та керування працюють для кандидата, запропонованого до вибору; немає необробленої критичної помилки без плану усунення; доступна тестована упаковка, оцінка ліцензій і подій. Якщо жоден не відповідає вимогам — дослідити альтернативу, не фіксувати стек.

**Результат:** matrix + raw logs, команди для повторного запуску, мінімальний harness, рекомендація Windows engine/bridge та список обмежень. Власник погоджує вибір після рев'ю.

## 5. POC-02 — Cross-platform feasibility

**Мета:** довести придатність KMP/Compose та платформних audio/file adapters для трьох цілей. Q14–Q15, Q20–Q21, AUDIO-01–06, LIB-01.

- Створити мінімальну структуру за актуальним офіційним tooling; зафіксувати версії та сумісність. Windows desktop, Android, iOS — build і запуск; iOS потребує реального macOS/Xcode та перевірки на фізичному пристрої для background/interruptions.
- Порівняти Media3 та AVFoundation з вимогами: MP3/FLAC/AAC-M4A, seek, metadata, background/lock screen, audio focus, interruptions, route change, system controls, restore без самовільного відтворення; EQ як окремий conditional P1.
- Перевірити OS file picker/permissions, Android SAF/URI, iOS доступ до локальних файлів і повторний запуск після втрати дозволу; Windows файли; не вимагати однакового файлового API.
- Виміряти cold/warm startup, RAM/CPU, size build та responsiveness; бібліотеки й ліцензії; межу common/platform code. Не затверджувати мінімальні OS versions без матриці.

**Gate:** відтворювані збірки й запуск на кожній цільовій платформі, перевірені обов'язкові audio/file сценарії; відсутня непереборна platform-specific проблема або є окреме рішення власника про зміну напряму. Неперевірений iOS — не Pass.

**Результат:** platform matrix, build steps, відомі обмеження й рекомендація stack/adapter boundaries та мінімальних ОС.

## 6. POC-03 — Listening Statistics & queue behavior

**Мета:** перевірити локальну статистику з ранніх audio events і коректну чергу. Q01–Q02, Q09–Q12, Q29–Q30, Q36/Q39, PRD STAT-AC-01–09.

- Детерміновані traces зі штучним годинником та реальні playback traces: pause/buffering/seek не додають часу, replay додає фактичний час; distinct coverage окремо; natural completion окремо від Play і Skip Count.
- Pending skip при свідомому переході на інший незавершений запис; не при технічній недоступності, seek чи Previous на початок. Фактичне повернення в тій самій загальній сесії скасовує всі pending skips запису. Stop або 30 хв неактивності завершують сесію; пауза сама — ні. Play та Skip можуть співіснувати.
- Порівняти кандидатні near-complete/Play параметри (90%/10 с — не остаточні), короткі треки, looping, seek до кінця, повторне прослуховування; не прирівнювати пороги до погоджених.
- Durable adaptive checkpoints: periodic + значущі події; fault injection перед/після commit, повтор recovery, clock jump, slow disk, backpressure. Виміряти вікно втрати/CPU/I/O, не вигадувати час, completion або дублікати; не блокувати аудіо/UI. Raw event log тільки за доведеної потреби.
- Queue: рівномірний Shuffle за playlist_item_id з дублікатами, нова перестановка Repeat All, Previous history, видалення майбутніх входжень, додавання з наступного циклу, reorder не reshuffle, explicit queue overrides; Q39 щойно доступне входження — наступний цикл/нова черга, ручний запуск одразу. Restore не запускає playback самовільно. Врахувати logout/атрибуцію як відкритий дизайн.
- History default on; disable не очищає історію; явне очищення окреме; історія переживає втрату файла, не потрапляє у metadata sync. Trailing silence — optional окремий експеримент, не блокер.

**Gate:** інваріанти виконуються в traces та failure tests; відтворювані вимірювання для числових параметрів; немає вигаданих/подвійних подій і втрати вже підтверджених транзакцій. Затвердити допуски та параметри після PoC; не заявляти про zero crash-loss для незаписаних даних.

**Результат:** traces, очікувані метрики, порівняння checkpoint policies, recommendation event contract і список owner decisions.

## 7. POC-04 — Storage & Isolation

**Мета:** перевірити Room KMP/SQLite, модель device-level media + приватних scope; Q03–Q08, Q20/Q23, Q33–Q35, Q37–Q40; Data Model §§4, 11.

- Порівняти одну SQLite зі scoped private data та альтернативу окремих БД, що не дублює індекс. Стабільні recording/file/item identities, FK/transaction boundaries, migration tests, FTS або альтернативний index, повторне сканування, unavailable files, права ОС.
- Guest → A → B → guest: бібліотека доступна без повторного імпорту; плейлисти, local-only, Favorites, history, overrides, mappings/outbox приватні. Stale callbacks, кеші, workers, UI/PlayerController не відкривають попередній scope. Logout офлайн з pending changes; поточний доступний файл продовжує грати; attribution/queue details не вигадувати.
- Detached local copy: cloud-only entry, повтори, порядок, власні IDs, snapshot display metadata Q40, спільний фізичний файл; cloud edit/delete/disable/snapshot не змінюють копію. Metadata override не переписує теги й не протікає між акаунтами.
- Локальні транзакції staged guest import, окремі flags Favorites/history, змішані Synced/Local-only, видимість і cleanup лише після успіху всього вибору; інтеграція з POC-07.
- Синтетичний каталог 10 000+ треків, пошук, scroll/UI, startup/RAM, batch insert/update, WAL, міграція й crash recovery на цільових платформах. Зафіксувати query plan і результати, не вважати масштаб гарантованим.

**Gate:** жодного витоку між scope, руйнування незалежної копії чи втрати підтверджених даних; migration/recovery та benchmark відтворювані. Погодити модель та пороги перед production migration.

**Результат:** порівняння schema candidates, тестова БД/генератор, security/fault tests, рішення щодо Room/SQLite та меж приватних даних.

## 8. POC-05 — Track Matching

**Мета:** надійно пов'язувати записи та файли, не підміняючи музику; Q13, TRACK-01–05, Q35–Q37/Q40.

- Позначений набір істинних/хибних пар: однакові байти з іншою назвою, однакова назва різних записів, MP3/FLAC/AAC одного запису, інші master/live/remix, відсутні/помилкові теги, різна тривалість, Unicode.
- Порівняти раніше підтверджені mappings, точний hash за потреби, tags/duration/MusicBrainz ID як кандидатні сигнали; fingerprinting тільки якщо доказово потрібний, не обов'язкова залежність MVP. Виміряти precision/recall, false matches, ручні confirmations, CPU/I/O; перевірити privacy хешів і локальних шляхів.
- Достовірний збіг — автоматично, неоднозначний — на підтвердження; відхилення/розрив неправильного link; файли не перезаписувати. Локальний відповідник перед Audio Transfer перевірити на відсутність дублювання; offline availability відрізняється від synced icon.

**Gate:** жодної підтвердженої неправильної автоматичної прив'язки в узгодженому наборі; неоднозначність не запускає підмінений файл; відтворювані метрики й запропонована політика. Нуль помилок у наборі не є гарантією для всіх бібліотек.

**Результат:** labeled dataset, confusion matrix, performance report та кандидат matching contract.

## 9. POC-06 — Audio Transfer (LAN / Remote P2P)

**Мета:** перевірити direct transfer без relay аудіотрафіку та cloud audio storage. Q36/Q38/Q41–Q43; Architecture §11.1.

- Ранній transport spike: LAN discovery (mDNS — кандидат), signaling, WebRTC Data Channels/ICE/STUN як кандидати. Матриця LAN, різні домашні мережі, мобільні мережі, NAT/CGNAT/firewall, відсутність прямого шляху, зміна мережі, джерело офлайн. Не маскувати невдачі підключення через TURN/relay. Signaling/STUN не переносить аудіобайти.
- Авторизація обох власних пристроїв, encryption, revoke/stale session, чужий акаунт і запит довільного шляху відхиляються. Не видавати credentials, файлові шляхи чи аудіо в logs/signaling.
- Sync One / Sync All — лише явний запит, поточний playlist scope, закриття діалогу не запускає transfer; metadata pull також не запускає. Перевірити локальний відповідник до копіювання; Q41 автоматичне джерело з ручною зміною, LAN за рівних умов; Q42 user quality preference, default highest suitable, без transcoding; Q43 waiting/cancel при недоступності джерела. Ranking, критерії якості, persistence/retry, expiry/re-auth/logout залишаються технічними питаннями.
- Великі FLAC та різні формати: throughput, progress, cancel, interruption/restart, частковий файл, checksum, брак місця, пошкоджений/непідтримуваний файл; завершити безпечно, перевірити identity, зберегти оригінал, не позначати неповний файл доступним. Отриманий файл грає офлайн, Q39 не перебудовує чергу.
- Фізичні Windows/Android/iOS пристрої, обидва напрями для цільових пар, foreground/background/locked screen; mobile-data policy, CPU/RAM/батарея, витрати сигналізації, license. Не обіцяти wake-up/фонову доступність недоступного джерела.

**Gate:** доказ прямого LAN і Remote P2P там, де шлях доступний; відтворювана матриця успіхів/відмов, жодного неавторизованого або неявного transfer, оригінали незмінні, перевірені копії доступні офлайн. Власник оцінює прийнятність reachability на основі доказів; якщо недостатня — окремий scope decision, relay не додавати самостійно.

**Результат:** transport harness, мережеві traces без приватних даних, security/failure matrix, рекомендація протоколу/UX/мобільної політики та оцінка витрат.

## 10. POC-07 — Metadata Sync

**Мета:** підтвердити Supabase Auth/PostgreSQL + custom sync, атомарність та offline recovery; Q03–Q08, Q17/Q22/Q24–Q28, Q34–Q38/Q40, SYNC-01/02, Sync Spec §16.

- Ізольовані local/test PostgreSQL/Supabase; Auth lifecycle, token/revoke, RLS/GRANT для anon/authenticated, composite ownership constraints, заборона прямої неконтрольованої mutation. Реальні integration tests, не лише mocks.
- Кандидати confirmed replica + pending projection, ACK → pull, stable operation IDs, один inflight push per scope/installation; concurrent devices, duplicate/reorder/lost ACK, crash між commit/cursor, atomic event groups, conflict/rebase, old client, offline edits. Не затверджувати технічні назви до узгодження Data Model/Sync Spec.
- SYNC-01: catalog membership переживає видалення з останнього synced playlist. SYNC-02: показ залежностей, явна згода/скасування, повторна перевірка при зміні залежностей, атомарний remove/disable. Restore Q08 — явна реактивація або окремий partial restore.
- Fractional ordering vs alternatives, anchors/revisions/rebalance, дублікати item ID; immutable staged snapshot + cursor/rebase; збереження pending intents, незалежних копій/metadata Q40, історії та локальних файлів.
- Guest import: mixed local/synced, новий/наявний акаунт, collision, retries, staged visibility на UI й усіх sync readers, cleanup тільки після успіху; Favorites/history local. Q35 metadata conflict/version/reset; Q38 offline logout/re-entry того самого scope. Trash local 30 днів від видалення, synced 30 днів після ACK, окремо journal/tombstone/processed operation/backup retention.
- 10 000 треків, 1000+ entries, 2–5 devices, weak network, metrics push/pull latency, lock waits, retries, bytes/user, snapshot cost. Backup/restore rehearsal й portable export/import підготувати до release gate, без аудіо за замовчуванням. Не вводити короткий retention без аналізу.

**Gate:** integration/fault-injection tests підтверджують ізоляцію, idempotency, атомарність SYNC-02 і staged import, cursor/snapshot recovery без втрати підтверджених чи pending даних; offline playback незалежний. Розбіжності технічних схем вирішено в reviewed candidate contract до production migration.

**Результат:** тестова схема/протокол (не production), reproducible tests і навантажувальні результати, рекомендації RPC/revisions/outbox/snapshot/retention, budget estimate.

## 11. POC-08 — Artwork

**Мета:** перевірити локальні оригінали, компактний кеш і приватні cloud copies, Q16, ART-01–03, SY-T28.

- Embedded/external artwork, відсутня/пошкоджена/велика картинка, різні формати й роздільності; порівняти compression/size/visual quality, lazy loading, memory/cache hit/eviction; великі каталоги, offline placeholder.
- Приватні copies лише для synced tracks, акаунт-ізоляція/доступ, upload retry, cache keys/dedup/lifecycle, quota/cost. Cloud replica cleanup не руйнує незалежні локальні дані.
- Fault injection: відсутність мережі, failure upload/download, некоректний файл, переповнений кеш. Оригінали не змінюються; playback і Metadata Sync не блокуються.

**Gate:** виміряна якість/ресурси, відсутність витоку між акаунтами, підтверджена незалежність playback/sync від artwork failures. Формати/квоти/розміри узгодити після вимірювань.

**Результат:** image matrix, cache measurements, privacy/failure tests і запропонована політика.

## 12. Звіт, рев'ю та переходи

Для кожного PoC зберегти в репозиторії звіт (рекомендований шлях `docs/poc/POC-XX_REPORT.md`, не обов'язкова структура) та посилання на код/результати. Шаблон:

- ID, status, goal, requirements, scope/out of scope, baseline commit і версії середовища.
- Кандидати, setup/commands, fixtures, таблиця сценаріїв (expected/actual/status/evidence), raw metrics та методика.
- Відомі дефекти, невиконані тести, обмеження, ризики, ліцензії, витрати; що потребує ручної перевірки власника.
- Рекомендація з аргументами й альтернативою, питання власнику, пропоновані зміни документації, посилання на PR/commit.

Статуси роботи: Planned → In progress → Evidence ready → Reviewed → Approved decision / Rework / Blocked / Deferred by owner. Evidence ready не дорівнює Approved. При провалі gate — задокументувати причину, спробувати альтернативу або винести окреме рішення; не змінювати вимоги заднім числом. Власник затверджує зміни стеку, scope й числових параметрів. Codex реалізує та звітує; власник виконує необхідні ручні тести; незалежне рев'ю перевіряє докази.

### Gate до основної розробки

1. Виконано мінімальний gate Architecture §11: Windows audio + Kotlin/JVM bridge, iOS FLAC/background, Android Media3, Room KMP, атомарна sync RPC (або явно погоджена альтернатива). Пройдено рев'ю всіх восьми PoC: потрібні для затвердженого MVP мають достатні докази або окреме рішення власника щодо ризику/перенесення; не позначати Blocked як Pass.
2. Узгоджено технічний стек, платформи/версії, audio/event contracts, storage/identity, transfer і sync contracts. Синхронізовано PRD, Architecture, Data Model, Sync Spec, DECISIONS та OPEN_QUESTIONS. Не реалізовувати production migration на основі історичного прикладу.
3. Q19/Q31/Q32: окремий перегляд P0/P1, MVP scope, вимірюваних performance/security/reliability gates, бюджету та ліцензій. Не допускати критичної втрати даних і порушення ізоляції; зафіксувати план backup restore, export, packaging/signing і release verification. Не вимагати виконаного public-release gate до старту розробки, але визначити критерії й відповідальних.
4. Підготувати Development Roadmap з вертикальними зрізами, залежностями, acceptance criteria, тестами й ризиками; затвердити її окремо.

## 13. Наступна дія

Підготувати специфікацію POC-01 та критерії порівняння libmpv/LibVLC. Не починати реалізацію фінального Ritorn, не затверджувати backend або SQL-схему лише на основі цього документа.
