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
