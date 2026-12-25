# Блок Бум — взрывай блоки! 💥

Аркадная головоломка на React + TypeScript: жми на группу из двух и более одинаковых
блоков — она взрывается, верхние блоки падают вниз, пустые столбцы сдвигаются влево.
Играется в браузере и на Android (отдельное приложение через Capacitor).

## Быстрый старт на Windows

В корне проекта лежат три файла — запускай их двойным кликом:

| Файл            | Что делает                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------- |
| `install.cmd`   | Проверяет Node.js (при отсутствии предложит поставить через winget), затем `npm install` и `npm run build` |
| `start.bat`     | Открывает игру в браузере (готовый `dist\index.html`, Node.js не нужен)                     |
| `Build-apk.cmd` | Собирает APK для Android: `apk\blockboom-debug.apk`                                         |

Порядок: `install.cmd` → `start.bat` (поиграть) и/или `Build-apk.cmd` (собрать APK).

Если Windows покажет предупреждение «Система защиты…» (SmartScreen) — нажми
«Подробнее» → «Выполнить в любом случае».

### Режимы `start.bat`

```bat
start.bat          :: открыть игру (dist\index.html), Node.js не нужен
start.bat dev      :: дев-сервер Vite с горячей перезагрузкой (http://localhost:5173)
start.bat serve    :: мини-сервер для dist (нужен только Node.js)
start.bat help     :: справка
```

### Режимы `Build-apk.cmd`

```bat
Build-apk.cmd          :: APK для установки на телефон: apk\blockboom-debug.apk
Build-apk.cmd bundle   :: AAB для Google Play: apk\blockboom-release.aab (нужно подписать)
Build-apk.cmd help     :: справка
```

`Build-apk.cmd` — тонкая обёртка над `scripts\build-apk.mjs` (Node.js). Скрипт сам:

1. ставит зависимости, если нет `node_modules` (`npm install`);
2. собирает веб-версию (`npm run build`);
3. создаёт Android-проект, если папки `android` нет (`npx cap add android`), иначе синхронизирует (`npx cap sync android`);
4. перерисовывает иконки, adaptive-icon и splash в стиле игры (`scripts/make-android-assets.mjs`);
5. **восстанавливает `gradle-wrapper.jar`**, если бинарник потерялся при копировании проекта (берёт из шаблона Capacitor), и выставляет права на `gradlew`;
6. ищет подходящий **JDK 17–23** (лучше 21), проверяет Android SDK, пишет `android/local.properties`;
7. если в пути проекта есть кириллица или другие не-ASCII символы (Android Gradle Plugin так не умеет) —
   собирает копию проекта во временной ASCII-папке (`%TEMP%\blockboom-build`), а готовый файл кладёт
   в `apk\` рядом с проектом. Дополнительно прописывает `android.overridePathCheck=true` в `gradle.properties`;
8. запускает `gradlew assembleDebug` и копирует результат в `apk\blockboom-debug.apk`.

При первом запуске Gradle скачивает свои зависимости (5–15 минут), дальше сборка занимает секунды.

То же самое из терминала: `npm run android:apk`. Только иконки: `npm run android:assets`.
## Сборка APK: что нужно установить

| Компонент   | Версия / где взять                                                                 |
| ----------- | ---------------------------------------------------------------------------------- |
| Node.js     | 20 или новее — https://nodejs.org/                                                 |
| JDK         | **17–23**, лучше **21**. JDK 24 и 25 не подходят: Gradle 8.11.1 на них не работает. Входит в Android Studio или https://adoptium.net/ |
| Android SDK | platform 35, platform-tools; build-tools Gradle докачает сам, если лицензии приняты — ставится вместе с Android Studio |
| Переменные  | `ANDROID_HOME` (обычно `%LOCALAPPDATA%\Android\Sdk`). `JAVA_HOME` не обязателен: скрипт сам найдёт подходящий JDK, включая `jbr` из Android Studio |

Проще всего: поставить **Android Studio** (Ladybug 2024.2 или новее) — в ней уже есть
JDK 21 и Android SDK. Скрипт сам найдёт `jbr` из Android Studio, если в системе нет
подходящей Java, и `%LOCALAPPDATA%\Android\Sdk`.

Чистая установка без Android Studio:

```powershell
winget install OpenJS.NodeJS.LTS
winget install EclipseAdoptium.Temurin.21.JDK
# Android cmdline-tools: https://developer.android.com/studio#command-line-tools-only
sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"
sdkmanager --licenses
```

### Установка APK на телефон

1. Скопируй `apk\blockboom-debug.apk` на телефон (кабель, облако, Telegram).
2. Открой файл на телефоне, разреши установку из неизвестных источников.
3. Либо по USB с включённой отладкой: `adb install -r apk\blockboom-debug.apk`.

APK из `Build-apk.cmd` подписан отладочным ключом — для себя и друзей этого достаточно.
Для Google Play нужен release-ключ и `Build-apk.cmd bundle`.

### Что уже настроено в Android-проекте

- `capacitor.config.json`: `appId = ru.blockboom.app`, имя «Блок Бум», `webDir = dist`.
- Иконки приложения (адаптивная, круглая, foreground) и splash-экраны рисуются
  скриптом `scripts/make-android-assets.mjs` — чистый Node.js без зависимостей и без Python,
  около 2 секунд. Запуск вручную: `npm run android:assets`.
- Тёмный splash на Android 12+ через `windowSplashScreenBackground`
  и `windowSplashScreenAnimatedIcon` в `android/app/src/main/res/values/styles.xml`.
- `minSdk 23` (Android 6+), `targetSdk 35` (Android 15), разрешение только INTERNET.
- Папку `android/` можно удалить — `Build-apk.cmd` создаст её заново (`npx cap add android`)
  и заново нарисует иконки, splash и тёмную тему запуска.

## Без Windows / без скриптов

- **Совсем без Node.js:** открой `dist\index.html` двойным кликом в Chrome / Edge /
  Firefox / Safari — вся игра в одном файле, интернет и сервер не нужны.
- **Через терминал:**

```powershell
npm run serve                  # мини-сервер для dist, зависимости не нужны
npm install                    # один раз: скачать зависимости в node_modules
npm run dev                    # дев-сервер: http://localhost:5173
npm start                      # то же, что dev, но сразу открывает браузер
npm run build                  # собрать dist\index.html
npm run android:apk            # собрать APK (то же, что Build-apk.cmd)
npm run android:apk -- --bundle  # собрать AAB для Google Play
npm run android:assets         # перерисовать иконки и splash
npx cap sync android           # обновить Android-проект вручную
```

Нужен [Node.js](https://nodejs.org/) 20+ (рекомендуется 22 или новее).

## Если что-то не запускается

**`"vite" не является внутренней или внешней командой`** — в папке нет `node_modules`.
Запусти `install.cmd` (или `npm install`) в папке с `package.json`. Либо просто открой
`dist\index.html`.

**`Missing script: "start"`** — открыт старый `package.json`: убедись, что ты в папке
проекта (рядом должны быть `src\App.tsx`, `dist\index.html`, `install.cmd`).

**Проверить, где ты:**

```powershell
dir package.json
dir dist\index.html
dir node_modules
```

**`npm.ps1 cannot be loaded because running scripts is disabled…`** — один раз:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

или запускай команды в `cmd.exe`. Скриптам `install.cmd` / `start.bat` / `Build-apk.cmd`
это ограничение не мешает — они работают в `cmd`.

**`npm install` падает** — проверь интернет/прокси, попробуй `npm cache clean --force`
и запусти `install.cmd` снова. Поиграть при этом можно сразу: `dist\index.html`.

**`Не найден подходящий JDK: Gradle 8.11 работает на Java 17–23 (не на 24+)`**
(например, в системе стоит только **JDK 25**) — Gradle 8.11.1 не запускается на Java 24 и 25.
Поставь JDK 21: `winget install EclipseAdoptium.Temurin.21.JDK` или Android Studio.
Скрипт сам выберет подходящий JDK, даже если по умолчанию в системе стоит неподходящий:
он проверяет `JAVA_HOME`, `C:\Program Files\Eclipse Adoptium\jdk-*`, `C:\Program Files\Java\jdk-*`,
`~/.jdks`, `jbr` из Android Studio и `java` из PATH.

**`Your project path contains non-ASCII characters`** — путь к проекту с кириллицей
(например, `D:\Новая папка (6)\1`): Android Gradle Plugin отказывается так собирать.
`Build-apk.cmd` обходит это сам — собирает во временной ASCII-папке и кладёт APK в `apk\`
проекта. Если запускаете Gradle вручную, сначала выполните `npm run android:apk`
(он подготовит сборку) или перенесите проект в путь из латиницы, например `D:\blockboom`.

**`Could not find or load main class org.gradle.wrapper.GradleWrapperMain`** — потерялся
бинарник `android\gradle\wrapper\gradle-wrapper.jar` (так бывает, когда проект копируют
без двоичных файлов). `Build-apk.cmd` лечит это сам: восстанавливает jar из шаблона
Capacitor. Если запускаете Gradle вручную — сначала выполните `npm run android:apk`.

**`SDK location not found` / `ANDROID_HOME`** — установи Android Studio или
cmdline-tools, задай `ANDROID_HOME=%LOCALAPPDATA%\Android\Sdk` и прими лицензии:
`sdkmanager --licenses`.

**Порт занят** — `npm run dev -- --port 5174` или `npm run serve -- --port=4180`.

## Управление

- **Мышь / тач**: нажми на группу из 2+ одинаковых блоков — она взорвётся. При наведении
  мыши группа подсвечивается, остальные блоки приглушаются, показывается размер и очки.
- **Клавиатура**: `Tab` — встать на игровое поле (курсор сразу встанет на самую большую
  группу), стрелки — выбрать блок, `Enter` или `Пробел` — взорвать группу.

## Правила

1. Группа — это одинаковые блоки, соприкасающиеся по вертикали или горизонтали.
2. Очки: `размер × (размер + 1) × 5` → ×2 даёт 30, ×5 — 150, ×10 — 550.
3. Очистил всю доску — бонус `400 + 200 × раунд`, дополнительная жизнь
   и переход в следующий раунд (доска новая, цветов больше: 3 → 4 → 5 → 6).
4. Ходов нет, а блоки остались — теряешь жизнь. Жизней три, закончились — партия окончена.
5. Рекорд сохраняется в браузере (`localStorage`), у каждой вкладки свой.

## Технологии

React 19, TypeScript, Vite 7, Tailwind CSS 4, `vite-plugin-singlefile`,
Capacitor 7 (Android). Звук синтезируется через WebAudio (без внешних файлов),
графика — чистый CSS и SVG.

## Структура

```
install.cmd            — установка всего нужного для сборки (Windows)
start.bat              — запуск игры (Windows): обычный, dev, serve, help
Build-apk.cmd          — сборка APK/AAB (Windows), обёртка над scripts/build-apk.mjs
capacitor.config.json  — настройки Android-приложения
apk/                   — готовый APK после Build-apk.cmd
dist/index.html        — готовая веб-игра одним файлом
scripts/serve.mjs      — мини-сервер для dist без зависимостей
scripts/make-android-assets.mjs — иконки и splash для Android (Node.js)
scripts/build-apk.mjs  — вся логика сборки APK: окружение, Gradle, копирование APK
android/               — нативный проект Capacitor (можно пересоздать)
src/
  App.tsx              — экран игры, состояние, эффекты
  components/          — доска, самоцветы, модальные окна, иконки
  game/
    logic.ts           — поле, группы, гравитация, очки
    reducer.ts         — состояния партии: раунды, жизни
    theme.ts           — палитра и глифы блоков
    sound.ts           — звуки на WebAudio
  index.css            — стили и анимации
```
