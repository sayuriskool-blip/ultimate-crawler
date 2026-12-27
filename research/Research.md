# Broad internet research on Snowball

## What adds the most coverage

Search in Claude or Codex and DDGS can find pages. Local fastCRW can read pages, follow links and extract text from some PDFs. A second route is direct access to the records behind a site. A third is looking up older copies or another edition. Each route can find things the others miss.

The connected FastCRW service listed 4,297 data operations in this session. Several operations can belong to one provider. The first listing showed a cost of one credit. This is separate from the local executable, whose data connector listing requested credentials.

The MIT [Public APIs Lookup](https://github.com/areqpl/public-apis-lookup) command is now installed separately on Snowball. It searches an offline list, not the records themselves. I counted 1,571 distinct HTTP or HTTPS links in 51 category labels. 726 rows are marked as needing no login. The directory has duplicates and malformed rows. Treat it as leads and check current provider documentation. A local search found Crossref, Open Library and World Bank.

## Existing skills worth reviewing

- [Public APIs Lookup text](public-apis-lookup.txt) for source discovery. The original examples use Unix paths. The installed command on Snowball is at C:/Users/PC/AppData/Local/Programs/ResearchTools/public-apis-lookup/scripts/query_apis.py.
- [Google DeepMind OpenAlex text](science-skills.txt) for scholarly records and references. [Source](https://github.com/google-deepmind/science-skills), Apache-2.0. Check budgets before large searches.
- [Internet Archive guide text](internet-archive-mcp-server.txt) for older pages, scanned books and editions. [Source](https://github.com/cyanheads/internet-archive-mcp-server), Apache-2.0. Needs its companion server.
- [Deep Research text](deep-research-skill.txt) is built around OpenCode tools. [Source](https://github.com/FMATheNomad/deep-research-skill), MIT. Poor fit for a shared Claude and Codex install.

The combined searches returned 5,170 unique listing IDs including irrelevant hits. Some directory requests were rate limited. No custom skill was created or activated. These are review copies, not instructions for agents to run.

## Live samples

Each match means a response contained the expected text. It does not establish that the entire source is available. For example, the map check only confirmed coordinates, the court check reached an index, and video metadata is not a transcript. No authenticated access tested. A separate fastCRW test returned the text of the [W3C sample PDF](https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf). Scanned documents, tables, audio transcription, translation, live feeds and interactive sites still need separate quality checks.

The [new Data.gov API](https://resources.data.gov/catalog-api/) requires a key. The old endpoint below is obsolete.

| Area and sample link | Expected text | Result |
|---|---|---|
| [Paper metadata](https://api.crossref.org/works/10.1038/nature14539) | Deep learning | matched |
| [Open papers](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI:10.1038/nature14539&format=json) | Deep learning | matched |
| [Citations](https://api.openalex.org/works/https://doi.org/10.1038/nature14539) | cited_by_count | matched |
| [Preprints](https://export.arxiv.org/api/query?id_list=1706.03762) | Attention Is All You Need | matched |
| [Books](https://openlibrary.org/isbn/9780140328721.json) | Matilda | unconfirmed |
| [Historic web](https://archive.org/wayback/available?url=example.com&timestamp=20100101) | web.archive.org/web/ | matched |
| [Library collections](https://www.loc.gov/search/?q=lincoln&fo=json&c=1) | Lincoln | HTTP Error 503: Service Unavailable |
| [Statistics](https://api.worldbank.org/v2/country/JPN/indicator/SP.POP.TOTL?format=json&date=2023) | Population, total | matched |
| [US regulations](https://www.federalregister.gov/api/v1/documents.json?per_page=1) | document_number | matched |
| [US government data](https://catalog.data.gov/api/3/action/package_search?q=climate&rows=1) | climate | HTTP Error 404: Not Found |
| [Corporate filings](https://data.sec.gov/submissions/CIK0000320193.json) | Apple Inc | matched |
| [Geography](https://www.wikidata.org/wiki/Special:EntityData/Q90.json) | Paris | matched |
| [Maps](https://api.openstreetmap.org/api/0.6/node/240109189.json) | Paris | unconfirmed |
| [Code](https://api.github.com/repos/python/cpython) | python/cpython | matched |
| [Technical Q&A](https://api.stackexchange.com/2.3/questions/11227809?site=stackoverflow) | sorted array | matched |
| [Datasets](https://huggingface.co/api/datasets?search=squad&limit=2) | squad | matched |
| [Forecasts](https://api.open-meteo.com/v1/forecast?latitude=48.85&longitude=2.35&current=temperature_2m) | temperature_2m | matched |
| [News](https://feeds.bbci.co.uk/news/world/rss.xml) | <item> | matched |
| [Video metadata](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=jNQXAC9IVRw&format=json) | Me at the zoo | matched |
| [Patents](https://patents.google.com/patent/US7654321B2/en) | US7654321B2 | HTTP Error 503: Service Unavailable |
| [Court opinions](https://www.courtlistener.com/api/rest/v4/search/?q=Brown%20v%20Board&type=o) | results | HTTP Error 401: Unauthorized |
| [Research datasets](https://api.datacite.org/dois?query=climate&page%5Bsize%5D=1) | climate | matched |
| [Audio collections](https://archive.org/advancedsearch.php?q=mediatype:audio&rows=1&output=json) | numFound | matched |
| [Books](https://openlibrary.org/works/OL45804W.json) | Matilda | unconfirmed |
| [Books](https://www.gutenberg.org/ebooks/1342) | Pride and Prejudice | matched |
| [Library collections](https://www.loc.gov/item/2004679122/?fo=json) | library of congress | HTTP Error 403: Forbidden |
| [Maps](https://api.openstreetmap.org/api/0.6/node/240109189.json) | lat | matched |
| [Patents](https://patents.google.com/patent/US10000000B2/en) | Coherent LADAR | HTTP Error 503: Service Unavailable |
| [Court opinions](https://www.supremecourt.gov/opinions/slipopinion/23) | Opinion | matched |
| [US government data](https://catalog.data.gov/dataset/?q=climate) | climate | unconfirmed |
| [News archive](https://api.gdeltproject.org/api/v2/doc/doc?query=climate&mode=artlist&maxrecords=3&format=json) | articles | HTTP Error 429: Too Many Requests |
| [Legislation](https://www.legislation.gov.uk/ukpga/2018/12/contents/data.xml) | Data Protection Act | matched |
| [Astronomy](https://images-api.nasa.gov/search?q=apollo%2011&media_type=image) | Apollo 11 | matched |

## Earlier scraper tests

## Original scraper comparison

Keep the search already in Claude and Codex for discovery and citations. Use local fastCRW to read the pages and DDGS for a second set of search results. Social research is one optional use case. No new skill is needed.

The .txt files here are unchanged copies of upstream instructions for review only. They are inactive. No skill, account, browser session, shared setup or paid service was connected. The local commands are available to agents with shell access on Snowball. Other computers have not been tested.

## Evidence

- [fastCRW](https://github.com/fastcrw/crw/releases/tag/v0.61.0) (AGPL-3.0). Checked the Windows archive against GitHub's SHA-256 digest. The local agent interface returned nine tools, with no search. The search command requested a separate search service. [Hub skill](crw.txt) claims built-in search and points to other skills. Avoid installing the hub by itself.
- Local reads returned the [Python manual](https://docs.python.org/3/library/json.html), [Hacker News discussion](https://news.ycombinator.com/item?id=8863), [r/Python](https://www.reddit.com/r/Python/) and visible comments in a [showcase thread](https://www.reddit.com/r/Python/comments/1yctf4f/showcase_thread/). Reddit's JSON feed gave a block page with a successful exit code. Verify the text before citing it. Full comment coverage was not established.
- [DDGS](https://github.com/deedy5/ddgs) 9.16.1 (MIT). [Skill text](ddgs.txt). The first result matched the Python JSON manual. The four Reddit hits about Python threads missed the showcase thread. No key required. The search engines receive queries and can limit requests. This is a separate command, not a search backend wired into CRW.
- These are small live checks. They do not measure relative speed or prove that local results match a paid service.

## Other candidates

- [last30days](https://github.com/mvanhorn/last30days-skill) (MIT) [instructions](last30days-skill.txt). Best fit for recent discussions. Some sources work without keys. Other paths use accounts or paid services. Check which sources actually returned evidence. Test Windows and macOS before rollout.
- [Agent Reach](https://github.com/Panniantong/Agent-Reach) (MIT) [instructions](Agent-Reach.txt). Useful for a broader mix of social platforms. Its current Reddit option lists login as required. The instructions are largely in Chinese.
- [Scrapling](https://github.com/D4Vinci/Scrapling) (BSD-3-Clause) [instructions](Scrapling.txt). Useful for repeated structured extraction. [Crawl4AI skill](https://github.com/brettdavies/crawl4ai-skill) (MIT or Apache-2.0) [instructions](crawl4ai-skill.txt) covers browser-heavy batch jobs. [Spider](https://github.com/spider-rs/spider) (MIT) is a Rust crawler. None guarantees access to social sites.
- [Playwright CLI](https://github.com/microsoft/playwright-cli) [instructions](playwright-cli.txt). Consider when a page needs clicks and the agent's own browser is insufficient.
- [Firecrawl CLI](https://github.com/firecrawl/cli) [instructions](cli.txt). Keep available for gaps. [Self-hosting](https://github.com/firecrawl/firecrawl/blob/main/SELF_HOST.md) involves running services and choosing any extra rendering or proxy infrastructure.
- [SearXNG](https://github.com/searxng/searxng) is a future option for a dedicated search service. DDGS needs less setup for occasional searches.

## Scope

[Directory results](catalog.json) contain 3,710 distinct listing IDs from 2,034 source labels returned by skills.sh. Includes forks and unrelated matches. Searches were capped at 100 per term. Cross-checks included GitHub, SkillsMP and ClawHub. The count is not a count of audited skills. Only fastCRW and DDGS were run in this first round. No credentials were supplied.
