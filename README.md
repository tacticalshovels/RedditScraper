# Reddit Comment Scraper

Search a subreddit for a keyword/regex, fetch comments (with usernames + text) for each matching post, and save results to CSV.
Supports multiprocess fetching, praw.ini auth by default, batch jobs from CSV, and an optional merged output.

**Quick Start**

Uses praw.ini [DEFAULT], fetches all comment depths with 4 workers

```python3 redditscraper.py -s osint -q pastebin --all-comments -o comments.csv --workers 4```

***Show Help***

```python3 redscraper.py -h```

```praw.ini (DEFAULT) example
[DEFAULT]
client_id = YOUR_ID
client_secret = YOUR_SECRET
username = your_username
password = your_password
user_agent = mybot/1.0 by u/your_username
```


***Core Options***

Auth (defaults to praw.ini)

No flags needed if praw.ini [DEFAULT] exists.

--site <section> to use a named section in praw.ini (e.g., bot1).

Or explicit: --client-id --client-secret --username --password --user-agent.

Search

-s/--subreddit (required unless batch mode)

-q/--query (required unless batch mode)

--regex interpret query as case-insensitive regex (matches title + selftext)

--sort new (default), relevance, hot, top, comments

--time all (default), hour, day, week, month, year

--max-posts N (default: 100)

Comments

--all-comments (default) fetch all depths

--top-only only top-level comments

--max-comments-per-post N cap per post (0 = no cap)

Concurrency & Output

--workers N (default: 4) number of processes

-o/--output CSV path (default: comments.csv)

Examples
# All depths, 4 workers

```python3 reddit_comments_praw_mp.py -s osint -q pastebin --all-comments -o comments.csv --workers 4
```
# Regex search over last month, cap posts & comments

```python3 reddit_comments_praw_mp.py -s netsec -q "pastebin|ghostbin|rentry" --regex \
  --time month --sort new --max-posts 200 \
  --all-comments --max-comments-per-post 250 \
  --workers 6 -o bins_comments.csv
```
# Top-level only (fewer API calls)

```python3 reddit_comments_praw_mp.py -s programming -q sqlite --top-only -o sqlite_top.csv
```
# Use a named praw.ini section

```python3 reddit_comments_praw_mp.py -s python -q "pandas|polars" --regex --site bot1 -o py_comments.csv
```
Batch Mode (CSV of Jobs)

Run many jobs from a CSV file (one job per row). Required columns: subreddit, query.
Optional per-row overrides: output, regex, sort, time, max_posts, top_only, all_comments, max_comments_per_post, workers.

Run batch
python3 reddit_comments_praw_mp.py --batch-csv jobs.csv --outdir results/ --workers 4


Each row writes its own CSV to results/, unless an absolute output path is provided in the row.

Per-row values override CLI defaults.

Merge all batch outputs too
python3 reddit_comments_praw_mp.py \
  --batch-csv jobs.csv \
  --outdir results/ \
  --merge-output results/ALL_comments.csv \
  --workers 4


The merged CSV adds these columns:

batch_idx — 1-based index of the job row

batch_subreddit — the job’s subreddit

batch_query — the job’s query

batch_output_file — absolute path to the per-job CSV

Output Columns

Each per-job (and merged) CSV includes:

Submission: submission_id, submission_title, submission_author, submission_permalink, submission_created_utc, subreddit

Comment: comment_id, comment_parent_id, comment_author, comment_is_submitter, comment_body, comment_score, comment_created_utc, comment_depth

Tips, Performance & Troubleshooting

Rate limits: PRAW sleeps automatically; keep --workers modest (e.g., 2–6).

Speed: Prefer --top-only, lower --max-posts, or cap with --max-comments-per-post.

Forbidden: Subreddit is private/quarantined; ensure your account has access.

Not Found: Subreddit might not exist (typo?).

praw.ini hygiene: Keep it out of version control; use a clear user_agent per Reddit’s guidelines.
