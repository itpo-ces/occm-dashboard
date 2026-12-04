# PNP Online Christmas Carol 2026 - Engagement Monitor

A single-file dashboard that ranks the units in the PNP Online Christmas Carol 2026 contest using the public engagement numbers of their videos on the PNP TV YouTube channel ([@PNPTVph](https://www.youtube.com/@PNPTVph)).

It runs entirely in the browser. There is no server, no build step and no database: open `index.html` and it works.

## Features

- Ranking table of every unit with views, likes and valid comments, each with its rank and recent change.
- Estimated contest score (views, comments and total) with a bar for each unit.
- A highlighted unit (default: ITMS) with a large standing card showing its rank, score, current views and comments (raw and valid), the gap to the next unit and the leader, and how many more views or comments it would take to pass them.
- Summary tiles for totals and the current leader, with 3-hour and 12-hour trends.
- Sort by score, views, likes or comments, plus a unit search box.
- CSV export, light and dark themes, and a layout that works on phones.
- A **Comment review** panel for the highlighted unit that lists its comments that are not counted (spam, repeats, PNP TV) and its counted ones, so you can correct the spam filter by hand.
- Optional auto-refresh.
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

The **Comment review** panel sits under the table and always follows the **highlighted unit**. Change the unit in **Settings > Highlight unit** and the panel, the standing card and the counts all switch together.

- A summary shows how many comments are valid, with a colored bar for counted, spam, repeat and PNP TV comments.
- The default view lists **Not counted** comments: spam, repeat comments from an account that already has a counted comment (or repeated text, depending on the counting mode) and comments by PNP TV itself. Each one says why it is not counted.
- Use the filter chips to see **Counted** comments, only spam, only repeats, only PNP TV, the ones you changed, or all.
- **Mark spam** or **Mark valid** overrules the filter for one comment, and **Reset** goes back to the automatic result. Scores update straight away. A repeat comment cannot be made valid, and PNP TV comments are skipped by the setting.
- Your choices are saved in this browser and are kept when you use **Recount all comments**.
- Links are shown as plain text and cannot be clicked from the panel.
- To show every comment of the reviewed unit, its comments are saved with their text (first 240 characters) and author name. The first time you review a unit, that video's comments are loaded once more. Other videos keep only flagged comments as text; the rest are small hashes.

### When YouTube hides or removes a video

The dashboard saves the last good numbers (views, likes, comment count and valid comments) of every video in this browser, so a result never disappears.

- **Comments turned off:** YouTube stops sending a comment count. The unit keeps its last count and valid comments, and its saved comments stay in the review panel. It is marked **Comments off**. When comments are turned on again, counting resumes by itself.
- **Video removed, made private or deleted:** the unit keeps its last saved numbers and is marked **Removed**. If the same unit has another live video, the live video is used. Use **Stop tracking** in the **Data check** box to drop a video from the ranking for good.
- **YouTube cannot be reached, or the daily quota is used up:** the last saved results are shown with a message that says so, and comments that could not be refreshed use their last saved count.
- Change tracking keeps working, because the saved numbers are written into every snapshot instead of falling to zero.
- **Hidden views or likes:** if YouTube hides a count, the last saved number is kept instead of 0.
- **Safe saving:** the saved numbers have a second copy, and if the main copy is damaged the dashboard recovers from it. If browser storage fills up, saved comment text of units you are not reviewing is dropped first, and counts stay correct. A message appears if anything still cannot be saved.
- **Backup:** Settings > Saved data > **Back up saved data** downloads a file with the saved numbers, change history and your spam decisions (not the API key). **Restore from backup** loads it on this or another device.
- Saved numbers are tied to the channel, title filter and start date in Settings. If you change one of them, the saved list starts again.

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

Open `index.html` in Chrome or Edge, click **Settings**, paste the key and click **Save settings**. The dashboard loads the videos and starts counting comments.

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

| Setting | What it does |
|---|---|
| YouTube Data API key | Your key. Stored only in this browser. |
| Channel ID | Defaults to PNP TV (`UCGmb0S1O095T37VjzDGqdlA`). |
| Title contains | Only videos whose title contains one of these comma-separated phrases are tracked. Default: `christmas carol, online carol`. |
| Published on or after | Keeps earlier contest years out. Default: 2026-11-01. |
| Views / Comments weight | Score weights. Default: 15% and 10%. |
| Change windows | Hours used for the "change" figures. Default: 3 hours for views and likes, 12 hours for comments. |
| Highlight unit | The unit shown on the large standing card. Default: ITMS. |
| Auto-refresh | Minutes between automatic refreshes. 0 turns it off. |
| Count comments as | One comment per account (default), identical comments count once, or raw total. |
| Ignore comments by PNP TV itself | On by default. |
| Recount all comments | Clears the saved comment data and counts again. Use it if comments were deleted. |

Each refresh costs roughly 5 to 10 quota units, plus about 1 unit for each video whose comment count changed. If you use auto-refresh, set it to 10 minutes or more.

## How videos are matched to units

A video is matched to a unit when its title contains the unit's abbreviation in capitals (for example `AKG`) or the unit's full name (for example "Logistics Support Service"). If a unit has more than one matching video, the one with the most views is used.

Videos that cannot be matched appear in a **not assigned to a unit** panel under the table. You can assign each one to a unit from a drop-down, or ignore it.

The unit list is at the top of the script in `index.html` (`const UNITS`). To add or rename a unit, edit that list. The list currently includes 28 units, including both Directorate for Logistics (DL) and PNP Logistics Support Service (LSS).

## How changes are tracked

YouTube only provides current totals, so the dashboard saves a snapshot of the numbers each time it refreshes (at least 5 minutes apart) and compares against it. Snapshots are kept for 7 days in the browser.

- Changes shown in *italics* are partial: there is not enough history yet, so they count from the first snapshot saved in that browser.
- Snapshots belong to one browser. Another browser or device builds its own history.
- If you change the comment counting mode, the comment change figures can be wrong until new snapshots are saved under the new mode.

## Limitations

- Only public YouTube numbers are used. Paid or boosted views, bots and subscriber status cannot be told apart.
- Spam detection is a promo-link and keyword check. Unusual spam can slip through, and an ordinary link can be wrongly kept as valid. Use the Comment review panel to correct these.
- Deleted comments are not detected automatically. Use **Recount all comments**.
- YouTube can delay or adjust its public counts, so numbers may differ slightly from YouTube Studio.
- The "to pass" estimates assume the other units stay as they are, so the real number is usually higher.

## Export

**Export CSV** saves the current table: position, unit, views, likes, valid and raw comments, their changes, the score columns and the video link.

## Privacy

The dashboard talks only to the YouTube Data API. The API key, settings, comment data and snapshots are stored in your browser's local storage. Nothing is sent anywhere else.

## Troubleshooting

| Problem | Fix |
|---|---|
| "API key not valid" or "accessNotConfigured" | Enable YouTube Data API v3 on the same Google Cloud project as the key, or wait a few minutes after creating the key. |
| "No carol videos found" | Check the title filter and the date in Settings. |
| Quota exceeded | The daily quota resets at midnight Pacific time. Lower auto-refresh frequency. |
| A unit's video is missing | Look under the table for the not assigned panel, or add the unit to the `UNITS` list. |
| Comment numbers look too low | Switch the counting mode in Settings to compare, or use **Recount all comments**. |
