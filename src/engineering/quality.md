# Quality

## Sample

- The sample is my parts of [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd): [`supabase/migrations/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/migrations), [`supabase/functions/sync-menu/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/functions/sync-menu), [`docs/supabase-setup.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md), and [`lib/profile/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/profile-screen/lib/profile) on my `profile-screen` branch.
- I wrote the backend and setup docs, and designed the profile feature, which Claude Code helped implement.

## Discussion

### Strengths

- I kept the schema as code, so every table, policy and job lives in a migration with comments explaining why.
- I made security the default, with row level security on every table, a Grinnell-only sign-up check, and server-only secrets.
- I made the sync idempotent, so re-running the scraper is always safe and it cleans up removed menu items and tags.
- I separated concerns, keeping parsing apart from database writes and the UI apart from data access.
- I documented the backend well enough that a teammate can set it up from the guide alone.

### Shortcomings, and fixes with more time

- My code is almost untested, so I'd add Deno tests for parsing and Flutter tests for the profile.
- The remote database is out of sync with the repo, so I'd reconcile it and enforce migration-only changes.
- My CI fix and the profile screen aren't on `main` yet, so I'd open pull requests for both.
- Some error messages print raw debug text, so I'd replace them with user-friendly messages.
