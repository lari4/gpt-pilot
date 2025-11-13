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

