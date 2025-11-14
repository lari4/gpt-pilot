# GPT Pilot Agent Pipeline - Quick Reference Guide

## Files to Review

### Core Architecture
- **`core/agents/orchestrator.py`** - Main event loop, agent creation, state management
- **`core/state/state_manager.py`** - Dual-state pattern, file persistence, state transitions
- **`core/agents/base.py`** - BaseAgent class, LLM interface, common agent functionality
- **`core/agents/response.py`** - Response types, agent communication protocol

### Agent Implementations (ordered by typical execution)

**Initialization:**
- `core/agents/wizard.py` - Project template setup
- `core/agents/spec_writer.py` - Requirements gathering and specification

**Architecture:**
- `core/agents/architect.py` - Technology stack selection and architecture design

**Planning:**
- `core/agents/tech_lead.py` - Epic and task breakdown

**Development:**
- `core/agents/developer.py` - Task breakdown into steps
- `core/agents/code_monkey.py` - Individual file code generation
- `core/agents/executor.py` - Command execution

**Testing & Debugging:**
- `core/agents/troubleshooter.py` - Task testing and iteration management
- `core/agents/bug_hunter.py` - Bug investigation and fixing
- `core/agents/problem_solver.py` - Breaking deadlock in iteration loops

**Specialized:**
- `core/agents/human_input.py` - User input requests
- `core/agents/error_handler.py` - Error handling
- `core/agents/technical_writer.py` - Documentation generation
- `core/agents/importer.py` - Project import
- `core/agents/external_docs.py` - External documentation fetch
- `core/agents/frontend.py` - Frontend building
- `core/agents/task_completer.py` - Task completion

### Supporting Systems
- `core/agents/convo.py` - Agent conversation management with Jinja2 templating
- `core/agents/mixins.py` - Reusable agent capabilities (ChatWithBreakdown, RelevantFiles, etc.)
- `core/llm/` - LLM client implementations (OpenAI, Anthropic, Azure, Groq)
- `core/prompts/` - All agent prompts organized by agent type

### Database & State
- `core/db/models/project_state.py` - ProjectState model, TaskStatus, IterationStatus enums
- `core/db/models/project.py` - Project model
- `core/db/models/branch.py` - Branch model for multiple project variants

### UI & CLI
- `core/cli/main.py` - Application entry point and main flow
- `core/ui/` - UI interface and API server

---

## Key Concepts

### Dual-State Pattern
```python
# In StateManager:
current_state  # Read-only, committed to database
next_state     # Working copy agents modify

# Agent modifications:
self.next_state.files.append(...)
self.next_state.steps.append(...)
self.next_state.current_task['status'] = 'reviewed'

# Persist changes:
await self.state_manager.commit()  # Promotes next_state → current_state
```

### Agent Execution
```python
# Orchestrator pattern:
while project_not_complete:
    agent = orchestrator.create_agent(prev_response)
    response = await agent.run()
    
    if response.type == ResponseType.DONE:
        await state_manager.commit()
    elif response.type == ResponseType.ERROR:
        agent = ErrorHandler(...)
    # ... handle other response types
```

### Prompt Injection
```python
# Agents use Jinja2 templates:
convo = AgentConvo(self).template(
    "breakdown",  # Loads core/prompts/developer/breakdown.prompt
    task_description=self.current_state.current_task["description"],
    current_files=self.current_state.files,
    # Custom variables...
)
response = await llm(convo)
```

---

## Main Pipelines at a Glance

### 1. New Project
```
Wizard → SpecWriter → Architect → TechLead → Developer → CodeMonkey → 
Executor → Troubleshooter → [Loop]
```

### 2. Task Development
```
Developer → [CodeMonkey | Executor | HumanInput] per step → 
TechnicalWriter → TaskCompleter → TechLead
```

### 3. Bug Fixing
```
Troubleshooter (user finds bug) → BugHunter (analyze) → 
[Developer + CodeMonkey + Executor] (fix) → Troubleshooter (test) → 
[Loop or ProblemSolver if > 3 iterations]
```

### 4. Feature Addition
```
Troubleshooter (user requests feature) → SpecWriter (update spec) → 
TechLead (new epic/tasks) → [Follow Task Development pipeline]
```

---

## State Hierarchy

```
ProjectState
├─ specification: Specification
│  └─ architecture, dependencies, description
├─ epics: List[Epic]
│  └─ [0]: Frontend Epic
│  └─ [1]: Initial Project Epic
│  └─ [2+]: Feature Epics
├─ tasks: List[Task]
│  └─ Current epic's tasks
├─ steps: List[Step]
│  └─ Current task's breakdown steps
├─ iterations: List[Iteration]
│  └─ Bug fixes for current task
├─ files: List[File]
│  └─ Project source code
├─ knowledge_base: KnowledgeBase
│  ├─ pages: List[str]
│  ├─ apis: List[dict]
│  └─ utility_functions: List[dict]
└─ Various logs
   ├─ llm_requests
   ├─ user_inputs
   └─ exec_logs
```

---

## Response Type Router

| Response Type | Handler | Purpose |
|---|---|---|
| DONE | Commit state & continue | Agent completed task |
| ERROR | ErrorHandler | Agent encountered error |
| INPUT_REQUIRED | HumanInput | Need user to modify code |
| DESCRIBE_FILES | CodeMonkey | Need file analysis |
| IMPORT_PROJECT | Importer | Import external project |
| EXTERNAL_DOCS_REQUIRED | ExternalDocumentation | Fetch API docs |
| UPDATE_SPECIFICATION | SpecWriter | Update spec mid-project |
| CREATE_SPECIFICATION | SpecWriter | Initial spec creation |
| EXIT | Stop loop | Exit application |

---

## Iteration Status Transitions

```
AWAITING_BUG_REPRODUCTION
    ↓ (user provides repro steps)
HUNTING_FOR_BUG (BugHunter analyzing logs)
    ├─ Need logs? → AWAITING_LOGGING (Developer adds logging)
    └─ Problem found? → FIND_SOLUTION (Troubleshooter proposes fix)
        ↓
    IMPLEMENT_SOLUTION (Developer implements)
        ↓
    AWAITING_USER_TEST (User tests fix)
        ↓
    [Success] → DONE
    [Failure] → HUNTING_FOR_BUG (Loop)
    [Loop threshold exceeded] → PROBLEM_SOLVER
```

---

## Task Status Values

```
TODO              # Initial status
IN_PROGRESS       # Being worked on
REVIEWED          # Developer reviewed, ready for docs
DOCUMENTED        # Documentation complete
SKIPPED           # User skipped task
DONE              # Fully complete
```

---

## Key Agent Methods

All agents have these base methods:

```python
async def run() -> AgentResponse:
    """Main entry point, returns response to orchestrator"""

async def send_message(message, extra_info):
    """Send message to user via UI"""

async def ask_question(question, buttons, default, full_screen):
    """Ask user a question, returns UserInput"""

def get_llm(name, stream_output, route):
    """Get configured LLM client with streaming and error handling"""
```

---

## How Agents Exchange Data

### Method 1: State Modifications
```python
# Directly modify next_state in run():
self.next_state.steps.append({
    "type": "save_file",
    "save_file": {"path": "file.js"}
})
```

### Method 2: Prompt Context
```python
# Pass data via template variables:
convo = AgentConvo(self).template(
    "iteration",
    user_feedback=self.current_state.current_iteration["user_feedback"],
    user_feedback_qa=self.current_state.current_iteration["user_feedback_qa"]
)
```

### Method 3: Project Files
```python
# CodeMonkey writes files, other agents read them:
await self.state_manager.save_file(path, content)
# Other agents can read via:
file = await self.state_manager.get_file_by_path(path)
```

### Method 4: Knowledge Base
```python
# Store/retrieve shared knowledge:
self.next_state.knowledge_base.pages = [...]
self.next_state.knowledge_base.apis = [...]
```

---

## Configuration & LLM Setup

Key config files:
- `core/config/constants.py` - Constants and default values
- `core/config/actions.py` - Action message templates
- `core/config/magic_words.py` - Special keywords used in responses
- `example-config.json` - Configuration template

Agent LLM mapping in config:
```python
{
    "Architect": {"model": "claude-opus", "temperature": 0},
    "Developer": {"model": "claude-opus", "temperature": 0},
    "CodeMonkey": {"model": "claude-opus", "temperature": 0},
    # etc.
}
```

---

## Testing & Debugging

Test files:
```
tests/agents/      # Agent-specific tests
tests/state/       # State management tests
tests/llm/         # LLM client tests
tests/llm/prompts/ # Prompt template tests
```

Key test data:
- `data/` - Sample projects and data
- Database models at `core/db/models/` for understanding data structure

---

## Important Constraints & Design Decisions

1. **Node.js First**: Prefers Node.js + Express + MongoDB stack
2. **No Docker/K8s**: Avoided unless explicitly required
3. **Simple Frameworks**: Avoids React/Vue/Angular for basic projects
4. **State Committed Per Agent**: Each agent's changes are committed separately
5. **Async Throughout**: Full async/await pattern
6. **Response Types**: Agent communication via typed responses
7. **Mixin Composition**: Reusable capabilities via mixins
8. **Jinja2 Prompts**: All agent prompts use Jinja2 templating
9. **Database Persistence**: All state changes persisted to database
10. **User in Loop**: Can interrupt, modify, or provide input at any step

---

## How to Trace a Feature

To understand how a feature flows through the system:

1. Find the **triggering event** (user action, response type)
2. Find **which agent** handles it (check Orchestrator.create_agent())
3. Check agent's **run()** method for logic
4. Look for **state modifications** (next_state updates)
5. Check for **LLM calls** (get_llm() usage)
6. Find the **prompt templates** (core/prompts/agent_type/)
7. Track the **response type** returned
8. See what agent Orchestrator creates next

Example: "How does a task get broken down into steps?"
1. Orchestrator detects: no unfinished steps
2. Creates: Developer agent
3. Developer.run() → calls breakdown LLM
4. Uses prompt: core/prompts/developer/breakdown.prompt
5. Modifies: self.next_state.steps (adds breakdown)
6. Returns: AgentResponse.done()
7. Orchestrator: commits state, creates next agent (CodeMonkey or Executor)

