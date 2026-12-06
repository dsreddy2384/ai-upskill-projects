# Pain themes: productivity while driving (evidence from 2026-11-06 to 2026-12-06)

Each theme is scored 1–5 on F (frequency), I (intensity), W (willingness to pay), R (reachability) and B (buildability: one person, MVP in 2 weeks). The quotes behind each theme are in `pains.csv`. Any theme at 18/25 or above gets a full competitor check. **No theme reached 18.** The closest, voice-agent-while-driving at 17, got a competitor check anyway.

| # | Theme | F | I | W | R | B | Total |
|---|---|---|---|---|---|---|---|
| 1 | voice-agent-while-driving | 4 | 3 | 3 | 4 | 3 | **17** |
| 2 | smart-home-control-in-car | 3 | 2 | 2 | 4 | 4 | 15 |
| 3 | rideshare-toll-reimbursement + pay-settlement-audit | 2 | 4 | 3 | 3 | 2 | 14 |
| 4 | vehicle-expense-tracking / true cost per mile | 3 | 2 | 2 | 3 | 4 | 14 |
| 5 | uber-scheduled-shifts | 3 | 4 | 2 | 3 | 2 | 14 |
| 6 | mileage-autotrack-reliability | 3 | 3 | 3 | 2 | 2 | 13 |
| 7 | diy-vehicle-logbook (car-data based) | 2 | 2 | 2 | 3 | 3 | 12 |
| 8 | carplay-media-ui-limits (+ missing-carplay-support) | 2 | 3 | 2 | 3 | 2 | 12 |
| 9 | offer-true-cost-per-mile | 2 | 3 | 2 | 3 | 2 | 12 |
| 10 | gig-tax-filing | 2 | 2 | 3 | 3 | 2 | 12 |
| 11 | hands-free-audio-learning | 1 | 3 | 2 | 2 | 3 | 11 |
| 12 | in-car-audio-interruption | 2 | 3 | 1 | 2 | 1 | 9 |
| 13 | phone-distraction-while-driving | 1 | 2 | 1 | 2 | 3 | 9 |
| 14 | in-car-voice-assistant-limits | 2 | 2 | 1 | 1 | 1 | 7 |

## 1. voice-agent-while-driving (17): killed
Developers want to direct AI coding agents by voice from the car.
- **F 4:** 6 rows in the window from 4 sources (claude-code ×2, orca, omnigent, 2 HN builders). Related issues: claude-code #108890 (21 reactions) and orca #47597 (16 reactions).
- **I 3:** A real annoyance ("not something a driver should be doing"), but people already have workarounds (phone voice mode over Bluetooth).
- **W 3:** Developers pay for tools, but the leading indie apps are free or freemium.
- **R 4:** These users concentrate on GitHub issues, HN, and agent-tool Discords.
- **B 3:** A phone-side voice bridge over SSH is doable in 2 weeks. CarPlay needs Apple's voice-conversational entitlement, and Android Auto does not allow third-party chatbots at all.

**Competitor check** (names searched: voice coding agent, hands-free Claude Code, CarPlay coding agent, remote agent control):
- [DashVox](https://apps.apple.com/app/dashvox/id6762529006): a CarPlay app that runs Claude Code/Codex over SSH by voice and reads results aloud. Free, with a cloud tier.
- [Happy](https://www.mintlify.com/slopus/happy/features/voice-control): open-source Claude Code mobile client with ElevenLabs/LiveKit voice.
- [CodeVibe](https://apps.apple.com/lb/app/codevibe/id6756500217), [KoeCode](https://apps.apple.com/us/app/koecode/id6758522991), CC Pocket ([dev.to](https://dev.to/k9i/i-built-a-mobile-app-to-control-claude-code-and-codex-from-my-phone-4d84)), Termly.
- Paseo; Grassline ([HN 2026-11-22](https://news.ycombinator.com/item?id=50598979)); HeyAtom ([HN 2026-12-03](https://news.ycombinator.com/item?id=50739595)).
- Platform owners: the Claude app already has CarPlay voice mode plus Claude Code Remote Control. Issue #108890 says the Codex app already has two-way voice chat with sessions.

**Verdict:** No real gap. At least 6 indie apps launched within months, one of them already on CarPlay. Anthropic and OpenAI are each one feature away from closing this, and both have open, upvoted issues for it. Android Auto is closed to third-party chatbots. **Kill.**

## 2. smart-home-control-in-car (15): killed
- **F 3:** A "WTH" post (3 likes), a CarPlay popup question, and bug #7810 (14 comments).
- **I 2:** Mainly a garage door or gate from the car, which is a convenience.
- **W 2:** Home Assistant users favour free and open-source tools, and CarHA sells as a one-time purchase.
- **R 4:** One concentrated forum.
- **B 4:** The Car App Library templates are simple.

Kill reason: the official companion app already covers both platforms, and in one month 4 or more indie apps appeared (HomeCar, CarHA, HA Automotive, Car Bridge).

## 3. rideshare-toll-reimbursement + pay-settlement-audit (14): killed for now
- **F 2:** Two uberpeople threads (3 posts) and one truckers thread (2 posts). The truckers thread was flagged as bot advertising by a member.
- **I 4:** Real money lost, and it "always in their favor".
- **W 3:** Drivers chase single cents, but they are cost-sensitive.
- **R 3:** Forums are reachable but spread out.
- **B 2:** There is no public earnings API, so it needs statement CSV uploads plus toll-agency exports that differ by state. Platform terms of service add risk.

Gridwise already tells drivers to check tolls by hand. Not enough signal; worth watching if the Uber toll reports grow.

## 4. vehicle-expense-tracking / true cost per mile (14): killed
- **F 3:** An 84-reply thread on cost per mile.
- **I 2:** "I'm too lazy to track that stuff."
- **W 2:** Drivers say their platform mileage already zeroes their tax.
- **R 3** / **B 4:** Easy to reach and easy to build.

The space is saturated (Gridwise, Everlance, Stride, Solo) and sits next to the mileage idea that was already killed.

## 5. uber-scheduled-shifts (14): a market signal, not a product
- **F 3:** 46 replies.
- **I 4:** Anger, and talk of quitting.
- **W 2:** No product would be paid for here.
- **R 3** / **B 2:** No platform API.

Useful context only.

## 6. mileage-autotrack-reliability (13): an already-killed category
- **F 3:** 4 Play reviews in the window.
- **I 3:** Lost deductions.
- **W 3** / **R 2:** App-store reviewers are hard to reach.
- **B 2:** Reliable background GPS is the hard part.

The category was ruled out before (TripLog, Stride, Everlance).

## 7. diy-vehicle-logbook (12): killed
- **F 2:** Two Home Assistant builders each built their own fuel/charge/receipt logbook.
- **I 2:** Hobby motivation.
- **W 2:** Self-hosted users.
- **R 3** / **B 3:** Car-maker APIs break often (VW portal move on 11-16).

The signal is builders, not buyers.

## 8. carplay-media-ui-limits (12): killed
- **F 2:** Plexamp threads; one CarPlay request for aurral.
- **I 3:** "Almost unusable."
- **W 2** / **R 3:** Users are reachable on the Plex forum.
- **B 2:** Apple's templates set the limits.

A feature request for Plex, not a gap. Onda and Pixie already offer Plex clients with CarPlay.

## 9. offer-true-cost-per-mile (12): killed
- **F 2** / **I 3:** Deadhead miles make an offer worth half of what it shows.
- **W 2** / **R 3** / **B 2:** Needs screen-reading of offers, which is a terms-of-service risk.

Mystro, Maxymo, Para and others already exist.

## 10. gig-tax-filing (12): killed
- **F 2** / **I 2** / **W 3:** People do pay for tax software.
- **R 3** / **B 2:** Tax software carries regulatory and liability weight.

Users point to FreeTaxUSA or TurboTax.

## 11. hands-free-audio-learning (11): killed
- **F 1:** One Anki post plus one Show HN (Outloud Reader, self-promotion).
- **I 3:** The user's workflow broke after an iOS update.
- **W 2** / **R 2** / **B 3**

Too thin.

## 12. in-car-audio-interruption (9): killed
- **F 2:** AntennaPod and Plexamp: playback does not resume after a navigation prompt or notification.
- **I 3:** It happens while driving.
- **W 1** / **R 2**
- **B 1:** These are audio-focus bugs inside other people's apps.

## 13. phone-distraction-while-driving (9): killed
- **F 1** / **I 2** / **W 1:** Truckers solve it themselves (phone locked away, Bluetooth playlist).
- **R 2** / **B 3**

## 14. in-car-voice-assistant-limits (7): killed
- **F 2:** Siri refuses about 40% of the time while driving; Home Assistant as the default assistant breaks the Android Auto mic.
- **I 2** / **W 1** / **R 1**
- **B 1:** Fixing it requires the OS owner.

## Bottom line
**No survivors.** The strongest signal in the window, hands-free AI agents in the car, is real. But it is already crowded with indie apps, it depends on a platform entitlement, and the model vendors are on track to ship it themselves. The money pains of gig drivers (tolls, pay audits, cost per mile) are intense but rare in the evidence, and hard to build without platform data. For field sales, trades and techs I found no usable evidence in the window, because the sources that worked do not reach those users.
