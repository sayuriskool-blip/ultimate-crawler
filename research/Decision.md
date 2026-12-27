# Research tools tested on Snowball

## Decision

Ketch for discovery, fastCRW for a first read, Ketch as a second reader and yt-dlp for timed captions. Check primary sources directly when possible. Use a direct post link over a profile. Ketch did best for the individual Instagram post. Check a second independent source for important claims. Two readers of one page only check extraction.

Gatekeeper approved the commands Ketch 0.22.1, fastCRW 0.61.0 and yt-dlp 2026.12.12. The Ketch skill was declined for missing fallbacks and fixed clipping. The approved research sentence was deployed in ai-setup commit 219abba to both agents on all three computers. No new skill was installed. DDGS was taken off PATH on Snowball and the offline API directory remains a local trial only. Snowball also has a separate fastCRW 0.60.1 Claude connector with local SearXNG. It was left intact.

## End-to-end results

Both Codex and Claude on Snowball found the JSON behavior, M74 in a public Facebook post and Pytrine in Reddit comments. Both chose fastCRW after Ketch gave insufficient content. They were given the tool list and access to the Ketch instructions. A repeat check of the direct Instagram post produced 12 Reply labels via Ketch. A second public Facebook post yielded its text with fastCRW. A separate public reader also failed to give complete profile feeds. No accounts connected.

Both agents on Snowball and MacBook Pro passed a real search, page read and English caption download for the same YouTube sample, with the short proposed rule in the test prompts. Captions had timed English text. No video downloaded. These initial four checks demonstrate use under instruction, not automatic discovery or exact total chat costs. Temporary T3 test projects were deleted. SayuriDucktop subsequently passed both agent trials with the same versions and model. Claude needed a full path for yt-dlp, then a hardlink in ~/.local/bin restored command lookup in PowerShell and Bash. Recheck after WinGet updates. No changes to shared instructions until authorization.

## What actually worked

Ketch v0.22.1 auto returned a relevant first link on all four queries below in 0.54 to 1.10 seconds each. The Reddit link was a matching recurring thread, not the exact thread tested for reading. The explicit DuckDuckGo plus Exa run reported throttling on DuckDuckGo and missed Reddit. DDGS timed out three times. Web Researcher reported a search rate limit on all four and its default academic search missed the intended Transformer paper in the first three results. The trials shared a network and time window. This is not a general speed ranking.

- site:docs.python.org json encoder decoder Python
- site:reddit.com/r/Python "Showcase Thread"
- site:arxiv.org "Attention Is All You Need"
- site:gutenberg.org Pride and Prejudice Jane Austen

Reading checks used identifiable text, not exit code or a page title. Some markers were chosen after reviewing returns. These are examples of coverage, not unbiased accuracy estimates. Ketch used uncached trimmed text. fastCRW 0.61.0 suppressed links and images. Web Researcher 1.53.0 used anonymous focused queries with max_length 4000, including its extra matches. A miss can reflect a shorter requested result. The two profile checks required a feed of actual posts.

| Sample | Target | Ketch | fastCRW | Web Researcher |
|---|---|---|---|---|
| [docs](https://docs.python.org/3/library/json.html) | repeated names | found | found | found |
| [hn](https://news.ycombinator.com/item?id=8863) | coda troll | found | miss | miss |
| [reddit](https://www.reddit.com/r/Python/comments/1yctf4f/showcase_thread/) | polytypo | miss | found | miss |
| [instagram](https://www.instagram.com/nasa/) | post feed | miss | miss | miss |
| [facebook](https://www.facebook.com/NASA/) | post feed | miss | miss | miss |
| [youtube](https://www.youtube.com/watch?v=rfscVS0vtbw) | started programming | miss | miss | found |
| [pdf](https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf) | dummy pdf file | found | found | found |
| [paper](https://arxiv.org/abs/1706.03762) | 28.4 bleu | found | found | found |
| [gov](https://www.legislation.gov.uk/ukpga/2018/12/contents) | schedule 19 | found | found | miss |
| [book](https://www.gutenberg.org/ebooks/1342) | 1813 | found | found | miss |
| [stats](https://api.worldbank.org/v2/country/JPN/indicator/SP.POP.TOTL?format=json&date=2023) | 124516650 | found | found | found |
| [igpost](https://www.instagram.com/nasa/p/DfSi56IFwZK/) | 12.5 million | found | found | found |
| [fbpost](https://www.facebook.com/NASA/posts/explore-the-night-sky-this-image-from-nasas-hubble-space-telescope-shows-the-stu/1112677723560936/) | m74 | miss | found | miss |

Ketch 8/11, fastCRW 9/11, Web Researcher 6/11 across direct links. At least one found the target in each case. All missed both profile feeds. The Instagram response from Ketch showed some replies. The Facebook result confirmed only post text. The Reddit result contained actual comment text. No proof of full threads, private posts, video understanding or access across accounts. The YouTube sample had English captions through the end of the 4h 26m video in yt-dlp, with no video download. Web Researcher also returned a timed transcript excerpt. Some Web Researcher results identified Jina as an external service, including the Meta profiles and Reddit. Keep sensitive links out of public services.

## What saved tokens

A 4,000-character cap missed three of the eight Ketch hits. One was a late Hacker News comment. On five fresh questions, the first three keyword hits per page, with 130 characters before and 440 after each, resolved only two questions. Expanding the search and using another source resolved the others.

| Question | Initial term | Full page tokens | First excerpt tokens | Outcome |
|---|---|---:|---:|---|
| [Does Python datetime support leap seconds?](https://docs.python.org/3/library/datetime.html) | leap seconds | 26225 | 426 | Answered |
| [How does HTTP define a Retry-After field value?](https://www.rfc-editor.org/rfc/rfc9110.html) | retry-after | 212966 | 508 | Expanded to Retry-After field value |
| [What is WCAG AA minimum contrast for ordinary text?](https://www.w3.org/TR/WCAG22/) | contrast (minimum) | 30929 | 412 | Answered |
| [How long did Apollo 11 last?](https://www.nasa.gov/mission/apollo-11/) | duration | 1948 | 13 | Needed a second NASA source |
| [How far away is the Moon on average?](https://science.nasa.gov/moon/facts/) | average distance | 2033 | 11 | Expanded to average |

The second [NASA mission table](https://www.nasa.gov/wp-content/uploads/static/history/SP-4012/vol3/table2.39.htm) used the label "Length of mission". The first pages totaled 274,101 tokens and the table added 911. The first excerpts totaled 1,370 tokens and three follow-ups added 689. The 2,059 figure measures excerpt text with source links, using OpenAI o200k_base. It excludes search results, tool calls, prompts, surrounding checks and reasoning. Full pages were fetched locally. This is a reading strategy tested manually, not an automatic feature enabled for every chat. It does not demonstrate equal recall on open-ended questions.

## Source and licensing notes

- [Ketch](https://github.com/1broseidon/ketch/releases/tag/v0.22.1), MIT. [Exact upstream skill copy](ketch.txt), about 6,235 tokens if loaded. Keep it available on demand. Use an uncached recheck for changing facts.
- [fastCRW](https://github.com/fastcrw/crw), AGPL-3.0. [DDGS](https://github.com/deedy5/ddgs), MIT. [Public APIs Lookup](https://github.com/areqpl/public-apis-lookup), MIT. Already on Snowball.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp), Python package 2026.12.12, Unlicense. Installed separately for captions. [tiktoken](https://github.com/openai/tiktoken), MIT, used in the temporary test environment for counts.
- [Web Researcher](https://github.com/zoharbabin/web-researcher-mcp), MIT. Tested temporarily. Its raw list of 24 tools was about 29,000 tokens as serialized by the test. Clients may load far less. Reserve for focused lookups, files and citations. Check citations independently.
- [OpenCLI](https://github.com/jackwener/OpenCLI/blob/main/docs/adapters/index.md), Apache-2.0, optional only. Its browser can use signed-in sessions and can write. No browser integration tested or authorized. [Agent Reach](https://github.com/Panniantong/Agent-Reach/blob/main/docs/README_en.md), MIT, documents account requirements. [Web Intel](https://github.com/dewdad/web-intel), MIT, and [OMK Crawling](https://github.com/dmae97/omk-crawling), Apache-2.0, use shell-based setup and additional dependencies. These were documentation reviews only.
- [Test measurements](Trial-data.json). A reviewer independently searched for alternatives and agreed with the final combination. No universal winner or access guarantee was established.
