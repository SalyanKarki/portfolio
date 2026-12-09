# Infrastructure

## Sample

- The sample is [`supabase/config.toml`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/supabase/config.toml), [`supabase/migrations/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/migrations), [`.env.example`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/.env.example) and [`.gitignore`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/.gitignore) from commit `c09fb8e`, plus my CI workflow fix (`3337462`).
- I set up the Supabase CLI project, the migrations workflow and the environment-file setup. _(Note any AI help here.)_

## Discussion

- I used VS Code, the Flutter SDK, the Supabase CLI (`link`, `migration new`, `db push`, `functions deploy`), Git/GitHub and GitHub Actions.
- I made every database change a migration file in git, so the shared database can be rebuilt and reviewed like code.
- I kept our keys in an ignored `.env` file with a committed `.env.example` template, so no keys end up in the repo.
- I ran into a problem when `supabase migration list` showed local migrations that were never applied to the remote database, including a duplicate menu schema, so `db push` would fail; the CLI made the drift visible but couldn't fix it automatically.
- I also hit a snag when the team's `pubspec.yaml` required a newer Dart SDK than mine, so nothing built until I ran `flutter upgrade`.
