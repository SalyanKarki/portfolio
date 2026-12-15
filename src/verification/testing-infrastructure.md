# Testing infrastructure

## Sample

- The sample is my database security test, [`supabase/tests/security_check.sql`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/threat-model/supabase/tests/security_check.sql) on my `threat-model` branch, which tests the mitigations in my threat model.
- I built it on the same setup as Mia's rating totals test, `supabase/tests/rating_stats_check.sql`, and Claude Code helped implement it.

```sql
-- Run against a LOCAL database only (after `supabase start`):
--   psql "postgresql://postgres:postgres@127.0.0.1:54322/postgres" \
--     -f supabase/tests/security_check.sql
begin;

-- Two students. The sign-up trigger creates their profiles.
insert into auth.users (id, email, raw_user_meta_data) values
  ('00000000-0000-0000-0000-00000000a11c', 'sectest_alice@grinnell.edu',
   '{"username": "sectest_alice"}'),
  ('00000000-0000-0000-0000-000000000b0b', 'sectest_bob@grinnell.edu',
   '{"username": "sectest_bob"}');
```

## Discussion

- The tests are built to run against a local Supabase database that the Supabase CLI starts from our migrations, so they check the same policies as the live app without touching real students' data.
- I run the whole file with one `psql` command, which makes the tests easy for any teammate to run.
- The setup creates two test students, Alice and Bob, through the real sign-up trigger, plus a test dish and Alice's rating, review, top four and favorite, so every test has data to attack.
- Each check is its own block that raises an exception and stops at the first attack that works, and prints an "ok" line for each attack that is blocked, so it's clear which threat failed.
- Everything runs inside a transaction that is rolled back at the end, so the tests leave no data behind and can be run again any number of times.
- Each check is labeled with its threat number from the threat model (T6 to T10), so the tests and the threat model stay linked.
- I followed the same layout as Mia's rating totals test, so the team's database tests live in one folder and run the same way.
