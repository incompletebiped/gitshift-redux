# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 🔨 | [Error handling and clarity](#error-handling-and-clarity) | — | ? | 1/13 |
| 📋 | [Incomplete features](#incomplete-features) | — | ? | 0/3 |
| 📋 | [Account and auth quality of life](#account-and-auth-quality-of-life) | — | ? | 0/5 |
| 📋 | [Repository and git UX](#repository-and-git-ux) | — | ? | 0/5 |
| 🔨 | [Distribution and packaging](#distribution-and-packaging) | — | ? | 1/3 |
| 💭 | [Ideas](#-ideas) | — | ? | — |
| ✅ | [Shipped](#-shipped) | — | v1.0–1.5 | 29/29 |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-02</sub>

Features are loosely ordered by priority. They were first planned as milestones v1.2–v1.6, but those version numbers have since gone to other releases, so targets are open.

---

## 🔨 In progress

### Error handling and clarity
<sub>— · ? · first planned as v1.2</sub>

Every failure should be self-explanatory and actionable instead of raw git output in one dialog. The error parser maps known stderr patterns to friendly messages with a suggested fix:

- [x] `rejected (non-fast-forward)` → "Remote has commits you don't have locally — pull first, then push" (`src/gitErrorMessages.ts`)
- [ ] `unable to append to '.git/logs/...'` → "Windows atomic write conflict — run `git config windows.appendAtomically false`", with a **Fix Now** button that runs it
- [ ] `Authentication failed` → "Wrong credentials for this account — try re-authenticating in GitShift Manager"
- [ ] `remote: Repository not found` → "This remote doesn't exist or your account doesn't have access"
- [ ] `nothing to commit` → "No changes staged — stage files before committing"
- [ ] `not a git repository` → "This folder isn't a git repo — use Initialize Repository"
- [ ] `no upstream branch` → "Branch has no remote tracking branch — set one with Push (set upstream)"
- [ ] `merge conflict` → "Merge conflict detected — resolve conflicts in the editor then commit"
- [ ] `index.lock` exists → "Another git process is running — delete `.git/index.lock` if you're sure nothing else is running", with a **Delete Lock** button
- [ ] Error severity levels: warnings (yellow), recoverable errors (orange), fatal errors (red), instead of always a red ✕
- [ ] Persistent error log: a `GitShift Logs` output channel keeping raw git output for debugging
- [ ] Inline repo errors next to the action that triggered them in the Repository webview, not only as a notification
- [ ] Network error detection: "No network connection" instead of a raw curl/SSL stack trace

### Distribution and packaging
<sub>— · ? · first planned as v1.6</sub>

- [x] VSIX release automation: a GitHub Action builds and attaches a `.vsix` to each release
- [ ] Auto-update: publish as an Open VSX or private marketplace entry so users stop sideloading `.vsix` files
- [ ] Windows installer: a small `.exe` that installs the extension and sets `windows.appendAtomically false` globally on first run

## 📋 Planned

### Incomplete features
<sub>— · ? · first planned as v1.3 · exist in the codebase but were never finished</sub>

- [ ] GitHub Notifications panel: `githubNotifications.ts` is scaffolded but not wired up; show unread notifications from all accounts in one view
- [ ] Commit message generator: `commitMessageGenerator.ts` is stubbed; suggest a conventional-commit message from the staged diff (AI-assisted or rule-based)
- [ ] Commit details view: `commitDetailsWebview.ts` is minimal; show full diff, file tree, author and parent commits

### Account and auth quality of life
<sub>— · ? · first planned as v1.4</sub>

- [ ] Token expiry warnings: detect a PAT close to expiring and prompt to rotate it
- [ ] Account health check: a Test Connection button per account that validates the token, checks repo access and reports missing scopes
- [ ] Better PAT scope guidance: show the required scopes when adding a PAT and link to GitHub's token page pre-filled with them
- [ ] SSH key support alongside HTTPS/PAT
- [ ] Two accounts in the same GitHub org (e.g. personal + bot) without credential collisions

### Repository and git UX
<sub>— · ? · first planned as v1.5</sub>

- [ ] Conflict resolution helper: list conflicted files with one-click "Open in diff editor"
- [ ] Stash naming: prompt for a description and show it in the stash list
- [ ] Branch comparison: ahead/behind counts for every branch, not only the active one
- [ ] Bulk file staging with checkboxes in the Changes tab
- [ ] Revert commit from the commit log context menu (a new revert commit, not a destructive reset)

## 💭 Ideas

From the old backlog:

- Dark/light theme parity in all webviews (some panels still hard-code colors)
- Date range picker for the contributions graph (fixed to the last year today)
- Quick clone from the sidebar without leaving the editor
- Multi-root workspace support (assumes one git repo per workspace today)
- Upstream diff: compare this fork's patches against upstream GitShift to keep the fork maintainable

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**Unreleased** · 2026-12-01
- [x] Cover image in the README

**v1.5.0** · 2026-09-03
- [x] Publish to an organization: "Publish to GitHub" asks which owner (personal account or an org) gets the new repo

**v1.4.2** · 2026-08-27
- [x] Repository webview fix

**v1.4.1** · 2026-08-27
- [x] Fetch runs `git fetch --prune`, so deleted remote branches leave the Branches tab

**v1.4.0** · 2026-08-27
- [x] Create Pull Request panel closes after a successful submit
- [x] Support link and README "Support This Fork" section point at this fork

**v1.3.0** · 2026-08-27
- [x] Create Pull Request button with a sidebar title/description panel, also used by the post-push offer
- [x] PR draft auto-filled from staged changes
- [x] Action row reordered (Fetch, Pull, Push, Create PR); in-panel Refresh removed

**v1.2.1** · 2026-07-22
- [x] Extension and credential fixes

**v1.2.0** · 2026-07-09
- [x] A manually added PAT is never overwritten by a stale OAuth session
- [x] Workflow-scope push failures point to "Update Token" instead of OAuth sign-in

**v1.1.7** · 2026-07-09
- [x] Friendly git error messages for non-fast-forward and workflow-scope push failures
- [x] Credential and quick clone fixes; release workflow building a VSIX

**v1.1.1** · 2026-06-04
- [x] "N commits not on GitHub" banner for local-only commits
- [x] Remote branch rows check out on click
- [x] Phantom `HEAD -> origin/main` branch hidden
- [x] Git PATH repair (`ensureGitOnPath`) hardened; credential helper guards; package ignore list

**v1.1.0** · 2026-06-03
- [x] Per-repository credentials (`credential.useHttpPath=true`) so accounts stop overwriting each other in Cursor
- [x] Git found on the extension-host PATH in Cursor/VS Code forks
- [x] Initialize-repository deadlock fixed
- [x] "Publish to GitHub" banner for repos with no remote

**v1.0.2** · 2025-11-03 (upstream)
- [x] Repository view redesign; settings button in the GitShift Manager header
- [x] Per-repository account association and auto-switch on workspace folder change
- [x] Keyboard shortcuts for account switching
- [x] Changes, Commits and Branches tab improvements

**v1.0.1** (upstream)
- [x] Multi-account GitHub management with personal access tokens and GitHub authentication
- [x] Git operations, branch management, commit history, contribution graph, quick repository cloning
- [x] Sidebar, repository status webview, status bar and credential management

</details>
