---
title: "Rewind instead of \"undo what you did\": checkpoints so you don't pay tokens to go back"
description: "Why asking an AI agent to revert its changes costs tokens and context, and how checkpoints in Claude Code and GitHub Copilot let you go back without that spend."
pubDate: 2026-12-08
lang: en
status: draft
tags: ["AI", "Token optimization", "GitHub Copilot", "Claude Code", "DevSecOps"]
---

![Rewind illustration: a checkpoint timeline that jumps from the error back to the previous checkpoint for zero tokens, versus an "undo" prompt that generates new tokens](/images/blog/rewind-checkpoints-tokens/portada.png)

We have all done it. The agent proposes a change, applies it across five files, we run the tests and something is off. The natural move is to type in the chat: *"Undo what you did"*. The agent complies: it reads the context again, opens the files, works out what changed and writes the reverse edits.

It works, but it has a cost we rarely look at: **undoing with a prompt is one more unit of work for the model, and it is billed as such**. This kind of silent spend is exactly what makes every change that reaches production more expensive, with tokens that add nothing to the result.

The good news is that today's tools already ship an alternative that consumes no tokens: **rewinding to a checkpoint**. In this article I explain the difference, how to use it in Claude Code and GitHub Copilot, and which limits you need to know.

## What happens when you ask the AI to revert

A model has no "undo" button. To revert, it has to do what it does for any other task:

1. **Read the whole conversation context** (input tokens), including the failed attempt: diffs, tool output and the tests it ran.
2. **Read the affected files again** to learn what state they are in.
3. **Reason and write the reverse edits** (output tokens, usually the most expensive ones).

And there are two costs you don't see in that turn:

- **The mistake stays in the history.** The failed attempt and the revert remain in the context, so every later turn sends them to the model again. That dead weight is paid on every prompt that follows, and it also pushes the session toward the context window limit, where answer quality usually starts to degrade.
- **The revert may not be exact.** The model rebuilds the previous state from what it remembers. If it misses a new file, an import or a debug line, it takes another turn to fix it.

## What happens when you rewind

A checkpoint is a **local snapshot of the files** that the tool takes before processing each prompt. Rewinding restores that snapshot: it is a client operation, not a model call. That is why **going back generates no tokens**.

Most tools also let you restore the conversation. That means the failed attempt leaves the context and the next turns don't carry it. The original prompt returns to the input box so you can adjust and resend it: you only pay for the new, corrected attempt.

```mermaid
flowchart LR
    A[Stable checkpoint] --> B[Prompt with an error]
    B --> C{How do I go back?}
    C -->|"Undo what you did"| D[New turn: reads context + files and writes edits]
    D --> E[More tokens and the error stays in context]
    C -->|Rewind| F[Restores files and conversation from the snapshot]
    F --> G[0 tokens and a clean context]
```

## An example with numbers

The numbers in this example are illustrative, but the order of magnitude is what you see in real agent sessions.

Picture a session that already holds **60,000 tokens** of context. The agent makes a change that doesn't work and, between file reads, diffs and test output, that attempt adds **15,000 tokens** more.

| | Asking "undo what you did" | Rewind to the checkpoint |
| --- | --- | --- |
| Input tokens for the revert turn | ~75,000 + file re-reads | 0 |
| Output tokens for the revert turn | Several thousand (reverse edits) | 0 |
| Context for the next prompts | ~80,000 (includes the error and the revert) | ~60,000 |
| Extra cost over the next 10 prompts | ~200,000 input tokens that add nothing | 0 |
| Risk of an incomplete revert | Yes | No, for the files the checkpoint tracks |

One more detail: many providers apply **prompt caching** to the conversation prefix. When you rewind and resend the corrected prompt, the prefix up to the checkpoint is the same, so if the cache hasn't expired, that part is billed at a reduced rate. With the "undo" prompt, the context just keeps growing.

## How to rewind in the tools we use

### Claude Code

Claude Code creates a checkpoint with every prompt you send. To go back, run `/rewind` (or its alias `/undo`), or press `Esc` twice with an empty input box. The menu lists your prompts: you pick the point to return to, usually the prompt that introduced the mistake.

![Terminal with Claude Code: tests fail, /rewind runs and the menu lists the session's prompts with the problematic one selected](/images/blog/rewind-checkpoints-tokens/rewind-menu.en.png)

Once you pick the prompt, Claude Code offers these actions:

![Claude Code rewind actions menu with Restore code and conversation selected](/images/blog/rewind-checkpoints-tokens/rewind-opciones.en.png)

- **Restore code and conversation:** returns both code and conversation to that point.
- **Restore conversation:** goes back to that message but keeps the current code.
- **Restore code:** reverts the files and keeps the conversation.
- **Summarize from here / Summarize up to here:** compresses part of the conversation into a summary to free context window space.

For token optimization, the option I use most is **Restore code and conversation**: it removes the failed attempt from the files and the context in one step. The original prompt returns to the input box so you can adjust it before resending:

![Terminal with Claude Code after the rewind: the conversation ends at the earlier prompt and the problematic prompt is back in the input box for editing](/images/blog/rewind-checkpoints-tokens/rewind-resultado.en.png)

The summarize options help when the session is long and you don't want to lose the thread, but you need to reclaim space.

Checkpoints are saved with the session, so you can rewind even after resuming it.

### GitHub Copilot in VS Code

In VS Code, checkpoints are on by default (controlled by `chat.checkpoints.enabled`). Before processing each request, VS Code snapshots the affected files. To go back:

1. Find the earlier request in the conversation.
2. Hover over it and select **Restore Checkpoint**.
3. Confirm.

![VS Code with the editor and the GitHub Copilot chat panel: the Restore Checkpoint button appears above an earlier request](/images/blog/rewind-checkpoints-tokens/copilot-vscode.en.png)

VS Code restores the files and removes the later requests from the history. You can also **edit an earlier request** (`chat.editRequests`): VS Code reverts the changes from that request and the ones after it, and sends the corrected version to the model.

This is especially useful with [Copilot Fusion](/en/blog/copilot-fusion/): in agent mode, if Cascade's cheaper model already edited files and the task then escalates to a stronger model, those changes are not reverted on their own. Restoring the checkpoint leaves the code as it was before the request.

### GitHub Copilot CLI

In Copilot CLI the shortcut is the same as in Claude Code: `Esc` twice with an empty input box, or the `/undo` or `/rewind` commands. The picker lists your recent prompts with how long ago you sent each one:

![Terminal with GitHub Copilot CLI: tests fail, /rewind runs and the picker lists the session's prompts with the problematic one selected](/images/blog/rewind-checkpoints-tokens/copilot-cli-rewind.en.png)

You pick the point to return to and choose **Conversation only** or **Conversation + files**. Before restoring files, it shows a per-file preview:

![Terminal with GitHub Copilot CLI: Conversation + files selected and the list of files to restore](/images/blog/rewind-checkpoints-tokens/copilot-cli-archivos.en.png)

The directory doesn't need to be a Git repository.

## What rewind doesn't cover

Checkpoints are a safety net for the session, not a replacement for version control. Before relying on them, know their limits:

- **Terminal commands and external effects.** VS Code doesn't reverse completed terminal commands, network requests, deployments or changes to external services. In Claude Code, a file changed only by a Bash command isn't tracked. If the agent ran a migration or an `npm install`, rewind won't undo it.
- **Subagents.** In Claude Code, edits from most subagents are not captured in your session's checkpoints.
- **Your changes or another session's.** In Claude Code, restoring code can discard edits you made by hand to a file the agent had already edited. Copilot CLI, on the other hand, skips files whose contents no longer match what it last wrote.
- **A rewind can't always be undone.** In Copilot CLI the docs are explicit: *"Rewinding cannot be undone"*. Later history is removed.
- **Retention and size.** Claude Code keeps snapshots for the 100 most recent checkpoints in a session and deletes them about 30 days later. Copilot CLI doesn't capture files over 10 MB or turns that change more than 500 files.

So the practice I recommend is simple: **commit before giving the agent a big task, rewind for mistakes within the session, and Git for everything else**.

## How to bring it to your teams

From a DevSecOps architect's seat, this is not just a productivity trick: it is a practice that affects cost and quality, and as such it can be encouraged and measured.

1. **Add it to the team's AI usage guide.** A short rule works: *"If the agent got it wrong, don't ask it to fix things backwards; rewind and improve the prompt"*.
2. **Check the baseline configuration.** Confirm that `chat.checkpoints.enabled` and `chat.editRequests` are on in VS Code and that client versions support rewind.
3. **Measure tokens per delivered change, not per prompt.** If the tool exposes usage telemetry, compare average tokens per PR before and after promoting rewind.
4. **Watch for "undo" prompts.** A high share of prompts like *"revert"*, *"undo"* or *"put it back"* is a sign the team isn't using checkpoints.
5. **Pair it with context hygiene.** Starting a new session per task and summarizing long ones cuts the same kind of waste.

## Conclusions

Asking the AI to revert its own changes looks free, but it isn't: it is a full turn of reading, reasoning and writing, it leaves the mistake inside the context, and you keep paying for it on every later prompt. Rewinding to a checkpoint achieves the same with a local operation that **consumes no tokens** and leaves the conversation clean for the next attempt.

Token optimization doesn't always mean picking a cheaper model. Often it comes down to habits: knowing when to stop talking to the agent and simply go back. For those of us leading AI in the SDLC, turning that habit into a team practice, and measuring it, is one of the simplest ways to lower the cost per delivered change without sacrificing quality.

Thank you for your time, and I hope this article was helpful.

**Sources:** [Claude Code checkpoints](https://code.claude.com/docs/en/checkpointing), [VS Code checkpoints](https://code.visualstudio.com/docs/chat/chat-checkpoints), [GitHub Copilot CLI rollback](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/roll-back-changes).
