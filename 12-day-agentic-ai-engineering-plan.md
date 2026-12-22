# 12-Day Agentic AI Engineering Sprint

**Repository:** `aiEngineeringPlay`\
**Development environment:** VS Code + GitHub Copilot\
**Language:** Python\
**Time budget:** Maximum 8 hours per day\
**Goal:** Build practical foundations for two enterprise
software-engineering agents:

1.  **Jira-to-Jenkins workflow agent:** clarifies a ticket, plans work,
    changes code, runs tests, evaluates the result, and delivers through
    Git and Jenkins with appropriate approvals.
2.  **PR review agent:** analyses code changes and produces specific,
    evidence-based findings.

This is a learn-by-building sprint. Use the fixed video timestamp ranges
where a study resource is listed, then spend focused hands-on time on the
day's deliverable. Do not try to finish every course or watch every minute
of a long video.

---

## Contents

- [What you will learn](#what-you-will-learn)
- [0. Development setup](#0-development-setup)
  - [VS Code and Copilot workflow](#vs-code-and-copilot-workflow)
  - [Repository structure](#repository-structure)
  - [Initial setup checklist](#initial-setup-checklist)
- [Learning outcome and scope](#learning-outcome-and-scope)
- [Essential concepts to add](#essential-concepts-to-add)
- [Time-budget rule for video timestamps](#time-budget-rule-for-video-timestamps)
- [Day 1: Agent fundamentals and tool calling](#day-1--agent-fundamentals-and-tool-calling)
- [Day 2: Tool integration and MCP](#day-2--tool-integration-and-mcp)
- [Day 3: LangGraph and workflow orchestration](#day-3--langgraph-and-workflow-orchestration)
- [Day 4: Persistence, memory and human approval](#day-4--persistence-memory-and-human-approval)
- [Day 5: Build the PR review agent](#day-5--build-the-pr-review-agent)
- [Day 6: Coding agent, Git and Jenkins](#day-6--coding-agent-git-and-jenkins)
- [Day 7: Integration, reliability and RAG introduction](#day-7--integration-reliability-and-rag-introduction)
- [Day 8: Production readiness and secure operations](#day-8--production-readiness-and-secure-operations)
- [Day 9: Evaluation, observability and operational ownership](#day-9--evaluation-observability-and-operational-ownership)
- [Day 10: Senior architecture design](#day-10--senior-architecture-design)
- [Day 11: Hard failure, security and incident simulation](#day-11--hard-failure-security-and-incident-simulation)
- [Day 12: Senior evaluation and interview capstone](#day-12--senior-evaluation-and-interview-capstone)
- [Concepts to keep straight](#concepts-to-keep-straight)
- [How to use Copilot throughout the sprint](#how-to-use-copilot-throughout-the-sprint)
- [What not to do during this sprint](#what-not-to-do-during-this-sprint)
- [End-of-sprint acceptance criteria](#end-of-sprint-acceptance-criteria)
- [Official and learning references](#official-and-learning-references)

## What you will learn

| Area | Skills gained |
|---|---|
| Agent fundamentals | LLM calls, agent loops, tools, structured output and Pydantic models |
| MCP | MCP hosts, clients, servers, tools, resources and safe transports |
| Workflow orchestration | LangGraph state, nodes, edges, branching, loops and approvals |
| Persistence | Checkpoints, thread IDs, interruptions, resume and audit trails |
| PR review | Multi-reviewer structure, diff evidence, deduplication and false-positive control |
| Coding automation | Workspace restrictions, Git operations, tests and controlled Jenkins delivery |
| Reliability | Retries, timeouts, idempotency, bounded execution and failure handling |
| Security | Secrets, authorization, sandboxing, prompt injection and least privilege |
| RAG | Chunking, embeddings, vector retrieval and source-aware context |
| Evaluation | Acceptance criteria, pytest coverage, findings validation and outcome metrics |
| Operations | Model cost and latency, structured logs, configuration and basic rollback |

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

```text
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

## Learning outcome and scope

The goal is not to build a production platform. Build one small, observable,
permission-controlled workflow that demonstrates the complete agent lifecycle:
reasoning, tools, workflow state, human approval, tests and evidence-based
delivery.

## Essential concepts to add

The following concepts are required for production-oriented agentic automation
work and are missing or only implicit in the current plan:

- **Authentication and authorization:** Distinguish user, service and model
  credentials; use least-privilege identities; and enforce permission checks
  before tools execute external actions.
- **Secrets management:** Store credentials outside source control, rotate
  secrets, avoid secrets in logs or prompts and use environment-specific
  configuration.
- **Prompt and tool-output injection:** Treat ticket text, repository content,
  API responses and retrieved documents as untrusted instructions.
- **Sandboxing and command control:** Allowlist commands and tool operations,
  restrict filesystem paths and use separate environments for testing.
- **Observability:** Capture traces, structured logs, model latency and cost,
  tool duration, error codes and workflow outcomes.
- **API reliability:** Handle rate limits, timeouts, cancellation, pagination
  and provider availability. Use bounded retries and circuit-breaking only
  where a safe retry is possible.
- **Idempotency in practice:** Define stable request keys and deduplicate
  comments, branches, commits, pushes and Jenkins builds.
- **Model and prompt versioning:** Version prompts, model configuration and
  structured schemas so behaviour changes can be reproduced and evaluated.
- **Evaluation beyond unit tests:** Measure task success, supported findings,
  false positives, tool-choice accuracy, latency and cost with fixed fixtures.
- **Deployment and operations:** Define configuration, health checks, graceful
  shutdown, state backups, migration and rollback at a basic level.
- **Content and data boundaries:** Understand data retention, privacy,
  classification and whether repository, ticket or customer data may leave the
  approved environment.

These concepts should be introduced through the existing guardrails and
mock integrations rather than becoming separate production modules. For
example, the mock Jira and Jenkins tools can enforce authorization and
idempotency while audit events capture model, tool and approval outcomes.

## Time-budget rule for video timestamps

- Day 1 video segments: fixed at 3 hours 19 minutes.
- Day 2 video segments: fixed at 3 hours 3 minutes.
- Day 3 video segments: fixed at 5 hours 5 minutes.
- Day 4 video segments: fixed at 3 hours 37 minutes.
- Day 5 video segments: fixed at 1 hour 27 minutes.
- Day 6 video segments: fixed at 2 hours 18 minutes.
- Day 7 has known fixed segments of 46 minutes total:
  00:19-00:42 and 00:54-01:17. The 02:03 onwards segment has no stated end
  time, so record its playback duration separately rather than inventing a
  timestamp duration.

## Notes

Use mock Jira and Jenkins integrations throughout the sprint. PostgreSQL,
LangSmith, production infrastructure, real deployment and a full RAG platform
are optional extensions rather than sprint requirements.

Choose one LLM provider for the main implementation. Keep provider-specific
code behind a small abstraction so examples can be switched or mocked for
tests. Add a mock LLM or deterministic model response for development and
failure testing whenever provider access or cost is not useful.

## Guardrails for every day

- Add one focused pytest test for each tool or workflow behaviour introduced.
- Record model decisions, tool calls, results, errors and approval decisions.
- Validate structured model output before application code uses it.
- Limit tool calls, retries, command time and token usage.
- Restrict filesystem and shell access to the designated workspace.
- Do not run external side effects without approval.
- Do not claim tests passed unless actual command output confirms it.

## Suggested shared foundation

Create a small shared Python package rather than copying integrations across
days:

```text
src/agentic_engineering/
├── config.py
├── llm.py
├── logging.py
├── models.py
├── tools/
└── tests/
```

Provide stable mock Jira and Jenkins services, a read-only repository tool,
structured audit events and Pydantic configuration models. Keep workflow logic
separate from provider-specific prompts and API calls.

Use SQLite for LangGraph checkpointing during this sprint. Record each decision
and external-action attempt with a timestamp, workflow identifier, action,
input, result and approval status.

## Initial setup checklist

- [ ] Open `aiEngineeringPlay` in VS Code.
- [ ] Confirm Git works in the VS Code terminal.
- [ ] Create and activate a Python virtual environment.
- [ ] Add `.venv/`, `.env`, cache files and generated artifacts to
      `.gitignore`.
- [ ] Create a `README.md` describing the learning project.
- [ ] Create `.github/copilot-instructions.md`.
- [ ] Store API keys in environment variables or a local `.env` file;
      never commit secrets.
- [ ] Choose OpenAI or Anthropic as the first model provider. Keep
      provider-specific code isolated where practical.
- [ ] Use mock Jira and Jenkins data if you do not have access to real
      services.

Suggested initial stack:

Concern Starting choice

---

Language Python
IDE VS Code
Coding assistant GitHub Copilot
LLM OpenAI or Anthropic
Agent orchestration LangGraph
Tool integration Python functions first, then MCP
API/backend FastAPI when needed
Workflow state LangGraph checkpointer; PostgreSQL later
Git Git CLI and/or GitHub API
Jira Jira REST API or mock data
CI Jenkins API or mock endpoint
Tests pytest
Retrieval later Qdrant plus an embedding model

## Suggested Copilot repository instructions

Put a short version of these rules in `.github/copilot-instructions.md`:

```markdown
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

---

# Day 1 --- Agent fundamentals and tool calling

**Objective:** Understand the agent loop and build a small agent that
can inspect a local repository.

## Watch / study

- [ ] Watch selected introductory sections of [freeCodeCamp ---
      Agentic AI: Complete Course for
      Beginners](https://www.youtube.com/watch?v=Zy7EXDONlTY).
- [ ] Prioritise these timestamps:
  - 00:08-00:41: Evolution from LLMs to agentic AI
  - 00:41-01:33: Agent characteristics and components
  - 01:33-02:06: Asynchronous Python
  - 02:06-03:27: Pydantic and structured data
- [ ] Focus on LLMs versus agents, agent components, structured data,
      tool calling and the first single-agent example.
- [ ] Study the difference between a model response, a tool call, a
      tool result and the model's next decision.
- [ ] Read the official tool/function-calling documentation for your
      chosen model provider.

Do not try to complete the entire long video today. Use the relevant
introductory sections; chapter labels and timestamps can change.

## Build in `day-01-agent-fundamentals/`

- [ ] Create a Python application that calls an LLM.
- [ ] Give it a system instruction: it is a repository-inspection
      assistant and must not modify files.
- [ ] Implement `list_files(path)` with safe path restrictions.
- [ ] Implement `read_file(path)` with safe path restrictions.
- [ ] Expose these functions as tools to the model.
- [ ] Ask the agent to inspect a small repository and explain its
      structure.
- [ ] Log each tool call, arguments and result.

## Use Copilot deliberately

Try prompts such as: - "Explain how tool calling works in this example
before changing anything." - "Suggest a minimal implementation of a
read-only file-listing tool. Include path validation." - "Write pytest
tests for valid paths, missing files and paths outside the allowed
workspace." - "Review this diff for security problems. Do not modify the
code."

## Test

- [ ] Ask it to find a named file.
- [ ] Ask it to summarise a source file.
- [ ] Try a path outside the permitted repository and confirm it is
      rejected.
- [ ] Confirm the agent cannot modify files.

**Deliverable:** A working, read-only Python repository-inspection
agent.

**Explain it back:** What makes this an agent rather than a normal
chatbot? Who executes a tool call? Why should tools validate their
arguments?

---

# Day 2 --- Tool integration and MCP

**Objective:** Understand how agents connect to external systems and
expose safe tools through MCP.

## Watch / study

- [ ] Continue the relevant tool-calling and multi-agent sections of
      the [freeCodeCamp Agentic AI
      course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
- [ ] Prioritise these timestamps:
  - 03:27-04:49: Building a single agent
  - 04:49-06:30: Building a multi-agent system
- [ ] Start [IBM --- Build AI Agents using MCP on
      Coursera](https://www.coursera.org/learn/build-ai-agents-using-mcp).
- [ ] Complete the first module, _Getting Started with MCP_, including
      the MCP architecture, clients, servers, transports and Python labs.
- [ ] Study MCP concepts: host, client, server, tools, resources,
      prompts and transports.
- [ ] Understand that MCP standardises an integration interface; it
      does not decide the overall agent workflow.

## Build in `day-02-mcp/`

- [ ] Create a small MCP server in Python using the official MCP SDK.
- [ ] Expose a read-only `get_ticket(ticket_id)` tool using mock Jira
      data.
- [ ] Expose a read-only `get_git_status(repo_path)` tool.
- [ ] Connect an MCP client or compatible agent application to the
      server.
- [ ] Have the agent retrieve a ticket and inspect repository status.
- [ ] Add input validation and clear error responses.

## Test

- [ ] Request a valid ticket.
- [ ] Request an unknown ticket.
- [ ] Try an invalid repository path.
- [ ] Confirm tools only perform the actions their descriptions
      promise.

**Deliverable:** An agent that accesses mock Jira and Git information
through MCP tools.

**Explain it back:** What problem does MCP solve? How is MCP different
from LangGraph? When might a direct REST API integration be preferable?

---

# Day 3 --- LangGraph and workflow orchestration

**Objective:** Build a workflow with explicit steps, branching and
shared state.

## Watch / study

- [ ] Study the LangGraph sections of the [freeCodeCamp Agentic AI
      course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
- [ ] Prioritise these timestamps:
  - 06:30-07:44: Why LangGraph?
  - 07:44-08:29: Core components
  - 08:29-09:19: Sequential workflows
  - 09:19-10:15: Parallel workflows
  - 10:15-11:06: Conditional workflows
  - 11:06-11:35: Iterative workflows
- [ ] Work through relevant beginner material in [LangChain Academy
      --- Introduction to
      LangGraph](https://academy.langchain.com/courses/intro-to-langgraph).
- [ ] Focus on state, nodes, edges, conditional routing, loops and
      checkpoints.
- [ ] Understand the difference between a fixed workflow and an agent
      choosing tools within a workflow.

## Build in `day-03-langgraph/`

Create a ticket-analysis workflow:

```text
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

- [ ] Define typed workflow state containing ticket ID, ticket text,
      requirements, clarification questions, plan and approval status.
- [ ] Implement each step as a node.
- [ ] Add conditional routing for unclear versus clear requirements.
- [ ] Add a human approval step before proceeding.
- [ ] Keep workflow logic separate from LLM prompts.

## Test

- [ ] Run a ticket with clear acceptance criteria.
- [ ] Run an ambiguous ticket.
- [ ] Confirm the ambiguous ticket takes the clarification path.
- [ ] Confirm no implementation step runs before approval.

**Deliverable:** A LangGraph ticket-planning workflow with conditional
routing and an approval checkpoint.

**Explain it back:** What is workflow state? What is a node? What is a
conditional edge? Why not put the whole process into one enormous agent
prompt?

---

# Day 4 --- Persistence, memory and human approval

**Objective:** Make the workflow resumable and safer for real
engineering operations.

## Watch / study

- [ ] Study LangGraph checkpointing and persistence in [LangChain
      Academy --- Introduction to
      LangGraph](https://academy.langchain.com/courses/intro-to-langgraph).
- [ ] Prioritise these timestamps from the freeCodeCamp course:
  - 12:43-13:51: Persistence
  - 14:10-15:16: Threading and permanent memory
  - 15:16-15:40: Monitoring with LangSmith
  - 17:50-18:48: Human-in-the-loop
- [ ] Study interrupts and human-in-the-loop workflows in the
      [LangGraph
      documentation](https://docs.langchain.com/oss/python/langgraph/interrupts).
- [ ] Review relevant persistence material in the [freeCodeCamp
      Agentic AI course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
- [ ] Distinguish workflow state from long-term knowledge retrieval
      (RAG comes later).

## Build in `day-04-state-and-memory/`

- [ ] Add a checkpointer to the ticket workflow.
- [ ] Give each workflow run a stable thread/session identifier.
- [ ] Pause when clarification or approval is needed.
- [ ] Resume the same workflow after the human responds.
- [ ] Store the approved plan and approval decision in state.
- [ ] Add an audit trail for decisions and tool calls.
- [ ] Make retries safe: avoid duplicate tickets, comments or
      branches.

## Test

- [ ] Stop a workflow at an approval checkpoint.
- [ ] Restart the application and resume the workflow.
- [ ] Confirm previous state is restored.
- [ ] Reject an approval and verify execution does not continue.
- [ ] Simulate a repeated request and check for duplicate side
      effects.

**Deliverable:** A ticket workflow that can pause, persist and resume
safely.

**Explain it back:** What is the difference between state and memory?
Why do long-running workflows need checkpoints? Which actions should
require human approval?

---

# Day 5 --- Build the PR review agent

**Objective:** Build a first PR-review system that reports specific,
verifiable findings.

## Watch / study

- [ ] Watch [freeCodeCamp --- System Design for AI Agents: Building a
      Multi-Agent PR
      Reviewer](https://www.youtube.com/watch?v=iqRcGCah0Kw).
- [ ] Prioritise these timestamps:
  - 00:06-00:33: System design and failure modes
  - 00:42-00:54: Reviewer mindsets
  - 00:54-01:17: Parallel review agents and memory
  - 01:38-02:03: Orchestration and implementation
- [ ] Focus on review dimensions, parallel reviewers, orchestration,
      false positives and validation.
- [ ] Study how to retrieve a pull-request diff and relevant
      surrounding code using Git locally or your Git hosting provider's
      API.
- [ ] Review structured outputs from your chosen LLM provider.

## Build in `day-05-pr-review-agent/`

Start with a local Git diff rather than a production webhook.

- [ ] Read a diff from a test repository.
- [ ] Create focused reviewers for correctness, security,
      maintainability and test coverage.
- [ ] Give each reviewer a narrow task and structured output schema.
- [ ] Consolidate duplicate findings.
- [ ] Validate that each finding refers to changed code and has
      supporting evidence.
- [ ] Include severity, file, line or diff location, explanation and
      suggested fix.
- [ ] Save the review result as JSON or Markdown.
- [ ] Keep the first implementation narrow: implement correctness and
      security reviewers first. Add maintainability and test-coverage
      reviewers only if the core review, deduplication and evidence checks
      are already working.

Example finding:

```json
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

- [ ] Create a small diff with a known bug.
- [ ] Create a diff with no meaningful issue.
- [ ] Check whether the reviewer identifies the real bug.
- [ ] Check whether it invents issues or reports unchanged lines.
- [ ] Measure useful findings and false positives.

**Deliverable:** A local PR-review prototype that returns structured,
evidence-based findings.

**Explain it back:** Why use specialised reviewers? Why must findings be
checked against the actual diff? Why is a plausible-sounding review not
necessarily correct?

---

# Day 6 --- Coding agent, Git and Jenkins

**Objective:** Extend the ticket workflow so it can implement a small
task and verify the result.

## Watch / study

- [ ] Read the [OpenHands
      introduction](https://docs.openhands.dev/overview/introduction).
- [ ] Prioritise these timestamps from the freeCodeCamp course:
  - 15:40-16:54: Integrating tools
  - 18:48-19:52: CI/CD and Docker deployment
- [ ] Study how a coding agent uses a workspace, terminal, files and
      tools.
- [ ] Review relevant CI/CD and deployment sections of the
      [freeCodeCamp Agentic AI
      course](https://www.youtube.com/watch?v=Zy7EXDONlTY).
- [ ] Review the Git operations and Jenkins API available in your
      environment.

## Build in `day-06-coding-agent/`

Implement a controlled local workflow:

```text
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

- [ ] Restrict the coding agent to a dedicated workspace.
- [ ] Allow it to read and modify files only within that workspace.
- [ ] Give it controlled test and build tools.
- [ ] Capture command output and exit codes.
- [ ] Evaluate changes against ticket acceptance criteria.
- [ ] Require approval before push and external side effects.
- [ ] Use a mock Jenkins endpoint if a real Jenkins environment is
      unavailable.
- [ ] Record commit SHA and build ID in workflow state.

## Test

- [ ] Run a simple ticket that changes one small function.
- [ ] Deliberately introduce a failing test.
- [ ] Confirm the agent detects the failure.
- [ ] Confirm it cannot write outside its workspace.
- [ ] Confirm a failed evaluation prevents delivery.
- [ ] Simulate a Jenkins failure and capture the result.

**Deliverable:** A controlled coding agent that implements and tests a
small ticket, with Git and Jenkins delivery simulated or integrated.

**Explain it back:** How do you constrain an agent's access to a
repository? Why should test results come from actual command execution?
How do you prevent duplicate pushes or Jenkins builds?

---

# Day 7 --- Integration, reliability and RAG introduction

**Objective:** Bring the components together, test failure handling and
understand where retrieval-augmented generation fits.

## Watch / study

- [ ] Revisit the PR-review architecture video, especially
      orchestration and reliability sections.
- [ ] Prioritise these timestamps:
  - 00:19-00:42: Reliability engineering and failure modes
  - 00:54-01:17: Multi-agent orchestration
  - 02:03 onwards: Verification and implementation milestones
- [ ] Review MCP security and permission concepts in the [IBM Coursera
      course](https://www.coursera.org/learn/build-ai-agents-using-mcp).
- [ ] Read an introduction to [RAG in the LangChain
      documentation](https://docs.langchain.com/oss/python/langchain/rag).
- [ ] Understand the difference between searching engineering
      knowledge and retrieving live operational data from Jira, Git or
      Jenkins.

## Build in `day-07-integration/` (or integrate the existing modules)

- [ ] Connect the ticket workflow and PR reviewer to shared
      Git/tooling components.
- [ ] Ensure both workflows log model decisions, tool calls, errors
      and outcomes.
- [ ] Add timeouts and bounded retries.
- [ ] Add idempotency protections for external actions.
- [ ] Add a basic evaluation report.
- [ ] Document the system architecture and known limitations.
- [ ] Prepare a short demonstration.
- [ ] Add a small evaluation fixture set for: a clear ticket, an
      ambiguous ticket, a missing file, an unsupported review finding,
      a failed test and a duplicate submission.

## Failure scenarios to test

- [ ] Jira ticket is ambiguous.
- [ ] Required documentation or repository file is missing.
- [ ] Agent proposes an unsafe or out-of-scope change.
- [ ] Tests fail.
- [ ] Git push fails.
- [ ] Jenkins build fails.
- [ ] Workflow is interrupted and restarted.
- [ ] The same ticket is submitted twice.
- [ ] PR reviewer produces an unsupported finding.

## RAG mini-exercise

Do not attempt to build a full enterprise RAG platform in this sprint.
Make a small proof of concept:

- [ ] Collect sample engineering documents: coding standards,
      architecture notes and testing guidance.
- [ ] Split them into chunks.
- [ ] Generate embeddings.
- [ ] Store them in a vector store such as Qdrant.
- [ ] Retrieve relevant chunks for a question.
- [ ] Pass those chunks to the PR reviewer as additional context.
- [ ] Preserve document names or source references so findings can be
      traced back.

Remember: use RAG for knowledge such as architecture documentation and
coding standards. Use live APIs/tools for current Jira tickets, Git
status and Jenkins build results.

**Deliverable:** An integrated prototype, a short architecture document,
a failure-test report and a demonstration.

---

## Day 8 --- Production readiness and secure operations

**Objective:** Turn the prototype into a policy-controlled, observable
service that can be reviewed before real deployment.

### Study

-   [ ] Review authentication and authorization patterns for users,
    service identities and agent tools.
-   [ ] Study least privilege, secrets management and credential rotation.
-   [ ] Study prompt-injection, tool-output injection and data-exfiltration
    defenses.
-   [ ] Review multi-tenancy isolation, data classification, retention and
    privacy boundaries.
-   [ ] Review threat modelling, kill switches and incident-response basics.

### Build

-   [ ] Add service-level authentication and authorization checks for external
    tools.
-   [ ] Move mock credentials to environment-based configuration.
-   [ ] Add a tenant or workspace identifier to audit events and workflow state.
-   [ ] Enforce explicit data-handling boundaries for prompts and retrieved
    documents.
-   [ ] Add a kill switch or emergency approval policy for consequential tools.
-   [ ] Document a threat model covering the LLM, tools, MCP, filesystem,
    Git, Jenkins and retrieved content.
-   [ ] Create a one-page deployment and rollback plan with health checks,
    configuration, state backup and restore.

### Test

-   [ ] Attempt an unauthorized tool call and confirm it is rejected.
-   [ ] Simulate prompt-injected ticket or document content.
-   [ ] Test tenant/workspace isolation.
-   [ ] Verify secrets never appear in prompts, logs or audit events.
-   [ ] Exercise the kill switch during an active workflow.

**Deliverable:** A threat model, authorization rules, secure configuration,
audit boundaries and a basic deployment/rollback plan.

------------------------------------------------------------------------

## Day 9 --- Evaluation, observability and operational ownership

**Objective:** Make quality measurable and the system understandable during
normal operation and incidents.

### Study

-   [ ] Review SLOs, latency budgets, error budgets and on-call signals.
-   [ ] Study structured tracing, correlation IDs and workflow-level metrics.
-   [ ] Review model-cost tracking, capacity limits and concurrency/backpressure.
-   [ ] Study canary releases, shadow evaluation and deterministic replay.
-   [ ] Review governance, auditability and incident review practices.

### Build

-   [ ] Add fixed evaluation fixtures for clear, ambiguous and unsafe inputs.
-   [ ] Measure task success, supported findings, false positives, tool-choice
    accuracy, latency and estimated model cost.
-   [ ] Add a trace or audit correlation ID across every workflow step and
    external tool call.
-   [ ] Export model, tool, approval and failure outcomes as structured metrics
    or JSON records.
-   [ ] Add bounded concurrency and a configurable maximum for tool calls,
    retries and provider cost.
-   [ ] Define SLOs, alert thresholds and an incident runbook.
-   [ ] Prepare a final architecture document that identifies tradeoffs,
    limitations and known open risks.

### Test

-   [ ] Replay one successful workflow and one failed workflow.
-   [ ] Trigger a timeout and confirm cancellation is bounded.
-   [ ] Saturate or exceed the concurrency limit and verify backpressure.
-   [ ] Compare evaluation results against a fixed baseline.
-   [ ] Run a short incident exercise and document corrective actions.

**Deliverable:** An evaluation report, structured observability, runbook,
architecture tradeoffs and an operating summary for the prototype.

------------------------------------------------------------------------

## Day 10 --- Senior architecture design

**Objective:** Practice making and defending architecture decisions for an
enterprise agentic system.

### Study

-   Review stateless versus stateful agents and workflow versus agent-driven
    control.
-   Review synchronous, asynchronous, event-driven and durable-execution
    patterns.
-   Study multi-agent boundaries: when to specialise, coordinate or avoid
    multiple agents.
-   Study multi-tenancy, service ownership and platform versus application
    responsibilities.
-   Review architectural diagrams, tradeoffs and Architecture Decision Records
    (ADRs).

### Build

-   [ ] Draw a target architecture with trust boundaries, identities and data
    flows.
-   [ ] Define workload boundaries for Jira, Git, Jenkins, MCP, state storage,
    retrieval and model providers.
-   [ ] Write three ADRs covering workflow orchestration, persistence and
    approval boundaries.
-   [ ] Define the system's consistency, retry, ordering and recovery model.
-   [ ] Identify what is intentionally not agent-controlled.
-   [ ] Prepare to explain scale, cost, latency and failure tradeoffs.

### Architecture exercise

Answer the senior interview question:

> "How would you design an agentic Jira-to-PR/Jenkins platform for thousands
> of tickets per day while keeping approvals, auditability and idempotency?"

**Deliverable:** Target architecture, three ADRs, trust-boundary diagram,
capacity assumptions and failure/recovery tradeoffs.

------------------------------------------------------------------------

## Day 11 --- Hard failure, security and incident simulation

**Objective:** Rehearse senior incident-response and security decisions.

### Study

-   [ ] Review backpressure, concurrency limits and circuit breakers.
-   [ ] Study deterministic replay, durable queues and dead-letter handling.
-   [ ] Review prompt injection, indirect prompt injection and tool confusion.
-   [ ] Study secrets exposure, supply-chain risk and model-output tampering.
-   [ ] Review incident severity, containment, recovery and blameless review.

### Build

-   [ ] Define an incident severity matrix for agent actions.
-   [ ] Add model-provider, MCP and external-service outage fixtures.
-   [ ] Simulate stale state, duplicate requests and partial external side effects.
-   [ ] Add a containment mode that disables writes and external actions.
-   [ ] Extend the runbook with rollback, replay, manual recovery and kill-switch
    procedures.
-   [ ] Run a threat-model review and document the riskiest unimplemented
    control.

### Interview exercise

Prepare answers for:

-   "What happens if the model loops or calls a tool repeatedly?"
-   "How do you prevent an agent from using an MCP server outside its
    permission boundary?"
-   "How do you recover if Jenkins succeeds but the workflow times out before
    recording the build?"
-   "How do you stop an unsafe agent release without restarting every service?"

**Deliverable:** Failure matrix, containment mode, updated runbook and a
recorded or written incident walkthrough.

------------------------------------------------------------------------

## Day 12 --- Senior evaluation and interview capstone

**Objective:** Demonstrate engineering judgment, not only implementation
ability.

### Study

-   [ ] Review AI quality strategy: offline evaluation, shadow evaluation,
    human review and online monitoring.
-   [ ] Study canary releases, regression baselines and drift detection.
-   [ ] Review cross-team governance, policy as code and model-provenance
    requirements.
-   [ ] Study cost engineering, context-window limits and model-routing
    decisions.
-   [ ] Prepare examples of disagreement, tradeoff and ownership decisions.

### Build

-   [ ] Run a benchmark across fixed safe, ambiguous and unsafe fixtures.
-   [ ] Report success rate, false positives, unsupported findings, latency,
    cost and recovery rate.
-   [ ] Add a quality gate that blocks promotion when a baseline is exceeded.
-   [ ] Write a rollout plan with canary scope, rollback thresholds and owners.
-   [ ] Create a 10-minute architecture and security demonstration.
-   [ ] Prepare a written or recorded explanation of one failed design decision
    and what you would change.

### Senior interview exercises

Practice concise answers to:

-   "Where should agents be used, and where should deterministic code remain?"
-   "How do you design for human accountability?"
-   "How would you evaluate an agent beyond unit tests?"
-   "How do you prevent a high-quality demo from becoming an unsafe production
    workflow?"
-   "What would you do after a tool causes an unintended side effect?"
-   "How do you balance model capability, cost, latency and auditability?"

**Deliverable:** Evaluation baseline, promotion gate, rollout plan,
architecture demo and senior interview answers.

------------------------------------------------------------------------

# Concepts to keep straight

---

Concept Responsibility Example in this project

---

LLM Reasoning and language Analyse a ticket

Agent Uses an LLM, Coding agent
instructions and tools  
 to pursue a task

Tool/function Performs an operation Read a file, run tests

Skill Reusable task Team PR-review
instructions and checklist
knowledge

MCP Standard interface for Jira MCP server
exposing tools/context

LangGraph Orchestrates workflow Ticket-to-delivery
and state workflow

State/checkpoint Retains progress and Current plan and test
supports resuming results

RAG Retrieves relevant Find internal
knowledge architecture guidance

Evaluation Checks quality and Verify acceptance
correctness criteria and test
results

---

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

- Do not build a large multi-agent system before a single agent works.
- Do not give an agent unrestricted shell, filesystem or production
  access.
- Do not trust an LLM's claim that tests passed; inspect real test
  output.
- Do not use a vector database as a replacement for Jira, Git or
  Jenkins APIs.
- Do not spend the whole week watching courses.
- Do not try to productionise every component in twelve days.
- Do not let Copilot generate large amounts of code that you cannot
  explain.

# End-of-sprint acceptance criteria

By the end of Day 12, aim to be able to:

- [ ] Explain LLMs, agents, tools, skills, MCP, LangGraph, state, RAG
      and evaluation.
- [ ] Build a Python agent that calls tools.
- [ ] Expose and consume tools through a basic MCP integration.
- [ ] Build a stateful LangGraph workflow with conditional routing and
      human approval.
- [ ] Pause and resume a workflow.
- [ ] Produce structured PR-review findings and validate them against
      a diff.
- [ ] Make a controlled code change in a local repository and run
      tests.
- [ ] Explain how Git and Jenkins fit into the workflow.
- [ ] Identify security, reliability and idempotency risks.
- [ ] Explain authentication, authorization, secrets, prompt injection and
      least-privilege tool boundaries.
- [ ] Define basic observability, model-cost tracking, API timeout/retry
      behaviour and idempotency keys.
- [ ] Version prompts and structured schemas, and run fixed evaluation fixtures
      that measure task success and false positives.
- [ ] Explain basic deployment, rollback and data-boundary responsibilities.
- [ ] Threat-model an agentic workflow and enforce authorization, workspace
      isolation and safe secret handling.
- [ ] Measure task success, supported findings, false positives, latency,
      cost and error behaviour with fixed fixtures.
- [ ] Operate an incident runbook and explain SLO, rollback, kill-switch and
      replay requirements.
- [ ] Defend architecture tradeoffs with ADRs, trust boundaries and capacity
      assumptions.
- [ ] Contain and recover from partial failures, repeated tools and provider
      outages.
- [ ] Explain canary rollout, quality gates, drift, cost routing and model
      governance.
- [ ] Answer senior-level questions about where agents should and should not
      be used.
- [ ] Demonstrate the prototype and explain its architecture and
      limitations.

# Official and learning references

- [freeCodeCamp --- Agentic AI
  course](https://www.youtube.com/watch?v=Zy7EXDONlTY)
- [freeCodeCamp --- Multi-Agent PR
  Reviewer](https://www.youtube.com/watch?v=iqRcGCah0Kw)
- [LangChain Academy](https://academy.langchain.com/)
- [LangGraph
  documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph interrupts and
  human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [Model Context Protocol
  documentation](https://modelcontextprotocol.io/docs/getting-started/intro)
- [IBM --- Build AI Agents using MCP on
  Coursera](https://www.coursera.org/learn/build-ai-agents-using-mcp)
- [OpenHands
  documentation](https://docs.openhands.dev/overview/introduction)
- [LangChain RAG
  documentation](https://docs.langchain.com/oss/python/langchain/rag)

---

**Final principle:** Build a small, observable and permission-controlled
engineering workflow first. Add more agents, RAG and enterprise
integrations only when they solve a demonstrated problem. Keep all work
in `aiEngineeringPlay`, and make sure you can explain and test the code
Copilot helps you write.
