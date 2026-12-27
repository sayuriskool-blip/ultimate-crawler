# Public page access checks on Snowball

Fresh checks using the installed Ketch and fastCRW commands. Public links only. No private sessions or account connections. An empty result means no body after removing the Ketch metadata header.

| Link | Ketch | fastCRW | What the evidence actually supports |
|---|---|---|---|
| [Instagram](https://www.instagram.com/nasa/p/DbtErSrlB2J/) | Caption and 12 Reply labels | Caption | Curiosity at Valle Grande. Wrong rover for the Perseverance query. Reply labels do not prove complete coverage. |
| [Facebook](https://www.facebook.com/NASA/posts/a-new-meaning-to-finding-yourselfour-perseverance-mars-rover-can-now-pinpoint-it/1458498258978879/) | Empty | Post text | Perseverance can locate itself without Earth operators. No comment thread returned. |
| [Reddit](https://www.reddit.com/r/space/comments/lpx9c7/perseverance_rovers_descent_and_touchdown_on_mars/) | Empty | Post and visible comments | The ordinary linked page returned comments. Both the Reddit JSON request and Pullpush request returned HTTP 403. Not a complete comment export. |
| [X](https://x.com/NASA/status/1998078890498031979) | Empty | Post text | Electrical sparks on Mars. X's public embed endpoint also returned the post. |

The [Hacker News item endpoint](https://hn.algolia.com/api/v1/items/8863) returned 32 top-level replies. A mirror of the same source is not independent confirmation.

The relevant distinction for Meta is a specific public post versus a whole feed. [Meta's application guide](https://developers.facebook.com/documentation/meta-content-library/get-access/mcl-application-guide) describes eligibility and review for research access. No application was submitted.

These were direct retrieval tests, not a new Claude run. The shared research rule was left unchanged. This report does not install a skill or enable automatic retries.

## Claude retest on Snowball

On the same r/space post, Claude's first attempt with ordinary HTTP requests returned no comments. The local fastCRW command returned reader comments about the parachute and sky crane. A fresh Claude session given the proposed Reddit and browser wording read an actual comment from [r/Coffee](https://www.reddit.com/r/Coffee/comments/8fn6ur/scott_rao_v60_tutorial_breakdown/). The assistant chose the local Claude in Chrome extension for a hypothetical sign-in and said it would ask if the connection failed. No signed-in page was opened. The extension was offered by Claude's tool search. A live browser connection and Instagram account are unverified.

A separate [backpack thread](https://www.reddit.com/r/BuyItForLife/comments/1n1y2m6/backpack_recommendations/) returned a verification screen. [Another discussion](https://www.reddit.com/r/BuyItForLife/comments/1ttcjow/bifl_backpack_brands/) gave substantive comments. They are different sources and cannot substitute for each other when the requested evidence is a specific comment.
