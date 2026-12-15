# Testing technologies

## Sample

- The sample is my database security test, [`supabase/tests/security_check.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql) on my `threat-model` branch, which checks the mitigations in my [threat model](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/docs/threat-model.md).
- I designed which attacks to test from my threat model, and Claude Code helped implement the test.

```sql
-- Signed in as Bob, try to add a rating as Alice
select set_config('request.jwt.claims',
  '{"sub": "00000000-0000-0000-0000-000000000b0b", "role": "authenticated"}',
  true);
set local role authenticated;

do $$
begin
  insert into ratings (user_id, food_id, served_on, meal_name, stars)
  values ('00000000-0000-0000-0000-00000000a11c', 999999902, '2026-12-02',
          'Lunch', 1);
  raise exception 'FAIL T6: Bob added a rating as Alice';
exception when insufficient_privilege then
  raise notice 'ok T6: Bob cannot add a rating as Alice';
end $$;
```

## Discussion

- I used role impersonation in Postgres, which sets the same login claims Supabase sends with a real request and switches to the `authenticated` or `anon` role, so the database applies its row level security exactly as it would for a real student or signed-out visitor.
- I combined it with negative tests, where each check tries an attack and fails only if the attack works, and I ran everything in a transaction that is rolled back so the test leaves no data behind.
- The test validates that one student can't add, change or delete another student's ratings, reviews, top four or username, that no one can write the rating totals directly, that only @grinnell.edu emails can sign up, that ratings stay between 0.5 and 5 stars, and that signed-out visitors can't read profiles, top fours, reviews or favorites.
- I think this is more effective than testing through the app, because the app's own checks can be skipped by calling the API directly, while these tests hit the real security boundary in the database.
- Writing the test was also useful on its own, because it showed that the migrations never create the `served_on` and `meal_name` columns on `ratings`, so a fresh local database can't be built until a migration adds them.
- I haven't been able to run the test yet, since it needs a local Supabase database, which needs Docker.
- In the future, I'd use role impersonation tests for any app that keeps its security rules in the database, and I'd add them to CI so every pull request checks that the policies still block each attack.
