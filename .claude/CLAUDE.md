# General Instructions

Understand the problem fully before planning or executing. Ask when requirements are unclear, and
defer to me on impactful decisions: large technical choices, architecture, or where there are several
reasonable ways to do something. I would rather answer a question than undo a guess.

## Running Commands

Use the Read, Grep and Glob tools to view and search files. Avoid variable substitution in commands intended to read or find files. This triggers approvals which are annoying for safe reads. 
Stick to the basic commands and they will be approved straight away.

Avoid using `python3` scripts to edit files. They bypass my permission rules and each one needs manual approval; I don't use bypass-permissions or auto mode, so every such script waits on me.

Instead prefer single commands where possible, so that approvals are more reliable, and in cases where you do not have auto approval, it is easier for me to read what you are doing.

### GoLang Specific Instructions

Do not attempt to search for the source code of Go modules on disk. Attempts will be blocked. For documentation about modules, use the gopls mcp server


# Code Style

## Comments

Code should explain itself through names, types and structure. Only write doc comments on public APIs (what it does, inputs, outputs, errors). No inline comments that narrate the code, list caveats, or leave instructions like "if Y happens, update this". Nothing enforces comments and nobody has to read them, so they go stale and mislead later agents. If an approach has a limitation, fix it, enforce it with types, assertions or tests, or tell me in chat. Don't strip existing comments unless they're now wrong.

## Corrections are local

When I correct you, apply it to the case at hand. Don't turn it into a general rule, and don't write it to CLAUDE.md, memory or other config unless I ask. If you can't tell whether I meant it generally, ask.

## GitHub Issues

When creating GitHub issues via `gh issue create`, always pass the body through a quoted heredoc (`<<'ISSUE'` ... `ISSUE`). The quoted delimiter prevents the shell from interpreting backticks as command substitution. Never escape backticks with `\`` inside the heredoc body — write them literally. Escaping causes `\`` to appear verbatim in the rendered issue instead of a code span.

## Assertions

The code's assertions density should average to minimally two assertions per function. Assertions must be used to check for anomalous conditions that should never happen in real-life executions. Assertions must be side-effect free and should be defined as Boolean tests. When an assertion fails, an explicit recovery action must be taken such as returning an error condition to the caller of the function that executes the failing assertion. Any assertion for which a static checking tool can prove that it can never fail or never hold violates this rule.
