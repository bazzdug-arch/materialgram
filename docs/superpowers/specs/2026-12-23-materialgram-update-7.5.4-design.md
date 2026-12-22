# materialgram fork: обновление до Telegram Desktop 7.5.4 и релиз v7.5.4.1

Дата: 2026-12-23
Статус: согласованный дизайн (до написания плана реализации)

## Цель

Обновить форк `bazzdug-arch/materialgram` (сейчас: materialgram 7.3.1.1 на базе Telegram
Desktop 7.3.1) до Telegram Desktop **7.5.4**, собрать и опубликовать в форке собственный
Windows-релиз **`v7.5.4.1`**.

## Текущее состояние (проверено 2026-12-23)

### Репозиторий форка

- `bazzdug-arch/materialgram` — форк `kukuruzka165/materialgram` (который сам форк
  `telegramdesktop/tdesktop`). `fork: true`, `default_branch: main`.
- Ветка `main` = `3ef12252` (2026-11-14 04:37 UTC, «media preload + enhances»), идентична
  `kukuruzka165/materialgram:main` (GitHub compare: `identical`, ahead 0 / behind 0).
- Тегов и релизов в форке нет вообще (`git ls-remote --tags` пуст, Releases API пуст).
- `Telegram/SourceFiles/core/version.h`: `AppName = "materialgram"`,
  `AppFile = "materialgram"`, `AppVersion = 501000023`, `AppVersionStr = "7.3.1.1"`.
- `Telegram/build/version`: `AppVersion 501000023`, `AppVersionStrMajor 7.3`,
  `AppVersionStrSmall 7.3.1.1`, `AppVersionStr 7.3.1.1`, `BetaChannel 0`,
  `AlphaVersion 0`, `AppVersionOriginal 7.3.1.1`.
- Секретов в форке нет (`gh secret list` пуст). У аккаунта `bazzdug-arch` права admin на форк;
  `gh` токен имеет scope `repo`, `workflow`.
- Actions: `enabled: true`, `allowed_actions: all`; при этом
  `repos/.../actions/workflows` возвращает `total_count: 0`, а запрос workflow `win.yml` — 404
  (в форке ещё не было запусков/пушей, workflows не зарегистрированы GitHub).

### Апстримы

- `kukuruzka165/materialgram`: последний релиз **v7.3.1.1** (2026-10-16 22:04 UTC),
  ассеты `win64_materialgram_v7.3.1.1.zip`, `materialgram-v7.3.1.1.tar.zst`,
  `applesilicon_materialgram_v7.3.1.1_untested.zip`. После релиза были только коммиты
  до 2026-11-14, версия не поднималась.
- Последний merge апстрима в materialgram: `2ca18f85` (2026-10-15) —
  `Merge remote-tracking branch 'upstream/dev'`; родители `d31cdec1` (materialgram,
  2026-07-25) и `c317da96` (tdesktop, 2026-10-14).
- `telegramdesktop/tdesktop`: актуальный релиз **v7.5.4** (2026-12-22 10:12 UTC).
  Ветка `dev` указывает на `be80088b` («Version 7.5.4.»), совпадает с тегом `v7.5.4`.
  `compare/v7.3.1...v7.5.4`: 2803 коммита, после 7.3.1 вышло 17 релизов (7.3.2 … 7.5.4).

### Пробный merge (в временном клоне, не в рабочем репозитории)

Merge `be80088b` в `main` форка даёт **49 конфликтных путей**:

- 44 `UU`:
  - 40 текстовых файлов, **70 конфликтных хунков**:
    - `.github/workflows/linux.yml` (2), `mac.yml` (2), `win.yml` (5);
    - `README.md`, `changelog.txt`, `docs/building-win-x64.md`;
    - `Telegram/Resources/qrc/telegram/telegram.qrc`;
    - `Telegram/Resources/winrc/Telegram.rc` (2), `Updater.rc` (2);
    - `Telegram/Resources/icons/info/edit/links_subscription.svg`;
    - `Telegram/SourceFiles/chat_helpers/chat_helpers.style`;
    - `Telegram/SourceFiles/core/sandbox.cpp`, `update_checker.cpp`, `version.h`;
    - `Telegram/SourceFiles/history/history_inner_widget.cpp` (3), `history_widget.cpp` (5);
    - `Telegram/SourceFiles/history/view/controls/history_view_bottom_controls.cpp` (5),
      `history_view_compose_controls.cpp` (2);
    - `Telegram/SourceFiles/history/view/history_view_contact_status.cpp` (6),
      `history_view_list_widget.cpp` (2), `history_view_pinned_section.cpp`;
    - `Telegram/SourceFiles/history/view/media/history_view_document.cpp`,
      `history_view_game.cpp` (2), `history_view_invoice.cpp`, `history_view_poll.cpp`;
    - `Telegram/SourceFiles/info/profile/info_profile_actions.cpp`;
    - `Telegram/SourceFiles/intro/intro_start.cpp`;
    - `Telegram/SourceFiles/media/audio/media_audio_capture.cpp`,
      `media/player/media_player_dropdown.cpp`;
    - `Telegram/SourceFiles/menu/menu_send.cpp`, `menu_send.h`, `menu_send_details.h`;
    - `Telegram/SourceFiles/platform/mac/global_menu_mac.mm` (6);
    - `Telegram/SourceFiles/window/main_window.cpp`, `window_restore_shell.cpp`,
      `window_saved_windows.cpp`, `window/themes/window_themes_embedded.cpp`;
    - `Telegram/build/prepare/linux.sh`, `prepare.py`, `Telegram/build/version`;
  - 3 бинарные иконки: `Telegram/Resources/icons/menu/sticker_add.png`,
    `sticker_add@2x.png`, `sticker_add@3x.png`;
  - submodule `Telegram/lib_ui`.
- 5 `DU` (удалены в materialgram, изменены в tdesktop): `.github/workflows/canary-bot-api.yml`,
  `canary.yml`, `docker.yml`, `mac_packaged.yml`, `snap.yml`.

Характер конфликтов C++ понятен: materialgram убирает uppercase (`tr::upper`,
`Ui::Text::Upper`), меняет стили/иконки/темы/заголовки окон; tdesktop 7.5.4 добавил новые
фичи и рефакторинги (AI compose, reply-to-forward, media preload, `windowTitleContent` и т.д.).

### `lib_ui`

- В materialgram `.gitmodules`: `Telegram/lib_ui` → `https://github.com/KUKURUZKA165/lib_ui.git`
  (форк `desktop-app/lib_ui`).
- Текущий gitlink: `aa124176` («Delete style_core_custom_font.cpp», 2026-11-13) =
  upstream `594e99d4` (2026-10-15) + materialgram-коммиты (ripple effect, `side_bar_button.cpp`,
  удалённые OpenSans-шрифты).
- tdesktop v7.5.4 использует `606f5420` (2026-12-21, «Let a caller reuse text line layouts
  between paints»).
- Пробный merge `606f5420` в `KUKURUZKA165/lib_ui` даёт **6 конфликтов**:
  - `fonts/OpenSans-Italic.ttf`, `OpenSans-Regular.ttf`, `OpenSans-SemiBold.ttf`,
    `OpenSans-SemiBoldItalic.ttf` (modify/delete — materialgram их удалил);
  - `ui/widgets/buttons.cpp`;
  - `ui/widgets/side_bar_button.cpp`.

### CI и сборка

- `win.yml` materialgram: триггеры `push: tags: ['*']` и `workflow_dispatch`; `runs-on: windows-latest`;
  матрица `arch: [x64]`; `CMAKE_CONFIGURATION_TYPES=MinSizeRel`; артефакт называется
  `materialgram x64` и содержит `materialgram.exe` + `Updater.exe` в корне;
  использует `secrets.API_ID` / `secrets.API_HASH` (`-D TDESKTOP_API_ID=... -D TDESKTOP_API_HASH=...`).
- `linux.yml` и `mac.yml` materialgram тоже имеют триггер `push: tags: ['*']`
  (linux ещё заливает ассет в Release через `secrets.PAT` и делает repository-dispatch в
  `materialgram/materialgram-bin` через `secrets.OKsPAT`).
- По истории апстрима первый Windows-билд без кэша идёт ~206 минут (run `39065427361`,
  workflow_dispatch на `main`, success).
- Релизный ассет апстрима `win64_materialgram_v7.3.1.1.zip` (78 783 941 байт) содержит
  ровно `materialgram.exe` (236 291 584 байт) и `Updater.exe` (169 472 байт) в корне.
- Тестовые API-креды tdesktop (из `docs/api_credentials.md`): `api_id = 17349`,
  `api_hash = 344583e45741c457fe1862106095a5eb`. Документ предупреждает, что они
  «very limited by the Telegram API server» и при деплое приложения возможны internal server
  errors при входе.

## Рассмотренные подходы

1. **Merge `tdesktop/dev` (v7.5.4) в форк на отдельной ветке, сборка через Actions, релиз
   (выбран).** Продолжает схему, по которой поддерживается сам materialgram (merge `upstream/dev`).
   Сохраняет историю и возможность будущих merge'ей. Конфликты уже оценены: 49 путей + 6 в `lib_ui`.
2. **Rebase дельты materialgram одним коммитом поверх tdesktop v7.5.4.** Те же или худшие
   конфликты, теряется история коммитов materialgram, будущие merge'и с апстримом materialgram
   усложняются. Отклонён.
3. **Не обновлять код, собрать 7.3.1.1 как есть.** Не решает задачу «обновить»; возможен только
   как отдельная проверка пайплайна. В основной дизайн не входит.

## Дизайн (подход 1)

### 1. Рабочее пространство и ветки

- Локальный клон форка: `D:\Git\materialgram`, `origin =
  https://github.com/bazzdug-arch/materialgram.git`.
- Remote `tdesktop = https://github.com/telegramdesktop/tdesktop.git`.
- По протоколу `D:\Git\AGENTS.md`:
  - `main` остаётся чистым (не коммитим в него напрямую);
  - работа в ветке **`feat/update-7.5.4`**;
  - worktree: `D:\Git\materialgram\.worktree\feat-update-7.5.4`.
- Все правки кода, версии, submodule и спека делаются в worktree на ветке `feat/update-7.5.4`.

### 2. Merge tdesktop v7.5.4 и правила разрешения конфликтов

В worktree:

```
git fetch tdesktop dev
git merge be80088b699f1e9e3f1a1c1f9cc7302d97978441
```

(этот же коммит — тег `v7.5.4`; merge обязан быть merge-коммитом, не fast-forward).

Правила разрешения:

- **`.github/workflows/*`**:
  - `win.yml`: оставляем структуру materialgram — триггеры `push: tags: ['*']` +
    `workflow_dispatch`, `windows-latest`, `arch: [x64]`, `MinSizeRel`, артефакт
    `materialgram x64` (`materialgram.exe` + `Updater.exe`), загрузка артефакта.
  - `linux.yml`, `mac.yml`: оставляем файлы materialgram (сборки Linux/macOS в этом релизе не
    делаем), но меняем триггеры на `workflow_dispatch`-only (убираем `push: tags`), чтобы пуш тега
    `v7.5.4.1` не запускал лишние и заведомо не готовые сборки.
  - 5 файлов workflow, удалённых materialgram (`canary-bot-api.yml`, `canary.yml`, `docker.yml`,
    `mac_packaged.yml`, `snap.yml`), остаются удалёнными (`git rm`).
- **Ресурсы, иконки, стили**: оставляем materialgram-версии (material-иконки, темы Google Day/Dark,
  шрифты). `Telegram/Resources/qrc/telegram/telegram.qrc` — аккуратный merge: добавить новые
  ресурсы из 7.5.4, сохранить удаления/добавления materialgram. Бинарные `sticker_add*.png`
  (3 файла) — materialgram-версии.
  `Telegram/Resources/icons/info/edit/links_subscription.svg` — materialgram-версия.
- **Версия/брендинг**: `Telegram/SourceFiles/core/version.h`,
  `Telegram/build/version`, `Telegram/Resources/winrc/Telegram.rc`,
  `Telegram/Resources/winrc/Updater.rc` — значения версии `7.5.4.1`, брендинг materialgram
  (см. раздел «Версия»).
- **C++ конфликты**: сохраняем все правки materialgram и переносим на них новую логику/API из
  7.5.4. Принцип: где tdesktop изменил код (новый API, фича, рефакторинг) — берём новую версию
  tdesktop и заново применяем намерение materialgram (например, убрать `tr::upper` /
  `Ui::Text::Upper`, заменить `"Telegram"` на `"materialgram"`, вернуть material-значения).
  Файлы:
  `chat_helpers.style`, `sandbox.cpp`, `update_checker.cpp`, `history_inner_widget.cpp`,
  `history_widget.cpp`, `history_view_bottom_controls.cpp`, `history_view_compose_controls.cpp`,
  `history_view_contact_status.cpp`, `history_view_list_widget.cpp`,
  `history_view_pinned_section.cpp`, `history_view_document.cpp`, `history_view_game.cpp`,
  `history_view_invoice.cpp`, `history_view_poll.cpp`, `info_profile_actions.cpp`,
  `intro_start.cpp`, `media_audio_capture.cpp`, `media_player_dropdown.cpp`, `menu_send.cpp`,
  `menu_send.h`, `menu_send_details.h`, `platform/mac/global_menu_mac.mm`, `main_window.cpp`,
  `window_themes_embedded.cpp`, `window_restore_shell.cpp`, `window_saved_windows.cpp`.
  В частности:
  - **AI-меню (`menu_send*`, `history_widget.cpp`, `history_view_compose_controls.cpp`)**:
    в tdesktop 7.5.4 появилась собственная реализация AI-действия в меню отправки
    (`SendMenu::AiComposeState`, `_aiRewrite = createAiRewrite()`, `handleMenuAction`,
    `menuState`) поверх того же `ActionType::AiCompose`, которое materialgram добавил в 7.3.1.
    Принимаем upstream-реализацию (поле `aiCompose`, `replyToForward`, `silentByDefault`;
    блоки меню, `setupSendMenu` без `withAiCompose`, `sendButtonMenuDetails`); materialgram-дубль
    `aiComposeAllowed`/`withAiCompose` удаляем. Materialgram-поведение «кнопка AI в поле скрыта,
    AI доступен из меню отправки» сохраняется: остаётся `updateAiButtonVisibility` с
    `hidden = true` в обоих файлах, а upstream-пункт меню при `AiComposeState::Available`
    вызывает `showAiComposeBox()`;
  - `history_widget.cpp` / `history_view_bottom_controls.cpp`: для join/mute кнопок взять
    upstream-вызовы `UpdateJoinBarButton` / `UpdateMuteBarButton`, но в новом файле
    `history/view/controls/history_view_channel_bar.cpp` убрать все `tr::upper` (9 штук),
    чтобы сохранить materialgram-стиль без uppercase;
  - `history_inner_widget.cpp` / `history_view_list_widget.cpp`: сохранить materialgram
    media-preload (`MediaPreloader`, `PreloadMedia`, `EnumerateMedia`, `PreloadUserpics`,
    `kPreloadScreens`, `kPreloadThrottle`), адаптировав к рефакторингу 7.5.4; в
    `history_inner_widget.cpp` сохранить лимит `selectedState.count <= 100` и
    `kMaxSelectedItemsBig = 10000`;
  - `window_saved_windows.cpp`, `window_restore_shell.cpp`, `main_window.cpp`: взять
    upstream-логику `windowTitleContent`/`setDialogTitle`, но с дефолтным именем `"materialgram"`
    вместо `"Telegram"`;
  - `window_themes_embedded.cpp`: сохранить базовые файлы materialgram
    (`Google Day.tdesktop-theme`, `Google Dark.tdesktop-theme`); `kMaxAccentColors` взять из
    upstream (`4` — по коду это предел числа сериализуемых accent-цветов для 4 значений
    `EmbeddedType`, materialgram-темы его не ломают);
  - `info_profile_actions.cpp`: взять upstream-рефакторинг `phoneLine`, но сохранить
    materialgram-guard `if (!user->isSelf())` вокруг строки телефона и убрать обращение к
    `phoneLine` из upstream-блока QR-кнопки для self (для self используется ветка
    `UsernamesValue`);
  - `update_checker.cpp`: взять upstream-код (включая отключение HTTP/2);
  - `platform/mac/global_menu_mac.mm`: взять upstream-структуру меню (Qt translate, заголовки
    File/Edit/Window, Preferences), сохранив брендинг `materialgram` и обработку `_about`;
  - **`Painter` → `QPainter`**: в lib_ui 606f5420 класс `Painter` удалён, tdesktop 7.5.4
    перевёл все использования на `QPainter`. После merge не должно остаться ни одного
    использования класса `Painter` (кроме комментариев и `PainterHighQualityEnabler`); известное
    место после auto-merge — `Telegram/SourceFiles/boxes/peer_list_controllers.cpp`
    (`Painter &p,` → `QPainter &p,`). Исключение — конфликт в `history_view_game.cpp`:
    использовать `Ui::DrawTextLeft(p, ...)`.
- **`Telegram/build/prepare/prepare.py`**: взять изменения 7.5.4; конфликтный блок `dump_syms`
  (который materialgram удалил) оставить удалённым.
- **`Telegram/build/prepare/linux.sh`**: оставить версию materialgram (poetry `gen_dockerfile`,
  образ `materialgram:centos_env`), т.к. Linux-сборка в релиз не входит и не должна ломаться от
  смены способа генерации Dockerfile; убедиться, что `Telegram/build/docker/centos_env/Dockerfile`
  и `build.sh` при этом согласованы (конфликтов там нет).
- **`README.md`, `docs/building-win-x64.md`**: оставить materialgram-текст; из 7.5.4 перенести
  только актуальные пояснения по сборке (например, про arm64), не ломая ссылки/пути materialgram.
- **`changelog.txt`**: сверху новая секция `7.5.4.1 (23.12.26)` с «Official changelog:» и
  записями апстрима 7.5.4 → 7.3.2, ниже — существующие записи materialgram (начиная с 7.3.1.1).

Проверка разрешения конфликтов:

- в рабочем дереве нет маркеров `<<<<<<<`, `=======`, `>>>>>>>`;
- `git diff --stat tdesktop/dev` показывает только осмысленную дельту materialgram;
- каждый разрешённый C++ файл сверяется с обеими сторонами (`git show :2:<file>` /
  `git show :3:<file>`), чтобы ни одна ветка кода не потерялась.

### 3. `lib_ui` submodule

- Создать форк: `KUKURUZKA165/lib_ui` → `bazzdug-arch/lib_ui` (публичный).
- В локальной копии форка `bazzdug-arch/lib_ui` сделать merge `desktop-app/lib_ui` в коммит
  `606f5420` (gitlink из tdesktop v7.5.4), разрешить 6 конфликтов:
  - `fonts/OpenSans-*.ttf` — оставить удалёнными (materialgram использует Google Sans/Vazirmatn);
  - `ui/widgets/buttons.cpp` — объединить material ripple effect и upstream-изменения;
  - `ui/widgets/side_bar_button.cpp` — объединить правку materialgram и upstream.
- Push результата в `bazzdug-arch/lib_ui` (`master`).
- В materialgram (ветка `feat/update-7.5.4`):
  - `.gitmodules`: `url = https://github.com/bazzdug-arch/lib_ui.git`;
  - gitlink `Telegram/lib_ui` → коммит merge-результата в `bazzdug-arch/lib_ui`.
- При сборке `actions/checkout@v7` с `submodules: recursive` подтянет `lib_ui` из нового URL.

### 4. Версия

Итоговая версия: **`7.5.4.1`** (схема materialgram: версия tdesktop + `.1`), тег **`v7.5.4.1`**.

Изменения:

| Файл | Значения |
|---|---|
| `Telegram/SourceFiles/core/version.h` | `AppName = "materialgram"`, `AppFile = "materialgram"`, `AppVersion = 501000024` (было 501000023), `AppVersionStr = "7.5.4.1"` |
| `Telegram/build/version` | `AppVersion 501000024`, `AppVersionStrMajor 7.5`, `AppVersionStrSmall 7.5.4.1`, `AppVersionStr 7.5.4.1`, `BetaChannel 0`, `AlphaVersion 0`, `AppVersionOriginal 7.5.4.1` |
| `Telegram/Resources/winrc/Telegram.rc` | `FILEVERSION 7,5,4,1`, `PRODUCTVERSION 7,5,4,1`, `FileVersion`/`ProductVersion` = `"7.5.4.1"`, `CompanyName "kukuruzka"`, `ProductName "materialgram"`, `FileDescription "materialgram"`, `LegalCopyright "github.com/kukuruzka165/materialgram"` |
| `Telegram/Resources/winrc/Updater.rc` | то же для `materialgram Updater` |

### 5. CI и секреты

- В `bazzdug-arch/materialgram` добавить secrets:
  - `API_ID` = `17349`
  - `API_HASH` = `344583e45741c457fe1862106095a5eb`
  (тестовые креды tdesktop из `docs/api_credentials.md`).
- `win.yml` (ветка `feat/update-7.5.4`) запускается через `workflow_dispatch` для проверки
  компиляции.
- Если GitHub не даст запустить workflow (API отдаёт 404 до первого пуша), после пуша ветки
  повторить; при необходимости включить Actions в настройках репозитория.
- Первый билд ожидаемо ~3,5 часа (без кэшей); сборка на теге пойдёт с кэшами и будет быстрее.

### 6. Порядок выпуска

1. Ветка `feat/update-7.5.4` в worktree: merge tdesktop v7.5.4, разрешение конфликтов,
   обновление `lib_ui`, версия `7.5.4.1`, коммит спеки и изменений.
2. Push ветки в `origin`:
   `git push -u origin feat/update-7.5.4`.
3. Секреты:
   `gh secret set API_ID -R bazzdug-arch/materialgram --body 17349`,
   `gh secret set API_HASH -R bazzdug-arch/materialgram --body 344583e45741c457fe1862106095a5eb`.
4. Тест-билд ветки:
   `gh workflow run win.yml -R bazzdug-arch/materialgram --ref feat/update-7.5.4`,
   ожидание завершения, разбор лога при ошибке, повтор до success.
5. После success: merge `feat/update-7.5.4` → `main` форка, push `main`.
6. Тег и пуш: `git tag v7.5.4.1` на merge-коммите, `git push origin v7.5.4.1` —
   запускается `win.yml` на теге (триггер `push: tags: ['*']`).
7. Дождаться успешного завершения сборки на теге, скачать артефакт `materialgram x64`
   (zip с `materialgram.exe` + `Updater.exe` в корне).
8. Переименовать/сохранить как `win64_materialgram_v7.5.4.1.zip` (состав и формат — как у
   апстрима в `win64_materialgram_v7.3.1.1.zip`), создать релиз:
   `gh release create v7.5.4.1 -R bazzdug-arch/materialgram --title v7.5.4.1 --notes <notes> win64_materialgram_v7.5.4.1.zip`.
   Notes: «Official changelog:» + записи 7.5.4 → 7.3.2 из апстрима, плюс пометка, что это
   materialgram 7.5.4.1 из форка `bazzdug-arch/materialgram`.
9. Временные файлы/клоны в `C:\Temp\opencode` (probe, upstream zip) удалить.

### 7. Проверка и критерии готовности

- В worktree `feat/update-7.5.4` нет конфликтных маркеров и незакоммиченных изменений;
  `git status -sb` чистый.
- Merge-коммит с двумя родителями: вершина ветки `feat/update-7.5.4` (наследник `3ef12252`) и
  `be80088b` (tdesktop v7.5.4).
- `.gitmodules` указывает на `bazzdug-arch/lib_ui`, gitlink `Telegram/lib_ui` — на merge-коммит
  `lib_ui` с upstream `606f5420` внутри; форк `lib_ui` доступен публично.
- Версия в коде и ресурсах — `7.5.4.1`, `AppVersion = 501000024`.
- `win.yml` на ветке `feat/update-7.5.4` завершается success; артефакт `materialgram x64`
  содержит `materialgram.exe` и `Updater.exe`.
- `main` форка = merge-коммит с обновлением; тег `v7.5.4.1` указывает на него.
- GitHub Release `v7.5.4.1` опубликован (не prerelease), с ассетом
  `win64_materialgram_v7.5.4.1.zip`, внутри которого `materialgram.exe` и `Updater.exe` в корне.
- Smoke-тест на этой машине: распаковать скачанный из релиза zip в отдельный каталог, запустить
  `materialgram.exe` с отдельным `-workdir`, убедиться, что приложение стартует, не падает
  сразу, показывает версию `7.5.4.1` и material-оформление (иконки/тема), заголовок окна
  `materialgram`.
- Ручная проверка materialgram-фич, затронутых конфликтами: отсутствие uppercase в кнопках,
  медиа-прелоад при скролле чатов, меню отправки, заголовки окон/сохранённые окна, темы.

### 8. Риски и ограничения

- **Тестовые API-креды** (`17349` / `344583...`) официально «very limited by the Telegram API
  server»; вход может падать с internal server error. Если это произойдёт — потребуется
  зарегистрировать свои `api_id`/`api_hash` на my.telegram.org, заменить secrets и пересобрать
  (~1–3,5 ч, т.к. креды вкомпилированы в билд).
- **Рантайм-баги**: компиляция не ловит ошибки ручного merge; полный тест UI в браузере/UI
  невозможен автоматически. Приемка ограничена smoke-тестом + ручной проверкой пользователем.
- **Длительность сборки**: первый билд без кэша ~3,5 ч; итерации при ошибках компиляции
  медленные (но публичный репозиторий — минуты Actions бесплатны).
- **Регистрация workflows**: до первого пуша API отдаёт 404 на workflows форка; возможна
  необходимость включить Actions в настройках.
- **Будущие обновления**: если апстрим materialgram позже выпустит свой 7.5.4.1, merge с ним
  будет отдельной задачей; на этот релиз не влияет.

### 9. Вне рамок

- Сборки Linux и macOS (включая Flathub и AUR), релиз в `materialgram/materialgram-bin`.
- Регистрация собственных API-кредов у Telegram.
- Синхронизация с будущими релизами `kukuruzka165/materialgram` после этого релиза.
