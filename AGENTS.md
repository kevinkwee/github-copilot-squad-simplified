# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

This repository ships a simplified Copilot Squad for VS Code Copilot custom agents: the agent prompt files under `agents/`, the squad skills under `skills/`, the two PreToolUse hooks (`guard-pwsh-continuation` and `guard-subagent-delegation`) with their companion scripts under `hooks/` and `scripts/`, and the installer `install.ps1` with its test battery `test-install.ps1`. The installed squad runs Capybara (entry point and implementer) that loops with Owl (code review) and, in Trio mode, Cat (comment, docstring, and docs prose review).

`README.md` is the product documentation and the authority on the squad's runtime flow. Keep it in sync with behavior changes.

## Prerequisites

- Windows PowerShell 5.1 or newer runs `install.ps1`. pwsh 7 runs the test batteries and the guard scripts.
- No package manager, external services, or database. The guard batteries need only pwsh 7 on Windows. The installer battery also needs git 2.32 or newer on `PATH`, because it redirects git's global config with `GIT_CONFIG_GLOBAL`, which older git ignores.
- `install.ps1` uses git only to find the global excludes file, and skips that step with a warning when git is missing.
- VS Code with Copilot custom agents support matters only for running the installed squad, not for developing it.

## Language and Runtime Constraints

The project is pinned to two PowerShell tiers. Check the `#Requires` line before using newer syntax.

- `install.ps1` must stay compatible with Windows PowerShell 5.1 (`#Requires -Version 5.1`). Unavailable there, among others: the ternary operator (7.0), the null-coalescing operators `??` and `??=` (7.0), chain operators as statement separators (`&&` and `||` between PowerShell statements, 7.0), and `ForEach-Object -Parallel` (7.0). Use `if`, explicit `$null` checks, and sequential statements instead.
- The guard scripts and all test batteries pin pwsh 7 (`#requires -Version 7`) and may use 7-only syntax.

Windows shell rules for generated terminal commands:

- The escape character is a backtick. Prefer single-quoted strings for regex and anything containing double quotes, and double the single quote to embed one.
- Never suggest a command that would leave the terminal at the `>>` continuation prompt. The guard hook denies such fresh-shell commands and the session stalls.
- Address Windows paths to tools and users with backslash separators. Inside scripts, build paths with `Join-Path` and `[System.IO.Path]` members instead of string concatenation.

## Core Philosophy

### Trade-off Priority (when conflicts arise)

1. **Correctness**: code does what it should
2. **Simplicity and readability**: code is easy to understand
3. **Testability**: code is easy to test
4. **Performance**: code is fast enough
5. **Abstraction and reuse**: code is DRY

### Ground Rules

- Read and understand existing code before modifying it.
- Treat the project's existing patterns and code as a starting point, not as evidence of correctness. Legacy code can carry bad practices, over-complex code, and code smells. If something looks wrong, speak up and write new code the right way (correct, secure, performant, readable, maintainable) instead of propagating the problem, even if that means departing from the existing code.
- Isolate new code from legacy where possible, and never copy legacy code into new code without reviewing its quality.
- If a requirement is ambiguous, ask before writing code.
- Prefer incremental delivery: core logic first, then edge cases, then refinements.
- Do not overengineer. Build for today's requirements, not hypothetical future ones.
- Do not break foundation code. Changes to widely-depended-on modules ripple into every dependent, so verify dependents before changing a shared field, method, or contract.

## Design Principles

### SOLID

| Principle | Rule | Common Mistake |
|-----------|------|----------------|
| **SRP** (Single Responsibility) | Each class/function/file has ONE reason to change. If you need "and" or "or" to describe it, split it. | Interpreting SRP as "one function per class." SRP means one *axis of change*. |
| **OCP** (Open/Closed) | Add new behavior by writing new code, not modifying existing code. Use polymorphism or strategy patterns where change is expected. | Over-engineering with premature abstractions. Apply OCP where you have *evidence* of changing requirements. |
| **LSP** (Liskov Substitution) | Subclasses must honor the contract of their parent. Prefer composition over inheritance when "is-a" is not strict. | Overriding a method to throw `NotImplementedError` or do nothing. |
| **ISP** (Interface Segregation) | Define small, role-specific interfaces. Clients depend only on methods they use. | Creating one "service" interface stuffed with methods for many unrelated roles. |
| **DIP** (Dependency Inversion) | Depend on abstractions at module boundaries, not concrete implementations. | Confusing DIP with "just use dependency injection." DIP is about inverting the *direction of source-code dependency*. |

### DRY (Don't Repeat Yourself)

- Extract duplicated logic when the copies are the same business rule and the duplication already costs more than a shared implementation would.
- Single source of truth for configuration, constants, and schema definitions.
- **Prefer duplication over wrong abstraction.** Two pieces of code that look similar but serve different business purposes are NOT duplication, because merging them creates accidental coupling.
- "Wrong abstraction" means: premature generalization, unclear purpose, or coupling unrelated concerns.

### KISS (Keep It Simple)

- Choose the simplest implementation that satisfies current requirements.
- Prefer standard library solutions over custom implementations.
- A plain function call beats metaprogramming. A hashtable beats a class when all you need is data grouping.
- Do not add design patterns, abstractions, or frameworks "just in case."

### YAGNI (You Aren't Gonna Need It)

- Implement features only when there is a concrete, current requirement.
- Do not build generic/extensible frameworks before you have at least two concrete use cases.
- Delete speculative code and unused feature flags regularly.
- Three similar lines of code is better than a premature abstraction.

## Code Quality

Scripts start with `Set-StrictMode -Version 2.0` and `$ErrorActionPreference = 'Stop'`, and bind parameters with `[CmdletBinding()]` plus typed, validated `param()` entries (`ValidateSet`, `Parameter(Mandatory)`). PowerShell is dynamically typed, so declarations and early validation are the substitute for static typing.

### Naming and Structure

- Function names use approved PowerShell verbs and noun singulars (`Get-RewrittenHookJson`, `Invoke-InstallPlan`).
- One function does one thing. Guard clauses and early returns keep the happy path at the lowest nesting level.
- No generic names. Repeated strings and numbers become named constants at the top of the script (see `$AgentFiles`, `$HookUserPlaceholder`).
- Prefer immutable hashtables for plans. Mutate only local variables.

### Writing Rules

- No em-dashes, en-dashes, or other non-ASCII dash characters in code, comments, prompt files, README, or report files.
- The ASCII hyphen is for compound words, prefixes, and numeric ranges only, never a clause separator. When a dash would separate clauses, end the sentence with a period or comma, or rephrase.
- Prefer periods and commas over semicolons and colons unless genuinely needed.
- Comments explain WHY, never WHAT. Prefer self-explanatory code and names over comments. No section separator comments, no commented-out code, no TODO comments without a findable reference, and no change narration ("previously", "moved to", "was removed").
- Every comment, docstring, and prompt-file paragraph must make sense to a cold reader with no prior context. State constraints directly instead of referencing unavailable documents.

### Linting and Formatting

- No lint or format tool is configured. Do not add one as a side effect of another task.
- The quality gate is the two test batteries (see Testing). Run the battery that covers the touched script.

## Architecture

```
github-copilot-squad-simplified/
├── agents/                            # agent prompt files: Capybara, CapybaraDuo, Owl, Cat
├── skills/                            # squad skills: agents-md, commit-message, gh-multi-account, merge-strategy, pr-description, project-docs
├── hooks/                             # hook config templates: guard-pwsh-continuation, guard-subagent-delegation
├── scripts/                           # hook companion scripts and batteries, one folder per hook
├── .github/skills/                    # development skills, never installed: check-vscode-update
├── install.ps1                        # interactive menu or flags, install and uninstall
├── test-install.ps1                   # installer test battery
└── README.md                          # product documentation
```

`.github/skills/` holds development skills. They follow the frontmatter contract below and are never installed. `install.ps1` does not copy them, `test-install.ps1` does not assert them, and `README.md` does not document them.

### Prompt File Frontmatter Contract

- Agent files carry `name`, `description`, `user-invocable`, and `disable-model-invocation`. `Owl.agent.md` and `Cat.agent.md` also carry `include-custom-instructions: true`, because the Copilot runtime withholds repository instruction files such as `AGENTS.md` from a custom agent running as a subagent unless it opts in. VS Code's agent file validator may flag that key as unsupported, but the Copilot runtime reads it. The VS Code Agents window drops the key before it reaches the runtime (microsoft/vscode#343696), so the reviewer prompts also make Owl and Cat read `AGENTS.md` themselves. The Capybara files never run as subagents, so they omit the key. Agent files carry no other key. They never pin `model:` or `target:` frontmatter: the Agents window ignores `target:` and mishandles a pinned `model:` that comes from an extension, and subagents instead run on the model and reasoning effort the delegation rule sets when the calling tool supports choosing both, and otherwise on the tool's defaults.
- `Capybara.agent.md` and `CapybaraDuo.agent.md` carry per-subagent placeholders inside their Subagent Delegation Rules: `__OWL_MODEL__` and `__OWL_REASONING_EFFORT__` for Owl, plus `__CAT_MODEL__` and `__CAT_REASONING_EFFORT__` for Cat in `Capybara.agent.md` only. The model values may be the full id or a distinctive part of the name, for example `GLM-5.3`, and they do not have to match exactly. The delegation rule runs each reviewer on the first available model that matches its value, and asks the user how to proceed when nothing available matches. Both Capybara files also carry `__DEFAULT_SUBAGENT_MODEL__` and `__DEFAULT_SUBAGENT_REASONING_EFFORT__`, on one dedicated bullet that states its own matching rule, so a squad agent passes that pair to every other subagent without depending on the bullets above it. The repo always ships the placeholders. The installer fills them (flags `-OwlModel`, `-OwlReasoningEffort`, `-CatModel`, `-CatReasoningEffort`, and the optional `-DefaultSubagentModel` with `-DefaultSubagentReasoningEffort`), and drops the dedicated default bullet when the default pair is left out. An installed copy with a placeholder left in place is a broken install.
- `scripts/guard-subagent-delegation/guard-subagent-delegation.ps1` carries the same six placeholders. The default pair is not a reviewer value, and the guard embeds it from `-DefaultSubagentModel` and `-DefaultSubagentReasoningEffort` on the same terms as the Capybara files, because the guard denies a non-reviewer call that omits either field. An empty default pair is stored as an empty string and means the user opted out, so those calls pass.
- Skill files carry `name`, `description`, an optional `argument-hint`, and `license: MIT`. Skills that shell out to git or gh also carry a `compatibility` value of at most 500 characters naming those tools. The Agent Skills specification sets the limit, and the repo single-quotes the value.
- `test-install.ps1` asserts both key sets on an installed copy, so a frontmatter change must update its cases in the same commit.

## Error Handling

- Scripts set `$ErrorActionPreference = 'Stop'`, catch errors at the top level, print them via `Write-Error`, and exit 1. Failures abort the run before misleading the user, and template rewrites resolve during planning so a broken template aborts before any file is written.
- The guard scripts invert the exit-code contract on purpose: the Copilot SDK harness deny-fails on a non-zero hook exit, so each script exits 0 on every path and communicates a deny only through its JSON output.
- Do not swallow exceptions silently, and do not catch the generic `Exception` where a specific condition is meant. Rethrow with context when a lower layer detects a broken assumption.

## Observability

- User-facing progress goes through `Write-Host`, with `Write-Warning` for degraded states and `Write-Error` for top-level failures.
- Each guard script's stdout is contract JSON read by the harness. Never write diagnostics to it.
- Never echo secrets, tokens, or personal data into any output.

## Testing

> **Test code is production code.** It receives the same care, review, and quality standards.

### How to Run Tests

Three out-of-process batteries exist, all run from the repo root:

```powershell
# Installer battery: install.ps1 and uninstall flows against disposable temp roots
pwsh -NoProfile -File test-install.ps1

# Shell guard battery: guard-pwsh-continuation.ps1 parse and deny decisions
pwsh -NoProfile -File scripts/guard-pwsh-continuation/test-guard-pwsh-continuation.ps1

# Delegation guard battery: guard-subagent-delegation.ps1 deny and allow decisions
pwsh -NoProfile -File scripts/guard-subagent-delegation/test-guard-subagent-delegation.ps1
```

- Run the whole battery that covers the touched script. Never cherry-pick single cases, because the batteries are cheap and cases share setup.
- Each battery prints per-case `PASS`/`FAIL` lines and exits 1 when any case fails. Zero failures is the gate. There is no coverage tooling and no coverage threshold.
- Add a new `# Case N: purpose` block for every behavior change. Assert on observable outcomes (exit codes, reported summary lines, resulting file trees, rewritten content), not on internals of the script under test.

### Case Quality

- Cover both the happy path and adversarial cases: unexpected input values, boundary values, malformed answers at prompts, error states, and states that must not happen.
- When a case fails, ask first whether the production code is wrong, not the test. Do not loosen an assertion to make a case pass without understanding why it failed.
- Batteries run child processes with clean inputs and never touch the real `$HOME`, the real project, the real git config or global excludes file, or anything outside their disposable roots. For every child run, the installer battery points `GIT_CONFIG_GLOBAL` and `HOME` at a sandbox, disables the system config with `GIT_CONFIG_NOSYSTEM`, and either points `XDG_CONFIG_HOME` at the sandbox or unsets it. Keep that isolation intact.

## Code Review

### Priority (blockers first)

1. **Security & PII**: no PII in output, no hardcoded secrets, input validation at boundaries
2. **DRY**: no duplicated logic the same business rule would force to change together
3. **File Structure**: single responsibility per file, naming respected
4. **Contract fidelity**: exit codes, JSON stdout, placeholder rewrites, and 5.1 compatibility hold
5. **Code Quality**: SOLID, strong validation, error handling
6. **Testing**: both happy path and adversarial cases in the batteries

### Review Questions for Tests

1. "Are there BOTH happy path AND adversarial cases?"
2. "Would these cases catch a regression if someone broke the logic?"
3. "Are there edge cases or failure modes that aren't being tested?"
4. "If I remove a line of installer or guard logic, will at least one case fail?"

### Legacy Code

- Do NOT prolong bad patterns. Even if the surrounding code is bad, write good code.
- Do NOT copy-paste from legacy code without reviewing quality.
- Isolate new code from legacy where possible.

## Documentation

Update `README.md` when you add or change installer flags, menu prompts, placeholders, frontmatter rules, the hook contract, or the supported VS Code range. Update this file when you add scripts, change architecture, or change repo-wide conventions. Both must stay in sync with the codebase.

## Key Concepts

1. **Squad runtime flow.** Capybara implements, runs the Owl code review loop, then the Cat comment, docstring, and docs prose loop (Trio), each repeating, with no iteration cap, until its reviewer returns APPROVED. Capybara writes `implementation_{n}.md` reports under `.github/temp_reports/{timestamp}_{objective}/`, plus a `{label}_{n}.log` verification log for each test run, lint run, and docs build. Owl reads a log instead of re-running the command the log covers when the log was written after the last change to every changed file, re-runs a command whose log is missing, stale, or incomplete, and runs what the logs do not cover. Owl writes `review_{n}.md`, Cat writes `docstring_review_{n}.md`. Some harnesses do not pass `AGENTS.md` to subagents, so before reviewing, Owl and Cat read every applicable `AGENTS.md` (repo root plus nested ones on the changed files' paths) to the last line unless their context already holds the whole file. Their review files record whether each applicable `AGENTS.md` was already in context or read from disk, or note that none applies. When the target project's root `AGENTS.md` declares a Docs Setup (a `### Docs Setup` subsection of its `## Documentation` section), Capybara updates the docs in the same change through the `project-docs` skill, Owl checks them against the change and treats missing or contradicting docs as Critical, and Owl plus Cat in Trio review the docs prose. The skill also keeps an architecture map, drawn mostly as diagrams, and decision records, both repo-only by default. Capybara asks whether to record a qualifying decision inside the question or plan approval that settles it, and writes the record only on the user's yes. When a request or plan contradicts an accepted record, the user's request wins, and the user picks a superseding record, a deprecation of the old record, or another approach that keeps to the record. Owl treats a change that leaves a contradicted record `accepted` as Critical, even after the project turns new records off. A request that changes only docs pages runs the Owl loop, then, in Trio, the Cat loop. The skill's bootstrap mode runs only on request. See README "How the flow works", "Reviewers read `AGENTS.md` themselves", "Verification logs", and "Project docs skill", `agents/Capybara.agent.md`, `agents/Owl.agent.md`, `agents/Cat.agent.md`, and `skills/project-docs/SKILL.md`.
2. **Installer plan.** `install.ps1` runs a menu (no arguments) or acts on flags, builds a plan of file operations with optional rewritten content (`RewrittenContent`), and writes only after the plan resolves. Rewrites resolve during planning so a broken template aborts before anything is written. The subagent delegation hook travels with the agents component by default, or per `-SubagentGuard Skip` and `Force`, so an agents-only plan also carries its file operations. The delegation guard script is also a template, rewritten with the four reviewer values plus the default pair on every install that includes it, so a hooks-only guard install requires the reviewer values, while the optional default pair may be left empty. Uninstall maps fixed squad paths, removes only those, and reports name-matching leftovers. Runs that select the agents component also plan one entry in the user's global git excludes file (the global `core.excludesFile` including included files, else git's XDG or home-folder default), which keeps `.github/temp_reports/` out of commits without a project `.gitignore` rule. The file and the change are resolved during planning, with git queried through a UTF-8 decoded process so non-ASCII paths survive any console code page. Install appends a marker comment plus `**/.github/temp_reports/` unless that pattern already exists, uninstall removes only that marked pair, and `-TempReportsExclude Skip` opts out. A missing git, a git config that git cannot read, a home folder git cannot resolve, an empty or relative `core.excludesFile`, or an excludes path that is a folder or read-only skips the entry with a warning. See `install.ps1`.
3. **Placeholder contracts.** Each hook JSON's `C:/Users/YOUR-PROFILE` (user level) or `C:/Users/YOUR-PROFILE/.copilot/scripts` (repo level) becomes the real profile or `.github/scripts` path. The agent files' `__OWL_MODEL__` and `__OWL_REASONING_EFFORT__` (both Capybara files) plus `__CAT_MODEL__` and `__CAT_REASONING_EFFORT__` (`Capybara.agent.md` only) become the per-subagent values the installer prompts for, or takes via `-OwlModel`, `-OwlReasoningEffort`, `-CatModel`, and `-CatReasoningEffort`. Both Capybara files and the delegation guard script also carry `__DEFAULT_SUBAGENT_MODEL__` and `__DEFAULT_SUBAGENT_REASONING_EFFORT__`, taken via `-DefaultSubagentModel` and `-DefaultSubagentReasoningEffort`, and rewritten on install, so the reviewer values are needed even for a hooks-only guard install. The default pair is optional and must be given together, because the guard enforces the two fields together. With the pair set, both Capybara files and the guard hold the values. With the pair blank, the guard stores empty strings, which turn its non-reviewer check off, and each Capybara file loses the one line that holds both placeholders, which must exist exactly once so a template change cannot leave half an instruction. Effort values are restricted to `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`, accepted case-insensitively and stored lowercase. Model values cannot contain a single quote, including the typographic single quotes U+2018 to U+201B, or a newline, because they are embedded in single-quoted PowerShell literals that must stay on one line in the installed guard script, and cannot contain a placeholder. Every rewrite must leave no placeholder behind, and a template missing its expected placeholder aborts the run.
4. **Shell guard contract.** The hook fails closed in the harness, so the companion script always exits 0 and denies only via `permissionDecision` JSON. It checks only fresh shell PowerShell commands from the Copilot SDK harness, uses the PowerShell parser's incomplete-input signal to detect `>>` continuation, and lets non-Windows sessions and already-running-process tools pass without parsing. The deny reason carries the parser detail and quoting hint, then points at the Terminal Command Rules in the caller's agent instructions. In a VS Code Copilot session, repository hooks load only in a folder trusted in Workspace Trust and only while `chat.useHooks` allows hooks, and the session lists the hook files as not running otherwise. A user-level install is not gated by Workspace Trust. From VS Code 1.150, a VS Code Copilot session runs a user-level install's hooks only while `chat.useHooks` is on, so with the setting off none runs. See `scripts/guard-pwsh-continuation/guard-pwsh-continuation.ps1`.
5. **Subagent delegation guard contract.** The same exit-code contract applies. The script judges a subagent tool call (reported as `Agent`, with `Task` and `task` fallbacks) that names an identifiable `agent_type`. A reviewer call (Owl, Cat, case-insensitive) is judged against that reviewer's installed model and effort. Every other call is judged against the installed default pair. Both rules share one check: `model` and `reasoning_effort` are required, and the effort must equal the installed effort when the call's model contains the installed model, compared case-insensitively. Model enforcement is presence only, so a model that does not contain the installed name may carry any non-empty effort. The installer fills the six constants from its menu or flags, so the script reads nothing external. Reviewer reasons print the expected model and effort and point at the Subagent Delegation Rules in the caller's agent instructions. The default reason stands alone, because the hook is user-level and the caller may be any agent, and it does not echo the caller's own `agent_type`. All reasons instruct the caller to retry with the expected values or to surface the limitation to the user when its tool cannot set the required field or fields, and the default reason also says that a model which does not contain the configured value may carry any effort. Denying rather than injecting the value is what lets the default be a name fragment, since nothing resolves a display name to an id, and it keeps the cause visible where an omitted model would otherwise run on a harness default the configured provider may not serve. The hook reads stdin and writes stdout as UTF-8. `model` and `reasoning_effort` count only under those exact names and their last occurrence, because that is what the harness reads. A call carrying either field only in another spelling, such as `Model` or `reasoningEffort`, is denied for the missing field, and the reason adds a note giving the exact names and asking the caller to tell the user when its tool schema differs, since the guard may then be out of date with the harness. A call counts as a reviewer call when any `agent_type` or `agentType` key, under either name, in any letter case and any occurrence, names a reviewer, ignoring invisible format and control characters in the name. Fields that classify a call, the `agent_type` keys and the harness payload fields, keep a case-insensitive fallback with the exact spelling winning, because a lenient read there can only route a call to a rule and never let it pass unchecked. A call without an identifiable `agent_type` passes through. An unfilled default placeholder, or a default pair with only one value set, denies as a broken install, while an empty default pair is the user opting out and passes. A blank reviewer value denies the same way. The hook JSON budgets a 60-second timeout because a harness-side timeout fails open. See `scripts/guard-subagent-delegation/guard-subagent-delegation.ps1`.
6. **VS Code update check.** `.github/skills/check-vscode-update/SKILL.md` decides whether a VS Code release breaks the squad, across both harnesses. It is read-only unless the user asks for a fix or to record the checked release. Recording updates the supported VS Code range in the README Prerequisites section. See the skill for the files it reads, the recording rule, and the fix path.

## Rule of Thumb

**When in doubt, choose simplicity. When trade-offs arise, follow the priority order in [Core Philosophy](#core-philosophy).**
**Build for correctness first. Optimize later. Test always.**
