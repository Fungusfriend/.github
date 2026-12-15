# Maintaining Fungusfriend's repos

My rules for setting up and maintaining my GitHub repos: how decisions are recorded, how commits are signed off, and
how a new repo is set up. They apply to every repo of mine, on top of the [contributing guide](../CONTRIBUTING.md),
which says what contributors do. Rules for my Project Zomboid mods are in the House rules section of pz-tools'
[`docs/PZ-NOTES.md`](https://github.com/Fungusfriend/pz-tools/blob/main/docs/PZ-NOTES.md).

Claude Code loads this file through the `CLAUDE.md` in the folder that holds my repos (see pz-tools' README, Setup).

## Decisions

- Each repo's `DECISIONS.md` records why things were chosen, one entry per decision (date, decision, reason, rejected
  options, by whom). Decisions for every repo go in pz-tools' `DECISIONS.md`. When the user makes or accepts a
  decision, add an entry at the end; don't repeat what README or CLAUDE.md already say, and don't invent a reason or
  rejected option that wasn't stated ("Not recorded"). That I asked for it isn't a reason: the By line already says
  who decided. A changed decision gets a new entry, and the old one is marked superseded: a strikethrough on its
  heading (`### ~~Old decision~~`, text otherwise unchanged so its anchor holds) and a first line
  `- **Status:** ❌ Superseded <date> by <link>`.

## Commits and sign-off

- Contributions follow the [contributing guide](../CONTRIBUTING.md): a DCO sign-off on every commit, and AI-generated
  parts disclosed in the pull request.
- Commit with `git commit -s` only when git's `user.name` and `user.email` are a person's, as in local sessions on my
  PC. A cloud session commits as usual, with Claude (`Claude <noreply@anthropic.com>`) as the author and no
  sign-off: I don't see its changes before they're committed and pushed, and I can't sign off on changes I haven't
  seen. Before a pull request is opened, I make myself the author of those commits and sign them off (next rule), so
  a cloud session pushes its branch and leaves opening the pull request to me.
- The DCO GitHub app is installed on every repo and fails a pull request with any commit lacking a `Signed-off-by:`
  line, or signed off by someone other than its author. So signing off a Claude-authored commit also makes me its
  author: `git commit --amend --reset-author -s` for the last commit, or
  `git rebase --exec "git commit --amend --no-edit --reset-author -s" main` for a branch. Keep the
  `Co-Authored-By: Claude` line, and delete any `Signed-off-by:` line from Claude. A missed sign-off on my own commits:
  `git commit --amend -s` or `git rebase --signoff main`. Then force-push the branch (never `main`).

## New repos

- New repos get automatic deletion of merged PR branches. GitHub has no account-wide default, so set it when creating
  the repo (`gh api user/repos -f name=<repo> -F delete_branch_on_merge=true`) or right after (`gh repo edit
  Fungusfriend/<repo> --delete-branch-on-merge`, or Settings, General, Automatically delete head branches).
- The default branch only changes through pull requests: a ruleset with no bypass, so it applies to admins too,
  requires a pull request (no approvals, since you can't approve your own), requires the DCO check to pass, and
  blocks force pushes and deletion. Install the DCO app on a new repo, then add the ruleset once it has a first
  commit:
  `gh api -X POST repos/Fungusfriend/<repo>/rulesets --input docs/default-branch-ruleset.json` (run in this repo), or
  import [that file](default-branch-ruleset.json) in Settings, Rules, Rulesets.
- Shared files: GitHub uses this repo's `CONTRIBUTING.md`, `SUPPORT.md`, issue forms (`.github/ISSUE_TEMPLATE/`)
  and pull request templates for every repo that has none of its own, so repos keep no copy or stub of them. Only
  `.github/pull_request_template.md` fills in a new pull request by itself; a template in
  `.github/PULL_REQUEST_TEMPLATE/`, such as `pz_mod_pull_request_template.md`, is used only when the new pull
  request's address has `template=<file name>` (tested December 15, 2026, also for templates from this repo). A repo that needs different issue forms gets its own `.github/ISSUE_TEMPLATE/`
  folder, which replaces all of the shared ones. A new Project Zomboid repo gets a README Contributing section
  linking the guide, like the existing repos, and the `project-zomboid` topic, which the guide's link to my repos
  searches for.
