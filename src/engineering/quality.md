# Quality

## Sample

- The sample is my parts of [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd): [`supabase/migrations/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/migrations), [`supabase/functions/sync-menu/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/functions/sync-menu), [`docs/supabase-setup.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md), [`lib/profile/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/lib/profile), and my [threat model](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md) with its [security tests](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql).
- I wrote the backend and setup docs, and designed the profile feature and the security tests, which Claude Code helped implement.

## Discussion

- I kept the schema as code, so every table, policy and scheduled job lives in a migration with comments explaining why it exists.
- I made security the default, with row level security on every table, a Grinnell-only sign-up check, and secrets that never leave the server.
- I ran a threat model on the whole app and wrote security tests that try each blocked attack against the real database rules, so the security is checked rather than assumed.
- I made the menu sync idempotent, so re-running the scraper is always safe and it cleans up removed menu items and tags.
- I separated concerns, keeping menu parsing apart from database writes, and the profile UI apart from its data loading.
- I passed the profile screen's loaders in as parameters, so the screen can be tested with fakes instead of a live database.
- I kept the profile's sorting and histogram logic as small pure functions, which makes them easy to read and test.
- I documented the backend well enough that a teammate can set it up from the guide alone.
- I merged the profile screen through a reviewed pull request (PR #52), so a teammate saw it before it reached `main`.
