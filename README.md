<!-- umbrella-panel-hero -->
<div align="center">

# ☂ Strike Panel

</div>
<!-- /umbrella-panel-hero -->

Компактный стеклянный виджет рабочего стола Windows 10/11 с расписанием пар
[Strike](https://strike.umbrella.su) в фирменном стиле Studio Umbrella.

| | |
|---|---|
| **Зона** | Образование |
| **Статус** | 🟡 В разработке · `v0.4.2` · [CHANGELOG.md](./CHANGELOG.md) |
| **Адрес** | — (локальный виджет; данные с [strike.umbrella.su](https://strike.umbrella.su), релизы — [strike-panel-releases](https://github.com/studio-umbrella/strike-panel-releases/releases/latest)) |
| **Стек** | Tauri v2 · Rust (Win32 / DWM) · WebView2 · HTML/CSS/JS без сборщика |
| **Вход** | — (публичное расписание Strike, без логина) |
| **Наблюдение** | — (не подключён к Umbrella Console; логотип продукта берётся из `/api/v1/public/logos/strike`) |

## Возможности

- **Стекло без тормозов и без «ушей» на углах.** На Windows 11 (build ≥ 22000) —
  Acrylic + `DWMWA_WINDOW_CORNER_PREFERENCE = ROUND`. На Windows 10 системный blur
  нельзя обрезать по скруглённому региону, поэтому там панель рисует плотную матовую
  поверхность (`data-glass="solid"`: тёплый антрацит, SVG-шум, стеклянные оверлеи) и
  обрезается `SetWindowRgn` по радиусу 16 px. `backdrop-filter` на карточках не
  используется.
- **Только на рабочем столе.** Панель появляется, когда активно окно рабочего стола
  (`Progman` / `WorkerW`, трей, Win+D), и скрывается при переходе в любое приложение.
  Показ без кражи фокуса (`SW_SHOWNOACTIVATE`), чтобы Win+D работал штатно.
- **Свой плавный drag & resize.** Перемещение за шапку и изменение размера за любой
  край/угол сделаны Rust-циклом на `SetWindowPos` (без нативного move/size loop и
  «призрачного» заголовка WebView2). Минимум 260×340, размер и позиция сохраняются в
  `%APPDATA%\su.umbrella.strike-panel\window.json`.
- **Магнитное прикрепление.** 9 якорей рабочей области: 4 угла, 4 центра сторон
  (лево/право/верх/низ) и центр экрана, отступ 12 px, порог ~30 px. Панель плавно
  прилипает к якорю (ease-out), после отпускания доводится до точной позиции и
  подсвечивает рамку терракотовым пульсом.
- **Компактный дефолт:** 300×472 px, док у правого края по центру рабочей области.
- **Группа** выбирается прямо в панели (6 групп КГИД/РПО), выбор запоминается.
- **Hero-карточка:** «Идёт сейчас» с прогресс-баром и остатком времени, «Следующая
  пара» с обратным отсчётом/датой, либо «Свободно».
- **День:** список пар с временем, номером пары, предметом, преподавателем,
  аудиторией и типом занятия; прошедшие приглушаются, текущая/следующая подсвечиваются.
- **Неделя:** компактный обзор 7 дней; клик по дню открывает его.
- Навигация по неделям `‹ ›`, полоса дней, автообновление расписания раз в минуту,
  ручное обновление (кнопка, `F5` / `Ctrl+R`), `Esc` отменяет перетаскивание, крестик — выход.
- **Автообновление панели в один клик** из официального зеркала релизов (см. ниже).

## UI и дизайн

Панель собрана на токенах и примитивах **Umbrella ID** (`id.umbrella.su`) /
**umbrella-ui** `v0.3.2`:

- **Палитра:** фон `#1c1917` / `#161412`, карточки `#242220` / `#1b1816`, поповеры
  `#2e2b27`, текст `#d9d0c5`, muted `#b5a48f`, акцент `--brand #d4785a`,
  `--brand-text #e8957c`, success `#3fb583`, warning `#f2a93c`,
  destructive `#ee5a76`, info `#8fb3ea`.
- **Шрифты:** Inter (400–700) и JetBrains Mono (400–700) — woff2 с кириллицей и
  латиницей вшиты локально в `src/fonts/`, без CDN.
- **Примитивы Umbrella ID:** карточки `rounded-2xl border-white/[0.08]` с
  `inset`-подсветкой и мягкой тенью; инпуты/селекты `rounded-xl bg-[#13110f]/90`;
  primary-кнопка `bg-brand text-[#171412] rounded-xl`; ghost/icon-кнопки
  `rounded-lg hover:bg-white/[0.07]`; сегмент-контрол со скользящим thumb
  (`rounded-xl bg-[#13110f]/85` + `bg-white/[0.11]`); поповер `rounded-2xl
  bg-[#1b1816]/96` с `surface-floating` и анимацией `select-in`; бейджи-пилюли
  `rounded-full border-brand/25 bg-brand/10`; фокус-ринги `ring-brand/55`;
  easing `cubic-bezier(0.22, 1, 0.36, 1)` и `cubic-bezier(0.16, 1, 0.3, 1)`.
- **Иконки — как в Umbrella Console:** lucide `v1.0.0` (ровно та же версия, что
  `lucide-vue-next@1.0.0` в `umbrella-console/frontend/pnpm-lock.yaml`):
  `refresh-cw`, `x`, `chevron-down`, `chevron-left`, `chevron-right`, `clock`,
  `map-pin`, `calendar-days`, `triangle-alert`, `check`. В шапке — нативный
  **BrandMark** Studio Umbrella (зонт с сеткой 2×2) из
  `umbrella-console/frontend/src/components/BrandMark.vue`, отрисованный в тайле
  `bg-brand` по правилам `umbrella-ui` (`AppSidebar`). Иконки генерируются в
  `src/icons.js` скриптом `scripts/sync-icons.mjs` (`npm run icons`) и работают без
  сборщика: `window.umbrellaIcon("clock", 13)` / `window.umbrellaBrandMark(16)`.
- Токены продублированы в `src/styles.css` (панель не тянет Tailwind/Vue, чтобы
  оставаться лёгкой и без сборщика).

## Автообновление

Канал обновлений — **GitHub Releases** публичного зеркала
[`studio-umbrella/strike-panel-releases`](https://github.com/studio-umbrella/strike-panel-releases)
(та же схема, что у Umbrella Island: приватный исходный репозиторий + публичное
`*-releases` зеркало; Console пока не хостит релизные артефакты, поэтому выбран
GitHub Releases, а не Console).

- **Манифест:** `https://raw.githubusercontent.com/studio-umbrella/strike-panel-releases/release/release/latest.json`
  (фолбэк — `release/latest.json` и GitHub API `releases/latest`):
  ```json
  {
    "version": "0.4.0",
    "downloadUrl": "https://github.com/studio-umbrella/strike-panel-releases/releases/download/v0.4.0/Strike-Panel.exe",
    "sha256": "…",
    "asset": "Strike-Panel.exe",
    "notes": "Strike Panel v0.4.0 — автосборка ветки release (…)"
  }
  ```
- **Проверка:** при старте (через 1.8 с), раз в 6 часов и при ручном обновлении
  (не чаще раза в 10 минут). Если версия новее — в футере появляется пилюля
  `↑ vX.Y.Z`; клик запускает установку.
- **Установка (`apply_update`):** Rust заново получает манифест, проверяет, что
  ссылка ведёт на официальное зеркало, скачивает exe (≤ 64 МБ) системным
  `curl.exe -L --fail --ssl-no-revoke` (Schannel TLS; rustls из `ureq` на части
  Windows 10 не проходит handshake с `github.com`), проверяет `MZ`-заголовок,
  размер и **SHA-256 из манифеста**, проверяет право записи в папку программы,
  кладёт файл в `%TEMP%\UmbrellaStrikePanel\updates\` и запускает скрытый
  `cmd`-хелпер: тот ждёт завершения текущего PID, подменяет exe (`move /Y`,
  фолбэк `copy /Y`) и перезапускает панель. Этапы пишутся в
  `%TEMP%\UmbrellaStrikePanel\update.log`.
- **Требование:** папка с exe должна быть доступна на запись текущему
  пользователю (портативная установка в `C:\Users\…` / `D:\Apps\…`). Для
  `Program Files` без прав администратора обновление вернёт понятную ошибку.
- **Выпуск релиза:** пуш/мерж в ветку `release` → GitHub Actions
  (`.github/workflows/release.yml`) собирает `Strike-Panel.exe`, считает SHA-256,
  генерирует `latest.json`, создаёт релиз в приватном репозитории и зеркалит
  манифест, README, CHANGELOG и ассеты в `strike-panel-releases` (нужен секрет
  `RELEASE_MIRROR_TOKEN` с правом `Contents: Read & write` на зеркало).

## API Umbrella Console (логотип продукта)

Логотип Strike в шапке подтягивается из публичного API Umbrella Console, а не
хардкодится:

| Назначение | Запрос |
|---|---|
| Статус продуктов | `GET https://console.umbrella.su/api/v1/public/status` → `products[].icon_url` (для Strike: `/api/v1/public/logos/strike?v=<hash>`) |
| Логотип продукта | `GET https://console.umbrella.su/api/v1/public/logos/{slug}?v=<hash>` → изображение (Console отдаёт `image/png`, `image/webp` или `image/jpeg` в зависимости от загруженного файла), `Cache-Control: public, max-age=31536000, immutable`, `ETag: "<hash>"` |

Реализация в Rust (`get_product_logo`): берёт `icon_url` для `slug = strike` из
`/api/v1/public/status` (фолбэк — прямой `/api/v1/public/logos/strike`), скачивает
файл, проверяет `Content-Type: image/*`, определяет реальный формат по magic-байтам
(PNG / WebP / JPEG), ограничивает размер 2 МБ и отдаёт во фронтенд как
`data:image/…;base64,…` с кэшем в памяти на 6 ч.
Пока логотип грузится или если Console недоступна, в шапке показывается нативный
**Umbrella BrandMark**.

## API Strike (публичные эндпоинты)

| Назначение | Запрос |
|---|---|
| Группы | `GET https://strike.umbrella.su/v1/groups` → `{ items: [...] }` |
| Звонки (пары) | `GET https://strike.umbrella.su/v1/timeslots/public` |
| Занятия | `GET https://strike.umbrella.su/v1/lessons?group_id=<uuid>&date_from=<ISO>&date_to=<ISO>` |

Запросы идут из Rust-бэкенда (в API нет CORS-заголовков). Время в ответах — UTC
(`...Z`), панель показывает его в локальном часовом поясе (как сайт Strike).

## Структура

```
umbrella-panel/
├── README.md                # этот паспорт продукта
├── CHANGELOG.md             # Keep a Changelog + SemVer
├── LESSONS_LEARNED.md       # постмортем: косяки и уроки
├── AGENTS.md                # карта проекта для ИИ-агентов
├── package.json             # @tauri-apps/cli для сборки установщика
├── .github/workflows/
│   └── release.yml          # сборка exe, latest.json и зеркалирование релиза
├── scripts/
│   └── sync-icons.mjs       # генерация src/icons.js (lucide 1.0.0 + BrandMark)
├── src/                     # фронтенд без сборщика
│   ├── index.html
│   ├── styles.css           # токены и примитивы Umbrella ID
│   ├── app.js               # логика расписания, группы, недели, сегменты, апдейтер
│   ├── icons.js             # AUTO-GENERATED: lucide 1.0.0 + Umbrella BrandMark
│   └── fonts/               # Inter + JetBrains Mono (woff2, cyr+lat)
└── src-tauri/
    ├── src/main.rs          # команды Strike API, логотип из Umbrella Console,
    │                        # стекло Win10/Win11, watcher рабочего стола,
    │                        # drag/resize, магнитные якоря
    ├── src/updater.rs       # check_update / apply_update (SHA-256, self-replace)
    ├── tauri.conf.json      # окно 300×472, frameless, transparent, alwaysOnTop
    ├── capabilities/        # разрешения Tauri (core + drag)
    ├── icons/               # иконка (зонт на тёмном фоне)
    └── Cargo.toml
```

## Локальный запуск

Требования: Rust (MSVC toolchain), Visual Studio Build Tools (C++ linker),
WebView2 Runtime (есть в Windows 10/11), Node.js — только для CLI-сборки установщика.
Cargo в этом окружении лежит в `%USERPROFILE%\.cargo\bin`.

```powershell
# запустить готовый exe (появится на рабочем столе: Win+D или клик по рабочему столу)
.\src-tauri\target\release\strike-panel.exe

# пересобрать exe (~1–2 мин; перед сборкой закрыть запущенный процесс)
Stop-Process -Name strike-panel -Force -ErrorAction SilentlyContinue
$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"
cd src-tauri
cargo build --release

# собрать NSIS-установщик (опционально)
cd ..
npm install
npm run build
```

## Деплой и автозапуск

Отдельного сервера у виджета нет — это локальное приложение. Для профиля `Student`
в образе Umbrella OS положи exe в папку, доступную на запись (например,
`C:\ProgramData\UmbrellaOS\Panel\` или `C:\Users\Public\UmbrellaOS\Panel\`), чтобы
работало автообновление, и создай ярлык в автозагрузке:

```powershell
$exe = 'C:\ProgramData\UmbrellaOS\Panel\Strike-Panel.exe'
$lnk = Join-Path $env:APPDATA 'Microsoft\Windows\Start Menu\Programs\Startup\Strike Panel.lnk'
$sh = New-Object -ComObject WScript.Shell
$s = $sh.CreateShortcut($lnk); $s.TargetPath = $exe; $s.Save()
```

## Документация

- [`CHANGELOG.md`](./CHANGELOG.md) — история версий (Keep a Changelog + SemVer).
- [`LESSONS_LEARNED.md`](./LESSONS_LEARNED.md) — постмортем: косяки, причины,
  исправления и чек-лист на будущие проекты (Win10 Acrylic, углы/регион, ghost
  titlebar WebView2, драг/ресайз, сохранение геометрии и т.д.).
- [`AGENTS.md`](./AGENTS.md) — краткая карта проекта и правила сборки для агентов.

---

<div align="center">
  <sub><b>☂ STUDIO UMBRELLA</b> &nbsp;·&nbsp; DESIGNED FOR CLARITY. ENGINEERED TO ENDURE.</sub>
</div>
