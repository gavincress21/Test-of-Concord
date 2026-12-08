# Christian Daily + Quiz of Concord

## Files in your GitHub repo (all in the root folder)

| File | What it is |
|---|---|
| `index.html` | The site's home page: Christian Daily (6 daily games, 7 study quizzes, standings, profile) |
| `quiz.html` | Your existing Quiz of Concord file, **renamed** from `index.html`. Do not edit it. |
| `traditions.js` | The six denominational quiz banks (215 questions) |
| `firebase-config.js` | Your Firebase keys (pasted once, optional) |
| `firestore.rules` | Pasted into the Firebase console, not served by the site (keeping a copy in the repo is fine) |
| `README.md` | This file |

The only file not made here is `quiz.html`, because the 2,488 questions live in your existing quiz file. In your repo, rename it `index.html` to `quiz.html`, then upload the other files. Nothing inside it needs to change.

## Put it live
1. In your repo, rename the current `index.html` to `quiz.html`.
2. Upload `index.html`, `traditions.js`, `firebase-config.js` and `README.md`.
3. Open `https://yourname.github.io/yourrepo/`. Everything works now, saved on each device. Standings say "not switched on yet" until you do the next part.

## Turn on shared standings (optional, free, about 10 minutes)
1. Go to https://console.firebase.google.com and **Add project** (skip Analytics).
2. **Build > Authentication > Get started > Sign-in method > Anonymous > Enable.**
3. **Build > Firestore Database > Create database.** Production mode, a US region.
4. In Firestore, open **Rules**, paste all of `firestore.rules`, and **Publish**.
5. **Project settings (gear) > General > Your apps > Web (`</>`).** Register an app and copy the config values.
6. Paste `apiKey`, `authDomain`, `projectId` and `appId` into `firebase-config.js`, then upload it again.
7. **Authentication > Settings > Authorized domains > Add** `yourname.github.io`.

The Firebase config values are meant to be public. The rules are what protect the data.

## How it works
- **Daily games** are the same for everyone and change at midnight Eastern. Each is worth up to 500 points: Concord Daily, Who Am I?, Which Came First?, Pin the Place, Name That Verse, Put in Order.
- **Concord Daily and the Quiz of Concord Quick 10** read their questions directly from `quiz.html`, so the quiz stays the single source of truth. **Full quiz** opens `quiz.html` inside the hub.
- **Study quizzes** (Quick 10) cover Lutheran, Presbyterian and Reformed, Eastern Orthodox, Roman Catholic, Methodist, Anglican and Baptist. Each right answer earns 10 XP.
- To add or fix denominational questions, edit `traditions.js`. Each entry is `[question, correct answer, [four wrong answers], reference, note]`.
- Progress is stored in each browser, so a new device or browser starts fresh. Standings use anonymous accounts tied to a browser.
- The Pin the Place map loads from cdnjs and CARTO. If it can't load, the game falls back to a plain grid.
- If `quiz.html` is missing, Concord Daily and Quick 10 show a message and the other games still work. To use a different file name, change `QUIZ_URL` at the top of the script in `index.html`.
