# Ultimate Crawler

A research skill for Claude Code and Codex. It combines public search, local page reading, and timed captions, with an authorized local browser for read-only research when a site requires sign-in.

[Read the complete skill](SKILL.md).

| Dependency | Purpose | License |
|---|---|---|
| [Ketch](https://github.com/1broseidon/ketch) | Search and read public sources | MIT |
| [fastCRW](https://github.com/fastcrw/crw) | Local page extraction | AGPL-3.0 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Timed captions | Unlicense for the Python project |

The earlier trials used Ketch 0.22.1, fastCRW 0.61.0, and yt-dlp 2026.12.12 on Windows and macOS. Live reuse of the Instagram sign-in remains unverified.

See [public access tests](research/Public-access.md) and [tool comparisons](research/Decision.md) when investigating a failure.

[Research archive](research/) contains source catalogs, upstream material, tests, and findings. Its reports reflect the dates and setups tested. Copied files retain their upstream terms.