# 📰 Tech Digest

A short, high-signal daily tech briefing (about a 5-minute read), curated and published automatically every weekday by an AI scheduled task. It covers Big Tech, AI and ML, startups, dev tools, security, data, science, cloud and open source, chips and hardware, and regional tech news.

Each run collects fresh news, checks every source, and sends a digest only when there are enough strong stories. Thin days are held and combined with the next day's edition. Every sent edition is archived in this repo and emailed to the reader.

> This repo is public so anyone can see how it works and build their own. The setup guide and a copy-paste prompt are below.

## Recent editions

<!-- STATS:START -->
**Last run:** 2027-01-01 09:55 · **Editions sent:** 7 · **Stories sent:** 82 · **Days held:** 5
<!-- STATS:END -->

<!-- LAST-RUN: 2027-01-01T09:55+08:00 -->

<!-- INDEX:START -->
| Date | Status | Stories | Edition |
|------|--------|---------|---------|
| 2027-01-01 | ⏸ Held | 6 saved | – |
| 2026-12-31 | ⏸ Held | 3 saved | – |
| 2026-12-30 | ✅ Sent | 5 | [read](digests/2026-12/2026-12-30-digest.md) |
| 2026-12-29 | ⏸ Held | 0 saved | – |
| 2026-12-28 | ✅ Sent | 14 | [read](digests/2026-12/2026-12-28-digest.md) |
| 2026-12-24 | ✅ Sent | 12 | [read](digests/2026-12/2026-12-24-digest.md) |
| 2026-12-23 | ✅ Sent | 15 | [read](digests/2026-12/2026-12-23-digest.md) |
| 2026-12-22 | ⏸ Held | 3 saved | – |
| 2026-12-21 | ⏸ Held | 3 saved | – |
| 2026-12-18 | ✅ Sent | 12 | [read](digests/2026-12/2026-12-18-digest.md) |
| 2026-12-17 | ✅ Sent | 12 | [read](digests/2026-12/2026-12-17-digest.md) |
| 2026-12-16 | ✅ Sent | 12 | [read](digests/2026-12/2026-12-16-digest.md) |
<!-- INDEX:END -->

**Status key:** ✅ Sent · ⏸ Held (stories saved in `pending.md` for the next edition) · 🧪 Test run. The table shows the newest 30 runs; the full archive is in `digests/`.

## Repo layout

| Path | What it is |
|------|------------|
| `README.md` | This page: the project overview, the live status and count of recent editions, and the setup guide |
| `digests/YYYY-MM/` | The archive. One folder per month, one file per sent edition, named `YYYY-MM-DD-digest.md` |
| `pending.md` | The holding area. Strong stories from thin days wait here and are added to the next edition, then the file is reset |
| `docs/EDITORIAL-GUIDE.md` | The editorial rules: format, tone, topics and trusted sources |
| `docs/SCHEDULER-PROMPT.md` | A copy-paste version of the scheduler prompt, with placeholders for your own details |
| `LICENSE` | MIT licence: free to reuse with credit |

## How it works

On every weekday at a fixed time, a Claude scheduled task starts a fresh session and runs the same workflow from start to finish, with no one watching.

```mermaid
flowchart TD
    A["Scheduled task fires (weekdays)"] --> B["Read last-run time, pending.md and past editions"]
    B --> C["Crawl: search each topic inside the time window"]
    C --> D["Verify: open every link and check source and date"]
    D --> E{"8+ good stories, or already held 2 days?"}
    E -- "No" --> F["Hold: save stories to pending.md"]
    E -- "Yes" --> G["Send: write the edition to digests/YYYY-MM/"]
    F --> H["Update the status table and last-run marker in this README"]
    G --> H
    H --> I["Commit and push to GitHub"]
    I --> J["Email via Gmail, labelled Tech Digest"]
```

1. **Time window.** Each run covers everything published since the previous run, up to the moment it starts. That is about 24 hours on a normal weekday and about 72 hours on a Monday, so the weekend is covered. The previous run's time is stored in the `LAST-RUN` marker in this README, so nothing is missed or repeated, even after a skipped run.
2. **Crawl.** The run searches each topic separately and gathers 20-30 candidate stories inside the window.
3. **Verify.** Every link must be a primary or highly authoritative source, such as the company's own announcement, a regulator, a paper, or original reporting from an established outlet. Newsletters, aggregators, social posts and rumour sites are not allowed. Each page is opened to confirm it is the real article, was published inside the window, and supports what the summary says.
4. **Hold or send.** If there are fewer than 8 good stories, the run holds them in `pending.md` instead of sending a thin edition. After 2 held days in a row, it sends whatever it has.
5. **Write and save.** A sent edition has 8-12 stories (up to 15 on Mondays, which cover the weekend, and when catching up after held days), each with a headline, a 1-2 sentence neutral summary, a reading time and a source link. It is saved to `digests/YYYY-MM/`, and the status table, counters and `LAST-RUN` marker in this README are updated.
6. **Email.** The run emails the edition through Gmail, applies a "Tech Digest" label, and keeps it out of the inbox so a daily email does not clutter it.

## How it was tested

Before going live, a one-off test run did the whole pipeline with a single story: crawl, save to GitHub, and email through Gmail. It confirmed that:

- a scheduled run can push to this repo without anyone approving it;
- the email arrives, is labelled, and stays out of the inbox;
- the digest looks right on GitHub.

The test also found two problems that were fixed: `=====` banner lines were rendered as huge headings, so editions now use proper Markdown headings, and one story came from a newsletter, so the source rules were tightened. The test outputs were then deleted, so the archive starts clean.

## Set up your own

You need a Claude account with scheduled tasks, a GitHub account, and (optionally) a Gmail account.

1. **Create a repo** on GitHub, public or private, or fork this one.
2. **Add the files.** Copy `README.md` (keep the `STATS`, `LAST-RUN` and `INDEX` marker comments, because the run edits between them), `pending.md`, `docs/EDITORIAL-GUIDE.md`, `docs/SCHEDULER-PROMPT.md` and `LICENSE`.
3. **Let Claude push to your repo.** Install the Claude GitHub App on your account and give it access to this repo. Without it, runs can read the repo but not save to it.
4. **Connect Gmail** in Claude's connector settings if you want the email. Without it, the digest is still saved to GitHub.
5. **Create the scheduled task.** Open [`docs/SCHEDULER-PROMPT.md`](docs/SCHEDULER-PROMPT.md), replace the `{{PLACEHOLDERS}}` with your name, email, timezone, repo and region, and paste it as the prompt of a new weekday scheduled task at the time you want.
6. **Test before you trust it.** Ask Claude for a one-off, one-story test run of the same prompt, then check the commit in your repo and the email. Delete the test files once you are happy.
7. **Optional: tidy Gmail.** Open one digest email, choose ⋮ → "Filter messages like this", and apply the label, skip the inbox and mark as read. The run already does this for the emails it sends.

## FAQ and troubleshooting

| Problem | What to check |
|---------|---------------|
| No edition today | The day was probably held. Look for ⏸ Held in the table above and the saved stories in `pending.md`. |
| No email arrived | Check Spam and the "Tech Digest" label. Digests skip the inbox and are marked as read. Check that the Gmail connector is connected. |
| The run could not save to GitHub | The Claude GitHub App needs access to the repo. Reinstall it or add the repo, then run a test. |
| Two digests on the same day | You probably have two scheduled tasks. Keep one. |
| The digest shows giant headings | Editions must use Markdown headings (`#`, `###`), not lines of `=====`. |
| Stories look old or are missing | The window starts at the `LAST-RUN` marker. If a page shows only a date, not a time, borderline stories are included only when clearly new. |
| Too many emails piling up | Use the label and search `label:tech-digest older_than:30d` once a month to clear old ones. The archive in `digests/` is the permanent copy. |
| I want other topics or a different time | Edit the topic list in the scheduled task prompt, or change the task's schedule. |

## Licence

Released under the [MIT Licence](../LICENSE). In short: you may use, copy and adapt this project, including for your own digest, as long as you keep the copyright notice and give credit.
