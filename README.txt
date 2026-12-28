BRAIN QUEST — Mind Adventure
Version 0.2 mobile-first web/PWA prototype

FILES
- index.html: responsive game with English/Gujarati interface.
- manifest.webmanifest: installable web-app metadata.
- sw.js: basic offline cache for the app shell.

GAME MODES
- Brain Sparks: arithmetic and number-pattern questions.
- Maze Quest: navigate to the treasure.
- Memory Match: find matching pairs.
- Target Tactics: choose two numbers that add to the target.

MOBILE PLAY
Open the hosted website in Chrome on Android. Use Chrome menu > Add to Home screen (or Install app if offered). PWA installation requires HTTPS hosting; GitHub Pages provides HTTPS.

PUBLISHING
1. Create a PUBLIC GitHub repository named brain-quest-game.
2. Upload all three files to the repository root (not the ZIP itself).
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Wait for GitHub Pages to publish the HTTPS website.

IMPORTANT
This is a prototype, not a finished commercial game or Android App Bundle. Scores are stored only in the browser/device and are not synced. Offline caching starts after the first successful online visit. The game currently contains a small set of repeatable generated challenges, not 50 individually authored levels.

PLAY STORE / EARNING
A Play Store release needs a properly packaged Android app, signed AAB, store assets, policy declarations, testing and review. Play Console registration has a fee. AdMob requires eligibility, app review and policy-compliant ad integration. Since the intended audience includes children, do not add ads until Families policy, consent, SDK and age handling have been reviewed.
