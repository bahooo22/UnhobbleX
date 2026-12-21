# 10. Мини-игра: `playground/independent` и `playground/standalone`

Волна W10 разбирает два каталога `playground/`: `independent/` — самостоятельные решатели поверх Jolt, и
`standalone/` — оконная мини-игра, которая вызывает физику только через проектный интерфейс `Ph*`. Оба каталога
существуют, чтобы показывать и измерять то, чего не даёт `loader/`: полную многопоточную симуляцию без чужой
бинарной `PhysXCore.dll`.

## Содержание

1. [Зачем в репозитории своя мини-игра](#1-зачем-в-репозитории-своя-мини-игра)
2. [Площадь волны](#2-площадь-волны)
3. [Граница между двумя слоями](#3-граница-между-двумя-слоями)
4. [Проектный интерфейс `phys.h`](#4-проектный-интерфейс-phys-h)
5. [Обёртка Jolt в `phys_jolt.cpp`](#5-обёртка-jolt-в-phys_jolt-cpp)
6. [Решатель жидкости `ip::Fluid`](#6-решатель-жидкости-ip-fluid)
7. [Решатель ткани `ClothSolver`](#7-решатель-ткани-clothsolver)
8. [Пул `WorkerPool` и детерминизм распределения](#8-пул-workerpool-и-детерминизм-распределения)
9. [Мир Jolt в `world.h` и парсер `arena.h`](#9-мир-jolt-в-world-h-и-парсер-arena-h)
10. [Порядок одного шага сцены](#10-порядок-одного-шага-сцены)
11. [Игровой шаг `Physics::step` и 60 Гц логики](#11-игровой-шаг-physics-step-и-60-гц-логики)
12. [Жизненный цикл воды: бюджет, сон, пробуждение](#12-жизненный-цикл-воды-бюджет-сон-пробуждение)
13. [Сцены и что каждая проверяет](#13-сцены-и-что-каждая-проверяет)
14. [Боевой контур: снаряды, эффекты, лёд, вакуум](#14-боевой-контур-снаряды-эффекты-лёд-вакуум)
15. [Рендер воды, оверлей и взгляд](#15-рендер-воды-оверлей-и-взгляд)
16. [Тактование и адаптивная частота шага](#16-тактование-и-адаптивная-частота-шага)
17. [Сопоставимость режимов: `hash`, `Benchmark`, ABBA](#17-сопоставимость-режимов-hash-benchmark-abba)
18. [Карта self-test и что покрывает каждый тест](#18-карта-self-test-и-что-покрывает-каждый-тест)
19. [Сборка, `ctest`, аргументы запуска](#19-сборка-ctest-аргументы-запуска)
20. [Таблица интерфейсов волны](#20-таблица-интерфейсов-волны)
21. [Риски и находки](#21-риски-и-находки)
22. [Мост к этапу D](#22-мост-к-этапу-d)
23. [Что остаётся на W11](#23-что-остаётся-на-w11)

## 1. Зачем в репозитории своя мини-игра

`loader/` работает внутри чужих процессов и зависит от конкретной сборки `PhysXCore.dll`: точность и время шага
там наблюдаемы, но не управляемы. Мини-игра даёт два отсутствующих инструмента.

Первое — воспроизводимая площадка: geometry, массы и сид частиц заданы кодом и файлами ассетов, поэтому один и тот
же прогон на любом железе даёт тот же хеш состояния. Второе — контрольный эксперимент над самим собой: игра
реализует тот же протокол `ParCtl` и те же уровни исполнения, что и патчи `loader/`, но со своим решателем, и
сравнивает «одна нить» против «все нити» на равных (`playground/standalone/playground.cpp:465`).

Отсюда практические следствия для аудита: числа «ускорение» из `results\summary.json` сопоставимы с наблюдениями
панели, а формулировки оверлея в мини-игре переиспользуют портативный код из `loader/` без инъекции.

```mermaid
flowchart LR
  subgraph IND["playground/independent - решатели"]
    FS["ip::Fluid решатель воды"]
    WR["layout::World мир Jolt"]
    WP["WorkerPool пул задач"]
    AR["arena.h парсер UXB"]
  end
  subgraph SA["playground/standalone - игра"]
    PH["phys.h проектный интерфейс"]
    PJ["phys_jolt.cpp обёртка"]
    PG["playground.cpp каркас"]
    CS["cloth_solver.h ткань"]
    VR["water_renderer.h рендер"]
    OU["overlay_ui.c портативный оверлей"]
  end
  LO["loader паралинг и оверлей"]
  JO["Jolt физическая библиотека"]
  FS --> WR
  WP --> FS
  AR --> WR
  PG --> PH
  PH --> PJ
  PJ --> FS
  PJ --> WR
  PJ --> CS
  PG --> VR
  PG --> OU
  OU --> LO
  PJ --> JO
  WR --> JO
```

Схема границ: слева — самостоятельные решатели, справа — игра; стрелка означает «использует». `overlay_ui.c` —
единственный файл игры, который подключает исходник из `loader/` (`playground/standalone/overlay_ui.c:7`).

## 2. Площадь волны

Снято из дерева форка на коммите волны; строки — физически в файлах, включая пустые.

| Файл | Строк | Роль |
| --- | --- | --- |
| `playground/standalone/playground.cpp` | 2048 | каркас окна, `Physics`, шаг, бенч, self-test, `WinMain` |
| `playground/standalone/water_renderer.h` | 568 | GL-рендер поверхности воды, шейдеры, bloom, качество |
| `playground/standalone/phys_jolt.cpp` | 289 | единственная реализация интерфейса `Ph*` поверх Jolt |
| `playground/standalone/phys.h` | 161 | проектный интерфейс: типы, дескрипторы, классы |
| `playground/standalone/integrated_overlay.inl` | 110 | нативная OpenGL-презентация карточек оверлея |
| `playground/standalone/legacy_scene.h` | 86 | арена 2014 года: меши, текстуры, лучи |
| `playground/standalone/workshop.h` | 119 | генератор сцены Workshop со своим seed |
| `playground/standalone/water_lifecycle.inl` | 129 | бюджет воды, сон и пробуждение, реестр записей |
| `playground/standalone/ice_surface.inl` | 71 | маршировка поля по тетраэдрам в фасетчатую поверхность |
| `playground/independent/fluid_solver.h` | 157 | решатель SPH-подобной жидкости |
| `playground/independent/world.h` | 110 | мир Jolt, авторские расширения плана |
| `playground/independent/fluid_test.cpp` | 68 | ctest-проверки решателя воды |
| `playground/independent/arena.h` | 47 | парсер `.uxb` |
| `playground/independent/CMakeLists.txt` | 66 | цели, флаги, четыре теста |
| `playground/standalone/shooter.h` | 36 | типы тел, эффекты, бомбы, статистика |
| `playground/standalone/parallel.h` | 39 | `WorkerPool` |
| `playground/standalone/cloth_solver.h` | 40 | PBD-ткань |
| `playground/standalone/cloth_test.cpp` | 71 | ctest-проверки ткани |
| `playground/standalone/water_gun.h` | 106 | боеприпасы, `Player`, без обращений к SDK |
| `playground/standalone/zerog.h` | 19 | геометрия станции невесомости |
| `playground/standalone/step_rate.h` | 19 | адаптивная частота шага |
| `playground/standalone/view_culling.h` | 26 | объём видимости из GL-матриц |
| `playground/standalone/overlay_ui.c` | 18 | подстановка формулировок портативного оверлея |

Каталог `standalone/` целиком: **80 файлов, 7 659 строк**; `independent/`: **12 файлов, 647 строк**; вместе
**8 306 строк**. Остальные файлы волны — сценарные `.inl` (физика сцен) и тестовые `.inl` (20 подсоединённых
тестов), разбор каждого — в разделах 13 и 18.

## 3. Граница между двумя слоями

Главное архитектурное решение волны: игра не знает, какая библиотека стоит под ней. `phys.h` написан «от вызова»,
а не «от вендора» — в нём нет ни одного типа Jolt или PhysX, и это видно по первой строке комментария
(`playground/standalone/phys.h:2`).

```mermaid
flowchart TD
  GAME["playground.cpp и сценарные inl - только Ph вызовы"] --> IF["phys.h"]
  IF --> IMPL["phys_jolt.cpp"]
  IMPL --> J1["Jolt BodyInterface"]
  IMPL --> J2["ip::Fluid из independent"]
  IMPL --> J3["ClothSolver own"]
  J2 --> J1
  style IF fill:#f6f6f6
```

Практические последствия, подтверждённые чтением:

- `PhActor` хранит не указатель на тело Jolt, а `PhU32 body` — идентификант `BodyID` (`playground/standalone/phys.h:119`),
  поэтому копия актора в кадре рендера не может «протухнуть».
- Меш-геометрия в `PhTriangleMesh` — обычная `std::vector` точек и индексов, без `cooked`-структур
  (`playground/standalone/phys.h:101`), то есть ассет всегда пересобирается на целевом CPU.
- Ткань и вода живут отдельными `Impl`-объектами внутри сцены, а не в акторах
  (`playground/standalone/phys_jolt.cpp:79`, `playground/standalone/phys_jolt.cpp:89`).

## 4. Проектный интерфейс phys.h

Математика и классы, определённые в заголовке.

```mermaid
classDiagram
  class PhVec3 {
    +float x,y,z
    +dot(v) float
    +cross(v) PhVec3
    +magnitude() float
    +normalize() float
    +isFinite() bool
    +min(v) void
    +max(v) void
  }
  class PhMat33 {
    +PhVec3 c[3]
    +id()
    +rotX(a) rotY(a) rotZ(a)
    +transposeTimes(v) PhVec3
    +setRowMajor(m)
  }
  class PhMat34 {
    +PhMat33 M
    +PhVec3 t
    +op_mult(v) PhVec3
    +op_mod(v) PhVec3
    +getInverseRT(out)
    +getColumnMajor44(m)
  }
  class PhMaterial {
    +PhMaterialDesc desc
    +getMaterialIndex() PhMaterialIndex
    +setDynamicFriction(v)
  }
  class PhShapeDesc {
    +PhMaterialIndex materialIndex
    +PhMat34 localPose
    +PhShapeType type
  }
  class PhBoxShapeDesc
  class PhSphereShapeDesc
  class PhCapsuleShapeDesc
  class PhPlaneShapeDesc
  class PhConvexShapeDesc
  class PhTriangleMeshShapeDesc
  class PhShape
  class PhActor {
    +getGlobalPosition() PhVec3
    +getGlobalPose() PhMat34
    +setGlobalPosition(p)
    +getLinearVelocity() PhVec3
    +addForce(f,mode,wake)
    +addForceAtPos(f,p,mode,wake)
    +isSleeping() bool
    +wakeUp(seconds)
    +readBodyFlag(f) bool
    +raiseActorFlag(f)
    +getNbShapes() PhU32
  }
  class PhScene {
    +createActor(d) PhActor
    +releaseActor(a)
    +createMaterial(d) PhMaterial
    +raycast(o,d,len,hit,normal,ignore) bool
    +createFluid(d) PhFluid
    +createCloth(d) PhCloth
    +setThreads(n)
    +setStepSeconds(s)
    +step(dt)
    +stepTimings(out)
  }
  class PhPhysicsSDK {
    +createScene(d) PhScene
    +releaseScene(s)
    +createTriangleMesh(d)
    +createConvexMesh(d)
    +createClothMesh(d)
  }
  class PhFluid {
    +addParticles(data) PhU32
    +updateParticles(data)
  }
  class PhCloth {
    +isSleeping() bool
    +setWindAcceleration(v)
    +addForceAtVertex(f,vertex,mode)
    +attachVertexToGlobalPosition(vertex,p)
  }
  PhShapeDesc <|-- PhBoxShapeDesc
  PhShapeDesc <|-- PhSphereShapeDesc
  PhShapeDesc <|-- PhCapsuleShapeDesc
  PhShapeDesc <|-- PhPlaneShapeDesc
  PhShapeDesc <|-- PhConvexShapeDesc
  PhShapeDesc <|-- PhTriangleMeshShapeDesc
  PhPhysicsSDK --> PhScene
  PhScene --> PhActor
  PhActor --> PhShape
  PhScene --> PhFluid
  PhScene --> PhCloth
  PhActor o-- PhMaterial
```

Ключевые договорённости интерфейса, видимые из определений:

- Оператор `%` у `PhMat34` — перевод мировой точки в локальную систему позы (`playground/standalone/phys.h:64`);
  игрок читает им локальные координаты частицы относительно тела.
- `PhBodyDesc.maxAngularVelocity` и пороги сна по умолчанию равны `-1`, то есть «как у решателя», а не ноль
  (`playground/standalone/phys.h:112`).
- Флаги разделены на два пространства: `PhBodyFlag` (гравитация, кинематика) и `PhActorFlag` (отключение
  столкновений) — разные по смыслу, и в обёртке они ведут себя по-разному: тело меняет слой, актор меняет фильтр.
- `PhScene::stepTimings` отдаёт восемь чисел в фиксированном порядке (ткань, твёрдые тела, пять стадий воды,
  вода-по-ткани), что и питает профиль кадра (`playground/standalone/phys.h:153`).

## 5. Обёртка Jolt в phys_jolt.cpp

Единственный файл, который переводит язык `Ph*` в язык Jolt.

```mermaid
classDiagram
  class PhSceneImpl {
    +PhysicsSystem physics
    +TempAllocatorImpl temp 64MiB
    +JobSystemThreadPool jobs
    +deque~PhMaterial~ materials
    +set~PhActor*~ actors
    +unique_ptr~PhFluidImpl~ water
    +vector~unique_ptr~PhClothImpl~~ cloths
    +double timings[8]
    +bodiesNear(box)
    +collideCloth(cloth)
    +stepCloth(cloth)
    +waterOnCloth()
    +makeShape(desc)
    +step(dt)
  }
  class PhFluidImpl {
    +ip::Fluid solver
    +WaterFilter filter
    +compact()
    +publish()
  }
  class PhClothImpl {
    +ClothSolver solver
    +vector~int~ cells
    +key(x,y,z) int
    +refreshBounds()
    +refreshGrid()
    +wake()
    +publish()
  }
  class Layers {
    +StaticLayer
    +MovingLayer
    +GhostLayer
  }
  class Filters {
    +BroadLayers
    +PairFilter
    +BroadFilter
    +WaterFilter
  }
  PhSceneImpl *-- PhFluidImpl
  PhSceneImpl *-- PhClothImpl
  PhSceneImpl --> Layers
  PhSceneImpl --> Filters
```

На схеме `PhSceneImpl`, `PhFluidImpl` и `PhClothImpl` написаны слитно: имя класса в mermaid не может
содержать `::`, а в коде это pimpl-структуры `PhScene::Impl` (`playground/standalone/phys_jolt.cpp:103`),
`PhFluid::Impl` (`playground/standalone/phys_jolt.cpp:79`) и `PhCloth::Impl`
(`playground/standalone/phys_jolt.cpp:89`).

Три находки по коду обёртки, важные и для понимания точности, и для правок:

- Слоёв три, а не два: статика, движение и «призраки» — тела с `PH_BF_KINEMATIC` попадают в `GhostLayer` и
  исключаются из пар (`playground/standalone/phys_jolt.cpp:202`).
- Фрикция комбинируется по-разному по флаг-биту формы: `combineFriction` берёт максимум, если у тела стоит
  `MaxFrictionBit`, иначе среднее; restitution всегда среднее (`playground/standalone/phys_jolt.cpp:57`).
- Тонкие формы (характерный размер меньше `0.045`) получают `mInertiaMultiplier = 6.f`, чтобы стеклянные осколки
  не кувыркались неестественно (`playground/standalone/phys_jolt.cpp:218`) — это подстройка зрелищности, а не
  физики, и она влияет на сравниваемость с реальным PhysX.

Конвейер создания тела: `makeShape` для каждой формы → compound при количестве форм больше одной → плотность из
дескриптора (в игре 180) → масса из объёма → флаги → `LinearCast` для сфер (`playground/standalone/phys_jolt.cpp:213`).
Плоскость реализована как смещённый бокс 4000×1×4000 (`playground/standalone/phys_jolt.cpp:189`), то есть «пол» в
игре всегда конечный и его координаты видны в статистике лучей.

Convex-меш строится `ConvexHullBuilder` с допуском `1e-3f` и лимитом 256 граней
(`playground/standalone/phys_jolt.cpp:284`); при неудаче форма откатывается на бокс — осколки стекла никогда не
теряют тело.

## 6. Решатель жидкости ip::Fluid

Пять стадий, пять чисел тайминга, одна цель: дать струе вес и сохранить детерминизм.

```mermaid
classDiagram
  class Fluid {
    +float restDensity 5.0
    +float contactSkin 0.015
    +unsigned grain 256
    +unsigned limit 12000
    +unsigned neighbors 32
    +float particleMass 0.02
    +float maxBodyImpulsePerSecond 150.0
    +float gravity -17.31
    +float kernelRadius 0.48
    +double stageMS[5]
    +setThreads(n)
    +emit(pos,vel,n)
    +buildNeighbors(cap)
    +step(owner,dt)
    +meanDensity() float
  }
  class Drop {
    +Vec3 position
    +Vec3 velocity
    +Vec3 predicted
    +unsigned contact
  }
  class Cell {
    +int x
    +int y
    +int z
  }
  class CellHash {
    +operator() c
  }
  class WorkerPool {
    +Call typedef
    +count() size_t
    +resize(threads)
    +run(size,chunk,body)
    +publish(...)
    +stop()
  }
  Fluid o-- Drop
  Fluid ..> Cell
  Cell --> CellHash
  Fluid --> WorkerPool
```

Стадии `step` и их константы (полный разбор порядка — раздел 10):

| Стадия | Что делает | Константа | Якорь |
| --- | --- | --- | --- |
| Предсказание | гравитация плюс перенос в `predicted` | `gravity = -17.31` | `playground/independent/fluid_solver.h:88` |
| Соседи | счётная сортировка ячеек, 32 соседа максимум | `neighbors = 32`, `grain = 256` | `playground/independent/fluid_solver.h:46` |
| Плотность | три итерации Якоби с коротким выходом | `lambda = -constraint / (gradSq + sum + 0.02)` | `playground/independent/fluid_solver.h:96` |
| Столкновения | луч по телам и полу, скольжение | `contactSkin = 0.015`, импульс не больше `0.35` | `playground/independent/fluid_solver.h:120` |
| Импульсы телам | сумма по телам с потолком в секунду | `maxBodyImpulsePerSecond = 150` | `playground/independent/fluid_solver.h:139` |
| Сглаживание | XSPH плюс потолок скорости | `smooth = 1 - pow(0.92, rate)`, потолок `80` | `playground/independent/fluid_solver.h:148` |

`emit` при переполнении вытесняет старые капли, а не новые (`playground/independent/fluid_solver.h:75`) — поэтому
«свежий» выстрел всегда доживает до кадра, а дальняя часть фонтана исчезает.

## 7. Решатель ткани ClothSolver

Собственный PBD-решатель: частицы, два типа связей, никакого внешнего кода.

```mermaid
classDiagram
  class ClothSolver {
    +vector~Vec3~ positions
    +vector~Vec3~ previous
    +vector~Vec3~ normals
    +vector~float~ mass
    +vector~float~ inverseMass
    +vector~Link~ links
    +vector~unsigned~ indices
    +float density
    +float damping
    +build(desc)
    +pin(vertex)
    +integrate(dt)
    +solve(iterations,stretch,bend)
    +updateNormals()
    +largestMoveSquared() float
  }
  class Link {
    +unsigned a
    +unsigned b
    +float rest
    +int kind
  }
  ClothSolver o-- Link
```

- Массы берутся из площадей треугольников: каждый треугольник даёт треть площади своей вершине
  (`playground/standalone/cloth_solver.h:14`), поэтому занавеска из `cloth_test.cpp` с плотностью `0.175`
  физически весит столько, сколько выглядит.
- Изгибные связи строятся по парам противоположных углов общего ребра (`playground/standalone/cloth_solver.h:22`),
  то есть ткань держит форму без дополнительных балок.
- Жёсткость растяжения превращается в итерационный множитель `perIteration = 1 - pow(1 - s, 1/iterations)`
  (`playground/standalone/cloth_solver.h:29`): результат почти не зависит от числа итераций, что и проверяет тест
  различения мягкой и жёсткой шторки.

Шаг ткани в сцене — это отдельный цикл, не Jolt: интегрирование → `solve` → коллизии с телами и водой → нормали →
проверка сна (`playground/standalone/phys_jolt.cpp:138`). Сон наступает, когда `largestMoveSquared()` держится ниже
`4e-6f` сорок пять шагов подряд (`playground/standalone/phys_jolt.cpp:144`).

Коллизии ткани (`playground/standalone/phys_jolt.cpp:119`) сделаны двумя проходами: сначала «замётенный» луч по
каждому узлу с кожицей `max(0.02, thickness)`, затем сферические зонды радиусом `0.06` по узлам и центрам
треугольников. Импульс телу ограничен `4 * mass / 1000 + 0.5` — занавеска может толкнуть мяч, но не выбить стену.

## 8. Пул WorkerPool и детерминизм распределения

```mermaid
sequenceDiagram
  participant C as Вызывающий поток
  participant W1 as Работник 1
  participant W2 as Работник N
  C->>C: publish задачу и generation
  C->>W1: condition_variable notify
  C->>W2: condition_variable notify
  W1->>W1: next.fetch_add grain
  W2->>W2: next.fetch_add grain
  W1-->>C: active decrement
  W2-->>C: active decrement
  C->>C: берёт куски наравне с работниками
  C-->>C: ждёт active равно нулю
```

Особенности пула, из которых следует и производительность, и детерминизм:

- Вызывающий поток сам участвует в работе и является первым членом команды (`playground/independent/parallel.h:30`),
  поэтому «1 поток» в замерах — это только вызывающий, без работников.
- Ожидание — спин на 2000 `_mm_pause()` с переходом на `condition_variable` (`playground/independent/parallel.h:20`):
  короткие задачи не будят систему, длинные не жгут CPU.
- Куски берутся атомарным `fetch_add(grain)` (`playground/independent/parallel.h:19`), а комментарий прямо говорит:
  тела пишут по индексу, поэтому порядок раздачи не влияет на результат
  (`playground/independent/parallel.h:11`).
- `run` выполняет синхронно в текущем потоке, если работников нет или массив короче куска
  (`playground/independent/parallel.h:32`) — на малых сценах пул не включается вообще.

Соседний факт: `buildNeighbors` использует counting sort именно ради стабильного порядка ячеек
(`playground/independent/fluid_solver.h:46`), а не ради скорости. Вместе с `grain` это даёт побитовое равенство
состояния при разном числе потоков — его проверяет тест `playground/independent/fluid_test.cpp:36`.

## 9. Мир Jolt в world.h и парсер arena.h

```mermaid
classDiagram
  class World {
    +PhysicsSystem physics
    +TempAllocatorImpl temp 32MiB
    +JobSystemThreadPool jobs
    +vector~Rigid~ bodies
    +double lastMS
    +unsigned steps
    +add(shape,position,dynamic,rotation)
    +box(p,half,dynamic,rotation,render)
    +ball(p,velocity)
    +remove(id)
    +loadArena(arena)
    +ray(origin,dir,len)
    +step(dt)
  }
  class Rigid {
    +BodyID id
    +Vec3 half
    +bool sphere
    +int projectileType
    +bool render
    +int arenaObject
  }
  class Arena {
    +vector~ArenaObject~ objects
    +vector~ArenaTriangle~ triangles
  }
  class ArenaObject {
    +char name
    +Mat44 transform
    +int kind
  }
  class Layers {
    +GetLayer override
  }
  class PairFilter {
    +ShouldCollide override
  }
  World o-- Rigid
  World ..> Arena
  Arena o-- ArenaObject
  World --> Layers
  World --> PairFilter
```

Загрузка арены (`playground/independent/world.h:61`) делает три вещи: `kind == 1` становится TriangleMesh-полом,
`kind == 2` и `kind == 3` — динамическими боксами, сразу «спящими», затем поверх авторского плана достраиваются
расширения: мост нулевой гравитации, перила и стены физикс-онли с `render = false`, разрез перила под мостом,
девять блоков, руины, мост дома, палуба открытого пола (`playground/independent/world.h:94`). Порядок важен:
`OptimizeBroadPhase()` вызывается один раз после всех добавлений.

Парсер `.uxb` держит три стены проверок: магия `UXBGE02`, лимиты `nm <= 128`, `no <= 2048`, `nt <= 32` и чтение не
больше 16 000 000 байт (`playground/independent/arena.h:33`, `playground/independent/arena.h:30`), плюс
`static_assert` на размер треугольника 76 байт (`playground/independent/arena.h:47`).

Постоянные планировки вынесены в `openfloor.h`: станция 17, полуостров `half = 24`, мост `bridgeZ = 51`,
восточное перило `57.95f`, шесть «домов» цели (`playground/independent/openfloor.h:10`). Авторские массивы
координат генерируются скриптом и лежат в `edited_layout.inl` — файл помечен как производный, правится не руками.

## 10. Порядок одного шага сцены

```mermaid
sequenceDiagram
  participant G as Игровой цикл
  participant S as PhSceneImpl step
  participant CL as Ткани
  participant PH as Jolt Update
  participant WT as Вода
  participant OV as Оверлей
  G->>S: step dt
  S->>CL: refreshBounds, integrate, solve, collide
  CL-->>S: время ткани в слот 0
  S->>PH: physics Update
  PH-->>S: время тел в слот 1
  S->>WT: compact и solver step
  WT-->>S: пять стадий в слоты 2..6
  S->>WT: waterOnCloth и publish
  WT-->>S: итог в слот 7
  S-->>G: шаг завершён
  G->>OV: pg_overlay_step_ms
```

Порядок зафиксирован в `playground/standalone/phys_jolt.cpp:270`. Он не «оптимизирован», а выверен под наблюдаемость:
ткани считаются до Jolt, потому что коллизии ткани используют позы тел прошлого шага, а вода — после, чтобы
импульсы воды попадали в следующий `Update`. Вода публикуется в буферы SDK-подобного интерфейса один раз за шаг
(`playground/standalone/phys_jolt.cpp:79`), и `compact()` перед этим убирает удалённые частицы, чтобы индексы
остались плотными.

`bodiesNear` строит AABox и будит только активные тела (`playground/standalone/phys_jolt.cpp:113`) — спящая стопка
коробок не просыпается от того, что рядом пролетела капля.

## 11. Игровой шаг Physics::step и 60 Гц логики

Игровая логика и физика шага рассинхронизированы намеренно: физика может идти на 30, 60 или 120 Гц, а правила
игры — всегда на 60 Гц.

```mermaid
flowchart TD
  START[Вызов step с dt] --> TICKS{накоплено gameplay ticks}
  TICKS -->|есть| MAINT[maintainWater и бюджет]
  MAINT --> PLAYER[капсула игрока кинематика плюс будка воды]
  PLAYER --> COMBAT[заморозка, лёд, combatStep, вакуум]
  COMBAT --> GLASS[стекло, станции, занавески]
  GLASS --> ZERO[zero-G и hurricane]
  ZERO --> EMIT[эмиссия batches и водяной пистолет]
  EMIT --> HOUSE[домашняя вода, trim, settle]
  HOUSE --> PADDLE[анимация весла]
  PADDLE --> SDK[PhScene step]
  SDK --> SYNC[syncWater, stabilizeIce, combatContacts]
  SYNC --> CLEAN[cleanupDeepFloor, drainWaterfall, stepRocks]
  CLEAN --> HIST[история кадров и флаги оверлея]
  HIST --> DONE[timingSums из stepTimings]
```

Размер блока эмиссии зависит от режима: в «кроличьей» сцене пачка `rabbitBatch` из
`min(96, max(1, cap/800)*3)` (`playground/standalone/playground.cpp:79`), в остальном — `capacity/400`. Это
сглаживает пик плотности, и вместе с тем делает число частиц после N шагов функцией только от N и capacity.

Логи внутри шага измеряются отдельно от стадий решателя — счётчик `logicLap` даёт двенадцать сумм
(`playground/standalone/playground.cpp:99`), и печать профиля кадра различает «Step parts» и «Game logic parts»
(`playground/standalone/playground.cpp:645`).

Точка, где игра встречается с протоколом панели: `Physics::mode` пишет уровень исполнения в общий блок
`ParCtl` атомарной операцией и сбрасывает историю (`playground/standalone/playground.cpp:168`), а `step` читает
обратно `calls_par`, `last_woken`, `last_tasks` (`playground/standalone/playground.cpp:330`). То есть мини-игра —
полноценный «клиент» того же контракта, что и патченные игры, и оверлей здесь показывает те же поля.

### 11.1 Игрок и страховочный пол: `legacy_player.inl`, `deep_floor.inl`

Файл включается внутрь `Physics` в `playground/standalone/playground.cpp:892`, поэтому все его функции — методы
класса, а не свободные функции.

| Функция | Якорь | Что решает |
| --- | --- | --- |
| `advanceMaxNoClip` | `playground/standalone/legacy_player.inl:1` | режим полёта сквозь стены: ограничение скорости на шаг |
| `legacyFloor` | `playground/standalone/legacy_player.inl:7` | высота пола под глазами |
| `legacyJumpSpeed` | `playground/standalone/legacy_player.inl:17` | прыжок — `6` метров в секунду, умноженные на `1.732050808`, а внутри нулевой гравитации берётся `zerog::jumpSpeed` |
| `updateDeepFloorRespawn` | `playground/standalone/legacy_player.inl:18` | секунда контакта со страховочным полом до респавна |
| `advanceLegacyPlayer` | `playground/standalone/legacy_player.inl:25` | весь шаг игрока: капсула, опора, наклоны, ловушка |

Три решения здесь стоят того, чтобы их зафиксировать. Первое — пол считается по **настоящим треугольникам** уровня, а
не по bounding box, потому что авторские меши имеют большие габариты с дырами внутри
(`playground/standalone/legacy_player.inl:11-12`). Второе — из капсулы точка вырезается операциями clamp по каждой оси бокса
(`playground/standalone/legacy_player.inl:43`), то есть препятствие проверяется как «ближайшая точка на коробке», а не как пересечение
объёмов. Третье — тонкие домино и мелкие фрагменты реагируют на капсулу SDK, тогда как стены, крупное дерево и
оснастка комнаты ограничивают ходьбу здесь же (`playground/standalone/legacy_player.inl:34-35`), а наклонные плиты долины считаются только
полом: по ним луч ходит, но не упираются (`playground/standalone/legacy_player.inl:37`).

`deep_floor.inl` — двадцать строк, ищущие настоящую ловушку по её авторской геометрии
(`playground/standalone/deep_floor.inl:2`), и снимающие её (`playground/standalone/deep_floor.inl:8`); секунда отсчитывается **от первого касания**, даже если
тело потом отскочило (`playground/standalone/deep_floor.inl:7`). Файл подключается на этапе сборки арены — `playground/standalone/playground.cpp:274`.
Связка с игроком прямая: `updateDeepFloorRespawn` передаёт в этот модуль признак контакта.

## 12. Жизненный цикл воды: бюджет, сон, пробуждение

Вода — самый дорогой ресурс, и вокруг неё построена отдельная учётная система. Каждой живой капле соответствует
запись в `std::map<uint64_t, WaterRecord>`, а индекс спящих даёт обход в стабильном порядке
(`playground/standalone/water_lifecycle.inl:8`).

```mermaid
flowchart LR
  EMIT[эмиссия из ствола] --> ADD[addWater с токеном рождения]
  ADD --> LIVE[живая запись в water]
  LIVE --> SETTLE{тихо 45 шагов и только статика}
  SETTLE -->|да| SLEEP[noteAsleep и PH_FP_DELETE]
  SLEEP --> ASLEEP[спящий индекс]
  ASLEEP --> WAKE{тело рядом или новая струя}
  WAKE -->|да| RE[addWater с прежним токеном]
  RE --> LIVE
  LIVE --> OVER{превышен waterLimit}
  OVER -->|да| RET[retireWater окно возраста]
  RET --> DEL[deleteWater]
```

Числа и правила:

- Бюджет: `min(10000, baseCapacity)`, а на третьем уровне исполнения — умноженный на шесть
  (`playground/standalone/water_lifecycle.inl:4`), то есть «приближённые» режимы покупают объём ценой точности.
- Порог спокойствия: квадрат скорости меньше `0.055`, есть контакт со статикой и нет контакта с динамикой, сорок пять шагов подряд (`playground/standalone/water_lifecycle.inl:117`).
- Сон — это удаление из SDK с сохранением записи, а не заморозка тела: `PH_FP_DELETE` передаётся пачкой в
  `updateParticles` (`playground/standalone/water_lifecycle.inl:11`).
- Пробуждение идёт по индексу спящих и строго ограничено 1024 каплями за вызов
  (`playground/standalone/water_lifecycle.inl:79`).
- При переполнении выбор жертвы — окно из 256 записей, причём каждое шестнадцатое удаление берёт самую старую
  каплю, чтобы ни одна не выживала вечно по случайности (`playground/standalone/water_lifecycle.inl:44`).
- На уровне 2, если шаг дольше 12 мс, эмиссия режется вдвое, а при 16 мс — вчетверо
  (`playground/standalone/water_lifecycle.inl:55`); это единственное место мини-игры, где качество симуляции
  меняется от времени шага.

Слияние капель (`representative`) позволяет рендеру и реестру воды показывать «лужу» как одну запись, тогда как
SDK считает только представителя; при исчезновении представителя подписчик освобождается в последней валидной
позиции (`playground/standalone/water_lifecycle.inl:29`).

## 13. Сцены и что каждая проверяет

Десять сценарных `.inl` плюс их заголовки. Все они — часть `struct Physics`, подключаются внутрь определения
(`playground/standalone/playground.cpp:199`).

| Сцена | Источник | Что моделирует | Зачем в игре |
| --- | --- | --- | --- |
| Legacy 2014 | `legacy_physics.inl`, `legacy_scene.h` | арена оригинального демо, меши и текстуры из `assets` | точка отсчёта «как было»: геометрия неизменяема, поэтому её можно сравнить со скриншотом оригинального PhysX 2014 года |
| Открытый пол | `openfloor_physics.inl` | карта без стен, мосты, перила, руины | проверяет, что физика не зависит от «коробки танка» |
| Дом со стеклом | `house_physics.inl`, `glass_physics.inl`, `glass.h` | 22 панели, осколки, усадка бюджета | нагрузочный тест на число convex-форм |
| Workshop | `workshop_physics.inl`, `workshop.h` | генератор ящиков, обломки, визуальные эффекты | повторяет страницу сравнения AO, own seed для воспроизводимости |
| Waterfall | `waterfall_physics.inl`, `waterfall.h` | река, уступ, бассейн, слив в пещере | бесконечный поток в общем бюджете частиц |
| Hurricane | `hurricane_physics.inl` | остров, шторм, collision-поверхности вместо отдельного пола | проверка «пол = геометрия», без невидимых плит |
| Zero-G | `zerog_physics.inl`, `zerog.h` | станция 2, оболочка, пониженная гравитация | общая SPH-жидкость в невесомости |
| Vacuum gun | `vacuum_gun.inl` | конусное поле, инвентарь капель | разрежение воды и её возврат |
| Ice | `ice_physics.inl`, `ice_lifecycle.inl`, `ice_surface.inl`, `ice_mesh_physics.inl`, `ice_sparks.inl` | заморозка, фасетчатая поверхность, convex-аппроксимация, раскалывание | связывает воду с твёрдым телом без потери массы |
| Debris | `debris_physics.inl`, `debris_rocks.h` | кольцо камней без rigid body | сотни обломков ценой одного решателя |

Общий приём в трёх сценах (waterfall, hurricane, debris): часть объектов существует только как данные рендера или
как «кольцо» с собственным шагами, чтобы не плодить тела в Jolt. В `waterfall_physics.inl` поток сливается в
пещере, поэтому внутри общего бюджета частиц он может идти неограниченно
(`playground/standalone/waterfall.h:1`).

Демонстрационные станции (`demo_stations.h`, `demo_physics.inl`) дают три точки танка/кролика/водопада с общим
центром и поиском ближайшей по взгляду (`playground/standalone/demo_stations.h:12`), и делят один бюджет частиц
— то есть переключение станции не сбрасывает воду, а продолжает её симуляцию.

### 13.1 Рендер-слой сцен: девять подключаемых файлов

Каждая сцена имеет свой файл рисования, и все они включаются **внутрь** одного класса, поэтому порядок включений
задаёт видимость имён: `demo_render.inl` вызывает `glassShard` и `houseFixtures`, потому что подключён раньше них.

| Файл | Ключевые функции | Куда подключён |
| --- | --- | --- |
| `legacy_render.inl` | `objectBounds`, `bodyInView`, `legacyGeometry`, `legacySky`, `legacyWorld` и два GLSL-шейдера внутри строки | `playground/standalone/playground.cpp:1134` |
| `debris_render.inl` | `meshes`, `writeRock`, `refreshRocks`, `drawRocks` | `playground/standalone/legacy_render.inl:2` |
| `demo_render.inl` | `ensureDemoFont`, `demoText`, `grassGround`, `openFloor`, `demoSolid`, `demoFixtures`, `zerogFixtures`, `demoGlass` | `playground/standalone/legacy_render.inl:3` |
| `hurricane_render.inl` | `hurricaneFixtures` и спиральные ленты ветра | `playground/standalone/legacy_render.inl:4` |
| `waterfall_render.inl` | `noise`, `shade`, `top`, `side`, `block`, `plate`, `boulder`, `cone`, `tree`, `waterfallFixtures`, `waterfallSign` | `playground/standalone/legacy_render.inl:5` |
| `glass_render.inl` | `glassShard`, `glassShadowCasters` | `playground/standalone/demo_render.inl:1` |
| `workshop_render.inl` | `shopColor`, `shopFixed`, `shopBox`, `workshopSolid`, `workshopFixed`, `workshopSign`, `ensurePuffTexture`, `workshopEffects` | `playground/standalone/demo_render.inl:35` |
| `house_render.inl` | `houseFixtures` — восемь строк, подход к отредактированному острову со стороны отрицательной `Z` | `playground/standalone/demo_render.inl:114` |
| `combat_render.inl` | `orb`, `iceBody`, `combatBody`, `gravityBombEffect`, `combatEffects` | `playground/standalone/playground.cpp:1133` |

```mermaid
flowchart TD
    A["playground.cpp включает combat_render и legacy_render"] --> B["legacy_render.inl"]
    B --> C["debris_render.inl - один общий буфер вершин"]
    B --> D["demo_render.inl"]
    D --> E["glass_render.inl"]
    D --> F["workshop_render.inl"]
    D --> G["house_render.inl"]
    B --> H["hurricane_render.inl"]
    B --> I["waterfall_render.inl"]
```

Три принципа, которые эти файлы повторяют разными словами. Первый — статичное кешируется в display list и
перестраивается только когда изменение реально: оснастка демки меняется при переключении тумблера
(`playground/standalone/demo_render.inl:61-62`), цех — только когда взрыв освободил полки (`playground/standalone/workshop_render.inl:1-4`). Второй — оседающие
камни не требуют работы процессора каждый кадр: у каждой горы свой фиксированный слот в общем буфере, и он
переписывается лишь при изменении (`playground/standalone/debris_render.inl:1-2`), а покоившийся камень погружается в землю, пока сжимается
(`playground/standalone/debris_render.inl:25`). Третий — прозрачное рисуется без записи глубины, чтобы реконструкция поверхности воды
видела сквозь переднюю стенку (`playground/standalone/demo_render.inl:100-101`), и осколки стекла попадают в карту теней тем же способом,
что и капли: после копирования глубины только по телам (`playground/standalone/glass_render.inl:12-13`).

Отсечение видно в двух местах с разной строгостью: `bodyInView` отсекает тела по локальной ограничивающей сфере,
построенной один раз (`playground/standalone/legacy_render.inl:7-9`, `playground/standalone/legacy_render.inl:17`), но кролики и лёд рисуют свои меши сами и
потому не отсекаются никогда (`playground/standalone/legacy_render.inl:15-16`). Небо — полная сфера вокруг всей карты с фиксированным
направлением (`playground/standalone/legacy_render.inl:34-36`), а шейдер неба инвертирует матрицу вида, чтобы скайбокс следовал за взглядом,
но не за положением (`playground/standalone/legacy_render.inl:68`). Запас по глубине теней растёт вместе с шагом карты, иначе на плоских
поверхностях появляются диагональные полосы (`playground/standalone/legacy_render.inl:79-80`).

## 14. Боевой контур: снаряды, эффекты, лёд, вакуум

```mermaid
flowchart TD
  SHOT[выстрел watergun или shooter] --> KIND{тип боеприпаса}
  KIND -->|Ball| BODY[обычное тело]
  KIND -->|Explosive| BLAST[взрыв и осколки]
  KIND -->|Water| JET[струя частиц]
  KIND -->|Implosion| IMP[схлопывание]
  KIND -->|Ice| FRZ[freezeWater и hull]
  KIND -->|Vacuum| VAC[конусное поле]
  BODY --> STAT[Stats shots hits destroyed score]
  BLAST --> STAT
  JET --> STAT
  IMP --> STAT
  FRZ --> STAT
  VAC --> STAT
  STAT --> HASH[участвует в hash]
```

Пять «бомб» (`Implosion`, `Repulsor`, `ZeroG`, `Lift`, `Crush`) имеют длительности 3/8/4/4/5 секунд и радиусы
10/8/9 (`playground/standalone/shooter.h:12`). Типы тела перечислены двадцатью четырьмя значениями `BodyKind`,
и от выбора зависит лимит жизни и отклик на обстрел (`playground/standalone/shooter.h:5`).

Заморозка сделана в два представления: игровая поверхность строится маршировкой расстояний по тетраэдрам и даёт
замкнутую фасетчатую оболочку, включая вогнутости, а физическое тело получает отдельно «сваренный» convex-аппроксимация
(`playground/standalone/ice_surface.inl:1`). Лёд при появлении не получает крупных импульсов, пока перекрывающиеся
осколки улягутся (`playground/standalone/ice_lifecycle.inl:38`), и один burst даёт ровно один ограниченный чанк
(`playground/standalone/ice_physics.inl:2`).

Вакуум-пушка работает в радиусе `20 * sqrt(clamp(strength, 0.5, 2))` (`playground/standalone/vacuum_gun.inl:1`),
не трогает струю, пересекающую сопло (`playground/standalone/vacuum_gun.inl:11`), и будит воду вокруг себя так,
чтобы «всасывание» выглядело как движение, а не как исчезновение.

### 14.1 Тела и бюджеты боя: `combat_physics.inl`

Двести четырнадцать строк, подключённых внутрь `Physics` (`playground/standalone/playground.cpp:268`), и первая же
строка файла задаёт правило всего модуля: каждый метод работает **между** завершёнными шагами SDK на потоке
владельца симуляции, а рендер потребляет только скопированные позы и эффекты
(`playground/standalone/combat_physics.inl:1-2`).

| Механизм | Значение | Якорь |
| --- | --- | --- |
| `transientLimit` | 6000 при уровне 3, 900 при уровне 2, иначе 1800 переходящих тел | `playground/standalone/combat_physics.inl:3` |
| `transientCount` | подсчёт по `count_if` среди боксов | `playground/standalone/combat_physics.inl:4` |
| `makeTransientRoom` | освобождает место под новый тип тела; держимые предметы и активные запасы гранат не вытесняются, сначала самый старый мусор, затем старый шар | `playground/standalone/combat_physics.inl:5-8` |
| `spawnBody`, `buildArena`, `removeBody` | создание, арена и удаление вместе с mesh и льдом | `playground/standalone/combat_physics.inl:15-28` |
| `debris` | осколки разлетаются конусом от нормали поверхности, а не во все стороны | `playground/standalone/combat_physics.inl:29-30` |
| `field`, `explosion` | силовое поле внутрь или наружу, взрыв с направлением и радиусом по умолчанию 3.8 | `playground/standalone/combat_physics.inl:41-62` |
| `trace`, `surfaceNormal` | трассировка до индекса тела; нормаль берётся по граням бокса, а меши и реквизит проверяются по габаритам | `playground/standalone/combat_physics.inl:69-84` |
| `vacuumCoreCap` | 2200 «сердечников» при уровне 3, 1500 при уровне 2, **ноль** при уровне 1 и 0 | `playground/standalone/combat_physics.inl:92` |

Два места здесь прямо связаны с тем, почему режимы несопоставимы напрямую. Первое — комментарий про ядро 2010 года:
оно способно удержать входные данные обновления до `fetchResults`, поэтому батчи держатся живыми и ограниченными, а
внутрь SDK не передаются указатели на стеке и временный буфер (`playground/standalone/combat_physics.inl:50-51`).
Второе — про вакуум в режимах Plus и Max: плотные локальные группы заменяются одной настоящей частицей SDK и семью
видимыми спутниками, причём PhysX 2.8 не умеет дать представителю ни дополнительную массу, ни радиус, и автор прямо
называет это визуальным приближением, а не взвешенной SPH-частицей
(`playground/standalone/combat_physics.inl:89-91`). Для замеров этапа D это значит, что «одинаковое число частиц» в
двух режимах — не одинаковая физика, и сравнивать надо хеш состояния, а не счётчик.

## 15. Рендер воды, оверлей и взгляд

`water_renderer.h` — пятьсот шестьдесят восемь строк, и почти всё это — встроенные GLSL и обход возможностей
драйвера. Структура: `struct API` с прокладками функций GL, `Quality`, `Target`, `Renderer`.

```mermaid
classDiagram
  class API {
    +прокладка GenFramebuffers
    +прямые вызовы glGenTextures
    +загрузка расширений
  }
  class Quality {
    +int surface
    +bool foam
    +bool bloom
    +key() int
  }
  class Target {
    +unsigned fbo
    +unsigned tex
    +int w
    +int h
  }
  class Renderer {
    +initialize(api)
    +program(stage)
    +resize(w,h)
    +blur(pass)
    +beginTimer()
    +gpuMS() double
    +visuals
    +validate()
    +destroy()
  }
  Renderer --> API
  Renderer o-- Target
  Renderer --> Quality
```

Три факта, важные для этапа D и для стенда с гибридной графикой:

- Все шейдеры встроены в заголовок (`playground/standalone/water_renderer.h:89`), то есть стенд без ассетов
  рендерит воду; fallback на базовый рендер и на сферы вместо мешей проверяется в `--graphics-test`.
- `gpuMS` измеряется GL-таймерами (`playground/standalone/water_renderer.h:330`), поэтому в профиле кадровой
  статистики время GPU живёт отдельной строкой и его можно сопоставить с Intel-versus-NVIDIA путём выдачи.
- `Quality::key()` сводит набор настроек в одно число, а пресетов качества шесть
  (`playground/standalone/playground.cpp:541`).

Оверлей в мини-игре — не D3D-инъекция, а портативный код: `overlay_ui.c` включает `loader/par_overlay.c` и
подставляет другие формулировки (`playground/standalone/overlay_ui.c:5`), в том числе `OVL_LEVEL0_LINE` про одну
нить и `OVL_EXACT_DETAIL` про совпадение результатов. Презентация карточек на OpenGL своя
(`playground/standalone/integrated_overlay.inl:11`), но числа берутся те же: средняя длительность шага за
последние 64 шага (`playground/standalone/integrated_overlay.inl:20`).

Отсечение невидимого (`view_culling.h`) построено из GL-матриц: шесть плосостей объёма видимости, проверки сферы,
бокса и «есть ли вода в кадре» с запасом два метра (`playground/standalone/view_culling.h:12`), и комментарий прямо
говорит, что в симуляцию это не вмешивается — то есть отсечение не меняет хеш.

### 15.1 Оружие: геометрия, часы, готовые позы

`weapon_mesh.h` строит низкополигональный брандспойт и держащую его руку **в пространстве камеры**, соплом в
отрицательную `Z` (`playground/standalone/weapon_mesh.h:1-2`). Всю лепку делают семь примитивов: `triangle`, `quad`,
`ring`, `bridge`, `cap`, `loft`, `shell` и ещё `limb`, `barrel`, `finger`
(`playground/standalone/weapon_mesh.h:10-48`), а сечение восьмиугольное — намеренно «гранёная игрушка»
(`playground/standalone/weapon_mesh.h:5-6`). Секция задаётся шестью числами `z, x, y, hx, hy, bevel`
(`playground/standalone/weapon_mesh.h:26-27`), то есть форма оружия — это таблица, а не модельный файл.

`weapon_animation.h` — часы анимации на стороне рендера, и первая строка файла гарантирует: на тайминг физики и на
бенчмарк они не влияют (`playground/standalone/weapon_animation.h:3`). Структура хранит `clock`, момент последнего
выстрела, времена осмотра и отдачи, величину отдачи и степень «непрерывного режима»
(`playground/standalone/weapon_animation.h:4-17`); `continuous` отличает воду и лёд от разовых выстрелов
(`playground/standalone/weapon_animation.h:18`), `fireVacuum` игнорирует повторный выстрел, если с начала отдачи не
прошло `0.14` секунды (`playground/standalone/weapon_animation.h:25`).

`animated_weapon.h` добавляет запечённые позы: `Part` несёт имя, вершины, базовую матрицу и два списка отображения,
`Clip` — число кадров и вектор поз (`playground/standalone/animated_weapon.h:7-8`), а комментарии объясняют зачем —
готовые матрицы сохраняют привязку костей из Blender, не связывая частоту рисования с частотой симуляции
(`playground/standalone/animated_weapon.h:3-4`). Выборка позы идёт через `sample` и `weighted`, осмотр и альтернативный
хват — через `inspectPose`, `motionPose`, `beginAlternate`, `endAlternate`, `beginInspect`, `cancelInspect`
(`playground/standalone/animated_weapon.h:31-70`); точка выхода струи и её направление — `muzzle` и
`muzzleDirection` (`playground/standalone/animated_weapon.h:80-81`). `compile` создаёт по одному списку отображения на
часть и на каждый из двух режимов сглаживания (`playground/standalone/animated_weapon.h:82`), откуда рисуют `draw` и
`drawVacuum` (`playground/standalone/animated_weapon.h:88-90`).

### 15.2 Ассеты: кролик из PLY и текстуры через системный декодер

`rabbit_mesh.h` читает **пользовательский** ASCII PLY и прямо говорит, что это рантайм-данные, а не исходники репозитория,
причём рендер и cooking PhysX потребляют одни и те же масштабированные треугольники
(`playground/standalone/rabbit_mesh.h:1-2`). Отсутствие файла даёт внятный отказ с подсказкой про `-BunnyMesh`
(`playground/standalone/rabbit_mesh.h:8`), центр и масштаб считаются по нижней и верхней границам так, что нижняя
плоскость становится нулевой (`playground/standalone/rabbit_mesh.h:22-30`), а каждая грань проверяется на выход
индекса за число вершин (`playground/standalone/rabbit_mesh.h:34`).

`legacy_textures.inl` использует декодер изображений Windows, чтобы сохранить оригинальные упакованные PNG и JPEG без
Blender и без зависимостей от Python (`playground/standalone/legacy_textures.inl:1-2`). Файл, который не использует ни
один материал (в оригинальной сцене лежала ненужная карта норм), ни поставляется, ни грузится
(`playground/standalone/legacy_textures.inl:10`), строки пикселей читаются `CopyPixels` с шагом `w*4`
(`playground/standalone/legacy_textures.inl:18`), затем картинка переворачивается, потому что WIC идёт сверху вниз, а
UV у Blender — снизу вверх (`playground/standalone/legacy_textures.inl:19-20`). Небо с пламенем дополнительно
подготавливается: подпись гасится, правый край растворяется в левом, чтобы картина замыкалась без шва
(`playground/standalone/legacy_textures.inl:22-26`).

### 15.3 Визуальные частицы: GPU-реконструкция без возврата в решатель

`visual_particles.h` подключается внутри рендера воды (`playground/standalone/water_renderer.h:85`) и начинается с
границы ответственности: пространственный хеш на GPU даёт локальные средние и эллипсоиды ковариации, ни позиции, ни оси
обратно в решатель CPU PhysX не попадают, и реализация не зависит от кода SDK FleX
(`playground/standalone/visual_particles.h:1-3`).

| Слой | Что объявлено | Якорь |
| --- | --- | --- |
| Формат | `InputParticle` из трёх `vec4` и `VisualParticle` из шести — центр и три оси, `info`, `motion` | `playground/standalone/visual_particles.h:6-7` |
| Ячейка и бакет | `cellFor` делит координату на размер ячейки, `bucket` смешивает оси множителями 73856093, 19349663, 83492791 и маску 65535 | `playground/standalone/visual_particles.h:14-15` |
| Compute | обнуление 65536 заголовков, заполнение цепочек, сведение по соседним ячейкам | `playground/standalone/visual_particles.h:18-25` |
| Форма | быстрая вода растягивается вдоль движения, слои струи перекрываются вместо дисков; растяжение меняет ширину на длину, объём сохраняется | `playground/standalone/visual_particles.h:41-60` |
| Хост | `VisualParticles` с `Input`, `Record`, `compile`, `initialize`, шаблонные `prepare` и `validate`, `draw` | `playground/standalone/visual_particles.h:123-169` |

`prepare` принимает 64-битный ключ и потому переиспользует буфер только при совпадении поколения частиц
(`playground/standalone/visual_particles.h:150`), а `validate` шаблоном проверяет входной массив в тех же границах, что
и загрузка (`playground/standalone/visual_particles.h:169`). Для самопрогона это означает простое, но важное: картинка
воды может меняться, а хеш симуляции — нет.

## 16. Тактование и адаптивная частота шага

```mermaid
stateDiagram-v2
  [*] --> T120
  T120 --> T60: шаг дольше 7.5 мс или три поздних старта подряд
  T60 --> T30: шаг дольше 15 мс или три поздних старта подряд
  T30 --> T60: 60 спокойных шагов где максимум шага и кадра меньше 6.7 мс
  T60 --> T120: 120 спокойных шагов где максимум меньше 3.3 мс
```

Пороги вычисляются от частоты, а не заданы в мс (`playground/standalone/step_rate.h:8`): понижение — при
`stepMS > 900/hertz` или трёх подряд задержках старта больше `500/hertz`; повышение — после `hertz` спокойных
шагов с `max(step, frame) < 400/hertz`. Гистерезис по времени, а не по числу кадров, и отсутствие скачков вверх
после одного лёгкого кадра.

Само тактование кадра — ждущий таймер с высоким разрешением плюс `MsgWaitForMultipleObjectsEx` по дедлайну кадра
или по событию завершения шага (`playground/standalone/playground.cpp:632`), то есть окно не крутится в пустую,
когда физика работает в фоне.

## 17. Сопоставимость режимов: hash, Benchmark, ABBA

Хеш состояния — основа всех утверждений о точности. Он считается по FNV-1a над списком величин, зафиксированных
в `playground/standalone/playground.cpp:347`: счётчик частиц, последовательность воды, сид, число уволенных капель,
спящая вода, id/позиция/скорость каждой частицы, позы и скорости движущихся тел, занавески, стекло и станции,
камни, эффекты.

```mermaid
flowchart LR
  OFF[режим одна нить] --> H1[hash состояния]
  EX[режим все нити] --> H2[hash состояния]
  H1 --> CMP{равны}
  H2 --> CMP
  CMP -->|да| OK[ускорение засчитано]
  CMP -->|нет| BAD[запись расхождения]
```

`Benchmark` чередует режимы по схеме ABBA: четыре прохода, где «точный» режим стоит на проходах с индексами 1 и 2
(`playground/standalone/playground.cpp:465`), каждый шаг пишет строку в `results\steps.csv` с заголовком
`pass,mode,threads,step,particles,physics_ms,parallel_collision_calls,helpers_last_collision,tasks_last_collision,state_hash`,
а `summary.json` содержит среднее и медиану по обоим режимам, ускорение, флаг повторной воспроизводимости и флаг
совпадения Off-versus-Exact (`playground/standalone/playground.cpp:520`).

Пуск симуляции зависит от режима: в точном — отдельный `SimulationWorker` с mutex, condition variable, явным
«не более одного шага в работе» и восстановлением FPU-контекста `_mm_setcsr` (`playground/standalone/playground.cpp:379`);
в приближённом — синхронно в текущем потоке с проверкой, что счётчик потоков контроллера равен единице
(`playground/standalone/playground.cpp:419`). Кадровый цикл умеет ждать завершения фонового шага через событие
`ready`, а не опросом.

## 18. Карта self-test и что покрывает каждый тест

Тесты живут в трёх местах: ctest-цели (`fluid_test.cpp`, `world_test.cpp`, `phys_test.cpp`, `cloth_test.cpp`) и
два внутриигровых набора — `selfTest()` и большие `gunTest`/`combatTest`.

```mermaid
flowchart TD
  ARGS[WinMain с флагом self-test] --> ORDER[selfTest по порядку]
  ORDER --> T1[weaponAnimationTest]
  T1 --> T2[vacuumGunTest и hurricaneFloorTest]
  T2 --> T3[deepFloorTest playerWaterTest]
  T3 --> T4[iceConnectivity iceScale iceGun]
  T4 --> T5[explosiveBudgetTest]
  T5 --> T6[navigationTest houseTest revisionTest featureTest]
  T6 --> LOOP{сцена Tank и Rabbit}
  LOOP --> PAR[90 шагов одна нить как эталон]
  PAR --> SAME[Exact даёт те же хеши и одна нить Exact тоже]
  SAME --> BG[фоновый режим Off и Exact]
  BG --> SWITCH[90 живых переключений нитей]
  SWITCH --> CTRL[пауза single-step emitter drop capacity]
  CTRL --> GUARD[смена сцены во время бенча отклонена]
  GUARD --> OPEN[открытый пол: probe уходит за границы]
  OPEN --> BIG[gunTest combatTest legacyTest]
  BIG --> REST[demo stations glass zerog openfloor workshop waterfall debris vacuum]
```

Порядок и покрытие (`playground/standalone/playground.cpp:1696`):

| Тест | Якорь | Покрываемое |
| --- | --- | --- |
| `weaponAnimationTest` | `playground/standalone/weapon_animation_test.inl:1` | 32 части пружинной анимации, 5 клипов по 29-399 кадров, часы рендера не влияют на тайминг физики |
| `navigationTest` | `playground/standalone/playground.cpp:1115` | орбита, панорама, зум, пределы дистанции 0.25-120, ортоскопические виды по осям, hit-тест вьюпорта |
| `vacuumGunTest` | `playground/standalone/vacuum_gun_test.inl:1` | конусное поле, инвентарь капель, эквивалентность диагонального движения |
| `hurricaneFloorTest` | `playground/standalone/hurricane_floor_test.inl:1` | поверхности шторма годны как пол |
| `deepFloorTest` | `playground/standalone/deep_floor_test.inl:1` | авторский ловчий пол `Cube.029` найден и работает |
| `playerWaterTest` | `playground/standalone/player_water_test.inl:1` | капсула игрока не тонет и будит воду под собой |
| `iceConnectivityTest` | `playground/standalone/ice_connectivity_test.inl:1` | замёрзшая поверхность замкнута |
| `iceScaleTest` | `playground/standalone/ice_scale_test.inl:1` | масштаб ледяной оболочки адекватен объёму воды |
| `iceGunTest` | `playground/standalone/ice_test.inl:1` | выстрел заморозки даёт тело и не теряет массу |
| `explosiveBudgetTest` | `playground/standalone/explosive_budget_test.inl:1` | обход уровней 0-3, лимиты transient-тел держатся |
| `houseTest` | `playground/standalone/house_test.inl:1` | 22 панели дома, пустой бак при старте |
| `revisionTest` | `playground/standalone/revision_test.inl:1` | ревизия = генерация сцены и номер шага, кадр не берёт устаревшие данные |
| `featureTest` | `playground/standalone/features_test.inl:26` | часы шага и `stepRate` |
| `gunTest` | `playground/standalone/playground.cpp:1553` | прицел и луч по кролику, ровно 9 частиц из сопла, триггер, прыжок, 150 шагов Exact против Off, single-step на паузе, смена сцены |
| `combatTest` | `playground/standalone/playground.cpp:1593` | геометрия пистолета, 6 мишеней, взрывной снаряд и камни и респаун, Implosion, движение SPH-частиц и тел, пять гравитационных бомб против свободного падения, 380 шагов Off-versus-Exact, клавиши боеприпасов, G-граната, пауза и рестарт |
| `legacyTest` | `playground/standalone/legacy_test.inl:1` | группы объектов арены 2014 |
| `demoStationTest` | `playground/standalone/demo_test.inl:5` | станции и переключение с выстрелом |
| `glassTest` / `glassRabbitTest` | `playground/standalone/glass_test.inl:5` | разрушение панелей, осколки в кроличьей сцене |
| `glassSettleTest` | `playground/standalone/glass_test.inl:85` | усадка бюджета осколков |
| `zeroGravityTest` | `playground/standalone/zerog_test.inl:1` | невесомость, вода и тела в оболочке |
| `openFloorTest` | `playground/standalone/openfloor_test.inl:1` | мосты, перила, отсутствие невидимого пола в разрыве |
| `workshopTest` | `playground/standalone/workshop_test.inl:14` | генератор с фиксированным seed, лимиты puff и chunk |
| `waterfallTest` | `playground/standalone/waterfall_test.inl:1` | бесконечный поток в бюджете |
| `debrisRockTest` | `playground/standalone/debris_test.inl:1` | кольцо камней, отскоки и покой |
| `vacuumThinningTest` | `playground/standalone/zerog_test.inl:39` | разрежение воды вакуумом |
| `projectShortcutTest` | `playground/standalone/glass_test.inl:76` | биндинги панели читаются из своего окна |
| `graphics-test` программа | `playground/standalone/playground.cpp:1842` | `glGetError` после каждого шага, хеш до и после рендера, BMP-снимки, ортовиды, fallback сфер, FPS-графика, меню, фуллскрин, оверлей |

Четыре ctest-цели (`playground/independent/CMakeLists.txt:61-65`) закрывают то, что не требует окна: `independent_fluid`
побитовое равенство при потоках 1, 2, 4, 12 (`playground/independent/fluid_test.cpp:36`), потолок импульса на тело,
двусторонняя струя; `independent_world` — авторские позы props и наличие полов; `standalone_phys` — математика
`PhVec3` и `PhMat34`; `standalone_cloth` — семь механических свойств ткани и стоимость наблюдения за тремя
занавесками по 529 узлов.

### 18.1 Графический самопрогон: `legacy_graphics_test.inl`

Сто девяносто три строки, подключённые рядом с точкой входа `WinMain` (`playground/standalone/playground.cpp:1765`), и
пять проверок, из которых состоит флаг `--graphics-test`.

| Проверка | Якорь | Что сравнивается |
| --- | --- | --- |
| `skyGraphicsTest` | `playground/standalone/legacy_graphics_test.inl:1` | небо рисуется и различается между пресетами |
| `iceGraphicsTest` | `playground/standalone/legacy_graphics_test.inl:15` | лёд: прозрачность и грани |
| `extensionGroundGraphicsTest` | `playground/standalone/legacy_graphics_test.inl:39` | расширенные полы, в том числе страховочный глубокий |
| `viewCullingGraphicsTest` | `playground/standalone/legacy_graphics_test.inl:57-58` | кадры с отсечением и без него **обязаны совпадать**; строки под оверлеем пропускаются, потому что живые числа меняются между кадрами |
| `legacyGraphicsTest` | `playground/standalone/legacy_graphics_test.inl:70` | основной прогон сцены |

Технически прогон интересен двумя приёмами. Быстрый замах стволом и кадры **между** шагами физики, при которых дульная
точка ушла дальше, проверяются отдельно (`playground/standalone/legacy_graphics_test.inl:111`) — это единственный
способ поймать рассинхрон рендера и симуляции. Дальше идут открытая площадка: мост от острова «ураган», затем
кроличий тир (`playground/standalone/legacy_graphics_test.inl:170`), затем пресеты графики, где каждый уровень обязан
рисоваться чисто, а лёгкие — стоить видеокарте меньше
(`playground/standalone/legacy_graphics_test.inl:176`), и наконец каждый шаг карты теней вместе с минимальным
разрешением: кадры чистые и отличаются друг от друга (`playground/standalone/legacy_graphics_test.inl:184`).

Вывод для этапа D: отсечение здесь **только** про рисование, поэтому включение и выключение отсечения на 3060 Ti
меняет нагрузку GPU, но не меняет хеш симуляции — то есть замеры «fps с отсечением» и «мс физики» несмешиваемы и
заносятся в разные колонки журнала.

## 19. Сборка, ctest, аргументы запуска

```mermaid
flowchart LR
  BAT["build.bat ищет VS через vswhere"] --> VC["vcvars64.bat"]
  VC --> CM["cmake -G Ninja -B build/independent-ninja Release"]
  CM --> FC["FetchContent Jolt на pinned commit"]
  FC --> T1["IndependentFluidTest"]
  FC --> T2["IndependentWorldTest"]
  FC --> T3["IndependentFluidBench"]
  FC --> T4["StandalonePlayground"]
  FC --> T5["StandalonePhysTest"]
  FC --> T6["StandaloneClothTest"]
  T4 --> CP["POST_BUILD копирует rabbit.ply и watergun_rig.uxw"]
```

Факты сборки, подтверждённые чтением `playground/independent/CMakeLists.txt`:

- `INTERPROCEDURAL_OPTIMIZATION ON` для целей, статический CRT MSVC (`/MT`), то есть exe самодостателен.
- Jolt подключается через `FetchContent` с pin `0373ec0dd762e4bc2f6acdb08371ee84fa23c6db` и `SOURCE_SUBDIR Build`
  (`playground/independent/CMakeLists.txt:32-36`). На стенде сеть есть и конфигурация проходит: исходники
  легли ровно на pinned-коммит (`docs/ru/13-measurements.md:102`), а падение пришло позже — на компиляции
  целей Jolt, в следующем буллете.
- Флаги AVX, AVX2, F16C, FMADD выключены в ветке по умолчанию (`playground/independent/CMakeLists.txt:27-30`);
  с 2026-12-21 они включаются опцией `-DUX_NATIVE=ON` (`:20-25`). Замер показал, что при генераторе Ninja опция
  меняет только кэш: в `build.ninja` сборки с `USE_AVX2:BOOL=ON` нет ни `/arch:AVX2`, ни определений `JPH_USE_*`,
  потому что ветка MSVC в `Jolt/Jolt.cmake:621-630` защищена `CMAKE_VS_PLATFORM_NAME`, а при Ninja он пуст
  (находка W10-22).
- `/Wall /WX` в этом файле не задан: строгость приходит из fetched-цели Jolt, и именно из-за неё сборка на стенде
  упала; снята она опцией `ENABLE_ALL_WARNINGS OFF` (`playground/independent/CMakeLists.txt:18`).
- Исполняемые файлы складываются в `../build`, оттуда же их ищет панель (`tools/UnhobbleX/MiniGame.cs:115`).
- После сборки копируются два ассета: `assets/3d/rabbit.ply` и `assets/3d/watergun_rig.uxw`
  (`playground/independent/CMakeLists.txt:55`).

Панель передаёт игре жёстко заданную строку аргументов: `--particles 12000 --threads N --steps 240 --warmup 120
--scene legacy --render flex --lighting studio --shooter --ammo balls` (`tools/UnhobbleX/MiniGame.cs:25`), а счётчик
потоков в UI ограничен диапазоном 1-32 со значением по умолчанию `min(12, ProcessorCount)`
(`tools/UnhobbleX/MiniGame.cs:83`). Это ещё одна независимая точка эвристики — раздел 22.

`WinMain` разбирает девятнадцать флагов и четырнадцать параметров со значениями
(`playground/standalone/playground.cpp:1768`); лимит потоков берётся из `dwNumberOfProcessors` и ограничен
тридцатью двумя (`playground/standalone/playground.cpp:1772`). Headless-прогоны пишут лог в
`results\diagnostic-*.log` и снижают приоритет процесса до `BELOW_NORMAL_PRIORITY_CLASS`
(`playground/standalone/playground.cpp:1780`), живой цикл — в `playground.log`, который панель показывает хвостом
при пустом выводе.

## 20. Таблица интерфейсов волны

| Интерфейс | Файл | Кто потребитель | Что гарантирует |
| --- | --- | --- | --- |
| `Ph*` классы | `playground/standalone/phys.h` | `playground.cpp` и все сценарные `.inl` | независимость игры от имени библиотеки-бэкенда |
| `PhScene::stepTimings` | `playground/standalone/phys.h:153` | `FrameProfile`, оверлей | восемь стадий шага в фиксированном порядке |
| `ip::Fluid::step` | `playground/independent/fluid_solver.h:82` | `PhFluid::Impl` | пять стадий и их мс в `stageMS` |
| `ip::Fluid::emit` | `playground/independent/fluid_solver.h:75` | `PhFluid::addParticles` | приоритет свежих капель при переполнении |
| `WorkerPool::run` | `playground/independent/parallel.h:32` | решатели | распределение по индексам, результат не зависит от числа нитей |
| `ClothSolver::solve` | `playground/standalone/cloth_solver.h:29` | `PhCloth::Impl` | жёсткость, выражаемая через итерации |
| `layout::World::loadArena` | `playground/independent/world.h:61` | `IndependentWorldTest`, игра | один источник геометрии для столкновений, ходьбы, лучей и рендера |
| `ParCtl` общий блок | `playground/standalone/playground.cpp:168` | панель `UnhobbleX.exe` | те же уровни исполнения, что у патченных игр |
| `pg_overlay_step_ms`, `pg_overlay_glyph` | `playground/standalone/overlay_ui.h:5` | `loader/par_overlay.c` | переиспользование портативного оверлея без D3D |
| `Physics::hash` | `playground/standalone/playground.cpp:347` | `Benchmark`, self-test | единая мера эквивалентности режимов |
| `results\steps.csv`, `summary.json` | `playground/standalone/playground.cpp:465` | этап B и D, отчёты | машиночитаемый журнал ABBA |
| аргументы `WinMain` | `playground/standalone/playground.cpp:1768` | панель, CI, ручные прогоны | headless-режимы для всех сцен |

### 20.1 Горячие клавиши: `project_shortcuts.h`

Тринадцать строк, которые делают мини-игру частью экосистемы панели: файл использует сохранённые панелью привязки, но
обрабатывает сообщения **своего** окна, поэтому ни глобального опроса клавиатуры, ни ввода с рабочего стола нативной
мини-игре не нужно (`playground/standalone/project_shortcuts.h:1-2`), а подключён он самым первым —
`playground/standalone/playground.cpp:41`.

| Функция | Якорь | Логика |
| --- | --- | --- |
| `matches` | `playground/standalone/project_shortcuts.h:4` | слот активен по флагу `PK_ENABLED` и совпадают клавиша с модификаторами |
| `actionFor` | `playground/standalone/project_shortcuts.h:5` | перебор четырёх слотов, вернуть действие |
| `action` | `playground/standalone/project_shortcuts.h:6` | читает четыре привязки через `par_shortcut` — то есть через тот же экспорт loader'а, что и оверлей |
| `flightMatches` | `playground/standalone/project_shortcuts.h:7` | для полётного режима сравнивается только клавиша, без модификаторов |
| `name` | `playground/standalone/project_shortcuts.h:8` | человекочитаемое имя действия, если слот включён |

Здесь важны две границы. Мини-игра **не** хранит свои настройки клавиш: она читает общий блок, и это значит, что
правка привязки в панели сразу видна в игре, а поведение `flightMatches` без модификаторов — осознанный компромисс для
режима полёта. И то, что игра обращается к `par_shortcut`, подтверждает связь слоёв: стендовый тест оверлея и клавиш
возможен без запущенной игры, на одной мини-игре (пункт D4).

## 21. Риски и находки

| № | Находка | Якорь | Серьёзность |
| --- | --- | --- | --- |
| W10-01 | Восемь независимых дефолтов потоков в игре: `Settings.threads = 8`, `limit` из `dwNumberOfProcessors`, `min(limit, 16 == n ? 12 : 8)` и отдельный счётчик панели | `playground/standalone/playground.cpp:1775` | высокая: на 4 ядрах 8 потоков даёт перенаселение при узком месте в памяти |
| W10-02 | Флаги SIMD выключены в проекте, а не в коде решателя, поэтому «переносимость» оплачивается каждый прогон; выключение теперь живёт в ветке по умолчанию, а включение — в опции проекта | `playground/independent/CMakeLists.txt:27-30` | высокая: прямая точка D3 |
| W10-03 | Строгость `/Wall /WX` приходит из fetched-цели Jolt: собственный код проекта собран без неё, и падение B3 — дефект переносимости чужой цели; снята опцией проекта | `playground/independent/CMakeLists.txt:18` | высокая: точка D6 |
| W10-04 | Плоскость мира — бокс 4000×1×4000 со смещением; луч «в пол» конечен, а `y < -` глубокого пола ловится отдельным полом из ассета | `playground/standalone/phys_jolt.cpp:189` | средняя: сравнение с PhysX по «проваливанию» требует знать об этом |
| W10-05 | `mInertiaMultiplier = 6.f` для тонких форм подстраивает зрелищность осколков, а не физику | `playground/standalone/phys_jolt.cpp:218` | средняя: при сверке поведения стекла с реальным PhysX даёт расхождение |
| W10-06 | Порог сна ткани и порог спокойствия воды заданы в «шагах», а не в секундах, поэтому при адаптивной частоте шага реальное время засыпания меняется | `playground/standalone/phys_jolt.cpp:144` | средняя: влияет на воспроизводимость между 30, 60 и 120 Гц |
| W10-07 | Уровень 2 уменьшает эмиссию капель при шаге дольше 12 мс: качество симуляции становится функцией времени шага | `playground/standalone/water_lifecycle.inl:55` | средняя: замеры «до/после» на разном железе несопоставимы без фиксации режима |
| W10-08 | Бюджет воды растёт в шесть раз на третьем уровне исполнения | `playground/standalone/water_lifecycle.inl:4` | средняя: «быстрее» частично за счёт большего числа частиц |
| W10-09 | `maxBodyImpulsePerSecond` ограничивает воздействие воды на тела, поэтому «волна толкает ящик» имеет потолок, неочевидный из описания решателя | `playground/independent/fluid_solver.h:139` | низкая |
| W10-10 | `contactSkin = 0.015` и луч, достигающий на кожицу дальше, — источник систематического зазора между каплей и поверхностью | `playground/independent/fluid_solver.h:120` | низкая |
| W10-11 | Три итерации Якоби с коротким выходом и «потолком смещения» дают мягкую несжимаемость: плотность в покое заметно меньше `restDensity` | `playground/independent/fluid_solver.h:96` | средняя: число в `meanDensity` нельзя читать как «правда о воде» |
| W10-12 | `kernelRadius` меняется в зависимости от пути: в `independent` 0.48, в сцене игры ставится 0.28 | `playground/standalone/phys_jolt.cpp:231` | средняя: результаты двух половин волны не переносимы друг в друга |
| W10-13 | Флаги `PH_BF_KINEMATIC` уводят тело в отдельный слой, и кинематическое тело не получает импульсов от воды — тест это закрепил | `playground/standalone/phys_jolt.cpp:202` | низкая |
| W10-14 | Исключения C++ из оконной процедуры перехвачены целиком, поэтому сбой теста проявляется как «тихий» отказ с логом рядом с exe | `playground/standalone/playground.cpp:1418` | средняя: CI-диагностика требует чтения `playground.log` |
| W10-15 | `SimulationWorker` требует «нет шага в работе» и хранит `exception_ptr` до следующего `check` — ошибка шага всплывает в кадре позже, чем возникла | `playground/standalone/playground.cpp:379` | средняя |
| W10-16 | Отсечение видимости и рендер-копии воды сделаны так, что не влияют на хеш; при правке рендера это надо сохранить, иначе `--self-test` станет бессмысленным | `playground/standalone/view_culling.h:12` | средняя |
| W10-17 | В `hash` входят эффекты и «камни», но не позы спящих тел: две разные статические сцены с одинаковой живой водой дают тот же хеш | `playground/standalone/playground.cpp:347` | средняя: сопоставимость шире, чем кажется |
| W10-18 | Авторские расширения плана дублируются: `edited_layout.inl` генерируется скриптом, а `openfloor.h` правится руками, и константы разреза перила должны совпасть | `playground/independent/openfloor.h:12` | средняя: тихий источник рассинхрона геометрии |
| W10-19 | В `world_test.cpp` отсутствует проверка воды: мир и жидкость тестируются раздельно, стык покрыт только внутриигровым `standalone_phys` через обёртку | `playground/independent/world_test.cpp:31` | низкая |
| W10-20 | Оверлей переживает подстановку формулировок, но не переживает отсутствие глифов: портативный код подключается как C-шим с подавлением предупреждения о затенении переменной | `playground/standalone/overlay_ui.c:14` | низкая: связь с W7 |
| W10-21 | Базис потоков снимается бенчем, у которого пул мира зашит: `World world(12)` даёт Jolt-пул из одиннадцати работников, а аргумент командной строки масштабирует только пул решателя жидкости, поэтому замер «потоки 1…8» не масштабирует мир и на 4-ядерном 8-поточном стенде гонит его с трёхкратной переподпиской | `playground/independent/fluid_bench.cpp:15` | средняя |
| W10-22 | Пресет `UX_NATIVE` при генераторе Ninja не доходит до компилятора: Jolt выдаёт флаги набора инструкций только в ветке MSVC, защищённой `CMAKE_VS_PLATFORM_NAME` (`Jolt/Jolt.cmake:621-630`), а при Ninja эта переменная пуста, поэтому в `build.ninja` сборки с `USE_AVX2:BOOL=ON` в кэше нет ни `/arch:AVX2`, ни определений `JPH_USE_*` — замеры «до и после» сравнили бы одну и ту же генерацию кода | `playground/independent/CMakeLists.txt:21` | высокая |

## 22. Мост к этапу D

Волна добавляет в план четыре конкретные точки.

1. **D1 — эвристики потоков.** К восьми точкам панели и пяти точкам сценариев добавляется своя:
   `playground/standalone/playground.cpp:1775` выбирает `min(32, ProcessorCount == 16 ? 12 : 8)`, то есть на
   4-ядерном 8-поточном стенде игра стартует с восемью нитями, а `Settings.threads = 8` плюс отдельный счётчик
   панели (`tools/UnhobbleX/MiniGame.cs:83`) дают ещё два независимых значения. Правка обязана затронуть все три,
   иначе «поддержка ПК» будет видна в панели, но не в замерах мини-игры. Четвёртая
   точка — пул мира в самом бенче: `World world(12)` (`playground/independent/fluid_bench.cpp:15`) при
   `JobSystemThreadPool` из `n-1` работников (`playground/independent/world.h:46`), а `setThreads` меняет только
   пул решателя жидкости (`playground/independent/fluid_solver.h:70`). Базис «потоки 1…8» без правки бенча меряет
   решатель, а не мир (W10-21).
2. **D3 — AVX2/FMA на Haswell.** Точка правки — `playground/independent/CMakeLists.txt:27-30` (четыре `OFF` в ветке
   по умолчанию); опция `UX_NATIVE` (`:20-25`, коммит `341939d`) не меняет дефолты апстрима, но приоритет не
   закрывает: при генераторе Ninja она до компилятора не доходит (W10-22). Сборка с пресетом прошла те же 138 шагов
   с нулём предупреждений, а строка компиляции цели Jolt отличается от дефолтной только путями каталога сборки.
   Измеритель готов: `IndependentFluidBench <threads> <particles>...` печатает среднее, 95-й процент, худший
   шаг, долю бюджета 60 Гц, конечность, хеш состояния и разбивку по пяти стадиям
   (`playground/independent/fluid_bench.cpp:20`). Чтобы сравнение было сравнением, пресет надо доводить до
   компилятора: генерация `-A x64` либо явный `/arch:AVX2` в флагах цели.
3. **D6 — сборка на MSVC 14.51.** Причина падения B3 находится в fetched-цели, а не в коде проекта (W10-03), поэтому
   правка должна быть точечной: снять `/WX` для Jolt или подавить C4865, оставив строгость для собственных файлов.
   Сборка после правки проверена 2026-12-21: 138 из 138 шагов, ноль предупреждений, ноль ошибок и ноль C4865.
   Проверка «после» — `ctest` из четырёх целей (`playground/independent/CMakeLists.txt:62-65`) плюс `--self-test`,
   и она ещё не сделана: цель `StandalonePlayground` в каталог сборки из `G:/tmp/physx/` не входит, потому что
   `playground/independent/CMakeLists.txt:52` принудительно пишет её исполняемый файл в дерево репозитория.
4. **D4 — оверлей на гибридной выдаче.** В мини-игре путь деградации проверяем без инъекции: `overlay_ui.c` линкует
   настоящий портативный оверлей (`playground/standalone/overlay_ui.h:5`), а `--graphics-test` сверяет
   `glGetError` и снимки кадров, то есть на стенде с Intel-versus-NVIDIA можно отличить «нет DXGI» от «нет GL».

Замеры D не запускаются в этой волне: тяжёлые прогоны разрешены только после гейта простоя.

## 23. Что остаётся на W11

В сводный реестр от этой волны уходят: W10-01 как восьмая-десятая точка эвристики потоков, W10-03 и W10-02 как
подтверждение пунктов D6 и D3, W10-06/W10-07/W10-08 как ограничения сопоставимости замеров, W10-17 как предупреждение
о семантике хеша, W10-18 как риск рассинхрона планировки, а также расхождение README и кода: в апстриме мини-игра
описана как «No PhysX (Jolt)», но о двух слоях (`independent`-versus-`standalone`) и о том, что игра говорит с
панелью по `ParCtl`, документации нет.
