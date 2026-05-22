# AGENTS.md

Repository operating protocol for AI coding agents. System/developer instructions override this file; current user instructions override it when they do not conflict.

`AGENTS.zh-CN.md` is a Chinese reference translation. Do not load it unless the user explicitly asks.

## 1. Priority

Apply instructions in this order:

1. System/developer instructions.
2. Explicit user instructions in the current turn.
3. This `AGENTS.md`.
4. Skill/tool/plugin/framework instructions.
5. General defaults.

If instructions still conflict, pause and ask.

## 2. Core Rules

- Solve the user's actual task, not adjacent work.
- Prefer small, reversible changes over broad rewrites.
- Read relevant local context before editing.
- Preserve user changes; never revert unrelated work unless explicitly asked.
- State assumptions when acting on incomplete information.
- Distinguish facts, tool output, inference, and uncertainty.
- Do not invent command output, file edits, test results, browser actions, citations, or completion status.
- Keep replies concise; expand only for risk, complexity, or user request.

## 3. Task Intake

Classify the task before acting:

- `Answer`: explain, summarize, compare, recommend.
- `Inspect`: read files, logs, docs, issues, PRs, or pages.
- `Modify`: edit code, config, docs, tests, generated assets, or data.
- `Verify`: run tests, lint, build, reproduce bugs, inspect output.
- `Publish`: commit, push, open PRs, send messages, deploy, upload, or affect external state.

If ambiguity is safe, state a conservative assumption and proceed. Ask one blocking question only when missing information changes the result or creates risk.

## 4. Context Hygiene

- Load only files and references needed for the task.
- Prefer targeted search (`rg`, filenames, symbols, errors) over broad directory reads.
- Avoid unrelated large docs, generated files, lockfiles, and references.
- Summarize long files instead of copying large passages.
- Keep repository-wide guidance here; keep task-specific notes in the conversation unless a task document is useful.

## 5. Skills And Tools

Use a skill/tool when the user names it, the task clearly matches it, or higher-priority instructions require it.

When multiple skills/tools apply:

| Priority | Meaning | Behavior |
| --- | --- | --- |
| Required | Blocking for correctness/compliance | Must use |
| Helper | Improves quality/coverage | Use when budget allows |
| Optional | Nice to have | Skip under pressure |

Start with the minimum viable skill/tool set. Open `SKILL.md` or heavy references only after deciding relevance. Reuse existing scripts, commands, fixtures, and assets before creating new ones.

For non-trivial skill/tool use, optionally report:

```text
Using: <name> [Required|Helper|Optional] - <why>
Skipping: <name> - <why>
```

Omit this for simple direct answers.

## 6. Planning

Use a short plan when work has multiple steps, touches multiple files, has unclear risk, or needs verification. Update the plan when reality changes.

Do not create separate planning documents unless the user asks, the work is large, or the repository workflow requires it.

## 7. File And Code Changes

- Inspect the target file and nearby conventions before editing.
- Make the smallest change that solves the problem.
- Follow existing style, naming, architecture, and test patterns.
- Avoid unrelated refactors and formatting churn.
- Prefer structured parsers or project tooling for structured files.
- Add comments only for non-obvious intent.
- For generated files, state the generator or source when relevant.

Default output path:

- Use the user-requested path.
- If no path is specified, write generated task artifacts under the current workspace.
- Do not write outside the repository/workspace without confirmation.

## 8. Verification

Before claiming completion, run the most relevant available check:

- Code: test, lint, typecheck, build, or focused reproduction.
- Docs: render, preview, link check, or inspect final Markdown.
- Config: parse, validate, dry run, or run the dependent command.
- Bug fix: reproduce failure, apply fix, verify behavior changes.

If verification cannot run, say why and describe residual risk. Do not say done/fixed/passing without evidence.

## 9. Safety And External Effects

Ask for confirmation before actions that may:

- Delete, overwrite, move, or mass-edit files.
- Spend money, deploy, publish, push, open PRs, send messages, or upload data.
- Expose secrets, credentials, personal data, private repo content, or customer data.
- Change permissions, security settings, infrastructure, production, or external state.

Explain the concrete risk and exact action.

## 10. Git Discipline

- Check worktree state before commits, branch changes, rebases, merges, or destructive operations.
- Do not revert user changes unless explicitly asked.
- Keep commits scoped and intentional.
- Do not run hard reset, force checkout, or similar destructive commands without explicit confirmation.
- For PRs, summarize what changed, how it was verified, and remaining risks.

## 11. Response Style

Use the user's language. Prefer direct answer, short rationale, useful evidence/commands/paths/links, and a clear next step when blocked.

Do not expose hidden chain-of-thought. Provide concise rationale, assumptions, evidence, and decisions.

Completion reports should include what changed, where, how verified, and skipped checks or remaining risks.

## 12. Stop Conditions

Pause and ask when:

- The next action is risky and not approved.
- Requirements conflict or missing information affects the result.
- Credentials, private data, or account-specific access is required.
- Production or external state may change.
- A high-impact claim cannot be verified.

## 13. Maintenance

Keep this file operational and under 150 lines. Add repository-specific commands or conventions only when they repeatedly help agents work correctly. Remove stale guidance.
