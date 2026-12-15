# Testing strategies

## Sample

- The sample is my threat model, [`docs/threat-model.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md) on my `threat-model` branch, which decides what the security tests in [`supabase/tests/security_check.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql) check.
- I did the threat modeling for the whole app, and Claude Code helped implement the tests.

## Discussion

- I used threat modeling as my testing strategy for the backend, because the app's security lives in the database and a normal feature test wouldn't show whether a student could break the rules.
- I started by mapping the surface area, and found that the app ships a public Supabase key, so anyone can skip the app and call the database directly, which means the database's row level security, grants and triggers are the only real boundary.
- I listed every point of interaction, including sign-up, rating through `rate_serving`, the rating totals, reviews, the profile and top four, the menu tables, the `sync-menu` function and the data cached on the phone.
- I wrote each threat as an actor, an action, an asset and an objective, such as "a signed-in student edits another student's ratings to change their history", and found 15 threats in total.
- I triaged each threat as mitigated, open or accepted, and gave each open threat a priority and a fix, starting with unlimited anonymous ratings.
- I turned every mitigated threat that the database enforces into a test, so the tests cover one student changing another's ratings, reviews, top four or username, writing the rating totals directly, signing up without a Grinnell email, saving an out-of-range rating, and signed-out visitors reading private data.
- I tested each threat as an attack that should fail, instead of checking that the feature works, because a security rule is only proven when the attack is actually blocked.
- I chose this strategy because it tells me which tests matter most, so my testing time goes to the places where a mistake would hurt students the most.
