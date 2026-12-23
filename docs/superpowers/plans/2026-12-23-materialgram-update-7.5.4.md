# materialgram 7.5.4.1 Update Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Поднять форк `bazzdug-arch/materialgram` с materialgram 7.3.1.1 (Telegram Desktop 7.3.1) до Telegram Desktop 7.5.4 и опубликовать Windows-релиз `v7.5.4.1`.

**Architecture:** Merge `telegramdesktop/tdesktop` `dev` (= tag `v7.5.4`, `be80088b`) в ветку `feat/update-7.5.4` поверх `main` форка; конфликты разрешаются в пользу materialgram-кастомизаций (material-иконки/темы, отсутствие uppercase, скрытая AI-кнопка, media-preload) с переносом новых API 7.5.4; форк `lib_ui` (`bazzdug-arch/lib_ui`) обновляется merge'ом upstream-коммита `606f5420`; версия поднимается до `7.5.4.1` (`AppVersion 501000024`); сборка Windows через GitHub Actions `win.yml`; публикация артефакта в GitHub Release.

**Tech Stack:** Git 2.52, GitHub Actions (`win.yml`), `gh` CLI 2.92, C++/Qt (tdesktop 7.5.4), PowerShell 5.1 на Windows.

## Global Constraints

- Локальный клон: `D:\Git\materialgram` (origin `https://github.com/bazzdug-arch/materialgram.git`), ветка `feat/update-7.5.4`, worktree `D:\Git\materialgram\.worktree\feat-update-7.5.4`. `main` не изменять до зелёной тестовой сборки ветки.
- База апстрима: `be80088b699f1e9e3f1a1c1f9cc7302d97978441` (`refs/remotes/tdesktop/dev`, он же тег `v7.5.4`).
- `lib_ui` база: `606f5420a4c305547ad892b9377e0420fc7482c4` (gitlink из tdesktop `v7.5.4`), форк `bazzdug-arch/lib_ui`.
- Целевая версия: `7.5.4.1`, `AppVersion = 501000024`, тег `v7.5.4.1`, релиз `v7.5.4.1`, ассет `win64_materialgram_v7.5.4.1.zip`.
- Только Windows x64: артефакт `materialgram x64` (`MinSizeRel`, внутри `materialgram.exe` + `Updater.exe`). Linux/macOS-сборки на тег не запускаются.
- Секреты форка: `API_ID=17349`, `API_HASH=344583e45741c457fe1862106095a5eb` (тестовые креды tdesktop из `docs/api_credentials.md`).
- Сохранять: брендинг `materialgram` (включая `AppId = "{6354A46F-7CE5-4CF7-A9FA-9A3542AD9A6B}"` и `AppId`/`AppFile`/`AppName`), material-иконки/темы Google Day/Dark, отсутствие uppercase (`tr::upper`, `Ui::Text::Upper`, `.toUpper()`), скрытую AI-кнопку (`updateAiButtonVisibility`: `hidden = true`), media-preload (`MediaPreloader`, `PreloadMedia`, `EnumerateMedia`, `PreloadUserpics`), лимиты выделения (`kMaxSelectedItemsBig = 10000`, `selectedState.count <= 100`).
- После merge не должно оставаться: конфликтных маркеров, класса `Painter` (кроме `QPainter`, `PainterHighQualityEnabler`, `ScopedPainterOpacity` и комментариев), `aiComposeAllowed`, `withAiCompose`.
- Правила из `AGENTS.md` репозитория: текстовые файлы UTF-8 без BOM, на Windows CRLF; без ссылок на номера строк в комментариях; коммиты — короткая строка на английском без `Co-Authored-By`; не использовать `[ai]`-префикс.
- Временные файлы — только в `C:\Temp\opencode\...`; в конце удалить probe/work-каталоги.

## File Structure

- **Fork `bazzdug-arch/lib_ui`** (новый публичный форк `KUKURUZKA165/lib_ui`): `master` = merge upstream `606f5420`; изменяются `ui/widgets/buttons.cpp`, `ui/widgets/side_bar_button.cpp`, удаляются `fonts/OpenSans-*.ttf`.
- **`D:\Git\materialgram\.worktree\feat-update-7.5.4`**:
  - `.gitmodules` — URL `Telegram/lib_ui` → `https://github.com/bazzdug-arch/lib_ui.git`; gitlink `Telegram/lib_ui`.
  - `.github/workflows/win.yml` — остаётся materialgram-версия; `linux.yml`, `mac.yml` — materialgram-версия без `push: tags`; 5 удалённых workflow остаются удалёнными.
  - `Telegram/Resources/qrc/telegram/telegram.qrc` — merge: + 9 diamond resources, без `day-blue`/`night`.
  - `Telegram/Resources/winrc/Telegram.rc`, `Updater.rc` — версия `7,5,4,1` / `"7.5.4.1"`.
  - `Telegram/SourceFiles/core/version.h`, `Telegram/build/version` — `7.5.4.1`, `AppVersion 501000024`.
  - `changelog.txt` — новая верхняя секция `7.5.4.1 (23.12.26)`.
  - C++ конфликты: `chat_helpers/chat_helpers.style`, `core/sandbox.cpp`, `core/update_checker.cpp`, `history/history_inner_widget.cpp`, `history/history_widget.cpp`, `history/history_widget.h`, `history/view/controls/history_view_bottom_controls.cpp`, `history/view/controls/history_view_compose_controls.cpp`, `history/view/controls/history_view_compose_controls.h`, `history/view/history_view_contact_status.cpp`, `history/view/history_view_list_widget.cpp`, `history/view/history_view_pinned_section.cpp`, `history/view/media/history_view_document.cpp`, `history/view/media/history_view_game.cpp`, `history/view/media/history_view_invoice.cpp`, `history/view/media/history_view_poll.cpp`, `info/profile/info_profile_actions.cpp`, `intro/intro_start.cpp`, `media/audio/media_audio_capture.cpp`, `media/player/media_player_dropdown.cpp`, `menu/menu_send.cpp`, `menu/menu_send.h`, `menu/menu_send_details.h`, `platform/mac/global_menu_mac.mm`, `window/main_window.cpp`, `window/themes/window_themes_embedded.cpp`, `window/window_restore_shell.cpp`, `window/window_saved_windows.cpp`.
  - Дополнительные правки в auto-merged файлах: `history/view/controls/history_view_channel_bar.cpp` (убрать 9 `tr::upper`), `boxes/peer_list_controllers.cpp` (`Painter &p` → `QPainter &p`), `platform/linux/main_window_linux.cpp` (брендинг `u"materialgram"_q`).
  - `docs/superpowers/specs/2026-12-23-materialgram-update-7.5.4-design.md` — спека (уже в ветке, коммит `64c55283f`).
  - `docs/superpowers/plans/2026-12-23-materialgram-update-7.5.4.md` — этот план.
- **GitHub Release** `v7.5.4.1` в `bazzdug-arch/materialgram` с ассетом `win64_materialgram_v7.5.4.1.zip`.

---

### Task 1: Форк `lib_ui` и merge upstream `606f5420`

**Files:**
- Create (GitHub): публичный форк `bazzdug-arch/lib_ui`
- Modify (в форке): `ui/widgets/buttons.cpp`, `ui/widgets/side_bar_button.cpp`; удалить `fonts/OpenSans-Italic.ttf`, `fonts/OpenSans-Regular.ttf`, `fonts/OpenSans-SemiBold.ttf`, `fonts/OpenSans-SemiBoldItalic.ttf`

**Interfaces:**
- Consumes: —
- Produces: публичный `https://github.com/bazzdug-arch/lib_ui.git`, ветка `master` = merge-коммит с родителями `aa124176b65ff271e87920e83d7cb71aa8e45e4c` и `606f5420a4c305547ad892b9377e0420fc7482c4`. SHA этого коммита сохраняется в `C:\Temp\opencode\materialgram-work\lib_ui-sha.txt` и используется в Task 2 как gitlink `Telegram/lib_ui`.

- [ ] **Step 1: Создать форк `bazzdug-arch/lib_ui`**

```powershell
gh repo view bazzdug-arch/lib_ui --json name,parent,visibility
```

Если репозитория ещё нет (команда вернула ошибку), создать через API:

```powershell
gh api -X POST repos/KUKURUZKA165/lib_ui/forks
Start-Sleep -Seconds 5
gh repo view bazzdug-arch/lib_ui --json name,parent,visibility
```

Ожидание: `"name":"lib_ui"`, `"parent":{"name":"lib_ui","nameWithOwner":"KUKURUZKA165/lib_ui"}`, `"visibility":"public"`.

- [ ] **Step 2: Клонировать форк и получить upstream**

```powershell
New-Item -ItemType Directory -Force C:\Temp\opencode\materialgram-work | Out-Null
git clone https://github.com/bazzdug-arch/lib_ui.git C:\Temp\opencode\materialgram-work\lib_ui
cd C:\Temp\opencode\materialgram-work\lib_ui
git remote add upstream https://github.com/desktop-app/lib_ui.git
git fetch upstream master
git rev-parse --verify "606f5420a4c305547ad892b9377e0420fc7482c4^{commit}"
```

Ожидание: последняя команда печатает `606f5420a4c305547ad892b9377e0420fc7482c4`.

- [ ] **Step 3: Запустить merge (конфликты известны)**

```powershell
git merge --no-commit --no-ff 606f5420a4c305547ad892b9377e0420fc7482c4
git status --short
```

Ожидание: ровно 6 конфликтных путей:
```
DU fonts/OpenSans-Italic.ttf
DU fonts/OpenSans-Regular.ttf
DU fonts/OpenSans-SemiBold.ttf
DU fonts/OpenSans-SemiBoldItalic.ttf
UU ui/widgets/buttons.cpp
UU ui/widgets/side_bar_button.cpp
```

- [ ] **Step 4: Разрешить конфликт шрифтов (оставить удалёнными)**

```powershell
git rm -f fonts/OpenSans-Italic.ttf fonts/OpenSans-Regular.ttf fonts/OpenSans-SemiBold.ttf fonts/OpenSans-SemiBoldItalic.ttf
```

- [ ] **Step 5: Разрешить `ui/widgets/buttons.cpp`**

В `RoundButton::resizeToText` удалить все конфликтные маркеры и оставить только materialgram-строку (никакого `Text::Upper`/`ToUpper`):

```cpp
	_text.setMarkedText(_st.style, text, kMarkupTextOptions, _context);
```

Остальные auto-merged изменения upstream в файле не трогать.

- [ ] **Step 6: Разрешить `ui/widgets/side_bar_button.cpp`**

В начале `SideBarButton::paintEvent` заменить конфликтный блок на:

```cpp
	auto p = QPainter(this);
	auto hq = PainterHighQualityEnabler(p);
```

(Класс `Painter` удалён в `lib_ui` `606f5420`, поэтому берём `QPainter` из upstream; `PainterHighQualityEnabler` сохраняет materialgram-сглаживание. Materialgram-капсула активной иконки уже auto-merged ниже в `paintEvent`.)

- [ ] **Step 7: Проверить отсутствие маркеров и закоммитить**

```powershell
Select-String -Path C:\Temp\opencode\materialgram-work\lib_ui\ui\widgets\buttons.cpp,C:\Temp\opencode\materialgram-work\lib_ui\ui\widgets\side_bar_button.cpp -Pattern '<<<<<<<|=======|>>>>>>>'
git add ui/widgets/buttons.cpp ui/widgets/side_bar_button.cpp
git commit -m "Merge desktop-app/lib_ui master into lib_ui"
git log -1 --format="%H %P %s"
```

Ожидание: `Select-String` ничего не выводит; `git log` показывает merge-коммит с двумя родителями (`aa124176...` и `606f5420...`).

- [ ] **Step 8: Push и сохранить SHA**

```powershell
git push origin master
git ls-remote origin refs/heads/master
$sha = (git rev-parse HEAD).Trim()
[System.IO.File]::WriteAllText("C:\Temp\opencode\materialgram-work\lib_ui-sha.txt", $sha)
$sha
```

Ожидание: sha в `ls-remote` совпадает с `$sha`; файл `lib_ui-sha.txt` содержит этот sha.

---

### Task 2: Merge tdesktop v7.5.4 в `feat/update-7.5.4` и разрешение всех конфликтов

**Files:**
- Modify: все 49 конфликтных путей из списка ниже, `.gitmodules`, `Telegram/lib_ui`, `Telegram/build/version`, `changelog.txt`, `Telegram/SourceFiles/history/view/controls/history_view_channel_bar.cpp`, `Telegram/SourceFiles/boxes/peer_list_controllers.cpp`, `Telegram/SourceFiles/platform/linux/main_window_linux.cpp`

**Interfaces:**
- Consumes: `lib_ui` merge SHA из `C:\Temp\opencode\materialgram-work\lib_ui-sha.txt` (Task 1).
- Produces: merge-коммит на `feat/update-7.5.4` с родителями `<предыдущая вершина ветки>` и `be80088b699f1e9e3f1a1c1f9cc7302d97978441`; в коде версия `7.5.4.1`, `AppVersion = 501000024`; `Telegram/lib_ui` указывает на форк `bazzdug-arch/lib_ui`.

- [ ] **Step 1: Запустить merge**

```powershell
cd D:\Git\materialgram\.worktree\feat-update-7.5.4
git status -sb
git fetch tdesktop dev
git rev-parse refs/remotes/tdesktop/dev
git merge --no-commit --no-ff refs/remotes/tdesktop/dev
(git diff --name-only --diff-filter=U | Measure-Object).Count
```

Ожидание: `rev-parse` → `be80088b699f1e9e3f1a1c1f9cc7302d97978441`; количество unmerged-путей = `49`.

- [ ] **Step 2: Workflows (5 удалений + 3 файла)**

```powershell
git rm -f .github/workflows/canary-bot-api.yml .github/workflows/canary.yml .github/workflows/docker.yml .github/workflows/mac_packaged.yml .github/workflows/snap.yml
git checkout --ours .github/workflows/win.yml .github/workflows/linux.yml .github/workflows/mac.yml
git add .github/workflows/win.yml .github/workflows/linux.yml .github/workflows/mac.yml
```

Затем отредактировать триггеры, чтобы пуш тега запускал только Windows:

- `.github/workflows/linux.yml`: удалить блок
  ```yaml
    push:
      tags:
        - '*'
  ```
  так что файл начинается с:
  ```yaml
  name: Linux

  on:
    workflow_dispatch:
      inputs:
        tagname:
          description: 'tagname'
          type: string
          required: true
        pkgrel:
          description: pkgrel
          type: number
          required: true
  ```
- `.github/workflows/mac.yml`: удалить такой же блок `push: tags`, так что файл начинается с:
  ```yaml
  name: macOS

  on:
    workflow_dispatch:
  ```
- `.github/workflows/win.yml`: оставить как есть (триггеры `push: tags: ['*']` + `workflow_dispatch`, `arch: [x64]`, `MinSizeRel`, артефакт `materialgram x64`).

Проверка и фиксация в индексе:
```powershell
Select-String -Path .github/workflows/linux.yml,.github/workflows/mac.yml -Pattern 'tags:'
Select-String -Path .github/workflows/win.yml -Pattern 'tags:' -Context 0,1
git add .github/workflows/linux.yml .github/workflows/mac.yml
```
Ожидание: для `linux.yml`/`mac.yml` — пусто; для `win.yml` — `tags:` и `- '*'`.

- [ ] **Step 3: Ресурсы и version resource**

```powershell
git checkout --ours Telegram/Resources/icons/info/edit/links_subscription.svg `
  Telegram/Resources/icons/menu/sticker_add.png `
  Telegram/Resources/icons/menu/sticker_add@2x.png `
  Telegram/Resources/icons/menu/sticker_add@3x.png `
  Telegram/Resources/winrc/Telegram.rc `
  Telegram/Resources/winrc/Updater.rc
git add Telegram/Resources/icons/info/edit/links_subscription.svg `
  Telegram/Resources/icons/menu/sticker_add.png `
  Telegram/Resources/icons/menu/sticker_add@2x.png `
  Telegram/Resources/icons/menu/sticker_add@3x.png `
  Telegram/Resources/winrc/Telegram.rc `
  Telegram/Resources/winrc/Updater.rc
```

- `Telegram/Resources/qrc/telegram/telegram.qrc`: в конфликтном блоке оставить только 9 строк diamond-ресурсов (строки `day-blue.tdesktop-theme` и `night.tdesktop-theme` не добавлять — файлы удалены в materialgram):
  ```xml
      <file alias="art/premium/diamond/anchors.bin">../../art/premium/diamond/anchors.bin</file>
      <file alias="art/premium/diamond/camera.bin">../../art/premium/diamond/camera.bin</file>
      <file alias="art/premium/diamond/facetProjection.bin">../../art/premium/diamond/facetProjection.bin</file>
      <file alias="art/premium/diamond/frames.bin">../../art/premium/diamond/frames.bin</file>
      <file alias="art/premium/diamond/main.bin">../../art/premium/diamond/main.bin</file>
      <file alias="art/premium/diamond/planes.bin">../../art/premium/diamond/planes.bin</file>
      <file alias="art/premium/diamond/small.bin">../../art/premium/diamond/small.bin</file>
      <file alias="art/premium/diamond/vertices.bin">../../art/premium/diamond/vertices.bin</file>
      <file alias="art/premium/diamond/widths.bin">../../art/premium/diamond/widths.bin</file>
  ```
  Проверка:
  ```powershell
  Select-String -Path Telegram/Resources/qrc/telegram/telegram.qrc -Pattern 'day-blue|night\.tdesktop-theme|Google Day|Google Dark|diamond/main'
  ```
  Ожидание: есть `Google Day.tdesktop-theme`, `Google Dark.tdesktop-theme`, `diamond/main.bin`; нет `day-blue`, нет `night.tdesktop-theme`.

- `Telegram/Resources/winrc/Telegram.rc`: заменить в файле:
  - ` FILEVERSION 7,3,1,1` → ` FILEVERSION 7,5,4,1`
  - ` PRODUCTVERSION 7,3,1,1` → ` PRODUCTVERSION 7,5,4,1`
  - `VALUE "FileVersion", "7.3.1.1"` → `VALUE "FileVersion", "7.5.4.1"`
  - `VALUE "ProductVersion", "7.3.1.1"` → `VALUE "ProductVersion", "7.5.4.1"`
  - `CompanyName` = `"kukuruzka"`, `FileDescription` = `"materialgram"`, `ProductName` = `"materialgram"`, `LegalCopyright` = `"github.com/kukuruzka165/materialgram"` (остаются как в ours).

- `Telegram/Resources/winrc/Updater.rc`: то же самое, `FileDescription` = `"materialgram Updater"`.

```powershell
git add Telegram/Resources/qrc/telegram/telegram.qrc Telegram/Resources/winrc/Telegram.rc Telegram/Resources/winrc/Updater.rc
```

- [ ] **Step 4: Файлы версии**

- `Telegram/SourceFiles/core/version.h`: в конфликтном блоке оставить materialgram-брендинг и выставить новую версию (AppId `{6354A46F-7CE5-4CF7-A9FA-9A3542AD9A6B}` остаётся из ours):
  ```cpp
  constexpr auto AppName = "materialgram"_cs;
  constexpr auto AppFile = "materialgram"_cs;
  constexpr auto AppVersion = 501000024;
  constexpr auto AppVersionStr = "7.5.4.1";
  ```
- `Telegram/build/version`: итоговое содержимое целиком:
  ```
  AppVersion         501000024
  AppVersionStrMajor 7.5
  AppVersionStrSmall 7.5.4.1
  AppVersionStr      7.5.4.1
  BetaChannel        0
  AlphaVersion       0
  AppVersionOriginal 7.5.4.1
  ```
- Проверка:
  ```powershell
  Select-String -Path Telegram/SourceFiles/core/version.h,Telegram/build/version -Pattern '501000024|7\.5\.4\.1'
  git add Telegram/SourceFiles/core/version.h Telegram/build/version
  ```
  Ожидание: в обоих файлах есть `501000024` и `7.5.4.1`.

- [ ] **Step 5: README, docs, build-скрипты, changelog**

```powershell
git checkout --ours README.md docs/building-win-x64.md Telegram/build/prepare/linux.sh
git add README.md docs/building-win-x64.md Telegram/build/prepare/linux.sh
```

- `Telegram/build/prepare/prepare.py`: в конфликтном блоке взять ours (нулевая сторона), т.е. удалить строки:
  ```
      cd tools\\windows\\dump_syms
      gyp dump_syms.gyp --format=msvs
      # dump_syms requires ATL; not used by Telegram.
      if not "%SKIP_DUMPSYMS%"=="1" msbuild -m dump_syms.vcxproj /property:Configuration=Release /property:Platform="x64" %ToolsetProp%
  ```
  Остальные auto-merged изменения 7.5.4 в `prepare.py` сохранить.

- `changelog.txt`: взять ours и добавить сверху секцию `7.5.4.1 (23.12.26)` с «- Official changelog:» и плоским списком всех bullet-пунктов апстрима из секций `7.5.4` … `7.3.2` (72 пункта, как в `git show refs/remotes/tdesktop/dev:changelog.txt` до строки `7.3.1 (09.10.26)`). Точный скрипт:
  ```powershell
  $path = "D:\Git\materialgram\.worktree\feat-update-7.5.4\changelog.txt"
  $enc = New-Object System.Text.UTF8Encoding($false)
  $ours = (git show HEAD:changelog.txt) -join "`r`n"
  $td = @(git show refs/remotes/tdesktop/dev:changelog.txt)
  $end = ($td | Select-String -Pattern '^7\.3\.1 \(' | Select-Object -First 1).LineNumber - 1
  $bullets = ($td[0..($end-1)] | Where-Object { $_ -match '^- ' }) -join "`r`n"
  $header = "7.5.4.1 (23.12.26)`r`n`r`n- Official changelog:`r`n"
  [System.IO.File]::WriteAllText($path, $header + $bullets + "`r`n`r`n" + $ours, $enc)
  ```
  Проверка:
  ```powershell
  Get-Content changelog.txt -TotalCount 12
  Select-String -Path changelog.txt -Pattern '^7\.3\.1\.1 \(17\.10\.26\)$'
  ```
  Ожидание: файл начинается с `7.5.4.1 (23.12.26)`, `- Official changelog:`, `- Select several chats in the list...`; строка `7.3.1.1 (17.10.26)` присутствует ниже.

```powershell
git add Telegram/build/prepare/prepare.py changelog.txt
```

- [ ] **Step 6: C++ конфликты (все 26 файлов + 2 заголовка)**

Для каждого файла ниже: удалить маркеры `<<<<<<<`/`=======`/`>>>>>>>` и применить указанное разрешение.

**6.1 `Telegram/SourceFiles/chat_helpers/chat_helpers.style`**
- Конфликтный блок около строки 998: взять theirs (пустая сторона, удалить старый блок `emojiScroll`).
- В верхнем (auto-merged) определении `emojiScroll` удалить строку `round: -1px;`.
- Проверка: `Select-String -Path Telegram/SourceFiles/chat_helpers/chat_helpers.style -Pattern 'emojiScroll|round: -1px'` → нет `round: -1px`, `emojiScroll` встречается в определении + `reactPanelScroll(emojiScroll)` + `reactPanelScrollRounded(emojiScroll)`.

**6.2 `Telegram/SourceFiles/core/sandbox.cpp`**
- Конфликтный блок заменить на:
  ```cpp
  	const auto base = style::BaseDpi() * 0.9;
  ```
  (сохраняет materialgram-поправку `0.45/0.5 = 0.9` поверх нового upstream-хелпера `style::BaseDpi()`).

**6.3 `Telegram/SourceFiles/core/update_checker.cpp`**
- Конфликтный блок заменить на theirs:
  ```cpp
  	DEBUG_LOG(("Update Info: requesting update state"));
  	auto request = QNetworkRequest(url);
  	// Qt's HTTP/2 backend does not apply the read-buffer limit.
  	request.setAttribute(QNetworkRequest::Http2AllowedAttribute, false);
  ```
- Проверка, что materialgram-URL сохранились:
  ```powershell
  Select-String -Path Telegram/SourceFiles/core/update_checker.cpp -Pattern 'github.com/kukuruzka165/materialgram/releases|io.github.kukuruzka165.materialgram'
  ```
  Ожидание: 2 совпадения.

**6.4 `Telegram/SourceFiles/history/history_inner_widget.cpp`**
- Конфликт includes: взять theirs-блок (отсортированные includes 7.5.4) и после строки `#include "history/view/history_view_emoji_interactions.h"` вставить:
  ```cpp
  #include "history/view/history_view_list_widget.h"
  ```
- Конфликт конструктора: после `, _scrollDateHideTimer([this] { scrollDateHideByTimer(); })` добавить (ours-блок, с сохранением upstream-инициализаторов выше):
  ```cpp
  , _mediaPreloader(std::make_unique<HistoryView::MediaPreloader>([=](
  		const auto &visit) {
  	for (const auto history : { _migrated, _history.get() }) {
  		if (!history) {
  			continue;
  		}
  		for (const auto &block : history->blocks) {
  			for (const auto &view : block->messages) {
  				if (const auto top = itemTop(view.get()); top >= 0) {
  					visit(view.get(), top);
  				}
  			}
  		}
  	}
  })) {
  	hide();
  ```
  (важно: `hide();` из upstream остаётся первой строкой тела конструктора).
- Конфликт `prepareDrag`: объединить оба изменения:
  ```cpp
  			if (selectedState.count > 0 && selectedState.count <= 100 && selectedState.count == selectedState.canForwardCount) {
  				session().data().setMimeForwardIds(
  					mimeData.get(),
  					getSelectedForwardItems());
  				mimeData->setData(u"application/x-td-forward"_q, "1");
  ```
- Проверка: `Select-String -Path Telegram/SourceFiles/history/history_inner_widget.cpp -Pattern 'selectedState.count <= 100'` → 3 совпадения; `_mediaPreloader` присутствует.

**6.5 `Telegram/SourceFiles/history/history_widget.cpp` и `Telegram/SourceFiles/history/history_widget.h`**
- `history_widget.h`: убрать параметр `bool withAiCompose` из объявления `setupSendMenu`:
  ```cpp
  	void setupSendMenu(
  		not_null<Ui::RpWidget*> button,
  		Fn<void(SendMenu::Action, SendMenu::Details)> action);
  ```
- `history_widget.cpp`:
  - Конфликт includes: взять theirs (убирает `data/data_ai_compose_tones.h`).
  - Конфликт кнопок в конструкторе: взять ours (без `.toUpper()`/`tr::upper`):
    ```cpp
    	tr::lng_unblock_button(tr::now),
    	st::historyUnblock)
    , _botStart(
    	this,
    	tr::lng_bot_start(tr::now),
    	st::historyComposeButton)
    , _joinChannel(
    	this,
    	tr::lng_profile_join_channel(tr::now),
    	st::historyComposeButton)
    , _muteUnmute(
    	this,
    	tr::lng_channel_mute(tr::now),
    	st::historyComposeButton)
    ```
  - Вызов `setupSendMenu(_send.get(), ...)` в конструкторе привести к theirs (без `AiCompose`-ветки и без `, true`):
    ```cpp
    	setupSendMenu(_send.get(), [=](SendMenu::Action action, SendMenu::Details) {
    		if (action.type == SendMenu::ActionType::Send) {
    			send(action.options);
    		} else {
    			sendScheduled(action.options);
    		}
    	});
    ```
  - Конфликт `refreshJoinChannelText`: взять theirs:
    ```cpp
    		HistoryView::UpdateJoinBarButton(_joinChannel.data(), channel);
    ```
  - Конфликт `updateNotifyControls` (mute): взять theirs:
    ```cpp
    	HistoryView::UpdateMuteBarButton(_muteUnmute.data(), _history);
    ```
  - В определении `HistoryWidget::setupSendMenu` убрать параметр `bool withAiCompose`; в details-lambda взять theirs:
    ```cpp
    		[=] {
    			auto result = sendButtonMenuDetails();
    			if ((button == _send.get())
    				&& (result.type != SendMenu::Type::Disabled)) {
    				result.aiCompose = _aiRewrite->menuState();
    			}
    			return result;
    		},
    ```
    (обработчик `else if (!_aiRewrite->handleMenuAction(...))` в теле `SetupMenuAndShortcuts` уже auto-merged, его сохранить).
  - В `showAiComposeBox()` вызов `setupSendMenu(button, SendMenu::DefaultCallback(controller()->uiShow(), sendCallback), false);` заменить на вызов без `false`:
    ```cpp
    		setupSendMenu(
    			button,
    			SendMenu::DefaultCallback(
    				controller()->uiShow(),
    				sendCallback));
    ```

**6.6 `Telegram/SourceFiles/history/view/controls/history_view_bottom_controls.cpp`**
- Конфликтные кнопки `setupButtons`: взять ours (без `tr::upper`): `tr::lng_unblock_button(tr::now)`, `tr::lng_bot_start(tr::now)`, `tr::lng_profile_join_channel(tr::now)`, `tr::lng_channel_mute(tr::now)`.
- Конфликт `refreshJoinChannelText`: взять theirs:
  ```cpp
  		UpdateJoinBarButton(_joinChannel.get(), channel);
  ```
- Конфликт `refreshMuteUnmuteText`: взять theirs:
  ```cpp
  	UpdateMuteBarButton(_muteUnmute.get(), _history);
  ```
- Проверка: `Select-String -Path Telegram/SourceFiles/history/view/controls/history_view_bottom_controls.cpp -Pattern 'tr::upper|toUpper'` → пусто.

**6.7 `Telegram/SourceFiles/history/view/controls/history_view_compose_controls.cpp` и `history_view_compose_controls.h`**
- `.h`: убрать параметр `bool withAiCompose` из объявления `setupSendMenu`:
  ```cpp
  	void setupSendMenu(
  		not_null<Ui::RpWidget*> button,
  		Fn<void(Api::SendOptions)> send);
  ```
- `.cpp`:
  - Конфликт includes: взять theirs (без `data/data_ai_compose_tones.h` и других ours-only includes).
  - В `setupSendMenu` в `sendAction` не должно быть отдельной ветки `if (action.type == ActionType::AiCompose) { showAiComposeBox(); }`; блок должен совпадать с upstream:
    ```cpp
    	const auto sendAction = [=](Action action, Details details) {
    		if (action.type == ActionType::ChangePrice) {
    			_chosenStarsCount = details.price.value_or(0);
    			updateSendButtonType();
    		} else if (action.type == ActionType::CaptionUp
    			|| action.type == ActionType::CaptionDown
    			|| action.type == ActionType::SpoilerOn
    			|| action.type == ActionType::SpoilerOff
    			|| action.type == ActionType::EditCover
    			|| action.type == ActionType::RemoveCover) {
    			_header->mediaEditManagerApply(action);
    		} else if (action.type == ActionType::ReplyToForward) {
    			_replyToForwardRequests.fire({});
    		} else if (_aiRewrite->handleMenuAction(
    				action,
    				details,
    				_parent,
    				[=] { showAiComposeBox(); })
    			|| ((button.get() == _send.get()) && _aiRewrite->cancelActive())) {
    			return;
    		} else {
    			if (action.type != ActionType::Send
    				&& _showScheduleSendError
    				&& _showScheduleSendError()) {
    				return;
    			}
    			SendMenu::DefaultCallback(_show, send)(action, details);
    		}
    	};
    ```
  - Конфликт details-lambda: взять theirs:
    ```cpp
    		[=] {
    			auto result = sendButtonMenuDetails();
    			result.replyToForward = (button == _send.get())
    				&& canReplyToForward();
    			if (button != _send.get()) {
    				result.aiCompose = AiComposeState::None;
    			}
    			return result;
    		},
    ```
  - В `initSendButton()`: `setupSendMenu(_send.get(), send, true);` → `setupSendMenu(_send.get(), send);`
  - В `showAiComposeBox()`: `setupSendMenu(button, sendCallback, false);` → `setupSendMenu(button, sendCallback);`
  - `updateAiButtonVisibility()` должен сохранить `const auto hidden = true;` (auto-merged из ours).
- Проверка: `Select-String -Path Telegram/SourceFiles/history/view/controls/history_view_compose_controls.cpp,Telegram/SourceFiles/history/view/controls/history_view_compose_controls.h -Pattern 'withAiCompose|aiComposeAllowed'` → пусто.

**6.8 `Telegram/SourceFiles/history/view/history_view_contact_status.cpp`**
- Все 6 конфликтов: взять ours (без `tr::upper`/`Ui::Text::Upper`/`.toUpper()`, `const auto &name = _name;`).

**6.9 `Telegram/SourceFiles/history/view/history_view_list_widget.cpp`**
- Конфликт includes: взять theirs-блок и добавить в алфавитные места следующие includes:
  ```cpp
  #include "chat_helpers/stickers_dice_pack.h"
  #include "data/data_cloud_file.h"
  #include "data/data_document_media.h"
  #include "data/data_emoji_statuses.h"
  #include "data/data_photo_media.h"
  #include "data/data_web_page.h"
  #include "data/stickers/data_custom_emoji.h"
  ```
  (например, `chat_helpers/stickers_dice_pack.h` — после `chat_helpers/message_field.h`; `data/data_cloud_file.h` — после `data/data_chat.h`; `data/data_document_media.h` и `data/data_emoji_statuses.h` — после `data/data_document.h`; `data/data_photo_media.h` — после `data/data_photo.h`; `data/data_web_page.h` и `data/stickers/data_custom_emoji.h` — после `data/data_user.h`).
- Второй конфликт (в конце файла): сохранить **обе** стороны:
  1. ours-блок: `namespace { ... } // namespace` со всем кодом `MediaPreloader`/`EnumerateMedia`/`PreloadMedia`/`PreloadUserpics`/`CollectEmoji`/`DicePending`/`Preloadable`/`MediaLoading` (как в конфликте);
  2. после него добавить строку `}` (закрытие `MediaPreloader::preload()`, которое в ours шло сразу после блока конфликта);
  3. затем theirs-функцию:
     ```cpp
     PeerData *FirstRevealWaitPeer(not_null<HistoryItem*> item) {
     	if (item->out()) {
     		return nullptr;
     	}
     	auto peer = item->history()->peer.get();
     	while (const auto to = peer->migrateTo()) {
     		peer = to;
     	}
     	if (peer->barSettings()) {
     		return nullptr;
     	} else if (HasWithheldInlineKeyboard(item)) {
     		return peer;
     	}
     	const auto &groups = item->history()->owner().groups();
     	if (const auto group = groups.find(item)) {
     		for (const auto &member : group->items) {
     			if (HasWithheldInlineKeyboard(member)) {
     				return peer;
     			}
     		}
     	}
     	return nullptr;
     }
     ```
  4. затем существующие строки `}` и `} // namespace HistoryView` в конце файла.
- Итоговая структура конца файла должна быть:
  ```cpp
  		if (!DicePending(view->data())) {
  			_preloaded.emplace(view->data()->fullId());
  		}
  	}
  }

  PeerData *FirstRevealWaitPeer(not_null<HistoryItem*> item) {
  	...
  	return nullptr;
  }

  } // namespace HistoryView
  ```
- Проверка: `Select-String -Path Telegram/SourceFiles/history/view/history_view_list_widget.cpp -Pattern 'FirstRevealWaitPeer|MediaPreloader::preload|<<<<<<<'` → нет маркеров, есть `FirstRevealWaitPeer` и `MediaPreloader::preload`.

**6.10 `history/view/history_view_pinned_section.cpp`, `history/view/media/history_view_document.cpp`, `history/view/media/history_view_invoice.cpp`**
- Каждый конфликт: взять ours (без `.toUpper()`/`tr::upper`/`Ui::Text::Upper`).

**6.11 `Telegram/SourceFiles/history/view/media/history_view_game.cpp`**
- Первый конфликт (`_gameTagWidth`): взять ours:
  ```cpp
  		_gameTagWidth = st::msgDateFont->width(tr::lng_game_tag(tr::now));
  ```
- Второй конфликт (`draw`): взять theirs-вызов `Ui::DrawTextLeft`, но без `tr::upper`:
  ```cpp
  		Ui::DrawTextLeft(
  			p,
  			gameX + st::msgDateImgPadding.x(),
  			gameY + st::msgDateImgPadding.y(),
  			pixwidth,
  			tr::lng_game_tag(tr::now));
  ```

**6.12 `Telegram/SourceFiles/history/view/media/history_view_poll.cpp`**
- Конфликт includes: взять theirs (отсортированный список 7.5.4, включая `ui/text/text_utilities.h`).

**6.13 `Telegram/SourceFiles/info/profile/info_profile_actions.cpp`**
- Конфликт вокруг строки телефона: взять theirs-рефакторинг `phoneLine`, но обернуть блок в materialgram-guard `if (!user->isSelf())`:
  ```cpp
  		if (!user->isSelf()) {
  			const auto phoneLine = addInfoOneLine(
  				tr::lng_info_mobile_label(),
  				PhoneWithSpoilerValue(user, PhoneOrHiddenValue(user)),
  				tr::lng_profile_copy_phone(tr::now),
  				st::infoProfileLabeledPadding,
  				st::popupMenuWithIcons);
  			{
  				const auto phoneLabel = phoneLine.text;
  				const auto hook = [=](Ui::FlatLabel::ContextMenuRequest request) {
  					if (request.selection.empty()) {
  						const auto callback = [=] {
  							CopyPhoneToClipboard(PhoneOrHiddenValue(user));
  						};
  						request.menu->addAction(
  							tr::lng_profile_copy_phone(tr::now),
  							callback,
  							&st::menuIconCopy);
  					} else {
  						phoneLabel->fillContextMenu(request);
  					}
  					AddPhoneMenu(request.menu, user);
  					AddPhoneSpoilerMenu(request.menu, user);
  				};
  				phoneLabel->setContextMenuHook(hook);
  			}
  		}
  ```
- Ниже в файле upstream-блок создания QR-кнопки для телефона (`if (user->isSelf()) { const auto phoneQr = ... phoneLine.text ... } else { UsernamesValue(...) }`) заменить на единую ветку без `phoneQr` (т.к. строка телефона для self скрыта):
  ```cpp
  		UsernamesValue(_peer) | rpl::on_next([=](const auto &u) {
  			qrButton->setVisible(!u.empty());
  		}, qrButton->lifetime());
  ```
  (удалить блок `if (user->isSelf()) { ... phoneQr ... } else { ... }` целиком, оставив только `UsernamesValue`-ветку).
- Проверка: `Select-String -Path Telegram/SourceFiles/info/profile/info_profile_actions.cpp -Pattern 'phoneLine'` → только внутри guard-а; `phoneQr` отсутствует.

**6.14 `Telegram/SourceFiles/intro/intro_start.cpp`**
- Конфликт includes: взять theirs-список и добавить `#include "window/themes/window_theme.h"` в конец блока includes:
  ```cpp
  #include "intro/intro_qr.h"
  #include "lang/lang_keys.h"
  #include "main/main_account.h"
  #include "main/main_app_config.h"
  #include "window/themes/window_theme.h"
  ```
- Тело `StartWidget::StartWidget` остаётся materialgram (тема Google Day + `materialgram` + `lng_materialgram_intro_about`), auto-merged.

**6.15 `Telegram/SourceFiles/media/audio/media_audio_capture.cpp`**
- Конфликт constants: взять theirs (удалить `kCaptureSkipDuration` и `kCaptureFadeInDuration` — upstream заменил fade/skip на high-pass start correction `kStartRampSamples`/`kStartFilterSamples`/`kStartBlendSamples`). Materialgram-изменение `bit_rate = 256000` вне конфликта сохранить.

**6.16 `Telegram/SourceFiles/media/player/media_player_dropdown.cpp`**
- Конфликт constants: взять theirs, но оставить materialgram-значение debounce:
  ```cpp
  constexpr auto kSpeedDebounceTimeout = crl::time(200);
  constexpr auto kSpeedBoostHoldDelay = crl::time(200);
  constexpr auto kSpeedBoostValue = 2.0;
  constexpr auto kSpeedBoostThrottle = crl::time(200);
  constexpr auto kSpeedBoostSettle = crl::time(120);
  ```

**6.17 `Telegram/SourceFiles/menu/menu_send.cpp`, `menu_send.h`, `menu_send_details.h`**
- Все три файла: взять theirs целиком по всем конфликтам:
  - `menu_send.h`: enum `ActionType` содержит `ReplyToForward` и `AiCompose` (upstream).
  - `menu_send_details.h`: `AiComposeState aiCompose = AiComposeState::None;`, `bool replyToForward = false;`, `std::optional<bool> silentByDefault;`. Поле `aiComposeAllowed` удалить.
  - `menu_send.cpp`: удалить materialgram-блок:
    ```cpp
    	if (sending && details.aiComposeAllowed) {
    		menu->addAction(
    			tr::lng_ai_compose_title(tr::now),
    			[=] { action({ .type = ActionType::AiCompose }, details); },
    			&st::menuIconTranslate);
    	}
    ```
    и оставить upstream-блок `if (sending && details.replyToForward) { ... ActionType::ReplyToForward ... }` и upstream-блок `if (aiCompose != AiComposeState::None) { ... }` (он auto-merged).
- Проверка: `Select-String -Path Telegram/SourceFiles/menu/menu_send.cpp,Telegram/SourceFiles/menu/menu_send.h,Telegram/SourceFiles/menu/menu_send_details.h -Pattern 'aiComposeAllowed|withAiCompose|<<<<<<<'` → пусто.

**6.18 `Telegram/SourceFiles/platform/mac/global_menu_mac.mm`**
- Все 6 конфликтов: взять theirs (новая структура меню с Qt translate, `_file`/`_edit`/`_window`/`_preferences`, `BuildAppleMenu` с `_about`).
- Поверх этого сохранить брендинг materialgram:
  - `BundleApplicationName()` fallback `: u"Telegram"_q;` → `: u"materialgram"_q;`
  - в `retranslate()`: `_about->setText(tr::lng_mac_menu_about_telegram(tr::now, lt_telegram, BundleApplicationName()));` → третьим аргументом `u"materialgram"_q`
  - в `buildAppleMenu`: `u"About Telegram"_q,` → `u"About materialgram"_q,`
  - в `buildMenu`: `buildAppleMenu(_menuBar->addMenu(u"Telegram"_q));` → `buildAppleMenu(_menuBar->addMenu(u"materialgram"_q));`
- (macOS не собирается в этом релизе; важно, чтобы конфликт был разрешён консистентно.)

**6.19 `Telegram/SourceFiles/window/main_window.cpp`, `window/themes/window_themes_embedded.cpp`, `window/window_restore_shell.cpp`, `window/window_saved_windows.cpp`**
- `main_window.cpp`: взять theirs-блок:
  ```cpp
  	if (!thread || settings.hideChatName) {
  		const auto title = user.isEmpty() ? u"materialgram"_q : user;
  		setDialogTitle(title + added + suffix, thread);
  		return;
  	}
  ```
- `window_themes_embedded.cpp`: взять theirs-значение `kMaxAccentColors = 4`, но сохранить materialgram-файлы тем:
  ```cpp
  	constexpr auto kMaxAccentColors = 4;
  	constexpr auto kDayBaseFile = ":/gui/Google Day.tdesktop-theme"_cs;
  	constexpr auto kNightBaseFile = ":/gui/Google Dark.tdesktop-theme"_cs;
  ```
  (по коду `kMaxAccentColors` — это верхняя граница числа сериализуемых accent-цветов для 4 значений `EmbeddedType`; materialgram-темы не ломает).
- `window_restore_shell.cpp`: взять theirs-блок реактивного заголовка, заменив дефолтное имя:
  ```cpp
  	rpl::combine(
  		Core::App().passcodeLockValue(),
  		std::move(title)
  	) | rpl::on_next([=](bool locked, const QString &value) {
  		_window->setTitle((locked || value.isEmpty()) ? u"materialgram"_q : value);
  	}, _lifetime);
  ```
- `window_saved_windows.cpp`: взять theirs-реализацию `shellTitleValue` (reactive `rpl::producer<QString>`), заменив `u"Telegram"_q` на `u"materialgram"_q`:
  ```cpp
  	const auto title = data.title;
  	const auto type = data.type;
  	const auto sharedMediaType = data.sharedMediaType;
  	const auto weak = base::make_weak(session);
  	const auto &settings = _app->settings();
  	return rpl::single(
  		settings.windowTitleContent()
  	) | rpl::then(
  		settings.windowTitleContentChanges()
  	) | rpl::map([=](Core::WindowTitleContent content) {
  		const auto strong = weak.get();
  		if (!strong) {
  			return QString();
  		}
  		const auto name = (content.hideChatName || title.isEmpty())
  			? QString()
  			: st::wrap_rtl(title);
  		if (type == SeparateType::SharedMedia
  			&& sharedMediaType >= 0
  			&& sharedMediaType < Storage::kSharedMediaTypeCount) {
  			const auto media = Info::Media::SharedMediaTitle(
  				Storage::SharedMediaType(sharedMediaType))(tr::now);
  			return name.isEmpty() ? media : (name + u" @ "_q + media);
  		}
  		const auto user = (!content.hideAccountName
  			&& strong->domain().accountsAuthedCount() > 1)
  			? st::wrap_rtl(strong->user()->name())
  			: QString();
  		return name.isEmpty()
  			? (user.isEmpty() ? u"materialgram"_q : user)
  			: user.isEmpty()
  			? name
  			: (name + u" @ "_q + user);
  	});
  ```

**6.20 Дополнительные правки в auto-merged файлах**
- `Telegram/SourceFiles/history/view/controls/history_view_channel_bar.cpp` (новый файл upstream): убрать все `tr::upper` (9 штук):
  - `StateLabel`: `tr::lng_channel_add_to_news(tr::upper)` → `tr::lng_channel_add_to_news()`, и аналогично `lng_channel_add_to_chats`, `lng_channel_added_to_news`, `lng_channel_added_to_chats`;
  - `UpdateJoinBarButton`: `tr::lng_profile_join_channel(tr::now, tr::upper)` → `tr::lng_profile_join_channel(tr::now)`, аналогично `lng_profile_apply_to_join_group` и `lng_profile_join_group`;
  - `UpdateMuteBarButton`: `tr::lng_channel_unmute(tr::now, tr::upper)` → `tr::lng_channel_unmute(tr::now)`, `tr::lng_channel_mute(tr::now, tr::upper)` → `tr::lng_channel_mute(tr::now)`.
  - Проверка: `Select-String -Path Telegram/SourceFiles/history/view/controls/history_view_channel_bar.cpp -Pattern 'tr::upper'` → пусто.
- `Telegram/SourceFiles/boxes/peer_list_controllers.cpp`: в `rightActionPaint` заменить `Painter &p,` → `QPainter &p,`.
- `Telegram/SourceFiles/platform/linux/main_window_linux.cpp`: в новом upstream-элементе меню `tr::lng_mac_menu_quit_telegram(tr::now, lt_telegram, u"Telegram"_q)` заменить `u"Telegram"_q` → `u"materialgram"_q`.

**6.21 `.gitmodules` и gitlink `Telegram/lib_ui`**
- В `.gitmodules` заменить:
  ```
  	url = https://github.com/KUKURUZKA165/lib_ui.git
  ```
  на:
  ```
  	url = https://github.com/bazzdug-arch/lib_ui.git
  ```
- Установить gitlink на merge-коммит из Task 1:
  ```powershell
  $libui = (Get-Content C:\Temp\opencode\materialgram-work\lib_ui-sha.txt -Raw).Trim()
  git update-index --cacheinfo 160000,$libui,Telegram/lib_ui
  git add .gitmodules
  ```
- Проверка:
  ```powershell
  git ls-files -s Telegram/lib_ui
  ```
  Ожидание: `160000 <sha> 0	Telegram/lib_ui`, где `<sha>` = `$libui`.

- [ ] **Step 7: Финальная проверка разрешения и merge-коммит**

```powershell
cd D:\Git\materialgram\.worktree\feat-update-7.5.4
git diff --name-only --diff-filter=U
git ls-files -u
git grep -n -E '^(<<<<<<<|=======|>>>>>>>)' -- .
git grep -n -E "(^|[^A-Za-z_])Painter[ (]" -- Telegram/SourceFiles
git grep -n -E "aiComposeAllowed|withAiCompose" -- Telegram/SourceFiles
git grep -n "tr::upper" -- Telegram/SourceFiles/history/view/controls/history_view_channel_bar.cpp
git grep -n "7\.5\.4\.1" -- Telegram/SourceFiles/core/version.h Telegram/build/version Telegram/Resources/winrc/Telegram.rc Telegram/Resources/winrc/Updater.rc
```

Ожидание:
- `git diff --name-only --diff-filter=U` и `git ls-files -u` — пусто;
- grep маркеров — пусто;
- grep `Painter` — только комментарий в `Telegram/SourceFiles/info/profile/tabs/info_profile_tab_content.h:65`;
- grep `aiComposeAllowed|withAiCompose` — пусто;
- grep `tr::upper` в channel bar — пусто;
- grep `7.5.4.1` — совпадения во всех четырёх файлах.

Затем:

```powershell
git add -A
git status --short
git commit --no-edit
git log -1 --format="%H%n%P%n%s"
git status -sb
```

Ожидание: merge-коммит с двумя родителями; первый родитель — бывшая вершина `feat/update-7.5.4`, второй — `be80088b...`; `git status -sb` чистый.

---

### Task 3: Секреты форка, push ветки и зелёная тестовая сборка в Actions

**Files:**
- Modify (GitHub): secrets репозитория `bazzdug-arch/materialgram`; в Git — при необходимости follow-up коммиты с фиксами сборки.

**Interfaces:**
- Consumes: merge-коммит на `feat/update-7.5.4` (Task 2).
- Produces: успешный run `win.yml` на ветке `feat/update-7.5.4`, артефакт `materialgram x64` (`materialgram.exe`, `Updater.exe`), скачанный в `C:\Temp\opencode\artifacts\branch`.

- [ ] **Step 1: Установить секреты**

```powershell
gh secret set API_ID --repo bazzdug-arch/materialgram --body "17349"
gh secret set API_HASH --repo bazzdug-arch/materialgram --body "344583e45741c457fe1862106095a5eb"
gh secret list --repo bazzdug-arch/materialgram
```

Ожидание: в списке есть оба имени `API_ID`, `API_HASH`.

- [ ] **Step 2: Push ветки**

```powershell
cd D:\Git\materialgram\.worktree\feat-update-7.5.4
git push -u origin feat/update-7.5.4
git ls-remote origin refs/heads/feat/update-7.5.4
```

Ожидание: удалённый sha = локальный `git rev-parse HEAD`.

- [ ] **Step 3: Запустить тестовую сборку**

```powershell
gh workflow list --repo bazzdug-arch/materialgram
gh workflow run win.yml --repo bazzdug-arch/materialgram --ref feat/update-7.5.4
Start-Sleep -Seconds 10
gh run list --repo bazzdug-arch/materialgram --workflow win.yml --limit 5 --json databaseId,headBranch,headSha,event,status,conclusion,createdAt
```

Если `gh workflow run` вернул ошибку «could not find any workflows named win.yml» / 404:
1. повторить `gh workflow run` через минуту после push (workflow регистрируется после push);
2. fallback — временный тег на ветке (linux/mac уже без триггера `push: tags`, поэтому запустится только `win.yml`):
   ```powershell
   git tag v7.5.4.1-test
   git push origin refs/tags/v7.5.4.1-test
   ```
   после проверки удалить: `git push origin :refs/tags/v7.5.4.1-test`.
3. если всё равно 404 — проверить `gh api repos/bazzdug-arch/materialgram/actions/permissions` и установить `gh api -X PUT repos/bazzdug-arch/materialgram/actions/permissions -f enabled=true -f allowed_actions=all`.

- [ ] **Step 4: Дождаться завершения run**

Получить id последнего run и запустить watch в фоне (ожидаемое время первого билда — около 3,5 часов):

```powershell
$runId = (gh run list --repo bazzdug-arch/materialgram --workflow win.yml --limit 1 --json databaseId --jq '.[0].databaseId')
$runId
gh run watch $runId --repo bazzdug-arch/materialgram --interval 60 --exit-status
```

Ожидание: `gh run watch` завершается с кодом 0, статус `success`.

- [ ] **Step 5: Если сборка упала — разобрать лог, исправить, повторить**

```powershell
New-Item -ItemType Directory -Force C:\Temp\opencode\logs | Out-Null
gh run view $runId --repo bazzdug-arch/materialgram --log-failed > C:\Temp\opencode\logs\win-branch-$runId.log
Select-String -Path C:\Temp\opencode\logs\win-branch-$runId.log -Pattern 'error C\d+|error LNK|fatal error|Error:|FAILED' | Select-Object -First 80
```

Типовые причины и что делать:
- compile error в C++ (несовместимость после merge) — исправить в worktree, коммит:
  ```powershell
  cd D:\Git\materialgram\.worktree\feat-update-7.5.4
  git add -A
  git commit -m "Fix build after 7.5.4 merge"
  git push
  gh workflow run win.yml --repo bazzdug-arch/materialgram --ref feat/update-7.5.4
  ```
  и снова Step 4;
- ошибка checkout submodules (`repository ... not found` для `bazzdug-arch/lib_ui`) — проверить `gh repo view bazzdug-arch/lib_ui --json visibility,url`, `.gitmodules` и gitlink;
- ошибка environment/prepare (Qt/VS/диск) — разобрать лог шага `Libraries.`/`materialgram build.` и при необходимости минимально поправить `.github/workflows/win.yml` (например, добавить `skip-release` к `win.bat silent` нельзя: сборка идёт в `MinSizeRel` и требует release-библиотеки; при нехватке места смотреть upstream-очистку диска в логе).

Повторять до `success`.

- [ ] **Step 6: Скачать и проверить артефакт тестовой сборки**

```powershell
New-Item -ItemType Directory -Force C:\Temp\opencode\artifacts\branch | Out-Null
gh run download $runId --repo bazzdug-arch/materialgram --name "materialgram x64" --dir C:\Temp\opencode\artifacts\branch
Get-ChildItem C:\Temp\opencode\artifacts\branch | Select-Object Name,Length
```

Ожидание: в каталоге есть `materialgram.exe` и `Updater.exe`.

---

### Task 4: Merge в `main`, тег `v7.5.4.1` и сборка по тегу

**Files:**
- Modify: `main` ветка форка (fast-forward на `feat/update-7.5.4`), тег `v7.5.4.1`

**Interfaces:**
- Consumes: зелёная сборка ветки (Task 3).
- Produces: `origin/main` = merge-коммит с 7.5.4.1; удалённый тег `v7.5.4.1`; успешный run `win.yml` на теге; артефакт в `C:\Temp\opencode\artifacts\release-7.5.4.1`.

- [ ] **Step 1: Fast-forward `main` и push**

```powershell
cd D:\Git\materialgram
git status -sb
git fetch origin
git rev-parse main origin/main
git merge --ff-only feat/update-7.5.4
git push origin main
git status -sb
```

Ожидание: `main` = `feat/update-7.5.4`, push успешен, рабочее дерево чистое.

- [ ] **Step 2: Поставить тег и запушить**

```powershell
git tag v7.5.4.1
git push origin refs/tags/v7.5.4.1
Start-Sleep -Seconds 10
gh run list --repo bazzdug-arch/materialgram --workflow win.yml --limit 3 --json databaseId,headBranch,headSha,event,status,conclusion,createdAt
git rev-parse "v7.5.4.1^{commit}"
```

Ожидание: новый run с событием `push` и `headSha` = `git rev-parse v7.5.4.1^{commit}`; остальные workflow на тег не запускаются (триггеры `push: tags` есть только у `win.yml`).

- [ ] **Step 3: Дождаться сборки на теге**

```powershell
$tagRunId = (gh run list --repo bazzdug-arch/materialgram --workflow win.yml --limit 1 --json databaseId --jq '.[0].databaseId')
$tagRunId
gh run watch $tagRunId --repo bazzdug-arch/materialgram --interval 60 --exit-status
```

Ожидание: exit 0, статус `success`.
Если сборка на теге упала: исправить на `feat/update-7.5.4`, запушить, снова fast-forward `main` и push; удалить и пересоздать тег:
```powershell
git push origin :refs/tags/v7.5.4.1
git tag -d v7.5.4.1
git tag v7.5.4.1
git push origin refs/tags/v7.5.4.1
```
(повторять, пока тег-сборка не станет success).

- [ ] **Step 4: скачать артефакт сборки по тегу**

```powershell
New-Item -ItemType Directory -Force C:\Temp\opencode\artifacts\release-7.5.4.1 | Out-Null
gh run download $tagRunId --repo bazzdug-arch/materialgram --name "materialgram x64" --dir C:\Temp\opencode\artifacts\release-7.5.4.1
Get-ChildItem C:\Temp\opencode\artifacts\release-7.5.4.1 | Select-Object Name,Length
```

Ожидание: `materialgram.exe` и `Updater.exe`.

---

### Task 5: Публикация GitHub Release `v7.5.4.1` и smoke-проверка

**Files:**
- Create (GitHub): Release `v7.5.4.1` с ассетом `win64_materialgram_v7.5.4.1.zip`

**Interfaces:**
- Consumes: артефакт `C:\Temp\opencode\artifacts\release-7.5.4.1` (Task 4), `changelog.txt` на `main`.
- Produces: опубликованный релиз и проверенный локальным запуском exe.

- [ ] **Step 1: Собрать `win64_materialgram_v7.5.4.1.zip`**

```powershell
$dir = "C:\Temp\opencode\artifacts\release-7.5.4.1"
$zip = "C:\Temp\opencode\artifacts\win64_materialgram_v7.5.4.1.zip"
Remove-Item $zip -ErrorAction SilentlyContinue
Compress-Archive -Path "$dir\materialgram.exe","$dir\Updater.exe" -DestinationPath $zip -Force
Add-Type -AssemblyName System.IO.Compression.FileSystem
$z = [System.IO.Compression.ZipFile]::OpenRead($zip)
$z.Entries | Select-Object FullName,Length
$z.Dispose()
```

Ожидание: 2 записи в корне: `materialgram.exe` и `Updater.exe` (без подкаталогов), как в апстрим-ассете `win64_materialgram_v7.3.1.1.zip`.

- [ ] **Step 2: Подготовить release notes из `changelog.txt`**

```powershell
$lines = @(Get-Content D:\Git\materialgram\changelog.txt -Encoding UTF8)
$end = ($lines | Select-String -Pattern '^7\.3\.1\.1 \(17\.10\.26\)$' | Select-Object -First 1).LineNumber - 2
$section = $lines[1..$end]
$notes = (@("**materialgram 7.5.4.1** — updated to Telegram Desktop 7.5.4.", "") + $section) -join "`n"
[System.IO.File]::WriteAllText("C:\Temp\opencode\artifacts\release-notes.md", $notes, (New-Object System.Text.UTF8Encoding($false)))
Get-Content C:\Temp\opencode\artifacts\release-notes.md -TotalCount 15
```

Ожидание: notes начинаются с `**materialgram 7.5.4.1**`, затем `- Official changelog:` и список пунктов 7.5.4 → 7.3.2, без секции `7.3.1.1`.

- [ ] **Step 3: Создать релиз**

```powershell
gh release create v7.5.4.1 --repo bazzdug-arch/materialgram --title "v7.5.4.1" --notes-file C:\Temp\opencode\artifacts\release-notes.md C:\Temp\opencode\artifacts\win64_materialgram_v7.5.4.1.zip
gh release view v7.5.4.1 --repo bazzdug-arch/materialgram --json tagName,name,isDraft,isPrerelease,url,assets
```

Ожидание: `isDraft=false`, `isPrerelease=false`, один ассет `win64_materialgram_v7.5.4.1.zip`.

- [ ] **Step 4: Скачать релизный ассет и проверить версию/содержимое**

```powershell
New-Item -ItemType Directory -Force C:\Temp\opencode\smoke | Out-Null
gh release download v7.5.4.1 --repo bazzdug-arch/materialgram --pattern "win64_materialgram_v7.5.4.1.zip" --dir C:\Temp\opencode\smoke
Expand-Archive -Path C:\Temp\opencode\smoke\win64_materialgram_v7.5.4.1.zip -DestinationPath C:\Temp\opencode\smoke\app -Force
(Get-Item C:\Temp\opencode\smoke\app\materialgram.exe).VersionInfo | Format-List FileVersion,ProductVersion,FileDescription,CompanyName,ProductName,LegalCopyright
(Get-Item C:\Temp\opencode\smoke\app\Updater.exe).VersionInfo | Format-List FileVersion,ProductVersion,FileDescription,CompanyName,ProductName,LegalCopyright
```

Ожидание: `FileVersion` и `ProductVersion` = `7.5.4.1`; `FileDescription` = `materialgram` (Updater: `materialgram Updater`); `CompanyName` = `kukuruzka`; `ProductName` = `materialgram`.

- [ ] **Step 5: Smoke-запуск exe**

```powershell
$p = Start-Process -FilePath C:\Temp\opencode\smoke\app\materialgram.exe -ArgumentList '-workdir','C:\Temp\opencode\smoke\workdir' -PassThru
Start-Sleep -Seconds 20
$p.Refresh()
"HasExited=$($p.HasExited) ExitCode=$(if ($p.HasExited) { $p.ExitCode } else { 'n/a' }) Title=$($p.MainWindowTitle)"
Get-Process materialgram -ErrorAction SilentlyContinue | Select-Object Id,MainWindowTitle,Responding
Stop-Process -Id $p.Id -Force -ErrorAction SilentlyContinue
```

Ожидание: `HasExited=False`, процесс `materialgram` жив, заголовок окна не пустой (например `materialgram`), приложение не падает.
Помнить: тестовые API-креды могут не дать залогиниться (см.
`docs/api_credentials.md` и риски в спеке) — smoke-тест проверяет только запуск и стартовый экран.

- [ ] **Step 6: Очистка временных файлов**

```powershell
Remove-Item -Recurse -Force C:\Temp\opencode\materialgram-probe -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force C:\Temp\opencode\materialgram-work -ErrorAction SilentlyContinue
```

(каталоги `logs`, `artifacts`, `smoke` можно оставить как доказательства проверки; при желании удалить и их после фиксации результатов).

### Self-Review (выполнено при составлении плана)

- **Покрытие спеки:** все пункты спеки покрыты: lib_ui-форк (Task 1), merge и разрешение конфликтов (Task 2), секреты/CI-проверка (Task 3), main/тег/сборка (Task 4), релиз и smoke-проверка (Task 5).
- **Плейсхолдеры:** TBD/TODO отсутствуют; все разрешения конфликтов указаны конкретными значениями/кодом.
- **Согласованность имён:**
  - ветка `feat/update-7.5.4`, worktree `D:\Git\materialgram\.worktree\feat-update-7.5.4`;
  - версия `7.5.4.1`, `AppVersion = 501000024`, тег `v7.5.4.1`;
  - upstream-коммиты: tdesktop `be80088b699f1e9e3f1a1c1f9cc7302d97978441`, lib_ui `606f5420a4c305547ad892b9377e0420fc7482c4`;
  - артефакт Actions: `materialgram x64`; ассет релиза: `win64_materialgram_v7.5.4.1.zip`.
