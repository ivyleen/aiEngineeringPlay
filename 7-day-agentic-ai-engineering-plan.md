# 7-Day Agentic AI Engineering Sprint

**Repository:** `aiEngineeringPlay`\
**Development environment:** VS Code + GitHub Copilot\
**Language:** Python\
**Time budget:** 6 hours per day\
**Goal:** Build practical foundations for two enterprise
software-engineering agents:

1.  **Jira-to-Jenkins workflow agent:** clarifies a ticket, plans work,
    changes code, runs tests, evaluates the result, and delivers through
    Git and Jenkins with appropriate approvals.
2.  **PR review agent:** analyses code changes and produces specific,
    evidence-based findings.

This is a learn-by-building sprint. Aim for roughly **2 hours of study
and 4 hours of hands-on work each day**. Do not try to finish every
course or watch every minute of a long video.

------------------------------------------------------------------------

# 0. Development setup

## VS Code and Copilot workflow

Use VS Code as the main development environment and GitHub Copilot as
your coding assistant.

Use Copilot for: - Explaining unfamiliar code and concepts. - Suggesting
implementation approaches. - Generating first drafts of small functions
and tests. - Refactoring and debugging. - Explaining errors and test
failures.

You remain responsible for: - Choosing the architecture. - Reviewing
generated code. - Checking security and permissions. - Running tests and
verifying actual results. - Understanding every component before relying
on it.

**Do not accept generated code blindly.** Ask Copilot to explain
non-obvious decisions, inspect the diff, and run tests.

## Repository structure

Create or use the repository named exactly:

``` text
aiEngineeringPlay/
├── day-01-agent-fundamentals/
├── day-02-mcp/
├── day-03-langgraph/
├── day-04-state-and-memory/
├── day-05-pr-review-agent/
├── day-06-coding-agent/
├── day-07-integration/
├── docs/
├── tests/
├── .github/
│   └── copilot-instructions.md
├── .gitignore
└── README.md
```

You can adjust this structure as the project grows, but keep each day's
experiments easy to find.

## Initial setup checklist

-   [ ] Open `aiEngineeringPlay` in VS Code.
-   [ ] Confirm Git works in the VS Code terminal.
-   [ ] Create and activate a Python virtual environment.
-   [ ] Add `.venv/`, `.env`, cache files and generated artifacts to
    `.gitignore`.
-   [ ] Create a `README.md` describing the learning project.
-   [ ] Create `.github/copilot-instructions.md`.
-   [ ] Store API keys in environment variables or a local `.env` file;
    never commit secrets.
-   [ ] Choose OpenAI or Anthropic as the first model provider. Keep
    provider-specific code isolated where practical.
-   [ ] Use mock Jira and Jenkins data if you do not have access to real
    services.

Suggested initial stack:

  Concern               Starting choice
  --------------------- ------------------------------------------
  Language              Python
  IDE                   VS Code
  Coding assistant      GitHub Copilot
  LLM                   OpenAI or Anthropic
  Agent orchestration   LangGraph
  Tool integration      Python functions first, then MCP
  API/backend           FastAPI when needed
  Workflow state        LangGraph checkpointer; PostgreSQL later
  Git                   Git CLI and/or GitHub API
  Jira                  Jira REST API or mock data
  CI                    Jenkins API or mock endpoint
  Tests                 pytest
  Retrieval later       Qdrant plus an embedding model

## Suggested Copilot repository instructions

Put a short version of these rules in `.github/copilot-instructions.md`:

``` markdown
# Project guidance

- This repository is a learning project for enterprise agentic software engineering.
- Use Python 3, type hints and small, testable modules.
- Prefer clear code over clever abstractions.
- Add pytest tests for meaningful behaviour.
- Never hardcode API keys, passwords or tokens.
- Read and validate tool inputs; restrict filesystem access to the designated workspace.
- Do not run destructive shell or Git commands without explicit approval.
- Treat model output as untrusted input and validate it before acting.
- Do not claim tests passed unless actual test output confirms it.
- Require approval for external or consequential actions such as pushing changes,
  updating Jira workflow state or triggering a real Jenkins job.
- Explain significant architectural choices and mention relevant limitations.
```

------------------------------------------------------------------------

# Day 1 --- Agent fundamentals and tool calling

**Objective:** Understand the agent loop and build a small agent that
can inspect a local repository.

## Watch / study

-   [ ] Watch selected introductory sections of [freeCodeCamp ---
    Agentic AI: Complete Course for
    Beginners](https://www.youtube.com/watch?v=Zy7EXDONlTY).
-   [ ] Prioritise these timestamps:
    -   00:08-00:41: Evolution from LLMs to agentic AI
    -   00:41-01:33: Agent characteristics and components
    -   01:33-02:06: Asynchronous Python
    -   02:06-03:27: Pydantic and structured data
-   [ ] Focus on LLMs versus agents, agent components, structured data,
    tool calling and the first single-agent example.
-   [ ] Study the difference between a model response, a tool call, a
    tool result and the model's next decision.
-   [ ] Read the official tool/function-calling documentation for your
    chosen model provider.

Do not try to complete the entire long video today. Use the relevant
introductory sections; chapter labels and timestamps can change.

## Build in `day-01-agent-fundamentals/`

-   [ ] Create a Python application that calls an LLM.
-   [ ] Give it a system instruction: it is a repository-inspection
    assistant and must not modify files.
-   [ ] Implement `list_files(path)` with safe path restrictions.
-   [ ] Implement `read_file(path)` with safe path restrictions.
-   [ ] Expose these functions as tools to the model.
-   [ ] Ask the agent to inspect a small repository and explain its
    structure.
-   [ ] Log each tool call, arguments and result.

## Use Copilot deliberately

Try prompts such as: - "Explain how tool calling works in this example
before changing anything." - "Suggest a minimal implementation of a
read-only file-listing tool. Include path validation." - "Write pytest
tests for valid paths, missing files and paths outside the allowed
workspace." - "Review this diff for security problems. Do not modify the
code."

## Test

-   [ ] Ask it to find a named file.
-   [ ] Ask it to summarise a source file.
-   [ ] Try a path outside the permitted repository and confirm it is
    rejected.
-   [ ] Confirm the agent cannot modify files.

**Deliverable:** A working, read-only Python repository-inspection
agent.

**Explain it back:** What makes this an agent rather than a normal
chatbot? Who executes a tool call? Why should tools validate their
arguments?

------------------------------------------------------------------------

# Day 2 --- Tool integration and MCP

**Objective:** Understand how agents connect to external systems and
expose safe tools through MCP.

## Watch / study

-   [ ] Continue the relevant tool-calling and multi-agent sections of
    the [freeCodeCamp Agentic AI
    course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
-   [ ] Prioritise these timestamps:
    -   03:27-04:49: Building a single agent
    -   04:49-06:30: Building a multi-agent system
-   [ ] Start [IBM --- Build AI Agents using MCP on
    Coursera](https://www.coursera.org/learn/build-ai-agents-using-mcp).
-   [ ] Complete the first module, *Getting Started with MCP*, including
    the MCP architecture, clients, servers, transports and Python labs.
-   [ ] Study MCP concepts: host, client, server, tools, resources,
    prompts and transports.
-   [ ] Understand that MCP standardises an integration interface; it
    does not decide the overall agent workflow.

## Build in `day-02-mcp/`

-   [ ] Create a small MCP server in Python using the official MCP SDK.
-   [ ] Expose a read-only `get_ticket(ticket_id)` tool using mock Jira
    data.
-   [ ] Expose a read-only `get_git_status(repo_path)` tool.
-   [ ] Connect an MCP client or compatible agent application to the
    server.
-   [ ] Have the agent retrieve a ticket and inspect repository status.
-   [ ] Add input validation and clear error responses.

## Test

-   [ ] Request a valid ticket.
-   [ ] Request an unknown ticket.
-   [ ] Try an invalid repository path.
-   [ ] Confirm tools only perform the actions their descriptions
    promise.

**Deliverable:** An agent that accesses mock Jira and Git information
through MCP tools.

**Explain it back:** What problem does MCP solve? How is MCP different
from LangGraph? When might a direct REST API integration be preferable?

------------------------------------------------------------------------

# Day 3 --- LangGraph and workflow orchestration

**Objective:** Build a workflow with explicit steps, branching and
shared state.

## Watch / study

-   [ ] Study the LangGraph sections of the [freeCodeCamp Agentic AI
    course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
-   [ ] Prioritise these timestamps:
    -   06:30-07:44: Why LangGraph?
    -   07:44-08:29: Core components
    -   08:29-09:19: Sequential workflows
    -   09:19-10:15: Parallel workflows
    -   10:15-11:06: Conditional workflows
    -   11:06-11:35: Iterative workflows
-   [ ] Work through relevant beginner material in [LangChain Academy
    --- Introduction to
    LangGraph](https://academy.langchain.com/courses/intro-to-langgraph).
-   [ ] Focus on state, nodes, edges, conditional routing, loops and
    checkpoints.
-   [ ] Understand the difference between a fixed workflow and an agent
    choosing tools within a workflow.

## Build in `day-03-langgraph/`

Create a ticket-analysis workflow:

``` text
Read ticket
    |
Analyse requirements
    |
Are requirements clear?
    |-- No --> Prepare clarification questions
    |
    |-- Yes --> Create implementation plan
                    |
               Request approval
```

-   [ ] Define typed workflow state containing ticket ID, ticket text,
    requirements, clarification questions, plan and approval status.
-   [ ] Implement each step as a node.
-   [ ] Add conditional routing for unclear versus clear requirements.
-   [ ] Add a human approval step before proceeding.
-   [ ] Keep workflow logic separate from LLM prompts.

## Test

-   [ ] Run a ticket with clear acceptance criteria.
-   [ ] Run an ambiguous ticket.
-   [ ] Confirm the ambiguous ticket takes the clarification path.
-   [ ] Confirm no implementation step runs before approval.

**Deliverable:** A LangGraph ticket-planning workflow with conditional
routing and an approval checkpoint.

**Explain it back:** What is workflow state? What is a node? What is a
conditional edge? Why not put the whole process into one enormous agent
prompt?

------------------------------------------------------------------------

# Day 4 --- Persistence, memory and human approval

**Objective:** Make the workflow resumable and safer for real
engineering operations.

## Watch / study

-   [ ] Study LangGraph checkpointing and persistence in [LangChain
    Academy --- Introduction to
    LangGraph](https://academy.langchain.com/courses/intro-to-langgraph).
-   [ ] Prioritise these timestamps from the freeCodeCamp course:
    -   12:43-13:51: Persistence
    -   14:10-15:16: Threading and permanent memory
    -   15:16-15:40: Monitoring with LangSmith
    -   17:50-18:48: Human-in-the-loop
-   [ ] Study interrupts and human-in-the-loop workflows in the
    [LangGraph
    documentation](https://docs.langchain.com/oss/python/langgraph/interrupts).
-   [ ] Review relevant persistence material in the [freeCodeCamp
    Agentic AI course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
-   [ ] Distinguish workflow state from long-term knowledge retrieval
    (RAG comes later).

## Build in `day-04-state-and-memory/`

-   [ ] Add a checkpointer to the ticket workflow.
-   [ ] Give each workflow run a stable thread/session identifier.
-   [ ] Pause when clarification or approval is needed.
-   [ ] Resume the same workflow after the human responds.
-   [ ] Store the approved plan and approval decision in state.
-   [ ] Add an audit trail for decisions and tool calls.
-   [ ] Make retries safe: avoid duplicate tickets, comments or
    branches.

## Test

-   [ ] Stop a workflow at an approval checkpoint.
-   [ ] Restart the application and resume the workflow.
-   [ ] Confirm previous state is restored.
-   [ ] Reject an approval and verify execution does not continue.
-   [ ] Simulate a repeated request and check for duplicate side
    effects.

**Deliverable:** A ticket workflow that can pause, persist and resume
safely.

**Explain it back:** What is the difference between state and memory?
Why do long-running workflows need checkpoints? Which actions should
require human approval?

------------------------------------------------------------------------

# Day 5 --- Build the PR review agent

**Objective:** Build a first PR-review system that reports specific,
verifiable findings.

## Watch / study

-   [ ] Watch [freeCodeCamp --- System Design for AI Agents: Building a
    Multi-Agent PR
    Reviewer](https://www.youtube.com/watch?v=iqRcGCah0Kw).
-   [ ] Prioritise these timestamps:
    -   00:06-00:33: System design and failure modes
    -   00:42-00:54: Reviewer mindsets
    -   00:54-01:17: Parallel review agents and memory
    -   01:38-02:03: Orchestration and implementation
-   [ ] Focus on review dimensions, parallel reviewers, orchestration,
    false positives and validation.
-   [ ] Study how to retrieve a pull-request diff and relevant
    surrounding code using Git locally or your Git hosting provider's
    API.
-   [ ] Review structured outputs from your chosen LLM provider.

## Build in `day-05-pr-review-agent/`

Start with a local Git diff rather than a production webhook.

-   [ ] Read a diff from a test repository.
-   [ ] Create focused reviewers for correctness, security,
    maintainability and test coverage.
-   [ ] Give each reviewer a narrow task and structured output schema.
-   [ ] Consolidate duplicate findings.
-   [ ] Validate that each finding refers to changed code and has
    supporting evidence.
-   [ ] Include severity, file, line or diff location, explanation and
    suggested fix.
-   [ ] Save the review result as JSON or Markdown.

Example finding:

``` json
{
  "category": "correctness",
  "severity": "high",
  "file": "src/payment.py",
  "line": 42,
  "title": "Retry may duplicate a payment",
  "evidence": "The retry path can repeat the charge without an idempotency check.",
  "suggestion": "Use the payment provider's idempotency key."
}
```

## Test

-   [ ] Create a small diff with a known bug.
-   [ ] Create a diff with no meaningful issue.
-   [ ] Check whether the reviewer identifies the real bug.
-   [ ] Check whether it invents issues or reports unchanged lines.
-   [ ] Measure useful findings and false positives.

**Deliverable:** A local PR-review prototype that returns structured,
evidence-based findings.

**Explain it back:** Why use specialised reviewers? Why must findings be
checked against the actual diff? Why is a plausible-sounding review not
necessarily correct?

------------------------------------------------------------------------

# Day 6 --- Coding agent, Git and Jenkins

**Objective:** Extend the ticket workflow so it can implement a small
task and verify the result.

## Watch / study

-   [ ] Read the [OpenHands
    introduction](https://docs.openhands.dev/overview/introduction).
-   [ ] Prioritise these timestamps from the freeCodeCamp course:
    -   15:40-16:54: Integrating tools
    -   18:48-19:52: CI/CD and Docker deployment
-   [ ] Study how a coding agent uses a workspace, terminal, files and
    tools.
-   [ ] Review relevant CI/CD and deployment sections of the
    [freeCodeCamp Agentic AI
    course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
-   [ ] Review the Git operations and Jenkins API available in your
    environment.

## Build in `day-06-coding-agent/`

Implement a controlled local workflow:

``` text
Approved plan
    |
Create branch
    |
Inspect and modify files
    |
Run tests
    |
Evaluate against acceptance criteria
    |
Pass?
  |-- No --> Report failure / request another attempt
  |
  |-- Yes --> Request delivery approval
                  |
              Commit and push
                  |
              Trigger Jenkins
                  |
              Check build result
                  |
              Update ticket
```

-   [ ] Restrict the coding agent to a dedicated workspace.
-   [ ] Allow it to read and modify files only within that workspace.
-   [ ] Give it controlled test and build tools.
-   [ ] Capture command output and exit codes.
-   [ ] Evaluate changes against ticket acceptance criteria.
-   [ ] Require approval before push and external side effects.
-   [ ] Use a mock Jenkins endpoint if a real Jenkins environment is
    unavailable.
-   [ ] Record commit SHA and build ID in workflow state.

## Test

-   [ ] Run a simple ticket that changes one small function.
-   [ ] Deliberately introduce a failing test.
-   [ ] Confirm the agent detects the failure.
-   [ ] Confirm it cannot write outside its workspace.
-   [ ] Confirm a failed evaluation prevents delivery.
-   [ ] Simulate a Jenkins failure and capture the result.

**Deliverable:** A controlled coding agent that implements and tests a
small ticket, with Git and Jenkins delivery simulated or integrated.

**Explain it back:** How do you constrain an agent's access to a
repository? Why should test results come from actual command execution?
How do you prevent duplicate pushes or Jenkins builds?

------------------------------------------------------------------------

# Day 7 --- Integration, reliability and RAG introduction

**Objective:** Bring the components together, test failure handling and
understand where retrieval-augmented generation fits.

## Watch / study

-   [ ] Revisit the PR-review architecture video, especially
    orchestration and reliability sections.
-   [ ] Prioritise these timestamps:
    -   00:19-00:42: Reliability engineering and failure modes
    -   00:54-01:17: Multi-agent orchestration
    -   02:03 onwards: Verification and implementation milestones
-   [ ] Review MCP security and permission concepts in the [IBM Coursera
    course](https://www.coursera.org/learn/build-ai-agents-using-mcp).
-   [ ] Read an introduction to [RAG in the LangChain
    documentation](https://docs.langchain.com/oss/python/langchain/rag).
-   [ ] Understand the difference between searching engineering
    knowledge and retrieving live operational data from Jira, Git or
    Jenkins.

## Build in `day-07-integration/` (or integrate the existing modules)

-   [ ] Connect the ticket workflow and PR reviewer to shared
    Git/tooling components.
-   [ ] Ensure both workflows log model decisions, tool calls, errors
    and outcomes.
-   [ ] Add timeouts and bounded retries.
-   [ ] Add idempotency protections for external actions.
-   [ ] Add a basic evaluation report.
-   [ ] Document the system architecture and known limitations.
-   [ ] Prepare a short demonstration.

## Failure scenarios to test

-   [ ] Jira ticket is ambiguous.
-   [ ] Required documentation or repository file is missing.
-   [ ] Agent proposes an unsafe or out-of-scope change.
-   [ ] Tests fail.
-   [ ] Git push fails.
-   [ ] Jenkins build fails.
-   [ ] Workflow is interrupted and restarted.
-   [ ] The same ticket is submitted twice.
-   [ ] PR reviewer produces an unsupported finding.

## RAG mini-exercise

Do not attempt to build a full enterprise RAG platform in this sprint.
Make a small proof of concept:

-   [ ] Collect sample engineering documents: coding standards,
    architecture notes and testing guidance.
-   [ ] Split them into chunks.
-   [ ] Generate embeddings.
-   [ ] Store them in a vector store such as Qdrant.
-   [ ] Retrieve relevant chunks for a question.
-   [ ] Pass those chunks to the PR reviewer as additional context.
-   [ ] Preserve document names or source references so findings can be
    traced back.

Remember: use RAG for knowledge such as architecture documentation and
coding standards. Use live APIs/tools for current Jira tickets, Git
status and Jenkins build results.

**Deliverable:** An integrated prototype, a short architecture document,
a failure-test report and a demonstration.

------------------------------------------------------------------------

# Concepts to keep straight

  -----------------------------------------------------------------------
  Concept                 Responsibility          Example in this project
  ----------------------- ----------------------- -----------------------
  LLM                     Reasoning and language  Analyse a ticket

  Agent                   Uses an LLM,            Coding agent
                          instructions and tools  
                          to pursue a task        

  Tool/function           Performs an operation   Read a file, run tests

  Skill                   Reusable task           Team PR-review
                          instructions and        checklist
                          knowledge               

  MCP                     Standard interface for  Jira MCP server
                          exposing tools/context  

  LangGraph               Orchestrates workflow   Ticket-to-delivery
                          and state               workflow

  State/checkpoint        Retains progress and    Current plan and test
                          supports resuming       results

  RAG                     Retrieves relevant      Find internal
                          knowledge               architecture guidance

  Evaluation              Checks quality and      Verify acceptance
                          correctness             criteria and test
                                                  results
  -----------------------------------------------------------------------

# How to use Copilot throughout the sprint

Use Copilot as an implementation partner, not as the architect or source
of truth.

Useful prompt patterns:

**Before implementation** \> Explain the problem and propose a minimal
design. Do not write code yet. Identify assumptions, risks and test
cases.

**During implementation** \> Implement only this small component. Use
type hints, input validation and clear errors. Do not change unrelated
files.

**For tests** \> Write pytest tests for normal cases, edge cases and
invalid input. Do not change the implementation yet.

**For review** \> Review this diff for correctness, security and
maintainability. Report findings with file and line references. Do not
modify files.

**For learning** \> Explain this code step by step. Identify which parts
are application logic, model calls, tool execution and orchestration.

# What not to do during this sprint

-   Do not build a large multi-agent system before a single agent works.
-   Do not give an agent unrestricted shell, filesystem or production
    access.
-   Do not trust an LLM's claim that tests passed; inspect real test
    output.
-   Do not use a vector database as a replacement for Jira, Git or
    Jenkins APIs.
-   Do not spend the whole week watching courses.
-   Do not try to productionise every component in seven days.
-   Do not let Copilot generate large amounts of code that you cannot
    explain.

# End-of-sprint acceptance criteria

By the end of Day 7, aim to be able to:

-   [ ] Explain LLMs, agents, tools, skills, MCP, LangGraph, state, RAG
    and evaluation.
-   [ ] Build a Python agent that calls tools.
-   [ ] Expose and consume tools through a basic MCP integration.
-   [ ] Build a stateful LangGraph workflow with conditional routing and
    human approval.
-   [ ] Pause and resume a workflow.
-   [ ] Produce structured PR-review findings and validate them against
    a diff.
-   [ ] Make a controlled code change in a local repository and run
    tests.
-   [ ] Explain how Git and Jenkins fit into the workflow.
-   [ ] Identify security, reliability and idempotency risks.
-   [ ] Demonstrate the prototype and explain its architecture and
    limitations.

# Official and learning references

-   [freeCodeCamp --- Agentic AI
    course](https://www.youtube.com/watch?v=Zy7EXDONlTY)
-   [freeCodeCamp --- Multi-Agent PR
    Reviewer](https://www.youtube.com/watch?v=iqRcGCah0Kw)
-   [LangChain Academy](https://academy.langchain.com/)
-   [LangGraph
    documentation](https://docs.langchain.com/oss/python/langgraph/overview)
-   [LangGraph interrupts and
    human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts)
-   [Model Context Protocol
    documentation](https://modelcontextprotocol.io/docs/getting-started/intro)
-   [IBM --- Build AI Agents using MCP on
    Coursera](https://www.coursera.org/learn/build-ai-agents-using-mcp)
-   [OpenHands
    documentation](https://docs.openhands.dev/overview/introduction)
-   [LangChain RAG
    documentation](https://docs.langchain.com/oss/python/langchain/rag)

------------------------------------------------------------------------

**Final principle:** Build a small, observable and permission-controlled
engineering workflow first. Add more agents, RAG and enterprise
integrations only when they solve a demonstrated problem. Keep all work
in `aiEngineeringPlay`, and make sure you can explain and test the code
Copilot helps you write.
