---
name: proof
description: Use for any task that changes how software behaves or looks (feature, bug fix, UI, API, refactor, config, migration), when the user says "prove it" or "show me", and when setting up a project. Captures before/after screenshots, recordings or command output, and records in PROOF.md how to run, log in to and capture each project.
---

# Proof

The person should be able to see that the change works without running it
themselves.

## 1. Find out how to see this project

Read `PROOF.md` in the repo root and follow it. If it is missing or wrong, work
it out from the README, launch settings, `package.json`, compose files and the
like, check that it works, and write it:

```markdown
# Proof
- Run: <commands, ports, services needed>
- Ready when: <URL, window title or log line>
- Log in: <steps, the test account, and where its secret is read from>
- Test data: <how to seed or reset>
- Capture: <tool and command that worked>
- Key screens: <name: URL or steps>
```

Never write a password, token or cookie into the repo. Read them from
environment variables, `dotnet user-secrets`, `.env` or a saved session file
outside the repo. If only the person has one, ask with `request_secret` where
that tool exists. Don't create accounts or change data outside local or test
environments. A seeded or auto-signed-in development account is fine.

Check that git will keep `PROOF.md` (`git check-ignore -v PROOF.md`). If it is
ignored, add `!/PROOF.md` to `.gitignore` in the same change.

**Alongside other agents or a running stack**, don't share what a build or run
overwrites: use free ports and your own Compose project name, check for fixed
image tags before `docker compose build` (they replace the other stack's
images), open your own browser tab, and stop only what you started.

## 2. Choose the proof

| Change | Proof |
|---|---|
| Visual or layout | Before and after screenshots, same screen, size, data and theme. Add phone width if it matters. |
| Flow, interaction or animation | A short recording of the flow, or a screenshot per step. |
| Bug fix | The bug reproduced before, then the same steps after. |
| API or backend | The request and response before and after, plus the stored data if it changed. |
| CLI or script | The command and its real output, before and after. |
| Refactor | The same tests passing before and after, and unchanged output from one real path. |
| Performance | The same measurement before and after, several runs, with the numbers. |
| Database migration | The schema before and after, and the update applied to a local database. |
| Build, CI or config | The run or log line showing the new setting took effect. |
| Docs or research | No screenshots. Link the file or sources. |

A task can need more than one row.

## 3. Capture

Save to `~/.proof/<repo>/<YYYY-MM-DD>-<task>/`, named `before-<screen>.png` and
`after-<screen>.png`. It stays outside the repo and survives worktree cleanup.

**Before** comes first, before any edit. If the code is already changed, run the
base commit in a temporary `git worktree`; never stash or reset the person's
work.

Use the first tool that works, and note it in `PROOF.md`:

- **Web**, including ASP.NET, Blazor and Razor: T3 Code `preview_*` tools (open,
  log in, snapshot, record). Otherwise Playwright:
  `npx playwright codegen --save-storage=<file> <url>` once to log in (needs the
  person), then `npx playwright screenshot --load-storage=<file> <url> <out.png>`.
  For video, a short Playwright script with `recordVideo`.
- **.NET desktop** (WPF, WinForms, WinUI): run it, drive it with computer-use or
  FlaUI, and capture only the app's window.
- **iOS and Android**: T3 `device_*` tools, `xcrun simctl io booted
  screenshot|recordVideo`, or `adb exec-out screencap -p`.
- **No screen**: run the command or `curl` and keep the output.

Restart or rebuild before the **after** capture so it shows the new code. Open
every image and check it shows what you claim: not a login page, spinner or
error. Capture only the app, with no secrets or personal data in frame.

## 4. Report

End the reply with:

- **Proof**: before and after side by side (a two-column table), with images and
  video embedded by absolute path. In a terminal with no image display, list the
  paths.
- **Checked**: the commands you ran and their results.
- **Not verified**: anything you could not check, and the reason. Leave this out
  only if there is nothing.

If capture fails, say what failed and give the best weaker evidence. Don't call
the task verified.
