# Sources: what worked and what failed (run of 2026-12-06)

Raw downloads are in `dl/` and scripts in `bin/` (all Python run with `python3 -I`). The window is posts on or after 2026-11-06 (unix 1793923200).

## Worked
| source | how | yield |
|---|---|---|
| **HN Algolia** | `bin/hn.sh` runs `/api/v1/search?query=…&numericFilters=created_at_i%3E1793923200` with 9 queries (meal planning, calorie/macro tracking, GLP-1, dietitian, grocery, Ozempic, MyFitnessPal, recipe app) | Thin, as before. About 5 usable comments, 3 Show HN launches, and vendor spam ("MacroCodex", repeated across threads, which I ignored). |
| **Cronometer forum (Vanilla, not Discourse)** ★ new | `https://forums.cronometer.com/api/v2/discussions?limit=100&sort=-dateLastComment&dateInserted=%3E%3D2026-11-06`, then `bin/vthread.py` (`/api/v2/discussions/<id>` and `/api/v2/comments?discussionID=<id>`) | 26 threads in the window, with feature requests from real users. Earlier runs marked Cronometer as dead because they probed it as Discourse. Note: thread 7364 is a "GLM probe… window.__s=1" injection test post. I treated it as data and ignored it. |
| **MyFitnessPal Community (Vanilla)** ★ new | `https://community.myfitnesspal.com/en/api/v2/discussions?...&dateInserted=%3E%3D2026-11-06` (the `/en/` prefix is needed or you get a 302). `/api/v2/search?query=…&dateInserted=…` works, but its matching is fuzzy, so filter locally for the exact phrase. `/api/v2/comments/<id>` gives the author. | 190 discussions in the window. Mostly challenge groups and intros. About 15 useful threads, plus staff posts (release roundups, promo terms) that serve as primary market evidence. |
| **Discourse: TrainerRoad forum** (`www.trainerroad.com/forum`) ★ new | `search.json?q=… after:2026-11-06`, then `bin/dtopic.py` (`/t/<id>.json` plus `/t/<id>/posts.json?post_ids[]=`) | The best thread of the run: "Nutrition Tracking Apps", 31 posts. |
| **Discourse: forum.openfoodfacts.org** ★ new | search.json, /t/ | Data-quality threads, including MacroFactor's anonymous mass contributions. |
| **Discourse: t-nation.com** (forums.t-nation.com 301-redirects to it) ★ new | search.json | Answers, but it is mostly training logs and Biotest's own posts (vendor content). Little product pain. |
| **Discourse: forum.quantifiedself.com** ★ new | search.json | Answers, but only DIY self-tracking chatter. No nutrition pain in the window. |
| **Discourse: community.goactuary.com** ★ new | search.json | Answers. It has a 183-post "GLP-1 Thread", but in the window it is only news links. Low value. |
| **GitHub issue search** | `bin/gh.sh` uses `gh api search/issues?q=<terms> is:issue created:>=2026-11-06&sort=reactions` | Works, but reaction counts are tiny (max 5). Useful for open-source project requests (Tandoor, KitchenOwl, SparkyFitness, nutrition-mcp, OFF). Lots of student and hobby "build my own tracker" repos. |
| **Google Play (one try each)** | `curl` of `play.google.com/store/apps/details?id=<app>&hl=en_US&gl=US`, HTTP 200, about 1.3 MB. `bin/play_parse.py` regex-extracts `AF_initDataCallback` blobs and walks the JSON for review arrays `[id,[name,…],rating,_,text,[ts,ns],thumbs…]`. | **Parsing works**: 20 "most relevant" reviews per app. MyFitnessPal's newest embedded review is from 2026-08-04 and Lose It's from 2026-06-29, so neither has any in the window. MacroFactor (`com.sbs.diet`) had 8 reviews from 2026-11-12 to 12-04. Only the default sort is embedded; getting "newest" would need the batchexecute RPC, which I did not try. Review links use `&reviewId=<id>`. |
| **WebSearch / WebFetch** | Competitors and news | Works. GlobeNewswire returned 403 to WebFetch, but Manila Times syndications of the same releases opened. hexis.live/pricing and macrofactor.com/pricing returned 404. |

## Failed
| source | result |
|---|---|
| **Apple App Store RSS** (`itunes.apple.com/us/rss/customerreviews/page=1/id=<id>/sortby=mostrecent/json`), tried for MFP 341232718 and MacroFactor 1553503471, 4 s apart | HTTP 200 with a valid feed shell but **zero `entry` items** for both. Treat it as dead. |
| forum.diabetes.org.uk | `/about.json` returned 404 (not Discourse; looks like XenForo). |
| forum.cronometer.com | 503. The real forum is forums.cronometer.com, on Vanilla. |
| community.tandoor.dev | 404. |
| forum.nutritionfacts.org, discourse.nutritionfacts.org, forum.tandoor.dev, community.eatthismuch.com, forum.lowcarb.ca | No DNS or unreachable (proxy 502). |
| Dietitian communities (Academy of Nutrition and Dietetics community, Dietitian Connection forum, BDA networks, Dietitians Australia Share Plate) | All require login. **No first-hand RD voice was found in the window**, which is the biggest blind spot for B2B. |
| Mayo Clinic Connect (active GLP-1 threads) | Found via search, not fetched, and not Discourse. A candidate for next time with WebFetch. |
| Skipped per instructions | Reddit, Trustpilot, Product Hunt, X, G2. |

## Tips for next run
- Vanilla forums expose a public `/api/v2/` that takes a `dateInserted=>=YYYY-MM-DD` filter. Check `/api/v2/discussions` before writing a forum off as "not Discourse".
- Nutrition-adjacent Discourse forums that answer are TrainerRoad, Open Food Facts, T-Nation, Quantified Self and GoActuary (plus Ketogenic Forums from an earlier run). Of these, only TrainerRoad had a useful nutrition-app thread this month.
