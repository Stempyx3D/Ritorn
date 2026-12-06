# Ritorn — Decision register

Aligned on 2026-11-18; extended with explicit product-owner decisions confirmed in the Ritorn planning conversation on 2026-11-18. This register separates approved product behavior from implementation proposals; it does not certify a working stack or approve the entire proposed MVP.

Updated 2026-12-06 with U4 (Q01–Q32), U5 (Q33–Q38) and U6 (Q39–Q43) direct product-owner decisions. This update records approval of product semantics but does **not** certify tech PoCs or the final MVP scope. Outstanding questions are consolidated in [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md).

## Status and authority

| Status | Meaning |
| --- | --- |
| Approved | Explicitly confirmed product direction or invariant. Implementation details are not implicitly approved. |
| Proposed | Candidate design or scope awaiting review and approval. |
| Needs PoC | Candidate requiring prototype evidence before a selection can be approved. Passing a PoC alone does not grant approval. |
| Deferred | Outside the currently proposed MVP; reconsider only through a separate scope decision. |
| Superseded | Historical decision replaced by an identified newer decision. |

Sources: **U** = product-owner task “Ritorn — Documentation Alignment & Decision Register”, supplied 2026-11-18; **P** = [PRD](Music_Player_PRD_v1.0.md); **A** = [Architecture](ARCHITECTURE_v1.0.md); **D** = [Data Model](DATA_MODEL_v1.0.md); **S** = [Sync Spec](SYNC_SPEC_v1.0.md). Section numbers below identify the supporting detail. U confirms the initial product decisions and requests the statistics constraints in P / STAT-01. **U2** = subsequent explicit product-owner confirmations in the Ritorn planning conversation on 2026-11-18, covering product scope, local listening statistics and deferrals. Neither U nor U2 approves implementation candidates or the entire MVP.

**U3 evidence** — [Ritorn planning conversation](https://chatgpt.com/c/6af6dbcc-53a8-83eb-b86a-a832928ec38b), user messages (not assistant summaries):
- **U3a**, message `5d9453fc-1ba6-4f4f-afc5-92055a9fb39a`: local Favorites, answering the immediately preceding local-vs-sync question.
- **U3b**, message `d9739f40-f94f-48ef-862d-478c790410b9`: cancel all pending skips for the same recording in the general session; playlists not shared between guest and device users; 30-day trash for both local and synced playlists.
- **U3c**, message `908b416e-e2fc-4f71-9cb4-9ce857b2d709`: explicit agreement with the quoted guest-to-new-account transfer and post-success cleanup.
- **U3d**, message `1a2f6597-5858-4e9d-b751-70fb591d5ce4`: permanent optional-account use, without cross-device playlist sync.
- **Historical U3 provisional status:** message `96f176e2-fe92-4609-9b8b-9b94f509a458` requested further analysis. U4 below **subsequently approves** combined 30-minute sessions, fresh Repeat All shuffle, and sync-by-default playlists; U3 itself was not an approval. Assistant summaries do not confer authority.

Read this register alongside the specifications. P0/P1 express proposed priority, not decision approval. Legacy “Рекомендовано”, “Пропозиція”, and “ПОПЕРЕДНЬО” mean Proposed; “PoC” means Needs PoC. “Погоджено” / “ЗАТВЕРДЖЕНО” apply only to explicitly approved behavior. Report conflicts; do not silently infer approval, remove requirements, or invent missing product policy.

## U4 — direct owner confirmations, 2026-12-06

**Source U4:** explicit owner selections in this Ritorn planning conversation on 2026-12-06, after review of Q01–Q32. This is direct product-owner authority for the exact described behavior, **not** an endorsement of earlier assistant suggestions that the owner did not select. Full follow-up status is in [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md).

**Status rule:** “Approved” applies to product semantics/UX only. “Approved principle/direction” does not approve algorithms, timing constants, SQL, RPC or platforms. “Needs PoC/Design/Review” remains open until evidence and an explicit follow-up decision.

| ID | U4 decision / status | Approved semantics or chosen direction |
| --- | --- | --- |
| Q01 | Approved | Комбінована listening session; 30 хв неактивності; Stop завершує її, пауза сама по собі — ні. |
| Q02 | Approved | Shuffle по playlist_item_id; нова рівномірна перестановка кожного Repeat All; Previous з історії. Гібрид: майбутні видалені входження прибрати, додані врахувати в наступному циклі; поточний трек не обривати. |
| Q03 | Approved | Акаунт: нові плейлисти synced-by-default із вибором local-only; Guest: local-only. Local → Synced — конверсія, офлайн pending; Synced → Local — незалежна local-only копія без зміни хмарного оригіналу. |
| Q04 | Approved | Guest → existing account: додавати обрані плейлисти до наявних без автозлиття за назвою та без заміни. |
| Q05 | Approved UX | Guest import: проміжний результат прихований до повного успіху всіх обраних плейлистів; guest originals прибирати тільки після підтвердження повного успіху. |
| Q06 | Approved | Незалежні необов'язкові прапорці для локального перенесення guest Favorites та історії; без cloud sync. |
| Q07 | Approved | Кошик: local — 30 днів від локального видалення; synced — гарантовані 30 днів після server ACK. Фізичне очищення може відбутися пізніше. |
| Q08 | Approved | Restore після SYNC-02: явне підтвердження реактивації вимкнених synced tracks; неповне відновлення — окрема явна дія. |
| Q09 | Approved principle; Needs PoC | Play Count (достатнє прослуховування), Near-complete (виняток зі Skip Count) і Completed Count (природне завершення) — різні критерії; Play та Skip можуть співіснувати. |
| Q10 | Approved | Будь-який свідомий перехід від незавершеного запису до іншого (Next, Previous, прямий вибір) створює pending skip; технічні переходи — ні. Повернення до фактичного відтворення того самого запису в межах listening session скасовує всі його pending skips. |
| Q11 | Approved principle; Needs PoC | Адаптивні checkpoints — періодично та при значущих подіях; conservative recovery без вигаданого listening time/completion чи дублювання. |
| Q12 | Approved | Локальний збір історії ввімкнений за замовчуванням; окремі дії вимкнути новий збір та очистити минулу історію. |
| Q13 | Approved principle; Needs PoC | Консервативне зіставлення: автоматично лише при надійній верифікації, неоднозначні збіги — підтвердження користувачем. |
| Q14 | Approved target; Needs PoC | MP3, FLAC, AAC/M4A — базові цілі Windows/Android/iOS. |
| Q15 | Approved conditional | Базовий EQ — умовний P1 MVP, якщо надійний без суттєвого затримання релізу; advanced DSP відкладено. |
| Q16 | Approved direction; Needs PoC | Оригінальні обкладинки локальні; компактний кеш; приватні оптимізовані хмарні копії для synced tracks; failure artwork не блокує metadata sync. |
| Q17 | Approved direction; Needs design | Портативний експорт плейлистів/метаданих та перевірений серверний backup до публічного релізу; аудіо не включати за замовчуванням. |
| Q18 | Deferred selection | Ліцензію вихідного коду/дистрибуції Ritorn вибрати пізніше; ліцензії усіх залежностей перевіряти під час PoC. |
| Q19 | Needs release review | Зберігаємо погоджені принципи MVP; бюджет і критерії публічного випуску визначити після PoC. |
| Q20 | Needs PoC | Kotlin Multiplatform/Compose Multiplatform і Room KMP/SQLite залишити головними кандидатами. |
| Q21 | Needs PoC | Порівнювати Windows libmpv і LibVLC; Android Media3, iOS AVFoundation залишаються кандидатами. |
| Q22 | Needs PoC | Supabase Auth/PostgreSQL + custom sync як головний backend-кандидат; offline playback незалежний. |
| Q23 | Needs PoC | Одна SQLite — основний кандидат. Q33 уточнює, що scope_id ізолює приватні дані, а медіаіндекс є спільним. |
| Q24 | Needs design/PoC | Залишити confirmed replica + pending intent, ACK → pull та snapshot staging кандидатами протоколу. |
| Q25 | Needs PoC | Зберегти кандидат: один inflight push per scope/installation, стабільні operation IDs, idempotent retries. |
| Q26 | Needs PoC | Fractional order keys, separate order revision, server anchors і bounded rebalance — кандидати. |
| Q27 | Needs PoC | Immutable materialized snapshot і rebase pending outbox — кандидати. |
| Q28 | Needs technical design | Не встановлювати коротку автоматичну очистку; 30-денний кошик не дорівнює retention журналу, tombstones чи backup. |
| Q29 | Direction approved; Needs PoC | Playback sessions + адаптивні checkpoints; raw playback_events лише за доведеної потреби. |
| Q30 | Optional research | Trailing silence — необов'язкове дослідження після основного PoC, не MVP blocker. |
| Q31 | Needs release review | Перед фінальним планом переглянути релізні критерії та вимірювані performance/security gates; критичні втрати даних та порушення ізоляції не допускаються. |
| Q32 | Needs scope review | Окремо переглянути межі MVP і пріоритети до остаточного плану; наявні Deferred не стали автоматично MVP. |

**Important boundaries:** (1) Q05 staged guest import is all-or-nothing **in visibility and guest cleanup**, not a requirement for one long PostgreSQL transaction; Q34 specifies the destination choice. (2) Q09 Play Count may coexist with a final Skip Count; near-complete is a separate exemption. (3) Q11 checkpointing does not automatically continue a 30-minute listening session after a crash. (4) Q31–Q32 request a separate MVP/release review; no previously deferred feature was approved for MVP by that selection.

## U5 — direct owner decisions, 2026-12-06

Source U5 is the owner's instruction “Ritorn — Final Documentation Alignment: U4 Audit & U5 Product Decisions”, supplied in the Ritorn discussion on 2026-12-06. The original U3 evidence above retains its message IDs. U4 and U5 are attributed to the supplied owner decisions at the granularity available.

| ID | Status | Approved behavior |
| --- | --- | --- |
| Q33 | Approved | Guest and account profiles on one device share its local recording/file index within the current OS user's permissions. Signing in, switching or signing out requires no repeat import or indexing. Playlists (including local-only), Favorites, history/statistics, cloud data, display overrides, sync links, outbox and cursors stay private to their owner. |
| Q34 | Approved | On explicit import to a new or existing account, choose Synced (preselected) or Local-only per selected guest playlist, with a bulk change option. Q04–Q06 govern collisions, batch visibility, cleanup and separate optional local Favorites/history choices. |
| Q35 | Approved | Display edits leave source tags intact. Edits outside the synced catalog remain local to the profile. Catalog edits synchronize only across that account's devices. Tag precedence, offline conflicts, disable, reset and version handling need design. |
| Q36 | Approved product behavior and MVP target · Needs PoC | Keep unavailable entries visible. Build normal, Shuffle and Repeat All queues from available entries only. Technical unavailability adds no skip. In a synced playlist, tapping an unavailable entry opens the centered Sync One / Sync All dialog specified in PRD §5. Only an explicit request starts Ritorn's direct LAN or Remote P2P transfer between the user's authorized devices. Preserve the source bytes. Metadata Sync is independent. Direct connectivity and background execution have limits. |
| Q37 | Approved | Synced → Local preserves membership, order, distinct entry identities and necessary metadata in an independent local-only copy. Later cloud edits, deletion, disable or replica cleanup cannot alter it. A missing recording stays unavailable until obtained or reliably matched. |
| Q38 | Approved | Allow offline logout. Warn of pending sync, retain unconfirmed changes under the original account, hide its private data and allow checked resumption only for that account. Keep accessible current audio playing and the shared device library available. Queue, session attribution, in-flight work and revocation details remain open. |

## U6 — direct owner decisions, 2026-12-06

Source U6: the owner's explicit selection of Q39 B, Q40 A, Q41 C, Q42 C and Q43 C in the Ritorn planning conversation. The selected options include their stated defaults; no original message IDs are available here. Product behavior is approved; implementation and feasibility remain subject to PoC.

| ID | Status | Approved behavior |
| --- | --- | --- |
| Q39 | Approved | An entry that becomes available during playback does not automatically enter or rebuild the active queue. Include it in the next playlist cycle (or a newly generated queue if playback ends without Repeat All), subject to availability and existing queue rules. The user may manually play it immediately. |
| Q40 | Approved | A Synced → Local copy retains independent display metadata from the time of copying. Later cloud metadata edits do not propagate to that copy; this is a Q35 exception for detached copies. Both playlists may reference the same physical audio file without duplication. |
| Q41 | Approved | Automatically select an authorized source device for a requested transfer, allowing manual override among suitable available sources. Prefer LAN over Remote P2P all else equal. Source ranking and interaction details need PoC. |
| Q42 | Approved | User-configurable desired audio quality, defaulting to the highest available suitable quality. Transfer an existing source file without transcoding; quality comparison, preference options and trade-offs with device selection need PoC. |
| Q43 | Approved | When the source is unavailable, offer waiting or cancellation. A waiting request retains the user's explicit transfer intent and may execute when a suitable authorized source becomes available. It does not enable unsolicited transfers. Persistence, retry policy, reauthorization and logout behavior remain open. |

## Approved product decisions

| ID | Decision | Status | Rationale and consequences | Source | Reconsideration |
| --- | --- | --- | --- | --- | --- |
| NAME-01 | Current name is Ritorn; previous name was Tunibo. “Music Player” is the legacy specification title. | Approved | Use Ritorn in current-facing text; retain versioned filenames to preserve references. | U | Explicit product-owner rename. |
| LOCAL-01 | Offline-first local music playback and local playlists work without sign-in. | Approved | Local playback works independently of Auth, signaling, transfer and metadata services. Accessible device media remain available across profiles (Q33/Q38). | U; P §§1–2, AUTH-01 | Explicit product decision; no implicit backend dependency. |
| PLATFORM-01 | MVP targets Windows, Android and iOS; macOS is later. | Approved | Validate the three target platforms early; no macOS MVP commitment. | U; P §4.1 | Separate platform/scope approval. |
| MEDIA-01 | Audio files remain local by default; no automatic upload or destructive handling. | Approved | Q36 adds direct, requested copies between the owner's authorized devices. Preserve originals without deletion, transcoding or tag writes. | U; U5 Q36; P §2, LIB-01 | Separate explicit user action and approved feature for audio changes. |
| SYNC-SCOPE-01 | Metadata and playlists synchronize only between the user's own devices. | Approved | Account-private catalog; no cross-user collaboration implied. | U; P §1 | Separate product/privacy approval. |
| SYNC-01 | Removing a track from its last synchronized playlist does not remove it from the synchronized track catalog. | Approved | Catalog membership is independent of playlist membership. | U; P SYNC-01; S §2 | Explicit revision preserving user intent and recovery. |
| SYNC-02 | Disabling track sync requires confirmation; with synchronized playlist references, show dependencies and offer review, atomic remove-all-and-disable, or cancel. | Approved | Recheck current server dependencies; changed dependencies require renewed confirmation. No partial removal; local audio remains. Without dependencies, use ordinary confirmation. | U; P SYNC-02; S §9 | Explicit product review; never weaken atomicity implicitly. |
| TRACK-03 | Identical filenames are insufficient to identify identical recordings. | Approved | No automatic matching by filename alone. | U; P TRACK-03 | New verified identity design must preserve this invariant. |
| TRACK-04 | Different names or encodings may map to one logical recording only after reliable verification or explicit user confirmation. | Approved | Metadata suggests candidates; different encodings need evidence beyond byte equality. | U; P TRACK-04 | Review verification evidence and matching UX. |
| SYNC-IND-01 | The sync indicator means metadata catalog membership, not audio-file availability. | Approved | Show local availability separately. | U; P SYNC-05 | Explicit UX/product review. |
| STAT-01 | Incorporate early collection of local listening statistics into playback architecture. | Approved | Offline, local, nonblocking history with stable recording/session identities and recovery; missing files do not automatically erase history. Some behavioral rules are approved in STAT-SKIP-01, STAT-TIME-01 and STAT-PRIV-01; Q01 sets Stop and 30 minutes of inactivity as session boundaries. Q09–Q11 leave numeric thresholds, clock and crash handling open. No initial analytics dashboard required. | U; U4 Q01/Q09–Q12; P STAT-01 | Keep approved time/privacy/history-retention/export rules; resolve remaining metric thresholds, scope transitions and recovery before final implementation contract. |
| ISOLATION-01 | Preserve account isolation and prevent automatic mixing of private data. | Approved | Local-only playlists also belong to their guest/account scope: account A playlists are not shared with guest or account B. Q33 shares only OS-accessible device media. Private data and mappings stay scoped. Storage layout needs PoC. | U; U3b; U5 Q33/Q38; P AUTH-03; A §10 | Security/product review; implementation cannot relax isolation. |
| SCOPE-EQ-01 | Basic equalizer is conditional P1 for MVP if platform PoCs confirm reliability without material release delay. | Approved | Assess EQ on Windows libmpv/LibVLC and Android/iOS. If substantial integration problems arise, move it after MVP. This does not approve advanced DSP. | U2; P §4.2; A §5 | Revisit after platform PoCs and release assessment. |
| SCOPE-TAGS-01 | Local edits to displayed metadata are P1 in MVP; writing tags into original files is after MVP. | Approved | Q35 keeps unsynced edits local and synchronizes catalog edits within the owner account. Source tags stay intact. | U2; U5 Q35; P LIB-05 | Separate file-writing requirements and authorization. |
| SHARING-01 | Read-only subscriptions to others' playlists are after MVP; collaborative editing is later. | Approved | Neither feature changes the account-private sync protocol in MVP. | U2; P §4.3 | Separate sharing, privacy and authorization design. |
| STAT-SKIP-01 | Deliberate Next, Previous or direct selection leaving an unfinished recording for another creates a pending skip. | Approved | Seek, restart of the same recording with Previous and technical unavailability create none. Actual playback of the same recording in the combined session cancels all its pending skips. At session end count unresolved skips subject to near-complete exemption. | U2; U3b; U4 Q01/Q09/Q10; P STAT | Measure exemption thresholds and crash recovery. |
| STAT-TIME-01 | Listening duration is actual active playback time, not seek distance or wall-clock elapsed time; replayed segments add time again. | Approved | Pauses and buffering do not add time. Repeat One after natural completion starts a new track-playback session. | U2; P STAT | Technical clock, rate and checkpoint behavior need PoC. |
| STAT-PLAY-01 | A near-complete actual listen should not count as a skip and may qualify for Play Count. | Approved | 90% verified content coverage OR a 10-second remainder with sufficient real listening are PoC candidates, not final constants. Seeking near the end or looping a tiny segment is insufficient. Natural completion is separate. | U2; P STAT | Approve thresholds, short-track treatment and coverage calculation after PoC. |
| STAT-SILENCE-01 | Statistics may account for confidently detected long trailing silence. | Approved | Optional enhancement, not required for MVP; never trim or rewrite audio. Protect quiet outros and hidden audio; fall back to full file duration when uncertain. | U2; P STAT | Validate accuracy/performance before implementation. |
| STAT-PRIV-01 | Local listening history stays until explicitly cleared while local app data exists; recording new history can be disabled separately. | Approved | Collection is on by default. Turning it off does not erase existing history. Audio files are unaffected; statistics are not cloud-synced. | U2; U4 Q12; P STAT | Specify settings and deletion UX. |
| STAT-EXPORT-01 | Dedicated export of detailed listening statistics is after MVP. | Approved | Keep MVP playlist/metadata export and cloud-data obligations unchanged. | U2; P STAT; P BACKUP-02 | Revisit format and release scope later. |
| STAT-GUEST-01 | On sign-in, explicitly offer to transfer guest listening history or keep it separate. | Approved | No silent mixing across account scopes; mechanics remain Proposed. | U2; P STAT | Verify isolation before implementation. |
| AUDIO-FORMATS-01 | Target MP3, FLAC and AAC/M4A in MVP; WAV PCM inclusion depends on audio PoC. | Approved | Decoder, container/profile and OS compatibility remain to be measured; no promise of all AAC or WAV codecs. | U2; P AUDIO-01 | Set exact guaranteed format matrix after platform PoCs. |
| SHUFFLE-01 | Use uniform playlist-entry shuffle in MVP, not artist/genre-aware smart shuffle. | Approved | Fisher–Yates is a candidate. Generate a fresh uniform permutation each Repeat All cycle. Every available playlist_item_id participates once per shuffle cycle, including intentionally duplicated recordings as separate entries. Preserve the active order and playback history for Previous/restart; do not independently draw a new random next track. | U2; U4 Q02; U5 Q36; P AUDIO-07 | Q39: newly available entries join the next cycle, not the active queue. Validate deterministic queue/history tests and playlist mutation behavior; future smart shuffle requires separate approval. |
| AUTH-02 | Offer explicit playlist import into a new or existing account. Declining preserves guest data. | Approved | Add without name-based merging or replacement. Hide staged results until every selected playlist succeeds, then clean up selected originals. Q34 sets per-playlist and bulk destination choices. | U3c; U4 Q04–Q06; U5 Q34; P AUTH-02 | Stage, retry, deduplicate and recover across local/server commits. |
| FAVORITES-01 | Favorites remain local-only for MVP. | Approved | Cloud synchronization is not included in this MVP choice; future sync needs a separate decision. | U3a; U4 Q06; D DM-DEC-06; S SS-DEC-07 | Q06 grants separate optional local Favorites and history import choices. Duplicate handling and storage need design. |
| PL-04 | Deleted local and synchronized playlists have a 30-day trash recovery period. | Approved | Local-only counts from local deletion, synced from server ACK. Physical cleanup may occur later. Journal, tombstone, operation and backup retention are independent. Audio files are unaffected. | U3b; U4 Q07; P PL-04/BACKUP-01 | Design clock safeguards, lost ACK/retry and cleanup/restore mechanics. |

## Technical candidates

| ID | Candidate | Status | Rationale / consequences | Source | Validation / reconsideration |
| --- | --- | --- | --- | --- | --- |
| ARCH-01 | Kotlin Multiplatform / Compose Multiplatform | Needs PoC | Share logic/UI with native boundaries; not production-validated. | A §§2, 11 | Builds on all targets, Windows RAM/startup, platform integration. |
| ARCH-02 | Room KMP / SQLite | Needs PoC | Local transactional persistence; driver, migrations and search need evidence. | A §2; D §§3–4 | Large-library performance, migrations and crash recovery on all targets. |
| ARCH-03 | Platform audio adapters: Windows libmpv vs LibVLC, Android Media3, iOS AVFoundation | Needs PoC | Isolate playback; backend choice is not final. | A §§2, 5 | Compare Windows packaging/licenses/resources; test formats, seek, interruptions and background audio on real mobile devices. |
| ARCH-04 | Supabase Auth / PostgreSQL and a custom sync protocol | Needs PoC | Candidate account/metadata backend; playback stays independent. | A §§2, 10; S §§3, 14 | Auth lifecycle, authorization, integration and cost validation. |
| ARCH-05 | Transactional per-account journal and idempotent commands | Needs PoC | Candidate delivery mechanism; preserve offline changes and SYNC-02 atomicity. | A §8; D §5.2; S §§6–7 | Concurrent commits, lost ACK, retry, rollback, cursor and retention tests. |
| ARCH-06 | Artwork encoding, cache sizing and private storage implementation | Needs PoC | Q16 approves local originals, optimized cache and optional compact private copies for synced tracks. Artwork failure cannot block playback or metadata sync. | P ART-01/02; A §9 | Size/quality, quotas, lifecycle, privacy and resource measurements. |
| ORDER-01 | Fractional playlist ordering | Needs PoC | Candidate stable ordering with server anchors and bounded rebalance. | D DM-DEC-02; S SS-DEC-03 | Cross-database sorting, collisions, concurrent moves and large rebalance tests. |
| SNAPSHOT-01 | Immutable snapshot plus confirmed replica / pending-intent reconciliation | Needs PoC | Recover stale cursors without losing outbox; staging has storage/lock costs. | S §§11–12, SS-DEC-02/04 | Concurrent writes, interrupted chunks, lost ACK and rebase tests. |
| ISOLATION-TECH-01 | One SQLite with scope_id versus separate databases | Needs PoC | Evaluate device media plus scoped private data (Q33). A per-profile index requiring reimport conflicts with Q33. | D DM-DEC-01; A §7.1 | Account-switch, stale response, guest access and security review. |
| STAT-TECH-01 | Playback Statistics Collector with local sessions; optional events only if needed | Proposed | Explicit PlayerController event boundary, bounded asynchronous persistence and recoverable local history. | U; A §5.1; D §4.12 | Prototype crash, queue pressure and clocks within the Q01/Q09–Q12 privacy and metric rules before final schema/frequency. |
| STAT-PLAY-PARAM-01 | Qualified-play and near-completion numeric thresholds and measurement of actual coverage | Needs PoC | Compare 90% verified coverage and 10-second remaining candidate criteria; test seeks, repeats, short tracks and pending skips. | U2; U4 Q01/Q09–Q11; P STAT | Explicit owner approval after test evidence. |
| STAT-RECOVERY-01 | Crash-loss tolerance, durable pending skips and checkpoint policy | Needs PoC | Recovery must not invent listening time/completion or double count; no loss window is approved yet. | U2; A §5.1; D §4.12 | Fault-injection and measurements. |
| AUDIO-EQ-POC-01 | Basic equalizer feasibility on Windows and mobile backends | Needs PoC | Check audio quality, DSP availability, stability and performance without finalizing an engine. | U2; A §5 | Compare working prototypes and licenses. |
| LICENSE-01 | Ritorn source code and distribution license not chosen | Deferred selection | Study license obligations of all packaged native engines, codecs and dependencies; a public repository does not automatically grant an open-source license. | U2; U4 Q18 | Product-owner decision before public distribution. |
| WINDOWS-REQ-01 | Minimum Windows versions and reference hardware | Needs PoC | Set support and performance requirements after testing known Windows configurations. | U2; P §12 | Compatibility and baseline measurements. |

## Deferred and superseded

| ID | Decision | Status | Rationale / consequences | Source | Reconsideration |
| --- | --- | --- | --- | --- | --- |
| DEFER-01 | Earlier scope deferred physical audio transfer, including future LAN/remote copying. | Partially Superseded by Q36 | Explicitly requested direct LAN and Remote P2P are approved MVP targets. Unrequested transfer, audio relay and permanent cloud audio storage remain Deferred. Automatic transcoding is outside MVP. | U; U5 Q36; P §4 | Evaluate feasibility in the Audio Transfer PoC. Owner reviews final scope after PoC (Q19/Q31/Q32). |
| DEFER-02 | Cross-user collaborative playlists | Deferred | Current catalog is account-private. | U; P §4.3 | Explicit sharing/authorization product decision. |
| DEFER-03 | Cross-device playback position, queue and listening statistics sync | Deferred | Local history collection is independent of cloud synchronization. No stats in catalog, journal or outbox. | U; P §4.3; S §1.3 | Separate approval and protocol/privacy design. |
| DEFER-04 | Advanced DSP, crossfade, ReplayGain and bit-perfect | Deferred | Basic EQ is now conditional MVP P1 under SCOPE-EQ-01; other effects remain after MVP. | U; U2; P §4.3 | Separate DSP scope approval. |
| DEFER-05 | Direct modification of audio tags | Deferred | Planned after MVP; local displayed-metadata edits remain MVP P1 and do not rewrite originals. | U; U2; P §4.3 | Separate file-writing review and authorization. |
| DEFER-06 | macOS release | Deferred | Windows/Android/iOS are the MVP targets. | U; PLATFORM-01 | Platform scope approval. |
| NAME-00 | Tunibo as current product name | Superseded | Replaced by NAME-01; retain only as historical context. | U | New explicit naming decision. |

## Open decisions and alignment notes

- **Statistics product policy (U4):** 30-minute combined listening session, explicit-navigation pending skips, default-on local history and separate Play Count/Near-complete/Completed Count semantics are approved. Numeric qualified-play/near-complete thresholds, crash-loss window, resume/recovery and details remain Needs PoC.
- **Statistics implementation:** clock and session recovery across restart/logout, event log necessity, clock handling, durable checkpoints, queue overflow/backpressure and recovery representation remain Proposed. History must survive missing files; design deletion/merge references without cascading history loss.
- **Existing scope remaining after U4:** repeat-import UX and staged import technical contract, physical trash cleanup, backup/journal retention, artwork limits, matching evidence, format/OS versions, license, budget/localization and **final** MVP scope remain to be designed or measured. Guest-to-existing-account add-without-auto-merge and playlist defaults are now approved directions; EQ remains conditional P1.
- **Model/protocol alignment pending:** S §4 refines D's generic versions/outbox states into separate revisions, confirmed/pending projections and snapshot staging. D §5.3's snapshot RPC is conceptual; S §11 proposes create/read snapshot calls. A uses the conceptual name `account_change_counter`, while D/S use `account_sync_state`. These are documented levels of proposal, not competing approved schemas; reconcile concrete names/contracts before migrations.
- **Approval labels corrected:** S §2 and D §1 combined approved invariants with proposed enforcement/restore details. Their notes now distinguish those levels without removing algorithms or requirements. A's duplicate register points here for status.
- **Historical sources:** existing technical links and dated service claims are retained as research leads, not newly verified platform guarantees. Recheck current official documentation and pricing during PoC/release planning.

U2, U4 and U5 record distinct explicit owner decisions. Only the specified product behaviors and scope directions are approved; numeric thresholds, implementation candidates, licenses and final MVP scope remain open or require PoC.
