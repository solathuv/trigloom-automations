# Trigloom Automations

Визуальный автоматизатор задач: пользователь собирает сценарий из нод «триггер → условия → действия», а приложение выполняет его по расписанию или вручную.

Полное техническое задание: [docs/SPEC.md](docs/SPEC.md).

## Стек

- Оболочка: Photino
- Интерфейс: React + TypeScript, React Flow (`@xyflow/react`)
- Движок: C# / .NET
- База: SQLite
- Расписания: Cronos

## Статус

В решении восемь проектов-заготовок. Целевые зависимости, реестр нод и плагины на C# и Python описаны в [архитектуре](docs/ARCHITECTURE.md).

## Структура

```
Trigloom/
├── Trigloom.slnx            # Файл решения
├── Directory.Build.props    # Общие свойства сборки
├── docs/
│   └── SPEC.md              # Техническое задание
├── src/                     # Исходники приложения и движка
└── .github/workflows/ci.yml # CI-пайплайн
```

## Сборка

```bash
dotnet restore
dotnet build
dotnet test
```
