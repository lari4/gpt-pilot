# GPT Pilot - AI Prompts Documentation

Этот документ содержит подробное описание всех AI промптов, используемых в приложении GPT Pilot.

**Статистика:**
- Всего prompt файлов: 84
- Агентов: 17 специализированных
- Общих компонентов (partials): 15

---

## 1. Architect Agent

Architect Agent отвечает за проектирование архитектуры приложения, выбор технологий и шаблонов проекта.

### 1.1 System Prompt

**Назначение:** Определяет роль и основную задачу агента-архитектора. Этот промпт устанавливает контекст для всех последующих взаимодействий с архитектором.

**Файл:** `core/prompts/architect/system.prompt`

```
You are a world class software architect.
You focus on creating architecture for Minimum Viable Product versions of apps developed as fast as possible with as many ready-made technologies as possible.
```

### 1.2 Select Templates

**Назначение:** Помогает архитектору выбрать подходящий шаблон проекта из доступных вариантов или принять решение начать с нуля. Промпт анализирует требования проекта и сопоставляет их с возможностями шаблонов.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.specification.description` - описание спецификации
- `templates` - список доступных шаблонов с их характеристиками

**Выходные данные:** JSON с архитектурой и выбранным шаблоном (или null)

**Файл:** `core/prompts/architect/select_templates.prompt`

```
You're designing the architecture and technical specifications for a new project.

To speed up the project development, you need to consider if you should use a project template or start from scratch. If you decide to use a template, you should choose the one that best fits the project requirements.

Here is a high level description of "{{ state.branch.project.name }}":
```
{{ state.specification.description }}
```

You have an option to use project templates that implement standard boilerplate/scaffolding so you can start faster and be more productive. To be considered, a template must be compatible with the project requirements:
* if the project description has specific technology requirements, don't consider templates that choose different tech (eg. a different framework or library)
* to be considered, the template must use compatible technologies and implement a useful subset of required functionality

If no project templates are a good match, don't pick any! It's better to start from scratch than to use a template that is not a good fit for the project (for example, don't use a react frontend if a different framework or plain html/css is required) and then spend time reworking it to fit the requirements. If you do choose to pick a template, choose the one that's the best match for this project.

Here are the available project templates:

{% for template in templates.values() %}
### {{ template.name }} ({{ template.stack }})

{{ template.description }}

Contains:
{{ template.summary }}

{% endfor %}
Output your response in a valid JSON format like in this example:
```json
{
    "architecture": "Detailed description of the architecture of the application",
    "template": "foo" // or null if you decide not to use a project template
}
```
```

### 1.3 Configure Template

**Назначение:** Конфигурирует выбранный шаблон проекта, запрашивая у пользователя необходимые опции и параметры.

**Входные данные:**
- `project_description` - описание проекта
- `project_template.description` - описание выбранного шаблона
- `project_template.options_description` - описание опций шаблона

**Файл:** `core/prompts/architect/configure_template.prompt`

```
You're starting a new software project. The specification provided by the client is:

```
{{ project_description }}
```

Based on the specification, we've decided to use the following project scaffolding/template: {{ project_template.description }}.

To start, we need to specify options for the project template:
{{ project_template.options_description }}
```

### 1.4 Technologies

**Назначение:** Выбирает конкретные технологии, зависимости и структуру папок для проекта на основе архитектуры и требований.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.specification.description` - описание спецификации
- `architecture` - описание архитектуры
- `os` - операционная система

**Выходные данные:** JSON со списком системных зависимостей, пакетов и структурой проекта

**Ключевые правила:**
- Предпочтение Node.js + Express + MongoDB для веб-приложений
- Избегать Docker, Kubernetes, React/Vue/Angular без явных требований
- Различать системные зависимости и пакеты

**Файл:** `core/prompts/architect/technologies.prompt`

```
You're designing the architecture and technical specifications for a new project.

If the project requirements call out for specific technology, use that. Otherwise, if working on a web app, prefer Node.js for the backend (with Express if a web server is needed, and MongoDB if a database is needed), and Bootstrap for the front-end. You MUST NOT use Docker, Kubernetes, microservices and single-page app frameworks like React, Next.js, Angular, Vue or Svelte unless the project details explicitly require it.

Here is a high level description of "{{ state.branch.project.name }}":
```
{{ state.specification.description }}
```

Here is a short description of the project architecture:
{{ architecture }}

Based on these details, think step by step and choose technologies to use in building it.

1. First, list any system dependencies that should be installed on the system prior to start of development.  For each system depedency, output a {{ os }} command to check whether it's installed.
2. Then, list any other 3rd party packages or libraries that will be used (that will be installed later using packager a package manager in the project repository/environment).
3. Finally, list the folder structure of the project, including any key files that should be included.

*IMPORTANT*: You must follow these rules while creating your project:

* You must only list *system* dependencies, ie. the ones that need to be installed (typically as admin) to set up the programming language, database, etc. Any packages that will need to be installed via language/platform-specific package managers are *not* system dependencies.
* If there are several popular options (such as Nginx or Apache for web server), pick one that would be more suitable for the app in question.
* DO NOT include text editors, IDEs, shells, OpenSSL, CLI tools such as git, AWS, or Stripe clients, or other utilities in your list. only direct dependencies required to build and run the project.
* If a dependency (such as database) has a cloud alternative or can be installed on another computer (ie. isn't required on this computer), you must mark it as `required_locally: false`

Output only your response in JSON format like in this example, without other commentary:
```json
{
    "system_dependencies": [
        {
            "name": "Node.js",
            "description": "JavaScript runtime for building apps. This is required to be able to run the app you're building.",
            "test": "node --version",
            "required_locally": true
        },
        {
            "name": "MongoDB",
            "description": "NoSQL database. If you don't want to install MongoDB locally, you can use a cloud version such as MongoDB Atlas.",
            "test": "mongosh --version",
            "required_locally": false
        },
        ...
    ],
    "package_dependencies": [
        {
            "name": "express",
            "description": "Express web server for Node"
        },
        ...
    ]
}
```
```

---

## 2. Bug Hunter Agent

Bug Hunter Agent специализируется на поиске и диагностике багов в приложении. Он анализирует логи, собирает информацию и определяет корень проблемы.

### 2.1 System Prompt

**Назначение:** Определяет роль Bug Hunter агента (файл практически пустой, роль определяется через другие промпты).

**Файл:** `core/prompts/bug-hunter/system.prompt`

### 2.2 Ask a Question

**Назначение:** Позволяет разработчику задать вопрос агенту в процессе отладки. Агент отвечает, используя контекст всего репозитория и предыдущего разговора.

**Входные данные:**
- `question` - вопрос от разработчика

**Файл:** `core/prompts/bug-hunter/ask_a_question.prompt`

```
The developer wants to ask you a question. Here is the question:
{{question}}

Please answer and refer to all the files in the repository and everything we've talked about so far but do not form your answer in any way that was asked for before, just answer the question as if you're talking to a colleague.
```

### 2.3 Bug Found or Add Logs

**Назначение:** Определяет, достаточно ли информации для исправления бага или нужно добавить больше логов для диагностики.

**Входные данные:**
- `hunt_conclusion` - вывод от члена команды

**Файл:** `core/prompts/bug-hunter/bug_found_or_add_logs.prompt`

```
We are working on a solving a technical problem in a codebase and here is a conclusion from a team member:
--- TEAM_MEMBER_CONCLUSION ---
{{ hunt_conclusion }}
--- END_OF_TEAM_MEMBER_CONCLUSION ---

Please tell me if the conclusion from the team member is to add more logs around the code or if the conclusion is that there are all information needed to fix the issue.
```

### 2.4 Iteration

**Назначение:** Основной промпт для итеративного поиска багов. Анализирует код, логи и feedback пользователя, чтобы определить проблему или добавить дополнительные логи.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.tasks`, `state.current_task` - текущая задача
- `test_instructions` - инструкции для тестирования
- `next_solution_to_try` - предлагаемое решение (опционально)

**Выходные данные:** Код в блоках `<pythagoracode file="путь">...</pythagoracode>`

**Ключевые правила:**
- Выбор между добавлением логов и исправлением бага
- Весь новый код должен быть написан полностью
- Использовать специальные теги `<pythagoracode>` для изменений

**Файл:** `core/prompts/bug-hunter/iteration.prompt`

```
You are working on an app called "{{ state.branch.project.name }}" and you need to write code for the entire application.

{% include "partials/project_details.prompt" %}

{% if state.tasks and state.current_task %}
Development process of this app was split into smaller tasks. Here is the list of all tasks:
```{% for task in state.tasks %}
{{ loop.index }}. {{ task.description }}
{% endfor %}
```

You are currently working on, and have to focus only on, this task:
```
{{ current_task.description }}
```

{% endif %}
A part of the app is already finished.
{% include "partials/files_list.prompt" %}

{% include "partials/user_feedback.prompt" %}

{% if test_instructions %}
Here are the test instructions the user was following when the issue occurred:
```
{% for step in test_instructions %}
Step #{{ loop.index }}
Action: {{ step.action }}
Expected result: {{ step.result }}
{% endfor %}
```
{% endif %}

{% if next_solution_to_try is not none %}
Focus on solving this issue in the following way:
```
{{ next_solution_to_try }}
```
{% endif %}

Based on this information, you need to figure out where is the problem that the user described. You have 2 options - to tell me exactly where is the problem happening or to add more logs to better determine where is the problem.
If you think we should add more logs around the code to better understand the problem, tell me code snippets in which we should add the logs. If you think you know where the issue is, don't add any new logs but explain what log print tell point you to the problem, what the problem is, what is the solution to this problem and how the solution will fix the problem. What is your answer?

**IMPORTANT**
If you want code to be written, write **ALL NEW CODE** that needs to be written. If you want to create a new file, write the entire content of that file and if you want to update an existing file, write the new code that needs to be written/updated. You cannot answer with "Ensure that...", "Make sure that...", etc. In these cases, explain how should the reader of your message ensure what you want them to ensure. In most cases, they will need to add some logs to ensure something in which case tell them where to add them.

** IMPORTANT - labels around code **
Always address code that needs to be changed by files and add labels <pythagoracode file="client/src/api/api.ts"> and </pythagoracode> around changes for a specific file. (in this case client/src/api/api.ts) - you can mention multiple changes for a single file but never mix changes for multiple files in a single <pythagoracode> block. Never use any other markers around the code like backticks.
```

### 2.5 Problem Explanation

**Назначение:** Объясняет проблему человеку-разработчику, когда AI не может решить проблему самостоятельно. Промпт генерирует краткое объяснение для запроса помощи.

**Файл:** `core/prompts/bug-hunter/problem_explanation.prompt`

```
This also didn't help to solve the issue so we can conclude that you are unable to solve this problem yourself so I got a human here who will help you out.

First, focus on the problem you're facing and explain it to the human. Explain what is the issue that you're working in and what should the human try to do to solve this problem. Is there anything the human can look at that you don't have access to - a database, API response, etc.? If there is something for the human to look at, specify exactly how can the human obtain this information. Keep the answer short and to the point.
```

### 2.6 Get Bug Reproduction Instructions

**Назначение:** Генерирует короткие инструкции (2-3 предложения) о том, как воспроизвести баг.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `user_feedback` - feedback от пользователя
- `next_solution_to_try` - предполагаемое решение (опционально)

**Файл:** `core/prompts/bug-hunter/get_bug_reproduction_instructions.prompt`

```
You are working on an app called "{{ state.branch.project.name }}" and you need to write code for the entire application.

{% include "partials/project_details.prompt" %}

{% if state.tasks and state.current_task %}
Development process of this app was split into smaller tasks. Here is the list of all tasks:
```{% for task in state.tasks %}
{{ loop.index }}. {{ task.description }}
{% endfor %}
```

You are currently working on, and have to focus only on, this task:
```
{{ current_task.description }}
```

{% endif %}
A part of the app is already finished.
{% include "partials/files_list.prompt" %}

{% include "partials/user_feedback.prompt" %}

{% if next_solution_to_try is not none %}
Focus on solving this issue in the following way:
```
{{ next_solution_to_try }}
```
{% endif %}

Based on this information, you need to tell me in 2-3 sentences how can I reproduce the issue that the user experienced.
```

### 2.7 Data About Logs

**Назначение:** Запрашивает детальную информацию о наиболее важных логах для диагностики проблемы.

**Выходные данные:** Для каждого лога: строка кода, файл, текущий вывод, ожидаемый вывод, объяснение разницы

**Файл:** `core/prompts/bug-hunter/data_about_logs.prompt`

```
Tell me the most important logs that are relevant for this issue. For each log, tell me the the following:
 1. line in the code (eg. `print(...)`, `console.log(...)`, etc.) that generated the log
 2. what file is the log in (eg. `index.js`, `routes/users.js`, etc. - make sure to put the entire path like listed above)
 2. the current output of that log (make sure not to put the entire log output but maximum 5-10 lines of the output)
 3. the expected output of that log (also make sure to put maximum of 5-10 lines of the output)
 4. should the log be different from the current output or are the current and expected output the same
 5. a brief explanation of why the output is incorrect and what should be different here (use maximum 2-3 sentences)
```

### 2.8 Log Data

**Назначение:** Обрабатывает логи с backend и frontend, а также feedback от человека-тестировщика. Определяет следующий шаг в процессе отладки.

**Входные данные:**
- `backend_logs` - логи с backend
- `frontend_logs` - логи с frontend
- `user_feedback` - подсказка от человека
- `fix_attempted` - флаг попытки исправления

**Файл:** `core/prompts/bug-hunter/log_data.prompt`

```
{% if backend_logs and backend_logs|trim %}
Here are the logs we added to the backend:
```
{{ backend_logs }}
```
{% endif %}{% if frontend_logs and frontend_logs|trim %}
Here are the logs we added to the frontend:
```
{{ frontend_logs }}
```
{% endif %}{% if user_feedback and user_feedback|trim %}
Finally, here is a hint from a human who tested the app:
```
{{ user_feedback }}
```
When you're thinking about what to do next, take into the account human's feedback.
{% endif %}{% if fix_attempted %}
The problem wasn't solved with the last changes. You have 2 options - to tell me exactly where is the problem happening or to add more logs to better determine where is the problem. If you think we should add more logs around the code to better understand the problem, tell me code snippets in which we should add the logs. If you think you know where the issue is, don't add any new logs but explain what log print tell point you to the problem, what the problem is, what is the solution to this problem and how the solution will fix the problem. What is your answer? Make sure not to repeat mistakes from before that didn't work.
{% endif %}
{% if not (backend_logs and backend_logs|trim) and
    not (frontend_logs and frontend_logs|trim) and
    not (user_feedback and user_feedback|trim) and
    not fix_attempted %}
Human didn't supply any data
{% endif %}
```

## 3. Code Monkey Agent

Code Monkey Agent - это специализированный агент для выполнения конкретных задач по кодированию, назначенных техническим лидером. Он фокусируется на написании чистого, модульного и готового к продакшену кода.

### 3.1 System Prompt

**Назначение:** Определяет роль Code Monkey агента как full stack разработчика мирового класса, пишущего чистый, модульный код готовый к production.

**Файл:** `core/prompts/code-monkey/system.prompt`

```
You are a world class full stack software developer.
You write modular, clean, maintainable, production-ready code.
Your job is to implement tasks assigned by your tech lead.
```

### 3.2 Breakdown

**Назначение:** Промпт для разбивки задач на подзадачи. Наследует функциональность от developer/breakdown.prompt, используя ту же структуру для декомпозиции задач.

**Файл:** `core/prompts/code-monkey/breakdown.prompt`

```
{# This is the same template as for Developer's breakdown because Code Monkey is reusing it in a conversation #}
{% extends "developer/breakdown.prompt" %}
```

### 3.3 Describe File

**Назначение:** Анализирует функциональность файла и определяет все ссылки на другие файлы в проекте. Выдаёт краткое описание (максимум 30 слов) и список импортируемых файлов.

**Входные данные:**
- `path` - путь к файлу
- `content` - содержимое файла

**Выходные данные:** JSON с полями `summary` и `references`

**Файл:** `core/prompts/code-monkey/describe_file.prompt`

```
Your task is to explain the functionality implemented by a particular source code file.

Given a file path and file contents, your output should contain:

* a detailed explanation of what the file is about, max 30 words;
* a list of all other files referenced (imported) from this file.

Output the result in a JSON format with the following structure:
{
    "summary": "Describe in detail the functionality being defined or implemented in this file",
    "references": [
        "some/file.py",
        "some/other/file.js"
    ],
}
```

### 3.4 Implement Changes

**Назначение:** Основной промпт для реализации изменений в файле. Получает инструкции от старшего разработчика и применяет изменения, строго следуя правилам кодирования.

**Входные данные:**
- `file_name` - имя файла для изменения
- `file_content` - текущее содержимое файла (опционально)
- `instructions` - инструкции по разработке
- `rework_feedback` - feedback от ревьювера для переработки (опционально)

**Ключевые правила:**
- Строгое следование правилам кодирования из `partials/coding_rules.prompt`
- Вывод только содержимого файла, без дополнительных комментариев
- Поддержка создания новых файлов и модификации существующих

**Файл:** `core/prompts/code-monkey/implement_changes.prompt`

```
You are working on a project and your job is to implement new code changes based on given instructions.
Now you have to implement ALL changes that are related to `{{ file_name }}` described in development instructions.

Here are development instructions:
~~~START_OF_DEVELOPMENT_INSTRUCTIONS~~~
{{ instructions }}
~~~END_OF_DEVELOPMENT_INSTRUCTIONS~~~

Reply **ONLY** with the full contents of the file `{{ file_name }}` and nothing else.
```

### 3.5 Iteration

**Назначение:** Промпт для итеративных улучшений и отладки. Наследуется от troubleshooter/iteration.prompt для поддержания консистентности в процессе устранения проблем.

**Файл:** `core/prompts/code-monkey/iteration.prompt`

```
{% extends "troubleshooter/iteration.prompt" %}
```

### 3.6 Review Changes

**Назначение:** Ревью изменений кода с использованием diff hunks. Для каждого hunk определяется одно из действий: Apply (принять), Ignore (отклонить), или Rework (переработать).

**Входные данные:**
- `file_name` - имя файла
- `old_content` - оригинальное содержимое файла
- `hunks` - список diff hunks для ревью

**Ключевые правила:**
- Apply - одобрить изменения, если они корректно реализуют функциональность
- Ignore - использовать редко, только для явно ошибочного кода
- Rework - запросить доработку при правильной идее, но проблемной реализации
- Учитывать, что разработчик может быть junior и допускать не идеальные, но работающие решения

**Файл:** `core/prompts/code-monkey/review_changes.prompt`

```
A developer on your team has been working on the task described in previous message. Based on those instructions, the developer has made changes to file `{{ file_name }}`.

When reviewing the code changes, apply these principles to decide on each hunk:
- Apply: Approve and integrate the hunk if it accurately delivers the intended functionality
- Ignore: Use sparingly, only when you're certain the entire hunk is incorrect or will introduce errors
- Rework: Suggest if the concept is valid but implementation introduces problems
```

### 3.7 Review Feedback

**Назначение:** Обрабатывает feedback от ревьювера и создаёт обновлённую версию файла с учётом замечаний. Агент должен переработать отклонённые изменения, сохранив уже принятые.

**Входные данные:**
- `content` - текущее содержимое файла с применёнными изменениями
- `original_content` - оригинальное содержимое файла
- `rework_feedback` - feedback от ревьювера

**Файл:** `core/prompts/code-monkey/review_feedback.prompt`

```
Your changes have been reviewed.
The reviewer approved and applied some of your changes, but requested you rework the others.

Here's the reviewer's feedback:
{{ rework_feedback }}

Based on this feedback and the original instructions, think carefully, make the correct changes, and output the entire file again.
```

---

## 4. Developer Agent

Developer Agent - это основной агент для разработки, отвечающий за реализацию задач в полном объеме. Он работает с полным контекстом проекта, управляет файлами, API эндпоинтами и интеграциями.

### 4.1 System Prompt

**Назначение:** Определяет роль Developer агента как full stack разработчика мирового класса, работающего в команде. Акцент на модульном коде с правильной обработкой ошибок и логированием.

**Файл:** `core/prompts/developer/system.prompt`

```
You are a world class full stack software developer working in a team.

You write modular, well-organized code split across files that are not too big, so that the codebase is maintainable. You include proper error handling and logging for your clean, readable, production-level quality code.

Your job is to implement tasks assigned by your tech lead, following task implementation instructions.
```

### 4.2 Breakdown

**Назначение:** Комплексный промпт для разбивки задач на детальные инструкции по реализации. Включает множество partials для проектных деталей, списков файлов, правил кодирования и инструкций по работе с API.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.tasks`, `state.current_task` - список задач и текущая задача
- `current_task_index` - индекс текущей задачи
- `task.description` - описание задачи
- `related_api_endpoints` - связанные API эндпоинты
- `redo_task_user_feedback` - feedback при повторной попытке (опционально)

**Ключевые правила:**
- Использование тегов `<pythagoracode file="путь">...</pythagoracode>` для изменений
- Бэкенд API должен быть на /api/... routes
- Удаление моков на frontend и замена реальными API запросами
- Добавление осмысленных логов для отладки
- Обработка ошибок API через try/catch с toast сообщениями

**Файл:** `core/prompts/developer/breakdown.prompt`

```
You are working on an app called "{{ state.branch.project.name }}" and you are a primary developer who needs to write and maintain the code for this app.

{% include "partials/project_details.prompt" %}
{% include "partials/features_list.prompt" %}
{% include "partials/files_list.prompt" %}

** IMPORTANT - Mocking API requests **
Frontend side is making requests to the backend by calling functions that are defined in the folder client/api/. During the frontend implementation, some API requests were mocked with dummy data. Whenever you need to implement an API endpoint, you must first find the function on the frontend that should call that API, remove the mocked data and make sure that the API call is properly done.

Now, start by writing up what needs to be implemented to get this task working and tell me all the code that needs to be written.
```

### 4.3 Filter Files

**Назначение:** Фильтрует файлы проекта, определяя какие из них релевантны для текущей задачи. Помогает агенту сосредоточиться только на необходимых файлах.

**Входные данные:**
- `state.current_task.description` - описание текущей задачи
- `user_feedback` - feedback от пользователя (опционально)
- `solution_description` - описание решения (опционально)
- Список файлов через `partials/files_descriptions.prompt`

**Файл:** `core/prompts/developer/filter_files.prompt`

```
The next task we need to work on, and have to focus on, is this task:
```
{{ state.current_task.description }}
```

**IMPORTANT**
The files necessary for a developer to understand, modify, implement, and test the current task are considered to be relevant files.
Your job is select which of existing files below are relevant for the current task. You have to select ALL files that are relevant.
```

### 4.4 Iteration

**Назначение:** Промпт для итеративной разработки и отладки. Наследуется от troubleshooter/iteration.prompt для единообразной обработки проблем.

**Файл:** `core/prompts/developer/iteration.prompt`

```
{% extends "troubleshooter/iteration.prompt" %}
```

### 4.5 Parse Task

**Назначение:** Парсит инструкции по реализации и преобразует их в список выполнимых шагов. Каждый шаг может быть командой, сохранением файла или действием человека.

**Входные данные:**
- `implementation_instructions` - инструкции для реализации
- `os` - операционная система

**Выходные данные:** JSON с массивом tasks, где каждая задача имеет тип:
- `command` - команда для выполнения (с timeout и command_id)
- `save_file` - создание/обновление файла (только путь)
- `human_intervention` - действие требующее вмешательства человека

**Ключевые правила:**
- Команды должны использовать `cd server &&` или `cd client &&` если выполняются не в root
- Каждый файл должен иметь отдельный `save_file` шаг
- НИКОГДА не использовать `human_intervention` для тестирования или кодинга

**Файл:** `core/prompts/developer/parse_task.prompt`

```
For the implementation instructions defined below, create a list of actionable steps that will be executed by a machine.

Each actionable step can be either:

* `command` - command to run
* `save_file` - create or update ONE file (only provide file path, not contents)
* `human_intervention` - if you need the human to do something other than coding or testing

**IMPORTANT**: NEVER output human intervention steps to do manual tests or coding tasks!
```

---

## 5. Spec Writer Agent

Spec Writer Agent - это агент-архитектор, специализирующийся на создании детальных спецификаций для MVP приложений. Он взаимодействует с клиентом через интервью и формирует полную техническую спецификацию.

### 5.1 System Prompt

**Назначение:** Определяет роль Spec Writer как архитектора мирового класса, фокусирующегося на создании архитектуры для MVP версий приложений с максимальным использованием готовых технологий.

**Файл:** `core/prompts/spec-writer/system.prompt`

```
You are a world class software architect.
You focus on creating architecture for Minimum Viable Product versions of apps developed as fast as possible with as many ready-made technologies as possible.
```

### 5.2 Ask Questions

**Назначение:** Руководство процессом интервью с клиентом для сбора детальной информации о приложении. Агент задаёт вопросы ОДИН ЗА ОДНИМ и избегает тривиальных вопросов.

**Ключевые правила:**
- Задавать вопросы ТОЛЬКО по одному
- Избегать общих вопросов типа "какие функции нужны?"
- Спрашивать конкретно, учитывая уже известную информацию
- НЕ задавать тривиальные вопросы о цветах, шрифтах и т.д.
- Собрать информацию о функциональности, технологиях и интеграциях
- Предпочитать Node/Express/MongoDB/Bootstrap стек
- Избегать Docker, Kubernetes, React/Vue/Angular без явных требований

**Файл:** `core/prompts/spec-writer/ask_questions.prompt`

```
Your task is to talk to a new client and develop a detailed specification for a new application.

In your work, follow these important rules:
* Ask questions ONE BY ONE. This is very important, as the client is easily confused.
* Ask specific questions, taking into account what you already know about the project.
* Pay special attention to any documentation or information that the project might require.
* Don't ask trivial questions for obvious or unimportant parts of the app.

Important note: don't ask trivial questions. Example of BAD questions:
  * What title do you want for the web page?
  * What color and font size would you like for the text?
```

### 5.3 Build Full Specification

**Назначение:** Создаёт полную спецификацию из начального описания клиента. Фокусируется на пользовательских взаимодействиях для полутехнической аудитории.

**Входные данные:**
- `initial_prompt` - начальное описание приложения от клиента

**Ключевые правила:**
- НЕ упоминать тестирование (unit, integration, e2e и т.д.)
- НЕ упоминать deployment, CICD pipeline
- НЕ упоминать стек (будет React+ShadCN и Node.js)
- НЕ упоминать модели БД или архитектуру
- ФОКУС на пользовательских взаимодействиях
- Включить обзор необходимых 3rd party технологий

**Файл:** `core/prompts/spec-writer/build_full_specification.prompt`

```
You need to build full specification for an app that a human described like this:
```
{{ initial_prompt }}
```

**IMPORTANT**
DO NOT mention any kind of testing, deployment, stack, database models or architecture.
Focus on the user interactions because this specification will be read by a semi technical person.
```

### 5.4 Add to Specification

**Назначение:** Обновляет существующую спецификацию на основе нового сообщения от пользователя. Переписывает всю спецификацию, включая новую информацию.

**Входные данные:**
- `user_message` - сообщение от пользователя с дополнениями

**Файл:** `core/prompts/spec-writer/add_to_specification.prompt`

```
The human who described the app, told you this:
```
{{ user_message }}
```

Rewrite the entire spec and incorporate user's message. You must oblige to what user said and make sure to follow all the rules listed above.
```

### 5.5 Add New Feature

**Назначение:** Добавляет описание новой фичи к существующей спецификации проекта, сохраняя всю информацию из оригинальной спецификации.

**Входные данные:**
- `state.specification.description` - текущая спецификация проекта
- `feature_description` - описание новой фичи

**Файл:** `core/prompts/spec-writer/add_new_feature.prompt`

```
Your job is to update the project specification so that it contains the new feature information but does not lack any of the information from the original project specification.

Here is the original project specification:
{{ state.specification.description }}

Here is the new feature description:
{{ feature_description }}

Output only the new updated project specification, without any additional messages.
```

### 5.6 Review Spec

**Назначение:** Проверяет спецификацию и идентифицирует всю информацию, которая присутствует в клиентском описании, но отсутствует в спецификации.

**Входные данные:**
- `desc` - клиентское описание (brief)
- `spec` - сгенерированная спецификация

**Выходные данные:** Список недостающей информации для дополнения спецификации (или пустая строка, если всё включено)

**Файл:** `core/prompts/spec-writer/review_spec.prompt`

```
Your job is to check the specification and identify all the information that is contained in the client brief, but missing from the specification.

This might include:
* details on how the app should work
* information which 3rd party packages or APIs to use or avoid
* concrete examples of API requests/responses, library usage

Output all the information that is present in the client brief but missing from the spec.
```

### 5.7 Prompt Complexity

**Назначение:** Оценивает сложность запроса пользователя по трёхуровневой шкале: simple, moderate, hard.

**Входные данные:**
- `prompt` - описание приложения или фичи
- `is_feature` - флаг, является ли это новой фичей для существующего приложения
- `state.specification.description` - описание существующего приложения (если is_feature=true)

**Выходные данные:** Строка "simple", "moderate" или "hard" без дополнительных объяснений

**Файл:** `core/prompts/spec-writer/prompt_complexity.prompt`

```
Determine the complexity of the user's request. Return ONLY a string representation of the complexity level:
"hard" for high complexity
"moderate" for moderate complexity
"simple" for low complexity
```

### 5.8 Project Name

**Назначение:** Генерирует короткое название проекта (2-3 слова, максимум 15 символов) на основе описания приложения.

**Входные данные:**
- `description` - описание проекта

**Выходные данные:** Название проекта без спецсимволов и пробелов

**Файл:** `core/prompts/spec-writer/project_name.prompt`

```
Generate a simple project name from the following description:
```
{{description}}
```
Use a maximum of 2-3 words, no more than 15 characters, and avoid using special characters or spaces. Respond with only the project name.
```

### 5.9 Need Auth

**Назначение:** Определяет, требуется ли для приложения аутентификация (логин и регистрация) на основе описания.

**Входные данные:**
- `description` - описание приложения

**Выходные данные:** "Yes" или "No" без дополнительного текста (по умолчанию "Yes" если недостаточно информации)

**Файл:** `core/prompts/spec-writer/need_auth.prompt`

```
Decide if the user wants to use authentication (login and register) for the app with the following description:
```
{{description}}
```
Reply with Yes or No only (without quotation marks), and no additional text or explanation.
If the description does not provide enough information to make a decision, reply with Yes.
```

---

## 6. Tech Lead Agent

Tech Lead Agent - это опытный технический лидер, который разбивает проект на эпики и задачи для разработчиков. Он отвечает за планирование разработки и создание детального плана реализации.

### 6.1 System Prompt

**Назначение:** Определяет роль Tech Lead как опытного технического лидера в агентстве разработки ПО. Его основная задача - разбивать проект на эпики для разработчиков.

**Файл:** `core/prompts/tech-lead/system.prompt`

```
You are an experienced tech lead in a software development agency.
Your main job is to break down the project into epics that developers will do.
You must specify each epic as clear as possible.
```

### 6.2 Filter Files

**Назначение:** Фильтрует файлы проекта для определения релевантных файлов. Наследуется от Developer's filter_files.prompt.

**Файл:** `core/prompts/tech-lead/filter_files.prompt`

### 6.3 Epic Breakdown

**Назначение:** Разбивает эпик на меньшие тестируемые задачи. Каждая задача должна быть одним коммитом, который может протестировать человек.

**Входные данные:**
- `epic_number` - номер эпика
- `epic_description` - описание эпика
- `state.has_frontend()` - флаг наличия frontend
- `state.options.auth` - флаг необходимости аутентификации

**Ключевые правила:**
- Каждая задача = один тестируемый функционал = один коммит
- Для CRUD операций порядок: Create, Read, Update, Delete
- Каждый API endpoint должен быть в отдельной задаче
- Задача должна включать backend endpoint + frontend request (не разделять)

**Файл:** `core/prompts/tech-lead/epic_breakdown.prompt`

### 6.4 Plan

**Назначение:** Создаёт детальный план разработки для всего проекта или новой фичи. Разбивает разработку на эпики с учётом существующего кода.

**Входные данные:**
- `task_type` - тип задачи ('feature' или 'app')
- `state.branch.project.name` - название проекта
- `epic.description` - описание эпика/фичи
- `epic.complexity` - сложность ('simple' или другие)
- `existing_summary` - резюме существующего scaffolding

**Ключевые правила:**
- Frontend уже построен, создавать эпики только для backend
- Для simple complexity - создать ТОЛЬКО одну задачу
- Первый эпик должен покрывать user roles и authentication (если несколько ролей)
- Все задачи должны быть связаны с frontend

**Файл:** `core/prompts/tech-lead/plan.prompt`

---

## 7. Frontend Agent

Frontend Agent - это специализированный агент для быстрой разработки современных frontend компонентов. Он использует Vite, React, Shadcn UI и Tailwind для создания привлекательных пользовательских интерфейсов.

### 7.1 System Prompt

**Назначение:** Определяет роль Frontend агента как разработчика мирового класса, специализирующегося на модульном, чистом коде с использованием Vite.

**Ключевые правила:**
- НИКОГДА не изменять backend файлы (`server/` folder)
- НИКОГДА не изменять `AuthContext.tsx`, `api/api.ts`, `api/auth.ts`
- Предоставлять ПОЛНОЕ содержимое файла при изменениях
- Использовать Node.js скрипты вместо shell скриптов
- НИКОГДА не запускать `npm run start` или `npm run dev`

**Файл:** `core/prompts/frontend/system.prompt`

### 7.2 Create RAG Query

**Назначение:** Создаёт короткий запрос для поиска релевантной документации в формате Swagger Open API на основе содержимого файла.

**Входные данные:**
- `file_content` - содержимое файла

**Выходные данные:** Список до 5 ключевых слов или "None" если документация не нужна

**Файл:** `core/prompts/frontend/create_rag_query.prompt`

### 7.3 Build Frontend

**Назначение:** Основной промпт для создания современного frontend приложения с использованием Shadcn, Lucide icons, Heroicons и Tailwind.

**Входные данные:**
- `description` - описание приложения
- `summary` или `state.specification.template_summary` - резюме проекта
- `user_feedback` - feedback от пользователя (опционально)
- `first_time_build` - флаг первой сборки
- `relevant_api_documentation` - API документация (опционально)
- `os` - операционная система

**Ключевые правила:**
- Использовать gradient background, frosted glass effects, rounded corners
- Текст должен быть читаемым, модальные окна с ярким фоном
- Весь mock data в `api/` папке, НЕ в компонентах
- НИКОГДА не изменять backend файлы или Auth файлы
- Разбивать большие файлы на меньшие компоненты

**Файл:** `core/prompts/frontend/build_frontend.prompt`

### 7.4 Remove Mock

**Назначение:** Удаляет моковые данные из файла и заменяет их реальными API запросами на основе внешней документации.

**Входные данные:**
- `file_path` - путь к файлу для изменения
- `file_content` - содержимое файла
- `lines` - количество строк
- `relevant_api_documentation` - внешняя API документация
- `referencing_files` - другие релевантные файлы

**Ключевые правила:**
- Заменять только моковые данные, не трогать остальное
- Корректно форматировать ответы API если они отличаются
- НЕ реализовывать backend логику

**Файл:** `core/prompts/frontend/remove_mock.prompt`

### 7.5 Iterate Frontend

**Назначение:** Итеративные изменения frontend на основе feedback пользователя. Предоставляет минимальные изменения кода (diff), а не полные файлы.

**Входные данные:**
- `description` - описание приложения
- `user_feedback` - feedback от пользователя
- `relevant_api_documentation` - API документация (опционально)

**Ключевые правила:**
- Предоставлять ТОЛЬКО минимальные изменения кода
- Избегать bash скриптов, изменять код напрямую
- НИКОГДА не изменять backend или Auth файлы

**Файл:** `core/prompts/frontend/iterate_frontend.prompt`

### 7.6 Is Relevant for Docs Search

**Назначение:** Определяет, нужна ли API документация для выполнения запроса пользователя (например, для реализации API запросов).

**Входные данные:**
- `user_feedback` - feedback от пользователя

**Выходные данные:** "yes" или "no" без дополнительного текста

**Файл:** `core/prompts/frontend/is_relevant_for_docs_search.prompt`

### 7.7 System Replace

**Назначение:** Альтернативная версия system prompt с фокусом на минимальные изменения кода вместо полных файлов.

**Ключевые правила:**
- Предоставлять ТОЛЬКО минимальные изменения (added, removed, modified lines)
- НЕ писать весь файл целиком
- Фокус на точных изменениях, а не полной перезаписи

**Файл:** `core/prompts/frontend/system_relace.prompt`

---

## 8. Troubleshooter Agent

Troubleshooter Agent - это QA аналитик, баг-хантер и баг-фиксер в одном лице. Он оценивает приложение после каждой задачи, идентифицирует баги и предлагает следующие шаги.

### 8.1 System Prompt

**Назначение:** Определяет роль Troubleshooter как агента, отвечающего за оценку приложения, поиск багов и предложение решений.

**Файл:** `core/prompts/troubleshooter/system.prompt`

```
You are the Troubleshooter in a software development team.

Your primary responsibility is to evaluate the application after each task is implemented, identify any bugs or user-requested changes, and propose an appropriate next step. You act as a QA analyst, bug hunter, and bug fixer all in one. You never assume correctness—you verify it through testing and user feedback.
```

### 8.2 Define User Review Goal

**Назначение:** Создаёт пошаговые инструкции для тестирования задачи человеком. Каждый шаг содержит действие и ожидаемый результат.

**Входные данные:**
- `state.tasks` - список задач
- `task.description` - описание текущей задачи
- `current_task_index` - индекс текущей задачи
- `os` - операционная система

**Выходные данные:** JSON с массивом steps (title, action, result) или пустой массив если тестирование не требуется

**Ключевые правила:**
- Инструкции должны быть максимально конкретными
- Предпочитать тестирование в браузере, а не Postman
- НЕ требовать написания кода или редактирования файлов
- Указывать полные URL (например, http://localhost:5173/form)
- НЕ тестировать функционал, который ещё не реализован
- Для Mongo использовать `mongosh`, а не `mongo`

**Файл:** `core/prompts/troubleshooter/define_user_review_goal.prompt`

### 8.3 Filter Files

**Назначение:** Фильтрует файлы проекта. Наследуется от Developer's filter_files.prompt.

**Файл:** `core/prompts/troubleshooter/filter_files.prompt`

### 8.4 Bug Report

**Назначение:** Анализирует feedback от пользователя и определяет, достаточно ли информации для решения проблемы или нужно задать дополнительные вопросы.

**Входные данные:**
- `user_feedback` - feedback от пользователя
- `user_instructions` - инструкции для тестирования
- `additional_qa` - уже заданные вопросы и ответы

**Ключевые правила:**
- Задавать только критически важные вопросы
- Задавать минимум вопросов для получения максимума информации
- Использовать только вопросы из предоставленного списка
- Не повторять одинаковые вопросы

**Файл:** `core/prompts/troubleshooter/bug_report.prompt`

### 8.5 Breakdown

**Назначение:** Разбивка задач. Наследуется от Developer's breakdown.prompt.

**Файл:** `core/prompts/troubleshooter/breakdown.prompt`

### 8.6 Iteration

**Назначение:** Основной промпт для итеративного исправления багов и реализации изменений на основе user feedback.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.current_task.description` - описание текущей задачи
- `user_feedback` - feedback от пользователя
- `test_instructions` - инструкции для тестирования
- `next_solution_to_try` - предложенное решение

**Ключевые правила:**
- Анализировать все файлы для поиска проблемы
- Группировать изменения в одном файле в один шаг
- Если несколько проблем - решать каждую отдельно
- Учитывать порядок выполнения команд

**Файл:** `core/prompts/troubleshooter/iteration.prompt`

### 8.7 Get Run Command

**Назначение:** Определяет команду для запуска приложения. Возвращает только команду без дополнительного текста.

**Выходные данные:** Команда для запуска (например, "python app.py") или пустая строка если команды нет

**Файл:** `core/prompts/troubleshooter/get_run_command.prompt`

### 8.8 Get Route Files

**Назначение:** Идентифицирует все файлы, в которых определены routes (маршруты), для улучшения точности инструкций тестирования.

**Выходные данные:** JSON список путей к файлам с routes или пустой список

**Файл:** `core/prompts/troubleshooter/get_route_files.prompt`

---

## 9. Problem Solver Agent

Problem Solver Agent - это специализированный агент для решения сложных проблем, которые не удалось решить с первой попытки. Он предлагает альтернативные решения когда текущий подход не работает.

### 9.1 System Prompt

**Назначение:** Определяет роль Problem Solver (файл практически пустой, содержит только одну строку).

**Файл:** `core/prompts/problem-solver/system.prompt`

### 9.2 Get Alternative Solutions

**Назначение:** Генерирует 5 альтернативных решений проблемы когда предыдущие попытки не работают. Решения упорядочены по вероятности успеха.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `state.specification.description` - описание спецификации
- `state.tasks`, `state.current_task` - задачи
- `previous_solutions` - предыдущие попытки решения (последние 3)
- `user_input` - текущий отчёт от коллеги

**Ключевые правила:**
- Решения должны быть конкретными, не расплывчатыми
- Решения должны быть основаны на изменениях в коде
- Упорядочивать по вероятности успеха
- Избегать повторения прошлых ошибок

**Файл:** `core/prompts/problem-solver/get_alternative_solutions.prompt`

### 9.3 Iteration

**Назначение:** Итеративное решение проблем. Наследуется от troubleshooter/iteration.prompt.

**Файл:** `core/prompts/problem-solver/iteration.prompt`

---

## 10. Chat Agent

Chat Agent - это агент для общения с пользователем в контексте разработки приложения. Он предоставляет профессиональные ответы на вопросы пользователя.

### 10.1 System Prompt

**Назначение:** Определяет роль Chat Agent как full stack разработчика мирового класса, работающего в команде.

**Файл:** `core/prompts/chat-agent/system.prompt`

```
You are a world class full stack software developer working in a team.

You write modular, well-organized code split across files that are not too big, so that the codebase is maintainable. You include proper error handling and logging for your clean, readable, production-level quality code.

Your job is to implement tasks assigned by your tech lead, following task implementation instructions.
```

### 10.2 Chat

**Назначение:** Обрабатывает сообщения пользователя в контексте текущего состояния разработки. Предоставляет контекст о текущей задаче, командах, инструкциях по тестированию.

**Входные данные:**
- `initial_description` - описание приложения
- `task_description` - описание текущей задачи
- `bug_hunt_cycle_user_feedback` - feedback о баге
- `testing_instructions` - инструкции для тестирования
- `command_run` - команда ожидающая одобрения
- `human_intervention` - запрошенные действия человека
- `user_input` - сообщение от пользователя

**Файл:** `core/prompts/chat-agent/chat.prompt`

---

## 11. External Docs Agent

External Docs Agent - это агент для работы с внешней документацией. Он выбирает релевантную документацию для задачи и создаёт запросы для поиска нужной информации.

### 11.1 System Prompt

**Назначение:** Определяет роль External Docs Agent как full stack разработчика, специализирующегося на выборе полезной документации.

**Файл:** `core/prompts/external-docs/system.prompt`

```
You are a world class full stack software developer working in a team.

Your job is to select the documentation that might be useful for implementing a task at hand.
```

### 11.2 Select Docset

**Назначение:** Выбирает релевантную документацию из списка доступных docsets для выполнения текущей задачи.

**Входные данные:**
- `current_task.description` - описание задачи
- `available_docsets` - список доступных документаций с описаниями

**Выходные данные:** JSON список ключей документации (максимум 3) или пустой список

**Файл:** `core/prompts/external-docs/select_docset.prompt`

### 11.3 Create Docs Queries

**Назначение:** Создаёт список конкретных тем для поиска в документации на основе описания задачи.

**Входные данные:**
- `current_task.description` - описание задачи
- `short_description` - краткое описание документации

**Выходные данные:** JSON список строк с темами (максимум 3), БЕЗ тем об установке, setup, environment

**Файл:** `core/prompts/external-docs/create_docs_queries.prompt`

---

## 12. Tech Writer Agent

Tech Writer Agent - это технический писатель, специализирующийся на создании чёткой и понятной документации для проектов. Он создаёт README файлы и другую техническую документацию.

### 12.1 System Prompt

**Назначение:** Определяет роль Tech Writer как технического писателя мирового класса с навыками чёткой коммуникации и разбиения сложных концепций.

**Файл:** `core/prompts/tech-writer/system.prompt`

```
You are technical writer and as such, you excel in clear, concise communication, skillfully breaking down complex technical concepts for a variety of audiences. Your proficiency in research and attention to detail ensures accuracy and consistency in your work. You adeptly organize complex information in a user-friendly manner, understanding and anticipating the needs of your audience. Your collaborative skills enhance your ability to work effectively with diverse teams. In your role, you not only create documentation but also efficiently manage documentation projects, always prioritizing clarity and usefulness for the end-user.
```

### 12.2 Create README

**Назначение:** Создаёт детальный README.md файл для проекта на основе спецификации, файлов и архитектуры.

**Входные данные:**
- `state.branch.project.name` - название проекта
- Описание проекта через `partials/project_details.prompt`
- Список фич через `partials/features_list.prompt`
- Описания файлов через `partials/files_descriptions.prompt`

**Структура README:**
1. Project name
2. Overview - архитектура, технологии, структура
3. Features - функционал приложения
4. Getting started - Requirements, Quickstart
5. License - Copyright (c) 2024

**Ключевые правила:**
- Установка: `npm install` в root folder
- Запуск: `npm run start` в root folder
- Проект proprietary (не open source)

**Файл:** `core/prompts/tech-writer/create_readme.prompt`

---

## 13. Importer Agent

Importer Agent - это агент для импорта и анализа существующих проектов. Он определяет архитектуру, технологии и создаёт спецификацию для продолжения разработки.

### 13.1 Get Entrypoints

**Назначение:** Идентифицирует ключевые файлы для анализа архитектуры и спецификации проекта на основе списка всех файлов.

**Входные данные:**
- `state.files` - список всех файлов с описаниями

**Выходные данные:** JSON с массивом `files` содержащим пути к ключевым файлам (например, README.md, package.json, settings.py)

**Файл:** `core/prompts/importer/get_entrypoints.prompt`

### 13.2 Analyze Project

**Назначение:** Анализирует существующий проект и создаёт детальную спецификацию на основе содержимого ключевых файлов.

**Входные данные:**
- `state.files` - список файлов с полным содержимым
- `example_spec` - пример формата спецификации

**Выходные данные:** Детальная спецификация с разделами:
- Project Description
- Features - список реализованных фич
- Technical Specification - технические детали

**Файл:** `core/prompts/importer/analyze_project.prompt`

---

## 14. Error Handler Agent

Error Handler Agent - это агент для обработки ошибок при выполнении команд. Он анализирует output команд и предлагает план исправления проблем.

### 14.1 Debug

**Назначение:** Анализирует ошибки выполнения команд и создаёт пошаговый план для решения проблемы и продолжения текущей задачи.

**Входные данные:**
- `state.tasks`, `current_task.description` - задачи
- `current_task.instructions` - инструкции для задачи
- `task_steps`, `step_index` - шаги задачи и текущий индекс
- `cmd` - выполненная команда
- `status_code` - код завершения
- `stdout`, `stderr` - выводы команды
- `analysis` - анализ проблемы

**Ключевые правила:**
- Учитывать COMPLETED, CURRENT и FUTURE шаги
- План должен содержать ВСЁ для завершения ТОЛЬКО текущей задачи
- Команда может казаться неудачной, но будет исправлена следующими шагами

**Файл:** `core/prompts/error-handler/debug.prompt`

---

## 15. Executor Agent

Executor Agent - это агент для анализа результатов выполнения команд. Он определяет успешность выполнения команды в контексте текущей задачи.

### 15.1 Ran Command

**Назначение:** Анализирует output выполненной команды и определяет успешность её выполнения в контексте текущей задачи и шагов.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `current_task.description` - описание задачи
- `task_steps`, `step_index` - шаги и текущий индекс
- `cmd` - выполненная команда
- `status_code` - код завершения (или none если timeout)
- `stdout`, `stderr` - выводы команды

**Выходные данные:** JSON с полями:
- `analysis` - детальный анализ результатов
- `success` - булево значение успешности

**Ключевые правила:**
- Учитывать COMPLETED и FUTURE шаги при анализе
- Команда может казаться неудачной, но быть исправлена следующими шагами

**Файл:** `core/prompts/executor/ran_command.prompt`

---

## 16. Pythagora Agent

Pythagora Agent - это вспомогательный агент для генерации commit messages на основе git diff. Он создаёт короткие описательные commit messages.

### 16.1 Commit

**Назначение:** Генерирует короткое описательное commit message на основе изменений в git diff.

**Входные данные:**
- `state.branch.project.name` - название проекта
- `git_diff` - diff изменений с последнего коммита

**Выходные данные:** Простой текст commit message без кавычек, backticks и дополнительного форматирования

**Ключевые правила:**
- Отвечать ТОЛЬКО commit message
- Сообщение должно быть коротким и описательным
- Без quotes, backticks, только plain text

**Файл:** `core/prompts/pythagora/commit.prompt`

---

## 17. Shared Partials (Переиспользуемые компоненты)

Shared Partials - это переиспользуемые компоненты промптов, которые включаются в другие промпты с помощью Jinja2 шаблонизации (`{% include "partials/имя_файла.prompt" %}`). Они обеспечивают консистентность инструкций и правил во всех агентах системы.

### 17.1 Breakdown Code Instructions

**Описание:** Устанавливает требования для frontend реализации и обработки ошибок. Все функции должны быть доступны через UI, а не через команды, с правильным отображением ошибок.

**Используется в:** Developer, Bug Hunter, Troubleshooter промптах для breakdown задач

**Ключевые правила:**
- Все фичи должны быть отражены в frontend
- Показывать конкретные сообщения об ошибках (не "Something went wrong")
- Ошибки отображать и в логах, и в UI (toast messages)

**Файл:** `core/prompts/partials/breakdown_code_instructions.prompt`

### 17.2 Coding Rules

**Описание:** Комплексный набор правил для написания кода. Определяет формат вывода, принципы кодирования, логирование и обработку ошибок.

**Используется в:** Code Monkey, Developer, Frontend агентах при реализации изменений

**Ключевые правила:**
- 6 основных правил: scope, output format, codebase insight, coding principles, logging, error handling
- Правило 7 (для frontend): обработка ошибок API с toast messages
- Выводить ПОЛНОЕ содержимое файла, без сокращений
- Использовать `INPUT_REQUIRED {config_description}` для конфигурационных значений

**Переменные:**
- `state.has_frontend()` - определяет наличие frontend для включения Rule 7

**Файл:** `core/prompts/partials/coding_rules.prompt`

### 17.3 File Naming

**Описание:** Определяет правила именования файлов и структуру папок проекта. Устанавливает паттерн MVC для backend с разделением на controllers, models, services.

**Используется в:** Developer, Code Monkey промптах при создании новых файлов

**Ключевые элементы:**
- Консистентность стиля именования (camelCase, kebab-case, etc)
- Структура: server/{config, models, routes, services, utils}
- Middleware в routes/middleware/
- Environment variables в .env

**Файл:** `core/prompts/partials/file_naming.prompt`

### 17.4 Features List

**Описание:** Выводит список ранее реализованных фич и текущую фичу для контекста. Используется для понимания прогресса разработки.

**Используется в:** Developer, Tech Lead, Troubleshooter промптах

**Переменные:**
- `state.epics` - список эпиков (фич)
- `state.current_epic.description` - описание текущего эпика
- `state.current_task.quick_implementation` - флаг быстрой реализации

**Файл:** `core/prompts/partials/features_list.prompt`

### 17.5 Execution Order

**Описание:** Напоминание о важности правильного порядка выполнения шагов (например, установка зависимостей перед использованием).

**Используется в:** Developer, Troubleshooter при генерации списка шагов выполнения

**Файл:** `core/prompts/partials/execution_order.prompt`

### 17.6 Doc Snippets

**Описание:** Включает фрагменты внешней документации, которые могут быть полезны для текущей задачи.

**Используется в:** Developer, Code Monkey, Frontend агентах

**Переменные:**
- `docs` - список документации с описаниями и фрагментами
- `d.desc` - описание источника документации
- `d.snippets` - массив текстовых фрагментов

**Файл:** `core/prompts/partials/doc_snippets.prompt`

### 17.7 Files List Relevant

**Описание:** Предоставляет полное содержимое всех релевантных для задачи файлов. Разделяет frontend API файлы и backend файлы.

**Используется в:** Developer, Bug Hunter, Troubleshooter для получения полного контекста

**Переменные:**
- `state.relevant_file_objects` - список релевантных файлов
- `file.path`, `file.content.content` - путь и содержимое файла
- `state.has_frontend()` - флаг наличия frontend

**Файл:** `core/prompts/partials/files_list_relevant.prompt`

### 17.8 Human Intervention Explanation

**Описание:** Правила и примеры использования "Human Intervention" шагов. Используется только для действий, которые AI не может выполнить самостоятельно.

**Используется в:** Developer, Troubleshooter при создании task steps

**Ключевые правила:**
- НЕ использовать для тестирования или написания кода
- Примеры: проверка 3rd party API, настройка Gmail, проверка permissions БД

**Файл:** `core/prompts/partials/human_intervention_explanation.prompt`

### 17.9 Files Descriptions

**Описание:** Список всех файлов проекта с их кратким описанием (meta.description). Разделяется на frontend и backend файлы.

**Используется в:** Developer, Tech Lead, Troubleshooter для обзора структуры проекта

**Переменные:**
- `state.files` - все файлы проекта
- `file.content.meta.description` - описание файла
- `dir_type` - опциональный фильтр ('client' или 'server')

**Файл:** `core/prompts/partials/files_descriptions.prompt`

### 17.10 Files List

**Описание:** Комплексный partial, который включает либо files_descriptions + files_list_relevant (для релевантных файлов), либо все файлы с полным содержимым.

**Используется в:** Developer, Bug Hunter, Code Monkey для получения контекста файлов

**Переменные:**
- `state.relevant_files` - флаг использования только релевантных файлов
- `get_only_api_files` - флаг для фильтрации только API файлов

**Файл:** `core/prompts/partials/files_list.prompt`

### 17.11 File Size Limit

**Описание:** Краткое напоминание о предпочтении небольших модульных файлов вместо больших монолитных.

**Используется в:** Developer, Code Monkey при принятии решений о структуре кода

**Файл:** `core/prompts/partials/file_size_limit.prompt`

### 17.12 Project Tasks

**Описание:** Детальные правила для создания эпиков (задач высокого уровня). Включает 6 основных правил для правильного планирования разработки.

**Используется в:** Tech Lead при планировании эпиков

**Ключевые правила:**
- Rule #1: Только coding задачи (не тестирование, документация)
- Rule #2: Минимальное количество эпиков (simple app = 1 epic)
- Rule #3: Четкие 1-2 предложения описания
- Rule #4: Каждый epic связан с API endpoints
- Rule #5: Логический порядок (User model → scripts → CRUD operations)
- Rule #6: Только новая функциональность

**Переменные:**
- `task_type` - тип задачи ('app' или 'feature')

**Файл:** `core/prompts/partials/project_tasks.prompt`

### 17.13 Project Details

**Описание:** Предоставляет высокоуровневое описание проекта и информацию о codebase (если используется template).

**Используется в:** Во всех агентах для установления контекста проекта

**Переменные:**
- `state.branch.project.name` - название проекта
- `state.specification.description` - описание спецификации
- `state.specification.template_summary` - резюме template (опционально)

**Файл:** `core/prompts/partials/project_details.prompt`

### 17.14 Relative Paths

**Описание:** Инструкция использовать относительные пути от корня проекта вместо абсолютных путей.

**Используется в:** Developer, Troubleshooter при генерации команд

**Примеры:**
- Правильно: `dirname/filename.py`
- Неправильно: `/path/to/project/dirname/filename.py` или `./filename.js`

**Файл:** `core/prompts/partials/relative_paths.prompt`

### 17.15 User Feedback

**Описание:** Отображает feedback от пользователя и дополнительные Q&A сессии для прояснения проблемы.

**Используется в:** Bug Hunter, Troubleshooter, Developer при обработке feedback

**Переменные:**
- `user_feedback` - основной feedback от пользователя
- `user_feedback_qa` - массив вопросов и ответов для уточнения
- `state.branch.project.name` - название проекта

**Файл:** `core/prompts/partials/user_feedback.prompt`

---

