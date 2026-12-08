# PNP Online Christmas Carol 2026 - Engagement Monitor

A single-file dashboard that ranks the units in the PNP Online Christmas Carol 2026 contest using the public engagement numbers of their videos on the PNP TV YouTube channel ([@PNPTVph](https://www.youtube.com/@PNPTVph)).

It runs entirely in the browser. There is no server, no build step and no database: open `index.html` and it works.

## Features

- A **side menu** with ten pages: **Dashboard**, **Ranking**, **Changes**, **Engagement Integrity**, **Unit Intelligence**, **Comment review**, **Data check**, **Share kit**, **Back up data** and **Settings**. On a phone the menu opens from the menu button and scrolls to show all options.
- **Dashboard**: a standing card for the highlighted unit, then a short ranking (the top two units and the units around the highlighted one).
  - The card shows rank, total score, current views and comments (raw and valid), the points behind the next unit and the leader, and how many more views or valid comments it would take to pass each of them.
  - **Pick the highlighted unit on the card.** Open the unit box, type to search, and choose. The review panel and the standing card switch together. The choice is saved in this browser.
  - A yellow notice at the top appears when a video was removed or its comments are off. **Review** opens the Data check page.
- **Ranking**: every unit with views, likes and valid comments (each with rank), the score with a bar, and the recent change. Sort by score, views, likes or comments, search for a unit, and export a CSV.
- **Changes**: totals and the leader with their trends, and a table of views, likes and comment changes by unit.
  - **Rolling window** measures change over the last hour, day and so on. **Custom range** lets you pick a **From** and **To** date and time (or a quick range: Today, Yesterday, Last 7 days, Since contest start, with an **Until now** option) and shows views, pace, share, likes, comments and the score and rank change for that period. It needs saved history, so it works with a live API key and not in sample mode.
- **Comment review**: lists the comments of the highlighted unit that are not counted (spam, repeats, PNP TV) and the counted ones, so you can correct the spam filter by hand.
- **Data check** is an operations centre: four top-level readiness indicators, monitoring coverage, the integrity review queue and the collection audit are visible before administrative configuration. **Units to monitor** is a collapsed management section that expands on demand, with search, **Select all**, **Clear all**, **Apply** and **Undo**. The Dashboard, Ranking, Changes, Comment review and the unit picker then show only the monitored units.
  - **Monitoring coverage** shows how much of the last 24 hours the dashboard actually saw. The dashboard only records numbers while it is open and refreshing, so a pause much longer than the usual refresh gap is listed as a gap. A gap means nothing is known about that time; it never means "nothing unusual happened".
- **Share kit**: paste the link of a carol video to get ready-to-send messages, a QR code and a checklist for getting your unit's real viewers to watch, like and comment. It keeps its own small store in this browser and does not change any score.
- **Settings page**: connection, videos to track, score weights, comment counting, tracking and maintenance, in separate cards. It works before any data loads, so you can add your API key first. A **Test key** button checks the key and channel, fields are checked as you type, a bar at the bottom shows **Unsaved changes** with **Save settings** and **Discard changes**, and leaving with unsaved changes asks first.
- **Back up data page**: shows when you last backed up (the menu shows **Due** after 7 days without one), what is saved in this browser and how much storage it uses. Format 3 includes integrity events and reviews, sentiment cache and decisions, and the collection audit. Comment text and author names are optional and off by default.
- **Notifications**: every action answers with a small message in the corner: refreshing, saving settings, testing the key, picking a unit, marking a comment, assigning or ignoring a video, exporting a CSV, backing up, restoring, switching the theme and errors. Messages with **Undo** (comment decisions, unit assignments, **Stop tracking**) let you take the action back. Auto-refresh stays quiet unless something goes wrong.
- Light, dark and **Auto** themes (Auto follows your device). The menu can be hidden on a computer with the button beside the page title.
- Optional auto-refresh and a layout that works on phones.
- A **Preview sample** mode with made-up numbers, so you can see the layout without an API key.

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard. Use this name for GitHub Pages. |
| `pnp-carol-dashboard.html` | An identical copy, for running locally under a clearer name. |
| `README.md` | This file. |

## How the score works

Following the contest criteria (Section D, Social Media Engagements):

| Criterion | Weight | Formula |
|---|---|---|
| Number of views of the uploaded video | 15% | 15% x unit views / highest views among all units |
| Comments (organic followers) | 10% | 10% x unit valid comments / highest valid comments among all units |
| **Total** | **25%** | Views score + comments score |

Likes are shown for information but are not scored. The weights can be changed in Settings.

Because every unit is measured against the current top unit, a unit's score can fall when another unit gains views or comments.

### Valid comments

The criteria say spam and duplicate comments are counted as one. The dashboard applies that as follows:

- **One account counts as one comment**, however many times that account comments.
- The **same text from different accounts is counted separately**.
- **Spam is counted once in total.** A comment is treated as spam if it contains a **promo link** or a common promo phrase.
  - A **promo link** is a link-shortener, chat or invite link (for example `t.me`, `bit.ly`, `wa.me`, `tinyurl.com`, `linktr.ee`, `discord.gg`), or any link that appears together with a promo phrase.
  - **A link on its own is not spam.** A comment that links to a YouTube video, a news article or a PNP page is counted as a normal comment.
  - **Promo phrases** are, for example, "sub4sub", "check my channel", "visit my", "follow me", "free gcash", "whatsapp", "telegram", "promo code".
- **Comments by PNP TV itself are skipped.**
- Replies are counted only when YouTube returns them with their parent comment (up to 5 per thread).

Other counting modes are available in Settings: identical comments count once, or raw total with no filtering.

YouTube does not show whether a commenter follows the channel, so "organic" is estimated from the rules above. Followers cannot be checked directly. Subscribed-versus-not-subscribed data exists only in YouTube Studio for the channel owner.

### Comment review panel

The **Comment review** page always follows the **highlighted unit**. Pick another unit on the Dashboard card (or in **Settings > Highlight unit**) and the page, the standing card and the counts all switch together.

- A summary shows how many comments are valid, with a colored bar for counted, spam, repeat and PNP TV comments.
- The default view lists **Not counted** comments: spam, repeat comments from an account that already has a counted comment (or repeated text, depending on the counting mode) and comments by PNP TV itself. Each one says why it is not counted.
- Use the filter chips to see **Counted** comments, only spam, only repeats, only PNP TV, the ones you changed, or all.
- **Mark spam** or **Mark valid** overrules the filter for one comment, and **Reset** goes back to the automatic result. Scores update straight away. A repeat comment cannot be made valid, and PNP TV comments are skipped by the setting.
- Your choices are saved in this browser and are kept when you use **Recount all comments**.
- Links are shown as plain text and cannot be clicked from the panel.
- To show every comment of the reviewed unit, its comments are saved with their text (first 240 characters) and author name. The first time you review a unit, that video's comments are loaded once more. Other videos keep only flagged comments as text; the rest are small hashes.

### When YouTube hides or removes a video

The dashboard saves the last good numbers (views, likes, comment count and valid comments) of every video in this browser, so a result never disappears. A yellow notice on the Dashboard and the **Data check** page list these videos.

- **Comments turned off:** YouTube stops sending a comment count. The unit keeps its last count and valid comments, and its saved comments stay in the review panel. It is marked **Comments off**. When comments are turned on again, counting resumes by itself.
- **Video removed, made private or deleted:** the unit keeps its last saved numbers and is marked **Removed**. If the same unit has another live video, the live video is used. Use **Stop tracking** in the **Data check** box to drop a video from the ranking for good.
- **YouTube cannot be reached, or the daily quota is used up:** the last saved results are shown with a message that says so, and comments that could not be refreshed use their last saved count.
- Change tracking keeps working, because the saved numbers are written into every snapshot instead of falling to zero.
- **Hidden views or likes:** if YouTube hides a count, the last saved number is kept instead of 0.
- **Safe saving:** the saved numbers have a second copy, and if the main copy is damaged the dashboard recovers from it. If browser storage fills up, saved comment text of units you are not reviewing is dropped first, and counts stay correct. A message appears if anything still cannot be saved.
- **Backup:** the **Back up data** page downloads saved numbers, change history, decisions, sentiment and integrity state, plus the collection audit. **Restore from a backup** requires a preview and confirmation. Backups are format 3; format 1 and 2 files still restore, and their history remains legacy where needed. A file made by a newer version is refused.
- Saved numbers are tied to the channel, title filter and start date in Settings. If you change one of them, the saved list starts again.

## Engagement Integrity

**Engagement Integrity** is a new page in the **Analysis** group of the side panel. It reads the shadow log written after each refresh and lets a reviewer work through it. It does not change any score, rank, count or CSV.

- **Calibration mode:** the default is shadow mode. Live notifications can be enabled only after changing the display mode in Settings. Neither mode changes scores, ranks or comment counts.
- **Page:** summary cards, daily and family charts with data tables, severity, review, unit, rule, search, preset and custom From/To filters, and a review list.
- **Details:** click an item for what was observed, the measurements (previous, current, expected, threshold, strength, severity, evidence quality), possible contributing factors and a suggested check.
- **Review:** set a status (Detected, Pending Review, Under review, Explained / Legitimate Activity, False positive, Unresolved, Resolved or Confirmed violation), add remarks and a reviewer name. Confirming a violation also requires an authorising role and independent evidence reference. Every change is retained in an audit trail and survives the next detection run.
- **Badge:** the menu badge counts open items at Moderate or above that were not caused by a contest-wide rise.
- The menu and Dashboard show open Moderate-or-higher items. Sample mode uses clearly labelled simulated items that are never saved or exported.

## Unit Intelligence

**Unit Intelligence** is a page in the **Analysis** group. It follows the highlighted unit (change it on the Dashboard) and has three tabs.

- **Assessment (built):** six summary cards for current standing and view performance, an executive assessment, strengths, areas needing attention, nearby units, and a data quality panel. Twenty-four-hour momentum is classified as improving, stable or declining only when two comparable clean periods exist.
- **Executive assessment:** short sentences built only from stored figures: standing and gaps, views against comments rank, 24 hour growth against the median monitored unit, what is needed to pass the next unit, open Engagement Integrity items and any data note. It describes measured values and does not judge intent. The wording is a draft for your approval.
- **Growth and provenance:** trend and score figures show coverage, clean-observation share, snapshot counts and collection recency. Calculations remain traceable to stored values; insufficient history is stated instead of guessed.
- **Sentiment:** a local bilingual English, Filipino and Taglish classifier with Positive, Neutral, Negative, Mixed and Unclassified classes, confidence, evidence, keyword themes, dated trends, privacy-safe excerpts and manual overrides. It reports text coverage, mean confidence, reply share, saved comment likes and collection completeness. Unchanged classifications are reused from a versioned local cache. A targeted detail refresh updates timestamps, likes and reply metadata without changing contest counting.
- **Validation:** ruleset v2 includes clearly labelled synthetic smoke cases. These are not an accuracy claim or a substitute for a reviewed language sample. Before operational use, hand-label at least 300 real comments across units and classes, compare precision, recall and the confusion table, and tune the lexicon.
- **Recommendations:** a deterministic closed action library, risk and mitigation table, four action horizons, print report and a management CSV containing the period, retrieval time, standing, coverage, sentiment, integrity, actions and evidence. It runs a phrase-safety check before rendering.

## Setup

### 1. Get a YouTube Data API key (free)

1. Sign in at <https://console.cloud.google.com>.
2. Create a project (for example "PNP Carol Dashboard").
3. Go to **APIs & Services > Library**, search for **YouTube Data API v3** and click **Enable**.
4. Go to **APIs & Services > Credentials > Create credentials > API key**.
5. Under **API restrictions**, choose **Restrict key** and select only **YouTube Data API v3**.
6. Leave **Application restrictions** as **None** while running the file from your computer. Once the dashboard is on GitHub Pages, you can restrict the key to your site (see below).

The free quota is 10,000 units per day.

### 2. Run it

Open `index.html` in Chrome or Edge, click **Settings** in the side menu, paste the key, optionally press **Test key**, and click **Save settings**. The dashboard loads the videos and starts counting comments.

The first load reads every comment on every video, which can take a minute or two. After that, only new comments are fetched, and a video whose comment count has not changed costs nothing.

## Deploy on GitHub Pages

1. On GitHub, click **New repository**, name it (for example `pnp-carol-dashboard`) and choose **Public**.
2. Click **Add file > Upload files**, drag in `index.html` and click **Commit changes**. The file must be named `index.html` and sit in the top level of the repository.
3. Go to **Settings > Pages**. Set **Source** to "Deploy from a branch", **Branch** to `main`, folder `/ (root)`, and click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

To update the dashboard later, upload a new `index.html` with the same name.

**Do not paste your API key into the HTML file.** The repository is public. Each viewer enters their own key in Settings, and it is stored only in that person's browser.

To limit the damage if a key is ever copied, go to **Google Cloud Console > Credentials > your key > Application restrictions > Websites** and add `https://<your-username>.github.io/*`.

## Settings

Settings is a page in the side menu (not a pop-up). Nothing changes until you press **Save settings**.

| Setting | What it does |
|---|---|
| YouTube Data API key | Your key. Stored only in this browser. |
| Channel ID | Defaults to PNP TV (`UCGmb0S1O095T37VjzDGqdlA`). |
| Title contains | Only videos whose title contains one of these comma-separated phrases are tracked. Default: `christmas carol, online carol`. |
| Published on or after | Keeps earlier contest years out. Default: 2026-11-01. |
| Views / Comments weight | Score weights. Default: 15% and 10%. |
| Change windows | How far back the "change" figures look, chosen from 5 min, 10 min, 15 min, 30 min, 1 h, 2 h, 3 h, 6 h, 12 h and 24 h. One for views and likes (default 3 h) and one for comments (default 12 h). Stored in minutes. The same two dropdowns are on the **Changes** page and write to the same saved setting. Settings saved by an older version (in hours) are converted once, and old backups still restore. |
| Units to monitor | Chosen on the Data check page, not in Settings. Scores and ranks are worked out among the monitored units only, and comments are counted only for them, which saves YouTube quota. Default: all units. |
| Highlight unit | The unit shown on the standing card. You can also change it on the Dashboard card. Default: ITMS. |
| Auto-refresh | Minutes between automatic refreshes. 0 turns it off. |
| Count comments as | One comment per account (default), identical comments count once, or raw total. |
| Ignore comments by PNP TV itself | On by default. |
| Engagement Integrity | Shadow/live mode, sensitivity, baseline, minimum clean windows, retention, notification floor, overnight window and per-rule switches. |
| Sentiment | Enable local analysis and set the minimum sample before percentages may support a conclusion. |
| Recount all comments | Clears the saved comment data and counts again. Use it if comments were deleted. Asks for confirmation. |
| Reset settings to defaults | Puts every setting back to its default. Keeps the API key and saved data. Asks for confirmation. |

Each refresh costs roughly 5 to 10 quota units, plus about 1 unit for each video whose comment count changed. If you use auto-refresh, set it to 10 minutes or more.

## How videos are matched to units

A video is matched to a unit when its title contains the unit's abbreviation in capitals (for example `AKG`) or the unit's full name (for example "Logistics Support Service"). If a unit has more than one matching video, the one with the most views is used.

Videos that cannot be matched appear on the **Data check** page under **not assigned to a unit**. You can assign each one to a unit from a drop-down, or ignore it.

The unit list is at the top of the script in `index.html` (`const UNITS`). To add or rename a unit, edit that list. The list currently includes 28 units, including both Directorate for Logistics (DL) and PNP Logistics Support Service (LSS).

## How changes are tracked

YouTube only provides current totals, so the dashboard saves a snapshot of the numbers each time it refreshes (at least 5 minutes apart) and compares against it. Snapshots are kept every 5 minutes for 48 hours, then one per hour up to 7 days, then one per day up to 90 days.

- Changes shown in *italics* are partial: there is not enough history yet, so they count from the first snapshot saved in that browser.
- A figure marked **≈** is approximate: snapshots only exist when the dashboard refreshes (at least about 5 minutes apart), so the real gap can be far from the window. Hover a figure for the time it was really measured over, for example "Measured over 32 min". The note under the Changes table also states it, and the CSV adds two columns with the measured minutes.
- Short windows need frequent refresh. Auto-refresh every 5 minutes uses roughly 1,500 to 3,000 of your 10,000 daily quota units, and more when comments change. Settings shows this estimate, and warns you if your shortest window is shorter than the auto-refresh interval.
- Older snapshots are thinned (see above), so browser storage stays small.
- Snapshots belong to one browser. Another browser or device builds its own history.
- If you change the comment counting mode, the comment change figures can be wrong until new snapshots are saved under the new mode.

### What each snapshot records (data schema 3)

Each snapshot holds, for every video: views, likes, comments (the valid count, or the raw count while the valid count is not known), the raw YouTube comment count, and a **quality flag**. The flag records why a number may not be a fresh reading: the whole video came from the last saved numbers, views or likes were hidden and carried forward, comments are off, the video was removed, the valid count was not known yet, the unit is not monitored, comment refresh failed, or the collection took more than 15 minutes and metric completion times materially differ. Each snapshot also records the **counting setup** in force, because a change there moves the comment numbers without any real comment change.

Each snapshot also keeps collection provenance: start and completion time, API request count, videos read and comment-detail videos refreshed. Saved comments keep publication time, reply status, like count and a hashed parent-thread reference, plus an explicit completeness marker when all available comment pages were read. Newly read comments retain the full opaque YouTube comment ID; older saved records remain compatible. These metadata fields never affect contest counting.

Nothing here changes scores, ranks, counting or the change figures: they read the same three numbers as before. Snapshots saved by earlier versions have no flags. They are kept as **legacy history**: usable for views and likes, but their quality is unknown, so they are not used for comment checks. The data schema number is stored in this browser (`pnpcarol.schema`) and is only ever raised.

### Integrity shadow log (phase 2, shadow mode)

After each refresh the dashboard checks its saved history for unusual changes and writes them to a log on the **Data check** page. This is **shadow mode**: nothing appears as an alert, nothing changes scores, ranks or comment counts, and no extra YouTube requests are made. The log exists so the rules and thresholds can be reviewed before anything is switched on.

- **What a logged item means.** A deviation from the unit's own recent baseline, graded Informational, Low, Moderate, High or Critical. It is a prompt to look, not a finding of wrongdoing. Public numbers cannot show whether views or likes are organic, paid or manipulated.
- **How it is judged.** Gains are measured per 30 and 60 minutes from real elapsed time, against the median of the last 24 hours with a robust spread (MAD, modified Z score) and a noise floor. A change must also pass a size floor, be confirmed by a second window, and clear a data-quality check. Values that were held, hidden, carried forward or from a different counting setup are excluded. A gap is shown as a gap, never as "nothing happened".
- **Common cause.** If most units rose together, the item is kept but capped at Low and marked as a common cause.
- **Evidence quality.** History saved before schema 2 has no quality flags, so its items are graded "Low evidence" and cannot rise above Low. The grade before that cap is kept in the log for calibration.
- **Rules.** Likes: L1 to L6. Views: V1 to V6. Comments: C1 to C10. Cross-metric: X1 to X3. Rules that need publication times or denser history remain in a learning state until those observations exist. X4 is shown only as context and is never an alert.
- **Needs history.** Most rules need about 12 hours of clean snapshots, and the overnight rules need 3 earlier nights. Until then a check is "learning". The dashboard only records while it is open and refreshing, so keep one tab on auto-refresh at 5 to 10 minutes.
- **Download.** *Download shadow log (CSV)* on the Data check page. *Pause shadow detection* stops the checks. Events are retained for the configured 30 to 365 days (up to 500); open events are kept until closed. Reviews, audit fields and collection history are included in backup format 3.
- **Comments.** C1, C2, C3 and C9 look at the comments saved on this device, leaving out the contest's own exclusions (your own channel). They store counts, never author names.

## Limitations

- Only public YouTube numbers are used. Paid or boosted views, bots and subscriber status cannot be told apart.
- Spam detection is a promo-link and keyword check. Unusual spam can slip through, and an ordinary link can be wrongly kept as valid. Use the Comment review panel to correct these.
- Deleted comments are not detected automatically. Use **Recount all comments**.
- YouTube can delay or adjust its public counts, so numbers may differ slightly from YouTube Studio.
- The "to pass" estimates assume the other units stay as they are, so the real number is usually higher.

## Export

**Export CSV** (on the Ranking page) saves the current table: position, unit, views, likes, valid and raw comments, their changes, the score columns and the video link.

## Privacy

The dashboard talks only to the YouTube Data API. The API key, settings, comment data and snapshots are stored in your browser's local storage. Nothing is sent anywhere else.

## Troubleshooting

| Problem | Fix |
|---|---|
| "API key not valid" or "accessNotConfigured" | Enable YouTube Data API v3 on the same Google Cloud project as the key, or wait a few minutes after creating the key. |
| "No carol videos found" | Check the title filter and the date in Settings. |
| Quota exceeded | The daily quota resets at midnight Pacific time. Lower auto-refresh frequency. |
| A unit's video is missing | Open the Data check page and look under not assigned to a unit, or add the unit to the `UNITS` list. |
| Comment numbers look too low | Switch the counting mode in Settings to compare, or use **Recount all comments**. |
