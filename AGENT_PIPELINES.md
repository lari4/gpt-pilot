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

#### 1.6. CodeMonkey - Написание кода

**Назначение:** Выполняет конкретные задачи по написанию кода для каждого файла. CodeMonkey получает инструкции от Developer и реализует изменения в файлах, следуя строгим правилам кодирования.

**Используемые промпты:**
- `code-monkey/system.prompt` - Роль full stack разработчика мирового класса
- `code-monkey/breakdown.prompt` - Наследуется от Developer (для разбивки, если нужно)
- `code-monkey/describe_file.prompt` - Анализ функциональности файла и его зависимостей
- `code-monkey/implement_changes.prompt` - Основной промпт для реализации изменений
- `code-monkey/review_changes.prompt` - Ревью изменений с использованием diff hunks
- `code-monkey/review_feedback.prompt` - Обработка feedback от ревьювера
- `code-monkey/iteration.prompt` - Наследуется от Troubleshooter для итераций

**Входные данные:**
- `file_name` - имя файла для изменения (из шага save_file)
- `file_content` - текущее содержимое файла (если файл существует)
- `instructions` - детальные инструкции по разработке от Developer
- `rework_feedback` - feedback от ревьювера для переработки (опционально)

**Выходные данные:**
```python
# Полное содержимое обновленного файла
updated_file_content = """
// Весь новый код файла
// CodeMonkey выводит ПОЛНОЕ содержимое, без сокращений
"""

# После ревью - diff hunks с действиями
review_results = {
    "hunks": [
        {"action": "Apply", "hunk": "..."},      # Принять изменение
        {"action": "Ignore", "hunk": "..."},     # Отклонить изменение
        {"action": "Rework", "hunk": "...", "feedback": "..."} # Переработать
    ]
}
```

**Передача данных:**
```python
# CodeMonkey обрабатывает файлы параллельно для каждого save_file шага
for step in steps:
    if step.type == "save_file":
        file_path = step.save_file.path
        updated_content → сохранить в файловую систему

# После всех файлов:
all_files_updated → Executor (для command шагов)
```

**Процесс работы:**
```
┌─────────────────────────────────────────┐
│  1. Implement Changes                    │
│     - Получить instructions от Developer │
│     - Применить coding rules             │
│     - Сгенерировать полный файл          │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  2. Review Changes                       │
│     - Diff hunks между old/new           │
│     - Для каждого: Apply/Ignore/Rework   │
└──────────────┬──────────────────────────┘
               ↓
┌─────────────────────────────────────────┐
│  3. Apply Feedback (если есть Rework)    │
│     - Получить rework_feedback           │
│     - Переработать отклоненные части     │
│     - Вернуться к шагу 1                 │
└─────────────────────────────────────────┘
```

#### 1.7. Executor - Выполнение команд

**Назначение:** Анализирует результаты выполнения команд и определяет их успешность в контексте текущей задачи. Executor не выполняет команды сам - это делает система, но он оценивает результат.

**Используемые промпты:**
- `executor/ran_command.prompt` - Анализ output команды и определение успешности

**Входные данные:**
- `command` - выполненная команда (например, "npm install express")
- `timeout` - таймаут команды в секундах
- `command_id` - идентификатор команды для логов
- `status_code` - код завершения (0 = успех, или none если timeout)
- `stdout` - стандартный вывод команды
- `stderr` - вывод ошибок команды
- `task_steps` - все шаги текущей задачи
- `step_index` - индекс текущего шага

**Выходные данные:**
```python
execution_result = {
    "analysis": "Детальный анализ результатов выполнения команды...",
    "success": True/False  # Успешно ли выполнена команда в контексте задачи
}

# Если success = False:
# → ErrorHandler для создания плана исправления

# Если success = True:
# → Следующий шаг в task_steps
```

**Передача данных следующему агенту:**
```python
# Если команда выполнена успешно:
next_state.completed_steps.append(current_step)
next_state.current_step_index += 1
→ Следующий шаг (CodeMonkey, Executor или HumanInput)

# Если команда завершилась с ошибкой:
error_context = {
    "cmd": command,
    "status_code": status_code,
    "stdout": stdout,
    "stderr": stderr,
    "analysis": execution_result["analysis"]
}
→ ErrorHandler для обработки ошибки
```

**Ключевые особенности:**
- Учитывает контекст ВСЕХ шагов (COMPLETED, CURRENT, FUTURE)
- Команда может показать ошибку, но быть исправленной следующими шагами
- Анализирует не только status_code, но и содержимое stdout/stderr
- Для команд типа `npm install` проверяет успешность установки пакетов

**Пример анализа:**
```
Команда: cd server && npm install bcrypt
Status: 0
Stdout: "added 15 packages in 3s"
Stderr: "npm WARN deprecated..."

Analysis: "Пакет bcrypt успешно установлен. Warnings о deprecated
пакетах не критичны для текущей задачи."
Success: True
```

#### 1.8. Troubleshooter - Тестирование

**Назначение:** Оценивает приложение после завершения задачи, создаёт инструкции для тестирования, идентифицирует баги и предлагает решения. Действует как QA аналитик, баг-хантер и баг-фиксер.

**Используемые промпты:**
- `troubleshooter/system.prompt` - Роль Troubleshooter как QA/bug hunter/fixer
- `troubleshooter/iteration.prompt` - Основной промпт для итеративного исправления багов
- `troubleshooter/define_user_review_goal.prompt` - Создание пошаговых инструкций для тестирования
- `troubleshooter/bug_report.prompt` - Анализ feedback и определение необходимости дополнительных вопросов
- `troubleshooter/filter_files.prompt` - Фильтрация релевантных файлов (наследуется от Developer)
- `troubleshooter/get_run_command.prompt` - Определение команды для запуска приложения
- `troubleshooter/get_route_files.prompt` - Идентификация файлов с route определениями
- `troubleshooter/breakdown.prompt` - Разбивка задач (наследуется от Developer)

**Входные данные:**
- `state.current_task` - текущая завершенная задача
- `test_instructions` - сгенерированные инструкции для тестирования
- `user_feedback` - результат тестирования от пользователя
- `user_feedback_qa` - дополнительные вопросы и ответы для уточнения
- `next_solution_to_try` - предложенное решение (опционально)

**Выходные данные:**
```python
# 1. Инструкции для тестирования (define_user_review_goal)
test_instructions = [
    {
        "title": "Проверка регистрации пользователя",
        "action": "Откройте http://localhost:5173/register и заполните форму",
        "result": "Должно появиться сообщение 'Registration successful' и редирект на /login"
    },
    {
        "title": "Проверка сохранения в БД",
        "action": "Выполните: mongosh -> use appdb -> db.users.find()",
        "result": "Должен отобразиться новый пользователь с хешированным паролем"
    }
]
# → Отправить пользователю для тестирования

# 2. Анализ bug report
bug_analysis = {
    "needs_more_info": True/False,
    "questions": ["Какой именно error message вы видите?", "..."]
}

# 3. Исправление бага (iteration)
bug_fix = """
<pythagoracode file="server/routes/auth.js">
// Исправленный код с учетом user feedback
router.post('/register', async (req, res) => {
    try {
        // Fix: добавить валидацию email
        if (!validator.isEmail(req.body.email)) {
            return res.status(400).json({ error: 'Invalid email format' });
        }
        // ... остальной код
    } catch (error) {
        console.error('Registration error:', error);
        res.status(500).json({ error: error.message });
    }
});
</pythagoracode>
"""
```

**Передача данных следующему агенту:**
```python
# Сценарий 1: Тесты прошли успешно, нет багов
if user_feedback == "everything works":
    next_state.current_task.status = "done"
    next_state.current_task_index += 1
    → Следующая задача (Developer для новой задачи)

# Сценарий 2: Найден баг, но исправим
if bug_found and fixable:
    bug_fix_instructions + user_feedback
    → BugHunter для детального поиска и исправления

# Сценарий 3: Требуются уточнения
if needs_more_info:
    questions → HumanInput для получения ответов
    answers → обратно в Troubleshooter (bug_report)

# Сценарий 4: Множественные попытки не помогли
if iterations > 3 and not fixed:
    problem_context → ProblemSolver для альтернативных решений
```

**Процесс работы:**
```
┌──────────────────────────────────────────────────┐
│  Задача завершена Developer/CodeMonkey/Executor  │
└─────────────────┬────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────────────┐
│  1. Define User Review Goal                      │
│     - Анализ task.description                    │
│     - Генерация test_instructions                │
│     - Отправка пользователю                      │
└─────────────────┬────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────────────┐
│  2. Пользователь тестирует                       │
│     - Следует инструкциям                        │
│     - Предоставляет feedback                     │
└─────────────────┬────────────────────────────────┘
                  ↓
         ┌────────┴────────┐
         ↓                 ↓
┌────────────────┐  ┌──────────────────────────┐
│ Всё работает   │  │  Найден баг / проблема   │
└────┬───────────┘  └──────┬───────────────────┘
     ↓                     ↓
     │              ┌──────────────────────────┐
     │              │  3. Bug Report           │
     │              │     - Анализ feedback    │
     │              │     - Доп. вопросы?      │
     │              └──────┬───────────────────┘
     │                     ↓
     │              ┌──────────────────────────┐
     │              │  4. Iteration            │
     │              │     - Поиск проблемы     │
     │              │     - Генерация fix      │
     │              └──────┬───────────────────┘
     │                     ↓
     │              ┌──────────────────────────┐
     │              │  → BugHunter или         │
     │              │  → ProblemSolver         │
     │              └──────────────────────────┘
     ↓
┌──────────────────────────────────────────────────┐
│  Задача помечена как done                        │
│  → Следующая задача                              │
└──────────────────────────────────────────────────┘
```

### Итерация цикла

После завершения тестирования задачи через Troubleshooter, система переходит к следующему этапу разработки. Цикл повторяется для каждой задачи в текущем эпике, а затем для каждого эпика в проекте.

#### Стандартный цикл разработки

```
┌─────────────────────────────────────────────────────┐
│         НАЧАЛО ЭПИКА (Epic)                          │
│  TechLead создал список задач для текущего эпика    │
└────────────────┬────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────────────────┐
│  ЦИКЛ ПО ЗАДАЧАМ (Tasks Loop)                       │
│                                                      │
│  Для каждой задачи в эпике:                         │
│  ┌──────────────────────────────────────────────┐  │
│  │ 1. Developer → разбивка на шаги              │  │
│  │    → implementation_instructions             │  │
│  │    → steps (save_file, command, human)       │  │
│  └──────────┬───────────────────────────────────┘  │
│             ↓                                        │
│  ┌──────────────────────────────────────────────┐  │
│  │ 2. CodeMonkey → написание кода (параллельно) │  │
│  │    Для каждого save_file шага:               │  │
│  │    → implement_changes                       │  │
│  │    → review_changes                          │  │
│  │    → apply feedback (если нужно)             │  │
│  └──────────┬───────────────────────────────────┘  │
│             ↓                                        │
│  ┌──────────────────────────────────────────────┐  │
│  │ 3. Executor → выполнение команд              │  │
│  │    Для каждого command шага:                 │  │
│  │    → выполнить команду                       │  │
│  │    → проанализировать результат              │  │
│  │    → если ошибка: ErrorHandler               │  │
│  └──────────┬───────────────────────────────────┘  │
│             ↓                                        │
│  ┌──────────────────────────────────────────────┐  │
│  │ 4. Troubleshooter → тестирование             │  │
│  │    → создать test_instructions               │  │
│  │    → получить user_feedback                  │  │
│  │    → если баг: итерация исправления          │  │
│  └──────────┬───────────────────────────────────┘  │
│             ↓                                        │
│  ┌──────────────────────────────────────────────┐  │
│  │ Задача завершена?                            │  │
│  └──────┬───────────────┬───────────────────────┘  │
│         ↓ НЕТ           ↓ ДА                        │
│    ┌─────────┐     ┌────────────┐                  │
│    │ BugHunter│     │ task.done  │                  │
│    │ итерация │     │ index += 1 │                  │
│    └────┬─────┘     └──────┬─────┘                  │
│         │                  │                         │
│         └──────────────────┘                         │
│              ↓                                       │
│         Следующая задача                            │
│                                                      │
└────────────────┬────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────────────────┐
│  Все задачи эпика завершены?                        │
└────┬──────────────────────┬─────────────────────────┘
     ↓ НЕТ                  ↓ ДА
┌─────────────┐      ┌──────────────────────────────┐
│ Следующая   │      │  КОНЕЦ ЭПИКА                 │
│ задача      │      │  epic.status = "done"        │
└──────┬──────┘      │  current_epic_index += 1     │
       │             └──────┬───────────────────────┘
       │                    ↓
       │             ┌──────────────────────────────┐
       │             │  Все эпики завершены?        │
       │             └──┬──────────────┬────────────┘
       │                ↓ НЕТ          ↓ ДА
       │          ┌──────────┐  ┌──────────────────┐
       │          │TechLead  │  │ ПРОЕКТ ЗАВЕРШЕН  │
       │          │для       │  │ → TechWriter     │
       │          │нового    │  │ → README.md      │
       │          │эпика     │  └──────────────────┘
       │          └────┬─────┘
       │               │
       └───────────────┘
```

#### Обработка ошибок в цикле

**1. Ошибка выполнения команды (Executor):**
```python
if executor_result.success == False:
    error_context = {
        "cmd": command,
        "stdout": stdout,
        "stderr": stderr,
        "analysis": executor_result.analysis
    }
    → ErrorHandler.debug(error_context)
    → Создание плана исправления
    → Возврат к Developer или CodeMonkey для переработки
```

**2. Баг найден при тестировании (Troubleshooter):**
```python
if user_feedback contains bug:
    iteration_count = 0
    while iteration_count < 3 and not fixed:
        → Troubleshooter.iteration(user_feedback)
        → BugHunter для детального поиска
        → Применение исправлений
        → Повторное тестирование
        iteration_count += 1

    if still_not_fixed:
        → ProblemSolver.get_alternative_solutions()
        → Попробовать другой подход
```

**3. Критическая ошибка или требуется помощь человека:**
```python
if human_intervention_required:
    → HumanInput агент
    → Пользователь выполняет действие
    → Подтверждение выполнения
    → Продолжение цикла
```

#### Состояние между итерациями

**State Manager сохраняет:**
```python
next_state = {
    "current_epic": {
        "id": 1,
        "name": "User Authentication",
        "tasks": [...],
        "status": "in_progress"  # todo, in_progress, done
    },
    "current_task": {
        "id": 2,
        "description": "Implement login endpoint",
        "status": "in_progress",
        "steps": [...],
        "current_step_index": 3,
        "iterations": [
            {
                "agent": "Troubleshooter",
                "user_feedback": "Error: Invalid credentials not showing",
                "solution_tried": "Added error message handling",
                "result": "still_failing"
            }
        ]
    },
    "completed_tasks": [1],  # IDs завершенных задач
    "files": [...],  # Все файлы проекта с содержимым
    "relevant_files": [...]  # Файлы релевантные для текущей задачи
}
```

#### Переход к новой задаче

**Условия для перехода:**
```python
def can_move_to_next_task():
    # 1. Все шаги текущей задачи выполнены
    if not all_steps_completed():
        return False

    # 2. Пользователь подтвердил, что всё работает
    if user_feedback != "works" and iterations < MAX_ITERATIONS:
        return False

    # 3. Нет критических ошибок
    if has_critical_errors():
        return False

    return True

if can_move_to_next_task():
    next_state.current_task.status = "done"
    next_state.current_task_index += 1
    next_state.current_task = next_state.tasks[next_state.current_task_index]

    # Коммит изменений в git
    → Pythagora.commit(git_diff)
    → git commit -m "commit_message"

    # Переход к новой задаче
    → Developer для разбивки новой задачи
```

#### Переход к новому эпику

**Когда все задачи эпика завершены:**
```python
if all(task.status == "done" for task in current_epic.tasks):
    next_state.current_epic.status = "done"
    next_state.current_epic_index += 1

    if next_state.current_epic_index < len(next_state.epics):
        # Есть ещё эпики
        next_state.current_epic = next_state.epics[next_state.current_epic_index]
        next_state.current_task = next_state.current_epic.tasks[0]

        → TechLead для планирования задач нового эпика (опционально)
        → Developer для разбивки первой задачи
    else:
        # Все эпики завершены
        → TechWriter для создания README.md
        → PROJECT COMPLETED
```

---

