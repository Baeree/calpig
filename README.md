# calpig

A terminal calendar viewer for [Proton Calendar](https://proton.me/mail/calendar) share links.

Reads one or more read-only Proton Calendar ICS share URLs from a plain text file and renders upcoming events as colored day boxes — with an optional month-grid view.

```
🗓  Next 3 days — through Sun Dec 13

╭─ Thu Dec 10   today
│ • all day            folders due
│ • 4:30pm–6:30pm      preparing food
│ • 4:30pm–7:30pm      call mom
╰───────────────────────────────

╭─ Fri Dec 11   tomorrow
│ • 9:30am–3:30pm      eating at dons. 
╰───────────────────────────────
```

## Features

- **Days view** (`calpig 7`) — colored boxes per day, alternating purple/cyan, `today`/`tomorrow` markers
- **Month view** (`calpig month`, `calpig month jan`, `calpig month 12`) — month grid with busy days highlighted, full day boxes below
- Multiple calendars — put as many share links as you like in the link file, one per line; events are merged and deduplicated
- Recurrence support — DAILY / WEEKLY / MONTHLY rules with `INTERVAL`, `COUNT`, and `UNTIL` handled correctly (no ghost events from expired series)
- All-day events, UTC and local timestamps, timezone-aware (default: America/New_York)
- Emoji icons for known event types (meetings, Chöd, union meetings…)

## Setup

1. In Proton Calendar: **Settings → Calendars → ⚙️ on a calendar → Share link**, copy the link.
2. Save your link(s) in a file (default: `~/Documents/calendar`), one URL per line:

   ```
   https://calendar.proton.me/api/calendar/v1/url/.../calendar.ics?CacheKey=...&PassphraseKey=...
   ```

3. Install:

   ```bash
   git clone https://github.com/Baeree/calpig.git
   cp calpig/calpig ~/bin/calpig
   chmod +x ~/bin/calpig
   ```

Requires Python 3.9+ with the standard library only (uses `zoneinfo`).

## Usage

```
calpig          # next 7 days
calpig 30       # next 30 days
calpig month    # current month
calpig month jan# January (rolls to next year if already past)
calpig month 12 # month by number
```

The link file location is `$HOME/Documents/calendar` by default — edit the `LINKFILE` variable in the script to change it.

## Notes

- Share links are read-only but unlisted: anyone holding the URL can see the calendar. Keep the link file private.
- Proton's share feeds can lag behind the live calendar (their advertised refresh interval is ~4 hours).
- This is an unofficial tool, not affiliated with Proton.
