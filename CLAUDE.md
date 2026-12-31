# petzi-feed

## Git workflow

- Commit and push directly on the `main` branch, unless told otherwise.
- Do not create feature branches or open pull requests unless explicitly asked.

## GitHub Actions

- Pin every action in `.github/workflows/*.yml` to a full 40-character commit SHA, with the version as a trailing comment, e.g. `uses: actions/checkout@<sha> # v7.0.1` (Sonar rule githubactions:S7637).
- Never use a tag or branch ref (`@v7`, `@main`) for a new or edited `uses:` line.
- Do not bump action versions on your own. Only update when asked; when updating, resolve the new tag to its commit SHA (`git ls-remote <repo-url> refs/tags/<tag>`, and for annotated tags use the peeled `^{}` SHA), re-pin to that SHA, and update the version comment.
