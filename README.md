# Trivia Night Scorekeeper

Open `index.html` in a browser to run the scorekeeper. No build step or external services are required.

## Run a game

1. Open **Scorekeeper** and use **Add team** to build your roster. Select a team to enter its name and points. **Remove team** removes the selected team and its points after you confirm.
2. Assign a wager to each question before grading it. Rounds 1 and 2 use 1, 3, 5, and 7 points. Rounds 3 and 4 use 2, 4, 6, and 8 points. Each team can use each value once per round. **Correct** awards the wager, **Incorrect** awards zero, and **Partial credit** lets you enter a positive amount below the wager.
3. For each of the four tracks in a music round, award 1 point for the song and 1 for the artist. Enter a single bonus of up to 1 point for the round. The halftime bonus allows up to 5 points. Enter the awarded final-question score directly.
4. Open **Dashboard** for the current standings. **Full-screen board** opens a separate display that updates in the same browser profile. Move that tab to the projector or external display.
5. In **Game options**, export the scores as CSV or download a JSON backup. Restore a JSON backup to move a game to a different browser or computer.

Scores are saved in the browser where you enter them. Anyone opening a published link on another device sees their own empty scorekeeper or a game they previously saved. A browser that restricts storage for local files may require a backup to retain scores between sessions.

## Publish on GitHub Pages

Add `index.html` and `.nojekyll` to the root of your GitHub repository's `main` branch. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save. GitHub shows the published URL in the Pages settings. The site has no build dependencies and supports GitHub project URLs.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
