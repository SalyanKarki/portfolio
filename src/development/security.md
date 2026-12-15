# Security

## Sample

- The sample is my threat model in [`docs/threat-model.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md) and its security tests in [`supabase/tests/security_check.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql), on my `threat-model` branch.
- I ran the threat model analysis on the current `main` and wrote the security tests, which Claude Code helped implement.

## Discussion

### Surface area

- I found that every part of the app talks to Supabase with a publishable key that ships inside the app, so anyone can call the same API directly and only the database's row level security, grants and triggers act as a security boundary.
- The points of interaction are sign-up and login, rating dishes through the `rate_serving` function, reading the rating totals and live updates, writing and reading reviews, the profile and top four, the public menu tables, the `sync-menu` Edge Function's URL, and the data cached on the phone.

### Threats

- I wrote each threat as an actor, an action or attack, an asset and an objective, and found 15 in total.
- The biggest threat is anyone with the public key calling `rate_serving` over and over without an account, because anonymous ratings have no limit, so they could push any dish's average up or down.
- Anyone could also rate a dish for a day or meal it was never served, such as a future date, to fill the stats with fake servings.
- A signed-in student could read the `user_id` on an "Anonymous" review and look it up in `profiles` to find out who wrote it.
- Anyone, even signed out, can read every rating with its `user_id`, which could reveal what one student eats and hint at their diet or allergies.
- Someone could sign up with another student's @grinnell.edu address if email confirmation is off, and impersonate them.
- A student could also try to change another student's ratings, reviews, top four or username, write the rating totals directly, sign up without a Grinnell email, or save an out-of-range rating.

### Triage

- I marked five threats as open: anonymous rating stuffing is high priority (fix: require sign-in to rate), and fake servings, unmasking anonymous reviews, reading raw ratings, and email confirmation are medium (fixes: check ratings against the menu, hide `user_id` on anonymous reviews, limit raw rating reads to your own, and turn on "Confirm email").
- I marked eight threats as mitigated, such as editing someone else's data (blocked by row level security), writing the totals (revoked grants), outsiders signing up (the sign-up trigger), and leaked keys (the service-role key never leaves the server).
- I marked two threats as accepted: review spam, since accounts already require a Grinnell email, and data on a lost phone, since the cached data is low-sensitivity.
- My security tests check five of the mitigations by signing in as two test students and a signed-out visitor and trying each attack.
