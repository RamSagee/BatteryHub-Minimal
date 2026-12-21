BatteryHub Minimal - исправленный workflow для облачной сборки

В репозитории должны лежать:
- BatteryHub-Minimal-CloudBuild.zip (исходный архив, который уже загружен)
- .github/workflows/build.yml (этот файл)

Замените содержимое существующего .github/workflows/build.yml содержимым файла из этого архива.
Затем откройте Actions и запустите workflow build.
Результат сборки появится в Artifacts под именем BatteryHub-Minimal-Portable.

Важно: это конфигурация сборки, не готовый EXE. Сборка должна успешно пройти в GitHub Actions.
