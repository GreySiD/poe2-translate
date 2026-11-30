# PoE2 Translate

[![Скачать / Download](https://img.shields.io/github/v/release/GreySiD/poe2-translate?label=%D1%81%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20%2F%20download&color=c8a063)](https://github.com/GreySiD/poe2-translate/releases/latest) [![Скачивания / Downloads](https://img.shields.io/github/downloads/GreySiD/poe2-translate/total?label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9%20%2F%20downloads&color=8fbf6a)](https://github.com/GreySiD/poe2-translate/releases)

**[Русский](#русский) · [English](#english)**

![Перевод предмета / Item translation](docs/images/item-unique-belt.jpg)

---

## Русский

### Что это и для кого

PoE2 Translate — переводчик подсказок для **Path of Exile 2**. Наведите курсор на предмет, камень, пассивку или любой текст в игре, нажмите горячую клавишу — рядом появится окно с переводом на русский (или другой язык игры).

Программа для тех, кто хочет играть **на английском** — чтобы понимать сообщество, гайды, торговлю и названия, — но иногда спотыкается о длинное описание уникального предмета, хитрый модификатор или формулировку пассивки. Не нужно переключать язык игры или искать перевод в интернете: одна клавиша — и всё понятно.

Особенно пригодится новичкам и тем, кто не уверен в своём английском.

### Откуда берётся перевод

Перевод **не машинный** и не придуман программой. При запуске PoE2 Translate читает файлы локализации из вашей установленной игры и собирает из них словарь: названия предметов, модификаторы, описания умений, пассивок, интерфейса, квестов. После обновления игры словарь пересобирается автоматически.

Программа только **сопоставляет** английский текст с тем, что уже есть в официальных переводах Grinding Gear Games. Вы видите ровно ту формулировку, которую увидели бы, переключив игру на русский. Если такого текста в переводах игры нет, он остаётся на английском.

Файлы игры только читаются — программа ничего в них не меняет и не вмешивается в работу игры.

### Режимы перевода

#### 1. Предметы из инвентаря, склада и торговли — точный перевод

Короткое нажатие горячей клавиши, когда курсор на предмете. Программа просит игру скопировать предмет (одно нажатие Ctrl+C) и переводит полученный текст. Перевод **точный, без искажений**: цифры, модификаторы, требования, флейвор-текст — всё берётся из данных игры. Так же копируются и камни умений.

Оформление окна повторяет игровое: цвет рамки по редкости, разделители, цвета свойств (пример — в начале страницы).

![Валюта](docs/images/item-currency.jpg)

![Камень умения](docs/images/skill-gem.jpg)

#### 2. Умения, дерево пассивок, сайты (poe.ninja и др.) — распознавание экрана

Не всё в игре можно скопировать: камни поддержки в панели умений, пассивки, диалоги, подсказки на сторонних сайтах. В этом случае то же **короткое нажатие** делает снимок экрана вокруг курсора, распознаёт английский текст и сам находит подсказку — а затем переводит её по словарю игры. Цвет рамки и заголовка подбирается по цвету текста на экране.

![Камень поддержки](docs/images/skill-support-gem.jpg)

![Пассивка дерева умений](docs/images/passive-tree.jpg)

![Ключевая пассивка](docs/images/passive-notable.jpg)

![Окно игры](docs/images/game-dialog.jpg)

Работает и вне игры — например, на poe.ninja:

![poe.ninja](docs/images/ninja-headhunter.jpg)

#### 3. Конкретный участок экрана — выделение удержанием клавиши

Когда на экране много подсказок сразу (например, список товаров на торговом сайте), программа может взять не ту. Для этого **удерживайте горячую клавишу** дольше секунды: экран «замораживается» и затемняется, под курсором появляется рамка.

- клик — перевести то, что в рамке;
- колесо мыши — изменить размер рамки;
- протяните мышью — нарисовать свою область;
- правый клик или Esc — отмена.

Размер рамки запоминается до следующего раза. Экран замораживается, поэтому подсказки сайтов, исчезающие при нажатии клавиш, не пропадают.

![Выделение предмета на торговом сайте](docs/images/trade-selection.jpg)

![Перевод выделенного предмета](docs/images/trade-selection-result.jpg)

Бонус: так можно перевести и интерфейс — кнопки, квесты, надписи.

![Выделение квеста](docs/images/quest-selection.jpg)

![Перевод квеста](docs/images/quest-result.jpg)

#### Точность распознавания экрана

Режимы 2 и 3 читают текст с картинки, поэтому **примерно 5% строк могут распознаться неточно** — особенно мелкий шрифт, подчёркнутые слова на сайтах или текст поверх яркого фона. Такие строки показываются как есть, на английском, тем же цветом, что и в оригинале, — чтобы было видно, что их перевести не удалось. Остальная подсказка переводится как обычно.

![Пример неточного распознавания](docs/images/ninja-spear.jpg)

Режим 1 (копирование предмета) этой проблемы не имеет — там перевод всегда точный.

#### Работа с окном перевода

- окно можно перетащить за заголовок;
- оно скрывается по Esc, по клику вне окна или если увести курсор далеко (расстояние настраивается).

### Установка

**Требования**

- Windows 10 или 11, 64-бит;
- Path of Exile 2 из **Steam**, язык игры — английский (отдельный клиент с сайта pathofexile.com пока не поддерживается);
- режим экрана игры — «Оконный полноэкранный» или «Оконный»: в эксклюзивном полноэкранном режиме окно перевода не видно поверх игры;
- для режимов 2 и 3 — английский язык распознавания текста Windows (обычно уже есть; если нет — программа подскажет и поможет установить).

**Запуск**

1. Скачайте со страницы [Releases](../../releases) установщик `PoE2-Translate-Setup-*.exe` или портабл-версию, не требующую установки, `PoE2-Translate-*-portable.exe`.
2. Программа не подписана сертификатом, поэтому Windows SmartScreen может показать «Windows защитила ваш компьютер». Нажмите «Подробнее» → «Выполнить в любом случае».
3. При первом запуске программа найдёт игру и минуту-две будет собирать словарь (нужен интернет: скачивается открытая схема таблиц игры с GitHub) — прогресс виден в окне настроек и в подсказке значка в трее.
4. Программа живёт в трее (у часов). Двойной клик по значку — настройки.

Горячая клавиша по умолчанию — **Ctrl+T**. Пока программа запущена, это сочетание занято ею во всех программах (например, в браузере Ctrl+T больше не открывает новую вкладку) — при желании его можно сменить в настройках.

### Настройки

![Настройки](docs/images/settings.jpg)

**Проверка системы** — вверху окна. Показывает, всё ли готово к работе: найдена ли игра, собран ли словарь, свободна ли горячая клавиша, работает ли распознавание текста, не мешает ли режим экрана игры. У каждой проблемы написано, что сделать.

**Игра**

- **Папка Path of Exile 2** — где установлена игра. Обычно находится автоматически (в том числе во всех библиотеках Steam).
- **Язык перевода** — любой язык, на который официально переведена игра.

**Горячая клавиша**

- **Сочетание клавиш** — кликните в поле и нажмите нужное сочетание.
- **Удержание клавиши** — включает режим выделения участка экрана (режим 3) и задаёт, сколько секунд держать клавишу.
- **Распознавать подсказку с экрана** — режим 2: если предмет не скопировался (пассивки, панель умений, сайты), распознавать экран.

Окно перевода появляется **только** по нажатию этой горячей клавиши — программа не следит за буфером обмена и экраном в фоне.

**Отображение**

- **Показывать английский оригинал** — над каждой строкой перевода мелким шрифтом виден исходный текст.
- **Скрывать окно, когда курсор уходит далеко** — и на сколько пикселей можно отвести курсор.
- **Скрывать окно при клике вне его.**
- **Размер шрифта** окна перевода.

**Кнопки**

- **Пересобрать данные** — заново прочитать файлы игры (если перевод выглядит устаревшим).
- **Сохранить** — применить настройки.

### Если что-то не работает

- Откройте настройки — блок «Проверка системы» показывает большинство проблем и способы их решения.
- **Предмет не копируется, хотя курсор на нём** — проверьте, не запущена ли игра от имени администратора (тогда запустите и программу от имени администратора).
- **Антивирус ругается или удалил файлы** — программа отслеживает клавиатуру, чтобы узнать, удерживается ли горячая клавиша, и это похоже на поведение кейлоггера. Добавьте папку программы в исключения. Скачанный файл можно проверить на [VirusTotal](https://www.virustotal.com/) и сверить его SHA-256 с указанным в описании релиза.
- Журнал работы: `%APPDATA%\poe2-translate\log.txt` — приложите его, если сообщаете об ошибке.

### Лицензия

[MIT](LICENSE) — программу можно свободно использовать и распространять.

*This product isn't affiliated with or endorsed by Grinding Gear Games in any way.* Этот продукт никак не связан с Grinding Gear Games и не одобрен ею.

Path of Exile 2 и все тексты и переводы игры принадлежат Grinding Gear Games. Программа не содержит данных игры — она читает их из вашей установленной копии. Используйте сторонние программы на свой страх и риск.

---

## English

### What it is and who it's for

PoE2 Translate is a tooltip translator for **Path of Exile 2**. Hover over an item, gem, passive or any text in the game, press a hotkey, and a window with the translation appears next to it — in Russian or any other language the game is localized to.

It is made for players who want to play **in English** — to follow the community, guides, trade and item names — but sometimes stumble over a long unique description, a tricky modifier or the wording of a passive. No need to switch the game language or search the web: one key and it's clear.

It is especially helpful for newcomers and players who aren't confident in their English.

> The program interface is currently in Russian.

### Where the translation comes from

The translation is **not machine translation** and is not made up by the program. On start, PoE2 Translate reads the localization files of your installed game and builds a dictionary from them: item names, modifiers, skill, passive, interface and quest texts. After a game update the dictionary is rebuilt automatically.

The program only **matches** English text against what already exists in Grinding Gear Games' official translations. You see exactly the wording you would see after switching the game to that language. If a text has no official translation, it stays in English.

Game files are only read — the program never changes them and does not interfere with the game.

### Translation modes

#### 1. Items from inventory, stash and trade — exact translation

A short press of the hotkey while hovering an item. The program asks the game to copy the item (a single Ctrl+C) and translates the copied text. The translation is **exact**: numbers, modifiers, requirements and flavour text all come from the game data. Skill gems are copied the same way.

The window looks like the game's own tooltip: frame colour by rarity, separators, property colours (see the example at the top of the page).

![Currency](docs/images/item-currency.jpg)

![Skill gem](docs/images/skill-gem.jpg)

#### 2. Skills, passive tree, websites (poe.ninja etc.) — screen recognition

Not everything in the game can be copied: support gems in the skill panel, passives, dialogs, tooltips on third-party websites. In that case the same **short press** captures the screen around the cursor, recognizes the English text, finds the tooltip on its own and translates it using the game's dictionary. The frame and title colours are picked from the text colour on screen.

![Support gem](docs/images/skill-support-gem.jpg)

![Passive tree](docs/images/passive-tree.jpg)

![Notable passive](docs/images/passive-notable.jpg)

![Game dialog](docs/images/game-dialog.jpg)

It works outside the game too — for example, on poe.ninja:

![poe.ninja](docs/images/ninja-headhunter.jpg)

#### 3. A specific part of the screen — select by holding the hotkey

When there are many tooltips on screen at once (for example, a list of items on the trade site), the program may pick the wrong one. **Hold the hotkey** for more than a second: the screen freezes and dims, and a selection frame appears under the cursor.

- click — translate what's inside the frame;
- mouse wheel — resize the frame;
- drag — draw your own area;
- right click or Esc — cancel.

The frame size is remembered for next time. Because the screen is frozen, website tooltips that disappear on key presses stay in place.

![Selecting an item on the trade site](docs/images/trade-selection.jpg)

![Translation of the selected item](docs/images/trade-selection-result.jpg)

Bonus: this also translates the interface — buttons, quests, labels.

![Selecting a quest](docs/images/quest-selection.jpg)

![Quest translation](docs/images/quest-result.jpg)

#### Screen recognition accuracy

Modes 2 and 3 read text from an image, so **about 5% of lines may be recognized incorrectly** — especially small fonts, underlined words on websites or text over a bright background. Such lines are shown as is, in English, in the same colour as the original, so you can see they couldn't be translated. The rest of the tooltip is translated as usual.

![Example of imperfect recognition](docs/images/ninja-spear.jpg)

Mode 1 (copying an item) doesn't have this issue — its translation is always exact.

#### The translation window

- drag it by its title;
- it hides on Esc, on a click outside it, or when the cursor moves far away (the distance is configurable).

### Installation

**Requirements**

- Windows 10 or 11, 64-bit;
- Path of Exile 2 from **Steam**, game language set to English (the standalone client from pathofexile.com isn't supported yet);
- game display mode "Windowed Fullscreen" or "Windowed": in exclusive fullscreen the translation window can't be shown over the game;
- for modes 2 and 3 — the English Windows text recognition language (usually already installed; if not, the program tells you and helps to install it).

**Getting started**

1. Download from the [Releases](../../releases) page either the installer `PoE2-Translate-Setup-*.exe` or the portable `PoE2-Translate-*-portable.exe` (no installation).
2. The program isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click "More info" → "Run anyway".
3. On first start the program finds the game and spends a minute or two building the dictionary (internet is required: the open game table schema is downloaded from GitHub) — progress is shown in the settings window and the tray icon tooltip.
4. The program lives in the system tray. Double-click its icon to open the settings.

The default hotkey is **Ctrl+T**. While the program is running, this combination is taken in all applications (for example, Ctrl+T no longer opens a new browser tab) — you can change it in the settings.

### Settings

![Settings](docs/images/settings.jpg)

**System check** — at the top of the window. Shows whether everything is ready: the game is found, the dictionary is built, the hotkey is free, text recognition works, the game display mode is suitable. Each problem comes with instructions.

**Game**

- **Path of Exile 2 folder** — where the game is installed. Usually detected automatically (including all Steam libraries).
- **Translation language** — any language the game is officially localized to.

**Hotkey**

- **Key combination** — click the field and press the combination you want.
- **Hold the key** — enables screen-area selection (mode 3) and sets how many seconds to hold the key.
- **Recognize the tooltip from the screen** — mode 2: if the item couldn't be copied (passives, skill panel, websites), recognize the screen.

The translation window appears **only** when you press this hotkey — the program doesn't watch the clipboard or the screen in the background.

**Display**

- **Show the English original** — the source text is shown in small print above each translated line.
- **Hide the window when the cursor moves far away** — and how many pixels away.
- **Hide the window on a click outside it.**
- **Font size** of the translation window.

**Buttons**

- **Rebuild data** — re-read the game files (if the translation looks outdated).
- **Save** — apply the settings.

### Troubleshooting

- Open the settings — the "System check" block shows most problems and how to fix them.
- **The item isn't copied even though the cursor is on it** — check whether the game runs as administrator (if so, run the program as administrator too).
- **Antivirus complains or deleted files** — the program watches the keyboard to know whether the hotkey is held, which looks like keylogger behaviour. Add the program folder to the exclusions. You can check the downloaded file on [VirusTotal](https://www.virustotal.com/) and compare its SHA-256 with the one in the release notes.
- Log file: `%APPDATA%\poe2-translate\log.txt` — attach it when reporting a bug.

### License

[MIT](LICENSE) — you are free to use and distribute the program.

*This product isn't affiliated with or endorsed by Grinding Gear Games in any way.*

Path of Exile 2 and all of its texts and translations are the property of Grinding Gear Games. The program contains no game data — it reads it from your installed copy. Use third-party tools at your own risk.
