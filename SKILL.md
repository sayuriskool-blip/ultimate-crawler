---
name: ultimate-crawler
description: Find public sources with Ketch, read them locally with fastCRW, and retrieve video captions. Use for research that needs direct evidence, missing page content, Reddit comments, or read-only use of an authorized browser session.
---

# Ultimate Crawler

1. Find public sources with `ketch search`. Use a direct URL when known. Keep private text and links out of external search services.
2. Read with local `crw scrape --no-images --no-links URL`. If the page is accessible but extraction is incomplete, try `ketch scrape URL` or one `crw scrape --js URL` pass. Check the actual text for the requested evidence. A title or success code can hide missing content.
3. For Reddit, start with the full public thread URL and local fastCRW. If comments matter, verify that actual comment text is present.
4. For video captions, use `yt-dlp --ignore-config --skip-download --no-playlist --write-subs --write-auto-subs --sub-langs en URL` in a working folder. Adjust the language to the request and verify the timed text.
5. If sign-in is required, use the owner's authorized, already signed-in local browser for read-only research. On Snowball, use Chrome Profile 1. In Claude, use Claude in Chrome if connected. Keep cookies in the browser. If the local session is unavailable or a site requests verification, ask the owner before proceeding. A cloud browser is not a login fallback.
6. Search the full extracted text locally for relevant passages. Expand an incomplete excerpt. If the original is unavailable, try an official public copy or an archive when appropriate. Cite the source actually read, note the date of any archive, and report missing content.

See [public access tests](research/Public-access.md) and [tool comparisons](research/Decision.md) when investigating a failure.