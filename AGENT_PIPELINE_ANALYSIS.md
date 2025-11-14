# GPT Pilot Agent Pipeline Architecture - Comprehensive Analysis

## Overview

GPT Pilot uses a sophisticated multi-agent orchestration system where specialized agents work together in a coordinated pipeline to build software projects. The system is driven by a central **Orchestrator** agent that manages the overall flow, state transitions, and agent sequencing based on project state.

---

## Core Architecture Components

### 1. **Main Orchestrator** (`core/agents/orchestrator.py`)
The orchestrator is the heart of the system. It:
- Controls the main event loop that manages the entire project development lifecycle
- Tracks and commits project state changes to the database
- Determines which agent to invoke based on the current project state
- Handles agent responses and transitions between states
- Manages parallel agent execution (e.g., multiple CodeMonkey instances)
- Supports redo/iteration cycles for bug fixes and refinements

**Key Responsibilities:**
```
Orchestrator Main Loop:
├─ Load/Create Project → Initialize UI
├─ Check Offline Changes → Import or Restore Files
├─ While Project Not Complete:
│  ├─ Update Statistics
│  ├─ Create Next Agent Based on Current State
│  ├─ Execute Agent (single or parallel)
│  ├─ Process Response Type
│  │  ├─ DONE → Commit State & Proceed
│  │  ├─ ERROR → Invoke ErrorHandler
│  │  ├─ INPUT_REQUIRED → Invoke HumanInput
│  │  ├─ EXIT → Exit Loop
│  │  └─ Other Special Types → Invoke Specific Handlers
│  └─ Handle State Commits & File Imports
└─ Cleanup & Exit
```

### 2. **State Management** (`core/state/state_manager.py`)

The StateManager maintains the dual-state pattern:
- **current_state**: Immutable snapshot of the last committed state
- **next_state**: Working state being modified during current agent execution

**State Hierarchies:**
```
ProjectState
├─ Epics (Features) - High-level development goals
│  ├─ Tasks - Actionable work items within epics
│  │  ├─ Steps - Individual code changes or commands
│  │  └─ Iterations - Bug fixes and refinements
│  │     ├─ Status: HUNTING_FOR_BUG, AWAITING_LOGGING, AWAITING_BUG_FIX, etc.
│  │     └─ User Feedback & Solutions
│  └─ Task Status: TODO, IN_PROGRESS, REVIEWED, DOCUMENTED, DONE, SKIPPED
├─ Specification - Project requirements & architecture
├─ Files - Project source code with metadata
├─ Knowledge Base - Pages, APIs, utility functions
└─ Various Logs - LLM requests, user inputs, execution logs
```

**Key Methods:**
- `commit()`: Atomically saves next_state, creates new next_state
- `save_file()`: Persists file changes (both filesystem and database)
- `import_files()`: Detects and imports offline changes
- `restore_files()`: Recovers from database on project load

### 3. **Base Agent Architecture** (`core/agents/base.py`)

All agents inherit from `BaseAgent` providing:

**Standard Interface:**
```python
class BaseAgent:
    async def run() -> AgentResponse
    
    # Properties
    current_state: ProjectState  # Read-only
    next_state: ProjectState     # Write access
    
    # Methods
    async send_message(message, extra_info)
    async ask_question(question, buttons, full_screen)
    get_llm(name, stream_output, route)  # Gets configured LLM client
```

**Agent Lifecycle:**
1. Orchestrator creates agent instance
2. Agent.run() executes (async)
3. Returns AgentResponse with type and optional data
4. Orchestrator handles response type and determines next agent

---

## Agent Types & Roles

### **Initialization Agents**

#### 1. **Wizard** 
- **Purpose**: Initialize project templates (frontend frameworks, API integrations)
- **When Called**: When no epics exist yet
- **Output**: Creates initial project structure, applies templates
- **Returns**: CREATE_SPECIFICATION to invoke SpecWriter

#### 2. **SpecWriter**
- **Purpose**: Gather project requirements and create/update specification
- **When Called**: 
  - Initial project creation (no description)
  - When user requests feature changes (NEW_FEATURE_REQUESTED)
  - When UPDATE_SPECIFICATION response received
- **Actions**:
  - Interviews user for project description
  - Analyzes requirements
  - Generates architecture recommendations
  - Can apply project templates
- **Output**: ProjectSpecification with architecture and dependencies

---

### **Architecture Agents**

#### 3. **Architect**
- **Purpose**: Design project architecture and select technologies
- **When Called**: After spec created, before tech lead planning
- **Process**:
  1. Analyzes project requirements
  2. Evaluates available project templates
  3. Selects appropriate technologies (Node.js, MongoDB, Express for web apps)
  4. Defines system dependencies (Node.js, Python, databases)
  5. Lists package dependencies
  6. Creates folder structure recommendations
- **Constraints**:
  - Prefers Node.js + Express + MongoDB stack
  - Avoids Docker, Kubernetes, React/Vue/Angular unless explicitly required
- **Output**: Architecture object with technology stack

---

### **Planning Agents**

#### 4. **TechLead**
- **Purpose**: Break down project into manageable epics and tasks
- **When Called**: 
  - After architecture designed
  - To start working on new features/epics
  - When there are no unfinished tasks
- **Process**:
  1. Takes architecture and project spec
  2. Creates initial epic for "Building Initial Project"
  3. For each epic, breaks down into numbered tasks
  4. Defines task descriptions with instructions
  5. Identifies related API endpoints
  6. Creates testing instructions
- **Output**: 
  - Epic breakdown (list of tasks)
  - Task details with implementation instructions
  - API endpoint references

---

### **Development Agents**

#### 5. **Developer**
- **Purpose**: Break down tasks into implementation steps
- **When Called**: 
  - When current task has no steps yet
  - When iteration needs logging or bug fixes
  - For utility function implementation
- **Process**:
  1. Analyzes current task description
  2. Identifies required code changes
  3. Creates step-by-step breakdown:
     - `save_file` steps (what files need changes)
     - `command` steps (what commands to run)
     - `human_intervention` steps (manual actions)
     - `utility_function` steps (helper function creation)
  4. Orders steps logically
- **Output**: List of Steps with specific file changes and commands

#### 6. **CodeMonkey**
- **Purpose**: Implement individual code changes (save_file steps)
- **When Called**: For each `save_file` step
- **Can Run in Parallel**: Multiple CodeMonkey instances for multiple files
- **Process**:
  1. Gets file content (new or existing)
  2. Calls LLM to generate implementation
  3. Reviews changes with CodeReview
  4. Iterates on feedback (max 3 attempts)
  5. Saves changes to project
- **Handles**:
  - File creation vs. updates
  - Code diffs and change review
  - Rework based on feedback
- **Output**: Implemented file changes saved to next_state

#### 7. **Executor**
- **Purpose**: Execute shell commands (command steps)
- **When Called**: For each `command` step
- **Process**:
  1. Displays command to user for confirmation
  2. Runs command in project directory
  3. Captures stdout/stderr output
  4. Analyzes result (success or error)
  5. Updates action status
- **Output**: Command execution result, passes/fails task step

---

### **Testing & Debugging Agents**

#### 8. **Troubleshooter**
- **Purpose**: Manage task testing and iteration cycles
- **When Called**: 
  - After all steps for a task completed (review phase)
  - When user tests app and finds issues
- **Process**:
  1. Asks user for run/test command
  2. Provides testing instructions
  3. Gets user feedback on test results
  4. If successful → marks task as complete
  5. If bug found → creates iteration
  6. If in loop → escalates to ProblemSolver
- **Status Transitions**:
  - AWAITING_LOGGING (need to add debug logs)
  - AWAITING_BUG_REPRODUCTION (reproduce issue)
  - FIND_SOLUTION (analyze and propose fix)
  - IMPLEMENT_SOLUTION (code the fix)
- **Output**: Task completion or iteration creation

#### 9. **BugHunter**
- **Purpose**: Systematic bug investigation and fixing
- **When Called**: When iteration status is HUNTING_FOR_BUG
- **Process**:
  1. Analyzes application logs/output
  2. Asks user to reproduce bug
  3. Identifies problem pattern
  4. Proposes debugging steps or additional logging
  5. Coordinates with Developer to add logs/fixes
  6. Verifies fixes with user testing
- **Key Responsibilities**:
  - Log analysis and interpretation
  - Test instruction generation
  - User feedback collection
  - Loop detection (excessive iterations)
- **Output**: Either identifies solution or escalates to ProblemSolver

#### 10. **ProblemSolver**
- **Purpose**: Break deadlock when agents are stuck in iteration loops
- **When Called**: When LOOP_THRESHOLD (3 iterations) exceeded
- **Process**:
  1. Analyzes all previous iteration attempts
  2. Identifies patterns and problems
  3. Generates alternative solutions
  4. Prioritizes different approaches
  5. Recommends next solution to try
- **Output**: Alternative implementation approach or escalation to pair programming

---

### **Specialized Agents**

#### 11. **HumanInput**
- **Purpose**: Request user modifications to generated code
- **When Called**: 
  - When code has `INPUT_REQUIRED` markers (.env files)
  - When files need user input before proceeding
- **Process**:
  1. Identifies lines with INPUT_REQUIRED
  2. Asks user to provide missing values
  3. Re-imports modified files
  4. Validates changes
- **Output**: Updated file content

#### 12. **ErrorHandler**
- **Purpose**: Handle agent failures and errors
- **When Called**: When previous agent returns ERROR response
- **Process**:
  1. Analyzes error message
  2. Provides context to user
  3. May retry previous agent or suggest alternatives
- **Output**: Retry or exit decision

#### 13. **TechnicalWriter**
- **Purpose**: Create and maintain documentation
- **When Called**: 
  - After task review (REVIEWED status)
  - For README creation steps
- **Actions**:
  - Analyzes implemented code
  - Generates documentation
  - Updates README
- **Output**: Documentation files

#### 14. **Importer**
- **Purpose**: Import existing projects/code
- **When Called**: When IMPORT_PROJECT response received
- **Process**:
  1. Scans project directory
  2. Identifies project structure
  3. Imports files into database
  4. Analyzes code patterns
- **Output**: Project structure in next_state

#### 15. **ExternalDocumentation**
- **Purpose**: Fetch and integrate external API documentation
- **When Called**: When EXTERNAL_DOCS_REQUIRED response received
- **Process**:
  1. Fetches documentation (OpenAPI, Swagger, etc.)
  2. Parses API structure
  3. Integrates into knowledge base
- **Output**: API documentation in knowledge base

#### 16. **Frontend**
- **Purpose**: Build frontend using Vite React or similar
- **When Called**: When current epic source is "frontend"
- **Process**:
  1. Sets up frontend build tools
  2. Applies frontend template
  3. Runs development/build cycles
  4. Handles frontend-specific debugging
- **Output**: Built frontend code

#### 17. **TaskCompleter**
- **Purpose**: Mark tasks as complete and prepare for next
- **When Called**: After DOCUMENTED or SKIPPED status
- **Process**:
  1. Finalizes task metadata
  2. Marks task as done
  3. Updates epic progress
  4. Prepares for next task
- **Output**: Completed task status

---

## Pipeline Sequences

### **Sequence 1: New Project Initialization**
```
User starts new project
    ↓
Wizard (initialize template)
    ↓
SpecWriter (define requirements)
    ↓
Architect (design architecture)
    ↓
TechLead (create initial epic & tasks)
    ↓
Developer (break down first task)
    ↓
CodeMonkey (implement files in parallel)
    ↓
Executor (run commands)
    ↓
Troubleshooter (test & verify)
    ↓
[Loop back to Developer for next steps OR move to next task]
```

### **Sequence 2: Task Development Iteration**
```
Current Task
    ↓
Developer (create steps breakdown)
    ↓
[For each step]:
├─ CodeMonkey (if save_file step)
├─ Executor (if command step)
└─ HumanInput (if human_intervention step)
    ↓
All Steps Done
    ↓
TechnicalWriter (update docs if needed)
    ↓
TaskCompleter (mark task done)
    ↓
TechLead (plan next task/epic)
```

### **Sequence 3: Bug Detection & Fixing**
```
Troubleshooter (ask user to test)
    ↓
User Reports Bug
    ↓
Iteration Created [status: HUNTING_FOR_BUG]
    ↓
BugHunter (analyze logs)
    ↓
[Decision Point]:
├─ Need Logs? → Developer (add logging) → Executor (run with logs)
├─ Need Fix? → Developer (implement fix) → CodeMonkey (code changes)
└─ Problem Identified? → Troubleshooter (propose solution)
    ↓
User Tests Again
    ↓
[Loop until resolved or threshold exceeded]
    ↓
[If loop detected]:
    ↓
ProblemSolver (analyze alternatives)
    ↓
[Try different approach]
    ↓
[If still stuck]:
    ↓
Pair Programming Mode (user takes control)
```

### **Sequence 4: Feature Addition**
```
User Requests New Feature (in Troubleshooter)
    ↓
Iteration Created [status: NEW_FEATURE_REQUESTED]
    ↓
SpecWriter (update specification)
    ↓
TechLead (create new epic & tasks)
    ↓
[Follow Task Development Iteration sequence]
```

---

## Data Flow Between Agents

### **State Transitions**

Each agent can modify the next_state in specific ways:

**Developer** modifies:
- `next_state.steps` - adds breakdown steps
- `next_state.current_task` - updates task status

**CodeMonkey** modifies:
- `next_state.files` - saves/updates code files
- `next_state.action` - records what was done

**Executor** modifies:
- `next_state.run_command` - records command execution
- `next_state.action` - records command result

**Troubleshooter** modifies:
- `next_state.iterations` - creates/updates iteration status
- `next_state.current_task.test_instructions` - stores testing info

**BugHunter** modifies:
- `next_state.current_iteration` - updates iteration details
- `next_state.current_iteration.status` - changes iteration state

### **Information Passed in Prompts**

Agents use Jinja2 templating to inject context:

```
Template Variables Available:
├─ state (current_state object)
│  ├─ specification (requirements, architecture)
│  ├─ current_task (task description, instructions)
│  ├─ current_step (step details)
│  ├─ current_epic (feature details)
│  ├─ files (all project files with content)
│  ├─ current_iteration (bug details, user feedback)
│  └─ knowledge_base (pages, APIs, utility functions)
├─ os (operating system: Windows, macOS, Linux)
├─ Custom template variables (passed by agent)
│  ├─ file_name, file_content (for CodeMonkey)
│  ├─ user_feedback (for BugHunter)
│  ├─ task description (for Developer)
│  └─ etc.
└─ Partial templates (reusable prompt components)
   ├─ relevant_files_list
   ├─ important_files
   ├─ test_instructions
   └─ etc.
```

---

## Response Types & Transitions

```python
class ResponseType(Enum):
    DONE = "done"                              # Agent finished, continue
    ERROR = "error"                            # Error occurred
    CANCEL = "cancel"                          # User cancelled
    EXIT = "exit"                              # Exit application
    DESCRIBE_FILES = "describe-files"          # Need file analysis
    INPUT_REQUIRED = "input-required"          # User must provide input
    IMPORT_PROJECT = "import-project"          # Import external project
    EXTERNAL_DOCS_REQUIRED = "external-docs"   # Fetch external documentation
    UPDATE_SPECIFICATION = "update-specification" # Update spec during iteration
    CREATE_SPECIFICATION = "create-specification" # Initial spec creation
```

**Response Flow:**
```
Agent Returns Response
    ↓
Orchestrator.create_agent(response)
    ↓
[Decision based on ResponseType]:
├─ DONE → commit state & continue loop
├─ ERROR → create ErrorHandler
├─ INPUT_REQUIRED → create HumanInput
├─ DESCRIBE_FILES → create CodeMonkey
├─ IMPORT_PROJECT → create Importer
├─ EXTERNAL_DOCS_REQUIRED → create ExternalDocumentation
├─ UPDATE_SPECIFICATION → create SpecWriter
├─ EXIT → exit loop
└─ Other → handle specially
    ↓
Create New Agent & Continue
```

---

## Prompt System

### **Prompt Organization**
```
core/prompts/
├─ architect/
│  ├─ system.prompt (role definition)
│  ├─ select_templates.prompt
│  ├─ technologies.prompt
│  └─ configure_template.prompt
├─ developer/
│  ├─ system.prompt
│  ├─ breakdown.prompt (create steps)
│  ├─ parse_task.prompt
│  └─ iteration.prompt (bug fixes)
├─ code-monkey/
│  ├─ system.prompt
│  ├─ implement_changes.prompt
│  └─ review_feedback.prompt
├─ bug-hunter/
│  ├─ system.prompt
│  ├─ get_bug_reproduction_instructions.prompt
│  └─ bug_found_or_add_logs.prompt
├─ troubleshooter/
│  ├─ system.prompt
│  ├─ get_user_instructions.prompt
│  └─ iteration.prompt
├─ tech-lead/
│  ├─ system.prompt
│  ├─ plan_epic.prompt
│  └─ ask_for_new_feature.prompt
├─ partials/ (reusable components)
│  ├─ relevant_files_list
│  ├─ important_files
│  ├─ test_instructions
│  └─ etc.
└─ spec-writer/
   ├─ system.prompt
   └─ initialize_spec.prompt
```

### **Template Injection**
```python
# Agents use AgentConvo class
convo = AgentConvo(self).template(
    "template_name",
    file_name="path/to/file.js",
    file_content="...",
    instructions="...",
    # etc. - custom variables
)

# Templates are rendered with Jinja2
# Available in all templates: state, os, and custom variables
```

---

## Key Design Patterns

### 1. **Dual-State Pattern**
- `current_state`: Immutable, committed to DB
- `next_state`: Working copy, changes here
- `commit()`: Atomically promotes next_state → current_state

### 2. **Conversation-Based LLM Interface**
- Each agent builds conversation history (AgentConvo)
- Prompts injected as user messages
- LLM responses accumulated in conversation
- Supports multi-turn interactions and refinements

### 3. **Response-Driven Flow**
- Agent returns typed response with optional data
- Orchestrator makes routing decisions based on type
- Enables flexible error handling and user input

### 4. **Mixin-Based Agent Composition**
```python
# Agents composed of reusable capabilities
class Developer(ChatWithBreakdownMixin, RelevantFilesMixin, BaseAgent):
    # Combines:
    # - ChatWithBreakdownMixin (chat + breakdown refinement)
    # - RelevantFilesMixin (file selection)
    # - BaseAgent (core functionality)
```

### 5. **Prompt System**
- File-based Jinja2 templates per agent
- Reusable "partial" components
- Context injection via template variables
- JSON schema enforcement for structured responses

### 6. **Parallel Execution**
- Multiple agents can run concurrently
- Currently supports CodeMonkey parallelization
- `asyncio.gather()` for concurrent execution
- Responses merged by `handle_parallel_responses()`

---

## Key Agent Responsibilities Summary

| Agent | Input | Output | Next Agent Typically |
|-------|-------|--------|----------------------|
| Wizard | None | Template init | SpecWriter |
| SpecWriter | User description | Specification | Architect |
| Architect | Specification | Architecture | TechLead |
| TechLead | Architecture | Epic + Tasks | Developer |
| Developer | Task | Steps | CodeMonkey/Executor |
| CodeMonkey | Step (file) | Code changes | Executor |
| Executor | Step (command) | Command result | Developer/Troubleshooter |
| Troubleshooter | All steps done | Test feedback | BugHunter/TaskCompleter |
| BugHunter | Bug reported | Debug steps | Developer/Troubleshooter |
| ProblemSolver | Loop detected | Alternative approach | Developer |
| TechnicalWriter | Reviewed task | Documentation | TaskCompleter |
| TaskCompleter | Done task | Task marked done | TechLead |

---

## Special Considerations

### **Knowledge Base Management**
- Tracks implemented pages and APIs
- Updates after file implementations
- Used by agents for context
- Helps frontend identify backend compatibility

### **Iteration Management**
- Tracks bug fixes separately from initial development
- Maintains history of user feedback
- Enables alternative solution tracking
- Detects loops to escalate to problem-solving

### **File Management**
- Dual track: database and filesystem
- Files can be modified offline
- Auto-detect and import changes
- Support for file metadata (descriptions, references)

### **Error Recovery**
- Exceptions caught at orchestrator level
- Graceful degradation with user notification
- Rollback on unrecoverable errors
- Retry mechanisms for transient failures

