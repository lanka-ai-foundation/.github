# Contributing to Lanka AI Foundation

First — thank you. LAIF exists because people choose to spend their time building in the open, and that includes you.

This guide applies to **every repository** under the [`lanka-ai-foundation`](https://github.com/lanka-ai-foundation) organization, unless that repo overrides it with its own `CONTRIBUTING.md`.

---

## Ways to contribute

You don't need to write code to contribute. All of these are valued equally:

- 🐛 Report bugs (use the issue templates).
- 💡 Propose features or research directions.
- 📝 Improve documentation, fix typos, translate content (English ⇄ Sinhala ⇄ Tamil).
- 🧪 Share datasets, benchmarks, or reproducibility scripts.
- 🎓 Write tutorials or example notebooks.
- 🧑‍🏫 Mentor a newer contributor on an open issue.
- ⭐ Star repos you find useful — it genuinely helps discovery.

## Before you start

1. **Search existing issues and PRs** to avoid duplication.
2. For a non-trivial change, **open an issue first** to discuss the approach. This protects your time — we'd hate for you to write a large PR that doesn't get merged because of a direction mismatch.
3. Read the repo's `README.md` and any `ARCHITECTURE.md` if present.

## Development workflow

1. **Fork** the repository to your own account.
2. **Clone** your fork and create a topic branch:
   ```bash
   git checkout -b my-change
   ```
3. **Make your changes**. Keep commits focused and descriptive.
4. **Run the project's tests and linters** locally. The repo's README explains how.
5. **Push** your branch and open a **Pull Request** against `main`.
6. Fill out the PR template fully — it speeds up review significantly.
7. Be ready to iterate. Reviews are about the change, not about you.

## Commit message style

We prefer short, imperative-mood subject lines (≤ 72 chars), optionally followed by a blank line and a longer body explaining the *why*:

```
Add Sinhala tokenizer fallback for unknown chars

Previously the tokenizer would crash on codepoints outside the
trained vocabulary. This adds a graceful fallback to byte-level
encoding for unknown sequences, with a debug log.
```

[Conventional Commits](https://www.conventionalcommits.org/) are welcome but not required.

## Code style

- Follow the language conventions of the repo (PEP 8 for Python, the project's ESLint/Prettier config for JS/TS, etc.).
- Most repos run a formatter and linter in CI — please run them locally before pushing.
- New public APIs should have docstrings/JSDoc and at least one test.

## Tests

- Add tests for new behavior.
- Don't reduce existing coverage without a good reason and a note in the PR description.
- If a bug fix doesn't have a regression test, explain why in the PR.

## Documentation

- Update the README and any relevant docs alongside code changes.
- For research repos, every paper/notebook should have a clear "How to reproduce" section.

## Licensing of your contributions

By submitting a contribution, you agree that your work will be released under the same license as the repository (typically MIT or Apache-2.0 for code; CC-BY-4.0 for datasets and written content). You retain copyright of your contribution.

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md). Be kind, assume good faith, and help newcomers — that's the culture we're building.

## Getting help

Stuck? Open a **Discussion** on the relevant repo, or comment on the issue you're working on. Maintainers and other contributors will help. There are no silly questions here.

---

Welcome aboard. We're glad you're here. 🇱🇰
