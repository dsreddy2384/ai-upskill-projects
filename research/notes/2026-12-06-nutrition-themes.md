# Nutrition pain themes: scored (2026-12-06, evidence window 2026-11-06 to 2026-12-06)

Scale is 1-5 per dimension. F = frequency, I = intensity, W = willingness to pay, R = reachability, B = buildability (one person, MVP in 2 weeks). Evidence rows are in pains.csv. Engagement everywhere is low: the best thread has 31 posts, and most have 0-5 replies. Reddit, the main venue for this niche, is blocked, so frequency is probably undercounted across the board. That undercount does not change the verdicts, because the kills below rest on incumbents, not on low counts.

**No theme reached 18/25.** The deep competitor check was not triggered. I still ran quick competitor checks on the top two (endurance fueling and renal), and those confirm the kills.

| # | theme | F | I | W | R | B | total | verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | endurance-fueling-plans | 2 | 3 | 4 | 4 | 3 | 16 | kill (crowded) |
| 2 | multi-condition-diet-planning ⚕ | 3 | 5 | 3 | 2 | 2 | 15 | kill (needs an RD; medical) |
| 3 | renal-diet-tracking ⚕ | 2 | 4 | 3 | 3 | 3 | 15 | kill (crowded long tail) |
| 4 | adaptive-calorie-targets | 3 | 3 | 3 | 3 | 3 | 15 | kill (MacroFactor owns it) |
| 5 | logging-adherence | 4 | 3 | 2 | 3 | 3 | 15 | kill (behavioural; Noom etc.) |
| 6 | challenge-group-spreadsheets | 3 | 2 | 1 | 4 | 5 | 15 | park (no money) |
| 7 | mealplan-to-shopping-list | 3 | 2 | 2 | 3 | 4 | 14 | kill (solved many times) |
| 8 | dietitian-client-recipe-sharing | 1 | 2 | 4 | 3 | 4 | 14 | watch (only one asker) |
| 9 | diy-llm-nutrition-stack | 3 | 2 | 1 | 3 | 4 | 13 | signal, not a product |
| 10 | glp1-cost-and-maintenance ⚕ | 2 | 3 | 2 | 3 | 3 | 13 | kill (free incumbents) |
| 11 | food-database-accuracy | 4 | 3 | 2 | 2 | 1 | 12 | kill (data moat) |
| 12 | cooked-raw-weight-logging | 2 | 2 | 1 | 2 | 5 | 12 | feature, not product |
| 13 | recipe-variation-logging | 3 | 2 | 1 | 2 | 4 | 12 | feature, not product |
| 14 | find-a-dietitian ⚕ | 2 | 3 | 2 | 2 | 3 | 12 | kill (Nourish, Fay) |
| 15 | pantry-aware-meal-suggestions | 2 | 2 | 2 | 2 | 3 | 11 | kill |
| 16 | low-effort-portion-logging | 1 | 2 | 1 | 2 | 5 | 11 | feature |
| 17 | subscription-billing-friction | 3 | 3 | 1 | 2 | 1 | 10 | not buildable |
| 18 | diet-diversity-gap | 1 | 2 | 1 | 2 | 4 | 10 | kill |

⚕ = needs medical sign-off (RD or MD review). Individual nutrient targets for disease states may also raise state dietetics-licensure and FDA SaMD questions, so get legal review too.

## Justifications

### 1. endurance-fueling-plans: 16
- F 2: one 31-post TrainerRoad thread (24 Nov to 3 Dec) is the only cluster.
- I 3: "It's awful to keep a strict -500kcal per day deficit…". The pain is real but tolerable.
- W 4: posters already pay for Hexis, Fuelin ($119/yr) and FoodCoach ($60/yr).
- R 4: TrainerRoad, TrainingPeaks and Intervals.icu forums are open and on-topic.
- B 3: the planning math is easy, but the integrations are hard. TrainerRoad does not push future workouts to TrainingPeaks.
- **Kill.** In one thread, five products were named (Hexis, Fuelin, FoodCoach, Ridevance, Glycogo), two of them launched by indie developers that same week. Fuelin already has MCP and ChatGPT meal planning. The only open sliver is "TrainerRoad plan → fueling targets", and that is too thin and depends on TrainerRoad's API.

### 2. multi-condition-diet-planning ⚕: 15
- F 3: three MFP threads in 3 weeks (diabetes + fatty liver + one kidney; kidney stones + T2D; kidney stones).
- I 5: "I'm so overwhelmed… What the heck am I supposed to eat?"
- W 3: people would pay, but the forum's answer is "see an RD", and insurers cover RDs.
- R 2: patients are scattered and only reachable through clinicians.
- B 2: any credible output needs clinical rules plus RD review, which is not a 2-week MVP.
- **Kill.** This is a clinical problem, and funded players (Nourish at $1.75B with 10k+ RDs, and Fay) sell exactly this, insurance-covered.

### 3. renal-diet-tracking ⚕: 15
- F 2: Cronometer plant/animal protein request (CKD), an MFP CKD user, and the kidney-stone threads.
- I 4: diet is critical for CKD patients.
- W 3: the paid renal apps exist and have trials.
- R 3: CKD communities and renal RDs are reachable.
- B 3: a logging app is easy, but accurate phosphorus and potassium data is not.
- **Kill.** At least 8 App Store renal trackers exist (NefroCare, Kidney Ally, Kidney Lens, KidneyPal, KidneyBite, KidneyDiet, NephroGo…), several of them new in 2026. Reviews complain about data accuracy, but that is a data moat, not a solo-dev gap.

### 4. adaptive-calorie-targets: 15
- F 3: Cronometer "maintain" request, a MacroFactor Play review, MFP day-of-week macros.
- I 3: a plateau, or eating 400 kcal over target without gaining.
- W 3: people already pay about $80/yr for MacroFactor.
- R 3: tracker forums.
- B 3: the algorithm is published and simple; trust is the hard part.
- **Kill.** MacroFactor's core feature, plus a free MacroCodex that is self-promoted heavily on HN and Cronometer. MFP Premium already does day-of-week goals (a forum regular confirmed this).

### 5. logging-adherence: 15
- F 4: "restarting for the millionth time", "won't log when I'm not eating right", "stopped tracking and gained it back".
- I 3: emotional.
- W 2: people have churned off Noom and WeightWatchers.
- R 3: MFP intro threads.
- B 3: an app is buildable, but adherence is a behaviour problem.
- **Kill.** This is what Noom, WeightWatchers and the GLP-1 companions sell, and some of the reply-guys in these threads are coaches self-promoting.

### 6. challenge-group-spreadsheets: 15
- F 3: a recurring monthly workflow. MFP Fat2Fit and BLC captains hand-sync Google Sheets of weigh-ins and steps ("the two spreadsheets should be fully sync'd next Sunday morning"), and members ask for a no-Google-account option.
- I 2: annoying, not painful.
- W 1: volunteers who won't pay.
- R 4: captains are named and active on the MFP forum.
- B 5: a trivial CRUD app.
- **Park.** It is genuinely "still doing it manually", but there is no buyer. Avoid any money-pot or wager mechanic (that would be gambling-adjacent, and is out of scope).

### 7. mealplan-to-shopping-list: 14
- F 3: Tandoor #4938, KitchenOwl #1232 (built in a fork), nutrition-mcp #267, a Fuelin user ("used to take a couple of hours and now takes 10 minutes"), and an HN comment.
- I 2.
- W 2.
- R 3.
- B 4.
- **Kill.** Mealie, Tandoor, Paprika, Plan to Eat, AnyList, Samsung Food, and now LLM/MCP meal planning in Fuelin and BasalFit all do this.

### 8. dietitian-client-recipe-sharing: 14
- F 1: a single Cronometer user (RadiantWellness) posted twice. It is not even clear they are an RD.
- I 2.
- W 4: B2B buyers do pay, with Practice Better at about $35-155/mo.
- R 3.
- B 4: a CSV-to-tracker recipe importer is easy.
- **Watch, don't build.** A reply says MacroFactor and CalorieCodex already support link-based recipe sharing. I found no first-hand RD complaints in the window, because RD communities (Academy, Dietitian Connection) are logged-in and Reddit is blocked.

### 9. diy-llm-nutrition-stack: 13
- F 3: TrainerRoad users route Garmin, TrainingPeaks, Withings, Oura and Hevy through ChatGPT MCP. HN users lost weight by photographing meals for ChatGPT. Many GitHub hobby trackers exist.
- I 2.
- W 1: they build it themselves.
- R 3.
- B 4.
- **Signal, not a product.** It confirms the earlier kill of the chat food logger: the generalist LLM is eating the logging layer.

### 10. glp1-cost-and-maintenance ⚕: 13
- F 2: little first-hand pain in the reachable sources.
- I 3: "still spending a lot of money… not covered by insurance".
- W 2.
- R 3.
- B 3.
- **Kill.** MFP (free GLP-1 support), Noom (companion from $29, now bundled with the Novo Rx), MyNetDiary and LLENA all cover this, and dosing-adjacent advice needs medical sign-off.

### 11. food-database-accuracy: 12
- F 4: MFP ×2, a MacroFactor Play review, the OFF forum, and an OFF GitHub issue (about 80% of products missing kcal in search).
- I 3.
- W 2.
- R 2.
- B 1: a data moat.
- **Kill.** No solo developer can out-curate MFP, MacroFactor or Open Food Facts in 2 weeks.

### 12. cooked-raw-weight-logging: 12
- F 2: Cronometer "Cooked vs Uncooked" (5 comments) and SparkyFitness #3534.
- I 2.
- W 1.
- R 2.
- B 5.
- A feature, which the open-source projects are already adding.

### 13. recipe-variation-logging: 12
- F 3: MFP ×2, plus an HN maker who built grainofsalt.app.
- I 2.
- W 1.
- R 2.
- B 4.
- A feature that MFP staff acknowledged on 3 Dec.

### 14. find-a-dietitian ⚕: 12
- F 2: a Cronometer user wants an RD in the VA Community Care network, and an MFP user doesn't know of any RD nearby.
- I 3.
- W 2.
- R 2.
- B 3.
- **Kill.** Nourish, Fay and Culina run insurance-backed RD marketplaces.

### 15. pantry-aware-meal-suggestions: 11
- F 2: one Cronometer requester.
- I 2.
- W 2: "my wish is not to have another app", so they want it inside Cronometer.
- R 2.
- B 3.
- **Kill.** KitchenPal, SuperCook and CalorieCodex exist, and the user explicitly refuses another app.

### 16. low-effort-portion-logging: 11
- An ADHD user wants to log "1/4 of the container". A single post. Cronometer already supports package units.
- Feature.

### 17. subscription-billing-friction: 10
- A MacroFactor double charge, the MFP promo maze, and ads in Premium+.
- Real complaints, but not something a third party can fix.

### 18. diet-diversity-gap: 10
- A single post (fiber and microbe diversity, AuDHD). Vague science (medical claims risk).
- Kill.

## Survivors
**None.** Every theme with real willingness to pay (endurance fueling, renal, multi-condition, adaptive targets) already has several paid products, including indie entrants launched inside this 30-day window. The themes with open gaps (challenge spreadsheets, cooked/raw logging, recipe variants) have no buyer. The closest thing to keep an eye on is the B2B dietitian angle: RD-authored recipes and plans pushed into whatever tracker the client already uses, via CSV or MCP. In this window the evidence is one user. Revisit only with a source that reaches RDs directly, such as interviews or an Academy DPG listserv.
