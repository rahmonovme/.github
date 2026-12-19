# Contributing

Thanks for taking the time to help. These notes apply to every public repository under
[@rahmonovme](https://github.com/rahmonovme) unless a project has its own `CONTRIBUTING.md`.

## Before you start

- **Small fix?** Open a pull request directly — typos, docs and obvious bugs don't need an issue first.
- **Bigger change?** Open an issue describing the problem and the change you have in mind, so we can agree
  on the approach before you spend time on it.
- **Security problem?** Don't open a public issue. Follow [SECURITY.md](SECURITY.md).

## Making a change

1. Fork the repository and create a branch from `main` (`fix/short-description` or `feat/short-description`).
2. Keep the change focused: one pull request, one purpose.
3. Add or update tests for behaviour you change, and run the project's test command (usually `npm test`).
4. Update the README or CHANGELOG if users will notice the change.
5. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) style:
   `fix: handle empty input`, `feat: add halo shape`, `docs: clarify install`.

## Pull requests

- Describe **what** changed and **why**; link the issue it closes.
- CI must pass. If a check fails for a reason unrelated to your change, say so in the PR.
- Expect a review within a few days. Discussion is normal — it is about the code, never about you.

## Reporting bugs

A good bug report has the version, the smallest input that reproduces the problem, what you
expected and what happened instead. For text-processing projects, paste the exact sentence.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

By contributing you agree that your work is released under the license of the repository you contribute to.
