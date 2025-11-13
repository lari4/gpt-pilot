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

