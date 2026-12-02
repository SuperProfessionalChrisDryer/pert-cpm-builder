# PERT / CPM Builder

**Version 2.6** (December 2, 2026). The page shows its version at the bottom.

A one-file web app for project scheduling. Paste an activity table and it:

- **Calculates the schedule:** forward and backward passes (ES, EF, LS, LF), total and free slack, and every critical path.
- **Draws the network:** an activity-on-node diagram with the critical path in red, in three layouts:
  - **Boxes · wrapped rows:** wraps onto a Word page, with numbered connector circles between rows.
  - **One page · ProjectLibre style:** the whole network on one page with right-angle lines, and no connector symbols.
  - **One long row:** for viewing on screen.
- **Builds a Gantt chart:** with slack shown, for portrait or landscape pages.
- **Plans a Safe Deadline:** shift resources from activities with slack to critical activities that run at the same time. It checks each shift, recalculates the schedule, and draws a network diagram with blue callout boxes and a Gantt chart that marks the time each shift saves.
- **Handles PERT estimates:** three-time estimates (a, m, b) with t = (a + 4m + b) / 6, plus the chance of finishing by a target date. A "How the numbers are calculated" panel explains every formula with examples from your own project.
- **Copies everything out:** pictures and tables you can copy into Word or Excel, or save as PNG and CSV files.

## Use it

No install, no build step and no server. Either:

- **Open `index.html`** in Chrome, Edge, Firefox or Safari.
- **Turn on GitHub Pages** for this repository (Settings → Pages → deploy from the main branch).

The page opens with a made-up sample project ("opening a bakery"). To use your own:

1. Click **New blank project**.
2. Copy your activity table from Word, Excel or Google Sheets, and paste it into the box in step 2. It needs an activity column, a time column and a predecessor column. A description column, a slack column and a Yes/No critical column are optional; the last two are checked against the math.
3. Press **Read pasted table**.

## Your data

- Projects are saved only in your own browser (`localStorage`). Nothing is sent anywhere.
- **Copy backup code** exports a project as text. Paste the code into the step 2 box to restore it in any browser.
- There are no API keys, accounts or trackers. The only outside request is for the Google Fonts it uses; without internet it falls back to Arial.

## Putting it on GitHub, or updating it

1. **Create the repository:** on your GitHub profile, click **+** → **New repository**. Name it (for example `pert-cpm-builder`), choose **Public**, leave "Add a README" unchecked, pick a license (MIT is common), and click **Create repository**.
2. **Upload the files:** click **Add file** → **Upload files**, drag in `index.html` and `README.md`, and click **Commit changes**.
3. **Turn on the website:** go to **Settings** → **Pages**, set Source to "Deploy from a branch", choose branch `main` and folder `/ (root)`, and click **Save**. After a minute or two the address appears at the top of that page, for example `https://YOUR-USERNAME.github.io/pert-cpm-builder/`.
4. **Update to a newer version:** click **Add file** → **Upload files** again and drag in the new files with the same names. GitHub replaces them and keeps the old versions in the history, and the website updates within a couple of minutes.
