# Handover — Warneford School calendar feed

Everything needed to take this over, move it to another GitHub account, or
rebuild it from scratch. Written to live in the repo so it travels with it.

---

## 1. What this is

The school publishes term dates, parents' evenings, INSET days and so on only
on its website calendar. There is no official iCal feed and no email
notification, so the only way to keep up is to remember to check the page.

This repo mirrors that calendar into a standard `.ics` feed, refreshed twice a
day by GitHub Actions and served over GitHub Pages, so it can be subscribed to
from Outlook, Google Calendar, iOS or anything else that speaks iCalendar.

It is an unofficial mirror. **The school website remains authoritative.**

---

## 2. Current deployment

| | |
|---|---|
| GitHub account | `DaveG1901` |
| Repository | `Highworth_Warneford_Calendar` (public) |
| Feed URL | `https://daveg1901.github.io/Highworth_Warneford_Calendar/calendar.ics` |
| Schedule | 06:23 and 18:23 UTC daily |
| Secret required | `CALENDAR_PAT` (fine-grained PAT, Contents: read and write) |

The repo **must** be public. Subscribed calendars are fetched anonymously —
Outlook and Google cannot present a token — so the `.ics` has to be reachable
without authentication. On a private repo, `raw.githubusercontent.com` requires
a token and Pages requires a paid plan.

Nothing personal is stored in the repo. Keep it that way: no child's name, no
class or year group, no contact details.

---

## 3. How it works

The school website (e4education / Juniper platform) renders its calendar
client-side from a JSON endpoint. No cookies, no authentication, no JavaScript
rendering needed:

```
https://www.warnefordschool.org/calendar/api.asp
    ?pid=9&viewid=1&calid=1&bgedit=false
    &start=YYYY-MM-DD&end=YYYY-MM-DD&_=<epoch_ms>
```

It returns a JSON array of events with `id`, `title`, `desc`, `start`, `end`,
`allDay`, `url` and a human-readable `recurrence` string.

`school_calendar.py` (standard library only, no dependencies):

1. Walks month-sized windows, padded a week either side — 1 month back and 13
   months ahead by default, so roughly 15 requests per run, about 12 seconds.
2. Dedupes by the school's own event `id`, which gives stable `UID`s. This is
   what stops subscribers accumulating duplicate events on every refresh.
3. Normalises the events (see section 7 for the awkward cases).
4. Writes `calendar.ics` and updates `state.json`.

`state.json` holds a content hash, `SEQUENCE` and `LAST-MODIFIED` per event, so
output is byte-identical between runs unless the school actually changed
something. That means git only records a commit on a real change, and calendar
clients only see a modification when there genuinely is one.

The workflow commits any change and pushes. Pages then republishes.

### Files

| File | Purpose |
|---|---|
| `school_calendar.py` | Fetches, parses, writes the `.ics`. All the logic is here. |
| `.github/workflows/update-calendar.yml` | Twice-daily schedule, runs the script, commits if changed. |
| `calendar.ics` | **Generated.** The published feed. Do not hand-edit. |
| `state.json` | **Generated.** Sequence tracking. Do not hand-edit, but *do* carry it across on a move — see section 5. |
| `sample.json` | A real captured API response, for offline testing with `--json-file`. |
| `README.md` | Setup and subscription instructions. |
| `HANDOVER.md` | This file. |

---

## 4. Moving it to another GitHub account

**The feed URL will change.** That is the one thing that genuinely breaks on a
move, because the URL contains the account name. Anyone subscribed — including
you, on every device — must re-subscribe to the new URL. Plan for that.

### Option A — transfer the repository (keeps commit history)

Settings → General → Danger Zone → Transfer ownership.

Then on the receiving account, in order:

1. **Recreate the secret.** Repository secrets do not come across with a
   transfer. Create a new fine-grained PAT on the new account (Contents:
   read and write, scoped to this repo only) and save it as `CALENDAR_PAT`.
   *Verify this rather than assume — if the first run after the move fails on
   `git push`, this is why.*
2. **Re-enable Actions and the schedule.** Transferred repos commonly need
   workflows switching back on, and scheduled workflows in particular may be
   inactive until the first manual run. Actions tab → enable → Run workflow.
3. **Re-enable Pages.** Settings → Pages → Deploy from a branch → `main` /
   root. The new URL is `https://<new-account>.github.io/<repo>/calendar.ics`.
4. **Re-subscribe** everywhere, and remove the old subscription first so you
   don't end up with every event twice.
5. **Re-enable watching** (Watch → All Activity) if you want change emails.

GitHub redirects old repository URLs after a transfer, but I would not rely on
the old *Pages* URL redirecting. Treat it as dead.

### Option B — recreate from scratch

Follow `README.md`. Takes about twenty minutes.

If you do this, **copy `state.json` across** before the first run. Without it
every event's `SEQUENCE` resets to 0. Some clients treat a lower `SEQUENCE` as
stale and may ignore subsequent updates to events they already hold. Carrying
the file over avoids the whole question.

### Making the URL portable in future

If this is likely to move again, or be shared widely, point a custom domain at
Pages (Settings → Pages → Custom domain, plus a CNAME at your DNS provider).
Then the feed URL belongs to you rather than to the GitHub account, and the
next move is invisible to subscribers.

---

## 5. Post-move checklist

- [ ] Workflow runs green when triggered manually
- [ ] Build step logs `fetched N raw records -> N usable events`, N plausible
- [ ] A commit from `github-actions[bot]` appears with `calendar.ics`
- [ ] New Pages URL returns a file starting `BEGIN:VCALENDAR`
- [ ] Old subscription removed, new one added
- [ ] A scheduled (not manual) run has fired — check after 24 hours
- [ ] Watching set to All Activity

---

## 6. Monitoring

Two signals, both by email, neither needing any extra infrastructure:

- **Workflow failure** — GitHub emails you by default. This is the one that
  matters: it is how you learn the school changed their website and the parse
  broke.
- **Content change** — if watching the repo, every update arrives as a commit
  notification with a diff showing exactly which date moved. Faster and more
  informative than waiting for the calendar client to refresh.

Note that GitHub may not email you about activity attributed to your own
account, which can include bot commits pushed with your PAT. If change emails
don't arrive, that is the likely reason; the fallback is to have the workflow
open an issue on change instead, which always notifies.

**Scheduled workflows are disabled after 60 days of repository inactivity.**
The `CALENDAR_PAT` exists to keep the repo looking active. If the feed silently
stops updating, check this first — GitHub emails a warning before it happens,
but it is easy to miss.

---

## 7. Known quirks and untested areas

Flagged honestly, because these are where it will bite.

- **Multi-day timed events are daily recurrences, not continuous blocks.** The
  API returns the careers evening as start 18/09 17:00, end 23/09 19:30, which
  read literally is one 126-hour event. It isn't — the API's own `recurrence`
  text reads "between 5:00pm and 7:30pm on 18/09/2026 until 23/09/2026", i.e.
  six evening sessions. Any timed event whose end *date* is later than its
  start date **and** whose end *time of day* is later than its start time of
  day is written as `FREQ=DAILY`. Pass `--no-daily-expand` to disable. There is
  no structured field distinguishing this from a genuinely continuous event;
  only the human-readable string carries it.
- **Timed events use `TZID=Europe/London`, not UTC.** Hence the `VTIMEZONE`
  block. With a UTC `DTSTART`, a daily recurrence spanning a clock change would
  hold UTC fixed and drift local time by an hour. Verified against the October
  transition.
- **All-day multi-day events are left as single blocks.** If the school means
  those the same way as the timed ones, the same expansion could be applied.
  Not currently done.
- **`desc` was empty on every captured event.** HTML stripping and entity
  decoding are implemented but untested against real description content.
- **The date window size is a guess.** Whether `api.asp` caps very wide ranges
  is untested, which is why it fetches month by month as the site itself does.
- **`--min-events` (default 1)** aborts without writing if the fetch returns
  suspiciously little, so a broken scrape cannot silently wipe a working feed.

---

## 8. If it breaks

1. Actions tab → latest run → read the failing step.
2. If **Build calendar.ics** failed or reported 0 events, the school's endpoint
   has changed. Open the calendar page in a browser with devtools on the
   Network tab, find the request the page makes, and compare it against the URL
   in section 3. Capture it as a HAR if you need someone to look at it — that
   is how this was built in the first place.
3. If **Commit if changed** failed on `git push`, the PAT has expired or lost
   permissions. Regenerate it.
4. Test parsing changes offline without touching the network:
   `python school_calendar.py --json-file sample.json --out /tmp/test.ics --state /tmp/s.json`

---

## 9. The preferred ending

The school has not yet been asked whether their website provider can publish
an official iCal feed. Calendar sync is a feature their platform vendor sells,
so it is plausible they can simply switch it on. Worth asking.

If that ever happens, subscribe to theirs and delete this repo. An official
feed is authoritative, won't break when they redesign the site, and won't make
one parent responsible for everyone else's term dates.
