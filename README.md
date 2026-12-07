# BGSN Football Scoreboard

Controller (`index.html`, `index2.html`), overlays (`bgsn-overlay.html`, `bgsn-overlay2.html`) and clock camera (`bgsn-camera.html`) for BGSN football, synced through Firestore project `bgsn-scoreboard`.

## Sign-in (who can change the game)
The controllers and the clock camera ask for an email and password once per phone (`bgsn-auth.js`). The overlays never sign in, because they only read (the overlay also answers the clock camera).

The real lock is `firestore.rules`: anyone can read, but only a signed-in phone can change `scoreboard/...` (football scoreboard) or `footballGames/...` ([FootballStatTracker](https://github.com/BGSNvp/FootballStatTracker), same Firebase project). The sound board, ScoreStream and player overlay collections stay open, as before.

Setup, in the Firebase console for project `bgsn-scoreboard`:
1. **Authentication → Get started → Email/Password → Enable → Save.**
2. **Authentication → Users → Add user**: your email and a password.
3. **Authentication → Settings → User actions**: uncheck **Enable create (sign-up)** and save, so nobody else can make their own account.
4. Sign in on every controller, clock camera and stat tracker phone.
5. **Firestore Database → Rules**: copy the old rules somewhere safe (to undo), paste `firestore.rules`, then **Publish**.
