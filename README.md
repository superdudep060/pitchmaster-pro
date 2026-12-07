# PitchMaster Pro

A single-page, Firebase-backed tournament manager with separate modes for football, badminton, tennis, basketball, and cricket.

## Create and run a tournament

1. Sign in using Firebase Authentication through **Admin Login**.
2. Select **New Cup**, choose a sport and tournament format, then enter the sport settings.
3. Add teams or player/pair entries and their player names. Use **Generate Schedule** to create round-robin fixtures.
4. Open **Match Center** on a fixture to record live results. Changes sync to Cloud Firestore.
5. Use **Share This Cup** to copy a spectator link for one tournament.

## Sport modes

- **Football:** 2v2 to 7v7, match timer, goals, scorer and optional assist.
- **Badminton:** singles or doubles, best of 3 or 5 games, rally scoring to 21, win by 2 (30 point cap), and serving-side display.
- **Tennis:** singles or doubles, best of 3 or 5 sets, advantage scoring, and a 7-point tiebreak at 6–6 (win by 2).
- **Basketball:** 3x3 or 5x5, 2 halves or 4 quarters, adjustable period length, team fouls, and +1/+2/+3 scoring.
- **Cricket:** 5 to 11 players, configurable overs per innings (1–50), run buttons from 0 to 6, wide, no-ball, wicket, strike rotation, over tracking, next-batter selection, and a required new-bowler selection after each over. Match scorecards track batter runs, balls, boundaries, bowler overs, runs and wickets, and extras. The tournament **Stats & Awards** tab ranks top run scorers and wicket takers. In **Teams & Players**, admins can edit each roster; those names appear in the live scoring controls. Add at least two players to each team to score.

## GitHub Pages deployment

This is a static site. The repository is configured to publish `index.html` from the root of the `main` branch. GitHub Pages rebuilds the site after changes are committed to `main`.

## Firebase setup

The page contains Firebase project configuration. Make sure Firebase Authentication and Cloud Firestore are enabled and review Firestore security rules for the access you intend before sharing the site. Admin controls require an authenticated user. Do not use broad write rules for a public app.
