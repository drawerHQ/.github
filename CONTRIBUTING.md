# Contributing to drawerHQ

Thanks for helping. This guide covers every public drawerHQ repository that doesn't have its own `CONTRIBUTING.md`. If a repository has one, follow that instead: it has the setup, commands and checks for that project.

## Before you start

- **Bugs:** open an issue with the steps to reproduce it, what you expected and what happened. Include versions (browser, operating system, Node.js) where they matter.
- **Small fixes**, such as a typo, a docs correction or an obvious bug: send a pull request straight away.
- **Bigger changes**, such as a new feature, a new dependency or a change to a public API: open an issue first, so we can agree on the approach before you spend time on it.
- **Security problems:** don't open an issue. See the [security policy](SECURITY.md).

## Keep the drawer standard

Everything in drawer.sh keeps the same promises, so changes need to keep them too:

- **One job, done well.** A change shouldn't widen what the project is for.
- **Runs on your side.** Don't add a hosted service the project depends on.
- **Private by default.** No telemetry, no tracking and no network calls the user didn't configure.
- **Honest about its limits.** When behaviour changes, update the docs, including what's still untested.

Libraries also stay within their size budgets, and anything with an interface must keep working with a keyboard and a screen reader.

## Pull requests

- Keep each pull request to one change, with tests where the project has them.
- Write each commit subject as an imperative sentence, and explain why in the body when the subject isn't enough.
- Make sure the project's checks pass before you ask for a review.

## Licence

By contributing, you agree that your contribution is licensed under the repository's licence. Some repositories also ask you to sign off each commit under the Developer Certificate of Origin; their own guide says so.

## Be kind

Be respectful and assume good intent. Where a repository has a code of conduct, it applies to every space in that project.
