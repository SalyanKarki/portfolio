# Self-learning

## Sample

- The sample is my Supabase tutorial, [`docs/supabase-setup.md`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md) (setup on lines 1–71, rules for changing the database on lines 72–91, the menu sync on lines 92–101, and troubleshooting from line 102).
- I wrote the guide (commits `c09fb8e` and `d2cb503`) while learning Supabase myself. _(Note any AI help here.)_

## Discussion

- My tutorial covers Supabase, a hosted Postgres database with authentication, auto-generated APIs and serverless Edge Functions, which is our entire backend.
- I found its biggest strength is that we got auth, a REST API and row level security without writing a server, and the CLI keeps the schema in git.
- I found its weaknesses are that security lives in SQL policies that are easy to get wrong, Edge Functions use Deno rather than Node, and a shared remote database means one teammate's bad migration affects everyone.
- _(Compare it with Firebase or another backend I've used.)_
- The sticking point I'd warn my team about is that editing tables in the dashboard instead of through migrations makes the repo and database drift apart, and I resolved it with the guide's "Rules for changing the database" section.
