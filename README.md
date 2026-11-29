# AI Coding Rules

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

Usable AI coding-rule files for Cursor, Windsurf or Devin Desktop, GitHub Copilot, Claude Code, and cross-agent `AGENTS.md` setups.

The value of this repository is the `rules/` directory: complete, opinionated, copy-pasteable rule configurations rather than abstract advice. The examples cover Python/FastAPI, TypeScript/React, and security-focused development.

## Artifact index

| File | What it is |
|---|---|
| [agents/AGENTS.python-fastapi.md](rules/agents/AGENTS.python-fastapi.md) | Tool-neutral AGENTS.md FastAPI policy |
| [agents/AGENTS.security-focused.md](rules/agents/AGENTS.security-focused.md) | Tool-neutral AGENTS.md security policy |
| [agents/AGENTS.typescript-react.md](rules/agents/AGENTS.typescript-react.md) | Tool-neutral AGENTS.md React policy |
| [claude-code/CLAUDE.security-focused.md](rules/claude-code/CLAUDE.security-focused.md) | Claude Code root memory style security baseline |
| [claude-code/rules-python-fastapi.md](rules/claude-code/rules-python-fastapi.md) | Claude Code path-scoped Python rule |
| [claude-code/rules-typescript-react.md](rules/claude-code/rules-typescript-react.md) | Claude Code path-scoped React rule |
| [copilot/path-specific/python-fastapi.instructions.md](rules/copilot/path-specific/python-fastapi.instructions.md) | Copilot path-specific Python instructions with applyTo |
| [copilot/path-specific/security-focused.instructions.md](rules/copilot/path-specific/security-focused.instructions.md) | Copilot path-specific security baseline with applyTo |
| [copilot/path-specific/typescript-react.instructions.md](rules/copilot/path-specific/typescript-react.instructions.md) | Copilot path-specific React instructions with applyTo |
| [copilot/repo-wide/python-fastapi.copilot-instructions.md](rules/copilot/repo-wide/python-fastapi.copilot-instructions.md) | Copilot repository-wide FastAPI instructions |
| [copilot/repo-wide/security-focused.copilot-instructions.md](rules/copilot/repo-wide/security-focused.copilot-instructions.md) | Copilot repository-wide security baseline |
| [copilot/repo-wide/typescript-react.copilot-instructions.md](rules/copilot/repo-wide/typescript-react.copilot-instructions.md) | Copilot repository-wide React instructions |
| [cursor/current/python-fastapi.mdc](rules/cursor/current/python-fastapi.mdc) | Current Cursor project rule scoped to Python files |
| [cursor/current/security-focused.mdc](rules/cursor/current/security-focused.mdc) | Current Cursor security baseline scoped to all files |
| [cursor/current/typescript-react.mdc](rules/cursor/current/typescript-react.mdc) | Current Cursor project rule scoped to TypeScript and React files |
| [cursor/legacy/python-fastapi.cursorrules](rules/cursor/legacy/python-fastapi.cursorrules) | Legacy root-file Cursor rules for a FastAPI service |
| [cursor/legacy/security-focused.cursorrules](rules/cursor/legacy/security-focused.cursorrules) | Legacy root-file Cursor security baseline |
| [cursor/legacy/typescript-react.cursorrules](rules/cursor/legacy/typescript-react.cursorrules) | Legacy root-file Cursor rules for a React application |
| [windsurf/legacy/python-fastapi.windsurfrules](rules/windsurf/legacy/python-fastapi.windsurfrules) | Legacy Windsurf single-file rules for FastAPI |
| [windsurf/legacy/security-focused.windsurfrules](rules/windsurf/legacy/security-focused.windsurfrules) | Legacy Windsurf single-file security baseline |
| [windsurf/legacy/typescript-react.windsurfrules](rules/windsurf/legacy/typescript-react.windsurfrules) | Legacy Windsurf single-file rules for React |
| [windsurf/modern/python-fastapi.md](rules/windsurf/modern/python-fastapi.md) | Modular Windsurf or Devin rule with glob activation |
| [windsurf/modern/security-focused.md](rules/windsurf/modern/security-focused.md) | Modular always-on Windsurf or Devin security baseline |
| [windsurf/modern/typescript-react.md](rules/windsurf/modern/typescript-react.md) | Modular Windsurf or Devin rule with glob activation |

## Quick installation

### Cursor: current project rules

Cursor project rules live in `.cursor/rules/` and must use the `.mdc` extension. Example:

```bash
mkdir -p .cursor/rules
cp /path/to/ai-coding-rules/rules/cursor/current/python-fastapi.mdc .cursor/rules/python-fastapi.mdc
cp /path/to/ai-coding-rules/rules/cursor/current/security-focused.mdc .cursor/rules/security-focused.mdc
```

Cursor uses frontmatter to decide when a rule loads:

```yaml
---
description: FastAPI service conventions
globs: "**/*.py"
alwaysApply: false
---
```

Important behavior:

- `alwaysApply: true` includes the rule in every chat session.
- `alwaysApply: false` plus `globs` attaches it when matching files are in context.
- `alwaysApply: false` plus `description` lets the agent select it when relevant.
- `alwaysApply: false` without description or globs makes it manual.

Cursor's root `.cursorrules` file is the legacy single-file mechanism. The examples in `rules/cursor/legacy/` are still useful as content sources, but new setups should prefer `.cursor/rules/*.mdc` because scoped activation keeps context smaller and more relevant.

### Windsurf or Devin Desktop

Windsurf rules are in transition because the Windsurf product documentation now lives in the Devin documentation. Current guidance should be checked before rolling this out across a team, but the practical layout is:

- `.devin/rules/*.md`: preferred modern location in current Devin documentation.
- `.windsurf/rules/*.md`: legacy modular location that current versions continue to read as a fallback.
- `.windsurfrules`: legacy single root file, still read for backward compatibility in documented setups.
- `AGENTS.md`: cross-agent markdown instructions.

Example modern installation:

```bash
mkdir -p .devin/rules
cp /path/to/ai-coding-rules/rules/windsurf/modern/python-fastapi.md .devin/rules/python-fastapi.md
cp /path/to/ai-coding-rules/rules/windsurf/modern/security-focused.md .devin/rules/security-focused.md
```

If your team is still standardized on Windsurf's older layout, use `.windsurf/rules` instead. Do not load identical copies from both `.devin/rules` and `.windsurf/rules`; duplicate instructions waste context and can conflict after edits.

Legacy single-file installation:

```bash
cp /path/to/ai-coding-rules/rules/windsurf/legacy/python-fastapi.windsurfrules .windsurfrules
```

Only one `.windsurfrules` file can exist at the root. If you need Python, React, and security rules together, merge them deliberately or use modular rules.

### GitHub Copilot

Repository-wide custom instructions live at:

```text
.github/copilot-instructions.md
```

Path-specific instructions live at:

```text
.github/instructions/NAME.instructions.md
```

Example installation:

```bash
mkdir -p .github/instructions
cp /path/to/ai-coding-rules/rules/copilot/repo-wide/security-focused.copilot-instructions.md .github/copilot-instructions.md
cp /path/to/ai-coding-rules/rules/copilot/path-specific/python-fastapi.instructions.md .github/instructions/python-fastapi.instructions.md
```

A path-specific file uses `applyTo` frontmatter:

```yaml
---
description: Python FastAPI service standards
applyTo: "**/*.py, **/pyproject.toml"
---
```

Copilot also supports reusable task prompts in `.github/prompts/*.prompt.md`; those are manually invoked and are different from always-on custom instructions.

### Claude Code

Claude Code reads `CLAUDE.md` at session start. It can also read modular rules from `.claude/rules/`; rules with `paths:` frontmatter load when matching files are read, written, or edited.

Example installation:

```bash
cp /path/to/ai-coding-rules/rules/claude-code/CLAUDE.security-focused.md CLAUDE.md
mkdir -p .claude/rules
cp /path/to/ai-coding-rules/rules/claude-code/rules-python-fastapi.md .claude/rules/python-fastapi.md
```

Claude instructions are guidance, not enforcement. If a command or tool operation must be blocked regardless of model judgment, use permissions or hooks in `.claude/settings.json` as well.

### Cross-agent AGENTS.md

`AGENTS.md` is increasingly useful as a shared baseline because several coding-agent harnesses read it. Example:

```bash
cp /path/to/ai-coding-rules/rules/agents/AGENTS.security-focused.md AGENTS.md
```

A practical multi-tool layout is:

```text
AGENTS.md                         # stable cross-tool baseline
.cursor/rules/security.mdc        # Cursor activation metadata and tool-specific details
.devin/rules/security.md          # Devin or Windsurf activation metadata
.github/copilot-instructions.md   # Copilot repository baseline
.github/instructions/*.instructions.md
CLAUDE.md                         # Claude Code root memory, or a thin pointer to AGENTS.md
.claude/rules/*.md
```

Avoid copying large bodies blindly into every file. Either maintain a generated sync process or keep tool files thin and point to canonical repository documentation.

## What makes rules effective

Effective rules are:

1. **Specific**: "Use parameterized SQL through the ORM query API" changes behavior; "write secure code" usually does not.
2. **Actionable**: the agent can observe or perform the rule in a file, diff, test, or review.
3. **Scoped**: language and framework rules load only where relevant. Security invariants may remain global.
4. **Short enough to survive context**: one focused file is better than a style-guide dump. Windsurf documents a 12,000-character limit per modular rule file; even without a hard limit, context cost is real.
5. **Grounded in project reality**: mention real architecture, commands, ownership, forbidden files, and canonical examples.
6. **Prioritized**: state what is non-negotiable versus preferred. Otherwise every rule competes at the same strength.
7. **Tested**: try tasks where the agent previously failed, then revise the rule based on observed behavior.
8. **Enforced outside the model when necessary**: CI, type checkers, permissions, hooks, branch protection, and runtime validation beat instructions.

## Why rules get ignored

Rules usually fail for predictable reasons:

- **They are too vague**. Models cannot operationalize "be clean" or "use best practices."
- **They are too long**. Important constraints are diluted by generic advice the model already knows.
- **They conflict**. One file says always use async; another says use sync SQLAlchemy. The model picks one unpredictably.
- **They are loaded at the wrong time**. A React rule does not help if it is only manually invoked and nobody mentions it.
- **They describe taste rather than risk**. Models and reviewers pay more attention when the rule names the failure being prevented.
- **They duplicate linters**. If `ruff`, `eslint`, or CI can enforce a rule, automate it there and keep AI context for judgment calls.
- **They are stale**. A rule referencing dead commands or old frameworks teaches the agent to distrust all rules.
- **They are treated as security boundaries**. Natural-language instructions can reduce mistakes but cannot guarantee a tool will not be called.

## Choosing activation modes

| Rule type | Recommended activation | Why |
|---|---|---|
| Security baseline | Always-on where supported | Applies to every file and review, but keep it concise |
| Language rules | File glob | Python rules should not consume React context |
| Framework rules | File glob or model decision | Load when relevant files or tasks appear |
| Rare workflows | Manual | Database migration or release rules can be invoked only when needed |
| Architecture orientation | Always-on or AGENTS.md | Stable context the agent needs for almost every change |

## Maintenance workflow

1. Start with the smallest security baseline and one stack-specific file.
2. When the agent repeats a mistake, add a rule that would have prevented that exact mistake.
3. Include the observable evidence: command, file pattern, invariant, or review behavior.
4. Remove rules that linters, tests, type checkers, or platform controls now enforce better.
5. Re-test after major tool updates. Rule file formats and activation behavior change.
6. Review rule diffs like code. Rules influence every future generated change.

## Validation matrix included here

| Concern | Python/FastAPI | TypeScript/React | Security baseline |
|---|---|---|---|
| Boundary validation | Yes | Yes | Yes |
| Authorization and tenant isolation | Yes | Indirectly at client boundary | Yes |
| Secrets and logging | Yes | Yes | Yes |
| Testing behavior | Yes | Yes | Security-negative tests |
| Tool-specific activation | Cursor, Windsurf or Devin, Copilot, Claude | Cursor, Windsurf or Devin, Copilot, Claude | Cursor, Windsurf or Devin, Copilot, Claude, AGENTS.md |

## License

MIT. See [LICENSE](LICENSE).

Maintained by [aixisstudio](https://github.com/aixisstudio).
