# GPT Pilot - Agent Pipelines Documentation

Этот документ описывает все возможные пайплайны работы агентов в приложении GPT Pilot, последовательность вызовов, используемые промпты и передаваемые данные.

---

## Обзор архитектуры

### Основные компоненты

```
┌─────────────────────────────────────────────────────────┐
│            ORCHESTRATOR (Главный цикл)                   │
│  - Создает агентов на основе состояния                  │
│  - Управляет State Manager                               │
│  - Обрабатывает ответы агентов                           │
│  - Коммитит изменения в БД                               │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│         STATE MANAGER (Управление состоянием)            │
│  - current_state: Неизменяемое, закоммиченное           │
│  - next_state: Рабочая копия для изменений              │
│  Содержит: Epics → Tasks → Steps → Iterations           │
└─────────────────────────────────────────────────────────┘
                        ↓
        ┌───────────────┴───────────────┐
        ↓                               ↓
┌──────────────────┐          ┌──────────────────┐
│  17 АГЕНТОВ      │          │  9 ТИПОВ ОТВЕТОВ │
│  Специализация   │    →     │  Маршрутизация   │
└──────────────────┘          └──────────────────┘
```

### Категории агентов

**1. Инициализация:** Wizard, SpecWriter, Architect
**2. Планирование:** TechLead
**3. Разработка:** Developer, CodeMonkey, Executor
**4. Тестирование и отладка:** Troubleshooter, BugHunter, ProblemSolver
**5. Специализированные:** HumanInput, ErrorHandler, TechnicalWriter, Importer, ExternalDocs, Frontend, TaskCompleter

### Типы ответов агентов

- `DONE` - Задача завершена, продолжить
- `ERROR` - Ошибка, вызвать ErrorHandler
- `INPUT_REQUIRED` - Требуется ввод пользователя
- `DESCRIBE_FILES` - Нужно описать/создать файлы
- `IMPORT_PROJECT` - Импорт существующего проекта
- `EXTERNAL_DOCS_REQUIRED` - Требуется внешняя документация
- `UPDATE_SPECIFICATION` - Обновить спецификацию
- `CREATE_SPECIFICATION` - Создать спецификацию
- `CANCEL` / `EXIT` - Отмена/выход

---

## Пайплайн 1: Инициализация нового проекта

Этот пайплайн выполняется при создании нового проекта с нуля.

### ASCII диаграмма

```
    Пользователь вводит идею
            ↓
    ┌───────────────┐
    │    Wizard     │  Настройка шаблона и фронтенда
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │  SpecWriter   │  Сбор требований
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │   Architect   │  Проектирование архитектуры
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │   TechLead    │  Планирование эпиков и задач
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │   Developer   │  Разбивка на шаги
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │  CodeMonkey   │  Написание кода (параллельно)
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │   Executor    │  Выполнение команд установки
    └───────┬───────┘
            ↓
    ┌───────────────┐
    │Troubleshooter │  Тестирование и верификация
    └───────┬───────┘
            ↓
    [LOOP: Следующая задача или итерация]
```

### Детальное описание этапов

#### 1.1. Wizard - Настройка проекта

**Назначение:** Первый агент, запускающийся при инициализации. Определяет базовые параметры проекта.

**Используемые промпты:**
- Нет специфических промптов (работает через UI)

**Входные данные:**
- Идея пользователя (текстовое описание)

**Выходные данные:**
- `state.branch.project.name` - название проекта
- `state.has_frontend()` - флаг наличия фронтенда
- Template configuration (если используется)

**Передача данных следующему агенту:**
```python
next_state = {
    "project": {
        "name": "example-app",
        "has_frontend": True
    }
}
→ SpecWriter
```

#### 1.2. SpecWriter - Сбор требований

**Назначение:** Собирает детальную спецификацию проекта через диалог с пользователем.

**Используемые промпты:**
- `spec-writer/system.prompt` - Определяет роль архитектора для MVP
- `spec-writer/ask_questions.prompt` - Руководство по сбору требований (задавать вопросы ПО ОДНОМУ)
- `spec-writer/build_full_specification.prompt` - Создание полной спецификации
- `spec-writer/prompt_complexity.prompt` - Оценка сложности (simple/moderate/hard)
- `spec-writer/project_name.prompt` - Генерация названия проекта
- `spec-writer/need_auth.prompt` - Определение необходимости аутентификации

**Входные данные:**
- `initial_prompt` - описание пользователя
- Ответы пользователя на вопросы

**Выходные данные:**
```python
state.specification = {
    "description": "Полное описание приложения...",
    "complexity": "moderate",
    "need_auth": True,
    "features": [...],
    "technical_details": {...}
}
```

**Передача данных следующему агенту:**
```python
next_state.specification.description → Architect
```

#### 1.3. Architect - Проектирование архитектуры

**Назначение:** Определяет технологический стек, системные зависимости и структуру проекта.

**Используемые промпты:**
- `architect/system.prompt` - Роль архитектора для MVP
- `architect/select_templates.prompt` - Выбор шаблона проекта (или null)
- `architect/configure_template.prompt` - Конфигурация выбранного шаблона (если есть)
- `architect/technologies.prompt` - Выбор технологий и зависимостей

**Входные данные:**
- `state.branch.project.name`
- `state.specification.description`
- `templates` - список доступных шаблонов
- `os` - операционная система

**Выходные данные:**
```python
next_state.architecture = {
    "description": "Node.js + Express + MongoDB backend...",
    "template": "express-mongo-template" или null
}

next_state.system_dependencies = [
    {"name": "Node.js", "test": "node --version", "required_locally": True},
    {"name": "MongoDB", "test": "mongosh --version", "required_locally": False}
]

next_state.package_dependencies = [
    {"name": "express", "description": "Web server"},
    {"name": "mongoose", "description": "MongoDB ORM"}
]
```

**Передача данных следующему агенту:**
```python
next_state.specification.description
+ next_state.architecture
+ next_state.dependencies
→ TechLead
```

#### 1.4. TechLead - Планирование задач

**Назначение:** Разбивает проект на эпики (features) и задачи (tasks).

**Используемые промпты:**
- `tech-lead/system.prompt` - Роль тех-лида и архитектора
- `tech-lead/epic_breakdown.prompt` - Разбивка на эпики
- `tech-lead/plan.prompt` - Планирование задач для эпика
- `tech-lead/filter_files.prompt` - Фильтрация релевантных файлов

**Входные данные:**
- `state.specification.description`
- `state.architecture`
- `state.epics` (если уже есть)

**Выходные данные:**
```python
next_state.epics = [
    {
        "id": 1,
        "name": "User Authentication",
        "description": "Login and registration functionality",
        "tasks": [
            {
                "id": 1,
                "description": "Create user model and database schema",
                "status": "todo"
            },
            {
                "id": 2,
                "description": "Implement registration endpoint",
                "status": "todo"
            }
        ]
    }
]

next_state.current_epic = epics[0]
next_state.current_task = epics[0].tasks[0]
```

**Передача данных следующему агенту:**
```python
next_state.current_task
+ next_state.specification
+ next_state.files (существующие файлы)
→ Developer
```

#### 1.5. Developer - Разбивка на шаги

**Назначение:** Разбивает задачу на конкретные шаги (команды, файлы, действия пользователя).

**Используемые промпты:**
- `developer/system.prompt` - Роль full-stack разработчика
- `developer/breakdown.prompt` - Детальная разбивка задачи с контекстом
- `developer/parse_task.prompt` - Парсинг в actionable steps
- `developer/filter_files.prompt` - Отбор релевантных файлов

**Входные данные:**
- `state.branch.project.name`
- `state.specification`
- `state.tasks` и `current_task`
- `state.files` - существующие файлы проекта
- `current_task_index`
- `related_api_endpoints` (если есть)

**Включаемые partials в breakdown.prompt:**
- `partials/project_details.prompt`
- `partials/features_list.prompt`
- `partials/files_list.prompt`
- `partials/doc_snippets.prompt`
- `partials/relative_paths.prompt`
- `partials/file_naming.prompt`
- `partials/execution_order.prompt`
- `partials/human_intervention_explanation.prompt`
- `partials/file_size_limit.prompt`
- `partials/breakdown_code_instructions.prompt`

**Выходные данные:**
```python
next_state.steps = [
    {
        "type": "save_file",
        "save_file": {"path": "server/models/User.js"}
    },
    {
        "type": "save_file",
        "save_file": {"path": "server/routes/auth.js"}
    },
    {
        "type": "command",
        "command": {
            "command": "cd server && npm install bcrypt",
            "timeout": 30,
            "command_id": "install_bcrypt"
        }
    },
    {
        "type": "human_intervention",
        "human_intervention_description": "Configure MongoDB connection string..."
    }
]

next_state.implementation_instructions = "Detailed code instructions..."
```

**Передача данных следующему агенту:**
```python
# Для каждого шага типа save_file:
step.save_file.path + implementation_instructions → CodeMonkey

# Для каждого шага типа command:
step.command → Executor

# Для каждого шага типа human_intervention:
step.human_intervention_description → HumanInput
```

---

