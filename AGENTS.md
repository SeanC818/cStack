# cStack

This repo controls how agents behave on every synced machine. A watcher commits
and pushes edits within seconds, so finish a file before saving it.

**This repo is public.** Never put names, email addresses, private URLs, account
details or secrets in it.

## Where a change goes

- `instructions.md`: rules every agent follows on every task. It is copied into
  each tool's global instructions, so keep it short.
- `skills/<name>/SKILL.md`: steps for one kind of task, loaded when needed.
- `themes/`, `zen/`, `t3-frontend/`: looks and UI add-ons.

Never edit the block between the `cstack` markers in `~/.claude/CLAUDE.md` or
the other global files; the sync overwrites it. After an edit, run
`node sync.mjs --status`, then check the change reached `~/.claude/CLAUDE.md`.

## T3 Code thread group

Put threads about agent behaviour in this group, with `t3_thread_group`, using
exactly these values so they group together across projects and machines:

- id: `6a1f3c52-8d47-4b0e-9c31-5e2a7f90b4d8`
- name: `cStack`
- icon: `{"kind": "lucide", "name": "sliders-horizontal", "color": "violet"}`
