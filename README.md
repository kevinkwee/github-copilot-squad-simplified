# GitHub Copilot Squad (Simplified)

A simplified orchestration setup for the **VS Code Agents window** (built on the Copilot SDK harness), and a leaner variant of [github-copilot-squad](https://github.com/kevinkwee/github-copilot-squad). It ships in two modes:

- **Trio (default)**: `Capybara` (entry point + implementer) + `Owl` (code reviewer) + `Cat` (comment, docstring, and docs prose reviewer).
- **Duo**: `Capybara` + `Owl` only, with no dedicated comment/docstring pass. The Duo behavior lives in `CapybaraDuo.agent.md`.

In both modes the goal is the same: keep implementation and review as **separate perspectives**, so technical work goes through a build → review loop before final output. What's removed (vs the original 4-agent squad) is the overhead of a separate execution agent and a separate lightweight helper.

## Why this simplified version exists

The original squad offloads implementation to a dedicated builder agent (`Otter`), with `Capybara` acting as a pure router. After using it on real-world tasks, that separation turned out to be **unnecessary** for this setup, for a few reasons:

- **A separate generalist implementer adds little value.** Spinning up a separate agent just to offload execution only pays off when that agent is **specialized**: a frontend specialist, a backend specialist, or a specific-framework specialist that brings domain knowledge the orchestrator lacks. Our implementer (`Otter`) was a **generalist**, just like `Capybara`. Two generalists don't give you more perspective; they give you more handoff overhead.
- **A fresh isolated context per request is expensive.** Because `Otter` is a separate subagent, every user request starts in a **fresh, isolated context**. That means more tokens and more time for the agent to re-read the codebase, re-analyze the problem, and rebuild understanding, even for a follow-up that builds directly on what was just done.
- **Merging keeps the working context warm.** When `Capybara` does the implementation itself, it **retains context about what was just built**. A subsequent request doesn't need the agent to reanalyze the same files and decisions over and over; the relevant context is already there.

### The trade-off

Merging the implementer into the entry point is not free:

| Approach | Pro | Con |
| --- | --- | --- |
| **Separate implementer** (`Otter`) | Each request gets a clean, isolated context, so the orchestrator's context window stays small. | Fresh context every time → more tokens and time to re-analyze. Temp reports capture what was done, but not the implementer's chain-of-thought or detailed analysis (what it read and reasoned through), so follow-ups can't reuse that thinking. |
| **Merged into `Capybara`** (this repo) | Full working context (including the chain-of-thought) carries over to follow-ups; no redundant re-analysis; fewer agent handoffs. | The context window grows as the conversation gets longer. |

The original concern with merging was that **the context window would fill up quickly**. In practice (after running it on real, multi-step tasks), that growth turned out to be **slower than expected**, and the benefit of warm, carry-over context outweighed the cost. Hence this simplified version.

> **When to use the original squad instead:** if you start wiring in **specialized** implementers (e.g. a frontend-focused agent that knows a specific UI framework, or a backend agent tuned to a particular stack), the separate-agent model becomes worth it again. This simplified repo assumes a single generalist does the building.

## Why a dedicated comment, docstring, and docs prose reviewer (Trio)

Agents sometimes write unnecessary, redundant, or inappropriate comments and docstrings, even when the rules are already stated in `AGENTS.md`. Owl's review covers this, but Owl also reviews the code implementation, so these prose issues sometimes get skipped in practice.

The Trio mode adds **Cat**, a reviewer that focuses **only** on comments and docstrings, plus docs prose when the project declares a Docs Setup. It runs after Owl approves the implementation (or directly for comment/docstring-only requests), so the code is already correct; Cat's whole job is to groom the prose. The expected comment/docstring rules live in `AGENTS.md`, so they stay easy to update and maintain.

Because Cat owns the prose review, Trio also lets Capybara skip Owl and call Cat directly for **comment/docstring-only requests** (changes that touch only comments and/or docstrings), avoiding a redundant code-logic review pass when there is no logic change to review.

The docs pages Cat reviews are the ones a change touches under the project's declared docs root (see the [Project docs skill](#project-docs-skill)).

## The team (two modes)

**Trio (default)** adds a focused comment, docstring, and docs prose pass after Owl approves:

```mermaid
flowchart LR
  U[User] --> C[Capybara 🦫<br/>Entry point + Implementer]
  C -->|code review| O[Owl 🦉<br/>Reviewer]
  O -->|APPROVED / CHANGES REQUIRED| C
  C -->|comment, docstring & docs prose review| A[Cat 🐱<br/>Comment, docstring & docs prose reviewer]
  A -->|APPROVED / CHANGES REQUIRED| C
  C --> U
```

**Duo** is the lighter variant: the same flow without the Cat stage (Capybara → Owl → finish).

- **Capybara** is the only user-invocable agent. It receives the request, investigates, plans, implements, runs tests, and writes an implementation summary, then runs the review loop(s).
- **Owl** is not user-invocable. It reviews Capybara's implementation independently (correctness, completeness, quality, tests), classifies findings as Critical or Minor, and returns `APPROVED` or `CHANGES REQUIRED`.
- **Cat** (Trio only) is not user-invocable. After Owl approves, it reviews **only** the comments and docstrings, plus docs prose when the project declares a Docs Setup, classifies findings as Critical or Minor, and returns `APPROVED` or `CHANGES REQUIRED`.
- Capybara applies all **Critical** findings from Owl (and Cat, in Trio), re-reviews if needed, and returns the final result to the user.

**Agent files in this repo:** in [`agents/`](agents/): `Capybara.agent.md` (Trio, default), `CapybaraDuo.agent.md` (Duo variant), `Owl.agent.md`, `Cat.agent.md`.

**Hook files in this repo:** in [`hooks/`](hooks/), [`scripts/guard-pwsh-continuation/`](scripts/guard-pwsh-continuation/), and [`scripts/guard-subagent-delegation/`](scripts/guard-subagent-delegation/): the `guard-pwsh-continuation` and `guard-subagent-delegation` PreToolUse configs plus their companion scripts and test batteries (see the Hooks section).

**Installer files in this repo:** [`install.ps1`](install.ps1) installs or uninstalls the agents, skills, and hooks at user level or repo level, and [`test-install.ps1`](test-install.ps1) is its test battery (see the Scripted install section).

## Harness-agnostic design

The squad avoids naming tools so it does not break when the underlying Copilot SDK renames or reshapes them:

- Agent frontmatter pins no `tools:` list, so every agent inherits the harness default tool set.
- Instructions reference capabilities only: ask the user, create a todo list, run tests in a terminal, delegate to a reviewer as a subagent and wait for its verdict.
- Constraints such as "you MUST NOT call yourself as a subagent" live in the instructions, so they hold on every harness.
- Frontmatter beyond the basic keys targets the harnesses that read it. Harnesses that do not read a key ignore it, though VS Code's agent file validator may show a warning. Owl and Cat set `include-custom-instructions: true`, which the Copilot runtime reads (see [Project code-writing rules](#project-code-writing-rules-agentsmd)). Every skill sets `license: MIT`, and the skills that shell out to git or gh add a `compatibility` line naming those tools. Both skill keys come from the [Agent Skills specification](https://agentskills.io/specification).

If a harness lacks a capability the squad depends on, such as asking the user, running commands, or delegating subagents, the agents surface that instead of silently degrading.

## Quick start

### Prerequisites

- VS Code with Copilot custom agents support (Agents window or Chat view). Supported minor releases: **1.149 and 1.150**. A minor outside the range is untested.
- git on `PATH` lets the installer keep the agents' reports out of commits (see [Report artifacts](#report-artifacts)). Without git, the installer skips that step with a warning and installs everything else. The installer's test battery needs git 2.32 or newer.

### Scripted install (install.ps1)

From a clone of this repo, run without arguments to get the interactive menu:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File install.ps1
```

The menu asks whether to install or uninstall, which components to include (one or more of `agents`, `skills`, and `hooks`, for example by entering `2,3`, or `all` for everything), and whether to install at the user level (`~/.copilot/`) or the repo level (a project's `.github/` folder). Installs that include the agents also ask whether to add the reports entry to your global git excludes file (default yes, see [Report artifacts](#report-artifacts)). It shows the plan and a confirmation before touching anything. Installs overwrite conflicting files by name; uninstalls remove only the squad's own files and list anything else matching a squad name (such as `.disabled` renames) for manual review.

For scripted use, flags replace the menu:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File install.ps1 -Action install -Components all -Level user -OwlModel 'GLM-5.3' -OwlReasoningEffort high -CatModel 'flash' -CatReasoningEffort low -DefaultSubagentModel 'DeepSeek-V4.1-Flash' -DefaultSubagentReasoningEffort max
```

- `-Components` picks the parts: one or more of `agents`, `skills`, and `hooks` (comma separated, for example `-Components agents,skills`), or `all` for everything, which cannot be combined with named components. Each hook's JSON and its companion script install together, and each JSON's placeholder script path is rewritten for the chosen level, so no manual path edit remains. An agents install carries the subagent delegation hook too, per `-SubagentGuard` below. The agents component rewrites the per-subagent model and effort placeholders inside the installed `Capybara` and `Capybara Duo` files, and the delegation guard rewrites the same four values plus the default pair into its installed script.
- `-OwlModel <id or name part>`, `-OwlReasoningEffort <effort>`, `-CatModel <id or name part>`, and `-CatReasoningEffort <effort>` supply the per-subagent values the installer writes into those placeholders and into the delegation guard. Effort values must be one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`, accepted without regard to case and stored in lowercase. Model values cannot contain a single quote, including the typographic single quotes, or a newline, because the guard script embeds them in a single-quoted PowerShell literal that must stay on one line, and cannot contain a placeholder. Scripted installs that include the `agents` component or the subagent delegation guard on the install action require all four, and they fail fast for any other run. Interactive runs are asked for the same four values (see the Subagent model note).
- `-DefaultSubagentModel <id or name part>` and `-DefaultSubagentReasoningEffort <effort>` supply the pair the delegation guard enforces on a non-reviewer subagent call (see [guard-subagent-delegation](#guard-subagent-delegation)). They are written into the installed guard script and into the delegation rule of the two Capybara files, and the same quote, newline, and placeholder restrictions apply to the model. Give the model the same kind of value as the reviewer models, a full id or a distinctive part of the name, because the deny reason names it for the caller to match. Both are optional, and they must be given together, because the guard enforces the two fields together. Leaving them out means non-reviewer calls are not checked, and the Capybara files then carry no line about them. Interactive runs are asked for them with the reviewer values, and the effort question is skipped when no model is given.
- `-SubagentGuard Auto|Skip|Force` (default `Auto`) controls the subagent delegation guard hook. The guard denies a subagent call that omits `model` or `reasoning_effort`, whichever agent it starts. A reviewer call is judged against the installed reviewer values, with the effort compared only when the call's model contains the installed reviewer model. Any other call is judged against the installed default pair when that pair is set. `Auto` installs it whenever the agents component is installed, `Skip` leaves it out and fails fast on any install that does not include the agents component, and `Force` installs it into any install that includes the agents or hooks component, for example a hooks-only install for a hand-maintained agents folder (runs selecting neither fail fast). A hooks-only guard install still requires the reviewer values, because the guard embeds them. Only install runs accept a non-`Auto` value.
- `-TempReportsExclude Auto|Skip` (default `Auto`) controls the reports entry in your global git excludes file (see [Report artifacts](#report-artifacts)). `Auto` adds it on installs that include the agents component, at either level, and removes the installer's entry on uninstalls that include it. `Skip` leaves the excludes file untouched, and fails fast on any run that does not include the agents component.
- `-Level user` (default) writes under `%USERPROFILE%\.copilot\`. `-Level repo` writes under the project's `.github\` folder and requires `-ProjectRoot <path>`.
- `-UserRoot <path>` overrides the user-level target root for one run, mainly for previews into a scratch folder; repo-level runs do not accept it.
- `-Action uninstall` uses the same component and level choices to remove the squad's files. Add `-WhatIf` to either action for a dry run that only prints the plan.

The installer's test battery verifies the whole script against disposable temp folders, with git's global config and excludes file redirected into the same kind of sandbox. Run it from the repo root with `pwsh -NoProfile -File test-install.ps1`.

### Option A: Repo-level agents (recommended)

Copy the agent profiles into:

- `.github/agents/*.agent.md`

This makes them available for that repository/workspace. In this repo the profiles live in [`agents/`](agents/), so copying (or linking) that folder's files into your project's `.github/agents/` is enough once you replace the Owl and Cat placeholders in the two Capybara files (see the Subagent model note); the `skills/` folder ships `agents-md`, `commit-message`, `gh-multi-account`, `merge-strategy`, `pr-description`, and `project-docs` the same way; and the `hooks/` and `scripts/` folders ship the two squad hooks (`guard-pwsh-continuation` and `guard-subagent-delegation`), whose install steps (including the required script-path edits in the JSONs and the reviewer values and default pair in the delegation guard script) are in the Hooks section.

The scripted install performs the same copies and fills the placeholders by itself: run it with `-Level repo -ProjectRoot <the project>` (see the Scripted install section).

### Option B: User-level agents

Create user-level custom agents with the **Agent Customizations editor** (or the **Chat: New Custom Agent** command), or place the `.agent.md` files in `~/.copilot/agents/`, the folder agent host sessions read user-level agents from. From a squad clone, run `install.ps1` without flags and choose user level at the menu, or run the scripted form from the Scripted install section with `-Level user`. Both fill the same folders.

Files placed by hand must have their placeholders replaced too, same as Option A, including the reviewer values and the default pair in the guard script when you copy hooks by hand.

This makes them available across your workspaces.

### Subagent model note

The agents do not pin `model:` frontmatter. The Agents window ignores a `target:` pin and mishandles a pinned `model:` that comes from an extension (a connector model), so the squad does not rely on frontmatter for this. Instead, Capybara's delegation rule sets what Owl and Cat run on. When the calling tool supports choosing both the model and the reasoning effort, Capybara runs them on the configured values, unless the user names a model for the call at run time. Otherwise they run on the tool's defaults.

Each reviewer has its own pair, shipped as placeholders: Owl gets `__OWL_MODEL__` and `__OWL_REASONING_EFFORT__`, Cat gets `__CAT_MODEL__` and `__CAT_REASONING_EFFORT__`. The installer fills all four values in `Capybara.agent.md` and in the delegation guard script, and the Owl pair only in `CapybaraDuo.agent.md`. The model values may be the full id or a distinctive part of the name, for example `GLM-5.3`. They cannot contain a single quote, including the typographic single quotes, or a newline, because the guard script embeds them in a single-quoted PowerShell literal that must stay on one line, and cannot contain a placeholder. At run time Capybara runs each reviewer on the first available model that matches its value, and asks how to proceed when nothing available matches.

Everything else that a squad agent delegates is covered the same way. The delegation guard carries one more pair of placeholders, `__DEFAULT_SUBAGENT_MODEL__` and `__DEFAULT_SUBAGENT_REASONING_EFFORT__`, which the installer fills from `-DefaultSubagentModel` and `-DefaultSubagentReasoningEffort`. When that pair is set, a non-reviewer subagent call that omits either field is denied, and the reason names these values for the caller to retry with. Denying rather than filling the value in is what makes a name fragment enough: nothing is written into the tool call, so nothing has to resolve a display name to an id. It also means the caller learns the cause, where an omitted model would otherwise run on a harness default that the configured provider may not serve, failing with a provider error the caller cannot act on. These values serve a different purpose from the reviewer values. They may be a full id or a distinctive part of the name, and the Capybara files name them in their own delegation bullet, so a squad agent passes them without waiting for a deny. When the pair is left out, non-reviewer calls are not checked.

The interactive menu asks for the four reviewer values plus the default pair, and scripted installs that include the `agents` component or the subagent delegation guard take `-OwlModel`, `-OwlReasoningEffort`, `-CatModel`, and `-CatReasoningEffort` instead, with `-DefaultSubagentModel` and `-DefaultSubagentReasoningEffort` added together when you want other subagent calls checked. A hooks-only guard install needs the model names too, because the guard uses them to decide when to compare the effort. If you copy files manually without the installer, replace the placeholders yourself right after copying. An installed file with a placeholder left in place is a broken install.

Reasoning effort values are limited to `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`. The flags accept them without regard to case and store them in lowercase.

Enforcement of the note is also installable. With the default `-SubagentGuard Auto`, the installer also deploys the subagent delegation guard hook. A subagent call that omits `model` or `reasoning_effort` is denied, whichever agent it starts, and both fields count only under those exact names. For a call that starts Owl or Cat, the installed reviewer model and effort apply. When the call's model contains the installed reviewer model, the effort must equal the installed effort, compared case-insensitively. When the model does not contain the installed name, the effort value is not compared, so a reviewer run on a model the user names at run time still passes. The effort field is still required. That deny reason names the expected model and effort and points at the Subagent Delegation Rules in the caller's agent instructions. Any other subagent call is judged the same way against the installed default pair when that pair is set, and passes when it is empty. Its reason stands alone, because the hook is user-level and the caller may be any agent. Both reasons tell the caller to retry with the named values or to surface the limitation when its tool cannot set the required field or fields, and the reason for an ordinary call also says that a model which does not contain the configured value may carry any effort. Denying at the tool call keeps the cause visible, where an omitted model would otherwise run on a harness default the configured provider may not serve (see the Hooks section). A harness without hook support simply falls back to the tool's defaults, exactly as the delegation rule says. `Skip` opts out of an agents install and `Force` deploys the hook into a hooks-only install (see the Hooks section).

### Use it

1. Open the Agents window (or the Chat view) in VS Code.
2. Select `Capybara` (Trio, default) or `Capybara Duo` from the agent picker.
3. Ask your request naturally.
4. For technical requests, `Capybara` implements, then runs the Owl review loop (and, in Trio, the Cat comment, docstring, and docs prose loop).

## How the flow works

### 1) Entry point

`Capybara` receives every request directly. There is no router and no lightweight helper; it handles both technical and simple/non-technical requests itself:

- **Regular technical request** → investigate, plan, implement, verify, then enter the code review loop with Owl (and, in Trio, the Cat loop after). A request that changes only docs pages counts as one, because Owl checks every docs statement against the code.
- **Comment/docstring-only request** (Trio) → investigate, plan, implement, verify, then skip Owl and go straight to the Cat loop, since Owl reviews code logic and there is no logic change to review.
- **Simple / non-technical request** → answer directly (no review needed).
- **Ambiguous request** → asks a clarification question first.

### 2) Code review loop (Capybara ↔ Owl)

For technical requests, `Capybara` runs this loop. **In Trio, this loop is skipped for comment/docstring-only requests** (Capybara goes straight to the Cat loop in section 3, since there is no code logic to review):

1. Implement the task.
2. Create the report folder `.github/temp_reports/{YYYYMMDD_HHmmss}_{objective}/`, verify the work with each run writing its verification log in that folder (see [Verification logs](#verification-logs)), and write `implementation_1.md` there.
3. Hand off to `Owl` (focused handoff: the implementation report path, not the whole conversation).
4. If `Owl` returns **APPROVED** → in Trio, proceed to section 3 (the Cat loop); in Duo, return the final result.
5. If `Owl` returns **CHANGES REQUIRED** → apply every Critical fix, re-run tests and lint (plus the docs build when docs pages changed) with fresh verification logs, write a fresh `implementation_{iteration}.md` (next number), and call `Owl` again (Owl writes `review_{iteration}.md` with that same number).
6. Repeat until approved. The loop has no iteration cap.

The loop also ends when `Capybara` hits an error it cannot resolve, which it reports instead of looping, or when it believes a Critical finding is wrong and asks the user to decide.

### 3) Comment, docstring & docs prose review loop (Capybara ↔ Cat, Trio only)

Trio mode runs a second, focused loop with `Cat`. For regular technical requests it runs after Owl approves. For comment/docstring-only requests it runs right after implementation (Owl was skipped). Cat's review number always equals the `implementation_*.md` number it reviews, so when Owl approves `implementation_N.md`, Cat writes `docstring_review_N.md` (no increment between Owl and Cat):

1. Hand off to `Cat` (focused handoff: the report subfolder, the number N of the latest `implementation_*.md`, and every `implementation_*.md` Cat has not reviewed yet). At the Owl-to-Cat transition Cat is handed `implementation_1.md`..`implementation_N.md` (all of them, since this is its first review) but writes a single `docstring_review_{N}.md`. "Handed" scopes the handoff, not Cat's tool access. Cat can read more from disk if it needs extra context.
2. If `Cat` returns **APPROVED** → return the final result.
3. If `Cat` returns **CHANGES REQUIRED** → apply every Critical fix (and any cheap minor suggestions), re-run tests/lint if code is touched and the docs build if docs pages are touched, write a fresh `implementation_{iteration}.md` (next number), and call `Cat` again (Cat writes `docstring_review_{iteration}.md` with that same number).
4. Repeat until approved. The loop has no iteration cap.

The loop also ends when `Capybara` hits an error it cannot resolve, which it reports instead of looping, or when it believes a Critical finding is wrong and asks the user to decide.

### Flow diagram (Trio)

```mermaid
sequenceDiagram
  participant U as User
  participant C as Capybara
  participant W as Owl
  participant A as Cat

  U->>C: Request

  alt Simple / non-technical
    C-->>U: Direct response
  else Technical implementation
    C->>C: Investigate, plan, implement, verify
    opt Skipped for comment/docstring-only requests
      loop Until Owl APPROVED
        C->>W: Code review handoff (implementation report path)
        W-->>C: APPROVED or CHANGES REQUIRED
        alt CHANGES REQUIRED
          C->>C: Apply Critical fixes, re-run tests
        end
      end
    end
    loop Until Cat APPROVED
      C->>A: Comment & docstring review handoff
      A-->>C: APPROVED or CHANGES REQUIRED
      alt CHANGES REQUIRED
        C->>C: Apply comment/docstring fixes
      end
    end
    C-->>U: Final reviewed result
  end
```

> Duo mode is the same flow without the Cat loop: after Owl approves, Capybara returns the final result.

## Agent responsibilities

### Capybara (`Capybara.agent.md`, Trio default)

- Single entry point: receives requests and acts on them directly.
- Does the technical work: investigate, plan, implement, run tests, lint/format.
- Has each test run, lint run, and docs build write its output to a verification log in the report folder, so Owl does not have to repeat the runs (see [Verification logs](#verification-logs)).
- When the project's `AGENTS.md` declares a Docs Setup, updates the docs in the same change through the `project-docs` skill and runs the docs build (see the [Project docs skill](#project-docs-skill)). It also offers to record qualifying design decisions as decision records, writes one only on the user's yes, and raises any contradiction with an accepted record in the question or plan approval.
- Manages the Capybara ↔ Owl code review loop, then the Capybara ↔ Cat comment, docstring, and docs prose loop (each repeats until approved, with no iteration cap).
- For comment/docstring-only requests (Trio), skips the Owl loop and goes straight to the Cat loop.
- Applies **all** Critical findings from Owl and Cat; never skips them by reasoning them away.
- Asks clarifying questions (with freeform input) when the request is ambiguous.
- User-invocable; `disable-model-invocation: true` (so it always runs as the explicit entry point).

### Capybara Duo (`CapybaraDuo.agent.md`)

- The Duo variant of Capybara: same entry point + implementer role, but with only the Capybara ↔ Owl loop (no Cat pass).
- Use this when you don't want a dedicated comment/docstring review pass.

### Owl (`Owl.agent.md`)

- Reviews the code implementation for correctness, completeness, and quality.
- Reads every applicable `AGENTS.md` in full before reviewing, unless it is already in context (see [Reviewers read `AGENTS.md` themselves](#reviewers-read-agentsmd-themselves)).
- Reads the `implementation_{iteration}.md` summary **and** the actual changed files from disk.
- Checks the test, lint, and docs build results through Capybara's verification logs, and runs a command itself when its log is missing, stale, or incomplete, or when the logs do not cover what the change affects (see [Verification logs](#verification-logs)).
- When the project declares a Docs Setup, checks the docs and the architecture map against the change, checks the docs build result, and reviews the docs prose. Missing or contradicting docs are Critical, and so is a change that contradicts a decision record whose status is still `accepted`.
- Classifies findings:
  - **Critical** → blocks approval (`CHANGES REQUIRED`)
  - **Minor** → suggestions only
- Writes `review_{iteration}.md` to the report subfolder.
- Not user-invocable; called only by Capybara.

### Cat (`Cat.agent.md`, Trio only)

- Reviews **only** the comments and docstrings in the changed files (after Owl approves the implementation), plus the prose of the changed docs pages when the project declares a Docs Setup.
- Does NOT review code logic, correctness, architecture, tests, or whether docs statements match the code. Owl owns that.
- Applies its own general principles (cold-reader oriented; comments explain WHY, never WHAT) and follows the detailed comment/docstring rules in `AGENTS.md`.
- Reads every applicable `AGENTS.md` in full before reviewing, unless it is already in context (see [Reviewers read `AGENTS.md` themselves](#reviewers-read-agentsmd-themselves)).
- Reads all `implementation_*.md` reports Capybara hands it (at the Owl-to-Cat transition, all of `implementation_1.md`..`implementation_N.md`; on later re-reviews, only the new `implementation_*.md` since its last `docstring_review_*.md`) and writes a single `docstring_review_{iteration}.md` per call. The handed reports scope the review, not what Cat may read. Cat can read more from disk if it needs extra context.
- Classifies findings:
  - **Critical** → blocks approval (`CHANGES REQUIRED`)
  - **Minor** → suggestions only
- Writes `docstring_review_{iteration}.md` to the report subfolder.
- Not user-invocable; called only by Capybara.

## Project code-writing rules (`AGENTS.md`)

`Capybara`, `Owl`, and `Cat` all treat the project's `AGENTS.md` as the source of truth for the stack, idioms, and quality bar (test commands, lint/format, naming, architecture rules, and the expected comment/docstring rules). The detailed code-writing rules have been **stripped out** of the agent profiles and moved into a per-project `AGENTS.md` that you provide alongside the agents.

`Capybara` runs as the session agent, so the harness attaches `AGENTS.md` to it directly. `Owl` and `Cat` run as subagents, and the Copilot runtime withholds repository instruction files (`AGENTS.md`, `copilot-instructions.md`, `CLAUDE.md`) from a custom agent running as a subagent unless the agent opts in, so both set `include-custom-instructions: true` in their frontmatter. VS Code's agent file validator may flag that key as unsupported when you open the file, but the Copilot runtime reads it. Where the harness forwards the key, each review call then carries the project's rules, at the cost of the extra tokens. [Reviewers read `AGENTS.md` themselves](#reviewers-read-agentsmd-themselves) covers the harnesses that do not forward it.

A separate `AGENTS.md` is **easier to update and maintain**, especially when it contains a section that is **managed by the agent itself** (the agent can read and edit `AGENTS.md` in place without you having to edit the bundled agent profile).

**Blank projects**: when a project has no `AGENTS.md` at the repo root, `Capybara` bootstraps one on the first implementation request. Until the file exists, the `agents-md` skill's bundled template rules are the baseline. The plan makes bootstrapping its first item, so approving the plan approves it, and declining it in the plan feedback skips it. The plan's execution starts there: the `agents-md` skill runs in create mode (see the [AGENTS.md skill](#agentsmd-skill)), copies the template, and fills the copy from the repo and the task's requirements, asking you only for facts that neither answers. The new `AGENTS.md` then applies like a provided one, so the file is created at most once per project. A declined bootstrap becomes the plan's first item again on the next implementation request. Comment/docstring-only, commit, PR, and merge requests never trigger it.

> The template ships inside the `agents-md` skill below: fill the placeholders, delete the sections and rules that have nothing in your project to apply to, and adapt the language-specific examples to your stack. The skill automates this for you, both when creating a new file and when aligning an existing one.

### Reviewers read `AGENTS.md` themselves

The VS Code Agents window drops the `include-custom-instructions` key before it reaches the Copilot runtime ([microsoft/vscode#343696](https://github.com/microsoft/vscode/issues/343696)), so Owl and Cat run there without repository instructions and load `AGENTS.md` themselves:

- Before reviewing, Owl and Cat read every applicable `AGENTS.md`: the repo-root file first, plus any nested `AGENTS.md` in a changed file's directory or one of its parents. A nested file applies only to the changed files inside its directory, and when two applicable files conflict, the one nearest to the changed file wins.
- They skip a file only when its full text is already in their context, and they read each file in full, continuing past any file-reader truncation.
- The `review_{iteration}.md` and `docstring_review_{iteration}.md` files each list the `AGENTS.md` paths the reviewer used, marking each as already in context or read from disk, or note that none applies.

## AGENTS.md skill

The repo ships a skill that applies the template to your project. The template lives inside the skill at [`skills/agents-md/assets/AGENTS-template.md`](skills/agents-md/assets/AGENTS-template.md):

```text
skills/
└── agents-md/
    ├── SKILL.md              # the procedure (create + adapt modes)
    └── assets/
        └── AGENTS-template.md # the canonical template
```

- **`/agents-md create`**: inspects the repo (stack, versions, commands, layout, test and coverage tooling), asks only for facts that neither the code nor your request answers, then copies the template file to the target path and edits that copy, because retyping a long template tends to shorten it or drop sections. Produces a ready, project-specific `AGENTS.md` (default: repo root) and a report that traces every edit to its reason. The edits adapt the template to your project:
  - It fills the placeholders and deletes the sections and rules that have nothing in your project to apply to, such as layer rules in a project with no layers.
  - Conventions are the parts of a template rule that choose among equally valid options, such as the test name pattern, the file name scheme, or log field names. They give way to the conventions your repo consistently follows or you state.
  - General rules are the principles that hold for any project, such as design, security, and test quality. Apart from deleting what does not apply and the changes the template's own comments ask for, the template's general rules change only when you state a deliberate decision or project-wide requirement that contradicts one. A pattern the repo merely shows never changes a general rule, and the report lists such patterns so you can name one as deliberate.
  - It adds project-specific rules only when something in the repo, your answers, or your request supports them.
  - It leaves out the lines whose questions you do not answer, writing no placeholder, and a later adapt run asks about them again. An unanswered tunable, such as the coverage minimum, keeps the template's value instead, and the report lists it for you to confirm. A rule that reads complete without the answer, such as the one naming your secret manager, stays without that detail, and the report lists it.
  - It deletes the Docs Setup subsection, which the `project-docs` bootstrap writes when you set the docs up.
- **`/agents-md adapt [path]`**: audits an existing `AGENTS.md` against the template, then proposes add/modify/remove/keep changes. Deliberate project-specific choices are preserved and flagged, never silently overwritten. That includes the conventions your project follows and the template sections and rules left out because nothing in your project applies to them. Template sections and rules that are present but have nothing in your project to apply to are proposed for removal. A missing section or line that applies to your project comes with questions for the facts the repo cannot supply, and the skill writes no new placeholder. A placeholder still in the file outside the Docs Setup subsection comes with questions too, because the skill leaves that subsection to `project-docs`. Lines left out and placeholders kept because you did not answer a question are asked about again on the next adapt run. The skill always applies its writing rules (no non-ASCII dashes, no hyphen-as-clause-separator).
- **Automatic bootstrap**: `Capybara` invokes this skill itself when implementing in a project that has no `AGENTS.md` at the repo root yet, filling the copied template from the repo and the task's requirements (see [Project code-writing rules](#project-code-writing-rules-agentsmd)).
- **Deployment**: `skills/` sits at the repo root on purpose. Clone this whole repo into your project's `.github/` folder (or copy just the `skills/` folder into it) and the skill lands at `.github/skills/agents-md/`, where VS Code discovers it.
- **Template edits**: edit `skills/agents-md/assets/AGENTS-template.md` directly. It is the single canonical template inside this repo, and the skill always reads it from there.

## Commit message skill

A second shipped skill writes commit messages:

```text
skills/
└── commit-message/
    └── SKILL.md              # Conventional Commits procedure
```

- **`/commit-message`**: reads the staged changes (`git diff --cached`), matches the repo's recent message style, and writes a Conventional Commits message (type, optional scope, imperative single-line description, optional body and footer, `!` before the colon for breaking changes). It never stages files itself, and never mentions unstaged changes.
- **Style authority**: load it before any commit, including one a built-in commit workflow skill performs. It owns the message rules.
- **After presenting the message** it asks how to proceed: commit as-is, revise, or leave it as message only. Commit as-is runs through the session's built-in commit skill when one exists; otherwise it commits directly with PowerShell-safe quoting rules (single-quote strategy, or the backtick escape when double quotes are needed), one `-m` per paragraph.
- **Deployment**: same model as `agents-md`; the skill is discovered at `.github/skills/commit-message/` when this repo is cloned or the `skills/` folder copied into your project's `.github/`.

## PR description skill

A third shipped skill writes PR titles and descriptions:

```text
skills/
└── pr-description/
    └── SKILL.md              # PR title + description procedure
```

- **`/pr-description`**: derives the base branch and merge base, reads every commit message on the branch plus the diff, then writes a Conventional Commits style title (single line, imperative, `!` before the colon when breaking) and a full description. Uses repo-level PR templates when found (`.github/PULL_REQUEST_TEMPLATE.md`), falls back to a built-in default format (Summary, Type of Change, Key Changes, Notes, How This Has Been Tested).
- **Template handling**: a user-supplied template wins, and the result is returned in a code block rather than written into any template file (unless you explicitly ask for that).
- **Style authority**: load it before any PR creation or update, including by a built-in PR workflow skill. It owns the title and description style.
- **After presenting** the title and description it asks how to proceed: create the PR as-is (through the session's built-in PR creation skills when present, otherwise `gh pr create`, confirming the target branch first), create it as a draft when the user has not specified, or text only. Freeform input revises it.
- **Deployment**: same model as the other skills; discovered at `.github/skills/pr-description/`.

## Multi-account gh skill

A fourth shipped skill runs gh and gh-authenticated git commands as a specific logged-in GitHub account:

```text
skills/
└── gh-multi-account/
    └── SKILL.md              # scoped GH_TOKEN export procedure
```

- **`/gh-multi-account`**: exports the target account's token (`gh auth token --user <account>`) into `GH_TOKEN` for a group of commands and clears it afterward, so gh calls and https git authentication act as that account without touching the active account.
- **No account switching**: `gh auth switch` permanently changes the active account, so the skill replaces it with the scoped export and cleanup pattern.
- **Verified behavior notes** (gh 2.86.0): the `--user` lookup reads the stored credential even while `GH_TOKEN` is already set, ssh remotes bypass the gh credential helper, and `gh auth status` marks the export active and the keyring accounts inactive while it is set.
- **Deployment**: same model as the other skills; discovered at `.github/skills/gh-multi-account/`.

## Merge strategy skill

A fifth shipped skill decides the merge strategy for every merge:

```text
skills/
└── merge-strategy/
    └── SKILL.md              # merge strategy procedure
```

- **`/merge-strategy`**: resolves what merges (a pull request or a local branch into its base), chooses the strategy, and performs the merge when the session provides no built-in merge skill.
- **Strategy precedence**: the user-named strategy wins, then a strategy the target repository clearly documents or enforces (CONTRIBUTING.md rules, branch protection), then the squad default of a squash merge (`gh pr merge --squash`, `git merge --squash <branch>` plus a commit locally). The skill never infers squash or rebase from the shape of history, and the absence of merge commits is not a squash or rebase signal.
- **Strategy authority**: load it before any merge, including one a built-in merge workflow skill performs. It owns the strategy choice.
- **Conflicts route through the workflow**: when a merge hits conflicts, the direct merge path stops and the conflict resolution runs the squad workflow (implement, then the review loop) before the merge completes with the chosen strategy.
- **Sync exclusion**: branch sync flows that only bring a branch up to date with its upstream (for example the session's sync-upstream skill or `git pull --rebase`) are updates, not merge decisions, so the skill does not apply to them.
- **Deployment**: same model as the other skills; discovered at `.github/skills/merge-strategy/`.

## Project docs skill

A sixth shipped skill keeps a project's docs in step with its code, so people can understand and use the project without reading the code:

```text
skills/
└── project-docs/
    └── SKILL.md              # Docs Setup format, bootstrap and update procedures
```

- **Docs Setup**: a project opts in with a `### Docs Setup` subsection in the `## Documentation` section of its root `AGENTS.md`. It names the audiences, the page model, the docs root, the development root, the decision records folder, whether to propose new decision records, the framework, the build command, and the generated reference pages. A project whose Docs Setup lacks the development fields has no architecture map or decision records until bootstrap adds them. The `agents-md` template carries the subsection as a skeleton, which the `agents-md` skill deletes and the `project-docs` bootstrap writes with real values. Without it, the squad leaves docs alone.
- **Page kinds**: the skill fixes the kinds of pages and what each contains, while folder names, navigation, and file placement follow the framework and the project's size. User docs are a home page, a get started page, one feature page per feature, tutorials only for journeys across features, and reference pages. Feature pages follow the topic types of the GitLab documentation style guide: concept, task, reference, and troubleshooting, one type per topic.
- **Page models**: `shared` gives each feature page a `How it works` topic for engineers, before any troubleshooting topics, which suits technical audiences. `split` keeps feature pages at the user's level and moves each feature's internals into the development docs, which suits products whose end users are not technical.
- **Development docs**: the architecture map and the split model's feature internals live under the development root, and the decision records live in their own folder. All of them are repo-only by default, by sitting outside the docs root or being excluded from the site build. User pages never link into them. `How it works` explains behavior, and the reasons behind design choices live in decision records.
- **Architecture map**: one page, mostly Mermaid diagrams structured by the C4 model: a system context diagram, a container diagram, component diagrams only where needed, and sequence-style dynamic diagrams for the key flows. Text is limited to diagram captions, an invariants list, and links to decision records. Owl checks every box and arrow against the code.
- **Decision records**: one file per design decision that is expensive to reverse and not obvious from the code, based on the MADR minimal template. Capybara asks whether to record a qualifying decision inside the same question or plan approval that settles it, and writes the record only on the user's yes. An accepted record's content is never edited, and only its status line changes, to `superseded by NNNN` or `deprecated`. When a request or plan contradicts an accepted record, the user's request wins, and the user picks one of three paths: make the change with a new record that supersedes the old one (recommended), make the change without a new record and mark the old record `deprecated`, or keep to the record with another approach. A change that leaves a contradicted record `accepted` is Critical. Setting New decision records to `off` stops proposals for new decisions, while accepted records stay enforced.
- **`/project-docs bootstrap`**: documents an existing project, or records the setup of the docs it already has. It runs only on request. It always asks which framework to use, with a comparison and a recommendation for the project. For a project without docs, it follows the recommendation by stack. For docs on a framework that is in maintenance mode or unmaintained, or has announced or reached its end of life, it recommends the successor, and falls back to the recommendation by stack when there is no successor. For docs on any other framework, it recommends keeping that framework. For example, docs on Material for MkDocs move to Zensical. It then presents a plan and writes nothing until the plan is approved. When a change alters something users see in a project without a Docs Setup, Capybara's final report mentions once that the skill can bootstrap one.
- **Update mode**: Capybara runs it inside every change in a project with a Docs Setup. User docs change when behavior, a flag, a contract, or anything users see changes, the architecture map changes when components or the flows between them change, and refactors and renames that no page or diagram shows leave the docs alone. Lookup material comes from reference pages generated from a source such as an OpenAPI spec, a schema, or `--help` output, never from restated code.
- **Review**: Owl checks every changed docs statement and diagram against the code, checks the docs build result (see [Verification logs](#verification-logs)), reviews the docs prose, and treats these as Critical: missing or contradicting docs, changes that leave a contradicted decision record `accepted`, and new records or deprecations the user did not confirm. In Trio, Cat reviews the docs prose as well. A request that changes only docs pages runs the Owl loop, then, in Trio, the Cat loop, because docs accuracy is a correctness question.
- **Deployment**: same model as the other skills, discovered at `.github/skills/project-docs/`.

## Hooks

The repo ships hooks the same way as agents and skills, with configs and scripts separated so the `hooks/` folder stays a flat list of JSON files as the collection grows:

- **`hooks/`** holds the JSON hook configs. The Copilot SDK harness combines the hook sources it loads and runs every entry it finds: user-level `*.json` files in `%USERPROFILE%\.copilot\hooks\` (or `~/.copilot/hooks/`), and repo-level `*.json` files in a project's `.github/hooks/`. A VS Code Copilot session loads either source only under the conditions in [Repo-level install](#repo-level-install-team-shared-projects), which covers both install levels.
- **`scripts/`** holds the companion scripts, one subfolder per hook, at the same install depth: `%USERPROFILE%\.copilot\scripts\` for user-level installs, `.github/scripts/` for repo-level installs.

```text
hooks/
├── guard-pwsh-continuation.json            # PreToolUse hook config (user-level form)
└── guard-subagent-delegation.json          # PreToolUse hook config (user-level form)

scripts/
├── guard-pwsh-continuation/
│   ├── guard-pwsh-continuation.ps1         # the shell guard
│   └── test-guard-pwsh-continuation.ps1    # out-of-process test battery
└── guard-subagent-delegation/
    ├── guard-subagent-delegation.ps1       # the delegation guard
    └── test-guard-subagent-delegation.ps1  # out-of-process test battery
```

### User-level install (recommended)

One install covers every Copilot SDK session in every workspace: VS Code Agents window and Chat view Copilot sessions on the Agent Host, and Copilot CLI, which share the same SDK hook implementation. From VS Code 1.150, a VS Code Copilot session runs these hooks only while `chat.useHooks` is on (see [Repo-level install](#repo-level-install-team-shared-projects)).

1. Copy each `scripts/<hook-name>/` folder into `%USERPROFILE%\.copilot\scripts\`.
2. Copy each `hooks/<hook-name>.json` into `%USERPROFILE%\.copilot\hooks\`.
3. Edit the copied JSONs so the `pwsh -File` argument is the absolute path to the script: replace the `C:/Users/YOUR-PROFILE` segment with your Windows profile folder (for example, the folder shown by `%USERPROFILE%`).
4. If you copied the delegation guard, edit `scripts/guard-subagent-delegation/guard-subagent-delegation.ps1` and replace the values of `$OwlModel`, `$CatModel`, `$OwlReasoningEffort`, `$CatReasoningEffort`, `$DefaultSubagentModel`, and `$DefaultSubagentReasoningEffort` with the model and effort values the Owl and Cat agents use and the pair every other subagent call must name. A blank default pair leaves those calls unchecked. A blank reviewer value, or a default pair with only one value set, is a broken install, and the guard denies rather than judging a call against nothing. The model values cannot contain a single quote, including the typographic single quotes, or a newline, because the script stores them in single-quoted PowerShell literals that must stay on one line, and cannot contain a placeholder. The effort values must be one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`.

The install script with `-Components hooks` performs the first three steps for both hooks (including the placeholder edits) automatically. A hooks-only install carries only the shell guard unless `-SubagentGuard Force` is passed, and a forced guard install also requires the reviewer values so it can perform step 4. An agents install carries the delegation guard by default.

Step 3 is required before the guards work, and the hooks fail closed until that edit is applied: the shipped `-File` path is a placeholder, `pwsh` cannot launch a missing script file and exits non-zero, and the Copilot SDK harness treats a non-zero hook exit as a deny for every matched tool call.

The absolute path is required because the harness derives the hook command's working directory from the session, not from the JSON file's location: the repository root when the session's working directory sits inside a git repository, the session's working directory otherwise, and the system temp dir when neither is usable. A repo-relative `-File` path would resolve against whichever project each session runs over, and deny shell commands in every project that has not deployed the script at that path.

To verify the guard functionally, ask an agent in a Copilot session to run an incomplete PowerShell command (for example a `Write-Host` with an unclosed quote). The guard denies the call with a rewrite hint instead of letting it hang.

### Repo-level install (team-shared projects)

Copy `scripts/guard-pwsh-continuation/` into `.github/scripts/` of the project, then create `.github/hooks/guard-pwsh-continuation.json` in the same project from the repo-relative form:

```json
{
    "version": 1,
    "hooks": {
        "PreToolUse": [
            {
                "type": "command",
                "matcher": "Bash",
                "powershell": "pwsh -NoProfile -ExecutionPolicy Bypass -File .github/scripts/guard-pwsh-continuation/guard-pwsh-continuation.ps1",
                "bash": "exit 0",
                "timeout": 10
            }
        ]
    }
}
```

The relative path is safe because the hook command's working directory is the project's repository root, so `.github/scripts/...` resolves for every session over that repository. This is also the install level that stays reachable inside sandboxed Copilot CLI sessions and the only one cloud agent jobs read (see the operational notes).

A VS Code Copilot session loads repo-level hooks only in a folder trusted in Workspace Trust, and only while the `chat.useHooks` setting allows hooks. `chat.useHooks` is on by default and read from user settings or policy, never from workspace settings, so a workspace setting cannot override the user's choice. In a folder that is not trusted, or with `chat.useHooks` off, no repo-level hook runs, and the session shows the files as not running under "Hooks in untrusted folders" or "Hooks turned off". A user-level install is not gated by Workspace Trust. From VS Code 1.150, a VS Code Copilot session runs a user-level install's hooks only while `chat.useHooks` is on, so with the setting off none runs and the session lists them under "Hooks turned off". In VS Code 1.149, a Copilot session runs user-level hooks even with the setting off.

The install script creates the chosen hooks' JSONs from the shipped templates with `-Components hooks -Level repo -ProjectRoot <the project>` (pass `-SubagentGuard Force` on a hooks-only repo-level run that should also carry the delegation guard, together with the reviewer values). The delegation guard's repo-level JSON has the same shape, with its own folder in the `-File` path, `"matcher": "Agent"`, and `"timeout": 60`, and its script needs the reviewer values filled in.

### guard-pwsh-continuation

Denies a shell command that would leave the terminal at the PowerShell continuation prompt (`>>`) instead of executing. Such a command produces no output and blocks the tool call until someone presses Ctrl+C, which wastes a whole tool round. The guard parses the command with the official PowerShell parser, the same mechanism PSReadLine uses to decide whether to show `>>`, and denies it with a rewrite hint when the parser flags the input as incomplete. The deny reason carries the parser detail and quoting hint, then points at the Terminal Command Rules (Windows PowerShell) section of the caller's agent instructions. Commands with hard syntax errors still execute and fail fast, so they pass through; only the hang case is denied.

The hook is adapted to the **Copilot SDK harness only**:

- **Tool naming**: configured with the PascalCase `PreToolUse` event, the harness delivers the VS Code compatible payload and reports the Claude tool name `Bash` for its `powershell`/`bash` runtime tools, so the guard checks `Bash` (with the runtime name `powershell` as a defensive fallback) and ignores every other tool. The matcher in the JSON (`"Bash"`) mirrors that filter at the config layer, but the harness still invokes entries whose matcher does not match the reported tool name, so the script's own tool-name filter is the real gate.
- **Decision output**: the deny uses the flat `permissionDecision` + `permissionDecisionReason` JSON documented for the Copilot SDK harness. Harnesses that expect the nested `hookSpecificOutput` shape (the VS Code Local harness, Claude Code) ignore it, so the hook is a no-op there even if they load the same file.
- **Non-Windows no-op**: the `bash` command field in the JSON is an explicit `exit 0`. Linux, macOS, and Copilot cloud agent sessions run bash commands, which a PowerShell parse cannot judge, and the cloud agent sandbox honors only the `bash` field anyway. The script also allows everything when it is not running on Windows, as a second layer of the same protection.

Operational notes:

- **Prerequisite**: Windows sessions need PowerShell 7 (`pwsh`) on `PATH`. Copilot SDK `preToolUse` command hooks fail closed (a failed launch or non-zero exit denies the tool call), so without `pwsh` every shell command would be denied. Remove the hook JSON from its install location (user-level: `%USERPROFILE%\.copilot\hooks\`; repo-level: `.github/hooks/`) to uninstall the guard, since `scripts/` is inert without its config.
- **Timeouts fail open**: a slow or hung guard only surfaces a warning and lets the command proceed.
- **Sandboxed Copilot CLI sessions** run repo hooks inside the sandbox with the session's file access, so the repo-level script under `.github/scripts/` stays reachable. The `cwd` and `env` fields do not widen that access. A user-level script under `%USERPROFILE%\.copilot\scripts\` sits outside the workspace, so inside a sandbox the user-level instance may be unreachable, which surfaces a warning once per hook and session for that instance. Cloud agent jobs load only repo-level hook files from the cloned repository and honor only the `bash` field (`exit 0`), so the guard is absent there, which is fine because cloud jobs run bash sessions anyway.
- **Keep one copy**: all hook sources the session loads are combined and every entry runs. If the same guard is installed at two levels (a user-level copy plus a project's `.github/hooks/` copy), each matched command is parsed twice, so drop one of the two.
- **Uninstall script**: `install.ps1 -Action uninstall` with the same component and level choices removes exactly the squad's files at that level (the hooks choice includes the companion script) and leaves every other file alone. Any remaining item that matches a squad name, such as a `.disabled` rename, is listed for manual cleanup instead of deleted.

The hooks are the squad components that name tools. A `PreToolUse` filter must match concrete tool names, so it cannot be fully harness-agnostic like the agents. They instead scope themselves to the Copilot SDK harness names and stay no-ops everywhere else.

Run the test battery from the repo root (or from a deployed `scripts/guard-pwsh-continuation/` folder at either install level):

```powershell
pwsh -NoProfile -File scripts/guard-pwsh-continuation/test-guard-pwsh-continuation.ps1
```

### guard-subagent-delegation

Denies a subagent tool call that omits the fields the guard requires on every subagent call: `model` and `reasoning_effort`. A call that starts a squad reviewer (Owl, Cat) is judged against that reviewer's installed pair, and an effort that differs from the installed effort is also denied when the call's model contains the installed reviewer model. Every other call it can classify is judged against the installed default pair when that pair is set, and the deny reason names it so the caller retries with a model the provider serves. Instructions alone do not enforce those fields, and an omitted model silently runs the subagent on a fallback model, so omission has to be handled by the hook instead. Reviewer deny reasons name the agent and the problem, print the expected model and effort, and point at the Subagent Delegation Rules in the caller's agent instructions, which hold the installed values. The reason for an ordinary call stands alone, because the caller may be any agent. When the tool cannot set the required values, the reason tells the caller to surface the limitation to the user. `model` and `reasoning_effort` count only under those exact names, because that is what the harness reads. A call carrying one of them only in another spelling, such as `Model`, `MODEL`, or `reasoningEffort`, is denied for the missing field, and the deny adds a note giving the exact names and asking the caller to tell the user when its tool schema spells a field differently, since the guard may then be out of date with the harness. These rules apply to every judged call, reviewer or not.

- **Conditional value check**: `model` is only required to be present. The effort value must equal the installed value for that reviewer, or for the installed default pair, when the call's model contains the installed model, compared case-insensitively. A model that does not contain the installed name may use any non-empty effort, so a reviewer, or any other subagent, run on a model the user names at run time still passes. The effort field is still required. The deny reason never echoes the received effort value.
- **Embedded values**: the installer rewrites the guard script's four reviewer values and its default pair. The script reads nothing outside itself, and an installed copy with a placeholder left in place is a broken install. So is a blank reviewer value, and so is a default pair with only one value set, because neither can be enforced. Effort values must be one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`. Model values cannot contain a single quote, including the typographic single quotes, or a newline, because the script embeds them in single-quoted PowerShell literals.
- **Other subagent calls**: every other subagent tool call, reported as `Agent` with `Task` and the runtime name `task` as fallbacks, is judged against the installed default pair when its `agent_type` is identifiable and the pair is set. A call that omits `model` or `reasoning_effort` is denied, and the reason names the default pair, tells the caller to retry with them, tells it that a model which does not contain the configured value may carry any effort, and asks it to surface the limitation when its tool cannot set both fields. The reason stands alone rather than pointing at the squad's instructions, because the hook is user-level and the caller may be any agent, and it does not echo the caller's own `agent_type`, which is unvetted text. Fields that classify a call instead of satisfying it, the `agent_type` keys and the harness payload fields, keep a case-insensitive fallback with the exact spelling winning, because a lenient read there can only route a call to a rule and never let it pass unchecked. Denying at the tool call is what makes a name fragment enough, since nothing is written into the call and nothing has to resolve a display name to an id. It also keeps the cause visible, where an omitted model would otherwise run on a harness default that the configured provider may not serve, failing with a provider error the caller can neither see the cause of nor fix. An empty default pair is the user opting out, and those calls then pass. A call counts as a reviewer call when any `agent_type` or `agentType` key, under either name, in any letter case and any occurrence, names a reviewer, ignoring invisible format and control characters in the name, so a decoy key or a disguised name cannot turn a reviewer call into an ordinary one. A call without an identifiable `agent_type` passes through untouched, because failing open on an unclassifiable call is safer than blocking the harness's own work. Enforcement is also session-wide, so the guard catches Owl calls that `Capybara Duo` makes from inside its own session.
- **Fail open on defects**: the script exits 0 on every path, so a script runtime error allows the call. Its work is a stdin read and one JSON parse, well under a second including startup. The hook JSON budgets 60 seconds instead of the shell guard's 10, because a harness-side timeout also fails open and a timeout here would silently skip enforcement. The larger budget makes that a pathological event instead of a bypass.
- **Non-Windows and cloud jobs**: the `bash` field in the JSON stays `exit 0`, so bash sessions and cloud agent jobs, which honor only the `bash` field, do not enforce there.
- **Install coupling**: the hook travels with the `agents` component by default (`-SubagentGuard Auto`), can be left out of an agents install (`Skip`), or forced onto any install that includes the agents or hooks component (`Force`), for example a hooks-only install for a hand-maintained agents folder. A hooks-only guard install also requires the reviewer values, because the guard embeds them. Uninstalling agents or hooks removes it, and its files follow the same leftover reporting as the rest of the squad.

Run its battery the same way:

```powershell
pwsh -NoProfile -File scripts/guard-subagent-delegation/test-guard-subagent-delegation.ps1
```

### The Migrate Hook warning

From VS Code 1.148, VS Code marks the squad's hook files with a **Migrate Hook** warning, which says the file "uses the deprecated Local hook format and may not work in Copilot sessions." The hook file editor also marks the `PreToolUse` key itself as deprecated, for the same reason. The warning is expected, and the hooks keep working in Copilot sessions. VS Code marks every user and workspace hook file that uses a capitalized event name such as `PreToolUse`, even one with `"version": 1`, because it assumes the file targets the Local harness. The squad uses `PreToolUse` on purpose. The [GitHub Copilot hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference) documents it as the Copilot SDK harness's VS Code compatible format. For that format, the harness sends the hook the snake_case input and reports the Claude tool names `Bash` and `Agent`, which the guards check. It also reads the flat `permissionDecision` answer the guards write.

Do not run the migration the warning offers on the squad's hook files. Renaming the event to `preToolUse` switches the input to camelCase fields and the runtime tool names `powershell` and `task`, and both guards then stop denying, with no error to show it. A migration that also rewrites the scripts leaves untested copies that no longer match this repo or its test batteries. If a squad hook file was already migrated, re-run the `install.ps1` install that deployed it, which overwrites the installed files by name. A hand-copied hook is restored by repeating the copy and edit steps in [User-level install](#user-level-install-recommended) or [Repo-level install](#repo-level-install-team-shared-projects).

## Working with the built-in workflow skills

The VS Code Agents window (built on the Copilot SDK harness) ships its own workflow skills for commits, pull requests, and merges: `commit`, `create-pr`, `create-draft-pr`, `update-pr`, and `merge`. The squad's `commit-message`, `pr-description`, and `merge-strategy` skills are built to compose with them instead of competing:

- **Division of labor**: the built-in skills own the action, meaning the commit itself, the branch push, PR creation, draft mode, the merge command, and session bookkeeping (the linked PR that later update, merge, and fix-ci workflows use). The squad skills own the content, style, and decisions, meaning the exact commit message, PR title, and description, and the merge strategy.
- **Routing**: the squad skills' descriptions tell the agent to load them before any commit, PR creation, or merge, including one a built-in skill performs, because they own the rules. On a plain "commit my changes" request, the built-in skill acts while the squad skill shapes the message. On a plain "merge it" request, the built-in merge skill acts while `merge-strategy` picks between merge commit, squash, and rebase. On "write me a commit message" (or `/commit-message`), the squad skill drafts and presents.
- **Merge conflicts**: a merge that hits conflicts stops the direct path. The resolution is implementation work and runs the workflow's review steps before the merge completes with the chosen strategy.
- **Harness-agnostic fallback**: on harnesses without built-in skills (Copilot CLI, Codex via Agent Host, a plain terminal), the squad skills perform the action themselves with git and `gh`, unchanged.

| Request | Who acts | Squad rules from |
| --- | --- | --- |
| "commit my changes", "save my work" | built-in commit skill | `commit-message` |
| "write me a commit message" | `commit-message` (text only) | `commit-message` |
| `/commit-message`, then "commit as-is" | built-in commit skill when present, else the skill's git step | `commit-message` |
| "open a PR", "open a draft PR" | built-in `create-pr` / `create-draft-pr` | `pr-description` |
| "write the PR description" | `pr-description` (text only) | `pr-description` |
| `/pr-description`, then "create the PR as-is" | built-in PR skill when present, else `gh pr create` | `pr-description` |
| "merge it", "merge this PR" | built-in `merge` skill | `merge-strategy` (default: squash) |
| merge hits conflicts | the resolution runs the workflow, then the merge completes | `merge-strategy` |
| Harness without built-in skills | the squad skills' own git / `gh` steps | the squad skills |

Skill discovery is best effort. VS Code does not guarantee a skill invocation for every relevant prompt, so treat the description routing as strong steering rather than a hard override.

## Compared to the original squad

| | Original (`github-copilot-squad`) | This repo: Trio (default) | This repo: Duo |
| --- | --- | --- | --- |
| Agents | 4 (Capybara, Otter, Owl, Squirrel) | 3 (Capybara, Owl, Cat) | 2 (Capybara, Owl) |
| Routing | Capybara is a pure router | No router; Capybara is the entry point | No router; Capybara is the entry point |
| Implementation | Offloaded to a separate agent (`Otter`) | Done by Capybara itself | Done by Capybara itself |
| Simple / non-technical | Handled by a lightweight helper (`Squirrel`) | Handled by Capybara directly | Handled by Capybara directly |
| Code review | Owl | Owl | Owl |
| Comment/docstring review | Part of Owl's review | Cat (dedicated pass, after Owl or directly for comment/docstring-only) | Part of Owl's review |
| Context per request | Fresh isolated context for each implementation | Warm, carry-over context between follow-ups | Warm, carry-over context between follow-ups |
| Handoffs | More (router → builder → reviewer) | Fewer (builder+orchestrator → Owl → Cat) | Fewest (builder+orchestrator → Owl) |
| Best for | Specialized implementers, strict context isolation | Generalist implementer, iterative multi-step work, clean docs | Generalist implementer, minimal review overhead |

## Fun facts 🐣

| Role | Animal | Why it fits |
| --- | --- | --- |
| Entry point + Implementer | Capybara 🦫 | Calm, friendly, and sociable. Comfortable doing the work itself and coordinating the review without the drama. |
| Code reviewer | Owl 🦉 | Classic symbol of wisdom and sharp observation. Spots sneaky issues and keeps everything in check. |
| Comment, docstring, and docs prose reviewer | Cat 🐱 | Fastidious groomer. Spends much of its day grooming its coat until every hair lies just right; grooms comments, docstrings, and docs until every word earns its place. (Trio only) |

> The original squad also had **Otter** 🦦 (the playful, tool-skilled builder) and **Squirrel** 🐿️ (the quick, nimble helper). Both were folded into Capybara here; one generalist builder is enough until you need specialists. **Cat** 🐱 is new to this simplified repo, added for the Trio mode's dedicated comment/docstring pass.

## How to use

- Start a session with `Capybara` (Trio, default) or `Capybara Duo` (Duo, no Cat pass).
- Ask naturally:
  - Technical request example: "Add endpoint X with validation and tests."
  - Non-technical request example: "Explain this repository architecture."
- `Capybara` handles it directly. For technical tasks, Trio runs the Owl loop then the Cat loop; Duo runs only the Owl loop.
- Reports are generated under `.github/temp_reports/` per iteration. The installer keeps them out of commits through your global git excludes file (see [Report artifacts](#report-artifacts)).

## Report artifacts

During technical tasks, expect:

- `implementation_{iteration}.md` (from Capybara)
- `{label}_{iteration}.log` (from Capybara, one verification log per command, for example `tests_1.log`)
- `review_{iteration}.md` (from Owl)
- `docstring_review_{iteration}.md` (from Cat, Trio only)

inside:

- `.github/temp_reports/{timestamp_objective}/`

This creates a lightweight audit trail of what was implemented, how it was verified, and what was reviewed.

### Verification logs

Owl does not repeat a verification run that a fresh log already covers. Each test run, lint run, and docs build writes its own log, `{label}_{iteration}.log` in the report folder, holding the exact command, its complete output, and its exit code. Capybara lists the logs in the implementation report. Capybara never writes a log from earlier output and changes no file the change touches while a run is in progress, so a log's modified time marks the end of a run on unchanged code. These commands give the same result on the same code, so Owl reads a log instead of re-running its command, as long as the log was written after the last change to every changed file. Owl runs a command itself when its log is missing, stale, or incomplete, and runs what the logs do not cover, such as the tests of a module the change affects that Capybara did not run. The logs are kept with the other reports and never deleted.

### Keeping reports out of commits

The reports are local working files, but a project `.gitignore` rule would reach every contributor, including the ones who never use the squad. The installer therefore adds the entry to your **global git excludes file**, which only your machine reads:

- **Which file**: the file your global git config's `core.excludesFile` names, including a value set in a file the global config includes. When it is unset, git reads `%XDG_CONFIG_HOME%\git\ignore`, or `.config\git\ignore` in git's home folder (normally `%USERPROFILE%`) when `XDG_CONFIG_HOME` is unset too. The installer asks git for that path, creates the file when missing, and never changes your git config. A `core.excludesFile` set only in the system config is not consulted.
- **What it adds**: a marker comment and `**/.github/temp_reports/`, which ignores the reports at a repository root and in nested project folders, in every repository and worktree on the machine. When the file already holds `**/.github/temp_reports/` (or the same without the trailing slash) without the marker, the installer adds nothing. A root-anchored line such as `.github/temp_reports/` covers only repository roots, so the installer still adds its entry next to it.
- **When it skips**: the installer warns, skips the entry, and installs everything else when git is not on `PATH`, when git cannot read its config or resolve its home folder, when `core.excludesFile` is empty (git then reads no global excludes file) or a relative path (git resolves it against each repository), or when the excludes path is a folder or a read-only file that would need a write.
- **When it applies**: any install that includes the agents component, at either level, unless you pass `-TempReportsExclude Skip` or answer no in the menu. Skills-only and hooks-only installs leave the file alone.
- **Uninstall**: an uninstall that includes the agents removes only the marked pair, so your own lines stay. The entry is shared by every install level, so uninstalling the agents at one level removes it for all of them. Pass `-TempReportsExclude Skip` to that uninstall to keep it, or re-run the install to restore it.

Ignoring the folder does not untrack reports that were committed before. Remove them from the index once in that repository, then commit:

```powershell
git rm -r --cached .github/temp_reports
```

## Customization

Common tweaks you can make:

- Change the subagent model and reasoning effort: re-run the installer with the same component and level to rewrite the installed Capybara files and the delegation guard script, or edit the model and reasoning effort values inside the Subagent Delegation Rules of the installed `Capybara` and `Capybara Duo` files and the six constants in the installed guard script. The effort values must be one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`
- Pin a tool list in frontmatter (`tools:`) if you want to restrict access. The shipped agents omit `tools:` and inherit the harness defaults, so SDK tool renames cannot break them
- Switch between Trio (`Capybara`) and Duo (`Capybara Duo`)
- Adjust code review strictness in `Owl`
- Adjust comment/docstring review strictness in `Cat`
- Add an iteration cap to the review loops in `Capybara` and `Capybara Duo` (default: uncapped)
- Adapt tone/style prompts

## Official references

- <https://code.visualstudio.com/docs/agent-customization/custom-agents>
- <https://code.visualstudio.com/docs/agent-customization/agent-skills>
- <https://code.visualstudio.com/docs/agent-customization/hooks>
- <https://code.visualstudio.com/docs/agents/run/subagents>
- <https://code.visualstudio.com/docs/agents/run/tools>
- <https://docs.github.com/en/copilot/reference/hooks-reference>
- <https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#custom-agents-reference>
- <https://agentskills.io/specification>

## License

MIT (see `LICENSE`).
