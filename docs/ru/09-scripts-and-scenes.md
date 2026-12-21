# 9. Сценарии тест-сцен и релизный конвейер

Волна W9. Здесь разобраны PowerShell-сценарии из `scripts/`, общие библиотеки из `tools/`, релизный конвейер
`tools/release.py`, приватный guard `tools/audit_public_release.py`, каталог сцен `SceneCatalog.json` и реестр
публичных файлов `release/source-files.txt`. Документ отвечает на три вопроса: в каком порядке каждый сценарий
трогает файлы игры, какие границы у публичного экспорта и чем эти границы охраняются.

## Содержание

1. [Что покрывает волна и чего она не заменяет](#1-что-покрывает-волна-и-чего-она-не-заменяет)
2. [Площадь волны и как она измерялась](#2-площадь-волны-и-как-она-измерялась)
3. [От кнопки панели до процесса PowerShell](#3-от-кнопки-панели-до-процесса-powershell)
4. [Точка входа запуска и разбор каталога](#4-точка-входа-запуска-и-разбор-каталога)
5. [Контракт SceneCatalog.json](#5-контракт-scenecatalogjson)
6. [Диспетчер Invoke-Scene и соответствие родов сценариям](#6-диспетчер-invoke-scene-и-соответствие-родов-сценариям)
7. [Общий каркас прогона в SceneDisplay.ps1](#7-общий-каркас-прогона-in-scenedisplayps1)
8. [Пять независимых реализаций резерва](#8-пять-независимых-реализаций-резерва)
9. [Borderlands 2: стресс-сцена](#9-borderlands-2-стресс-сцена)
10. [Borderlands 2: доказательство допуска, захват и очистка](#10-borderlands-2-доказательство-допуска-захват-и-очистка)
11. [Metro: сценарий со встроенным оконным кликером](#11-metro-сценарий-со-встроенным-оконным-кликером)
12. [Metro: огневой тейк и реплей-окно](#12-metro-огневой-тейк-и-реплей-окно)
13. [Mafia II: Mode 3 и семплинг через ParCtl](#13-mafia-ii-mode-3-и-семплинг-через-parctl)
14. [Mirror's Edge: приватный пакет и быстрый запуск](#14-mirrors-edge-приватный-пакет-и-быстрый-запуск)
15. [Arkham City: остановка по неподвижной картинке и распознавание экрана](#15-arkham-city-остановка-по-неподвижной-картинке-и-распознавание-экрана)
16. [Arkham GOTY и Cryo: два оставшихся маршрута](#16-arkham-goty-и-cryo-два-оставшихся-маршрута)
17. [Включения Mode 3 без замера](#17-включения-mode-3-без-замера)
18. [Конвейер tools/release.py в семь шагов](#18-конвейер-toolsreleasepy-в-семь-шагов)
19. [Приватный guard и что он ловит](#19-приватный-guard-и-что-он-ловит)
20. [Границы публичного экспорта](#20-границы-публичного-экспорта)
21. [Тесты, охраняющие границы](#21-тесты-охраняющие-границы)
22. [Дефолты потоков в сценариях и точки правки](#22-дефолты-потоков-в-сценариях-и-точки-правки)
23. [Интерфейсы, файлы и форматы волны](#23-интерфейсы-файлы-и-форматы-волны)
24. [Риски и находки](#24-риски-и-находки)
25. [Связь с этапом поддержки и следующими волнами](#25-связь-с-этапом-поддержки-и-следующими-волнами)

## 1. Что покрывает волна и чего она не заменяет

Волна описывает исполнительскую обвязку: то, что происходит вокруг игры, а не внутри неё. Протокол общего памяти `ParCtl` размечен в волне 2, поведение хуков — в волнах 3–7, классы панели — в волне 8. Здесь к ним добавляются три
вещи: порядок файловых изменений каждой тест-сцены, конвейер, который превращает репозиторий в два архива, и
механизм, который не даёт приватному содержимому попасть в эти архивы.

Чего волна не заменяет:

- она не утверждает, что сцена действительно запускается на этом стенде: Steam не установлен, игр нет, поэтому
  последовательности сняты со страницы кода, а не из живого прогона;
- она не описывает физику эффектов — за это отвечают документы 4–6;
- числа производительности из `performance.csv`, `report.json` и снимков экрана здесь трактуются только как данные,
  которые сценарий умеет собирать; измеренных значений на стенде в этом документе нет.

## 2. Площадь волны и как она измерялась

Список файлов и число строк сняты по дереву форка в этом же ходе, до записи документа: `wc -l`, а для файла, записанного одной строкой без перевода в конце, — фактическое число строк. Всего 34 файла,
**5 577 строк**.

| Группа | Файлы | Строки |
| --- | --- | --- |
| Каталог и реестр входа | `SceneCatalog.json` 60, `release/source-files.txt` 242 | 302 |
| Точка входа и общая библиотека | `scripts/FixPhysx_SceneLauncher.ps1` 335, `tools/SceneDisplay.ps1` 280, `tools/GamePaths.ps1` 59 | 674 |
| Сценарии сцен | `Metro_TestScene.ps1` 532, `BL2_StressScene.ps1` 452, `ArkhamCity_Benchmark.ps1` 421, `ArkhamGOTY_Benchmark_Direct_TEST.ps1` 319, `Mafia2_TestMode3.ps1` 298, `ME_TestMode3.ps1` 226, `Cryo_TestScene.ps1` 139, `ME_EnableEnhanced.ps1` 96, `BL2_EnableEnhanced.ps1` 35 | 2 518 |
| Релизный конвейер и guard | `tools/release.py` 408, `tools/audit_public_release.py` 190, `release/verify_resources.ps1` 40, `release/run_checks.ps1` 12 | 650 |
| Вспомогательные инструменты | `tools/me_glass_asset.ps1` 158, `tools/me_quick_launch.ps1` 125, `tools/PhysXCallCapture.cs` 91, `tools/vsenv.bat` 11 | 385 |
| Манифесты реплеев | `scripts/takes/bl2_fridge.json` 1, `mafia2_distillery.json` 13, `mafia2_distillery_targets.json` 18, `metroll_revolution_wall.json` 57 | 89 |
| Тесты границы и логики | `scripts/mode_switch_test.cs` 360, `scripts/test_release.py` 307, `scripts/test_release_privacy.py` 93, `scripts/test_shortcuts.ps1` 101, `scripts/test_game_paths.ps1` 30, `scripts/shortcuts_test.c` 38, `scripts/build_shortcuts_test.bat` 8, `scripts/Show-OffscreenForm.ps1` 22 | 959 |

Три наблюдения по структуре площади. Первый: суммарный объём исполнительских сценариев больше, чем весь код панели
(`tools/UnhobbleX` — 9 839 строк вместе с дизайнерами и ресурсами), и почти вдвое больше, чем слой оверлея. Второй:
из 2 518 строк сценариев на долю Metro и Borderlands 2 приходится 984 строки — это самые сложные маршруты. Третий:
тестов на 959 строк, то есть примерно треть от сценариев, и почти все они проверяют границы публикации, а не
поведение игр.

```mermaid
flowchart TB
  subgraph PANEL[Панель]
    SC[Scenes.cs читает каталог и список файлов]
  end
  subgraph RUN[Исполнительский слой]
    LA[FixPhysx_SceneLauncher.ps1 точка входа]
    SD[SceneDisplay.ps1 резерв и восстановление]
    GP[GamePaths.ps1 поиск игр]
    S1[Девять сценариев сцен]
  end
  subgraph PUB[Публичный контур]
    REL[tools/release.py конвейер]
    AUD[audit_public_release.py guard]
    VR[verify_resources.ps1]
    RC[run_checks.ps1]
  end
  subgraph TESTS[Тесты границы]
    TR[test_release.py]
    TP[test_release_privacy.py]
    MS[mode_switch_test.cs]
  end
  SC --> LA
  LA --> SD
  LA --> GP
  LA --> S1
  S1 --> SD
  SC --> REL
  REL --> AUD
  REL --> VR
  REL --> RC
  REL --> TR
  REL --> TP
  RC --> MS
```

## 3. От кнопки панели до процесса PowerShell

Панель не вызывает сценарий напрямую из своей папки. Сначала она проверяет, что каждый обязательный файл присутствует
и читается, потом решает, откуда запускать.

`SceneFiles` в `tools/UnhobbleX/Scenes.cs:85` перечисляет 15 файлов: каталог сцен, сам loader, обе библиотеки
`tools/SceneDisplay.ps1` и `tools/GamePaths.ps1`, съёмщик вызовов `tools/PhysXCallCapture.cs`, генератор пакета
`tools/me_glass_asset.ps1` и все девять сценариев. `OptionalSceneFiles` из `tools/UnhobbleX/Scenes.cs:94` содержит
ровно один файл — быстрый запуск Mirror's Edge, и комментарий в `tools/UnhobbleX/Scenes.cs:90` объясняет причину:
этот запуск патчит исполняемый файл игры в памяти, что задет эвристики антивирусов, поэтому загрузки оставляют его
вне архива, а игрок может вернуть его из репозитория вручную.

Ветка привилегий в `tools/UnhobbleX/Scenes.cs:112`: без прав администратора сценарии запускаются прямо из папки
`UnhobbleX-files`. При повышенных правах панель копирует их в каталог, доступный на запись только администраторам —
`ProgramData\UnhobbleX\scenes\<id сборки>` (`tools/UnhobbleX/Scenes.cs:116`). Смысл копии формулирует комментарий
в `tools/UnhobbleX/Scenes.cs:98`: неподнятая программа того же пользователя иначе успела бы подменить скрипт
перед его запуском от администратора. Копия создаётся одна на сборку, старые удаляются в
`tools/UnhobbleX/Scenes.cs:119`, и это единственное, что панель пишет вне своей папки; удаляется копия при закрытии
панели (`tools/UnhobbleX/Scenes.cs:103`).

Запись каждой копии проверяется обратным чтением: `WriteVerified` из `tools/UnhobbleX/Scenes.cs:142` оставляет файл
в покое, если в нём уже лежат те же байты — иначе running-скрипт держал бы файл открытым, — а иначе пишет и читает
обратно.

Вызов PowerShell идёт полным путём из `System32`, что зафиксировано в волне 8 по `tools/UnhobbleX/Scenes.cs:181`;
в PATH Git Bash команды `powershell` нет, поэтому на этом стенде путь без каталога не разрешился бы.

```mermaid
sequenceDiagram
  participant U as Панель
  participant A as ProgramData только для админов
  participant P as PowerShell
  participant G as Игра
  U->>U: SceneFiles и takes проверяются поштучно
  alt панель поднята
    U->>A: WriteVerified кладёт копии
    U->>P: запуск из админской копии
  else без подъёма
    U->>P: запуск из UnhobbleX-files
  end
  P->>G: читает каталог и ведёт резерв
  P-->>U: строка готовности снятия launchPending
  U->>A: при закрытии RemoveAdminCopy
```

## 4. Точка входа запуска и разбор каталога

`scripts/FixPhysx_SceneLauncher.ps1` — единственная точка, которую знает панель. Её `param`-блок начинается в
`scripts/FixPhysx_SceneLauncher.ps1:1` и задает 24 параметра; строже всех три: `-Game`, `-SceneId`,
`-GameDirectory`. Значение по умолчанию `$Threads = 8` и `$CloseAfterSeconds = 70` относятся к пункту 22.

Каталог ищет не панель, а сам сценарий: `Get-Scene` из `scripts/FixPhysx_SceneLauncher.ps1:46` фильтрует загруженный
`SceneCatalog.json` по совпадению игры и идентификатора и требует ровно одного совпадения, иначе бросает
`Unknown scene`. Так каталог остаётся единым источником правды: панель и сценарий читают один и тот же файл, а не
копируют список сцен друг у друга.

`Get-GameDirectory` в `scripts/FixPhysx_SceneLauncher.ps1:52` соединяет явный `-GameDirectory` с автообнаружением из
`tools/GamePaths.ps1`; функция поиска `Find-UnhobbleXGameDirectory` объявлена в `tools/GamePaths.ps1:3`. Остальные
три вспомогательные функции точки входа относятся уже к игре, а не к каталогу: `Get-Panel`
(`scripts/FixPhysx_SceneLauncher.ps1:93`) находит окно панели, `Start-Panel`
(`scripts/FixPhysx_SceneLauncher.ps1:98`) поднимает её, `Restart-SceneGame`
(`scripts/FixPhysx_SceneLauncher.ps1:114`) перезапускает игру, если она уже идёт.

Отдельно стоит пара функций про процессор PhysX: `Get-UnhobbleXPhysXProcessor`
(`scripts/FixPhysx_SceneLauncher.ps1:151`) читает реестровые признаки GPU-процессора, а
`Clear-UnhobbleXPhysXProcessorRequest` (`scripts/FixPhysx_SceneLauncher.ps1:163`) снимает устаревшую заявку. Именно
сюда попадает проверка пункта D5 про гибрид Intel HD 4600 и RTX 3060 Ti: решение о процессоре берётся из состояния
драйвера NVIDIA, а не из предположения сценария.

## 5. Контракт SceneCatalog.json

`SceneCatalog.json:60` — файл из 60 строк, в нём 58 записей каталога по девяти значениям поля `Game`. Поля каждой записи:

| Поле | Кто читает | Смысл |
| --- | --- | --- |
| `Id` | `Get-Scene`, панель | идентификатор внутри игры, уникален в паре с `Game` |
| `Game` | `Get-Scene`, панель | игра; связывает сцену с обнаружением из `GamePaths.ps1` |
| `Name` | панель | подпись в списке |
| `Route` | сценарий сцены | карта и иногда строка запуска уровня |
| `Kind` | `Invoke-Scene` | род сцены, определяет, какой скрипт её исполнит |
| `MinimumSeconds` | `Get-UnhobbleXSceneLimit` | нижняя граница времени прогона |
| `Description` | панель | что сцена проверяет |
| `Verified` | панель | отмечено ли, что сцена проходила на реальном стенде |

Род `Kind` — самое важное поле, потому что по нему выбирается исполнитель. `MinimumSeconds` читается не напрямую:
`Get-UnhobbleXSceneLimit` из `tools/SceneDisplay.ps1:2` возвращает 0, если прогон идёт без подъёма, и заявленное
число иначе. Смысл в том, что без прав администратора файл сейвов игры может быть недоступен, и сценарий не должен
обещать мерку, которую не выполнит.

```mermaid
flowchart LR
  C[Запись каталога] --> K{Kind}
  K --> MafiaBenchmark[Маршрут Mafia2_TestMode3]
  K --> MafiaStreet[Маршрут Mafia2_TestMode3]
  K --> MafiaYard[Маршрут Mafia2_TestMode3]
  K --> ArkhamCity[Маршрут ArkhamCity_Benchmark]
  K --> Metro[Маршрут Metro_TestScene]
  K --> Cryo[Маршрут Cryo_TestScene]
  K --> MeFlyby[Маршрут ME_TestMode3]
  K --> Bl2Kind[Маршрут BL2_StressScene]
  K --> Arkham[Маршрут ArkhamGOTY_Benchmark_Direct_TEST]
  K --> Other[Запуск без профиля]
```

## 6. Диспетчер Invoke-Scene и соответствие родов сценариям

`Invoke-Scene` объявлена в `scripts/FixPhysx_SceneLauncher.ps1:168`. Она берёт `Kind` записи и вызывает нужный
файл, передавая ему игру, каталог, отображение, потоки и режим хука. Три порядка, которые стоит запомнить.

Первый: род `gpu` режима хука сворачивается в `off` ещё до диспетчера
(`scripts/FixPhysx_SceneLauncher.ps1:181`). GPU-PhysX не имеет смысла в CPU-замере, и
сценарий честно приводит запрос к тому, что умеет измерять.

Второй: у Borderlands 2 три разных рода (`BL2Benchmark`, `BL2Stress`, `BL2`) ведут в один и тот же файл
`scripts/BL2_StressScene.ps1`, а роды Mafia II (`MafiaBenchmark`, `MafiaDemoStreet`, `MafiaDemoYard`) — в
`scripts/Mafia2_TestMode3.ps1`. Один скрипт, несколько сцен.

Третий: код возврата сценария не всегда означает провал. Возврат 2 у Arkham City трактуется как предупреждение
(результат не найден, но игра отработала), и точка входа это различие сохраняет.

В `finally` точка входа делает две вещи, которые и делают прогон безопасным: проверяет, что профиль игры реально
восстановлен, и записывает квитанцию. Условие рестарт-гейта перечисляет роды, для которых квитанция обязательна:
`BL2Benchmark`, `MEFlyby`, `MafiaBenchmark`, `MafiaDemoStreet`, `MafiaDemoYard`. Если рестарт не подтверждён, файл
квитанции не появляется, и панель не считает прогон закрытым. После этого старый `CleanupReceipt` удаляется, а
дисплей возвращается через `Restore-UnhobbleXDisplayRun`.

## 7. Общий каркас прогона в SceneDisplay.ps1

`tools/SceneDisplay.ps1` — библиотека, которую точка входа подключает первой. Её каркас прогона состоит из четырёх
шагов и набора констант.

Резервируемые файлы перечисляет `UnhobbleXDisplayRunFiles` (`tools/SceneDisplay.ps1:211`):
`PhysXLoader.dll`, `par_window.txt`, `par_bgactive.txt`, `par_freemouse.txt`, `par_frontlaunch.txt`. Маркер прогона `unhobblex_scene_run.txt` (`tools/SceneDisplay.ps1:214`) игра создаёт сама
(`tools/SceneDisplay.ps1:243`), он намеренно не резервируется и при восстановлении всегда удаляется — именно по нему панель
понимает, что сейчас идёт тест-сцена (находка W9-03 в пункте 24).

`Start-UnhobbleXDisplayRun` из `tools/SceneDisplay.ps1:215` делает важное: сначала блокирует probe-заходом каждый
файл из списка и только потом что-либо меняет. Папка резерва именуется GUID, рядом ложится `manifest.json` с
хешем каждой записи. `Restore-UnhobbleXDisplayRun` из `tools/SceneDisplay.ps1:257` проверяет, что путь лежит внутри
папки прогона, сверяет хеши, девять раз по 300 мс повторяет запись при блокировке и в конце пишет
`restored.txt` со значением `complete`.

```mermaid
sequenceDiagram
  participant L as Запуск
  participant S as SceneDisplay
  participant D as Папка игры
  L->>S: Start-UnhobbleXDisplayRun
  S->>D: probe-заход во все резервируемые файлы
  S->>S: guid-папка и manifest с хешами
  S->>D: правка конфигов и маркеров
  L->>D: старт игры
  D-->>L: игра завершилась
  L->>S: Restore-UnhobbleXDisplayRun
  S->>S: путь внутри папки и сверка хешей
  S->>D: возврат файлов, девять повторов
  S-->>L: restored.txt равен complete
```

Порядок действий на этом каркасе у всех девяти сценариев одинаков: резерв, правка, запуск, ожидание, восстановление,
отчёт. Различаются детали — см. пункт 8.

## 8. Пять независимых реализаций резерва

Единого механизма резерва в проекте нет. `SceneDisplay.ps1` его задаёт, но ни один сценарий не использует его в
полном объёме; каждая игра написала свой. Это главная структурная находка волны (W9-01).

| Сценарий | Что резервирует | Манифест | Проверка при возврате | Удаление созданных файлов |
| --- | --- | --- | --- | --- |
| `scripts/Metro_TestScene.ps1:273` | файлы игры, `user.cfg`, всё дерево сейвов | папка прогона | хеш | да, кроме `steam_autocloud.vdf` |
| `scripts/BL2_StressScene.ps1:1` | рекурсивно `SaveData` и `Config` | `backup-manifest.json` | хеш loader'а | да, с архивированием |
| `scripts/Mafia2_TestMode3.ps1:30` | loader, лог, два маркера, три видео-файла, `videoconfig.cfg` | папка прогона | хеш | нет |
| `scripts/ME_TestMode3.ps1:35` | loader, лог, маркеры, всё дерево Documents | папка прогона | хеш | нет |
| `scripts/ArkhamCity_Benchmark.ps1:155` | сейвы и логи | папка прогона | хеш | нет |
| `scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:1` | конкретные конфиги | боковые файлы с суффиксом | сравнение хешей | нет |
| `scripts/Cryo_TestScene.ps1:60` | `config.cfg`, `physx_par.txt`, два маркера, лог | `%LocalAppData%\UnhobbleX\cryo-scenes` | хеш | нет |
| `scripts/ME_EnableEnhanced.ps1:1` | четыре цели | `par_me_install.json` | `installedHash` по пустому файлу | да, при снятии |

Различия не косметические. Metro и Borderlands 2 удаляют файлы, которые прогон создал в папке сейвов, и это единственные
два маршрута, где облачная синхронизация Steam не получит мусор от теста. Arkham GOTY хранит резерв боковыми файлами
рядом с оригиналом, а не в папке, и из этого вырастают три ветки разбора устаревшего резерва (пункт 16). Cryo пишет
манифест в `%LocalAppData%`, а не рядом с игрой, поэтому результат прогона переживает удаление папки сборки.

Требование к новому сценарию отсюда простое: если он трогает папку сейвов, он обязан удалять созданное, иначе
находка W9-02 повторяется — «остатки прогона уезжают в облако».

```mermaid
flowchart TB
  A[Сценарий сцены] --> B{Резерв куда}
  B -->|папка прогона| C[метро, мафия, мир, аркхем сити]
  B -->|боковые файлы| D[аркхем готи]
  B -->|LocalAppData| E[крио]
  B -->|json рядом| F[бордерлендс]
  C --> G[возврат по хешу]
  D --> H{хеши равны}
  H -->|да| G
  H -->|нет| I[три ветки разбора]
  E --> G
  F --> J[рекурсивная очистка и архив]
```

## 9. Borderlands 2: стресс-сцена

`scripts/BL2_StressScene.ps1` — 452 строки, самый насыщенный маршрут после Metro. Последовательность:

1. Хеш `PhysXLoader.dll` считается `Get-BL2Sha256` (`scripts/BL2_StressScene.ps1:30`); если установлен не тот loader,
   файл подменяется, а его прежние байты уходят в резерв.
2. Рекурсивно резервируются `SaveData` и `Config` (`scripts/BL2_StressScene.ps1:1`), список попадает в
   `backup-manifest.json`.
3. Рядом с исполняемым файлом игры пишется (`scripts/BL2_StressScene.ps1:269`) `unhobblex-stress-<guid>.txt` со строкой `openl <Map>` — это способ
   дать Borderlands 2 карту без правки игровых конфигов; в папку результата кладётся `scene.cfg` в формате
   ключ-значение, где плоский тейк задан строками `s` и `e` (`scripts/BL2_StressScene.ps1:184`).
4. Профиль окружения собирается под SettledLiquid; переменные `PXPAR_BL2_*` перечислены в пункте 23.
5. Цикл ожидания читает `report.json` и смотрит три поля: статус, фазу, состояние демо, плюс статусы ember и spark.
6. `finally` перезапускает loader (до 40 попыток), сверяет хеши, архивирует и удаляет новые файлы в сейвах, пишет
   `restoration.json`, `runner-result.json` и квитанцию.

Строка `Save/config cleanup escaped its original root.` — это защита от выхода удаления за пределы резервируемого
корня; без неё рекурсивная чистка могла бы срезать лишнее.

```mermaid
sequenceDiagram
  participant L as Запуск
  participant B as BL2_StressScene
  participant G as Игра
  participant O as Папка результата
  L->>B: игра, сцена, потоки
  B->>B: хеш loader и рекурсивный резерв
  B->>G: openl через файл рядом с exe
  B->>G: профиль env для SettledLiquid
  G-->>B: report.json со статусом и фазой
  B->>O: scene.cfg, capture, proof
  B->>B: рестарт loader до сорока попыток
  B->>G: архив и удаление созданных файлов
  B-->>L: restoration.json и квитанция
```

## 10. Borderlands 2: доказательство допуска, захват и очистка

`Get-BL2SlagAdmissionProof` в `scripts/BL2_StressScene.ps1:38` — функция, которой нет больше ни у кого. Она разбирает
`physx_loader.log` регулярными выражениями и возвращает доказательство того, что effect-мост действительно принял
сцену, а не просто был загружен. Без этого числа в отчёте отличались бы «играло» и «играло с эффектами».

Захват экрана делают `Start-BL2Capture` (`scripts/BL2_StressScene.ps1:132`) и `Stop-BL2Capture`
(`scripts/BL2_StressScene.ps1:161`). Путь к `ffmpeg` скрипт берёт только из двух мест: переменная `FFMPEG` или
`Get-Command ffmpeg` по PATH (`scripts/BL2_StressScene.ps1:109`), а если не нашлось — бросает исключение с явным
текстом (`scripts/BL2_StressScene.ps1:110`). Запасного пути `C:\ffmpeg\bin`, который знает панель
(`tools/UnhobbleX/BenchmarkVideo.cs:136`), у сценариев нет, поэтому на этом стенде ветка `-Capture` неработоспособна,
хотя `ffmpeg` на машине лежит. `FixPhysx_SceneLauncher.ps1` передаёт `-Capture` в тот же сценарий
(`scripts/FixPhysx_SceneLauncher.ps1:274`), значит ограничение общее для всех девяти маршрутов. Это расхождение
панели и сценариев (находка W9-21) входит в пункт D5: достаточно положить `ffmpeg` в PATH либо задать `FFMPEG`.

Ветвление захвата стоит запомнить: список энкодеров перебирается по порядку `h264_nvenc`, `h264_amf`, `libx264`, а
выбранный вариант вместе со статусом пишется в `capture.json`. Иначе прогон падал бы на первой отсутствие-переменной,
и вине за это был бы не сам захват.

`Write-BL2RestoredBytes` из `scripts/BL2_StressScene.ps1:125` — маленькая, но важная деталь: запись восстановленных
байтов идёт так, чтобы не оставить файл частично записанным при отказе диска. Аналогичная забота видна в панели,
см. волну 8.

## 11. Metro: сценарий со встроенным оконным кликером

`scripts/Metro_TestScene.ps1` — 532 строки, самый большой файл волны. Его особенность: встроенный C#-класс `MetroWin`,
который управляет меню игры через Win32, потому что у Metro нет консольных команд для части настроек.

Приёмы `MetroWin` стоит перечислить явно, потому что они же понадобятся в пункте D5 при проверке гибридной выдачи:

- `PostMessage` с `BM_CLICK` (`0xF5`) нажимает кнопку, не поднимая окно на передний план;
- `LB_GETCOUNT` и `LB_SETCURSEL` выбирают пункт списка;
- для owner-drawn чекбоксов состояние читается через `AccessibleObjectFromWindow` и маску `get_accState` с `0x10`,
  потому что стандартного стиля там нет;
- `NotifySelection` маскирует идентификатор элемента под 16 бит — иначе игра не принимает событие;
- `ComboBeside` находит выпадающий список по геометрии рядом с подписью;
- `AnswerNo` отвечает «нет» на диалог безопасного режима, иначе второй запуск игры уходит в сниженные настройки.

Позиционирование окна и разрешение задаются через `Get-UnhobbleXSceneDisplay`
(`tools/SceneDisplay.ps1:19`), где род отображения — `window1080`, `window720` или `fullscreen`; для fullscreen
вызывается `SetProcessDPIAware` и берутся границы экрана. Верхние настройки графики берёт `Get-UnhobbleXMaxGraphics`
(`tools/SceneDisplay.ps1:42`), а запись в ini-файл делает `Set-UnhobbleXIniFile` (`tools/SceneDisplay.ps1:88`) поверх
текстовой версии `Set-UnhobbleXIniText` (`tools/SceneDisplay.ps1:67`) — обе сохраняют BOM, энкодинг и порядок строк,
чтобы правка теста не превратилась в переписанный конфиг.

Параметры пишутся в `user.cfg`: `r_fullscreen`, `r_res_hor`, `r_res_vert`, `ph_advanced_physX`; при fullscreen
дополнительно `r_api=2`, `r_quality_level=3`, `r_af_level=1`, `r_blur_level=1`, `r_enum_tess=3`, `r_dx11_tess=1`,
`r_tess_ss=2`. Карта суперсемплинга для режимов `off`, `0.5x`, `2x`, `3x`, `4x` задаёт пары `r_enum_ssaa` и
`r_supersample`. Для 2033 дополнительно правится `frontline.mbcfg` регулярными выражениями.

Автоподхват Steam: `Test-StartupHandoff` (`scripts/Metro_TestScene.ps1:249`) отличает ситуацию, когда Steam запустил
другой процесс, по признаку «меньше 90 секунд и окна не было», после чего сценарий переходит на новый pid. Проверка
живости идёт через `Alive` (`scripts/Metro_TestScene.ps1:239`) и `Observe-GameWindow`
(`scripts/Metro_TestScene.ps1:246`), ожидание — через `Wait-Exit` (`scripts/Metro_TestScene.ps1:254`).

```mermaid
sequenceDiagram
  participant L as Запуск
  participant M as Metro_TestScene
  participant W as MetroWin
  participant G as Игра
  L->>M: сцена, отображение, тейк
  M->>M: резерв игры, cfg и сейвов
  M->>W: подготовка окна и настроек
  W->>G: BM_CLICK и выбор списка
  W->>G: get_accState для owner-drawn
  G-->>M: окно появляется
  M->>M: Test-StartupHandoff при смене pid
  M->>G: прогон и чтение лога
  M->>M: Restore-Run и удаление созданного
```

## 12. Metro: огневой тейк и реплей-окно

Тейк — это запись того, где и когда стрелять, чтобы прогон был повторимым. Формат лежит в
`scripts/takes/metroll_revolution_wall.json:1`: `schema` равен 1, `kind` равен `metro-fire-take`, есть `map` вида
`map:l06_revolution`, `settle_ms`, `measure_from_ms`, `duration` и массив `segments` с полями `from_ms`, `to_ms`,
`press` (`confirm` или `fire`).

Сценарий проверяет схему, род и ограничение на число сегментов (не больше 256) в
`scripts/Metro_TestScene.ps1:319` и пишет согласованное представление в
маркер `par_metro_take.txt` рядом с игрой. Логику загрузки тейка на стороне игры описывает волна 6; здесь важно, что
валидация на стороне сценария строгая: неподходящая схема не приводит к «запустим как получиться», а приводит к
отказу прогона.

Окончание прогона определяется не таймером: `Test-TakeOver` (`scripts/Metro_TestScene.ps1:342`) читает
`physx_loader.log` (`Read-LoaderLog` в `scripts/Metro_TestScene.ps1:339`) и ищет строку `par/metro/take: replay
window` либо `replay failed:`. Первая строка наружу отдаётся как `[metro-replay-window]`, и по ней панель понимает,
что измерять пора, а остальное время — разгон и оседание. Отсюда практическое следствие для стенда: реплей в
fullscreen требует переднего плана, поэтому на RDP-стенде замеры вести через `par_bg.c`, как зафиксировано в волне 6.

## 13. Mafia II: Mode 3 и семплинг через ParCtl

`scripts/Mafia2_TestMode3.ps1` (298 строк) — единственный сценарий, который читает общий блок управления панели
напрямую.

Пины целостности задаются до любых изменений: SHA256 исполняемого файла игры и `PhysXCore.dll`. Файл ядра ищется в
порядке «рядом с игрой», затем `UnhobbleX_PhysX\v2.8.3`, затем по реестру рантаймов через `WOW6432Node` — это важно,
потому что Mafia II ставит PhysX как 32-битный рантайм.

Управляемый набор файлов задан списком: `PhysXLoader.dll`, `physx_loader.log`, маркер `par_prof.txt`, два файловых
маркера отображения и три логотипа в `sds` (`Logos.bik`, `Logos.wmv`, `NVidia_logo.bik`) — ролики вырезаются, чтобы
прогон начинался с уровня, а не с заставки. `videoconfig.cfg` правается восемью числами, где первый элемент равен 20,
второй 20, дальше ширина, высота и признак полноэкранности.

Семплинг производительности — ключевой фрагмент для волны 2 в обратной стороны: каждую секунду сценарий открывает (`scripts/Mafia2_TestMode3.ps1:246`)
`MemoryMappedFile.OpenExisting("PhysXParCtl_<pid>")` и читает `ReadUInt32(0x1404)` — счётчик кадров (см. разметку
протокола в документе 2). Отсюда идёт `performance.csv`. Разбор лога даёт `report.json` с полями готовности,
постановки бенчмарка, готовности улицы, пропуска катсцен и установки deep-sleep.

```mermaid
flowchart TB
  P[Проверка пинов exe и ядра] --> S[Резерв управляемых файлов]
  S --> V[videoconfig восемью числами]
  V --> T{Тейк уличной сцены валиден}
  T -->|нет| X[Отказ прогона]
  T -->|да| R[Запуск игры]
  R --> M[Каждую секунду открытие PhysXParCtl по pid]
  M --> C[Чтение счётчика кадров в performance.csv]
  C --> E{Игра завершилась}
  E -->|нет| M
  E -->|да| L[Разбор лога в report.json]
  L --> B[Восстановление резерва]
```

Тейк Mafia II хранится в `scripts/takes/mafia2_distillery.json:1` и `scripts/takes/mafia2_distillery_targets.json:1`
(оба с `kind` равным `mafia-street-take`). Схема: массив `bursts`, где у каждого залпа заданы `aim_ms`, `fire_ms`,
`release_ms` и `target_cm`; в расширенной версии добавлены `stand_cm`, `target_end_cm`, имя цели, `vehicle`,
`damage_gain`, а также `hold_aim` и `advance_on_explosion`. Координаты — в сантиметрах игрового мира, и валидация
задает им жёсткие границы, чтобы опечатка в файле не превратилась в стрельбу по небу.

## 14. Mirror's Edge: приватный пакет и быстрый запуск

Здесь три файла работают вместе, и порядок между ними фиксирован.

`tools/me_glass_asset.ps1:6` генерирует приватный пакет `PXPar_ImpactEffects.upk` из розничного
`PX_ImpactEffects.upk`. Класс `MePackage` (`tools/me_glass_asset.ps1:9`) разбирает UE3-пакет версии 536/43 и
отказывается работать со сжатом (`tools/me_glass_asset.ps1:14`), с подозрительной таблицей компонентов
(`tools/me_glass_asset.ps1:31`) и с экспортом вне границ файла (`tools/me_glass_asset.ps1:36`). Путь экспорта
собирается `ObjPath` (`tools/me_glass_asset.ps1:66`), числа свойств читаются `Ints`
(`tools/me_glass_asset.ps1:83`). Правка строго локальна: `MaxParticles` и `ParticleReserve` меняются с 2300 и 300 на
3500 и 450 (`tools/me_glass_asset.ps1:102`), и только если исходные значения ровно такие
(`tools/me_glass_asset.ps1:108`). Вывод обязан называться иначе, чем вход (`tools/me_glass_asset.ps1:104`).

Три проверки делают генерацию репродуцируемой. Ровно два изменения (`tools/me_glass_asset.ps1:128`); собственный GUID
пакета, вычисляемый как UUID версии 5 от SHA256 источника, имени ассета и JSON ёмкостей
(`tools/me_glass_asset.ps1:132`), — этот же алгоритм был в прежней Python-версии, поэтому два инструмента пишут
одинаковые байты; и побайтовое сравнение результата с исходником, где разрешены ровно GUID и два числа
(`tools/me_glass_asset.ps1:154`). Отчёт ложится рядом `.json`-файлом (`tools/me_glass_asset.ps1:156`).

`scripts/ME_TestMode3.ps1` вызывает генератор **до** любых изменений в игре (`scripts/ME_TestMode3.ps1:91`), затем резервирует loader, лог, маркер `par_allow280.txt`, цель стекла и всё дерево Documents
(`scripts/ME_TestMode3.ps1:35`), после чего правит `TdEngine.ini`. Правка учитывает секцию `IniVersion`: если её не
синхронизировать с учётом перевода времени, игра сама пересоберёт ini и настройки пропадут — это находка W9-06.
Парсинг логов даёт `report.json` с залпами, компонентами, high-water бюджета, креплениями ковра и эмитентами тумана.

`tools/me_quick_launch.ps1` — быстрый запуск сразу у чекпойнта. Он не пишет исполняемый файл: процесс создаётся
в suspending-состоянии (`tools/me_quick_launch.ps1:89`), по адресу `0x10EB3A4` сверяется сигнатура байтов
(`tools/me_quick_launch.ps1:95`, иначе `Command line bootstrap signature mismatch`), участок защищается как
исполняемый для записи, патч пишется, читается обратно и сравняется (`tools/me_quick_launch.ps1:97`), защита
восстанавливается, кэш инструкций сбрасывается, и только затем поток возобновляется
(`tools/me_quick_launch.ps1:105`). Пин exe задан SHA256 в `tools/me_quick_launch.ps1:15` и проверяется в
`tools/me_quick_launch.ps1:122`; при несовпадении — «Unsupported executable; no process launched». Базовая причина,
по которой файл исключён из загрузок, описана в `tools/UnhobbleX/Scenes.cs:90`; панель при отсутствии файла печатает
`MeQuickLaunchNote` из `tools/UnhobbleX/Scenes.cs:96` и ждёт ручной укладки в `UnhobbleX-files\tools`.

```mermaid
sequenceDiagram
  participant T as ME_TestMode3
  participant A as me_glass_asset
  participant Q as me_quick_launch
  participant G as Игра
  T->>A: собрать приватный upk
  A->>A: разбор UE3, две правки, свой GUID
  A-->>T: пакет и отчёт json
  T->>T: резерв loader, логов, Documents
  T->>T: TdEngine ini с IniVersion
  T->>Q: быстрый запуск у чекпойнта
  Q->>Q: сверка пина exe
  Q->>G: процесс в suspended
  Q->>G: чтение сигнатуры и патч в памяти
  Q->>G: обратное чтение и сброс кэша инструкций
  Q-->>T: pid игры
```

## 15. Arkham City: остановка по неподвижной картинке и распознавание экрана

`scripts/ArkhamCity_Benchmark.ps1` (421 строка) решает задачу, у которой нет программного решения: игра не пишет
итоговый результат в лог предсказуемо, поэтому его надо прочитать с экрана.

Порядок такой. Сначала ожидание закрытия других игр Steam — до двадцати минут, потому что бенчмарк на фоне второй
игры бессмыслен. `Game-Running` (`scripts/ArkhamCity_Benchmark.ps1:70`) и `Is-Ours`
(`scripts/ArkhamCity_Benchmark.ps1:71`) различают «наш» лог по подстроке `physx_loader attach`. Хеш считается
.NET-вызовом, а не `Get-FileHash` — комментарий в `scripts/ArkhamCity_Benchmark.ps1:66` объясняет: при
`PSModulePath` от PowerShell 7 cmdlet может отсутствовать.

Фоновый запуск делает `CreateProcessW` с полем `show` равным 1 или 4 — окно не поднимается на передний план.

Остановка по неподвижной картинке: кадр снимается `PrintWindow` (`scripts/ArkhamCity_Benchmark.ps1:293`) в thumb 64 на 36, разница между кадрами считается, и
три подряд значения меньше 4.0 означают финальный экран. Это единственный в проекте способ понять, что игра «закончила
бежать» без её участия.

Распознавание итогового экрана делает `Read-ScoreImage` (`scripts/ArkhamCity_Benchmark.ps1:110`) и `Read-Score`
(`scripts/ArkhamCity_Benchmark.ps1:148`) через `Windows.Media.Ocr`: три строки, по два выреза, двенадцать масштабов,
голосование не меньше двух из двадцати четырёх, затем замены `I`, `l`, `|` на 1 и `O`, `o` на 0 и проверка, что
минимум не больше среднего, а среднее не больше максимума. Резервный путь — `benchmark.log`
(`Result-Files` в `scripts/ArkhamCity_Benchmark.ps1:90`, `Read-Result` в
`scripts/ArkhamCity_Benchmark.ps1:91`) и отправка Escape.

Параметр `StopAfterPresentSeconds` (`scripts/ArkhamCity_Benchmark.ps1:42`) опирается на кольцо таймстемпов по смещению `0x1414` с шагом 12 и ёмкостью 2048 —
это те же поля, что размечены в документе 2. Отсутствие результата даёт код возврата 2, а не ошибку.

```mermaid
flowchart TB
  A[Ждём закрытия других игр Steam] --> B[Фоновый CreateProcessW]
  B --> C[Цикл снимков PrintWindow]
  C --> D{Diff меньше четырёх три раза}
  D -->|нет| C
  D -->|да| E[Ocr по трём строкам и двенадцати масштабам]
  E --> F{Голосование не меньше двух}
  F -->|нет| G[Резерв: benchmark.log и Escape]
  F -->|да| H[Проверка min не больше avg не больше max]
  H --> I[Отчёт и Restore-Run]
  G --> I
```

## 16. Arkham GOTY и Cryo: два оставшихся маршрута

`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1` (319 строк) — единственный сценарий, который не создаёт папку прогона:
резерв лежит боковыми файлами с суффиксом `.arkham-benchmark-backup`. Отсюда три ветки разбора устаревшего резерва:
если рядом лежит маркер прерванного прогона — восстановить немедленно; если хеши резерва и текущего файла равны —
просто убрать резерв; иначе архивировать устаревший резерв и оставить текущий файл. Название файла с суффиксом
`_TEST` и наличие всех трёх веток — честный сигнал, что маршрут отрабатывает реальную проблему полузаписанных
возвратов, а не теоретическую.

Правки конфига делаются аккуратно: `Read-ConfigText` (`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:41`) и
`Write-ConfigText` (`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:66`) сохраняют энкодинг и преамбулу,
`Get-ConfigWithStartupMoviesDisabled` (`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:74`) комментирует
`StartupMovies` в секции `[FullScreenMovie]`, `Get-ConfigWithMouseInversionDisabled`
(`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:87`) снимает `bInvertMouse=true` в `[Engine.PlayerInput]`. Позиционирование
окна делает `Set-WindowPosition` (`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:101`) с флагами `0x0001`, `0x0004`,
`0x0010`, `0x0040`, `0x4000`, и оно трогает только игровое окно: окно панели ищется `Get-ControlPanelProcesses`
(`scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:114`) ровно для того, чтобы не оказаться задвинутым.

`scripts/Cryo_TestScene.ps1` (139 строк) — самый короткий из «полных» маршрутов. Манифест прогона лежит в
`%LocalAppData%\UnhobbleX\cryo-scenes\<timestamp>`; изменяются `config.cfg`, `physx_par.txt`, два маркера
отображения, лог и при отсутствии loader'а сам `PhysXLoader.dll` (`scripts/Cryo_TestScene.ps1:60`). `Test-GpuPhysX`
(`scripts/Cryo_TestScene.ps1:47`) определяет, что процессор PhysX — видеокарта, и под неё в конфиг пишется
`@p.hardware`, а `@r.shadermodel` фиксируется на 4; запуск идёт с `-exec "@g.benchmark 1"`. `trap` пишет
`last-error.txt`, поэтому отказ виден даже при исключении на раннем шаге. Значение потоков по умолчанию здесь —
`Max(2, Min(12, ProcessorCount))`, и комментарий прямо говорит, что 12 измерены примерно на 6 процентов быстрее
восьми (пункт 22).

## 17. Включения Mode 3 без замера

Два сценария ничего не измеряют — они только ставят или снимают расширенный режим.

`scripts/BL2_EnableEnhanced.ps1` (35 строк) — самый простой: он удаляет прежний SDK-мод по
`sdk_mods\unhobblex_effects` и его манифесту `unhobblex.install.json`, предварительно сверив, что `__init__.py` и
`runtime.py` не менялись игроком, и почистив `__pycache__`. Никаких правок конфигов игры здесь нет.

`scripts/ME_EnableEnhanced.ps1` (96 строк) ставит Mode 3 для обычной игры, а не для теста: манифест
`par_me_install.json`, резерв в `unhobblex_me_backup` с нумерованными `.bin`-файлами, четыре цели — три пустых
opt-in-маркера и приватный upk. Для трёх маркеров ожидаемый хеш равен хешу пустого файла (`scripts/ME_EnableEnhanced.ps1:75`), и
проверка `Hash` в `scripts/ME_EnableEnhanced.ps1:11` сравнивает именно это. Манифест пишется до укладки файлов, и при
отказе любой цели идёт откат записанного. Так включение режима остаётся атомарным с точки зрения пользователя: либо
все четыре файла на месте, либо ни одного.

## 18. Конвейер tools/release.py в семь шагов

`tools/release.py` — 408 строк, и почти все решения о публикации собраны в одной функции `prepare`
(`tools/release.py:288`). Её семь шагов:

1. **Снимок источников** (`tools/release.py:289`) — `snapshot` берёт либо указанный коммит, либо рабочее дерево, и
   принимает только обычные blob'ы; символьные ссылки и каталоги отсекаются. Затем `tools/release.py:290` выбрасывает
   `REPOSITORY_ONLY`.
2. **Отпечаток и версии** (`tools/release.py:291`) — `fingerprint` не зависит от порядка файлов и чувствителен к
   содержанию; `versions` делает из `0.1.0-preview.1` пару `0.1.0.0` и
   `0.1.0-preview.1+source.<12 хеша>`.
3. **Две чистые копии** (`tools/release.py:296`) — каталог выхода никогда не переиспользуется, создаются
   `source/` для публичного дерева и `private/build/` для сборки, плюс `source-inputs.json`.
4. **Guard по источникам и укладка мини-игры** (`tools/release.py:304`) — `load_guard`, `scan` и `stage_game`
   (`tools/release.py:273`), который принимает заранее собранный `StandalonePlayground.exe`.
5. **Сборка loader и панели** (`tools/release.py:327`) — генерируются `ReleaseInfo.cs` и
   `loader/par_release_version.h`, зовётся `.\build.bat` дважды; переменная `VSCMD_VER` из окружения
   намеренно снимается (`tools/release.py:312`), чтобы 64-битный промпт вызывающего не обошёл `vcvars32` внутри
   `tools/vsenv.bat:3`.
6. **Ресурсы, проверки и тесты** (`tools/release.py:336`) — `resource_inputs` извлекает список `/resource` из
   команды сборки, `verify_resources.ps1` сверяет имена и SHA256 вложенных ресурсов с исходниками, затем идут три
   скана, два unittest-набора и `run_checks.ps1`.
7. **Пакеты и публикация locally** (`tools/release.py:352`) — `app_files` собирает содержимое
   `UnhobbleX-files`, `download_guide` чистит README для скачивания, считается `SHA256SUMS.txt`, архивы пишутся в
   `artifacts.pending`, сканируются и только потом переименовываются в `artifacts`.

Ничего не выкладывается наружу: `main` (`tools/release.py:386`) печатает, что требуется ручная проверка на реальных
играх, а `tools/release.py:398` запрещает вывод внутрь самого дерева проекта.

```mermaid
flowchart TB
  S1[Снимок и отсечение репозиторных файлов] --> S2[Отпечаток и версии]
  S2 --> S3[Две чистые копии source и build]
  S3 --> S4[Скан источников и укладка мини-игры]
  S4 --> S5[Сборка loader и панели]
  S5 --> S6[Ресурсы, три скана, тесты]
  S6 --> S7[Архивы в pending и rename]
  S5 -->|отказ| F[Никаких artifacts и zip]
  S6 -->|отказ| F
  S4 -->|находка| F
```

Отказ на любом шаге не оставляет каталога загрузки и архивов — это отдельный контракт, проверяемый тестом
`scripts/test_release.py:162`.

## 19. Приватный guard и что он ловит

`tools/audit_public_release.py` (190 строк) — причина, по которой конвейер можно запускать вслепую. Девять встроенных
правил `RULES` ловят приватный ключ, GitHub-токен, ключ AWS, ключ Google API, Slack-токен, присваивание
учётных данных, личный путь пользователя, Steam account id и адрес приватного репозитория. Отдельно есть правило
`EMAIL` (`email-review`), перечень приватных корней `PRIVATE_ROOTS` (включая `sdk284`, `.git`, `.aws`, `.codex`,
`.agents`) и `PRIVATE_FILES`.

`path_rule` (`tools/audit_public_release.py:56`) отвечает за имена: бинарник или архив в исходниках, исходник
движка, `debug.pdb`, `.env`, папки результатов прогонов. Флаг `artifact` меняет трактовку: `release.exe` в исходниках
— нарушение, а в составе артефакта — нет, что проверяет тест `scripts/test_release_privacy.py:51`.

`Audit.content` (`tools/audit_public_release.py:87`) смотрит содержимое как байты, UTF-16LE и UTF-16BE
(`scripts/test_release_privacy.py:22`), рекурсивно разворачивает gzip и zip на глубину до трёх
(`scripts/test_release_privacy.py:32`, `scripts/test_release_privacy.py:38`) с общим лимитом 64 МиБ, и отдельно
смотрит на имена записей архива и его метаданные (`scripts/test_release_privacy.py:47`).

Три метода объёма: `blob`, `tree` (`tools/audit_public_release.py:133`) и `history`
(`tools/audit_public_release.py:147`). Последний идёт через `rev-list --objects` и проверяет письма авторов, сообщения
коммитов, имена рефов и annotated tags — поэтому удаление файла из дерева не спасает: тест
`scripts/test_release_privacy.py:75` прямо закрепляет, что токен остаётся найденным в истории после «уборки».

Локальные паттерны добавляются файлом `.audit-local-patterns` или переменной `UNHOBBLEX_AUDIT_PATTERNS` через
`use_local` (`tools/audit_public_release.py:39`); формат требует префикса `re:` или `dir:` — произвольная строка
отвергается, что проверяет тест в `scripts/test_release_privacy.py:58`. Отсутствие файла означает сброс к
встроенным правилам (`scripts/test_release_privacy.py:72`).

Fail-closed поведение — отдельное свойство: `ReleaseError` из `tools/release.py:195` не печатает найденное значение, а
только его род, и `private/privacy.json` содержит род находки, а не секрет. Тест `scripts/test_release.py:258`
проверяет именно это. Второй тест (`scripts/test_release.py:268`) гарантирует, что сам guard не оставляет `.pyc` в
проверяемом дереве — инспекция не должна менять объект инспекции.

```mermaid
flowchart TB
  A[Кандидат на публикацию] --> B{Имя пути}
  B -->|бинарный файл или архив| X1[Находка path_rule]
  B -->|приватный корень| X1
  B -->|чисто| C[Содержимое]
  C --> D[Bytes, utf16le, utf16be]
  D --> E{gzip или zip}
  E -->|да| F[Рекурсия до трёх и имена записей]
  E -->|нет| G[Девять правил и e-mail]
  F --> G
  G --> H{Найдено}
  H -->|да| X2[Отказ без печати значения]
  H -->|нет| I[Переход к следующему скану]
```

## 20. Границы публичного экспорта

Граница задана в трёх местах, и все три проверяются тестами.

**Что может войти.** `release/source-files.txt:1` — allowlist без глобов, пути относительные корня. Комментарий в
`release/source-files.txt:1` формулирует правило ровно двух Markdown-документов; проверка `read_manifest`
(`tools/release.py:59`, ветка `tools/release.py:65`) отказывает, если публичных документов не ровно `README.md` и
`DEVELOPMENT.md`. Отказ получает и лишний документ, и недостающий обязательный вход
(`scripts/test_release.py:41`, `scripts/test_release.py:59`), и регистровый дубликат
(`scripts/test_release.py:55`). `safe_name` (`tools/release.py:51`) отсекает обход каталога, абсолютные пути, двойные
слэши, `.\`, служебные потоки данных в имени файла — перечень проверяет `scripts/test_release.py:50`.

**Что остаётся в репозитории.** `REPOSITORY_ONLY` в `tools/release.py:38` содержит единственный элемент —
`tools/me_quick_launch.ps1`. Он попадает в `source.zip` и не попадает ни в сборку, ни в `windows.zip`; контракт
держат два теста — `scripts/test_release.py:237` и `scripts/test_release.py:252`, второй дополнительно требует, чтобы
список обязательных файлов сцен панели не пересекался с репозиторным множеством.

**Что не может войти в панель.** `PAYLOAD_SUFFIXES` в `tools/release.py:40` запрещает вкладывать в исполняемый файл
панели dll, exe, скрипты PowerShell, C-шарп, батники, Python, JavaScript и VBScript. Проверка `resource_inputs`
(`tools/release.py:207`, ветка `tools/release.py:212`) извлекает пару имя-путь из команды компиляции и отказывает на
любом совпадении; тест `scripts/test_release.py:182` подсовывает ровно такие варианты — loader как ресурс, скрипт
сцены как ресурс и loader под нейтральным именем. Ресурс обязан существовать и встретиться ровно один раз
(`tools/release.py:215`, `tools/release.py:217`), а обязательные ресурсы должны быть перечислены
(`tools/release.py:220`).

**Что уходит в архивы.** `app_files` (`tools/release.py:236`) строит содержимое `UnhobbleX-files` из `SceneFiles`
панели (`scene_files` в `tools/release.py:224` требует, чтобы список не потерял loader и запуск) плюс тейки из
`scripts/takes`. Мини-игра добавляется только если передан собранный exe (`tools/release.py:25`, `tools/release.py:306`).
README для скачивания очищает `download_guide` (`tools/release.py:143`): он вырезает отцентрированные баннеры,
подписи к ним и linked-картинки, а при отсутствии заголовка ставит `# UnhobbleX` — четыре теста на это
(`scripts/test_release.py:101`, `scripts/test_release.py:111`, `scripts/test_release.py:118`,
`scripts/test_release.py:93`). Уведомления собирает `notices` (`tools/release.py:248`), добавляя лицензию Jolt только
если она есть в источнике (`scripts/test_release.py:229`).

Отдельно зафиксировано отсутствие устаревших артефактов: `BuildAll.bat` не должен подкладывать устаревшую панель после
отказа — это проверяется прогоном настоящего батника с подставными кодами возврата
(`scripts/test_release.py:272`).

```mermaid
flowchart LR
  R[Репозиторий] --> A[Allowlist без глобов]
  A --> M{Ровно два документа}
  M -->|нет| X[Отказ]
  M -->|да| Z1[source.zip]
  A --> B[Отсечение REPOSITORY_ONLY]
  B --> C[Сборка loader и панели]
  C --> D[Resource без payload]
  D --> E[verify_resources по хешам]
  E --> Z2[windows.zip и UnhobbleX-files]
  Z1 --> G[Четыре скана guard]
  Z2 --> G
  G --> H[artifacts.pending rename в artifacts]
```

## 21. Тесты, охраняющие границы

Тесты — не приложение к конвейеру, а его часть: шаг 6 в `tools/release.py:348` вызывает оба набора до сборки
архивов.

`scripts/test_release.py` (307 строк) грузит `tools/release.py` как модуль
(`scripts/test_release.py:11`) и строит синтетическое дерево в `scripts/results/release-fixture-*`
(`scripts/test_release.py:17`). Контракты: две публикации
(`scripts/test_release.py:41`), имена (`scripts/test_release.py:50`), регистр (`scripts/test_release.py:55`),
обязательные входы (`scripts/test_release.py:59`), игнорирование приватных заметок и `.git`
(`scripts/test_release.py:63`), обязательность файла (`scripts/test_release.py:73`), независимость снимка от поздних
правок (`scripts/test_release.py:78`), ссылки на приватные документы и мёртвые якоря
(`scripts/test_release.py:85`), порядок и чувствительность отпечатка (`scripts/test_release.py:127`), запрет
переиспользования выхода (`scripts/test_release.py:132`), явный состав архива
(`scripts/test_release.py:141`), безопасность версии (`scripts/test_release.py:150`), остановка при отказе шага
(`scripts/test_release.py:157`), происхождение из коммита (`scripts/test_release.py:291`).

`scripts/test_release_privacy.py` (93 строки) покрывает guard: redaction (`scripts/test_release_privacy.py:18`),
UTF-16 (`scripts/test_release_privacy.py:22`), отношение к почте вида `noreply` (`scripts/test_release_privacy.py:26`),
приватный ключ (`scripts/test_release_privacy.py:29`), сжатое содержимое и метаданные архива
(`scripts/test_release_privacy.py:32`, `scripts/test_release_privacy.py:47`), правила имён
(`scripts/test_release_privacy.py:51`), локальные паттерны (`scripts/test_release_privacy.py:58`) и живучесть находки
в истории (`scripts/test_release_privacy.py:75`).

`scripts/mode_switch_test.cs` (360 строк) — тест логики панели, а не публикации, но он стоит здесь потому, что
включён в `release/run_checks.ps1:8` и потому, что делает редкую вещь: сверяет константы панели с заголовком loader'а.
Покрытие таблицы состояний — ровно 13 824 комбинации, что закреплено проверкой
`scripts/mode_switch_test.cs:74`. Разбор `loader/par_ctl.h` идёт обходом структуры поле за полем до первого массива
(`scripts/mode_switch_test.cs:244`), и проверяются идентификаторы игр (`scripts/mode_switch_test.cs:239`),
смещения `Off` (`scripts/mode_switch_test.cs:260`), биты `PC_PROC_*` (`scripts/mode_switch_test.cs:272`) и равенство
версии блока (`scripts/mode_switch_test.cs:277`). Отдельный блок проверяет записи режима и порядок: ровно три записи
(`scripts/mode_switch_test.cs:91`), первым идёт `promax` или `enabled` в зависимости от цели
(`scripts/mode_switch_test.cs:92`), и ни один переход не проходит через пару `enabled 0` с `effects_mode 1`
(`scripts/mode_switch_test.cs:131`), иначе мост успел бы отменить половину заявки.

`scripts/test_shortcuts.ps1` (101 строка) и `scripts/shortcuts_test.c` (38 строк) образуют пару «UI и натив»:
первый проверяет панель через рефлекцию и offscreen-показ, второй подменяет `GetAsyncKeyState`
(`scripts/shortcuts_test.c:5`) и проверяет загрузку файла горячих клавиш, включая то, что неполная запись сохраняет
прежний снимок (`scripts/shortcuts_test.c:28`), а дубликат активной клавиши отклоняет весь снимок
(`scripts/shortcuts_test.c:33`). `scripts/build_shortcuts_test.bat:4` вызывает `tools\vsenv.bat` и `cl`.
`scripts/Show-OffscreenForm.ps1:19` ставит `WS_EX_NOACTIVATE` в расширенный стиль и позицию минус 32000, а затем
бросает исключение, если всё же стал активным — иначе тесты перехватывали бы фокус у пользователя.

`scripts/test_game_paths.ps1:1` задаёт восемь контрактов обнаружения на фейковых библиотеках; отдельная проверка
держит размер демо 24 942 232 байт с неверным хешем — то есть «похожий файл» не считается найденной игрой.

## 22. Дефолты потоков в сценариях и точки правки

Волна 8 нашла восемь независимых точек эвристики потоков в панели. Сценарии добавляют ещё пять, и они важнее, чем
кажется: пользователь может выставить значение в панели, а сценарий всё равно возьмёт своё.

| Место | Значение | Следствие на 4 ядрах с 8 потоками |
| --- | --- | --- |
| `scripts/FixPhysx_SceneLauncher.ps1:1` | `$Threads = 8` | запуск сцены всегда идёт на восьми, если панель не передала своё |
| `scripts/Cryo_TestScene.ps1:30` | `Max(2, Min(12, ProcessorCount))` | на стенде даёт 8; комментарий заявляет 12 быстрее примерно на 6 процентов |
| `scripts/Metro_TestScene.ps1:17` | собственные параметры отображения и потоков | расходятся с панелью при выборе Mode 3 |
| `scripts/ArkhamCity_Benchmark.ps1:25` | `param`-блок со своими значениями | замер на бенчмарке не наследует ползунок панели |
| `scripts/Mafia2_TestMode3.ps1:30` | строго `Stop` и свои значения | профиль env не связан с числом потоков панели |

Практический вывод для пункта D1: правку надо вести не только в панеле и loader'е, но и в этих пяти местах, иначе
«threads reason» из плана разойдётся с фактическим запуском сцены. Второй вывод — в комментарии Cryo заявлено
измерение, которого в репозитории нет: ни журнала, ни скрипта замера. Это находка W9-08 и прямая заявка на
`docs/ru/13-measurements.md`.

## 23. Интерфейсы, файлы и форматы волны

**Переменные окружения, которые задают сценарии.** Для Borderlands 2: `PXPAR_BL2_NATIVE`, `HYBRID`, `HYBRID_MOTION`,
`SIMPLE_BIRTHS`, `SETTLED`, `RESERVE`, `GOO_INTERACTIONS`, `ADAPTIVE_60`, `INTERACTIONS`, `ACTIVE_MIN`, `ACTIVE_MAX`,
`NATIVE_MAX`, `POOL_MAX`, `SPARK_MULTIPLIER`, `SPARK_SURFACES`. Для Mafia II: `PXPAR_MAFIA_START_MODE`, `BENCHMARK`,
`DEMO_STREET`, `DEMO_YARD`, `STREET_REPLAY`, `LIVE_AIM`, `FPS_LIMIT`, `DEEP_SLEEP_2S`, `SETTLED_DEEP_SLEEP`,
`UPDATE_RATES`, `COLLISION_RATE`, `CLOTH_MOTION`, `GEOMETRY_CACHE`, `SLEEP_LOOKUP`. Для Mirror's Edge:
`PXPAR_ME_ALLOW280`, `EFFECTS`, `BURSTS`, `CARPET_TEST`, `PRIVATE_GLASS`, `START_MODE`. Общие: `PXPAR`, `PXPAR_STATS`,
`TRACE`, `PROF`, `NOHOOK`, `NOSPH`, `UNHOBBLEX_BL2_SCENE`, `UNHOBBLEX_DATA`, `UNHOBBLEX_SCENE_CLEANUP_RECEIPT`,
`FFMPEG`, `SteamAppId` и `SteamGameId`, `PYTHONDONTWRITEBYTECODE`, `UNHOBBLEX_RELEASE_INFO`, `VSCMD_VER`.

**Артефакты прогона.** `manifest.json` и `restored.txt` в папке прогона; `backup-manifest.json`, `report.json`,
`restoration.json`, `runner-result.json`, `capture.json` у Borderlands 2; `performance.csv` у Mafia II;
`last-error.txt` у Cryo; `par_me_install.json` и `unhobblex_me_backup/<i>.bin` у включения Mirror's Edge; боковые
`.arkham-benchmark-backup` у Arkham GOTY; `SHA256SUMS.txt`, `release.json`, `source-privacy.json`,
`binary-privacy.json`, `package-privacy.json`, `archive-privacy.json`, `resource-inputs.json`,
`source-inputs.json` у конвейера.

**Итоговые строки протокола сценарий → панель.** `[scene-launch-ready]` снимает `launchPending`,
`[metro-replay-window]` отмечает окно реплея. Обе строки — текст на stdout, поэтому любая правка формата ломает
панель незаметно; это стоит помнить при D2.

**Форматы тейков.** `bl2-demo-take` (`scripts/takes/bl2_fridge.json:1`): `schema` 1, `map`, `mode`, `recorded`,
`duration`, `start_slot`, поля `t`, `x`, `y`, `z`, `pitch`, `yaw`, `trigger`, `mouse` и массив семплов — 154 732 байта
записанного пути мыши и камеры. `metro-fire-take` (`scripts/takes/metroll_revolution_wall.json:1`): сегменты
нажатий. `mafia-street-take` (`scripts/takes/mafia2_distillery.json:1`): залпы с координатами в сантиметрах.

## 24. Риски и находки

| Код | Находка | Где | Серьёзность |
| --- | --- | --- | --- |
| W9-01 | Единого механизма резерва нет: восемь маршрутов реализуют его независимо, с разной строгостью | `tools/SceneDisplay.ps1:215` и девять сценариев | средняя |
| W9-02 | Только Metro и Borderlands 2 удаляют файлы, созданные прогоном в папке сейвов; остальные маршруты оставляют их облаку | `scripts/Metro_TestScene.ps1:273`, `scripts/BL2_StressScene.ps1:1` | высокая |
| W9-03 | Маркер прогона никогда не резервируется и всегда удаляется; при падении между шагами игра остаётся без признака теста | `tools/SceneDisplay.ps1:215` | средняя |
| W9-04 | `Invoke-Scene` приводит режим `gpu` к `off` молча, без строки в отчёте | `scripts/FixPhysx_SceneLauncher.ps1:168` | низкая |
| W9-05 | Код возврата 2 у Arkham City означает «предупреждение», и точка входа сохраняет эту двойственность | `scripts/ArkhamCity_Benchmark.ps1:155` | низкая |
| W9-06 | `TdEngine.ini` требует синхронизации секции `IniVersion` с учётом перевода времени, иначе игра пересобирает конфиг | `scripts/ME_TestMode3.ps1:35` | высокая |
| W9-07 | Быстрый запуск Mirror's Edge патчит память процесса и потому исключён из загрузок; без него flyby-бенчмарк недоступен | `tools/UnhobbleX/Scenes.cs:90`, `tools/release.py:38` | средняя |
| W9-08 | Комментарий про «12 measured about 6% faster than 8» (`scripts/Cryo_TestScene.ps1:17` не подкреплён журналом) не подкреплённым журналом ни в репозитории, ни в артефактах | `scripts/Cryo_TestScene.ps1:30` | средняя |
| W9-09 | Дефолты потоков заданы в пяти местах сценариев независимо от панели | `scripts/FixPhysx_SceneLauncher.ps1:1`, `scripts/Cryo_TestScene.ps1:30`, `scripts/Metro_TestScene.ps1:17`, `scripts/ArkhamCity_Benchmark.ps1:25`, `scripts/Mafia2_TestMode3.ps1:30` | высокая |
| W9-10 | Остановка Arkham City по неподвижной картинке зависит от порога 4.0 и трёх подряд кадров; на RDP-выдаче диффы могут вести себя иначе | `scripts/ArkhamCity_Benchmark.ps1:110` | высокая |
| W9-11 | Распознавание итогов голосует 2 из 24; на нестандартном шрифте результат может быть тихо прочитан неверно | `scripts/ArkhamCity_Benchmark.ps1:148` | средняя |
| W9-12 | `performance.csv` Mafia II читает счётчик кадров по захардкоженному смещению `0x1404` (`scripts/Mafia2_TestMode3.ps1:247`); смена протокола не поймана ничем, кроме теста панели | `scripts/Mafia2_TestMode3.ps1:246` | средняя |
| W9-13 | Arkham GOTY хранит резерв боковыми файлами; после полузаписанного возврата помогают три ветки, но окно между шагами остаётся | `scripts/ArkhamGOTY_Benchmark_Direct_TEST.ps1:1` | средняя |
| W9-14 | `vsenv.bat` полагается на `vswhere` и `vcvars32.bat`, а отказ оформляется текстом без кода ошибки, полезного для автоматизации | `tools/vsenv.bat:7` | средняя |
| W9-15 | Конвейер жёстко зовёт `powershell.exe` по имени (`tools/release.py:322`), тогда как `pwsh` на стенде доступен, а голый `powershell` в PATH — нет | `tools/release.py:322`, `tools/UnhobbleX/Scenes.cs:181` | средняя |
| W9-16 | Guard не печатает значение находки, поэтому отладка ложного срабатывания требует локального запуска вручную | `tools/release.py:195` | низкая |
| W9-17 | Рекурсивный скан gzip и zip ограничен 64 МиБ; большой архив проверяется частично | `tools/audit_public_release.py:87` | средняя |
| W9-18 | Находка в истории переживает удаление из дерева, и единственный выход — переписать историю форка | `scripts/test_release_privacy.py:75` | высокая |
| W9-19 | Тейк Borderlands 2 весит 154 732 байта и попадает в оба архива; при удлинении записей размер пакета растёт линейно | `scripts/takes/bl2_fridge.json:1`, `tools/release.py:236` | низкая |
| W9-20 | Ни один из девяти маршрутов не проверялся на этом стенде: Steam не установлен, а `ffmpeg` есть только в `C:\ffmpeg\bin` и не в PATH | `docs/ru/00-build-on-4790k.md` | высокая |
| W9-21 | Сценарии ищут `ffmpeg` двумя ступенями (`FFMPEG` и PATH), тогда как панель знает третий — `C:\ffmpeg\bin`; на машине с `ffmpeg` вне PATH ветка `-Capture` падает, хотя панель пишет видео | `scripts/BL2_StressScene.ps1:109`, `tools/UnhobbleX/BenchmarkVideo.cs:136` | средняя |
| W9-22 | Хелпер правки ini берёт кодировку из `[Text.Encoding]::Default`: в PowerShell 5.1 это системная страница windows-1251, в pwsh 7 — utf-8, поэтому под pwsh 7 не-ASCII байты в ini игры заменяются на replacement-символы | `tools/SceneDisplay.ps1:89`, `scripts/ArkhamCity_Benchmark.ps1:253` | высокая | замером оболочек |

## 25. Связь с этапом поддержки и следующими волнами

Для этапа D волна даёт четыре конкретных вывода.

Пункт D1 получает пять новых точек правки потоков (пункт 22) и подтверждение, что значение из панели не доезжает до
сценариев само. Пункт D2 получает три факта: `vsenv.bat` ищет VS только через `vswhere`
(`tools/vsenv.bat:6`) и при отказе молча возвращает текстовое сообщение, а конвейер вызывает `powershell.exe` по
имени (`tools/release.py:322`), что на стенде с Git Bash без него в PATH требует явного пути; и замер двух оболочек стенда показал, что `[Text.Encoding]::Default` в
PowerShell 5.1 — `windows-1251`, а в pwsh 7 — `utf-8`, поэтому запуск сценариев под pwsh 7 меняет
байты ini игры (находка W9-22). Пункт D5 получает
подтверждение: захват видео у Borderlands 2 требует `FFMPEG`, в PATH его нет, и единственный работающий способ снять
производительность на этом стенде — `performance.csv` Mafia II и счётчик кадров в общем блоке. Пункт D4 связан с
Arkham City напрямую: метод остановки по неподвижной картинке и распознавание экрана на RDP-выдаче надо проверять
отдельно, иначе «результат бенчмарка» будет прочитан неверно.

Волна 10 (playground) продолжает тему тестов: `mode_switch_test.cs` показывает образец проверки констант по
заголовку loader'а, и тот же приём стоит применить к `WorkerPool` и пресету AVX2. Волна 11 собирает находки W9-01…W9-22
в сводный реестр вместе с находками W1–W8.
