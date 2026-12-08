# Shadow Fight PSVita Edition — research

> **Обновление 26.11.2026:** подтверждён готовый сторонний [порт franciscoclou v1.0](https://github.com/franciscoclou/shadowfight2-vita/releases/tag/v1.0), опубликованный 01.11.2026. Он требует **обычную версию 1.9.38 (1000109, ARMv7) на Marmalade**. Наш APK Special Edition 1.0.12 на Unity для него не подходит. Практический приоритет — проверить и установить этот готовый порт с собственными игровыми файлами; наш загрузчик остаётся экспериментом. [Проверенные сведения и следующий этап](reports/existing-port-verification.json). Ни сторонний VPK, ни его подготовительный скрипт пока не запускались нами.


**Весь этот проект навайбкожен с помощью Codex (OpenAI).** Это экспериментальная работа человека и ИИ: счётчики тестов и наличие VPK не означают готовность игрового порта. По отчёту пользователя, перепакованная диагностика 0.6 запустилась на PS Vita и прошла стартовые probes, но собственный экран не появился. Журнал аппаратного теста 0.7-gfxtrace1 подтверждает отрисовку/смену буферов, события управления и выход по START после 239 кадров; [подробности и ограничения](reports/HARDWARE-0.7.md).

## Текущий результат

- **На Vita проверена диагностика 0.7-gfxtrace1; 0.7-objarrays2 также прошла стартовый тест объектных массивов на Vita.** Бинарный файл пока хранится локально и не опубликован; исходники сборки доступны в этом репозитории.
- Это проверка графики vitaGL, физических контролов, журнала ввода и небольших внутренних self-checks. **Shadow Fight / Unity не запускаются.**
- Цель исследования: Shadow Fight 2 Special Edition **1.0.12 / 30000019**, ARMv7, Unity 2020.3.48f1.
- Реализованы C-проверка ELF, PT_DYNAMIC parser, ARM REL relocation core, исполняемый mapper с VM backend для собственного тестового ELF и поиск экспортов. На Vita выполнен собственный ELF: float-вызовы вернули 11.75 и 7.50; [аппаратный отчёт](reports/HARDWARE-0.8.md).
- 245 Python/integration test и 11 CTest targets проходят локально. 333366 записей релокаций реального APK совпали с независимым анализом; арифметика 317859 RELATIVE записей проверена отдельно.
- JNI: добавлены объектные массивы с удержанием ссылок и проверкой типов; [границы реализации](docs/JNI-OBJECT-ARRAYS.md). Вложенные объектные массивы пока отклоняются. [Аппаратный тест 0.7-objarrays2](reports/HARDWARE-0.7-OBJECT-ARRAYS.md): OBJECT_ARRAY_PROBE PASS, ввод и графический цикл работают, START завершает диагностику.
- Старт `libmain.so`: подтверждена регистрация двух методов NativeLoader и порядок загрузки Unity/IL2CPP. Добавлены 12 ARM RTABI memory helpers; [статус запуска движка](docs/ENGINE-BOOTSTRAP.md). Текущая сборка исходников — `0.8-elfsmoke4`, прошла тест выполнения собственного ELF на Vita.
- 451 уникальный обязательный внешний импорт пока требует реализации/проверки. Android bionic/JNI adapters, Unity lifecycle и запуск игры ещё впереди.

APK, игровые .so, assets, DRM/лицензионные патчи и установленный SDK в этот репозиторий не входят. Имена импортов, манифест и технические отчёты получены статическим анализом предоставленных APK. Подпись/происхождение этих APK не сертифицированы.

## Проверка VPK на своей Vita

Нужна настроенная для homebrew Vita и `libshacccg.suprx`, необходимая vitaGL. После собственной сборки установить `build-vita/sf2-diagnostic.vpk` через обычный установщик VPK. Title ID: `SF2AUD001`. При старте также выполняется JNI/JavaVM/memory probe без игровых данных. Ожидаются надпись `UNITY NOT STARTED`, статус self-check, подсветка виртуальных touch-точек при движении левого стика/крестовины и нажатиях CROSS/SQUARE/TRIANGLE/CIRCLE. START завершает приложение.

Журнал: `ux0:data/sf2vita-input.log`; каждый запуск перезаписывает только этот диагностический журнал. Игровые данные не нужны. Эта инструкция описывает ожидаемое поведение собранного приложения; аппаратная проверка остаётся необходимой.

## Сборка и тесты на компьютере

```sh
cmake -S . -B build-host -DCMAKE_BUILD_TYPE=Debug
cmake --build build-host -j2
ctest --test-dir build-host --output-on-failure
python -m unittest discover -s tests -v
```

На Windows указать генератор `-G "MinGW Makefiles"` или Ninja. На Linux shared libraries имеют расширение .so. Тесты C-интеграции требуют предварительной host сборки; без неё будут явно skipped. GitHub Actions выполняет эти проверки без APK и без SDK.

## Сборка VPK

VitaSDK 2026.08, GCC/G++ 15.2.0, vitaGL, vitaShaRK, SceShaccCgExt, mathneon и taihen. C++ linker нужен для C++-частей vitaGL, хотя наш код написан на C.

```sh
vdpm install --noconfirm vitaGL vitaShaRK taihen
cmake -S vita -B build-vita -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-vita -j2
```

На Windows также можно: `./tools/build_vita.ps1 -SdkPath C:/path/to/vitasdk`. Результат: `build-vita/sf2-diagnostic.vpk`. Историческая сборка 0.2 и её SHA-256 — [отчёт сборки](reports/VITA-BUILD.md). Текущие исходники собирают диагностическую версию 0.8; бинарники пока остаются локальными. Текущий диагностический VPK собран в обычном SDK ABI; будущая интеграция Android softfp потребует согласованного toolchain/адаптеров. Диагностическую сборку нельзя считать подтверждением ABI игры.

## Анализ собственного APK

```sh
python tools/prepare_audit.py game.apk --out reports/my-audit
python tools/check_runtime_gate.py reports/my-audit/apk-report.json --out reports/my-audit/runtime-gate.json
python tools/plan_memory.py reports/my-audit/apk-report.json --budget-mib 64 --out reports/my-audit/memory-plan.json
```

Runtime gate сейчас возвращает код 1 намеренно: запуск не разрешён. Бюджет 64 MiB — условный параметр расчёта, не измерение памяти Vita. В GitHub-копии APK-отчёты публикуются как читаемые технические сводки по разрешённым полям. Произвольные ELF/DEX-строки, metadata/tokens, полный список exports и asset paths исключены. Полные отчёты остаются в локальном архиве и могут быть сформированы анализатором из собственного APK.

## Документы

- [Технический проект](docs/DESIGN.md)
- [Аудит Special Edition 1.0.12](docs/SPECIAL-1.0.12-NEXT.md)
- [Раскладка памяти](docs/MEMORY-PLAN.md)
- [Релокации](docs/ARM-RELOCATIONS.md)
- [C PT_DYNAMIC parser](docs/C-DYNAMIC-PARSER.md)
- [C link pipeline](docs/LINK-PIPELINE.md)
- [Порядок разрешения символов](docs/SYMBOL-SCOPE.md)
- [Первый Android logging backend](docs/ANDROID-LOGGING.md)
- [Чтение Android assets](docs/ANDROID-ASSETS.md)
- [JNI: аудит и подготовка регистрации](docs/JNI-SURFACE.md)
- [Модель Context и AssetManager](docs/JNI-OBJECTS.md)
- [Ограниченная таблица JNIEnv](docs/JNI-BRIDGE.md)
- [JavaVM и привязка потока](docs/JNI-VM.md)
- [Объекты ожидающих исключений](docs/JNI-EXCEPTIONS.md)
- [Реальные регистрации Unity](docs/UNITY-BOOTSTRAP.md)
- [Статус шести направлений интеграции](docs/INTEGRATION-STATUS.md)
- [Регистрация Unity, строки и reflection](docs/JNI-REGISTRATION-REFLECTION.md)
- [JNI-массивы и прямые ByteBuffer](docs/JNI-ARRAYS-BUFFERS.md)
- [Первый аппаратный отчёт и исправления 0.7](reports/HARDWARE-0.6.md)
- [Участники и роль ИИ](CONTRIBUTORS.md)
- [Исходники и лицензии зависимостей](THIRD_PARTY.md)

Код проекта предоставляется без гарантий; детали лицензий сторонних компонентов сохранены отдельно. Shadow Fight, NEKKI и Unity — собственность соответствующих правообладателей; проект не является их официальным продуктом.


Текущий локальный эксперимент — [JNI_OnLoad оригинального libmain](docs/LIBMAIN-ENTRY-PROBE.md), сборка 0.9-libmain1. Он не вызывает NativeLoader.load и не запускает Unity. Включение оригинальной библиотеки требует явного локального пути и проверки SHA; бинарник с ней не публикуется.


Hardware milestone: original libmain JNI_OnLoad passes on Vita in 0.9-libmain2; see [result and limits](reports/HARDWARE-0.9.md). Unity and gameplay have not started.


Current local diagnostic: [0.10-ctors1](docs/MODULE-LIFECYCLE-CONTROLLER.md), authored ARM constructor/destructor test, built and validated but awaiting device transfer/run. Unity/game remain unstarted.
