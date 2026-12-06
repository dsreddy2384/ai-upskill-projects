# Sources: what worked and what failed (run of 2026-12-06, window from 2026-11-06)

Scripts are in `bin/` and raw downloads in `dl/`. Every quote in `pains.csv` was copied by `bin/build_csv.py` from the stored source text. HTML was stripped and whitespace collapsed; for GitHub bodies, the markdown markers `#*` and backticks were also removed.

| Source | Result | Notes |
|---|---|---|
| HN Algolia API (`bin/hn.py`) | **Worked, but thin** | I ran 30 queries; most hits were noise ("driver", "trucker" match loosely). Useful: about 6 comments on voice agents and CarPlay AI. There was nothing on mileage, field sales or trades. |
| Discourse `search.json` (`bin/disc.py`, `bin/dpost.py`) | **Worked** (UA `curl/8.5`) | community.home-assistant.io (best: in-car control, DIY car logbooks), forums.plex.tv (CarPlay media), forum.antennapod.org (audio interruption), forums.ankiweb.net, forum.obsidian.md (noise), community.openhab.org (noise), discuss.logseq.com (nothing). `/posts/by_number/<topic>/<n>.json` returns the full post text. |
| forum.jellyfin.org | **Failed** | `search.json` returns non-JSON (not Discourse search). |
| forum.audiobookshelf.org | **Failed** | Connection error (HTTP 000). |
| GitHub issue search (`gh api search/issues`, `bin/gh.py`) | **Worked** | Best source for voice-agent-in-car demand and Home Assistant Android Auto bugs. Many hits are aftermarket head-unit hacks (BMW NBT, Audi MIB) and noise. The repo-qualified query for `jmshrv/finamp` gave HTTP 422. |
| uberpeople.net (XenForo 2, custom theme) | **Worked** | `/forums/<Name>/` listing pages work (`page-1` returns empty; use the bare URL). Threads parse via `qid="post-text"` (`bin/xf_thread.py`). Post links `/posts/<id>/` 301 to the right post. Best source for gig-driver money pains. |
| thetruckersreport.com (XenForo 1) | **Worked** | Use the www.thetruckersreport.com domain; truckersreport.com only meta-refreshes there. 10 posts per page; parse `<li id="post-">` (`bin/xf1_thread.py`). Mostly off-topic for software; one settlement-audit thread was flagged as bot advertising. |
| teslamotorsclub.com | **Failed** | 403 to curl. |
| rivianforums.com | Responds 200 | Not mined (no time). |
| Google Play review pages (`bin/gp.py`) | **Worked** (one try each: Gridwise `com.gridwise.app`, Stride `com.stridehealth.drive`) | The guessed package IDs returned 404; the real IDs came from the Play search page. Reviews are in the `AF_initDataCallback` `ds:10` JSON blob: about 20 "most relevant" reviews, not newest, so only 2–3 per app fall in the window. Review links use `&reviewId=`. |
| Apple App Store RSS reviews | **Failed** | For Gridwise 1215991382 and Stride 1041591359, both `customerreviews/.../sortby=mostrecent/json` returned 200 with an empty feed (no `entry`), 4 s apart. App IDs came from the iTunes Search API, which works. |
| WebSearch / WebFetch | **Worked** | Used for market news (9to5Google, MacRumors, uber.com, IRS) and competitor checks. Some snippets had date conflicts (9to5Google "Nov 6, 2026" Gemini on Android Auto looks like the 2025 launch), so I did not use them. |
| Reddit, Trustpilot, Product Hunt, X, G2 | Skipped, as instructed | Product Hunt pages showed up in WebSearch results for DashVox and were not opened. |

**Gaps:** I found no source in the window for field sales reps, trades or field techs, or for commuter audio learning. These groups talk on Reddit, Facebook groups and vendor communities, which are blocked or not reachable here.
