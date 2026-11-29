# Agent Guidelines

## 1. Planning & Step Sizing
- Plan large-scale changes before writing code.
- Break plans into small, meaningful, working steps.
- Keep each step to **at most 500 lines of code changes**, unless exceeding that limit is necessary to deliver a meaningful, working change.

## 2. Clean Architecture
- Follow the principles of *Clean Architecture* (Robert C. Martin):
  - Separate code into clear layers: **Domain** (entities, value objects, domain rules) -> **Application** (use cases, ports) -> **Interface Adapters** (controllers/routers, DTOs, repositories, presenters) -> **Frameworks & Drivers** (web frameworks, ORMs, databases, UI libraries, external SDKs).
  - **Dependency Rule**: dependencies must point inward only. Domain and application layers must not depend on outer frameworks, transport details, or infrastructure libraries.

## 3. Dependency Injection & Swappable Components
- Use dependency injection so specific technologies (databases, storage, mailers, HTTP clients, auth providers, external services) can be swapped without changing business logic.
- Define every major component—including components that only access data—behind an interface or abstract class appropriate to the language.
- Implement those interfaces in concrete classes, and wire implementations at the composition root.

## 4. Code Style, Conciseness & Documentation
- Keep changes concise and self-documenting; avoid unnecessary verbosity.
- **Do not** write comments referencing the current conversation, prompt, or step history (e.g., "as discussed", "per prompt", "step 2 fix"). Comments must describe enduring code intent, invariants, or non-obvious behavior.
- Document **all public functions/methods** and **private functions/methods with significant complexity**.
- Follow the standard documentation practices for the language being used (e.g., PEP 257 docstrings in Python, TSDoc/JSDoc in TypeScript/JavaScript).

## 5. Post-Step Review Workflow
- After implementing each step in a plan, launch a code-review subagent using the **cheapest model available**.
- Provide the subagent **only** the context of the current step's objective and the relevant code changes (diff / modified files).
- Resolve or report any findings from the review before presenting the step as ready.

## 6. Approval & Commit Gate
- After each step is implemented and reviewed, **stop and wait for explicit user approval** before continuing to the next step.
- Once approval is given, **commit** the step's changes locally. Do **not** push to the remote branch until explicitly instructed to do so.
