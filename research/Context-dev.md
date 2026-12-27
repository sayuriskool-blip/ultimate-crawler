# Context.dev compared with fastCRW

Tested on Snowball, 26 December 2026, from a side chat run by Claude. Public pages only, no accounts, no logins, nothing installed. Context.dev was used without an API key. fastCRW 0.61.0 was the local command. Each page was judged by reading the returned text, not by its length or status code.

## 22 pages

| Page | fastCRW default | fastCRW `--js` | Context.dev |
|---|---|---|---|
| Reddit thread, r/buildapc | Post, no comments | Post and comments | Post and about 25 of 31 comments |
| Reddit thread, r/keyboards | Post and comments | not needed | Post and about 8 of 10 comments |
| Reddit community page | Yes | not needed | Yes |
| Reddit search page | "Blocked by network security" | Same block | Yes |
| Instagram profiles: natgeo, nationalparkservice, griffithobservatory | Login page on all three | Login page on 11 of 12 tries across four profiles | Recent posts on all three, fetched fresh |
| Facebook post | Cut-off preview | Full post and comments | Full post and comments |
| Facebook page feed | Description only | Newest post plus one shared post | Failed twice ("page isn't available") |
| X profile | Yes | not needed | Yes, 12-hour-old copy |
| TikTok video | Caption and counts, no comments | not tested | Caption and counts, no comments |
| Threads profile | Description only | Recent posts | Recent posts, 3-day-old copy |
| YouTube video | Cut-off description | Description, no transcript | Description and transcript |
| Stack Overflow | One minor answer, main answer missing | Same | Full page |
| Amazon product | Product and price | not needed | Wrong page: homepage content, no product or price, twice |
| Pinterest, Quora, Yelp, IMDb, arXiv PDF, Reuters, IRS | Yes | not needed | Yes (some copies up to 3 days old) |


## Findings

- `crw scrape <url> --js` recovered Reddit comments, Facebook comments, a Facebook page feed and Threads posts that the default command missed without reporting an error. This costs nothing and needs no new service.
- Context.dev was the only one that reliably returned Instagram profile feeds.
- Context.dev often returns saved copies. Read `cache_metadata.age_ms` before using it for news or prices. Forcing a fresh read needs an API key.
- Neither tool reports these failures as errors. The agent has to check that the page contains what was asked for.
- Search: on three questions Ketch gave better sources (irs.gov and the observatory's own site). Context.dev gave mostly third-party guides.
- Around 60 keyless Context.dev requests in one evening did not hit the daily limit. Rapid requests hit a short-term limit. The daily number is not published on the page I read.
- `--stealth` and `--proxy` were not used.

## Suggested order

1. `crw scrape <url>`
2. `crw scrape <url> --js` if the text is empty, cut short, a login page, or missing comments
3. Context.dev without a key, for public pages that still fail and for Instagram profiles
4. The owner's signed-in Chrome, for anything that needs an account

Not approved by Gatekeeper and not added to the shared rules.

## Billing and terms, checked 26 December 2026

- Free account: 1,000 credits once, no card. With a card on file: 5,000 once plus 1,000 a month. Pay as you go turns on automatic top-ups at setup, with a monthly limit that starts at $500. With top-ups off, requests stop with an error when credits run out.
- The [terms](https://www.context.dev/terms) ban accounts made with false information, getting around credits or billing, opening several accounts for free credits, and giving others direct access through one account. Each user of a public tool needs their own access.
- Licenses: fastCRW AGPL-3.0, Ketch MIT, yt-dlp Unlicense.
