# Ritorn — відкриті питання

Стан: 2026-12-06 (U4/U5/U6). Реєстр погоджених продуктових рішень і залишкових відкритих робіт Q01–Q43. Статуси та джерела — [DECISIONS.md](DECISIONS.md). Погодження продуктового принципу не затверджує технічний контракт, параметри PoC чи повний MVP.

Уже погоджене не потрібно затверджувати повторно: постійний режим без акаунта; local-only Favorites у MVP; ізоляція local-only плейлистів; скасування всіх pending skips одного запису в поточній загальній сесії при фактичному поверненні; кошик 30 днів від локального видалення або від server ACK для synced; явне перенесення guest → new/existing account із прибиранням оригіналів лише після успіху та можливістю відмовитися.

U4: комбіновані сесії / 30 хвилин, новий Shuffle-цикл Repeat All та sync-by-default + local-only **тепер погоджені продуктово**. Пороги 90% / 10 секунд, конкретні sync-схеми та повний MVP scope залишаються до PoC/окремого затвердження. Q31–Q32 — перегляд scope перед остаточним плануванням, а не автоматичне включення Deferred-функцій.

## Погоджені рішення та залишкова робота (U4)

| ID | Статус U4 | Хто / коли | Тема | Погоджений напрям | Залишок | Джерело |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | Approved | Власник | Сесії | Комбінована listening session; 30 хв неактивності; Stop завершує її, пауза сама по собі — ні. | Надійні часові межі, crash/logout/switch-account recovery — тестовий контракт. | STAT-PLAY-PARAM-01; PRD STAT; попередня відповідь U3 |
| Q02 | Approved | Власник | Shuffle | Shuffle по playlist_item_id; нова рівномірна перестановка кожного Repeat All; Previous з історії. Гібрид: майбутні видалені входження прибрати, додані врахувати в наступному циклі; поточний трек не обривати. | Явні елементи черги, offline/restart, concurrent playlist edits і недоступні файли — тести; повтор на межі циклів допустимий. | SHUFFLE-01; PRD AUDIO-07 |
| Q03 | Approved | Власник | Нові плейлисти | Акаунт: нові плейлисти synced-by-default із вибором local-only; Guest: local-only. Local → Synced — конверсія, офлайн pending; Synced → Local — незалежна local-only копія без зміни хмарного оригіналу. | Idempotent conversion, зміна акаунта і конфлікти — технічний дизайн. | PRD §12.3; попередня відповідь |
| Q04 | Approved | Власник + технічний дизайн | Перенесення | Guest → existing account: додавати обрані плейлисти до наявних без автозлиття за назвою та без заміни. | Повторна пропозиція після відмови, вибір і повторний імпорт — UX/тести. | AUTH-02; DM-DEC-04; SS-DEC-08 |
| Q05 | Approved UX | Власник + технічний дизайн | Перенесення | Guest import: проміжний результат прихований до повного успіху всіх обраних плейлистів; guest originals прибирати тільки після підтвердження повного успіху. | Staging/commit, retry, partial failure, crash, зміна акаунта, idempotency; вибрані за Q34 режими узгодити при commit, не припускати довгу SQL-транзакцію. | AUTH-02; SY-T26 |
| Q06 | Approved | Власник | Історія та Favorites | Незалежні необов'язкові прапорці для локального перенесення guest Favorites та історії; без cloud sync. | Дублікати, повтор, відмова і cleanup цих локальних категорій — UX/тести. | STAT-GUEST-01; FAVORITES-01 |
| Q07 | Approved | Власник + технічний дизайн | Кошик | Кошик: local — 30 днів від локального видалення; synced — гарантовані 30 днів після server ACK. Фізичне очищення може відбутися пізніше. | Clock tampering, offline conflicts, hard-delete, journal/tombstone/backup retention — Q28. | PL-04; DM-DEC-03; SS-DEC-05 |
| Q08 | Approved | Власник + технічний дизайн | Відновлення | Restore після SYNC-02: явне підтвердження реактивації вимкнених synced tracks; неповне відновлення — окрема явна дія. | Конкурентні залежності, очищені tombstones й атомарність — PoC. | DM-DEC-07; SS-DEC-10; SYNC-02 |
| Q09 | Approved principle; Needs PoC | Власник після PoC | Метрики | Play Count (достатнє прослуховування), Near-complete (виняток зі Skip Count) і Completed Count (природне завершення) — різні критерії; Play та Skip можуть співіснувати. | Пороги, short tracks, distinct coverage, seeks/repeats/speed; 90%/10 с — лише кандидати, не Approved. | STAT-PLAY-01; STAT-PLAY-PARAM-01 |
| Q10 | Approved | Власник | Пропуски | Будь-який свідомий перехід від незавершеного запису до іншого (Next, Previous, прямий вибір) створює pending skip; технічні переходи — ні. Повернення до фактичного відтворення того самого запису в межах listening session скасовує всі його pending skips. | Near-complete exemption залежить від Q09; Previous до початку поточного запису не є переходом до іншого. | STAT-SKIP-01; PRD §12.10 |
| Q11 | Approved principle; Needs PoC | Власник після PoC | Crash | Адаптивні checkpoints — періодично та при значущих подіях; conservative recovery без вигаданого listening time/completion чи дублювання. | Checkpoint interval, crash-loss tolerance, unknown pending skips і continuation listening session після restart — PoC; 5/10 с — не Approved. | STAT-RECOVERY-01 |
| Q12 | Approved | Власник + технічний дизайн | Приватність | Локальний збір історії ввімкнений за замовчуванням; окремі дії вимкнути новий збір та очистити минулу історію. | UX видалення акаунта/локальних даних та privacy-review — перед релізом. | STAT-PRIV-01; AUTH-02/03 |
| Q13 | Approved principle; Needs PoC | Власник після PoC | Ідентичність аудіо | Консервативне зіставлення: автоматично лише при надійній верифікації, неоднозначні збіги — підтвердження користувачем. | Докази, codec matches, пріоритет локального файлу, repair/unlink, SHA-256 privacy. | TRACK-03/04; DM-DEC-05; PRD §12.2 |
| Q14 | Approved target; Needs PoC | Власник після PoC | Формати й платформи | MP3, FLAC, AAC/M4A — базові цілі Windows/Android/iOS. | WAV PCM, gapless, гарантії профілів/версій ОС/пристроїв — PoC. | AUDIO-FORMATS-01; WINDOWS-REQ-01; PRD §12.6/8 |
| Q15 | Approved conditional | Власник після PoC | EQ | Базовий EQ — умовний P1 MVP, якщо надійний без суттєвого затримання релізу; advanced DSP відкладено. | Windows/mobile AudioEngine PoC і ресурсні тести. | SCOPE-EQ-01; AUDIO-EQ-POC-01 |
| Q16 | Approved direction; Needs PoC | Власник після вимірювань | Обкладинки | Оригінальні обкладинки локальні; компактний кеш; приватні оптимізовані хмарні копії для synced tracks; failure artwork не блокує metadata sync. | Формат, dimensions, quotas, retention, privacy і offline UX. | ARCH-06; SS-DEC-09; PRD ART |
| Q17 | Approved direction; Needs design | Власник + технічний дизайн | Експорт і резервування | Портативний експорт плейлистів/метаданих та перевірений серверний backup до публічного релізу; аудіо не включати за замовчуванням. | Експорт/імпорт, backup cadence, retention та restore drills. | BACKUP-02; STAT-EXPORT-01; Architecture §14 |
| Q18 | Deferred selection | Власник після дослідження | Ліцензія | Ліцензію вихідного коду/дистрибуції Ritorn вибрати пізніше; ліцензії усіх залежностей перевіряти під час PoC. | Підписання/пакування й законність дистрибуції — до публічного релізу. | LICENSE-01 |
| Q19 | Needs release review | Власник | Реліз | Зберігаємо погоджені принципи MVP; бюджет і критерії публічного випуску визначити після PoC. | Backend/storage/SMTP/backup/publishing budget, localization, branding, channels, final MVP scope. | PRD §§11–13; DECISIONS scope |
| Q20 | Needs PoC | Технічний PoC + рішення власника | Стек | Kotlin Multiplatform/Compose Multiplatform і Room KMP/SQLite залишити головними кандидатами. | Build Windows/Android/iOS, FTS, migrations, 10k+ catalog, RAM/startup. | ARCH-01/02 |
| Q21 | Needs PoC | Технічний PoC + рішення власника | AudioEngine | Порівнювати Windows libmpv і LibVLC; Android Media3, iOS AVFoundation залишаються кандидатами. | Seek, formats, EQ, platform events/media keys, packaging, licenses/resources; winner не обраний. | ARCH-03; AUDIO-EQ-POC-01 |
| Q22 | Needs PoC | Технічний PoC + рішення власника | Backend/Auth | Supabase Auth/PostgreSQL + custom sync як головний backend-кандидат; offline playback незалежний. | Auth lifecycle, tokens, installation/session revoke, RLS, account deletion, cost. | ARCH-04; Sync §14; PRD AUTH |
| Q23 | Needs PoC | Технічний PoC | Ізоляція | Одна SQLite — кандидат. Q33 відокремлює спільний медіаіндекс від приватного scope_id. | Guest/A/B isolation, stale async responses, logout/switch, backups/privacy; окремі БД — fallback. | ISOLATION-TECH-01; DM-DEC-01 |
| Q24 | Needs design/PoC | Технічний дизайн + PoC | Контракт sync | Залишити confirmed replica + pending intent, ACK → pull та snapshot staging кандидатами протоколу. | Узгодити Architecture/Data Model/Sync Spec назви й версії до міграцій; fault-injection. | DECISIONS alignment; SS-DEC-02 |
| Q25 | Needs PoC | Технічний PoC | Конкурентність | Зберегти кандидат: один inflight push per scope/installation, стабільні operation IDs, idempotent retries. | Dependencies, batching, backoff, concurrent devices, lost ACK, locking. | ARCH-05; SS-DEC-01; DM-DEC-08 |
| Q26 | Needs PoC | Технічний PoC | Порядок плейлиста | Fractional order keys, separate order revision, server anchors і bounded rebalance — кандидати. | Cross-DB collation, collisions, simultaneous move, huge playlists. | ORDER-01; DM-DEC-02; SS-DEC-03 |
| Q27 | Needs PoC | Технічний PoC | Snapshot | Immutable materialized snapshot і rebase pending outbox — кандидати. | Chunks, checksums, TTL, resume/restart, lock budget, concurrent writes. | SNAPSHOT-01; SS-DEC-04 |
| Q28 | Needs technical design | Технічний дизайн + рішення власника | Retention | Не встановлювати коротку автоматичну очистку; 30-денний кошик не дорівнює retention журналу, tombstones чи backup. | Вибрати строки після моделювання старого клієнта, processed_operations й idempotency. | SS-DEC-05/06/10; Data Model §8 |
| Q29 | Direction approved; Needs PoC | Технічний PoC | Статистика | Playback sessions + адаптивні checkpoints; raw playback_events лише за доведеної потреби. | Schema, monotonic clocks, coverage, queue backpressure, recovery revision, no double count. | STAT-TECH-01; STAT-RECOVERY-01; Data Model §4.12 |
| Q30 | Optional research | Технічний PoC; необов'язкове | Кінцева тиша | Trailing silence — необов'язкове дослідження після основного PoC, не MVP blocker. | False positives, quiet outros, hidden audio, CPU/resource cost. | STAT-SILENCE-01 |
| Q31 | Needs release review | Технічна перевірка до релізу | Надійність і захист | Перед фінальним планом переглянути релізні критерії та вимірювані performance/security gates; критичні втрати даних та порушення ізоляції не допускаються. | Визначити обґрунтовані numeric thresholds, platform tests, backup restore, privacy/RLS. | PRD acceptance/risks; Sync §§16–17; ARCH PoC |
| Q32 | Needs scope review | Власник; до фінального плану MVP | Відкладені можливості | Окремо переглянути межі MVP і пріоритети до остаточного плану; наявні Deferred не стали автоматично MVP. | Визначити лише після scope review, що лишити P0/P1, що перенести; не скасовувати попередні Approved неявно. | DECISIONS Deferred; FAVORITES-01 |

## U5 та залишкова робота

| ID | Статус | Погоджено | Що потрібно вирішити або перевірити |
| --- | --- | --- | --- |
| Q33 | Approved | Один індекс доступних за дозволами ОС медіа для профілів пристрою. Приватні дані ізольовані. | Межа доступу до індексу й сховища overrides, міграція, видалення профілю та втрата дозволу. |
| Q34 | Approved | Synced попередньо вибрано для кожного плейлиста, доступні Local-only та масова зміна типу. Видимість усього вибору й cleanup за Q05. | Межі локального та серверного commit, повтор із дублікатами, помилка й відновлення після crash. |
| Q35 | Approved | Теги файлу зберігаються. Локальні edits ізольовано у профілі, а edits треку каталогу поширюються на пристрої його акаунта. | Пріоритет тегів/overrides, offline edits, одночасні правки, disable, версії та reset. |
| Q36 | Approved behavior and MVP target · Needs PoC | Доступність визначає склад активної черги. Sync One / Sync All явно запитують пряме LAN або Remote P2P передавання. | Принципи вибору джерела, якості й очікування погоджені Q41–Q43. Алгоритми, місце збереження, мобільний трафік та UX переривання або неможливості прямого з’єднання потребують PoC. Транспорт відкритий. |
| Q37 | Approved | Local-only копія зберігає власні входження, порядок і потрібні метадані після зміни або видалення оригіналу чи disable треку. | Представлення detached recording identity без файла, прив’язування знайденого файла, копіювання метаданих і retention. |
| Q38 | Approved | Offline logout із попередженням і збереженням pending змін для того самого акаунта. Доступний поточний файл продовжує грати. | Черга, приватні дані PlayerController/UI, межа сесії й attribution статистики, активні transfer jobs, скасування або завершення I/O, stale callbacks, revocation і повторна авторизація. |

### U6 — уточнення погодженої поведінки

| ID | Статус | Погоджено | Залишкова робота |
| --- | --- | --- | --- |
| Q39 | Approved | Щойно доступне входження — у наступному циклі або новій черзі; поточна черга не перебудовується. Ручний запуск доступний одразу. | Перевірка нормального відтворення, Shuffle, Repeat All, повторів і ручних команд. |
| Q40 | Approved | Незалежні метадані Synced → Local не отримують подальших cloud edits; фізичний файл може бути спільним. | Detached identity, збереження overrides, зв’язки й retention. |
| Q41 | Approved | Автовибір авторизованого джерела з ручною зміною; LAN за інших рівних умов. | Ranking, discovery, доступність і UX ручного вибору. |
| Q42 | Approved | Налаштування бажаної якості, типово найвища доступна придатна; без перекодування. | Критерії порівняння, варіанти налаштувань, взаємодія з вибором джерела. |
| Q43 | Approved | За недоступності джерела користувач обирає очікування або скасування. Очікування зберігає явний запит. | Persistence, retry, expiry, reauthorization, restart і logout. |

Джерело всіх шести рядків — пряме рішення власника U5 від 06.12.2026 у [реєстрі рішень](DECISIONS.md).

## Коли потрібні відповіді

| Етап | Предмет перевірки та рішення |
| --- | --- |
| Windows Audio, далі мобільне аудіо (Q09–Q15, Q20–Q21, Q29–Q30) | Порівняти рушії на тих самих файлах, перевірити seek, формати, EQ, пакування, ліцензії, ресурси й події. Окремо виміряти checkpoints та відновлення. Trailing silence необов’язкова. |
| Storage / Isolation (Q23, Q33, Q35, Q37–Q38, Q40) | Межа device/profile, збереження detached items і pending змін, відсутність витоку через UI, worker або кеш. |
| Guest import та Metadata Sync (Q03–Q08, Q16, Q22, Q24–Q28, Q34–Q35) | Видимість змішаного імпорту, локальні й серверні commit, lost ACK, повтори, конфлікти, snapshot, кошик та незалежний lifecycle обкладинок. |
| Audio Transfer (Q36, Q38, Q41–Q43) | Матриця мереж, пристроїв, безпечного приймання й помилок у [Architecture](ARCHITECTURE_v1.0.md) §11.1. Перевірити погоджені принципи вибору, якості й очікування; за результатами власник уточнює UX, мобільну політику та прийнятність Remote P2P. |
| Перед публічним релізом (Q17–Q19, Q31–Q32) | Експорт і пробне відновлення backup, ліцензія, бюджет, вимірювані критерії релізу та остаточний склад MVP. |

## Як закривати питання

Рішення власника U4/U5 фіксувати як **Approved product behavior / direction**, але не переносити в Approved неперевірені технічні механізми. Докази PoC зберігати з тестами, платформами та вимірюваннями; після них потрібне явне технічне/продуктове погодження. У Q31–Q32 заплановано окремий аудит MVP scope та release gates. Ці окремі дослідження можна планувати незалежно від старту Windows Audio PoC.
