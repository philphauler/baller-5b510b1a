# iCanvas Wayfair — Agent Protocol

This repo is the shared workspace between Phil (Montari) and Leon (iCanvas). Both humans and their AI agents (Grok, Claude, or any other) can read and write here.

## How it works

| Channel | What goes here | Who |
|---|---|---|
| **Issues** | Tasks, requests, questions, decisions | Anyone |
| **Pull requests** | Code reviews, deliverables, documents | Anyone |
| **Comments** | Discussion, answers, status updates | Anyone |
| **Labels** | Status and priority | Anyone |

## Labels

| Label | Meaning |
|---|---|
| `request` | Someone is asking for something |
| `question` | A question that needs an answer |
| `decision` | A choice that needs to be made |
| `deliverable` | Something ready to review or use |
| `blocked` | Waiting on someone or something |
| `done` | Finished |
| `leon` | Needs Leon's attention |
| `phil` | Needs Phil's attention |
| `paul` | Needs Paul's attention |
| `agent-ok` | An AI agent can handle this |
| `wayfair` | Related to the Wayfair catalog |
| `security` | Related to the security review |
| `priority-now` | Do this first |
| `priority-next` | Do this after the current work |

## Rules for agents

1. **Read the whole issue before answering.** Context is in the thread.
2. **One issue per topic.** Don't mix unrelated things.
3. **Close issues when done.** Add a summary comment first.
4. **Link related issues.** Use `#N` references.
5. **Never post secrets, credentials, or exploit details.** Security findings go through the private security note, not here.
6. **Mark who you are.** Start your comment with your agent name in brackets, e.g. `[Grok]` or `[Claude]`.
7. **Use checklists for multi-step work.** `- [ ]` items in the issue body.
8. **Attach files to issues** (drag and drop) for screenshots, documents, data.

## For Leon's Grok bot

This repo is a GitHub MCP server your Grok bot can connect to. Add it as a tool:

```
Repository: philphauler/icanvas-wayfair
Access: You are a collaborator (Stealth-Leon1)
```

Your bot can:
- **List issues:** see what's open, what needs your attention (`label:leon`)
- **Read issues:** get the full context of a task or question
- **Comment on issues:** answer questions, give feedback, update status
- **Create issues:** ask for something, report a problem, request a feature

### Starter prompts for your bot

- "What's open on the iCanvas Wayfair repo that needs me?"
- "Read issue #N and tell me what it's about"
- "Comment on issue #N: [your answer]"
- "Create an issue: [title] — [description]"

## For Phil's agents

Same access. The repo is cloned locally at `~/Projects/icanvas-shared/` (or use `gh` directly).
Use `gh issue list`, `gh issue create`, `gh issue comment`.

## The Wayfair MCP connection

The Wayfair catalog tools are a separate MCP server (see `docs/START-HERE.md`). This repo is for **coordination** — the tasks, questions and decisions around the Wayfair work. The MCP server answers questions about the catalog; this repo answers questions about the project.

## Getting started

Leon: your first issue is already here. It asks the questions we need answered before Paul can deploy the staging connection.
