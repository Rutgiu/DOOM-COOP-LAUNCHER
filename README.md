# DOOM CO-OP LAUNCHER

**Zandronum CO-OP Launcher**

**EN:** An independent launcher designed to make multiplayer gaming across supported DOOM games easier and more convenient. Host or join CO-OP sessions, configure game files, manage modifications, and play with friends.

**RU:** Независимый лаунчер, созданный для удобной многопользовательской игры в поддерживаемые игры серии DOOM. Создавайте собственные CO-OP-серверы, подключайтесь к другим игрокам, настраивайте игровые файлы, управляйте модификациями и играйте с друзьями.

---

## Current Version / Текущая версия

**v0.2.0 — Pre-Alpha**

**EN:** DOOM CO-OP LAUNCHER is currently in active development. Features may change, and bugs or unexpected behavior may occur.

**RU:** DOOM CO-OP LAUNCHER находится на стадии активной разработки. Функции могут изменяться, возможны ошибки и нестабильная работа.

---

## Supported Games / Поддерживаемые игры

**EN:** DOOM CO-OP LAUNCHER is designed to support games and IWAD files compatible with the Zandronum engine.

**RU:** DOOM CO-OP LAUNCHER предназначен для поддержки игр и IWAD-файлов, совместимых с движком Zandronum.

### Supported IWADs / Поддерживаемые IWAD

Examples of supported games include / Примеры поддерживаемых игр:

- **DOOM** — Ultimate DOOM (`DOOM.WAD`)
- **DOOM II: Hell on Earth** (`DOOM2.WAD`)
- **Final DOOM: TNT — Evilution** (`TNT.WAD`)
- **Final DOOM: The Plutonia Experiment** (`PLUTONIA.WAD`)
- Other compatible IWAD-based games and projects.

**EN:** Actual compatibility depends on the selected Zandronum version, game resources, and modifications.

**RU:** Фактическая совместимость зависит от выбранной версии Zandronum, игровых ресурсов и используемых модификаций.

**EN:** The launcher does not include copyrighted game files. Users must provide their own legally obtained IWAD files.

**RU:** Лаунчер не распространяет игровые файлы, защищённые авторским правом. Пользователи должны самостоятельно предоставить собственные законно полученные IWAD-файлы.

---

## Zandronum Engine Compatibility / Совместимость с Zandronum

**EN:** DOOM CO-OP LAUNCHER is designed to support multiple Zandronum engine versions, allowing users to select the most suitable version for their game configuration.

**RU:** DOOM CO-OP LAUNCHER разрабатывается с поддержкой нескольких версий движка Zandronum, позволяя выбирать наиболее подходящую версию для конкретной игровой конфигурации.

### Engine Versions / Версии движка

| Engine / Движок | Version / Версия | Intended Usage / Назначение |
|---|---|---|
| Latest | `3.2.1` Build `250804-2140` | Vanilla DOOM / Игра без модов |
| Legacy | `2.1.2-r150718-1029M` | Legacy compatibility / Совместимость со старыми конфигурациями |
| Recommended for Mods | `3.0-alpha-r1704164-710` | Modded gameplay / Игра с модификациями |

### Recommended Engine for Mods / Рекомендуемый движок для модов

**Zandronum 3.0-alpha-r1704164-710**

**EN:** This particular build has been successfully tested with a modded DOOM configuration and multiplayer gameplay. It demonstrated good compatibility with the tested modifications and correctly played music included in mods.

Some mod combinations may behave differently across Zandronum versions. A newer engine version is not necessarily the best choice for every modded setup.

**RU:** Эта конкретная сборка успешно протестирована с модифицированной конфигурацией DOOM и в сетевой игре. Она показала хорошую совместимость с проверенными модификациями и корректно воспроизводила музыку, включённую в моды.

Некоторые комбинации модификаций могут вести себя по-разному в различных версиях Zandronum. Более новая версия движка не всегда является лучшим выбором для модифицированной сборки.

### Smart Engine Manager / Умный выбор движка

**Planned Feature / Запланированная функция**

**EN:** DOOM CO-OP LAUNCHER is planned to include an automatic engine selection system.

**RU:** В DOOM CO-OP LAUNCHER планируется внедрение системы автоматического выбора версии движка.

Planned behavior / Планируемая логика:

- **With modifications:** Automatically select Zandronum 3.0 Alpha.
- **Without modifications:** Automatically select Zandronum 3.2.1.
- **Legacy compatibility:** Allow manual selection of Zandronum 2.1.2.
- **Manual override:** Allow users to select any available engine version.
- **Server compatibility:** Consider server engine compatibility when joining multiplayer sessions.

- **С модификациями:** автоматически выбирать Zandronum 3.0 Alpha.
- **Без модификаций:** автоматически выбирать Zandronum 3.2.1.
-
