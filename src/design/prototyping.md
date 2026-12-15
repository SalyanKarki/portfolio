# Prototyping

## Sample

- I first created an HTML mockup of the home screen, before we built anything in Flutter, to try out the layout of the app.

![HTML mockup of the Foodboxd home screen, showing today's date, a daily rating card, dishes grouped by station in scrolling rows of cards with photos and star ratings, and a bottom bar with Add, Home and Profile](images/html-mockup.png)

- The sample is also the profile screen prototype on my [`profile-screen` branch](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/tree/profile-screen), especially the favorite slots in [`profile_screen.dart`](https://github.com/grinnell-csc324-fall-2026/fakeletterboxd/blob/profile-screen/lib/profile/profile_screen.dart) (lines 255–316). _(Add links to any sketches, mockups or screenshots.)_
- I designed the profile screen, and Claude Code helped implement it.

## Discussion

- I started with an HTML mockup because it was quick to change, so I could try how the daily rating, the stations and the dish cards fit on one screen before writing the real app.
- One design question I wanted to answer was how users should set and change their top four favorites, since my needfinding participant couldn't find that option in Letterboxd's settings.
- Another design question was whether the full rating history should open on a separate page or expand in place on the profile.
- I designed the prototype so each empty favorite slot shows a + to fill it and each filled slot offers Replace or Remove, as my participant suggested.
- _(How I designed the user study to test the prototype.)_
- _(What the study answered about these design questions.)_
