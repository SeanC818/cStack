## Working rules

### Database migrations

- Never hand-write or hand-edit EF Core migrations. Use `dotnet ef migrations
  add`, `dotnet ef migrations remove` and `dotnet ef database update`. The same
  goes for other ORMs: Prisma uses `prisma migrate dev`.

### Git

- Before switching branches, run `git worktree list`. Never check out a branch
  that is open in another worktree, including agent worktrees under
  `.claude/worktrees/` or `.t3/worktrees/`.
- `.claude/` and `.codex/` folders are local and stay untracked, except a
  `settings.json` or skills the project deliberately shares.
- When the user asks for commands to commit or push, give them the commands and
  a commit message. Offer to run them yourself.

### UI and visual work

- Ask for or use a reference (a screenshot, a link, an existing screen in the
  app) rather than guessing at the look.
- If three small tweaks haven't fixed a layout, stop tweaking. Rebuild a minimal
  version from a working reference screen, then add details back.
- Keep checks quick. Don't run full test tours or benchmarks for a visual
  change, and tell the user what you're waiting on while anything runs.

### Staying on track

- In multi-session projects, maintain a `STATUS.md` in the repo root (what's
  done, what's next, and key decisions). Read it before starting work and update
  it after each slice of work so sessions stay aligned and don't drift off track.
