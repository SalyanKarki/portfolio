# Quality

## Sample

- The sample is my parts of [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd): [`supabase/migrations/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/migrations), [`supabase/functions/sync-menu/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/functions/sync-menu), [`docs/supabase-setup.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md), [`lib/profile/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/lib/profile), and my [threat model](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md) with its security tests.
- I wrote the backend and setup docs, and designed the profile feature and the security tests, which Claude Code helped implement.

## Discussion

### Strengths

- I kept the schema as code, so every table, policy and job lives in a migration with comments explaining why.
- I made security the default, with row level security on every table, a Grinnell-only sign-up check, and server-only secrets.
- I ran a threat model on the whole app and wrote security tests that try each mitigated attack against the real database rules.
- I made the sync idempotent, so re-running the scraper is always safe and it cleans up removed menu items and tags.
- I separated concerns, keeping parsing apart from database writes and the UI apart from data access.
- I documented the backend well enough that a teammate can set it up from the guide alone.

### Shortcomings, and fixes with more time

- My threat model found five open threats, led by unlimited anonymous ratings, so I'd require sign-in to rate and fix the other four as the threat model describes.
- The migrations don't create the `served_on` and `meal_name` columns on `ratings`, so I'd add a migration for them, which would also let the security and rating tests run on a local database.
- Much of my code is still untested, so I'd add Deno tests for the menu parsing, Flutter tests for the profile, and the security tests to CI.
- My CI fix isn't on `main` yet, so I'd open a pull request for it.
- Some error messages print raw debug text, so I'd replace them with user-friendly messages.
