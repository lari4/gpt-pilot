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

## Пайплайн 2: Выполнение задачи (Task Development)

Этот пайплайн выполняется когда задача уже запланирована TechLead и готова к реализации. В отличие от Пайплайна 1, здесь не требуется создание спецификации, архитектуры или планирование эпиков - задача уже существует и ожидает выполнения.

### ASCII диаграмма

```
    Задача готова к выполнению
    (TechLead уже создал задачу)
            ↓
    ┌───────────────┐
    │   Developer   │  Разбивка задачи на шаги
    └───────┬───────┘
            ↓
    ┌───────────────────────────────────────┐
    │  Параллельное выполнение шагов        │
    │                                        │
    │  ┌──────────┐    ┌──────────┐        │
    │  │CodeMonkey│    │ Executor │        │
    │  │(файлы)   │    │(команды) │        │
    │  └────┬─────┘    └────┬─────┘        │
    └───────┼───────────────┼───────────────┘
            └───────┬───────┘
                    ↓
            ┌───────────────┐
            │ Troubleshooter│  Тестирование
            └───────┬───────┘
                    ↓
            ┌───────────────┐
            │  Задача OK?   │
            └───┬───────┬───┘
                ↓ НЕТ   ↓ ДА
        ┌───────────┐  ┌──────────────┐
        │ BugHunter │  │ Task Complete│
        │ Итерация  │  │ → Next Task  │
        └─────┬─────┘  └──────────────┘
              │
              └→ Troubleshooter (повтор)
```

### Описание

Pipeline 2 активируется когда:
1. **TechLead уже создал задачу** - задача существует в `state.current_task`
2. **Спецификация и архитектура готовы** - проект уже инициализирован
3. **Требуется только реализация** - фокус на execution, а не на planning

Этот пайплайн является основным рабочим циклом разработки в проекте. Он повторяется для каждой задачи в каждом эпике до завершения всего проекта.

### Этапы

#### 2.1. Developer - Разбивка задачи на шаги

**Назначение:** Аналогично этапу 1.5 из Pipeline 1, но с существующим контекстом проекта.

**Используемые промпты:**
- `developer/system.prompt` - Роль full-stack разработчика
- `developer/breakdown.prompt` - Детальная разбивка с учетом существующих файлов
- `developer/parse_task.prompt` - Парсинг в actionable steps
- `developer/filter_files.prompt` - Отбор релевантных файлов из существующей кодовой базы

**Входные данные:**
```python
{
    "current_task": {
        "id": 5,
        "description": "Add password reset functionality",
        "status": "todo"
    },
    "specification": {...},  # Готовая спецификация проекта
    "architecture": {...},   # Готовая архитектура
    "files": [...],          # Все существующие файлы проекта
    "current_epic": {...},   # Контекст текущего эпика
    "completed_tasks": [1, 2, 3, 4]  # Предыдущие задачи
}
```

**Выходные данные:**
```python
next_state.steps = [
    {
        "type": "save_file",
        "save_file": {
            "path": "server/routes/password-reset.js",
            "description": "Password reset endpoint"
        }
    },
    {
        "type": "save_file",
        "save_file": {
            "path": "server/utils/email.js",
            "description": "Email sending utility"
        }
    },
    {
        "type": "command",
        "command": {
            "command": "cd server && npm install nodemailer",
            "timeout": 30,
            "command_id": "install_nodemailer"
        }
    },
    {
        "type": "human_intervention",
        "human_intervention_description": "Configure SMTP settings in .env file"
    }
]

next_state.implementation_instructions = """
Detailed implementation instructions for password reset:
1. Create endpoint POST /api/password-reset/request
2. Generate secure token and save to database
3. Send email with reset link
...
"""
```

**Ключевые отличия от Pipeline 1:**
- Используется **существующий контекст** файлов и архитектуры
- Developer понимает **связи между задачами** (учитывает completed_tasks)
- Может **модифицировать существующие файлы**, а не только создавать новые
- Имеет доступ к **историческим решениям** из предыдущих задач

#### 2.2. Параллельное выполнение шагов

**Назначение:** Оптимизация времени выполнения через параллельную обработку независимых шагов.

**Стратегия выполнения:**
```python
# Группировка шагов по типам
save_file_steps = [step for step in steps if step.type == "save_file"]
command_steps = [step for step in steps if step.type == "command"]
human_steps = [step for step in steps if step.type == "human_intervention"]

# 1. Все save_file шаги выполняются параллельно через CodeMonkey
parallel_tasks = []
for step in save_file_steps:
    task = CodeMonkey.implement_changes(
        file_path=step.save_file.path,
        instructions=implementation_instructions
    )
    parallel_tasks.append(task)

# Ждем завершения всех файлов
await asyncio.gather(*parallel_tasks)

# 2. После всех файлов - команды выполняются последовательно
for step in command_steps:
    result = Executor.run_command(step.command)
    if not result.success:
        → ErrorHandler

# 3. Human intervention шаги требуют взаимодействия
for step in human_steps:
    → HumanInput агент
    await user_confirmation()
```

**Процесс:**
```
Developer завершил breakdown
        ↓
┌──────────────────────────────────────────┐
│  ПАРАЛЛЕЛЬНАЯ ФАЗА: CodeMonkey           │
│                                          │
│  Task 1: server/routes/password.js       │
│  Task 2: server/utils/email.js           │
│  Task 3: client/components/ResetForm.jsx │
│                                          │
│  Все файлы создаются одновременно        │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│  ПОСЛЕДОВАТЕЛЬНАЯ ФАЗА: Executor         │
│                                          │
│  Step 1: npm install nodemailer          │
│       ↓ (ждем completion)                │
│  Step 2: npm install jsonwebtoken        │
│       ↓                                  │
│  Step 3: npm run migrations              │
└──────────────┬───────────────────────────┘
               ↓
         Все шаги завершены
```

#### 2.3. Обработка типов шагов

**Маршрутизация по типам шагов:**

**1. `save_file` шаги → CodeMonkey**
```python
for step in steps:
    if step.type == "save_file":
        file_path = step.save_file.path

        # Проверка: существующий файл или новый?
        if file_exists(file_path):
            file_content = read_file(file_path)
            mode = "modify"
        else:
            file_content = None
            mode = "create"

        # CodeMonkey реализует изменения
        updated_content = CodeMonkey.implement_changes(
            file_name=file_path,
            file_content=file_content,
            instructions=implementation_instructions,
            mode=mode
        )

        # Review и сохранение
        review_result = CodeMonkey.review_changes(old, updated_content)
        if review_result.has_rework:
            → CodeMonkey.apply_feedback(rework_feedback)

        save_file(file_path, final_content)
```

**2. `command` шаги → Executor**
```python
for step in steps:
    if step.type == "command":
        # Выполнение команды (делает система)
        result = execute_command(
            cmd=step.command.command,
            timeout=step.command.timeout
        )

        # Executor анализирует результат
        analysis = Executor.analyze_result(
            command=step.command.command,
            status_code=result.status_code,
            stdout=result.stdout,
            stderr=result.stderr,
            task_steps=all_steps,
            step_index=current_index
        )

        if not analysis.success:
            → ErrorHandler.debug(result)
```

**3. `human_intervention` шаги → HumanInput**
```python
for step in steps:
    if step.type == "human_intervention":
        # Отправка инструкций пользователю
        instructions = step.human_intervention_description

        → HumanInput.request_action(instructions)

        # Ожидание подтверждения
        user_response = await wait_for_user_confirmation()

        if user_response.completed:
            step.status = "done"
        else:
            # Пользователь не смог выполнить
            → ProblemSolver.find_alternative()
```

#### 2.4. Проверка выполнения всех шагов

**Назначение:** Валидация что все шаги задачи успешно завершены перед тестированием.

**Проверочная логика:**
```python
def all_steps_completed(task):
    """
    Проверяет что все шаги задачи выполнены успешно
    """
    for step in task.steps:
        # 1. Проверка статуса шага
        if step.status != "done":
            return False, f"Step {step.index} not completed: {step.description}"

        # 2. Для save_file: файл должен существовать
        if step.type == "save_file":
            if not file_exists(step.save_file.path):
                return False, f"File not created: {step.save_file.path}"

        # 3. Для command: результат должен быть success
        if step.type == "command":
            if not step.execution_result.success:
                return False, f"Command failed: {step.command.command}"

        # 4. Для human_intervention: подтверждение от пользователя
        if step.type == "human_intervention":
            if not step.user_confirmed:
                return False, f"User action not confirmed: {step.description}"

    return True, "All steps completed successfully"

# Использование
success, message = all_steps_completed(current_task)
if success:
    → Troubleshooter для тестирования
else:
    → Логирование и возврат к проблемному шагу
```

**Состояние перед тестированием:**
```python
next_state.current_task = {
    "id": 5,
    "description": "Add password reset functionality",
    "status": "in_progress",
    "steps": [
        {"type": "save_file", "status": "done", "path": "..."},
        {"type": "save_file", "status": "done", "path": "..."},
        {"type": "command", "status": "done", "success": True},
        {"type": "human_intervention", "status": "done", "user_confirmed": True}
    ],
    "all_steps_completed": True,
    "ready_for_testing": True
}

→ Troubleshooter.define_user_review_goal(current_task)
```

#### 2.5. Troubleshooter - Тестирование задачи

**Назначение:** Аналогично этапу 1.8 из Pipeline 1 - тестирование реализованной функциональности.

**Процесс тестирования:**
```
┌──────────────────────────────────────────┐
│  Все шаги задачи выполнены               │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│  Troubleshooter: Define Review Goal      │
│  - Анализ task.description               │
│  - Генерация тестовых инструкций         │
│  - Определение критериев успеха          │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│  Отправка инструкций пользователю        │
│                                          │
│  "Для тестирования password reset:       │
│   1. Откройте /password-reset            │
│   2. Введите email                       │
│   3. Проверьте почту на письмо           │
│   4. Перейдите по ссылке                 │
│   5. Введите новый пароль"               │
└──────────────┬───────────────────────────┘
               ↓
┌──────────────────────────────────────────┐
│  Пользователь выполняет тестирование     │
└──────────────┬───────────────────────────┘
               ↓
         ┌─────┴─────┐
         ↓           ↓
    ┌────────┐  ┌────────────┐
    │  OK    │  │  БАГ       │
    └───┬────┘  └─────┬──────┘
        ↓             ↓
        │      ┌──────────────────────┐
        │      │ Bug Report           │
        │      │ - Нужны уточнения?   │
        │      └──────┬───────────────┘
        │             ↓
        │      ┌──────────────────────┐
        │      │ Iteration (fix bug)  │
        │      └──────┬───────────────┘
        │             ↓
        │      ┌──────────────────────┐
        │      │ → BugHunter          │
        │      │ или ProblemSolver    │
        │      └──────────────────────┘
        ↓
    Задача завершена
```

**Пример тестовых инструкций:**
```python
test_instructions = [
    {
        "type": "manual_test",
        "title": "Тест запроса на сброс пароля",
        "steps": [
            "1. Откройте http://localhost:3000/password-reset",
            "2. Введите зарегистрированный email: test@example.com",
            "3. Нажмите 'Send Reset Link'"
        ],
        "expected_result": "Сообщение 'Check your email for reset link'",
        "check_email": "Письмо должно прийти на test@example.com с темой 'Password Reset'"
    },
    {
        "type": "database_check",
        "title": "Проверка токена в БД",
        "steps": [
            "1. Выполните: mongosh",
            "2. use appdb",
            "3. db.password_reset_tokens.findOne({email: 'test@example.com'})"
        ],
        "expected_result": "Должен быть токен с expiration timestamp"
    }
]
```

#### 2.6. Завершение задачи или создание итерации

**Назначение:** Определение следующего шага после тестирования.

**Сценарии завершения:**

**Сценарий 1: Успешное завершение**
```python
if user_feedback == "everything works":
    # Задача полностью выполнена
    next_state.current_task.status = "done"
    next_state.completed_tasks.append(current_task.id)

    # Git commit
    git_commit_message = f"Implement {current_task.description}"
    → Git.commit(message=git_commit_message)

    # Переход к следующей задаче
    next_state.current_task_index += 1

    if next_state.current_task_index < len(current_epic.tasks):
        # Есть ещё задачи в эпике
        next_state.current_task = current_epic.tasks[next_state.current_task_index]
        → Developer для разбивки новой задачи (возврат к 2.1)
    else:
        # Все задачи эпика выполнены
        → Завершение эпика (см. Pipeline 1)
```

**Сценарий 2: Найден баг - итерация**
```python
if user_feedback contains bug:
    # Создание итерации для исправления
    iteration = {
        "iteration_number": len(current_task.iterations) + 1,
        "user_feedback": user_feedback,
        "timestamp": now()
    }
    next_state.current_task.iterations.append(iteration)

    # Анализ бага
    bug_analysis = Troubleshooter.analyze_bug_report(
        user_feedback=user_feedback,
        test_instructions=test_instructions,
        current_files=relevant_files
    )

    if bug_analysis.needs_more_info:
        # Требуются уточнения
        → HumanInput.ask_questions(bug_analysis.questions)
        → Вернуться к Troubleshooter с ответами
    else:
        # Баг понятен, можно исправлять
        → BugHunter.find_and_fix(
            bug_description=user_feedback,
            analysis=bug_analysis
        )
```

**Сценарий 3: Множественные неудачные итерации**
```python
if len(current_task.iterations) >= 3 and not fixed:
    # После 3 попыток - эскалация
    problem_context = {
        "task": current_task,
        "iterations": current_task.iterations,
        "last_feedback": user_feedback,
        "attempted_solutions": [iter.solution_tried for iter in iterations]
    }

    → ProblemSolver.get_alternative_solutions(problem_context)

    # ProblemSolver может предложить:
    # 1. Альтернативный технический подход
    # 2. Упрощение требований
    # 3. Разбивку задачи на подзадачи
    # 4. Консультацию с пользователем
```

**Отслеживание итераций:**
```python
next_state.current_task = {
    "id": 5,
    "description": "Add password reset functionality",
    "status": "in_progress",
    "iterations": [
        {
            "iteration_number": 1,
            "user_feedback": "Email not sending",
            "solution_tried": "Fixed SMTP configuration",
            "result": "still_failing",
            "agent": "Troubleshooter"
        },
        {
            "iteration_number": 2,
            "user_feedback": "Email sends but link is broken",
            "solution_tried": "Fixed token generation and URL construction",
            "result": "fixed",
            "agent": "BugHunter"
        }
    ],
    "total_iterations": 2,
    "current_status": "done"
}
```

### Отличия от Pipeline 1

Pipeline 2 отличается от Pipeline 1 в следующих ключевых аспектах:

**1. Точка входа:**
- **Pipeline 1:** Начинается с идеи пользователя, требует Wizard → SpecWriter → Architect
- **Pipeline 2:** Начинается с готовой задачи от TechLead, сразу переходит к Developer

**2. Контекст выполнения:**
- **Pipeline 1:** Минимальный контекст, создание проекта с нуля
- **Pipeline 2:** Богатый контекст:
  - Существующая кодовая база (`state.files`)
  - История выполненных задач (`state.completed_tasks`)
  - Архитектурные решения (`state.architecture`)
  - Зависимости между задачами

**3. Агенты-участники:**
```
Pipeline 1 (полный):
Wizard → SpecWriter → Architect → TechLead → Developer → CodeMonkey → Executor → Troubleshooter

Pipeline 2 (сокращенный):
Developer → CodeMonkey → Executor → Troubleshooter
```

**4. Работа Developer:**
- **Pipeline 1:** Разбивает первую задачу проекта, мало существующих файлов
- **Pipeline 2:**
  - Учитывает существующую архитектуру
  - Может модифицировать существующие файлы
  - Понимает зависимости от предыдущих задач
  - Использует паттерны из уже написанного кода

**5. Работа CodeMonkey:**
- **Pipeline 1:** Преимущественно создание новых файлов
- **Pipeline 2:**
  - Чаще модификация существующих файлов
  - Необходимо поддерживать консистентность стиля
  - Учет существующих API и интерфейсов

**6. Цикличность:**
- **Pipeline 1:** Выполняется один раз для инициализации проекта
- **Pipeline 2:** Повторяется для каждой задачи в каждом эпике (основной рабочий цикл)

**7. Состояние State Manager:**
```python
# Pipeline 1 - минимальное начальное состояние
{
    "project": {"name": "new-app"},
    "specification": {...},
    "architecture": {...},
    "epics": [...],
    "current_task": first_task,
    "files": []  # пусто или минимально
}

# Pipeline 2 - богатое состояние
{
    "project": {...},
    "specification": {...},
    "architecture": {...},
    "epics": [...],
    "current_epic": epic_in_progress,
    "current_task": task_5_of_10,
    "completed_tasks": [1, 2, 3, 4],
    "files": [50+ файлов],  # существующая кодовая база
    "relevant_files": [...],  # файлы для текущей задачи
    "iterations": [...]  # история исправлений
}
```

**8. Обработка ошибок:**
- **Pipeline 1:** Ошибки часто связаны с настройкой окружения (system dependencies)
- **Pipeline 2:** Ошибки чаще связаны с бизнес-логикой и интеграцией компонентов

**9. Git commits:**
- **Pipeline 1:** Меньше коммитов, крупные изменения (initial setup, architecture)
- **Pipeline 2:** Частые коммиты, один коммит на задачу

**10. Завершение:**
- **Pipeline 1:** Завершается после первой задачи → переход в Pipeline 2
- **Pipeline 2:** Завершается когда `current_task.status = "done"` → следующая задача или эпик

### Пример потока данных

Рассмотрим выполнение простой задачи "Add user profile page" в контексте уже существующего проекта.

**Начальное состояние (вход в Pipeline 2):**
```python
initial_state = {
    "current_epic": {
        "id": 2,
        "name": "User Profile Management",
        "tasks": [
            {"id": 5, "description": "Add user profile page", "status": "todo"},  # ← текущая
            {"id": 6, "description": "Add avatar upload", "status": "todo"},
            {"id": 7, "description": "Add profile edit", "status": "todo"}
        ]
    },
    "current_task": {
        "id": 5,
        "description": "Add user profile page",
        "status": "todo"
    },
    "completed_tasks": [1, 2, 3, 4],  # Предыдущие задачи
    "files": [
        {"path": "server/routes/auth.js", "content": "..."},
        {"path": "server/models/User.js", "content": "..."},
        {"path": "client/src/App.jsx", "content": "..."},
        {"path": "client/src/components/Login.jsx", "content": "..."},
        # ... 30+ других файлов
    ],
    "architecture": {
        "backend": "Node.js + Express + MongoDB",
        "frontend": "React + Vite",
        "auth": "JWT tokens"
    }
}
```

**Этап 1: Developer - разбивка (2.1)**
```python
# Developer анализирует задачу с учетом существующего контекста
developer_input = {
    "task": "Add user profile page",
    "existing_files": initial_state.files,
    "architecture": initial_state.architecture,
    "completed_tasks": [
        "User authentication implemented",
        "Database models created",
        "Login/Register pages working"
    ]
}

# Developer создает шаги
developer_output = {
    "implementation_instructions": """
    Create user profile page that displays user information.
    - Backend: GET /api/user/profile endpoint
    - Frontend: ProfilePage component with routing
    - Use existing JWT auth middleware
    - Fetch user data from existing User model
    """,
    "steps": [
        {
            "type": "save_file",
            "save_file": {
                "path": "server/routes/profile.js",
                "description": "Profile API endpoint"
            }
        },
        {
            "type": "save_file",
            "save_file": {
                "path": "client/src/pages/ProfilePage.jsx",
                "description": "Profile page component"
            }
        },
        {
            "type": "save_file",
            "save_file": {
                "path": "server/routes/index.js",  # Модификация существующего!
                "description": "Add profile route to router"
            }
        },
        {
            "type": "save_file",
            "save_file": {
                "path": "client/src/App.jsx",  # Модификация существующего!
                "description": "Add profile route to React Router"
            }
        }
    ]
}

next_state.current_task.steps = developer_output.steps
next_state.implementation_instructions = developer_output.implementation_instructions
```

**Этап 2: CodeMonkey - параллельное написание файлов (2.2-2.3)**
```python
# CodeMonkey обрабатывает все save_file шаги параллельно

# Поток 1: Новый файл
codemonkey_task_1 = {
    "file_path": "server/routes/profile.js",
    "file_content": None,  # Файл не существует
    "mode": "create",
    "instructions": implementation_instructions,
    "output": """
const express = require('express');
const router = express.Router();
const authMiddleware = require('../middleware/auth');
const User = require('../models/User');

router.get('/profile', authMiddleware, async (req, res) => {
    try {
        const user = await User.findById(req.user.id).select('-password');
        res.json(user);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

module.exports = router;
    """
}

# Поток 2: Новый файл
codemonkey_task_2 = {
    "file_path": "client/src/pages/ProfilePage.jsx",
    "file_content": None,
    "mode": "create",
    "output": """
import React, { useEffect, useState } from 'react';
import { useNavigate } from 'react-router-dom';

function ProfilePage() {
    const [user, setUser] = useState(null);
    const navigate = useNavigate();

    useEffect(() => {
        fetch('/api/user/profile', {
            headers: {
                'Authorization': `Bearer ${localStorage.getItem('token')}`
            }
        })
        .then(res => res.json())
        .then(data => setUser(data))
        .catch(err => navigate('/login'));
    }, []);

    if (!user) return <div>Loading...</div>;

    return (
        <div className="profile">
            <h1>Profile</h1>
            <p>Email: {user.email}</p>
            <p>Name: {user.name}</p>
        </div>
    );
}

export default ProfilePage;
    """
}

# Поток 3: Модификация существующего файла
codemonkey_task_3 = {
    "file_path": "server/routes/index.js",
    "file_content": """
const express = require('express');
const router = express.Router();
const authRoutes = require('./auth');

router.use('/auth', authRoutes);

module.exports = router;
    """,  # Существующее содержимое
    "mode": "modify",
    "output": """
const express = require('express');
const router = express.Router();
const authRoutes = require('./auth');
const profileRoutes = require('./profile');  // + добавлено

router.use('/auth', authRoutes);
router.use('/user', profileRoutes);  // + добавлено

module.exports = router;
    """
}

# Поток 4: Модификация существующего файла
codemonkey_task_4 = {
    "file_path": "client/src/App.jsx",
    "file_content": """
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/login" element={<Login />} />
                <Route path="/register" element={<Register />} />
            </Routes>
        </BrowserRouter>
    );
}

export default App;
    """,
    "mode": "modify",
    "output": """
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Login from './components/Login';
import Register from './components/Register';
import ProfilePage from './pages/ProfilePage';  // + добавлено

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/login" element={<Login />} />
                <Route path="/register" element={<Register />} />
                <Route path="/profile" element={<ProfilePage />} />  {/* + добавлено */}
            </Routes>
        </BrowserRouter>
    );
}

export default App;
    """
}

# Все 4 потока выполняются параллельно
# После завершения всех - файлы сохранены в файловую систему
```

**Этап 3: Проверка шагов (2.4)**
```python
# Все save_file шаги завершены, command шагов нет, human_intervention шагов нет
validation_result = {
    "all_steps_completed": True,
    "files_created": [
        "server/routes/profile.js",
        "client/src/pages/ProfilePage.jsx"
    ],
    "files_modified": [
        "server/routes/index.js",
        "client/src/App.jsx"
    ],
    "ready_for_testing": True
}

next_state.current_task.status = "testing"
→ Troubleshooter
```

**Этап 4: Troubleshooter - тестирование (2.5)**
```python
# Troubleshooter генерирует тестовые инструкции
test_instructions = [
    {
        "title": "Проверка отображения страницы профиля",
        "steps": [
            "1. Войдите в систему (логин: test@example.com)",
            "2. Откройте http://localhost:3000/profile",
            "3. Проверьте что отображаются: Email и Name пользователя"
        ],
        "expected": "Страница показывает корректную информацию о пользователе"
    },
    {
        "title": "Проверка защиты маршрута",
        "steps": [
            "1. Выйдите из системы (удалите токен)",
            "2. Попробуйте открыть http://localhost:3000/profile"
        ],
        "expected": "Редирект на /login"
    }
]

→ Отправить пользователю для тестирования
```

**Этап 5: Сценарий успеха (2.6)**
```python
# Пользователь тестирует и подтверждает
user_feedback = "Everything works perfectly! Profile page displays correctly."

# Troubleshooter анализирует feedback
troubleshooter_result = {
    "status": "success",
    "bugs_found": 0,
    "needs_iteration": False
}

# Задача завершена успешно
final_state = {
    "current_task": {
        "id": 5,
        "description": "Add user profile page",
        "status": "done",  # ← изменено
        "iterations": [],
        "completed_at": "2025-11-13T10:30:00Z"
    },
    "completed_tasks": [1, 2, 3, 4, 5],  # ← добавлена задача 5
    "current_task_index": 2,  # Следующая задача в эпике
    "files": [
        # ... все предыдущие файлы
        {"path": "server/routes/profile.js", "content": "...", "new": True},
        {"path": "client/src/pages/ProfilePage.jsx", "content": "...", "new": True},
        {"path": "server/routes/index.js", "content": "...", "modified": True},
        {"path": "client/src/App.jsx", "content": "...", "modified": True}
    ]
}

# Git commit
git_commit = {
    "message": "Add user profile page\n\n- Created profile API endpoint\n- Added ProfilePage component\n- Integrated with React Router",
    "files_changed": 4
}

# Переход к следующей задаче
next_state.current_task = {
    "id": 6,
    "description": "Add avatar upload",
    "status": "todo"
}

→ Developer для разбивки задачи 6 (возврат к этапу 2.1)
```

**Этап 5 (альтернатива): Сценарий с багом (2.6)**
```python
# Пользователь находит баг
user_feedback = "Profile page shows 'Loading...' forever, data doesn't load"

# Troubleshooter анализирует
bug_report_result = {
    "status": "bug_found",
    "needs_more_info": False,
    "bug_analysis": "Likely CORS or authentication issue"
}

# Создание итерации
iteration_state = {
    "current_task": {
        "id": 5,
        "description": "Add user profile page",
        "status": "in_progress",  # ← остается in_progress
        "iterations": [
            {
                "iteration_number": 1,
                "user_feedback": user_feedback,
                "timestamp": "2025-11-13T10:35:00Z"
            }
        ]
    }
}

# Troubleshooter создает план исправления
→ BugHunter.find_and_fix({
    "bug_description": user_feedback,
    "suspected_files": ["client/src/pages/ProfilePage.jsx", "server/routes/profile.js"],
    "analysis": "Check fetch request, auth header, CORS settings"
})

# BugHunter находит проблему и создает новые шаги
bug_fix_steps = [
    {
        "type": "save_file",
        "save_file": {
            "path": "server/index.js",
            "description": "Add CORS middleware"
        }
    }
]

→ CodeMonkey для реализации исправления
→ После исправления - повторное тестирование Troubleshooter
```

---

