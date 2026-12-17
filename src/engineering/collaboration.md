# Collaboration

## Sample

- The four instances below are my samples, each linked to its pull request or commit in [fakeletterboxd](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd).
- I describe my contribution in each instance.

## Instances

1. I fixed a bug where users had no way to add a dish to their top four from the menu, so the favorite slots on the profile could only be filled from dishes already rated. I added a heart button to the dish popup (`lib/rating_popup.dart` and the home page) that puts the dish in the first empty slot, asks which favorite to replace when all four are full, and removes the dish if it's already a favorite. Claude Code helped implement it. _(PR #__)_
2. I filed [PR #52](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/pull/52), which added the profile screen with the top four favorites, a rating distribution chart and the full rating history with sorting. Claude Code helped implement it. Before it could be merged, Mia merged `main` into my branch twice and updated it to `material_ui`, and I merged it on December 4.
3. I reviewed Mia's PR  ("homepage-2.1"), which added browsing past days' menus, written reviews, a fix for a rating history bug, and a layered cache, along with a new rating statistics migration and tests. It touched 56 files, so I focused my review on asking her to make sure that the necessary tests could be implemented, and to make sure that the CI would still work, since it was a significant merge that also changed the DB formatting, so making sure that the rest of the app still worked was important. Overall though, the code quality was good and the documentation and commenting was thorough,, and Luis merged it on December 2.
4. I wrote a [Supabase setup guide](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/main/docs/supabase-setup.md) (`c09fb8e`) and worked back and forth with my teammates to get everyone linked to our shared project, including rules for changing the database through migrations.

## Discussion

- The top four bug needed communication because the fix depends on a new `top_foods` table, so I had to coordinate with my teammates before changing our shared database.
- PR #52 needed communication because `main` had changed a lot while I worked on my branch, so Mia and I had to sort out the merge conflicts and package changes together.
- PR #51 needed communication because it was a large change touching code that other features depend on, like the home page and the rating cache, so reviewing it carefully mattered for everyone's work.
- The setup guide needed communication because we all share one database, so everyone had to follow the same steps and rules to avoid breaking it.
- The main difficulty we ran into was merging long-running branches, and we resolved it by helping each other merge `main` into our branches and by talking through conflicts before merging. 
