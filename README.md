# Fungusfriend/.github

Default community health files for Fungusfriend's GitHub repos, and the rules for maintaining them.

GitHub uses these files for every Fungusfriend repo that has none of its own:

- [`CONTRIBUTING.md`](CONTRIBUTING.md): the contributing guide for
  [pz-tools](https://github.com/Fungusfriend/pz-tools) and the Project Zomboid mods. Shown in a repo's Contributing
  tab, and linked when someone opens an issue or pull request.
- [`SUPPORT.md`](SUPPORT.md): how to get help, which is to open an issue in the mod's repo. Linked when someone opens
  an issue.
- [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE): the Bug report and Feature request forms offered when someone
  opens an issue. A repo with its own `.github/ISSUE_TEMPLATE/` folder uses only its own.
- [`.github/pull_request_template.md`](.github/pull_request_template.md): the generic pull request template, which
  every new pull request starts with: a summary, testing, a checklist, and the AI disclosure.
- [`.github/PULL_REQUEST_TEMPLATE/pz_mod_pull_request_template.md`](.github/PULL_REQUEST_TEMPLATE/pz_mod_pull_request_template.md):
  the template for the mods, which adds their offline and in-game tests and `workshop.txt`. GitHub never applies a
  template from this folder by itself: the new pull request's address picks it with
  `template=pz_mod_pull_request_template.md`, as the contributing guide shows.

GitHub doesn't copy these files into the other repos, so they aren't in those repos' clones or downloads. Each repo's
README links the contributing guide.

For maintaining the repos, not used by GitHub:

- [`docs/MAINTAINING.md`](docs/MAINTAINING.md): my rules for recording decisions, signing off commits, and setting up
  a new repo.
- [`docs/default-branch-ruleset.json`](docs/default-branch-ruleset.json): the ruleset every repo's default branch
  gets.

Decisions about this repo are recorded in pz-tools'
[`DECISIONS.md`](https://github.com/Fungusfriend/pz-tools/blob/main/DECISIONS.md).

## Contributing

Changes follow the [contributing guide](CONTRIBUTING.md), including a DCO sign-off on every commit.

## License

MIT: see [LICENSE](LICENSE).
