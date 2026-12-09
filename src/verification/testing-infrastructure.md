# Testing infrastructure

## Sample

- The sample is [`.github/workflows/ci.yml`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/.github/workflows/ci.yml), and my fix is commit `3337462` on the `fix-ci` branch, which isn't merged yet.
- Luis added the original CI workflow (PR #18) and Mia adjusted it (PR #36), and I made the fix that makes CI work on every branch, which Claude Code helped implement.

```yaml
# Branches without the Flutter app (docs, database) skip the Flutter steps.
- id: app
  run: echo "flutter=$([ -f pubspec.yaml ] && echo true || echo false)" >> "$GITHUB_OUTPUT"
# pubspec.yaml lists .env as an asset, so it must exist.
- if: steps.app.outputs.flutter == 'true'
  run: if [ -f .env.example ]; then cp .env.example .env; else touch .env; fi
```

## Discussion

- I can run the whole test suite with `flutter test` (or the VS Code Testing panel) and check the code statically with `flutter analyze`.
- GitHub Actions runs the analysis and tests automatically on every push and pull request.
- I found that CI failed on branches without the Flutter app (like my database branches) and on branches missing `.env`, which `pubspec.yaml` requires as an asset.
- My fix has CI check whether the branch contains the app and create a placeholder `.env`, so a failure now means a real problem instead of noise.
- _(Describe a specific time CI or the test suite caught a bug for me or the team.)_
