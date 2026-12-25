# Instagram Analytics Tool

A personal, offline tool that reads your official Instagram data export and
summarises it. It has a command-line interface (CLI) and a local browser
dashboard.

You run it on your own computer. It does not scrape Instagram, does not log in,
and does not send your data anywhere.

**There is no live demo.** The browser UI is a server that runs on your computer
(`127.0.0.1`). The screenshots below show that UI with the synthetic sample
export from this repository.

## Screenshots

Upload screen. It waits for JSON files from your export.

![Upload screen](screenshots/01-empty-ui.png)

A file is selected. Click "Analyze files".

![File selected](screenshots/02-files-selected.png)

The dashboard after analysis: summary cards, top accounts chart, monthly trend
chart, and a Markdown report preview with a download button.

![Dashboard after analysis](screenshots/03-dashboard.png)

## What It Does

- Reads Instagram export JSON files or folders.
- Finds interaction records in common export sections: post likes, story likes,
  story sliders, polls, questions, comments, and follower/following connections.
- Finds saved post metrics in JSON that has `like_count` and `comment_count`
  fields.
- Counts interactions per account, per type, and per month. Finds the date
  range. Averages likes and comments for saved posts.
- Writes a Markdown report and two SVG charts (top accounts, interactions over
  time).
- Serves a local web page where you drop JSON files and see the results at once.

## What It Does Not Do

- It does not scrape Instagram or call any Instagram endpoint.
- It does not log in. It does not ask for cookies, `sessionid`, `fb_dtsg`,
  usernames, API keys, or webhooks.
- It does not upload your data to a server. Analysis runs locally.
- It does not remove personal data from your export. Do not commit a real
  export to git.

## Setup

Use Python 3.10 or newer. The runtime uses only the Python standard library.

```bash
git clone https://github.com/cookiemonster0921/instagram-analytics-tool
cd instagram-analytics-tool
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

If `pip install -e .` fails with "setup.py or setup.cfg not found", the `pip`
in your virtual environment is too old. Run
`python -m pip install --upgrade pip` first, as shown above.

## Step-by-Step: Browser Dashboard

1. **Get your export from Instagram.** In Instagram, open the Accounts Center
   and request a download of your information. Choose the **JSON** format, not
   HTML. Instagram prepares the file and sends a link when it is ready.
2. **Unzip the download.**
3. **Start the local dashboard:**

   ```bash
   instagram-analytics web
   ```

4. **Open the address it prints:** `http://127.0.0.1:8088`
5. **Add JSON files.** Click the drop box, or drag files onto it. For example:
   - `your_instagram_activity/likes/liked_posts.json`
   - `your_instagram_activity/story_sticker_interactions/story_likes.json`
   - other `.json` files from the export
6. **Click "Analyze files".** The page shows four summary cards (interactions,
   accounts, top account, date range), two charts, and the Markdown report.
7. **Click "Download Markdown"** to save the report as `instagram-report.md`.

Try it without an export: drag `examples/sample_export.json` from this
repository onto the page.

Start the UI without installing the package:

```bash
PYTHONPATH=src python -m instagram_analytics.cli web
```

Use `--port` to change the port: `instagram-analytics web --port 9000`.

## Step-by-Step: Command Line

Analyze a file or folder and print a JSON summary:

```bash
instagram-analytics analyze examples/sample_export.json
```

Write a Markdown report:

```bash
instagram-analytics report examples/sample_export.json -o output/report.md
```

Write the two SVG charts:

```bash
instagram-analytics charts examples/sample_export.json -o output
```

Example output with the sample export:

```text
Wrote output/report.md
Wrote charts to output

output/report.md
output/top_accounts.svg
output/monthly_interactions.svg
```

The report looks like this:

```markdown
# Instagram Analytics Report

- Files analyzed: 1
- Total interactions: 3
- Unique accounts: 2
- Date range: 2024-04-01 to 2024-04-03
- Top account: example_friend (2)

## Interaction Types

- post_like: 2
- story_like: 1

## Top Accounts

- example_friend: 2
- another_account: 1

## Post Metrics

- Posts found: 2
- Average likes: 50
- Average comments: 5.5
- Average engagement: 55.5
```

## How the Data Is Read

The extractor is tolerant by design. It walks the whole JSON document and
looks for known section names and field names, instead of expecting one fixed
layout. Instagram changes its export format over time, so the tool skips
unknown sections instead of failing.

Interaction sections it looks for:

| JSON key | Counted as |
| --- | --- |
| `likes_media_likes` | `post_like` |
| `story_activities_story_likes` | `story_like` |
| `story_activities_emoji_sliders` | `story_emoji_slider` |
| `story_activities_polls` | `story_poll` |
| `story_activities_questions` | `story_question` |
| `comments_media_comments` | `comment` |
| `connections_followers_and_following` | `connection` |

Post metrics: any object with an integer `like_count` and an integer
`comment_count` is counted as a post. The owner name and date are read when
present.

## Files

| Path | Purpose |
| --- | --- |
| `src/instagram_analytics/cli.py` | Command-line entry point |
| `src/instagram_analytics/web.py` | Local HTTP server and single-page dashboard |
| `src/instagram_analytics/loaders.py` | Reads JSON files and text |
| `src/instagram_analytics/extractors.py` | Finds interactions and post metrics in JSON |
| `src/instagram_analytics/analyzers.py` | Counts, totals, averages, date range |
| `src/instagram_analytics/reports.py` | Markdown report text |
| `src/instagram_analytics/charts.py` | SVG bar and line charts |
| `examples/sample_export.json` | Synthetic sample data, safe to share |
| `tests/test_analysis.py` | Two unit tests |

## Tests

```bash
PYTHONPATH=src python -m unittest discover -s tests
python -m compileall src tests
```

## Project Background

This is a personal project. Vincent Jiang started it to explore his own
official Instagram export with something cleaner and repeatable than one-off
scripts. He set the direction and requirements and checked the tool against
his own data. It has no external users that are known.

Earlier scripts in the same folder (`likedposts.py`, `instagram_analyser.py`,
`insta-analyse2.py`) were the starting point. Scripts that needed cookies,
sessions, hardcoded usernames, or private endpoints were left out on purpose;
this repository does not include them.

## Limits and Known Issues

- **No hosted demo.** The web UI is local only. Each user must run it.
- **Format guessing has limits.** Sections with unknown key names are skipped.
  Counts depend on what Instagram puts in your export. Followers and following
  appear as one kind, `connection`, because the tool does not split them.
- **Output caps.** The JSON summary keeps at most 20 accounts in
  `top_accounts` and at most 1,000 interaction records in `records`. The
  charts show at most 12 accounts. Totals and averages use all records.
- **The line chart needs several months.** With data from one month (like the
  sample export) the chart shows a single point.
- **Small dashboard layout bugs, visible in the screenshots above.** The drop
  box text overlaps the heading line, and a long "Top account" name can spill
  into the next card. They do not affect the numbers.
- **No `LICENSE` file yet.** `pyproject.toml` says MIT, but the repository has
  no license file and GitHub shows no license. Add one before others reuse it.
- **Tested on Python 3.13 only.** The code says 3.10+, but a recent run was on
  Python 3.13. On macOS the built-in Python 3.9 is too old and its `pip` is too
  old for editable install.
- **One sample only.** The included sample is small and synthetic. No real
  export is included.

## Repository Safety

The `.gitignore` excludes likely personal export folders and generated output.
Do not commit real Instagram exports. Use an anonymised fixture or the sample.
