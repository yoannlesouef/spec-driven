# Spec-Driven + Prompt-Driven Development — Best Practices

A development philosophy where every feature begins with a written specification and every Claude interaction is guided by a structured prompt. The goal: reduce ambiguity, improve traceability, and make AI assistance predictable and auditable.

---

## 1. Core Principles

### Spec First, Code Second
Write the spec before touching any code. A spec answers:
- What problem does this solve? (user story / job-to-be-done)
- What are the acceptance criteria? (testable, binary pass/fail)
- What is explicitly out of scope?
- What are the edge cases?

### One Feature = One Spec = One Branch = One PR
Keep changes small and reviewable. A feature that can't be described in one spec file is too large — split it.

### Prompts Are Code
Treat prompts like source files: version them, review them, reuse them. A prompt encodes how to use Claude on a specific task. Store them in a `/prompts` directory alongside the code.

### Verify Before Merging
Every spec should define how to verify the implementation. Claude can run tests, check output, and confirm acceptance criteria. If there is no way to verify, the spec is incomplete.

### Don't Implement Beyond the Spec
No speculative abstractions. No "nice to have" additions. Implement exactly what the spec requires — nothing more.

---

## 2. Workflow

**Step 1 — Write the spec**
Create `specs/features/<feature-name>.md`. Include: goal, user story, acceptance criteria, out-of-scope, data model changes, API changes, and verification steps.

**Step 2 — Review the spec**
Read it as if you were implementing it cold. Is it unambiguous? Could two developers implement it differently? If yes, tighten it.

**Step 3 — Open a branch**
```bash
git checkout -b feature/<feature-name>
```

**Step 4 — Use the implement-feature prompt**
Open `prompts/implement-feature.md` and fill in the feature name. Paste it into Claude. This primes Claude with the right context, constraints, and conventions before it writes any code.

**Step 5 — Explore → Plan → Code**
Let Claude read the spec and relevant files first (explore). Then ask Claude to produce a plan before writing code (Plan Mode). Review the plan. Only then proceed to implementation.

**Step 6 — Write tests alongside implementation**
Tests are not optional or deferred. Each acceptance criterion maps to at least one test. Claude can write both simultaneously.

**Step 7 — Verify**
Run the verification steps from the spec. If Claude wrote the tests, have it run them and confirm they pass.

**Step 8 — PR + review**
Use `prompts/review.md` before opening the PR. The PR description should reference the spec file.

---

## 3. CLAUDE.md — Your Project Constitution

`CLAUDE.md` is loaded into every Claude Code session automatically. It is the single most important lever for making Claude behave consistently.

**What to put in CLAUDE.md:**
- Stack and key commands (install, dev, test, build)
- Conventions (naming, file structure, import style)
- What to avoid (anti-patterns specific to this project)
- Pointers to specs and prompts directories
- Verification commands Claude should run before considering a task done

**What NOT to put in CLAUDE.md:**
- Feature-specific instructions (those go in the feature spec)
- Temporary or in-progress notes (those go in your task tracker)
- Code patterns that are already obvious from the codebase

---

## 4. Writing Effective Prompts

Structure every implementation prompt with:
1. **CONTEXT** — what part of the codebase, what the current state is
2. **TASK** — what needs to be done (link to the spec)
3. **CONSTRAINTS** — what Claude must not do (no new deps, no schema changes, etc.)
4. **VERIFICATION** — how to confirm success (test command, expected output)

**Tips:**
- Reference files by path. Claude reads them; don't copy-paste contents.
- Mention the branch name so Claude can verify it's on the right one.
- If the task has multiple steps, list them explicitly — don't assume Claude will infer the order.
- Use Plan Mode (`/plan`) to separate analysis from implementation. Review the plan before approving execution.

---

## 5. Context Management

Context window is the main bottleneck in long sessions.

- Use `/clear` between unrelated tasks to avoid cross-contamination.
- Use subagents (Agent tool) for broad exploration — they don't pollute the main context.
- Keep prompts focused. One prompt = one task.
- Don't paste large file contents into the prompt — reference the path and let Claude read it.
- `CLAUDE.md` is always loaded, so put stable project context there instead of repeating it in every prompt.

---

## 6. Common Failure Patterns to Avoid

- **Asking Claude to implement before specifying acceptance criteria**
  → Claude will make assumptions; they will be wrong for your use case.

- **Giving Claude too much freedom** ("build the search feature")
  → Spec-driven means Claude executes a spec, not invents one.

- **Skipping the plan step for complex tasks**
  → Plan Mode exists for a reason. Use it for anything non-trivial.

- **Not providing a way to verify**
  → If there are no tests and no expected output, Claude cannot confirm it is done. It will hallucinate correctness.

- **Letting context accumulate across unrelated tasks**
  → Clear the context between tasks. Start fresh with a focused prompt.

- **Writing specs after the fact**
  → Specs written after implementation are just documentation. They don't guide anything. Write them before.

---

## 7. Useful Links — Official Documentation

| Resource | Description |
|---|---|
| [Claude Code — Best Practices](https://code.claude.com/docs/en/best-practices.md) | Core workflow, context management, prompt tips |
| [Claude Code — Common Workflows](https://code.claude.com/docs/en/common-workflows.md) | Bug fixing, PRs, parallel sessions, and more |
| [Claude Code — Memory & CLAUDE.md](https://code.claude.com/docs/en/memory.md) | How to write effective persistent instructions |
| [Claude Code — How It Works](https://code.claude.com/docs/en/how-claude-code-works.md) | Agentic loop, tools, permissions, checkpoints |
| [Claude Code — Features Overview](https://code.claude.com/docs/en/features-overview.md) | Full feature list |
| [Claude Code — Plan Mode](https://code.claude.com/docs/en/permission-modes.md) | Safe analysis before implementation |
| [Claude Code — Skills](https://code.claude.com/docs/en/skills.md) | Reusable prompt workflows |
| [Claude Code — Sub-agents](https://code.claude.com/docs/en/sub-agents.md) | Delegating tasks, parallel execution |
| [Claude Code — MCP](https://code.claude.com/docs/en/mcp.md) | Connecting external tools |
| [Anthropic Blog](https://www.anthropic.com/blog) | News, research, and guides |
| [Anthropic Docs](https://docs.anthropic.com) | Full API and SDK documentation |

---

## 8. Useful Links — Community & Tutorials

| Resource | Description |
|---|---|
| [Claude Code GitHub](https://github.com/anthropics/claude-code) | Issues, examples, discussions |
| [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) | Code examples for Claude API + workflows |
| [Specification by Example](https://gojko.net/books/specification-by-example/) | Book concepts and free overview |
| [BDD Intro — Cucumber](https://cucumber.io/docs/bdd/) | Behavior-driven development and spec-driven testing |
| [Prompt Engineering Guide](https://www.promptingguide.ai/) | General best practices for prompting LLMs |
| [Learn Prompting](https://learnprompting.org/) | Open-source prompt engineering course |

---

## 9. Typical Project Structure

```
specs/
  PRD.md                  — Product requirements and goals
  architecture.md         — System design and stack decisions
  data-model.md           — Data schema definitions
  api.md                  — API contract
  features/               — One .md file per feature (the spec)

prompts/
  implement-feature.md    — Use this to start any implementation session
  debug.md                — Use this when debugging an issue
  review.md               — Use this before opening a PR

CLAUDE.md                 — Project constitution loaded into every session
```
