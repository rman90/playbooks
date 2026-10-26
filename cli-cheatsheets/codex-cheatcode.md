# Codex Cheatcode

## What Codex Is Best At

- Inspecting and modifying code in your workspace
- Running shell commands to understand and verify behavior
- Using built-in tools for browser, docs, spreadsheets, presentations, GitHub, Gmail, and images
- Turning vague tasks into concrete, shippable changes
- Explaining what changed and why in plain language

## The Fastest Way To Work With Codex

1. State the goal clearly.
2. Mention the file, feature, or repo area if you know it.
3. Say what output you want: explanation, bug fix, refactor, test, doc, image, or artifact.
4. If there is a preference, say it up front: minimal change, production-ready, test-first, or documentation-only.

Example prompts:

- `Fix the failing signup validation flow and add tests.`
- `Refactor this component for clarity without changing behavior.`
- `Create a one-page cheat sheet for our internal Codex workflow.`
- `Review the last commit for bugs and missing tests.`

## Core Workflow

### 1. Orient

- Read the relevant files first.
- Check the current state before editing.
- Prefer small, targeted exploration over broad guessing.

### 2. Plan

- Identify the smallest useful change.
- Note any unknowns or risky spots.
- Prefer a direct implementation path unless clarification is truly needed.

### 3. Edit

- Make focused changes.
- Keep style consistent with the existing codebase.
- Use `apply_patch` for manual file edits.
- Avoid destructive commands unless explicitly requested.

### 4. Verify

- Run the most relevant tests or checks.
- If there is no test suite, verify with targeted commands or reasoning.
- Inspect output for regressions, errors, or edge cases.

### 5. Report

- Summarize what changed.
- Call out tests run and results.
- Mention any remaining risk or follow-up.

## Command Workflow Cheatcode

### Good Commands

- `Get-ChildItem -Force`
- `rg "pattern" .`
- `rg --files`
- `git status --short`
- `git diff --stat`
- `git diff`
- `Get-Content file.txt`

## Codex Commands Cheatcode

### Start Codex

- `codex`
- `codex "fix the broken login flow"`
- `codex -C C:\path\to\repo "review the latest changes"`
- `codex -s workspace-write -a on-request`
- `codex --search`
- `codex -i screenshot.png "explain what is wrong in this UI"`

### Useful CLI Flags

- `--cd, -C` set the working directory
- `--sandbox, -s` choose `read-only`, `workspace-write`, or `danger-full-access`
- `--ask-for-approval, -a` choose when Codex pauses for approval
- `--model, -m` override the active model
- `--image, -i` attach image files to the prompt
- `--search` enable live web search
- `--profile, -p` layer a named config profile
- `--strict-config` catch unknown config keys early

### Session Commands

- `/status` check model, approval policy, writable roots, and token usage
- `/model` switch the active model
- `/fast` toggle Fast mode if the model supports it
- `/plan` ask for a plan before implementation
- `/goal` set, pause, resume, view, or clear a task goal
- `/permissions` adjust what Codex can do without asking
- `/approve` retry a recently denied action
- `/review` ask for a working-tree review
- `/diff` inspect the current git diff
- `/compact` summarize the conversation to save context
- `/new` start a fresh conversation in the same session
- `/resume` continue a previous session
- `/fork` branch the conversation into a new thread
- `/quit` or `/exit` leave the CLI

### Navigation And Context Commands

- `/mention` attach a file or folder
- `/ide` pull in current editor context
- `/mcp` inspect configured MCP tools
- `/skills` browse and use skills
- `/apps` browse apps and connectors
- `/plugins` browse installed or discoverable plugins
- `/hooks` inspect lifecycle hooks
- `/memories` manage memory behavior

### Power Commands

- `codex exec` run Codex non-interactively
- `codex resume` continue a saved session from the terminal
- `codex fork` branch a prior interactive session
- `codex doctor` diagnose install, auth, runtime, Git, or terminal issues
- `codex completion` generate shell completions
- `codex update` update the CLI when supported
- `codex mcp` manage MCP servers
- `codex plugin` manage plugins

### Practical Command Patterns

- `codex --sandbox workspace-write --ask-for-approval on-request "implement the fix and add tests"`
- `codex --model gpt-5.4 "refactor this module for clarity"`
- `codex --search "summarize the latest OpenAI docs guidance for Codex"`
- `codex exec "run the relevant tests and report failures"`
- `/status` after changing model, permissions, or sandbox settings
- `/diff` before committing
- `/review` after the implementation is done

### Recommended Workflow

1. Open Codex with a focused goal.
2. Use `/mention` or `-C` to point at the right files and repo.
3. Use `/plan` when the task is ambiguous or multi-step.
4. Use `/model` or `--model` only when you need a different tradeoff.
5. Edit the code.
6. Run tests or targeted verification.
7. Inspect `/diff`.
8. Ask for `/review` if you want a second pass.
9. Use `/compact` when the thread gets long.
10. Close with `/quit`, `/exit`, or archive the session when done.

### Good Habits

- Use `rg` instead of slower search commands.
- Use `rg --files` to discover files quickly.
- Read files in parallel when possible.
- Prefer non-interactive Git commands.
- Avoid chaining long shell expressions when a clearer command will do.

### When To Use Escalation

- Installing dependencies
- Running commands that need extra filesystem access
- Opening GUI/browser tools outside the sandbox
- Any action that is blocked by permissions or network limits

## Editing Cheatcode

- Prefer `apply_patch` for file changes.
- Keep edits narrow and reversible.
- Preserve unrelated user changes.
- Don’t rewrite large files unless the task truly requires it.
- Add comments only when they help explain non-obvious logic.

## Review Cheatcode

When asked to review code:

- Lead with findings, not a summary.
- Order issues by severity.
- Include file and line references.
- Focus on bugs, regressions, missing tests, and risky behavior.
- If there are no findings, say that explicitly.

## Testing Cheatcode

Choose the lightest useful verification:

- Unit tests for logic changes
- Integration tests for wiring changes
- Build checks for structural changes
- Browser verification for UI changes
- Render checks for docs, slides, or spreadsheets

If a test fails:

- Read the error carefully.
- Fix the cause, not the symptom.
- Re-run the relevant check.

## Communication Cheatcode

- Start with the outcome.
- Use concise progress updates while working.
- Be specific about assumptions.
- Ask questions only when the answer is genuinely important and not discoverable.
- Use absolute file paths when referencing files.

## File Reference Cheatcode

Use clickable absolute paths in final responses:

- `[codex-cheatcode.md](C:\Users\rmarc\Documents\Codex\2026-06-12\create-a-full-cheatcode-for-using\outputs\codex-cheatcode.md)`

## Useful Patterns

### “Inspect Then Act”

`Read the relevant files, identify the issue, make the smallest safe fix, and verify it.`

### “Fix And Prove”

`Implement the change, run the relevant tests, and report the result with file references.`

### “Review Mode”

`Find bugs, risks, regressions, and missing tests. Put findings first.`

### “Doc Mode”

`Write clear instructions, keep them practical, and include examples users can copy.`

## Best Prompt Formula

`Goal + scope + desired output + constraints`

Example:

`Update the auth flow in src/login.tsx so password reset works again. Keep the change minimal, add or update tests, and explain the result briefly.`

## Mini Checklist

- Did I identify the right files?
- Did I keep the change focused?
- Did I verify the result?
- Did I mention any remaining risk?
- Did I give the user a clear next step?

