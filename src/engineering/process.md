# Process

## Sample

- The sample is our pull request history in [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/pulls?q=is%3Apr), including my PR #37 (the menu sync) and PR #52 (the profile screen), along with our [sprint retrospectives](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/sprint-retrospective.md).
- I built my pieces on my own feature branches (`db-creation`, `menu-scraper` and `profile-screen`) and opened and merged PR #37 and PR #52.

## Discussion

- Our general engineering process started with a group meeting where we discussed the next piece of infrastructure we wanted, such as the database, the menu sync or the profile screen, and agreed on how it should work.
- After the meeting, one of us built that piece on a separate feature branch, so each person could work without breaking `main`.
- When a piece was done, we merged it back into `main` through a pull request, with CI running the analyzer and tests on every push, and we merged more than a dozen pull requests this way over the semester.
- We split the work by area, so I owned the backend (the database, Supabase setup and menu sync) and the profile screen, while Luis and Mia owned most of the other Flutter screens.
- We followed this process for every major feature, from the database to the profile screen, so each one went through a meeting, a branch and a pull request.
- The difficult part was merging the code, because our branches lived for days or weeks while `main` kept changing underneath them.
- For example, by the time my profile screen in PR #52 was ready, the team had moved the home page into `lib/screens/` and switched packages, so Mia had to merge `main` into my branch twice and update it to `material_ui` before it could be merged.
- Next time, I'd merge `main` into my branch more often and keep pull requests smaller, so each merge has fewer conflicts.
