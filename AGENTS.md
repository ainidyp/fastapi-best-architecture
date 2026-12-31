<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->

# Project Engineering Guidelines

This project is a modular monolith. Start with real business needs, organize code around the data and responsibilities of each domain, and implement workflows as directly as possible.

Structure the project to support the business. Choose tools that simplify implementation and conventions that improve quality. Complexity should come from the requirements, not the implementation itself.

## Working in this repository

Choose the guide under [.agents/skills](.agents/skills/) that matches the requested outcome. Each guide stands on its own. For a known change, go directly to the guide for the owner of the behavior. For an unexplained symptom, start with diagnosis. For a review, choose by the object under review.

When a request spans multiple responsibilities, use the relevant guidance for each part. Carry confirmed facts and decisions forward and verify the result where the parts work together.

| Requested work | Guide |
| --- | --- |
| Analyze requirements and design an implementation plan | [design-solution](.agents/skills/design-solution/SKILL.md) |
| Build, extend or fix a built-in application or feature | [develop-application](.agents/skills/develop-application/SKILL.md) |
| Build, maintain, integrate or package a plugin | [develop-plugin](.agents/skills/develop-plugin/SKILL.md) |
| Change shared framework behavior, including how the host loads plugins | [develop-framework](.agents/skills/develop-framework/SKILL.md) |
| Trace unexpected behavior to its cause and identify where to address it | [diagnose-issue](.agents/skills/diagnose-issue/SKILL.md) |
| Assess a requirement, proposal or implementation plan | [review-solution](.agents/skills/review-solution/SKILL.md) |
| Assess an application, plugin, business module or technical component as a whole | [review-application](.agents/skills/review-application/SKILL.md) |
| Review a diff, commit or set of working tree changes | [review-changes](.agents/skills/review-changes/SKILL.md) |
| Set up, run, deploy, update or restore backend services | [deploy-backend](.agents/skills/deploy-backend/SKILL.md) |

### Repository workflow

- Start with the requested outcome. Trace the closest working feature in `backend/app/` or `backend/plugin/` from its entry point to its result. Reuse or adapt the parts that fit, and implement the remaining behavior in the module that owns it.
- For framework changes, trace startup from `backend/main.py` through `backend/core/registrar.py`. Check the callers of shared code in `backend/common/` and `backend/database/`, including workers and CLI commands when affected. Check configuration sources in `backend/core/conf.py` before adding a setting.
- Run commands from the repository root. Use `uv sync --locked` for development dependencies, `uv run fba run` for the API and `uv run fba --help` for the project CLI. Local settings come from the environment and `backend/.env`. See `backend/.env.example` for available settings and `backend/README.md` for container deployment.
- Run focused tests with `uv run pytest <test-path>`. Check resource targets before collecting tests under `backend/`. Importing `backend/conftest.py` assembles the app and updates plugin state in Redis. Only sessions injected through `get_db` and `get_db_transaction` use the test database override. Startup still uses the default database. Code that opens `async_db_session` directly, including JWT user loading and log writes, can also access the default database.
- Use `uv run --group lint prek run --files <paths>` for changed files or `uv run --group lint prek run --all-files` for the full CI checks. Hooks can edit files. Review the resulting diff.

## 1. Requirements and Design

- Identify the business entities, use cases, inputs, outputs, and expected outcomes before choosing data structures or implementation techniques.
- Define completion from the caller's perspective. For a write, identify the intended state and what a subsequent read should show.
- Base decisions on confirmed requirements and business facts. Use existing code, APIs, data, tests, and documentation to understand current behavior and assess the impact of changes. They do not define requirements on their own. Use an available feature when it serves the requested outcome.
- Distinguish facts, requirements, and assumptions. Verify what you can directly and raise ambiguities that could materially change the outcome.
- Prefer the simplest design that meets current needs. Add extension points when a concrete need arises.
- If a simple requirement leads to a complex implementation, first reconsider the design, the data model, and who owns each responsibility.

## 2. Simplicity and Implementation

- Implement only what is necessary to meet the requirements. Keep the end-to-end workflow direct, complete, and easy to understand.
- Give each business operation a clear entry point and each processing step a distinct purpose.
- Keep a simple calculation next to its use. Extract a function when the operation has a useful name of its own. Group related types and functions in a module when they change together.
- Express business logic directly. Avoid layers, data conversions, and indirect calls that serve no independent purpose.
- Base abstractions on stable, shared meaning. Similar names, signatures and code often reflect a project convention. Local implementations can follow the same pattern and still evolve independently.
- Prefer proven tools already available in the project. Let a change in responsibility guide when to reorganize existing code.
- Judge a design by how easy the entire workflow is to read, maintain, and change, not by local uniformity or line count.

## 3. Modules and Responsibilities

- Organize modules by business responsibility. Make clear which operations and data each module owns and what it exposes to others.
- HTTP routes, tasks and commands handle their own inputs and execution context. They can call an existing public capability directly. When an operation involves business rules, the owning service applies those rules across entry points.
- Schemas describe data contracts. ORM models describe storage. Reuse an input when its meaning matches the operation. Protocols, calculations and integrations own their internal types and code, regardless of the Python library used to define them.
- Keep implementation details within the owning module. Collaborate through explicit public interfaces and keep dependency direction clear.
- Prefer direct calls within the monolith. Choose other forms of interaction when business boundaries or runtime needs warrant them.
- Infrastructure modules provide stable, shared technical capabilities. Business modules own the rules and policies that govern their use.
- Keep code, data types, and configuration in the module that defines their meaning. Share an implementation when the callers rely on the same rule or capability and should receive the same changes. Keep local details close to their callers.
- Separate application runtime, build, initialization, deployment, and operations. Define when temporary work is complete and when to remove its artifacts.

## 4. Data and Business Facts

- Identify the core business data first. Establish where each piece of data comes from, what it means, who maintains it, and how it is used.
- Give each business fact one authoritative source. Other modules may reference it or derive their own business data from it. Distinct facts can have the same shape and different owners.
- Model actual business relationships. Each field, state, record, history, or snapshot must serve a distinct purpose.
- Use data and results already available. Avoid fetching, transforming, storing, or maintaining the same information repeatedly.
- Represent missing data, unknown values, events that have not occurred, and failures accurately. Distinguish observed facts from calculated results and presentation choices.
- Let business constraints determine integrity and consistency requirements, transaction boundaries, and how long to retain history.

## 5. APIs and Execution

- Design APIs around what callers need to accomplish. Keep inputs and outputs clear, necessary, and easy to use.
- Ask callers for information they possess. The server is responsible for deriving what it can determine itself and applying the appropriate logic.
- Return the business results callers need. Keep implementation details inside the owning module.
- Use direct calls for work the caller needs immediately. Use background or scheduled execution where timing, cost or delivery requirements warrant it.
- Match reliability guarantees and failure handling to the actual business impact. Keep the main operation separate from supporting work.
- Report only what the system can confirm. Distinguish accepting a request, executing an operation, and achieving the final business outcome.

## 6. Validation, Authorization, and Errors

- Every check should have a clear owner, enforce a real constraint, and prevent a specific error.
- Validate data where responsibility for it begins. Rely on established facts within that boundary. Separate checks can serve distinct purposes, such as explaining a conflict to the caller and enforcing uniqueness under concurrent writes.
- Authenticate callers and enforce permission to invoke an operation at the entry point. The owning business module enforces resource ownership and data access scope.
- Protect security boundaries, data integrity, and consistency under concurrent access according to actual risks and business requirements.
- Distinguish normal business states, unmet business conditions, and system failures. Handle and report each accurately.
- Missing optional information or failure of independent supporting work should not block the main operation without a business reason.
- Make errors specific and truthful. Do not conceal system failures or report success that the system cannot confirm.

## 7. Code Quality and Changes

- Follow the project's established technology stack, coding style, and sound engineering conventions while preserving module independence.
- Give directories, files, classes, methods, variables, and fields precise names that convey their purpose.
- Name operations with domain verbs and objects. Use docstrings for purpose, inputs and outcomes that need explanation. Reserve comments for constraints and reasoning that the code cannot convey.
- Use direct, precise language in code and documentation. Explain the current behavior and conditions to the reader. Give callers actionable error messages and operators enough context to diagnose failures without exposing private data.
- Use domain-specific objects and methods so the execution path can be read in order, traced directly, and changed in isolation.
- Keep code and guides understandable in their own context. Local repetition is useful when it preserves a module boundary or makes a relevant constraint clear at the point of use.
- Make every change traceable to the current request. Preserve unrelated behavior and existing work.
- Address the underlying cause. When the design no longer fits the requirements, change the relevant structure rather than accumulating local workarounds.
- Carry changes through the entire affected workflow, including data, APIs, callers, configuration, tests, and documentation.
- Remove obsolete implementations and their associated artifacts. Base compatibility decisions on actual callers, historical data, and published contracts.
- Report issues outside the requested scope separately. Do not expand the work without authorization.

## 8. Execution and Verification

- Establish the goal, scope, deliverables, and acceptance criteria before implementation. Give a brief plan for multi-step tasks.
- Determine the target design from the requirements, then compare it with the current implementation. Reuse confirmed findings rather than repeating the investigation.
- For work spanning independent components, assess each against its own responsibilities. Preserve what already works and verify how the affected parts work together.
- Test observable business behavior: inputs, outputs, state changes, data ownership, and necessary side effects.
- Relate each technical result to the completion condition. A row count, task ID or delivery receipt only proves the specific step that produced it.
- Evaluate tests against the requirements and actual behavior. Keep useful tests and correct or remove obsolete ones.
- Run related checks together. Fix the issues they reveal and rerun the affected checks.
- For longer tasks, report progress at meaningful milestones. Raise significant obstacles promptly.
- Stop when the acceptance criteria are met. Report what was completed, what was verified, and what remains outstanding.
- Stay within explicit authorization for commits, pushes, deployments, changes to data in running environments, and other actions with external effects.
