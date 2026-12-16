# Quality

## Sample

- The sample is my parts of [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd): [`supabase/migrations/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/migrations), [`supabase/functions/sync-menu/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/supabase/functions/sync-menu), [`docs/supabase-setup.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md), [`lib/profile/`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/main/lib/profile), and my [threat model](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md), [security tests](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql) and [database coverage report](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/tool/db_coverage.dart).
- I wrote the backend and setup docs, and designed the profile feature, the security tests and the coverage report, which Claude Code helped implement.

## Discussion

### Internal quality

- I kept the schema as code, so every table, policy and scheduled job lives in a migration with comments explaining why it exists.
- I made security the default, with row level security on every table, a Grinnell-only sign-up check, and secrets that never leave the server.
- I ran a threat model on the whole app and wrote security tests that try each blocked attack against the real database rules, so the security is checked rather than assumed.
- I built a coverage report for the database, so the team can see exactly which rules have tests, and it catches migrations that use columns that don't exist.
- I made the menu sync idempotent, so re-running the scraper is always safe and it cleans up removed menu items and tags.
- I separated concerns, keeping menu parsing apart from database writes, and the profile UI apart from its data loading.
- I passed the profile screen's loaders in as parameters, and kept its sorting and histogram logic as small pure functions, so the code is easy to read and test.
- I documented the backend well enough that a teammate can set it up from the guide alone.
- I merged the profile screen through a reviewed pull request (PR #52), so a teammate saw it before it reached `main`.

### External quality

- Students always see the real dining hall menu, because my sync pulls it from the college's menu site on a schedule, including the upcoming weeks, without anyone typing it in.
- Students can see each dish's diet and allergen labels, like Vegan, Halal or Peanut, which my sync brings in from the menu site, so they can decide what's safe to eat before they go.
- Students can trust that ratings and reviews come from other Grinnell students, because only @grinnell.edu emails can sign up.
- Students' data stays their own, since no one else can change their ratings, reviews, top four or username.
- On the profile screen, students can show off their top four dishes, see the shape of their tastes in a rating histogram, and look back at what they've rated, much like they're used to on Letterboxd.
- The rating history expands in place instead of opening a new page, so students don't lose their spot, and they can sort it by date, rating or name to find a dish quickly.
- Students can add a dish to their top four with a heart right in the dish popup, and if their top four is full, the app asks which one to replace instead of failing.
