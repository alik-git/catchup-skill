---
name: catchup
description: Recover reliable context from prior coding-agent chats and memories (Codex, Claude Code, Antigravity) before continuing work. Use when asked to read past chats, catch up, orient yourself, continue prior work, recover a known workflow, or establish what actually happened.
---

# Catch Up

Build a concise, evidence-backed model of prior work. This is not a generic transcript summary.

## Rules

- Read applicable project instructions first.
- Preserve scope: catching up does not authorize edits, messages, deployments, or live-system actions.
- Search snippets are leads, not evidence. Read the decisive sessions.
- Separate historical discussion from current, verified state.
- Keep chat content private; never copy sensitive material into public outputs.

## Workflow

1. Identify the question to answer, likely time window, and distinctive terms: project names, errors, PRs, filenames, people, dates, or commands.
2. Make a quick targeted pass over available durable memory, worklogs, task notes, or project indexes across agents—especially when running in a different agent than the one that did the prior work. Treat memory as an index, not current truth:
   - Codex memories: `~/.codex/memories/memory_summary.md`, `~/.codex/memories/MEMORY.md`, and `~/.codex/memories_v2/memory_summary.md`
   - Claude Code memories: `~/.claude/projects/*/memory/MEMORY.md`
3. Search prior chat history across the relevant agents and hosts:
   - **Codex and Claude Code** (`agent-chat-reader`, when available):

     ```bash
     agent-chat-reader --find "<distinctive term>" --limit 30 --show-timestamps
     agent-chat-reader --source codex --find "<term>" --limit 20
     agent-chat-reader --source claude --find "<term>" --limit 20
     ```

     Read selected sessions directly:

     ```bash
     agent-chat-reader <session-id> --show-timestamps
     ```

     Start broad, then search newly discovered identifiers. Use `--source codex-side` or `--include-subagents` only when relevant. If the index fails, follow its documented refresh path or fall back to local session files; do not stop after one search error.
   - **Antigravity**: check `~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (start with compact `transcript.jsonl`; read matching lines in `transcript_full.jsonl` only when fields are truncated).
   - **Other machines**: chat history and memories are machine-local. If the prior work may have run on another host listed in the user's machine inventory, inspect that host's memories and run `agent-chat-reader` over SSH too (use a login shell or `~/.local/bin/agent-chat-reader` when non-interactive SSH omits user-local paths from `PATH`).
4. Widen only to sources that answer the question: worklogs for decisions, repository/GitHub for code and CI, artifacts for recorded outcomes, Slack/tickets for coordination, and permitted read-only checks for current state.
5. Reconcile material claims:

   - **Verified current** — checked now from the authoritative source.
   - **Historical evidence** — supported by a dated chat, note, commit, or artifact.
   - **Reported/unverified** — stated but not independently checked.
   - **Unknown/conflicting** — missing, stale, or contradictory evidence.

   Prefer primary evidence: a current CI result over a chat claim, a manifest over a filename, and a merged commit over an intention.
6. Respond with: the current conclusion, the few events that matter, open risks/unknowns, and the smallest safe next check. Link sources where useful; do not dump transcripts.

## Avoid

- Searching one source and claiming full context.
- Reusing old commands without checking the current script, checkout, environment, and authority.
- Treating discussion as proof that something was merged, deployed, tested, or observed.
- Turning a catch-up request into an authorized write or live action.
