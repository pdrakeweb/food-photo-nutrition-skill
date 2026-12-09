# Calibration cases

Meals where the estimates can be checked against what Pete later confirmed or measured. Each case records what was estimated and what turned out to be true, so the three approaches can be refined over time. Add a new case for every meal with measured or known quantities, and note which approach was closest.

## Case 1 — Nov 17, 2026 dinner (scrambled eggs, cheddar, home fries, turkey sausage)

Photos: `~/workspace/user/files/45913_5_ftky.jpg` (first plate) and `~/workspace/user/files/45914_6_yj6y.jpg` (second helping). Scale: Filigree dinner plate 10.5 inches, Flight dinner fork 7 3/8 inches. Day context: breakfast 697 cal, lunch 625 cal, daily goal 2,410 cal.

### Precision tags

- Meal tag: `mixed`. The sausage rate (54 kcal/oz, label-verified) and the home-fries rate (217 kcal/cup, MyFitnessPal entry) are `tracked` in the final figures; the egg and cheddar rates are `tracked` (USDA / MyFitnessPal); every portion volume was `estimated` from the photos, never weighed.
- As first logged, the whole meal was `estimated`: eggs, cheddar, home fries (generic 157 kcal/cup rate), and sausage (raw basis) were all photo estimates.
- Final per-item tags: eggs `tracked` rate / `estimated` portion; cheddar `tracked` rate / `estimated` portion; home fries `tracked` (Ginnie's entry); sausage `tracked` (label-verified rate).

### What was estimated (automatic approach, then logged to MyFitnessPal)

- First plate 666 cal: scrambled eggs 2 large 182, cheddar cheese 1 oz 116, home fries 1.5 cup 236, turkey sausage raw 3 oz 132.
- Second helping first logged 474 cal as about two-thirds of the first plate plus a shredded cheddar sprinkle. That fraction was wrong.
- The 3 oz sausage figure was a photo estimate, never a weighed amount, and it was logged as if it were measured. That was the error Pete called out.

### What Pete confirmed

- The cubes are turkey sausage, not steak. The plate is dinner-plate size.
- The second plate WAS the whole small helping as served, not two-thirds of a full repeat.
- The sausage is precooked turkey sausage, probably Jimmy Dean or similar, NOT raw. Pete did not eat the whole hash and does not know the total amount cooked. Keep the 3 oz as a guess.
- Corrected second helping 225 cal: eggs 0.7 large 64, cheddar 0.3 oz 35, home fries 0.33 cup 52, turkey sausage raw 1 oz 44, shredded cheddar 0.25 oz 30. Corrected dinner 891 cal, day 2,213 cal, 197 cal remaining.

### Council verdict (confidence LOW)

- Dinner 988 cal (range 841 to 1,183), day about 2,310 cal. First plate 725 (eggs 185, cheddar 110, home fries 280, sausage 150). Second helping 263 (eggs 65, cheddar 60, home fries 78, sausage 60).
- Main driver: the home-fries rate. Logged at 157 kcal per cup from the generic MyFitnessPal entry. The council supported 220 to 250 kcal per cup for pan-fried home fries.
- The council used the raw sausage basis (49 kcal per oz) because the raw-versus-cooked question was still open. That basis was wrong.

### Sausage swap in MyFitnessPal (19:35 EST Nov 17)

- Raw entries deleted: 3 oz 132 plus 1 oz 44, total 176 cal.
- Added Jimmy Dean Fully Cooked Turkey Sausage Patties: 3 oz 163 plus 1 oz 54, total 217 cal. Dinner 932 cal, day 2,254 cal, 156 cal remaining.

### Judge verdict (confidence medium-low)

- Proper dinner 949 cal (range 800 to 1,110), day 2,271 cal (range 2,132 to 2,442), about 139 cal under goal. First plate 695 (eggs 185, cheddar 110, home fries 240, sausage 160). Second helping 254 (eggs 65, cheddar 60, home fries 75, sausage 54).
- Against current MyFitnessPal (932 cal): plus 17 cal. Against the council (988 cal): minus 39 cal, almost all home fries. The Judge puts the first plate at about 1.1 cups of home fries (not 1.5) at about 215 kcal per cup.
- Sausage verified: Jimmy Dean Fully Cooked links are 130 cal per 3 links (68 g, 2.4 oz), which is 54 kcal per oz. Proper figures are 3 oz 160 cal and 1 oz 54 cal. The MyFitnessPal patties entry (163 and 54) is 3 cal high on the first plate and exact on the second.
- Judge limitation: the council log file was not found on disk at the workspace path the Judge looked for, so the Judge adjudicated from the verdict summary only. The log did exist at `~/council_log_2026-11-17.md`, in the home directory rather than the workspace. The skill now pins the log path.
- Judge figures applied to MyFitnessPal 19:40–19:45 EST Nov 17: dinner 949 cal, day 2,271 cal, 139 cal remaining. The home-fries entries now use the Ginnie's Home Made entry (217 cal/cup), 1.1 cup on plate 1 and 0.35 cup on plate 2.

### Lessons from this case

- Never log a photo estimate as a weighed amount. The 3 oz sausage was a guess and should have been labelled one from the start.
- Ask raw versus cooked and brand before logging meat. The raw-versus-cooked basis moves sausage by about 10 kcal per oz and was the largest avoidable error after home fries.
- Confirm whether a second helping is the whole serving as plated or a fraction of a full plate. The two-thirds assumption overstated the second helping by 249 cal.
- The generic MyFitnessPal home-fries entry (157 kcal per cup) understates pan-fried home fries. Council research supports 220 to 250 kcal per cup. The Judge settled near 215 kcal per cup with a smaller volume.
- Save every council log to the pinned workspace path so the Judge can read the full record.

### Reference values established by this case

- Scrambled egg: about 91 kcal per egg (USDA).
- Cheddar cheese: 113 to 114 kcal per oz (USDA FDC 173414).
- Home fries, pan-fried: 220 to 250 kcal per cup (council research), Judge about 215 kcal per cup. Generic MyFitnessPal entry 157 kcal per cup is low.
- Turkey sausage, raw: 49 kcal per oz (USDA FDC 174600). Cooked generic: 55 to 56 kcal per oz.
- Jimmy Dean Fully Cooked turkey sausage links: 130 cal per 3 links (68 g, 2.4 oz), 54 kcal per oz. Label values beat the generic entry.

### Variance record

- Record #5 in `references/estimate-variance.md` (retrospective backfill, Nov 18, 2026): meal −16.8% final vs first logged; second helping −46.4%; home fries plate 1 quantity −26.7% but calories +1.7% (volume and rate errors cancelled); sausage +23.5% (rate/basis, amount unverified).

## Backfill pointers — Nov 16 meals and Nov 17 breakfast (no full case written)

Numbers live in `references/estimate-variance.md`; the stories live in the dated memory files. No full calibration case was written for these meals — the pointers below are the cross-reference, not a duplicate narrative.

- Nov 16 lunch (grapes): variance Record #2 — grapes 4 cups on the stem / 417 cal → 1.5 cups off the stem / 156 cal (−62.6%); meal 788 → 527 cal (−33.1%). Source: `memory/2026-11-16.md` food-logging section.
- Nov 16 dinner (pasta, feta, alfredo): variance Record #3 — pasta 1 → 1.25 cups (+25.0%); feta 1 → 3 tbsp (+194.4%); alfredo rate ~150 → 273 cal (+82.0%, rate error); meal ~637 → 720 cal (+13.0%, approximate). Source: `memory/2026-11-16.md` food-logging section.
- Nov 17 breakfast (granola): variance Record #4 — granola 0.5 → ~0.75 cup (+50.0%); meal 272 → 377 cal (+38.6%). Source: `memory/2026-11-17.md` food-logging section.
- Filigree bowl capacity: variance Record #6 (scale reference, not a meal) — brim ~45 oz → ~19 oz (−57.8%). Source: `~/workspace/user/reference/flight-silverware-plates.md`.

## Case 2 — Nov 18, 2026 lunch (Fat Head's half Turkey Club Wrap + fries + ketchup)

Photo: `~/workspace/user/files/45927_7_kmr5.jpg`. Scale: Filigree dinner plate 10.5 inches. Day context: breakfast 391 cal, daily goal 2,410 cal. Council log: `~/workspace/council_log_2026-11-18.md`. Variance record: #1 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Nothing was weighed or measured; the wrap and fries values are third-party estimates Pete confirmed for logging (see below), not label-verified.
- Per-item tags: wrap `third-party` (Macros.menu estimate, Pete-confirmed); fries `third-party` (same source; macros inconsistent, see below); ketchup `estimated`.

### What was estimated

- Automatic approach (before council): wrap ~300, fries ~340, ketchup ~35, meal ~675 cal (580–800).
- Council, 2 rounds: Dimensions R2 meal 625–720 central (range 510–850); Portions R2 meal ~675 (615–735); Photo Comparator R2 meal ~590 (450–725). Material disagreements: fry cooking method (seasoned ~180 vs restaurant ~300 kcal/100g) and hidden-layer fry weight.
- Judge verdict (blind, confidence medium): wrap 260 (220–300), fries 340 (250–420), ketchup 30 (20–40), meal ~630 cal (490–760). Macros protein ~17g, carbs ~80g, fat ~29g, sugar ~10g.

### Menu check (after the council, per Pete's clarification)

- Pete clarified: half turkey club wrap and fries from Fatheads Brewery. Checked only after the council numbers were set.
- Official menu (fatheads.com, North Olmsted): Turkey Club Wrap = smoked turkey, bacon, roasted red pepper, cheddar, chopped romaine, tomato & chipotle mayo; all wraps served with a side of fries. Fatheads publishes description only — no official nutrition.
- Macros.menu (third-party, crawled Jan 27, 2026): whole Turkey Club Wrap 600 cal (35g protein, 50g carbs, 30g fat), half = 300 cal; French Fries 365 cal (4g protein, 63g carbs, 17g fat).
- Revisions, with reasons: wrap 260 → 300 cal (+40, top of Judge range) — the menu resolves the meat identity (smoked turkey + bacon, not ham) and the sauce (chipotle mayo). Fries 340 → 365 cal (+25, within Judge range). Ketchup unchanged at 30 cal.
- Fries macros inconsistent: 4×4 + 63×4 + 17×9 = ~421 cal vs 365 stated (+15%). Calories used (365); carbs not taken literally — final used ~50g carbs. Wrap macros consistent (610 vs 600, +1.7%).

### What Pete confirmed

- Final: wrap 300, fries 365, ketchup 30, meal 695 cal. Macros protein ~22g, carbs ~83g, fat ~32g, sugar ~10g. Day total 391 + 695 = 1,086 cal, 1,324 remaining vs 2,410 goal.
- Pete said "go ahead and log it" — logged to MyFitnessPal the same day. Readback confirmed: calories match exactly (695 cal, day 1,086, 1,324 remaining). Logged entries were the closest database entries (no exact Fat Head's entries): Market Sandwich Turkey Club Wrap 0.5 wrap 300, French Fries 1 serving medium 365, Portland Ketchup Company Organic Ketchup 2 tbsp 30. MyFitnessPal lunch macros are 85g carbs, 30g fat, 18g protein — vs the council final 83g carbs, 32g fat, 22g protein (protein −4g, fat −2g, carbs +2g, from the closest-entry substitution, not a calorie change).
- Variance (final vs blind Judge): meal +10.3% (+65 cal); wrap +15.4%; fries +7.4%; ketchup 0%. Final vs automatic estimate: meal +3.0%. Recorded as variance record #1; n=1, no correction in effect.

### Lessons from this case

- The blind council was low on both main items but inside its own ranges — wrap at the top of its range, fries in the middle. A single +10% meal gap is observation, not a correction.
- A restaurant menu description can resolve an open identity question (meat, sauce) that moves the number; that is the legitimate use of the post-council check.
- Third-party menu macros can be internally inconsistent — always run the protein×4 + carbs×4 + fat×9 check before using them.

## Case 3 — Nov 18, 2026 dinner (Barilla Protein+ penne, alfredo, green beans with butter)

Photo: `~/workspace/user/files/45940_12_wz4f.jpg`. Scale: Filigree dinner plate 10.5 inches, Flight dinner fork 7 3/8 inches. Day context: breakfast 391 cal, lunch 695 cal, daily goal 2,410 cal. Council log: `~/workspace/council_log_2026-11-18.md`. Variance record: #7 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`. The penne rate is `tracked` (saved food, MyFitnessPal-verified 190 cal/cup); the alfredo rate is `tracked` (saved food, MyFitnessPal-verified 273 cal per 1/3 cup); the beans rate is `estimated` (closest entry 70 cal/cup vs ~73 target).
- Quantities Pete-stated: penne "a little less" than 2 cups, estimated at 1.75 cups; sauce 2/3 cup and beans 1.25 cups as Pete stated.

### What was estimated

- Automatic approach (before council): penne ~400, sauce ~180, beans ~75, meal ~650 cal (550–800). The sauce was an unknown white sauce, estimated at ~1/3 cup.
- Council, 2 rounds, no Judge (gate not met — seats converged): Dimensions R2 meal ~600 (485–860); Portions R2 meal ~655 (555–850); Photo Comparator R2 meal ~665 (555–850). Council synthesis: meal ~640 cal (555–850), confidence medium. Per-item synthesis: penne ~370, sauce ~155, beans ~110.

### Pete's corrections

- Penne is a little less than 2 cups, and it is Barilla Protein+ pasta.
- The sauce is alfredo, more like 2/3 cup — not the ~1/3 cup of unknown white sauce in the estimate.
- Green beans 1.25 cups.
- Revised before logging: penne 1.75 cups 333, alfredo 2/3 cup 546, beans 1.25 cups 90, meal ~969 cal.

### Logged (MyFitnessPal readback)

- "Steffin Barilla - Cooked Protein Plus Pasta 03.17.17", 1.75 cups, 333 cal.
- "Homemade - Alfredo Sauce With Cream Cheese", 0.67 cup, 546 cal (verified 410 cal per 0.5 cup before adding; found via database search, not My Foods).
- "Birds Eye - Butter Sauced Green Beans", 1.25 cups, 88 cal.
- Dinner 967 cal (81g carbs, 64g fat, 33g protein); day 2,053 cal, 357 remaining vs 2,410 goal.
- Two earlier alfredo attempts (549 and 547 cal) were deleted and the exact 546-cal entry kept.

### Lessons from this case

- The success-check gap: the browser logged only the pasta first and Pete caught the missing entries live. The skill's new logging success check exists because of this meal — a partial log must be caught by the skill's own flow, not by Pete.
- Sauce identity plus volume dominate: 1/3 cup of an unknown white sauce at ~155 vs 2/3 cup alfredo at 546 is a ~390 cal swing. Confirm sauce identity and volume before finalizing.
- Do not infer cooked protein from the dry-basis label: my rough macro guess was ~45g protein vs MyFitnessPal's 33g. Use the logged entry's macros.

### Reference values established by this case

- Barilla Protein+ cooked penne: 190 cal/cup (MyFitnessPal-verified Nov 18, 144 g/cup).
- Homemade cream-cheese alfredo: 273 cal per 1/3 cup (MyFitnessPal-verified Nov 18, 410 cal per 0.5 cup).
- Birds Eye Butter Sauced Green Beans: 70 cal/cup (closest cup-based buttered beans entry, Nov 18).

### Variance record

- Record #7 in `references/estimate-variance.md`: meal +48.8% final vs automatic (penne −16.8%, sauce +203.3%, beans +17.3%); meal +51.1% final vs council synthesis (640 cal). The sauce variance is driven by Pete's corrections, not estimator error on a fixed basis.

## Case 4 — Nov 18, 2026 snack (Cheez-It Grooves Sharp White Cheddar, 25 crackers)

Text-only report, no photo. Day context: breakfast 391 cal, lunch 695 cal, dinner 967 cal, daily goal 2,410 cal. Council log: `~/workspace/council_log_2026-11-18.md` (pre-logging verdict 21:29; post-logging validation same file). Variance record: #8 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Count stated by Pete (25 crackers), not weighed; no saved-food match for this flavor (the Bold Cheddar entry does not transfer).
- The logged calorie rate is label-verified (140 cal per 18 crackers / 29 g); the portion is `estimated` (counted, not weighed). The sugar field (0 g) is a database gap, not a verified value.

### What was estimated

- Automatic approach (quick estimate to Pete): ~130 cal — wrong serving basis (140 cal per 27 crackers / 30 g, which is Cheez-It Original, not Grooves).
- Council, 2 rounds + Judge: ~194 cal (190–200), fat ~8.3 g, carbs ~27.8 g, protein ~2.8 g, sugar ~2.8 g (1.4–4.2 g, contested). Confidence medium.
- Proposed entry: 25 crackers, 1.39 servings of the 18-cracker / 140 cal entry, ~194 cal.

### Logged (MyFitnessPal readback)

- "Kellogg's Cheez It - Cheez It Grooves Sharp White Cheddar, 25.02 Cracker Chips (29 g)", 1.39 servings, 195 cal (26 g carbs, 8 g fat, 3 g protein, 0 g sugar, 334 mg sodium).
- Snacks subtotal 195; day 2,248 cal, 162 remaining vs 2,410 goal. Breakfast, lunch, dinner untouched.
- Logged directly under Pete's Nov 18 log-without-asking rule (he reported nutrition without explicitly asking for an estimate); exact-flavor entry found, no closest-entry substitution.

### Post-logging validation

- Validation council (research + 3 seats, 2 rounds, no Judge — gate not met): all three seats CONFIRM, positions unchanged in round 2. Logged 195 vs label-scaled ~194 (+0.5%). Confidence medium.
- Sugar: MFP 0 g vs ~2.8 g scaled — database data-quality note, not a material error (~11 kcal). Wrong-product inference refuted: non-Grooves White Cheddar would be ~150 cal for 25 crackers, not 195; fat and sodium track Grooves.
- Carbs 26 g vs 27.8 g scaled (−6.5%). Macro-consistency 188 vs 195 (+3.7%, inside band).

### Lessons from this case

- Grooves serving is 18 crackers / 29 g = 140 cal — NOT 27 crackers / 30 g. The 27-cracker serving belongs to Cheez-It Original. Check the serving basis for the exact product before estimating packaged crackers; the flavor and the product line both matter.
- The Nov 16 Bold Cheddar MFP entry (234 cal / 30 crackers) was correct per label all along; the Nov 16 automatic estimate (160) was the error — the same serving-basis mistake, a day earlier. One wrong premise repeated across two days.
- A 0 g sugar field in a MyFitnessPal entry is not evidence of a wrong product when calories, fat, carbs, protein, and sodium all track the label — check the calorie-bearing fields first; sugar is a sub-component of carbs and cannot move the calorie verdict by more than ~11 kcal here.
- The sugars figure for this product is contested across sources (1 g / 2 g / 3 g) and has changed over time; the current manufacturer label (2 g) is the authority, and the physical box in hand outranks all of them.

### Reference values established by this case

- Cheez-It Grooves (both flavors): 140 cal per 18 crackers (29 g), ~7.8 cal per cracker; 6 g fat, 20 g carbs, 2 g protein, 2 g total sugars, 240 mg sodium per serving (current label, cheezit.com, Nov 2026).
- Sharp White Cheddar sodium 240 mg per serving vs Bold Cheddar 270 mg — the flavors differ mainly on sodium.
- Non-Grooves Cheez-It White Cheddar: 150 cal per 25 crackers (30 g), 0 g sugars — different product, different serving; do not confuse with Grooves.

### Variance record

- Record #8 in `references/estimate-variance.md`: final vs automatic +50.0% (195 vs ~130); final vs Judge +0.5% (195 vs ~194); meal +50.0% vs the automatic estimate, +0.5% vs the council verdict.

## Case 5 — Nov 19, 2026 lunch (Oikos Triple Zero peach yogurt, Member's Mark sharp cheddar, wheat crackers)

Photo: cheese package and plate photographed; the yogurt was stated by Pete, not photographed. Scale: Filigree dinner plate 10.5 inches. Day context: lunch 410 cal; day total 1,020 cal vs 2,410 goal (MyFitnessPal readback). Council log: `~/workspace/council_log_2026-11-19.md` (11:52 pre-logging council). Variance record: #9 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`.
- Yogurt `tracked` — label value, verified in the MyFitnessPal entry's Nutrition Info (90 cal, 15 g protein, 0 g fat per container).
- Cheese: rate `tracked` as logged (the MyFitnessPal entry used carries 90 cal/slice) but the label is contested — a second vintage of the same UPC is 80 cal/slice. Portion is exactly 2 slices, as Pete stated.
- Crackers `estimated` — count 16 from the photo (14 distinct + 2 partially hidden); identity Wheat Thins-type from form and size; brand unconfirmed.

### What was estimated

- Automatic approach (parent quick estimate): ~410 cal meal total (yogurt ~90, cheese ~180, crackers ~140). The automatic estimate put to the council: 404 cal (yogurt 90, cheese 174, crackers 140).
- Council, 2 rounds, no Judge (gate not met — confidence medium, inter-seat disagreement immaterial): meal 404 cal central, range 373–419; yogurt 90; cheese 174 central, range 160–180 (Photo Comparator held ~170); crackers 140 at count 16, range 123–149 for count 14–17. Macros ~27 g protein, ~19 g fat, ~29 g carbs. All seats rejected the woven-cracker alternative on density grounds.

### Logged (MyFitnessPal readback)

- "Oikos - Peach Flavored Triple Zero Yogurt", 1 container, 90 cal (15 g protein, 0 g fat).
- "Member's Mark - Sharp Cheddar Cheese Slices", 2 slices at 90 cal/slice, 180 cal.
- "Nabisco - Wheat Thins Original", 16 pieces (31 g), quantity 1, 140 cal.
- Lunch subtotal 410 cal; day total 1,020 cal vs 2,410 goal.
- Logged directly under Pete's Nov 18 log-without-asking rule (he reported nutrition without explicitly asking for an estimate).

### Post-logging validation

- Logged vs council final: yogurt exact; cheese 180 vs central 174 (+3.4%, inside the 160–180 range); crackers exact; meal 410 vs 404 (+1.5%).
- No item off by more than 100 cal or more than 15%; meal not off by more than 10%; no wrong identity. No material error, no correction. Validation confirms the numbers.

### What was estimated vs confirmed

- Yogurt: label/tracked 90 — confirmed exactly.
- Cheese: logged at the 90 cal/slice label vintage (180 total) because that is the MyFitnessPal entry used; the 80 cal/slice USDA Branded vintage would have logged 160. The entry used decides it. The physical package's printed panel is the open check (±20 cal on 2 slices, inside the council range either way).
- Crackers: count estimated at 16 from the photo; Wheat Thins identity from the photo (flat, thin, smooth squares with docking holes, 1.37–1.47 in measured); brand unconfirmed.

### Lessons from this case

- Packaged cheese slices can carry two label vintages under one UPC (80 vs 90 cal/slice here). Check which vintage the MyFitnessPal entry carries before logging — the entry, not the council central, decides the logged number.
- When the council range already spans a label conflict, logging at either end of the range needs no correction: validation compares against the range, not just the central.

### Reference values established by this case

- Oikos Triple Zero Peach yogurt: 90 cal per container (150 g), 15 g protein, 0 g fat (label; carbs contested 7 g current formulation vs 10 g + 3 g fiber older — calories unaffected).
- Member's Mark Sharp Cheddar Cheese Slices: 90 cal/slice as logged in MyFitnessPal (Nov 19, 2026); second label vintage 80 cal/slice (USDA Branded, UPC 078742145013) — verify against the physical package.
- Wheat Thins Original: 140 cal per 16 pieces (31 g), ~8.75 cal per cracker (label).

### Variance record

- Record #9 in `references/estimate-variance.md`: meal +1.5% final vs automatic and vs council final (410 vs 404); cheese +3.4% (180 vs 174); yogurt and crackers exact (0.0%).

## Case 6 — Nov 20, 2026 dinner, Viaggio, Orrville (pizza: 18" 6-cheese mac & cheese slice, 12" Savannah slice, 12" Fall River 2 slices)

Text-only report, no photo. Day context as first logged: dinner 1,028 cal; day total 2,285 cal vs 2,410 goal. Council log: `~/workspace/council_log_2026-11-21.md` (15:01 EST). Variance record: #10 in `references/estimate-variance.md` (correction pending in MyFitnessPal at time of writing).

### Precision tags

- Meal tag: `estimated`.
- All three items `estimated` — no label, no official restaurant nutrition (Viaggio publishes none; macros.menu has no Viaggio entry), portions are Pete-stated slice counts with unconfirmed cut counts.

### What was estimated

- First logged (Nov 21, 2026, closest generic MyFitnessPal entries, NO council, NO size scaling, NO menu check): mac & cheese slice 260 (Pizza Ranch large entry), Savannah slice 288 (generic white pizza), Fall River 2 slices 480 (generic seafood, 240 each); dinner 1,028.
- Pete flagged it the same day: a slice of an 18" 6-cheese mac & cheese pizza cannot be ~260-280 cal.
- Post-logging validation council (Nov 21), 2 rounds, research ran (13 findings), Judge ruled, confidence LOW — Viaggio cut counts unestablished. Coordinator automatic: Mac ~600, Savannah ~300, Fall River ~280 each, dinner ~1,460. Judge primary (Option C, 18" cut 10 / 12" cut 8): Mac ~700 (635-790), Savannah ~320 (295-340), Fall River ~280 each (255-310), dinner ~1,580, macros ~67g protein / 174g carbs / 69g fat. Alternatives: Option A dinner ~1,465; Option B dinner ~2,050.

### Post-logging validation

- Mac & cheese: MATERIAL error, both tests (+440 cal, +169.2% vs first logged).
- Savannah: not material (+32 cal, +11.1%).
- Fall River: MATERIAL on the % test only (+16.7%/slice; borderline, ranges cross the threshold).
- Meal: MATERIAL (+552 cal, +53.7%). Corrected day total 2,837 vs 2,410 goal (427 over), reversing the as-logged 125 under.
- MyFitnessPal correction status at time of writing: PENDING Pete's answer on cut counts (council primary 1,580 is the default). Update this case after the correction is logged and verified by diary readback.

### Lessons from this case

- A generic "large slice" entry is not a slice size: the 260 cal entry traces to a 1/12-pie slice definition. Always scale pizza by pie diameter and cut count (area), then by topping density — mac & cheese runs 25-28 cal/sq in vs ~14.7 for plain cheese, before any extra-cheese load.
- Closest-entry substitution without a validation pass is how this happened. Standing rule from this case (Pete, Nov 21, 2026, in AGENTS.md): estimate first, then always run the full skill to refine and correct, every time, no exceptions for familiar meals.

### Reference values established by this case

- Viaggio (Orrville) pizza compositions, menu-verified Nov 21, 2026: Savannah = garlic butter, honey, mozzarella, smoked gouda (Eta Pie sister menu: Gorgonzola), bacon (Eta adds prosciutto), fire-roasted peaches, caramelized onions, balsamic drizzle on the Eta version. Fall River = pesto, mozzarella, garlic scallops, garlic shrimp, clams. Viaggio publishes no nutrition; sizes 8" / 12" / 18".
- Gionino's Mac N Cheese pizza (comparable, official, NOT Viaggio): 270 cal/slice (9", 6 servings), 400 (12", 8), 550 (16", 10); white cheddar mac + provolone.

### Variance record

- Record #10 in `references/estimate-variance.md`: Mac +169.2% (260 → 700), Savannah +11.1% (288 → 320), Fall River +16.7% (480 → 560 for 2), meal +53.7% (1,028 → 1,580), all council-corrected vs first logged, correction pending in MyFitnessPal.

## Case 7 — Nov 21, 2026 lunch, home (Pete's Mocha, Quaker Simply Granola, 2% milk)

Text-only report, no photo. Day context: breakfast 272 cal (undisputed); lunch first logged 590 cal; day so far 862 of 2,410. Council log: `~/workspace/council_log_2026-11-21.md` (15:33 EST). Variance record: #11 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`.
- Mocha `mixed` (tag corrected by this council from `tracked` — the recipe is Pete's, but the Ghirardelli pump volume is unmeasured, and the saved entry's sugars match a 2-Tbsp pour, not 1 pump).
- Granola `mixed` — rate from label/saved entry, portion estimated (Pete reported 3/4-1 cup, logged at midpoint 0.88 cup).
- Milk `estimated` — rate tracked (124 cal/cup in the entry; USDA plain 122 cal/cup), amount assumed at logging, then Pete-confirmed.

### What was estimated

- First logged (estimates, before the Nov 21 standing rule's validation pass): mocha 160 (saved custom food), granola 0.88 cup 368 (saved rate 420 cal/cup), milk 0.5 cup 62 (amount assumed — Pete said only "plus milk in a bowl"); lunch 590.
- Validation council, 2 rounds, research ran (21 findings), Judge ruled, confidence MEDIUM: mocha 137-142; granola 356-386; milk 61-65 at 0.5 cup, 93-124 at 0.75-1 cup; lunch 554-593 at logged milk, 586-652 at 0.75-1 cup milk. Meal NOT a material error centrally.

### Logged after correction (MyFitnessPal readback, Nov 21, 2026)

- Pete confirmed the milk pour: about 0.75 cup (Nov 21, 15:56 EST).
- Milk entry scaled 0.5 → 0.75 cup: 62 → 93 cal. Mocha 160 and granola 368 unchanged, per the Judge.
- Readback confirmed: lunch subtotal 621 cal; day total 893 cal vs 2,410 goal; 1,517 remaining.

### Post-logging validation

- Milk: MATERIAL on the >15% test only (+31 cal, logged 33.3% below corrected), not on the >100 cal test. Corrected.
- Mocha: not material centrally (logged 12.7-16.8% above the 137-142 corrected range, central ~14.3%); borderline only at the low end. Left unchanged.
- Granola: not material; logged value inside the corrected range. Left unchanged.
- Meal: +5.3% after correction (590 → 621), not material vs the >10% test.

### Lessons from this case

- An unstated liquid amount is a portion estimate, not a tracked value: "plus milk in a bowl" logged at 0.5 cup was 33% low against the actual ~0.75 cup pour. Ask for the pour, or log it tagged `estimated` with the range stated.
- A saved custom food can be right on calories and wrong on macros: the mocha entry's 24g sugars match a 2-Tbsp sauce pour, ~5-7g above a 1-pump share, while its 160 cal sits ~14% above the 137-142 component sum. Neither error is material today; both matter if the entry is ever revised — revise from the pump volume, once measured, not from the council range.

### Reference values established by this case

- Quaker Simply Granola (Oats, Honey, Raisins & Almonds), current label: 270 cal per 2/3 cup (68g) = 405 cal/cup (EWG, Aug 2026). The saved rate in use, 420 cal/cup (315 per 0.75 cup), is +3.6% above current-label scaling; contested USDA branded entries scale to 421-439 cal/cup.
- 2% milk: USDA plain 122 cal/cup (FDC 171267); solids-added variant 125 cal/cup; the MyFitnessPal entry in use is 124 cal/cup.
- Ghirardelli Premium Chocolate Sauce: current label 110 cal per 2 Tbsp (EWG, Sep 2026); thick-sauce pump ~1 Tbsp, so 1 pump ~50-55 cal.
- Milk for a granola bowl: reference examples imply ~0.58-1.17 cups milk per 0.88 cup granola; Pete's actual pour for ~0.88 cup granola was ~0.75 cup (Pete-confirmed, Nov 21, 2026).

### Variance record

- Record #11 in `references/estimate-variance.md`: milk +50.0% (62 → 93, quantity 0.5 → 0.75 cup); mocha and granola 0.0% (validated, unchanged); meal +5.3% (590 → 621).

## Case 8 — Nov 21, 2026 dinner, home (cauliflower + French onion dip, 3 Viaggio pizza slices — reported "small", Pete-corrected to medium, fraction 2/3)

Text-only report, no photo. Day context: breakfast 272 + lunch 621 (after correction) = 893 of 2,410 before dinner. Council log: `~/workspace/council_log_2026-11-21.md` (19:04 EST). Variance record: #12 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. All five items `estimated` — stated amounts from Pete's report, pizza values scaled from the Nov 20 council basis (Record #10, itself estimated).

### What was estimated

- Quick estimate (chat agent, per the Nov 21 standing rule): dinner ~810 (cauliflower ~35, dip ~125, small mac ~350, small Savannah ~160, small Fall River ~140), with the small slices taken at 1/2 of last night's full slices.
- Council, 2 rounds, research ran (21 findings), no Judge (gate not met — unanimous after round 2), confidence MEDIUM: cauliflower 27, dip 124, mac small 350, Savannah small 160, Fall River small 140; dinner ~800 (item values sum to 801).

### Logged (MyFitnessPal readback, Nov 21, 2026)

- Five custom entries created at the ruled values, no generic database entries substituted: Cauliflower, raw 27; French onion dip 124; Viaggio mac & cheese pizza, small slice 350 (13P/37C/17F); Viaggio Savannah pizza, small slice 160; Viaggio Fall River pizza, small slice 140.
- Readback: dinner subtotal 801 cal; day total 1,694 cal vs 2,410 goal; 716 remaining.
- Correction the same evening (19:15-19:19 EST): Pete corrected the slice size to medium, ~2/3 of a full slice. The three custom foods were renamed "medium slice" and updated (mac 467, 17P/49C/23F; Savannah 213, 9P/24C/9F; Fall River 187, 9P/21C/7F), the diary entries re-added, and readback verified: dinner subtotal 1,018 cal; day total 1,911 cal vs 2,410 goal; 499 remaining.

### Post-logging validation

- As first logged, values matched the council ruling item for item (the 801 vs 800 difference is the item values' own sum, not a logging error).
- After Pete's fraction correction, quick estimate AND council ruling vs final: meal +25.7% (810/800 → 1,018), MATERIAL. The error was the fraction: both the quick estimate and the council read Pete's "small" as 1/2; his "small" was ~2/3 — the Photo Comparator's round-1 position, conceded away in round 2 on a scope argument. Cauliflower flag unchanged (−22.9% vs quick estimate, % test only, −8 cal, artifact).

### Lessons from this case

- "Small slice" of a leftover pie has no sourced standard, and the eater's size word outranks technical ratios: the council ruled 1/2, Pete's "small" actually meant ~2/3, and the meal moved +217 cal (+25.7%). State the fraction assumption and price the alternatives every time (dinner ~600 at 1/3, ~1,018 at 2/3 here) so a one-word correction rescales the meal — that part worked exactly as designed.
- A USDA piece-weight ratio for slices from different-sized pies does not transfer cleanly to a piece trimmed from the same pie — but conceding it away entirely was also wrong here: the ratio's 2/3 answer matched Pete's actual portion. Scope objections weaken a reference; they do not zero it.

### Reference values established by this case

- Raw cauliflower: 25 kcal/100g, 1 cup chopped (107g) = 27 kcal (USDA SR Legacy FDC 169986). A large handful of florets ≈ 90-120g ≈ 23-30 kcal.
- French onion dip: branded labels cluster at 25-30 kcal/tbsp (Heluva Good 50/2 Tbsp; Dean's, Lay's 60/2 Tbsp); council rate ~27.5 kcal/tbsp, 4.5 tbsp = 124 cal. No USDA generic entry.
- Viaggio medium slice (fraction 2/3 of a full slice, Nov 20 council basis, Pete-confirmed Nov 21, 2026): mac & cheese 467 cal, Savannah 213, Fall River 187 — custom MyFitnessPal foods named "medium slice", reusable for the same leftovers. At fraction 1/2 the same slices are 350 / 160 / 140.

### Variance record

- Record #12 in `references/estimate-variance.md`: meal +25.7% final vs quick estimate (1,018 vs ~810), MATERIAL — fraction error (1/2 assumed, 2/3 actual) shared by the quick estimate and the council; pizza slices +33.4% / +33.1% / +33.6%; cauliflower −22.9% (27 vs ~35, % test only); dip −0.8%.

## Case 9 — Nov 22, 2026 breakfast, home (Oikos Triple Zero Cherry + Pete's Mocha)

Text-only report, no photo. Day context: first meal logged under the NEW daily goal — Pete switched MyFitnessPal from 2,410 (0.5 lb/wk) to 2,160 cal (1 lb/wk) this morning; macro percentages unchanged (50/30/20), protein goal now 108g. Council log: `~/workspace/council_log_2026-11-22.md`. Variance record: #13 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`. Yogurt `tracked` (current label, verified this run). Mocha `mixed` (saved recipe, pump volume now measured — see below).

### What was estimated

- Quick estimate: breakfast ~250 (yogurt ~90, mocha 160 at the saved entry).
- Council, 2 rounds, research ran (9 findings), no Judge (gate not met — unanimous), confidence MEDIUM: yogurt 90, mocha log at saved 160, breakfast 250. Delta vs quick estimate: 0.

### Logged (MyFitnessPal readback, Nov 22, 2026)

- Oikos Triple Zero Cherry, 1 container, 90 cal (verified database entry, nutrition checked against the current label before adding — the outdated 120-cal entry was not used).
- Homemade - Pete's Mocha, 1 serving, 160 cal (existing saved custom food, not edited).
- Readback: breakfast subtotal 250; goal 2,160 confirmed on the Goals page and the diary; day total 250; 1,910 remaining.

### Post-logging validation

- No material error on any test. Logged = council = quick estimate.

### Lessons from this case

- Reformulated packaged foods leave stale high values in databases: this yogurt's pre-reformulation record (120 cal, USDA 2023) still circulates alongside the current 90-cal label. Check the entry's nutrition against the current label before logging, every time — the database search order does not do it for you.
- The mocha's last open variable closed the same morning: Pete confirmed the pump dispenses 0.5 fl oz (1 Tbsp). A standing unknown carried across three councils (Cases 6-8 era, Nov 21 lunch and dinner, this case) was settled by one measurement Pete could make in seconds — ask for the cheap measurement early instead of carrying the caveat.

### Reference values established by this case

- Oikos Triple Zero Cherry, current formulation: 90 cal per container (150 g), 15g protein, 6g carbs, 5g sugars, 0g fat, 0g fiber. Pre-reformulation (do not use for current stock): 120 cal, 14g carbs, 6g fiber (USDA FDC 2619047, Aug 2023).
- Pete's Mocha, settled component basis: 1 pump Ghirardelli sauce = 0.5 fl oz = 1 Tbsp ≈ 55 cal (label 110 per 2 Tbsp); milk 1/2-2/3 cup 2% = 61-83 cal; double espresso ~5-6 cal; true total ~121-143, central ~140. Saved entry stays 160 — Pete's decision Nov 22, 2026: keep it as a deliberate buffer.

### Variance record

- Record #13 in `references/estimate-variance.md`: meal 0.0% (250 vs ~250 quick estimate); yogurt 0.0%; mocha 0.0% as logged (saved entry carried per standing handling; component-sum caveat recorded, not a logged variance).

## Case 10 — Nov 22, 2026 lunch, Gionino's (photo: mac & cheese slice + pepperoni slice)

Photo report: two slices on a printed paper plate held in Pete's hand, from 16" Gionino's pizzas, pieces on the small side (Pete's words). Council log: `~/workspace/council_log_2026-11-22.md` (13:34 entry); research pack `~/workspace/council-runs/nov22-lunch-round2-pack.md`. Variance record: #14 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Confidence: LOW (Judge spawned; plate diameter, slice weight, and Pete's location menu vintage all unestablished).

### What was estimated

- Quick estimate: mac & cheese ~550, pepperoni ~420, lunch ~970.
- Council, 2 rounds + Judge: both slices at fraction 0.90 of a full 1/8 piece (22.6 sq in). Mac & cheese 620 (anchor: official 550 cal per 1/10 slice = 27.4 cal/sq in × 1.125). Pepperoni 480 (anchor: derived official 425 per 1/10 = cheese 360 + pepperoni topping 65, × 1.125, cross-checked against a third-party 8-cut entry at 500 × 0.90). Lunch ruled 1,100.

### Logged

- REVISED VALUES (post-council, same day): Pete named the store — Orrville — and the Orrville location menu page publishes Mac N Cheese 16" at 470 cal per 1/10, not 550. Mac rebased to 470 × 1.125 = ~530 (macros rescaled ×470/550: 32F/75C/24P); pepperoni stands at 480 (Orrville confirms cheese 360 + topping 65). Revised lunch: 1,010; day 1,260 of 2,160; 900 remaining.
- MyFitnessPal: LOGGED AND VERIFIED Nov 22, 2026 via the main chat's device browser (task 13:54-14:01) at the revised values (mac 530; pepperoni 480); readback matched exactly (lunch 1,010 for the slices; combined lunch 1,150 with Case 11's add-on; day 1,400 of 2,160).

### Post-logging validation

- As ruled by the council: meal-level material error in the QUICK estimate (1,100 vs ~970 = +13.4%). After the Orrville revision: 1,010 vs ~970 = +4.1% — NOT material; the flag is reversed. The council's error was not arithmetic but sourcing: it anchored on the chain-majority location page instead of the store's own page, which Pete had not yet been asked for. Items individually not material under either basis.

### Lessons from this case

- Cut-count conversion is not optional: the quick estimate took Gionino's 1/10-serving calories (550 / ~425) as the price of near-1/8 pieces. When the pie's actual cut differs from the chain's serving count, convert by area first (serving cal ÷ serving sq in × piece sq in), then apply the piece-size fraction. The 0.90 small-side fraction only partly offsets the ×1.25 cut conversion.
- Certification print codes do not identify a plate: BPI numbers and TÜV OK compost HOME codes (OKH-…) are family-level marks printed across many sizes (the comparable Dixie Pathways family spans 6 7/8"–11 1/2" under one code). Pete's instruction to read the print number was followed in full — BPI catalogue, TÜV certificate, retail listings — and the diameter still could not be established. For plate scale, ask Pete for the plate size or a measurement; do not spend a research phase on print codes again for this plate family, and never present a guessed diameter.
- A chain's own location pages can disagree (Orwell 550 vs Nordonia 470 per 1/10 for the same pizza, ~15% apart). The majority-corroborated set won, but which vintage Pete's store uses is worth one question when the gap is this large.

### Reference values established by this case

- Gionino's Mac N Cheese pizza, 16": location pages diverge — Orwell 550 cal per 1/10 slice (five delivery listings agree), Nordonia AND ORRVILLE 470 per 1/10. Pete's store is Orrville, so 470 per 1/10 = 23.4 cal/sq in is operative for him. Macros third-party only (33F/78C/25P per 1/10 on the 550 basis, Eat This Much / Carb Manager).
- Gionino's pepperoni, 16": no standalone pepperoni pizza is sold; derived official 425 cal per 1/10 (cheese pizza 360 + pepperoni topping 65). Full 1/8 piece at that density: ~531; Pete's small-side 0.90 piece: 480.
- Small-side fraction for an 8-cut pie piece Pete calls "on the small side": 0.90 (council-ruled from photo geometry; uncalibrated — no weighed slice yet).

### Variance record

- Record #14 in `references/estimate-variance.md`: as ruled, meal +13.4% vs quick estimate (1,100 vs ~970), MATERIAL at meal level; after the Orrville-page revision, meal +4.1% (1,010 vs ~970), NOT material — flag reversed; mac & cheese −3.6% as revised (530 vs ~550); pepperoni +14.3% (480 vs ~420). Macro-consistency check failed on the third-party macro sets (+12.1% meal-level on the council basis) — calories stand on the official anchors.

## Case 11 — Nov 22, 2026 lunch add-on, home (cauliflower + Heluva Good onion dip)

Text-only report: "Large handful of cauliflower and a few tbsp of hellaluvugood onion dip too", placed in Lunch. Council log: `~/workspace/council_log_2026-11-22.md` (13:54 entry). Variance record: #15 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`. Cauliflower `estimated`; dip `mixed` (label-tracked rate, estimated spoon count). Confidence: LOW (Judge spawned; spoon count, dip variant, cauliflower weight unestablished).

### What was estimated

- Quick estimate: cauliflower ~30, dip ~75 (literal 3 Tbsp at a generic rate), add-on ~105.
- Council, 2 rounds + Judge: cauliflower 27 (107 g, ~1 cup, USDA 25 kcal/100 g — same ruling as Nov 21 for Pete's identical wording); dip 113 (Heluva Good! French Onion Dip, label-verified 50 cal per 2 Tbsp = 25 cal/Tbsp, at 4.5 Tbsp carried from Pete's Nov 21 calibration). Add-on ruled 140.

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 22, 2026 (device-browser task 13:54-14:01 via the main chat, after the browser re-attached). Dip via the label-matching database entry at 2.25 servings = 113 cal; cauliflower via a generic raw entry at 1 cup = 27 cal. Readback: lunch 1,150, day 1,400 of 2,160, 760 remaining.

### Post-logging validation

- Quick estimate materially low: dip +50.7% (item % test), meal +33.3% (meal test). Entirely an amount error, not a rate error: at the literal 3 Tbsp the verified label rate gives exactly the quick estimate's 75.

### Lessons from this case

- Pete's amount words carry his own calibration history: "a few tbsp" of dip resolved to 4-5 Tbsp when he stated it numerically on Nov 21 for the same food. A quick estimate that reads the words literally, ignoring the established calibration for the same person and food, will be low by the same factor every time. Check the variance/calibration records for the person's prior ruling on identical wording before estimating.
- Brand identification was the research win: "hellaluvugood" is Heluva Good!, and its French Onion label (25 cal/Tbsp) replaced the Nov 21 council's generic dip basis (~27.5 cal/Tbsp) — a small rate change, but now label-anchored and reusable via saved-foods.

### Reference values established by this case

- Heluva Good! French Onion Dip (HP Hood): 50 cal per 2 Tbsp (31 g); per 2 Tbsp fat 4.5g, carbs 2g, sugar 2g, protein 1g; 25 cal/Tbsp. Corroborated Kroger / ShopRite / USDA Branded / Open Food Facts, Nov 2026. Bodacious Onion variant: 60 cal per 2 Tbsp.
- Pete's cauliflower handful + dip pattern (Nov 21 and Nov 22, identical wording): cauliflower 107 g / 27 cal; dip 4.5 Tbsp.

### Variance record

- Record #15 in `references/estimate-variance.md`: meal +33.3% final vs quick estimate (140 vs ~105), MATERIAL; dip +50.7% (113 vs ~75), MATERIAL on the % test; cauliflower −10.0% (27 vs ~30), not material. Open follow-up: if Pete confirms the dip was 3 level Tbsp, the flags reverse (add-on ~102).

## Case 12 — Nov 22, 2026 dinner, El Fogon, Green OH (steak nachos, 1/2 platter, photo)

Photo report: large yellow oval platter, roughly half eaten. Pete's words: "I had 1/2 platter of steak nachos from El fogon in green for dinner." Council log: `~/workspace/council_log_2026-11-22.md` (17:34 entry). Variance record: #16 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Confidence: LOW (Judge spawned; cheese form, steak cut, platter scale unestablished).

### What was estimated

- Quick estimate: ~1,000 (chips ~500, steak ~280, cheese ~250).
- Council, 2 rounds + Judge: 920 (range 800-1,050), 39P/69C/53F, as ONE item. Component basis for the eaten half: chips 3.5 oz (USDA 134 cal/oz) 469; grilled steak 3.5 oz cooked (~60 cal/oz, top sirloin rate) 210; melted white cheese ~2.25 oz shredded-equivalent (~106 cal/oz) ~240.

### Restaurant check

- El Fogon Mexican Grill, 1080 Interstate Pkwy, Green, OH 44312. Menu aggregator for that address lists "Nachos Grilled Chicken/Steak" $12.00 (Appetizers) and "Nachos Fajita" $16.75 — names/prices only, no description or portion. No published nutrition exists for this restaurant anywhere searched. The photo build (chips, steak, melted white cheese only) is neither confirmed nor contradicted by the menu.

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via Pete's Chrome extension browser (12:42-12:52 session); custom entry at 920 cal, 39P/69C/53F under Nov 22 Dinner. Readback matched exactly: day 2,320 of 2,160 (160 over).

### Post-logging validation

- Quick estimate NOT material: −80 cal / −8.0% on the meal. The split error was in the steak rate (quick estimate implicitly used the fatty skirt rate; the council ruled the sirloin rate).

### Lessons from this case

- Published chain nachos anchors are loaded builds (beans, queso, pico, sour cream, guacamole: 1,580-2,060 cal per full platter). When the photo shows a simple chips-meat-cheese build, anchor-halving overstates by the missing components — the component method (weigh the visible build from the photo, price at USDA rates) is the primary method, and the anchors serve only as outer brackets. Check the photo build against the anchor build before scaling any anchor.
- A carb cross-check can kill a bad anchor outright: this platter's chips alone (~67 g carbs) exceed Chili's Regular nachos' total carbs (42 g), so that anchor could not describe this platter at any scale.

### Reference values established by this case

- El Fogon (Green, OH) Nachos Grilled Steak, 1/2 platter as Pete eats it: 920 cal (range 800-1,050), 39P/69C/53F, `estimated` — full platter ~1,840 by doubling, unconfirmed.
- Component rates: fried tortilla chips 134 cal/oz (USDA FDC 167558); grilled top sirloin ~60 cal/oz cooked (flank ~54, skirt ~76); Monterey Jack 106 cal/oz.

### Variance record

- Record #16 in `references/estimate-variance.md`: meal −8.0% final vs quick estimate (920 vs ~1,000), NOT material on any test.

## Case 13 — Nov 23, 2026 breakfast, home (3 large eggs over easy + Pete's Mocha)

Text-only report: "Breakfast is one of my mochas and three large eggs over easy." Council log: `~/workspace/council_log_2026-11-23.md`. Variance record: #17 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed` (mocha `mixed`, eggs `estimated`). Confidence: MEDIUM, no Judge (seats converged in round 2; the round-1 spread was sub-material and resolved by concession).

### What was estimated

- Quick estimate: eggs ~255 (3 × ~85 midpoint), mocha 160, breakfast ~415.
- Council, 2 rounds: eggs 271 (USDA FDC 173423 fried egg, 90.2 per large, ×3); mocha 160 confirmed as the settled saved entry (not re-derived, per Pete's Nov 22 decision). Breakfast ruled 431 (24.8P/27.2C/24.5F).

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via Pete's Chrome extension browser (12:42-12:52 session). Logged breakfast 376 (mocha 160 + eggs 216 via the 72 cal/egg database entry — +1 cal of entry rounding vs the ruled 375; immaterial, no correction). Day at that step: 376 of 2,160.

### Correction — Pete's pan fat (Nov 23, 2026, 10:34 EST)

- The council flagged Pete's pan fat as the one open variable. Pete answered the same morning: "No butter or other fat added." With zero added fat the raw basis applies (FDC 171287, 71.5 cal/egg): eggs 271 → 215, breakfast 431 → 375, corrected before anything was logged. The correction is material against the council ruling on the item % test (−20.7%) and is exactly the council's own Option A floor — the ruling was explicitly conditional, and the condition resolved. Standing default now: Pete's eggs log at the RAW basis (72 cal/egg) unless he says fat was used; the fried entry is the exception, not the default. Saved-foods updated.

### Post-logging validation

- Quick estimate vs council ruling: NOT material (meal +3.9%, eggs +6.3%) — the value of the pass was the basis, not the number. Quick estimate vs final (post-correction): eggs −15.7% (crosses the item % test, marginally), meal −9.6% (does not cross the meal test). The quick estimate's 85/egg midpoint sat between the two bases and ended up wrong against both — a midpoint is not a safe default when the true value is at one end of the range.

### Lessons from this case

- The fried-egg database entry already contains its cooking fat: USDA FDC 173423 is a recipe-derived entry embedding ~+18.7 cal/egg over the raw entry (FDC 171287, 71.5 cal). Taking the fried entry and adding butter/oil on top double-counts — the single most likely error on a "simple" egg breakfast. An unanchored midpoint between raw and fried (85/egg) feels careful and is not: the one measured fat-absorption study brackets at or above the fried entry's implied fat, not below it.
- A settled saved food stays settled inside a council: the mocha was confirmed and carried at 160 without re-opening the pump inquiry (closed by Pete Nov 22, 2026).

### Reference values established by this case

- Large egg, home: raw basis 71.5 cal per egg (USDA FDC 171287: 6.3P/0.4C/4.8F); fried basis 90 cal per egg (FDC 173423 per "1 large", 46 g cooked: 6.3P/0.4C/6.8F), which embeds ~+18.7 cal/egg of cooking fat. PETE'S DEFAULT IS THE RAW BASIS — he cooks eggs with no added fat (confirmed Nov 23, 2026); use the fried basis only when he says fat was used. Never add a separate fat entry on top of the fried basis. Now in saved-foods.

### Variance record

- Record #17 in `references/estimate-variance.md`: council ruling vs quick estimate — meal +3.9% (431 vs ~415), eggs +6.3% (271 vs ~255), mocha 0.0%, none material. Final (after Pete's no-fat correction, pre-logging) vs quick estimate — meal −9.6% (375 vs ~415), not material; eggs −15.7% (215 vs ~255), MATERIAL on the item % test only. Final vs council ruling — eggs −20.7%, material on the item % test; the ruling was conditional on the then-unknown pan fat.

## Case 14 — Nov 23, 2026 lunch, home (nuggets plate, photo + additions + Pete's correction)

Photo report with stated additions (+1 Tbsp BBQ, +2 nuggets), a later addendum (one Marsha's Buckeye), and a mid-council correction from Pete: "I had 8 nuggets. 6 is 280 cal." Council log: `~/workspace/council_log_2026-11-23.md` (12:25 entry). Variance record: #18 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `mixed`. Nuggets `tracked` (Pete-stated label rate and count); BBQ `estimated` (label rate, photo-ruled dollop); dip `mixed` (unidentified product, ruled basis); cauliflower and grapes `estimated`; buckeye `mixed` (label serving, contested pieces-per-serving). Confidence: MEDIUM, Judge spawned (dip identity unresolved).

### What was estimated

- Quick estimate (plate only): ~850 — nuggets ~500, dip ~120, BBQ ~75, grapes ~80, cauliflower ~35. No estimate for the buckeye (added after).
- Council, 2 rounds + Judge: lunch 743 with the buckeye; plate-only 653. Nuggets 373 (8 × 280/6, Pete's basis); dip 110 (3.5 Tbsp, sour-cream dip basis); BBQ 63 (2.5 Tbsp at the manufacturer's 25 cal/Tbsp); cauliflower 35 (140 g); grapes 72 (13 berries at the saved rate); buckeye 90 (half of Marsha's 35 g / 180 cal serving).

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via Pete's Chrome extension browser (12:42-12:52 session, all three staged jobs in one pass — the staging queue is empty). Lunch readback 743, exactly the ruled total; Nov 23 day 1,119 (breakfast logged 376), remaining 1,041. Route note: Pete installed the Chrome extension on Windows and logging now runs there — the phone in-app browser is no longer the only route.

### Post-logging validation

- Quick estimate materially HIGH on the plate: −23.2% like-for-like, driven by the nuggets (−25.4%, both tests). BBQ −16.0% material on the percentage test only. Dip, grapes, cauliflower not material.

### Lessons from this case

- Pete's own facts outrank photo inference, mid-council or not: the photo read the nuggets as ~9 large breast chunks at ~55 cal (~500); Pete's stated count (8) and label rate (280 per 6) settled the item at 373 and simultaneously settled the plate scale (the label-derived ~20 g piece weight fits a 7-inch plate, not a 9-inch one). When the eater names a count and a serving value, the council's job on that item is done — photo sizing is the fallback, not the rival.
- Product identity moves protein more than calories: the round-1 Just Bare basis implied ~38-41 g nugget protein; the settled Tyson label basis carries ~18.7 g. A council that reports protein from an unconfirmed product identity can be off by 2x on protein while landing close on calories.
- An unidentified dip is priced by consistency, with the alternative named: the stiff, peaked mound ruled out pourable dressing (130/2 Tbsp) and supported a sour-cream dip basis (~60-65/2 Tbsp), with the bottled-dip ceiling (100/2 Tbsp → dip 175) carried as the stated open risk rather than folded into the point value.

### Reference values established by this case

- Pete's chicken nuggets: 280 cal per 6 pieces, 14 g protein per 6 (Pete-stated label; likely Tyson Restaurant Style Crispy, not Pete-confirmed). Woodside Kitchen BBQ Sauce Southern Classic: 50 cal per 2 Tbsp (manufacturer label). Marsha's Buckeyes: 180 cal per 35 g serving; pieces per serving unconfirmed (FatSecret reads 2). All in saved-foods.

### Variance record

- Record #18 in `references/estimate-variance.md`: plate-only meal −23.2% final vs quick estimate (653 vs ~850), MATERIAL; nuggets −25.4% (373 vs ~500), MATERIAL both tests; BBQ −16.0% (63 vs ~75), MATERIAL on the % test; dip −8.3%, grapes −10.0%, cauliflower 0.0%, not material; buckeye an added item, not an error. Open: dip identity (+65 if bottled HV dip) and buckeye piece size (+90 if a full 35 g piece).

## Case 15 — Nov 23, 2026 snack, home (1/2 cup triple berry nut mix)

Text-only report: "Record 1/2c of triple berry nut mix for a snack" — a direct logging instruction, no estimate requested. Council log: `~/workspace/council_log_2026-11-23.md` (16:03 entry). Variance record: #19 in `references/estimate-variance.md`.

### Precision tags

- Tag: `estimated`. Confidence: MEDIUM, no Judge (full convergence; the single factual dispute resolved by evidence in round 2).

### What was estimated

- Quick estimate: ~320 for 1/2 cup.
- Council, 2 rounds: 300 (range 280-320), 20F/30C/7P, sugars ~23 g, at 60-64 g for the 1/2 cup. Product: Member's Mark (Sam's Club) Triple Berry Nut Trail Mix — the only product sold under this exact name — at its transcribed label of 150 cal per 1/4 cup (30-32 g). Identity NOT Pete-confirmed (name match only; all label sources third-party transcriptions, no official panel obtained).

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via the Chrome extension browser (started from the nutrition chat on Pete's phone message — the extension showed as available for that message). Database entry "Member's Mark - Triple Berry Nut Trail Mix (Correct)" at 2 × 1/4-cup servings = 300 cal. Readback exact: snacks 300, day 1,419 of 2,160, 741 remaining.

### Post-logging validation

- Quick estimate NOT material: −20 cal / −6.3%.

### Lessons from this case

- Cross-vintage scaling manufactures phantom calories: multiplying one label vintage's serving weight (64 g for 1/2 cup) by another vintage's energy density (500 cal/100 g, from the older 140 cal/28 g label) yields 320 for a product whose every single-vintage calculation gives 300. Scale within one vintage, or use the label's own serving count (2 × 1/4 cup), never across vintages.
- An exact-name match is evidence, not confirmation: when only one product carries the reported name, rule on it, tag `estimated`, and name the one fact (brand/UPC off the bag) that would confirm it — do not upgrade the tag on a name match alone.

### Reference values established by this case

- Member's Mark Triple Berry Nut Trail Mix: 150 cal per 1/4 cup (30-32 g); 1/2 cup = 300 cal, 20F/30C/7P, sugars ~23 g. Now in saved-foods, flagged identity-unconfirmed.

### Variance record

- Record #19 in `references/estimate-variance.md`: item −6.3% final vs quick estimate (300 vs ~320), NOT material; identity flagged unconfirmed, not wrong.

## Case 16 — Nov 23, 2026 dinner, home (tomato soup + croutons, half bagel with chicken salad + cheese)

Photo report plus a text addendum (one Member's Mark cheese slice). Council log: `~/workspace/council_log_2026-11-23.md` (21:35 entry). Variance record: #20 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Confidence: MEDIUM, no Judge (seats converged, totals within ~15 cal).

### What was estimated

- Quick estimate: ~560 — soup ~110, croutons ~65, half bagel ~135, chicken salad ~165 (midpoint), cheese ~110.
- Council, 2 rounds: ~610 (range ~540-670), P ~28 g, C ~77 g, F ~24 g. Soup 135 (1.5 cups, Campbell's condensed with water at 90/cup); croutons 140 (14 pieces × 10, Texas-toast-style); half bagel 115 (Meijer label 230 whole, halved); chicken salad ~140 (~2.5 oz / ~70 g at ~55 cal/oz); cheese 80 (most common Member's Mark slice, 21 g).

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via the Chrome extension browser (21:36-21:39 session). Dinner readback 610, Nov 23 day 2,029 of 2,160, 131 remaining. Chicken salad as a custom food (140 at 2.5 oz); the other four items via verified database entries, including the Meijer bagel and the 80-cal Member's Mark cheddar slice.

### Post-logging validation

- Meal NOT material vs quick estimate: +50 cal / +8.9%. Item-level material flags: croutons +115%, soup +23%, cheese −27% (all percentage test); bagel −15% and chicken salad −15% borderline.

### Lessons from this case

- Small pieces carry per-piece rates, not per-volume guesses: the croutons were priced at ~5 cal each from a generic handful rate and are chunky Texas-toast-style at 10 — a 115% miss on a 65-cal line. Size the piece from the photo before pricing it.
- A bowl is not a cup: the soup was assumed at 1 cup and ruled at 1.5 from the Filigree bowl fill — +23% on the item. The tableware reference (cereal bowl ~2.4 cups when full) is what makes the fill fraction convertible, and the fill fraction has to be read, not guessed.
- The quick estimate's bagel number (135 for a half) was higher than the label (115): a plain bagel half is not a generic 270-cal bagel halved. Price the bagel from its own label when the brand is named.

### Reference values established by this case

- Meijer plain bagel: 230 cal per bagel (94 g); half 115. Member's Mark sliced cheese: 80 cal per 21 g slice (most common value; saved Nov 19 entry is the 90-cal older vintage). Texas-toast-style croutons: ~10 cal/piece. All in saved-foods.

### Variance record

- Record #20 in `references/estimate-variance.md`: meal +8.9% final vs quick estimate (610 vs ~560), NOT material; croutons +115%, soup +23%, cheese −27% MATERIAL on the % test; bagel −15% and chicken salad −15% borderline. Open: soup identity/preparation (bisque +30; homemade/milk-prepared up to +225).

## Case 17 — Nov 23, 2026 evening snack, home (one good-size piece of Meijer chocolate cake)

Text-only report: "Ok, just had a good size piece of chocolate cake from Meijer so that blows my calorie cap, but let's record it anyway." Council log: `~/workspace/council_log_2026-11-23.md` (21:41 entry). Variance record: #21 in `references/estimate-variance.md`.

### Precision tags

- Tag: `estimated`. Confidence: MEDIUM, no Judge (seats converged on Option B in both rounds).

### What was estimated

- Quick estimate: ~400 for a good-size piece.
- Council, 2 rounds: ~560 (range 450-700), ~150 g (130-175 g), 28F/77C/6P, sugar ~62 g. Basis: 1/4 Sheet Decorated Choc Cake label density (375 cal/100 g) scaled to the central cut; the range covers 130-175 g at 350-420 cal/100 g. Product identity NOT confirmed — Meijer.com publishes no nutrition facts for its bakery cakes.

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 23, 2026 via the Chrome extension browser (21:46-21:49 session). Custom entry "Meijer Bakery - Chocolate Cake (Nov 23)" at 560 cal per piece. Readback exact: snacks 860, Nov 23 day 2,589 of 2,160, 429 over.

### Post-logging validation

- Quick estimate MATERIAL on both tests: +160 cal / +40.0% (560 vs ~400).

### Lessons from this case

- "Good size" is a quantity, not a serving: the quick estimate priced a generic labeled slice (~320-380) and the council priced the described cut (~150 g, ~560). When Pete qualifies the size ("good size", "large"), the ruling has to scale off the label's per-100 g density to the described cut, not default to the label's serving.
- A range is the estimate when the cut is unweighed: Dimensions' point-framing rebuttal held — with no photo and unseen depth, a single number overstates what is known. Rule the central value with the range, and state the weight thresholds that would move it (≤100 g → 300-370; ≥200 g → ~750).

### Reference values established by this case

- Meijer chocolate cake density basis: 375 cal/100 g (1/4 Sheet Decorated Choc Cake, 300 per 80 g). Candidate label servings listed in Record #21. Now in saved-foods, flagged identity-unconfirmed per piece.

### Variance record

- Record #21 in `references/estimate-variance.md`: item +40.0% final vs quick estimate (560 vs ~400), MATERIAL on both tests; product identity unconfirmed, not wrong.

## Case 18 — Nov 24, 2026 lunch, HD Smash (Massillon) — smashburger + half onion rings + ketchup

Photo report with Pete-stated quantities (3 Tbsp ketchup, half the rings, whole burger). Council log: `~/workspace/council_log_2026-11-24.md` (19:04 entry). Variance record: #22 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Confidence: MEDIUM, Judge spawned (the verdict is the Judge's ruling — see process note).

### What was estimated

- Quick estimate: ~930 — burger ~650, half rings ~225, ketchup ~55.
- Judge's ruling: 1,115 (range 965-1,265), 43P/86C/67F. Burger 780 (double, menu heading "SIGNATURE DOUBLE SMASH BURGERS", range 680-880); half rings 275 (~100 g / ~5 rings; full pile ~550); ketchup 60 (Heinz label, Pete-stated 3 Tbsp).

### Process note

- The seats adopted a stale 14:06 council log entry written for a DIFFERENT brief (full ring pile, no ketchup, no day context, 1,330 total) and re-returned it in round 2 despite a written correction. The clean-context Judge corrected the arithmetic against this brief's hard facts (half rings, ketchup included). Lesson: when a council's seats all return a number that contradicts the brief's stated quantities, the Judge's arithmetic correction against the brief is the verdict — and the stale log entry that caused it must be named in the record so it is never re-logged. The full-pile 550-cal ring figure must not be logged for this meal.

### Logged

- MyFitnessPal: LOGGED AND VERIFIED Nov 24, 2026 via Pete's Chrome device browser (15:46-15:49 session). Lunch readback 1,115; Nov 24 day 1,275 of 2,160, 885 remaining. Burger and rings as custom foods (780 / 275); ketchup via the generic entry at 3 Tbsp = 60.

### Post-logging validation

- Quick estimate MATERIAL on the meal test: +185 cal / +19.9%. Burger +20.0% and rings +22.2% material; ketchup +9.1% not material.

### Lessons from this case

- A menu heading is evidence of the build: "SIGNATURE DOUBLE SMASH BURGERS" makes the burger a double even when the photo shows one patty face — smashed patties stack, and the quick estimate's single-patty assumption cost 20%. Read the menu's build before pricing the photo.
- Do not assert a batter or preparation the menu does not state: "beer-battered" came from the photo's look and was unverified; the rings are priced on generic fried-ring anchors and the uncertainty is carried in the range, not hidden behind a named preparation.

### Reference values established by this case

- HD Smash burger (double): ~780 cal (range 680-880). HD Smash onion rings: full order ~550, half ~275. Both in saved-foods, tagged estimated, with the single-patty correction path noted.

### Variance record

- Record #22 in `references/estimate-variance.md`: meal +19.9% final vs quick estimate (1,115 vs ~930), MATERIAL; burger +20.0% (780 vs ~650), MATERIAL both tests; rings +22.2% (275 vs ~225), MATERIAL on the % test; ketchup +9.1%, not material. Open: patty weight/build (single → meal ~915) and ring pile size (±~50-75 on the half).

## Case 19 — Nov 24, 2026 dinner, home (salmon + white rice + roasted asparagus)

Photo report with two mid-council corrections from Pete (one 8 oz piece halved; rice 2/3-3/4 cup). Council log: `~/workspace/council_log_2026-11-24.md` ("Correction — 18:52" entry). Variance record: #23 in `references/estimate-variance.md`.

### Precision tags

- Meal tag: `estimated`. Formal council confidence: LOW (Judge unavailable). Confidence in the coordinator computation: MEDIUM.

### What was estimated

- Quick estimate: ~900 — salmon ~650, rice ~200, asparagus ~50.
- Coordinator computation (NOT a Judge ruling): ~654 (range ~570-740), ~53P/37C/31F. Salmon 430 (8 oz raw → ~209 g cooked × 206 cal/100 g); rice 144 (0.7 cup × 205); asparagus 80 (~160 g cooked with oil at 49 cal/100 g).

### Process failure

- The formal council failed: the Judge ran a third estimate (764) instead of ruling, and all three seats ran full in-turn councils instead of single-seat openings and ignored BOTH of Pete's corrections (rice at 0.85-1.0 cup, salmon at ~12 oz). The invalid passes (665, 665, 764) are logged in the council log and must never be logged. The verdict is the coordinator's checkable arithmetic from Pete's stated quantities + USDA rates. Second process deviation in one day (the lunch council adopted a stale log entry). The seat/Judge discipline needs fixing before the next council — a seat that ignores a Pete-stated quantity is not a seat.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 24, 21:41-21:48 EST (device browser, fresh reload readback). Dinner 653 (salmon 431, rice 144, asparagus 78 — rounding vs the ruled 654). Nov 24 final with snacks: 2,493 of 2,160, 333 over. Record #23 updated.

### Post-logging validation

- Quick estimate MATERIAL on the meal test: −246 cal / −27.3%. Salmon −33.8% and rice −28.0% material; asparagus +60.0% material on the % test.

### Lessons from this case

- Pete-stated quantities outrank every photo inference, including the council's own sizing: the photo read two fillets and a cup of rice; Pete's words cut salmon by a third and rice by a third. A council that ignores his corrections is worse than no council — it launders the wrong numbers through a process that looks rigorous.
- Raw vs cooked weight is a real fork: an 8 oz raw piece is ~430 cal cooked; an 8 oz cooked portion is ~467. When Pete gives a piece weight, the ruling must state which basis it took and carry the alternative as the stated range.

### Reference values established by this case

- Salmon, Atlantic farmed, cooked dry-heat: 206 cal per 100 g. White rice, cooked long-grain: ~205 cal per cup. Asparagus, cooked with oil: ~49 cal per 100 g. All in saved-foods.

### Variance record

- Record #23 in `references/estimate-variance.md`: meal −27.3% final vs quick estimate (654 vs ~900), MATERIAL; salmon −33.8% (430 vs ~650), MATERIAL both tests; rice −28.0% (144 vs ~200), MATERIAL on the % test; asparagus +60.0% (80 vs ~50), MATERIAL on the % test. Open: 8 oz raw vs cooked (+~40 if cooked); farmed vs wild (−~45 if wild); asparagus oil (±~25-40).

## Case 20 — Nov 24, 2026 evening snack, Meijer cookies and cream chocolate cake (one medium slice)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-24.md` ("20:39 — Nov 24 evening snack" section). Variance record: #24 in `references/estimate-variance.md`.

### Precision tags

- Snack tag: `estimated`. Confidence: LOW (product identity not confirmed).

### What was estimated

- Quick estimate: ~450 for a medium slice.
- Council verdict (Judge-ruled, proper adjudication): 410 cal (range 380-410), ~110 g, ~23F/47C (sugars ~33)/3P. Density basis 375 cal/100 g from an Open Food Facts transcription (UPC 713733150897, Dec 2024, single contributor, incomplete, NOT Meijer-published) — Meijer publishes no nutrition for any of its cookies-and-cream cakes.

### Process note

- This council ran cleanly — Researcher + 3 seats × 2 rounds + a clean-context Judge that ruled properly — unlike the two Nov 24 councils that failed (lunch stale-log adoption; dinner seats ignoring Pete's corrections and a non-ruling Judge). Round 2 did real work: it dismantled the round-1 convergence (the 1/12 cut of the double-layer cake is assumed, not guide-backed) and the Judge adjudicated the debated options. The process works when the Judge actually judges.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 24, 21:41-21:48 EST (device browser, fresh reload readback). Cake 410 (custom entry), Cheez-It 155 (database entry, 1.11 servings). Nov 24 FINAL: 2,493 of 2,160, 333 over; protein 64 g vs 108 g goal. Record #24 updated.

### Post-logging validation

- Quick estimate NOT material: −40 cal / −8.9%, under both thresholds.

### Lessons from this case

- A "medium slice" is not a weight until the cake is identified: the same words span ~300 cal (23 oz cake cut in 8) to ~530 cal (44.8 oz double-layer cut at 8-10 servings). When the product has several sizes and no published nutrition, the ruling must carry the candidate table and the question to Pete, not just the central number.
- A density from a single-contributor transcription is a mid-range value, not a confirmed product density — the Judge said so explicitly. Treat it as the best available basis, and keep the flip conditions (Option A / Option C) in the record.

### Reference values established by this case

- Meijer cookies and cream chocolate cake: three 8-inch variants (29.1 oz / 825 g; 23 oz / 652 g split-layer; 44.8 oz / 1,270 g double-layer) plus a single-serve Treat Yourself Slice; density basis 375 cal/100 g (unconfirmed transcription). All in saved-foods.

### Variance record

- Record #24 in `references/estimate-variance.md`: snack −8.9% final vs quick estimate (410 vs ~450), NOT material. Open: product identity (23 oz cake cut in 8 → ~300; 44.8 oz cake cut at 8-10 → ~490-530).

## Case 21 — Nov 25, 2026 lunch, Oikos Triple Zero Cherry + one slice Viaggio mac & cheese pizza

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-25.md` ("17:37 — Nov 25 lunch" section). Variance record: #25 in `references/estimate-variance.md`.

### Precision tags

- Lunch tag: `mixed` (Oikos `tracked`, pizza `estimated`). Confidence: LOW (pie size and cut count not established).

### What was estimated

- Quick estimate: ~790 — Oikos 90 + mac slice ~700 assuming the 18" pie from Nov 20.
- Council verdict (Judge-ruled, proper adjudication): ~790 (range 725-880). Oikos 90 (settled, label-verified). Viaggio mac slice ~700 (range 635-790; wider 590-900 across 18" cut counts), ruled 18" full slice, macros ≈ 26P/74C/35F by linear scaling of the Nov 21 medium-slice custom food.

### Process note

- Clean council run — no stale-log adoption, no ignored corrections, Judge ruled properly. Round 2 did real work: all seats conceded the cut count was never established, widening the 18" slice range to ~590-900.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 25, 12:44-12:47 EST (device browser, fresh reload readback). Oikos 90 (database entry), pizza 700 (custom food). Lunch 790, Nov 25 day 950 of 2,160, 1,210 remaining — exact match. Record #25 updated.

### Post-logging validation

- Quick estimate NOT material: delta 0 cal / 0% — the council confirmed the estimate exactly.

### Lessons from this case

- When the quick estimate already assumes the right precedent (the Nov 20 18" ruling), the council's job is to test the assumption, not to move the number. Here it held — but the test exposed that the cut count was never established, so the range is wider than the Nov 20 record stated.
- A leftover-vs-fresh question matters for pizza: a slice from the Nov 20 18" pie is the same ~700, but the question is cheap and settles the size outright. Ask it with the size question, not separately.

### Reference values established by this case

- Viaggio mac & cheese slice, 18" full slice: ~700 cal (635-790; 590-900 across cut counts). 12" full slice: ~350-400. 8" full slice: ~180-235. Gionino's density corroboration: 25-28 cal/sq in. All consistent with the Nov 20 basis; no new saved-foods entry needed beyond the ruled slice value.

### Variance record

- Record #25 in `references/estimate-variance.md`: lunch 0% final vs quick estimate (790 vs ~790), NOT material. Open: pie size and cut count (12" → lunch ~440-490; 8" → ~270-325; 18" cut 8 → ~970-990); leftover from Nov 20 vs fresh.

## Case 22 — Nov 25, 2026 snack, wheat entertainment crackers + cheese + pepperoni

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-25.md` ("19:45 — Nov 25 snack" section). Variance record: #26 in `references/estimate-variance.md`.

### Precision tags

- Snack tag: `estimated`. Confidence: LOW (all three quantities vague — cracker count/brand, cheese type/weight, pepperoni count).

### What was estimated

- Quick estimate: ~350 — crackers ~75, cheese ~220, pepperoni ~60.
- Council verdict (Judge-ruled, proper adjudication): ~385 (range ~294-475 on the dominant panel; up to ~493 on the Cracked Wheat tail), ~16P/18.7C/27.5F. Crackers ~117 (5 crackers at ~23.3 each, standard panel 70 per 3); cheese ~228 (2 oz cheddar at 114/oz, USDA FDC 173414); pepperoni ~40 (4 slices at ~10 each, Hormel label 150 per 15).

### Process note

- Clean council run — Judge ruled properly. Round 2 did real work: a fat-figure correction, a range concession on the Cracked Wheat variant, and a rebuttal of the provolone low cheese bound.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 25, 14:51-14:56 EST (main-chat diary window, fresh reload readback). Crackers 117, cheddar 228, pepperoni 40 (a 10-cal misread on the first pepperoni attempt was caught and corrected in-session). Snacks 385, Nov 25 day 1,335 of 2,160, 825 remaining — exact match. Record #26 updated.

### Post-logging validation

- Quick estimate at the meal threshold: +35 cal / +10.0% — at the threshold, not over it. Crackers +56.0% MATERIAL (both tests); pepperoni −33.3% MATERIAL (% test); cheese +3.6% not material. The per-unit errors partly cancel in the total.

### Lessons from this case

- Per-unit errors can cancel in the total while each item is materially wrong — the meal-level flag alone would have missed both the cracker undercount (+56%) and the pepperoni overcount (−33%). Check the items, not just the meal.
- "Per slice" aggregator figures for pepperoni are a trap: the 140-cal "per slice" value is a per-ounce serving mislabeled. The retail label (150 cal per 15 slices, ~10 cal/slice) is the basis.
- "Several" and "a few" are not quantities. When Pete's wording carries no number, the ruling must state the assumed count and the lever (cheese: ±57 cal per 0.5 oz; crackers: +33 to +108 cal if Cracked Wheat) so a one-line correction from Pete fixes it.

### Reference values established by this case

- Wheat entertainment crackers: standard panel 70 cal per 3 crackers (15 g), ~23.3 cal per 5 g cracker (Private Selection/Kroger, Frederik's by Meijer, Bowl & Basket identical); Cracked Wheat variants 30-45 cal/cracker. Cheddar 114 cal/oz (USDA FDC 173414); Swiss 110-111, Colby Jack ~110, provolone ~98-100. Pepperoni: Hormel retail label 150 cal per 15 slices (~10 cal, ~2 g per slice). All in saved-foods.

### Variance record

- Record #26 in `references/estimate-variance.md`: snack +10.0% final vs quick estimate (385 vs ~350), AT the meal threshold, not over; crackers +56.0% (117 vs ~75), MATERIAL both tests; pepperoni −33.3% (40 vs ~60), MATERIAL on the % test; cheese +3.6% (228 vs ~220), not material. Open: cracker count/brand, cheese type and weighed ounces, pepperoni count/thickness.

## Case 23 — Nov 25, 2026 dinner, holiday plate + pumpkin cake + berry cobbler

Photo report (photo ~/workspace/user/files/46217_0_w4yb.jpg) + text. Council log: `~/workspace/council_log_2026-11-25.md` ("21:05 — Nov 25 dinner" section). Variance record: #27 in `references/estimate-variance.md`.

### Precision tags

- Dinner tag: `estimated`. Confidence: LOW (homemade recipes/butter-cheese loads unknown, dessert portions not photographed, OJ volume not stated, mound depths not visible).

### What was estimated

- Quick estimate: ~1,625 — ham ~180, turkey ~150, potatoes ~170, casserole ~200, stuffing ~180, olives ~75, pickles ~10, OJ ~110, pumpkin cake ~250, cobbler ~300.
- Council verdict (Judge-ruled, proper adjudication): 1,717 (range 1,395-2,225), P ~64 g determinable items only. Ham 185 (~130 g), turkey 118 (~80 g), mashed potatoes 220 (~195 g), broccoli casserole 260 (~220 g), stuffing 230 (~0.65 cup), olives 60 (15), pickles 9 (2 spears), OJ 85 (~6 fl oz), pumpkin cake 250 (small serving, range 170-440), berry cobbler 300 (1 serving, range 230-410).

### Process note

- Clean council run — Judge ruled properly. Round-2 seat centrals narrowed 1,640 / 1,807 / 1,720 → 1,690 / 1,715 / 1,771. Researcher phase was coordinator-run web research to stay inside the governor bundle's 7 children.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 25, 21:06-21:17 EST (Chrome diary window, fresh reload readback). All 10 items as custom foods at the ruled values. Dinner 1,717, Nov 25 FINAL day total 3,052 of 2,160, 892 over — exact match. Staging queue is empty. Record #27 updated.

### Post-logging validation

- Meal +92 cal / +5.7% vs the quick estimate, NOT material at meal level. Item-level material flags: turkey −21.3%, mashed potatoes +29.4%, broccoli casserole +30.0%, stuffing +27.8%, green olives −20.0%, orange juice −22.7%. Ham +2.8%, pickles −10.0%, pumpkin cake 0%, berry cobbler 0% not flagged. The item errors largely offset.

### Lessons from this case

- A holiday plate is where the quick estimate's portion guesses fail in both directions at once: the meats and OJ came in under, the starches and casserole came in over by ~30%, and the meal total still landed within 6%. Item-level checks are the only way to see it.
- Photo geometry cannot bound mound depth — the casserole and stuffing upper ranges stay wide when the photo shows area but not depth. State the depth assumption explicitly.
- Desserts not in the photo carry the widest ranges in the meal (pumpkin cake 170-440, cobbler 230-410). A one-line size/weight from Pete would cut the meal's uncertainty roughly in half.

### Reference values established by this case

- Holiday plate, homemade-style: ham steak ~185 cal per ~130 g; turkey breast no skin ~118 cal per ~80 g; mashed potatoes ~220 cal per ~195 g; cheesy broccoli casserole ~260 cal per ~220 g; stuffing ~230 cal per ~0.65 cup; green olives ~60 cal per 15 (~4 cal each); dill pickles ~9 cal per 2 spears; orange juice ~85 cal per ~6 fl oz; pumpkin cake ~250 cal per small serving; berry cobbler ~300 cal per serving. All in saved-foods.

### Variance record

- Record #27 in `references/estimate-variance.md`: dinner +5.7% final vs quick estimate (1,717 vs ~1,625), NOT material at meal level; turkey −21.3% (118 vs ~150), potatoes +29.4% (220 vs ~170), broccoli casserole +30.0% (260 vs ~200), stuffing +27.8% (230 vs ~180), olives −20.0% (60 vs ~75), OJ −22.7% (85 vs ~110), all MATERIAL on the % test; ham +2.8%, pickles −10.0%, pumpkin cake 0%, cobbler 0% not flagged. Open: recipes/butter-cheese loads, OJ volume, dessert sizes, whether the table butter was eaten. SUPERSEDED in part by Record #28: the casserole was re-ruled from Pete's recipe at 500 cal (was 260).

## Case 24 — Nov 25, 2026 dinner CORRECTION, broccoli casserole re-ruled from Pete's recipe

Correction to Case 23. Council log: `~/workspace/council_log_2026-11-25.md` ("21:24 — Nov 25 dinner correction" section). Variance record: #28 in `references/estimate-variance.md`.

### Precision tags

- Casserole tag: `estimated`. Confidence: MEDIUM as ruled by the Judge, effectively LOW on the mayo question (the coordinator flagged that 6 open NEED lines and an unestablished load-bearing mayo type are rubric criteria for LOW; the medium ruling rests on regular mayo as the unqualified default and the held serving sitting at the centre of the revised photo range).

### What was estimated

- Previously ruled (Case 23, logged and verified): casserole 260 cal for ~220 g, 11 g protein — generic casserole values, no recipe known.
- Pete's recipe (Nov 25, 9:19 PM): double recipe — 2 cups shredded cheese, 2 cups mayo, 48 oz broccoli, some butter, bread crumbs.
- Council verdict (Judge-ruled, proper adjudication): batch ~4,836 cal over ~2,132 g, density ~2.27 cal/g; corrected serving ~500 cal for ~220 g, ~9P/16C/46F. Photo range ~300-680 cal for ~130-300 g; photo-central ~210 g / ~480 cal.

### Process note

- Clean council run — Judge ruled properly. Round 2 did real work: a photo-central revision up to ~210 g, a protein correction (batch 90 g, not 8 g and not the previously ruled 11 g), and convergence on the Option A density across all three seats.

### Logged

- MyFitnessPal correction: LOGGED AND VERIFIED Nov 25, 21:27-21:29 EST (Chrome diary window, fresh reload readback). The 500-cal entry was deleted and re-added at 151 cal (2.8P/4.8C/13.6F). Dinner 1,608, Nov 25 FINAL day total 2,943 of 2,160, 783 over — exact match. Staging queue is empty. Record #28 updated.

### Post-logging validation

- Corrected casserole 500 vs ruled 260: +240 cal / +92.3% — MATERIAL on both tests; +14.0% on the dinner (exceeds the >10% meal threshold); corrected dinner 1,957 is +20.4% vs the original ~1,625 dinner quick estimate.
- SERVING CORRECTION (Pete, Nov 25, 9:27 PM): his serving was ~1/32 of the batch ≈ 67 g ≈ 151 cal (regular mayo), superseding the council's ~220 g / 500 cal serving. Corrected casserole 151 vs ruled 260: −109 cal / −41.9%. Corrected dinner 1,608 (−1.0% vs the original ~1,625 quick estimate; −6.3% vs the 1,717 ruled dinner). Corrected Nov 25 day 2,943 of 2,160, 783 over. Light-mayo alternative at 1/32: ~96 cal → dinner 1,553, day 2,888, 728 over. The 67 g serving is much smaller than the photo suggested (~220 g) — the fraction was applied as Pete stated it.

### Lessons from this case

- A generic casserole value is not a substitute for the recipe when the recipe is mayo- and cheese-heavy: the generic 260 was less than half the recipe-based 500. When Pete gives a recipe, the batch-density computation replaces the generic entry entirely.
- Mayo type is the single biggest lever in a mayo-bound casserole (regular 2,880 vs light ~1,120 for 2 cups — the serving swings 500 vs 317). Ask it up front when a recipe names mayo without a type.
- A Judge's MEDIUM call with load-bearing unknowns still open deserves the coordinator's flag in the record, not silent acceptance — the confidence the user sees should reflect the mayo question, not just the density convergence.
- A Pete-stated serving fraction supersedes a photo-estimated serving, even when the gap is large (here 67 g vs ~220 g): apply the fraction to the council-ruled batch totals and record the photo discrepancy rather than re-litigating the stated quantity.

### Reference values established by this case

- Broccoli casserole, Pete's double recipe: batch ~4,836 cal / ~2,132 g, density ~2.27 cal/g; serving ~500 cal per ~220 g (~9P/16C/46F). Components: shredded cheddar 110 cal per 1/4 cup (Kraft label); Hellmann's Real mayo ~90 cal/Tbsp (2 cups = 2,880); Hellmann's Light 35 cal/Tbsp (2 cups = ~1,120); broccoli 35 cal/100 g cooked (USDA FDC 169967); butter 100 cal/Tbsp; bread crumbs 100 cal per 1/4 cup (4C label). Pete's Nov 25 serving: 1/32 of the batch ≈ 67 g ≈ 151 cal (2.8P/4.8C/13.6F) on regular mayo, ~96 cal on light. All in saved-foods.

### Variance record

- Record #28 in `references/estimate-variance.md`: casserole +92.3% corrected vs ruled (500 vs 260), MATERIAL on both tests; dinner +14.0% (1,957 vs 1,717), MATERIAL at meal level. Open: mayo regular vs light (light → serving ~317, dinner 1,774, day 3,109), exact butter/crumb amounts, serving weight. SUPERSEDED in part by Pete's serving fraction: his serving was 1/32 of the batch ≈ 67 g ≈ 151 cal (regular mayo), dinner 1,608, day 2,943 of 2,160, 783 over — logged and verified Nov 25, 21:27-21:29 EST.

## Case 25 — Nov 26, 2026 breakfast, 2 eggs + 2 Jimmy Dean turkey sausage patties

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-26.md` ("11:12 — Nov 26 breakfast" section). Variance record: #29 in `references/estimate-variance.md`.

### Precision tags

- Breakfast tag: `mixed` (eggs settled-default, patties label-exact). Confidence: MEDIUM (one shared NEED remains — a live direct USDA FDC page for FDC ID 2676159; three direct label sources agree exactly).

### What was estimated

- Quick estimate: ~230 — eggs 144, sausage ~87 (priced as LINKS at ~43.3 each).
- Council verdict (seat consensus, no Judge — gate not met): 274 (25.6P/2.8C/17.6F, 490 mg sodium). Eggs 144 (USDA raw FDC 171287, 71.5/egg, Pete's settled no-fat default); patties 130 (2 patties / 68 g = 130 cal, 65 cal per 34 g patty, UPC 00077900194160; ShopRite, Kroger, LabelINSIGHT, USDA FDC 2676159 all agree exactly).

### Process note

- Clean council run — no Judge, seats converged unanimously. Pete's mid-council correction (patties, not links) was relayed to the coordinator as ground truth and ruled on. Round 2 did real work: the seats corrected a shared round-1 error (egg macros missing from the brief) and conceded the cooked-serving-weight and secondary-citation points. No seat moved its central ruling.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 26, 11:19-11:21 EST (Chrome extension browser, fresh reload readback). Eggs 144 (raw entry), patties 130 (entry verified at 130 per 2 patties; saved entry with wrong piece basis not used). Breakfast 274, Nov 26 day 274 of 2,160, 1,886 remaining — exact match. Record #29 updated.

### Post-logging validation

- Meal +44 cal / +19.1% vs the quick estimate — MATERIAL (exceeds the >10% meal threshold). Sausage item +43 / +49.4% — MATERIAL on the % test (under the 100-cal absolute item bar). Cause is wrong food identity (links vs patties), not portion size. Eggs 0%.

### Lessons from this case

- A per-piece rate is only as good as the piece: the saved 54 kcal/oz rate was exactly right, but the saved entry's "3 links" piece basis made the quick estimate price 2 links at ~87 when the product is 2 patties at 130. When a saved entry names a piece count, verify the piece (link vs patty) before using it — the rate can be right and the count wrong.
- Pete's mid-council correction (patties) is the model for how a load-bearing ambiguity gets settled: ask the one-word question, relay it as ground truth, rule on it.

### Reference values established by this case

- Jimmy Dean Fully Cooked Turkey Sausage Patties: 65 cal per patty, 2 patties / 68 g = 130 cal (13P/2C/8F per 2 patties), UPC 00077900194160. The saved Nov 17 entry has been corrected from "130 cal per 3 links / 68 g" to this basis. Rejected: 70 cal/patty aggregator figure (140/serving), 50 cal/patty (superseded 2013 formulation), Heat 'n Serve (120 per 2), Maple (110 per 2), links (~43.3 each). All in saved-foods.

### Variance record

- Record #29 in `references/estimate-variance.md`: breakfast +19.1% final vs quick estimate (274 vs ~230), MATERIAL at meal level; sausage +49.4% (130 vs ~87), MATERIAL on the % test; eggs 0% (144 vs 144). Open: live USDA FDC page for FDC ID 2676159 (corroboration only — three label sources already agree).

## Case 26 — Nov 26, 2026 lunch, tomato soup with croutons and shredded cheese

Photo report, photo ~/workspace/user/files/46240_2_ca6s.jpg. Three bites were already eaten before the photo. Council log: `~/workspace/council_log_2026-11-26.md` ("14:06 — Nov 26 lunch" section). Variance record: #30 in `references/estimate-variance.md`.

### Precision tags

- Lunch tag: `estimated`. Confidence: MEDIUM (soup identity/preparation unconfirmed and load-bearing; bowl brim volume unverified; starting crouton/cheese counts unknown).

### What was estimated

- Quick estimate: ~270 — soup ~135, croutons ~80, cheese ~55 (three-bites add-back not separately priced).
- Council verdict (seat consensus, no Judge — gate not met): ~260 (8P/41C/8F). Soup ~128 (1.42 cups total: visible ~1.2 cups + ~0.25 cup add-back; Campbell's condensed water-prepared, 90/cup); croutons ~93 (9–10 pieces at ~10 each, 8 visible + 1–2 in the three bites); cheese ~39 (1.25–1.5 Tbsp shredded cheddar at 110 per 1/4 cup). Three-bites add-back ~44 cal stated separately (soup ~22 + croutons ~15 + cheese ~7) on a visible-only subtotal of ~216.

### Process note

- Clean council run — no Judge, seats converged in round 2 to a 17-cal spread. Round 2 did real work (see Record #30 for the seat movements). The water-prepared basis rests on the photo's thin, bright-red, non-creamy appearance, which all three seats accepted — the honest limitation is that this shared inference is not an independent check.

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 26, 14:12-14:16 EST (device browser, fresh reload readback). Soup 128, croutons 93, cheese 39 — all via database entries, no customs. Lunch 260, Nov 26 day 694 of 2,160, 1,466 remaining — exact match. Record #30 updated.

### Post-logging validation

- Meal −3.7% vs the quick estimate — NOT material. Croutons +16.3% — MATERIAL on the % test only. Cheese −29.1% — MATERIAL on the % test. Soup −5.2% — not material.

### Lessons from this case

- A photo taken after bites were eaten needs the add-back stated as its own line (soup ~22 + croutons ~15 + cheese ~7 = ~44 here), not folded silently into the visible amounts — the visible-only subtotal (~216) and the full-serving total (~260) are different numbers and the record must show both.
- The Nov 23 soup identity question is still open (canned water-prepared ruled then too) and now load-bearing twice — if Pete ever confirms the soup was milk-prepared, both the Nov 23 and Nov 26 soup entries move.

### Reference values established by this case

- Texas-toast croutons: ~10 cal per piece (30 cal per 3 pieces / 7 g, Fresh Gourmet / Giant Eagle). The New York Bakery 35-cal-per-7g rate would overstate (~117 cal for 10 pieces) — do not use it unadjusted. All in saved-foods.

### Variance record

- Record #30 in `references/estimate-variance.md`: lunch −3.7% final vs quick estimate (260 vs ~270), NOT material at meal level; croutons +16.3% (93 vs ~80), MATERIAL on the % test; cheese −29.1% (39 vs ~55), MATERIAL on the % test; soup −5.2% (128 vs 135), not material. Open: soup identity/preparation (milk/cream +~100–115; bisque +~30 condensed, +~243 Slow Kettle), bowl fill, crouton/cheese counts.

## Case 27 — Nov 26, 2026 lunch add-on, 3 bites of a grilled ham and cheese sandwich corner (honey wheat)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-26.md` ("15:08 — Nov 26 lunch add-on" section). Variance record: #31 in `references/estimate-variance.md`.

### Precision tags

- Add-on tag: `estimated`. Confidence: LOW (Judge ruling — more than 2 open NEED lines; the bite fraction is judged, not measured).

### What was estimated

- Quick estimate: ~60 — full sandwich ~400, three bites of a corner ≈ 1/6 to 1/8 ≈ 50–67.
- Council verdict (Judge ruling): ~60 (range ~40–70), ~3P/4C/4F. Full sandwich ~380–400 (pack-consistent build ~382: honey wheat 70/slice, deli ham 30/oz × 2 oz, cheddar 80/slice, butter 102/Tbsp); fraction ~1/6 (range 1/8–1/5). Three independent routes converge (volume ~60, build 382 ÷ 6 ≈ 64, published ~400 ÷ 6 ≈ 67).

### Process note

- Judge SPAWNED — gate met (Dimensions low confidence; bite fraction unresolved; >2 open NEED lines). All three seats picked Option B, so there is no disagreement on the ruling — only on confidence (LOW vs MEDIUM) and whether the heavy UMD 473-cal build makes Option C plausible. The Judge weighed the evidence above assertion: the pack supports B as central and contradicts C as the central case. Round 2 did real work (see Record #31).

### Logged

- MyFitnessPal logging: LOGGED AND VERIFIED Nov 26, 15:14-15:17 EST (device browser, fresh reload readback). Custom entry "Generic - Grilled Ham & Cheese Sandwich Bites, Honey Wheat (Nov 26)" at 60 cal. Lunch 320, Nov 26 day 754 of 2,160, 1,406 remaining — exact match. Record #31 updated.

### Post-logging validation

- Add-on 0% vs the quick estimate — NO material-error flags. Full lunch 320 vs 320 — 0%. Even at the range ends, the meal-level difference is 4.7–6.3%, below the 10% meal threshold.

### Lessons from this case

- A bite-count portion with no published value is a custom-entry job, not a database-entry job: the cleanest logging route is a custom entry at the ruled value, not a whole-sandwich entry at a guessed fraction.
- When a seat's rebuttal cites a build from the evidence pack, check whether the pack actually contains that build before accepting the rebuttal — the round-2 buttered build-up rebuttal was partly misaimed (the 154-cal build is in the pack as a USDA-derived American-cheese build-up, no ham), though the conclusion stood.

### Reference values established by this case

- Grilled ham and cheese sandwich, honey wheat: full sandwich ~380–400 cal (pack-consistent build ~382: 2 slices honey wheat 70 each, 2 oz deli ham 60, 1 slice cheddar 80, 1 Tbsp butter 102). Three corner bites ≈ 1/6 of the sandwich ≈ 60 cal. All in saved-foods.

### Variance record

- Record #31 in `references/estimate-variance.md`: add-on 0% final vs quick estimate (60 vs ~60), NO material flags; full lunch 320 vs 320, 0%. Open: Julia's bread brand/slice weight (70 vs 120 cal/slice), ham and cheese counts, butter amount actually absorbed, actual bite size/fraction.

## Case 28 — Nov 26 dinner, Thanksgiving plate (ham, potatoes, casserole, fruit salad, olives, cider sips)

- Quick estimate ~1,100; council-ruled ~870 (range ~735-1,020), confidence MEDIUM, no Judge (seats converged round 2, centrals 862-882). Meal -20.9% vs the quick estimate, MATERIAL — driven entirely by Pete's mid-council casserole correction (photo-sized ~500 → Pete-ruled ~300).
- Lessons:
  - Pete's stated serving figure is ground truth even when it contradicts his own earlier fraction: he first said 1/24 of the batch (~202 cal), then revised to "Maybe 300cal" (~1/16, ~132 g). Rule on the latest figure and record both numbers with the implied fraction.
  - A leftover dish from a ruled batch reuses the batch density — do not re-derive the recipe; the only open question is the serving weight/fraction, which Pete's word settles.
  - A drink reported as "a couple sips" is ruled at the sips, never the glass — even when the glass is half full. State the glass contents for context and rule the consumed volume.
  - A shared table bowl (olives) needs a stated assumed count with the per-unit lever (5 olives = +/-20 cal) so a one-line correction fixes it.
  - The council's own check: seats conceded across routes in round 2 (ham weight, potato volume) — real cross-examination moved centrals 852/902/907 to 867/862/882.
- Values: ham ~160 (~115-120 g), mashed potatoes ~205 (~0.85 cup, USDA FDC 168555, no extra butter), casserole ~300 (Pete-ruled, 1/16 of the Nov 25 batch), fruit salad ~125 (~150-180 g), olives ~60 (15 assumed), cider sips ~22 (~1.5 fl oz). Dinner ~870, ~30P/77C/49F. Day 1,714 of 2,160, 446 remaining.
- All in saved-foods: casserole batch density 2.27 cal/g (regular mayo) / 1.44 cal/g (light); Pete's serving ~300 cal ≈ 1/16 of the batch ≈ 132 g; cider sips ~15 cal/fl oz; olives ~4 cal each.
- Status: logged/verified Nov 26, 2026. Dinner logged 866 vs ruled 870 (-4 cal, entry rounding only). Day total 1,710 of 2,160, 450 remaining.
- CORRECTION (Pete, same evening): olives 15 assumed → 30-40 actual, corrected to 35 = 140 cal (+80, +133%); cider sips 1.5 fl oz → full glass 6-7 oz, corrected to 6.5 fl oz = 93 cal (+72, +343%). Corrected dinner 1,018, corrected day 1,862 of 2,160, 298 remaining. Verified by diary readback.

## Case 29 — Nov 26 evening snack, fruit cobbler (medium bowl) + 3 Hershey's Kisses

- Quick estimate ~420; Judge-ruled ~467 (range 417-517), confidence LOW, Judge spawned (Dimensions low both rounds, bowl volume unestablished, >2 NEED lines). Snack +11.2% vs the quick estimate, marginally MATERIAL at meal level; cobbler +14.3% not material at item level; Kisses -4.3% not material.
- Lessons:
  - A text-only "medium bowl" is a volume judgement, not a measurement — the ruling must state the assumed cups/grams (here ~3/4 cup / ~160-190 g) with the levers that would move it (~125 g → ~357 total; ~217-250 g → ~570-650 total) so Pete's one-line correction fixes it.
  - Density and volume errors can cancel: the quick estimate overstated volume (1-1.5 cups) and understated density (~300 cal/cup, below every source) and still landed close. Check both, not just the total.
  - A reference value from a prior meal (Nov 25 berry cobbler ~300/serving) is a check, not a copy — and a weight the seats "remember" from that meal (125 g) must be verified against the pack before it is used as an anchor; here it was only the FNDDS generic measure, not the Nov 25 serving weight.
  - Label values beat aggregators for packaged candy: Kisses official label 200 cal/9 pieces vs aggregator 220-230; a photographed "160 cal/9 pieces" package is a smaller-piece variant, not a contradiction to average in.
- Values: cobbler ~400 (~3/4 cup, ~160-190 g, FNDDS 217-237 cal/100 g, fruit unknown), Kisses ~67 (3 × ~22.2, label). Snack ~467, ~4-6P/62-77C/18-21F. Day 2,329 of 2,160, 169 over.
- All in saved-foods: fruit cobbler FNDDS densities by fruit (apple 217, berry 231, cherry 237, peach 217 cal/100 g); Hershey's Kisses label 200 cal/9 pieces (41 g).
- Status: logged/verified Nov 26, 2026. Snacks 557, day total 2,329 of 2,160, -169 — exact match. Cobbler first logged via Kroger Apple Fruit Cobbler entry (227 cal/100 g) at 176 g = 400 cal; fruit type unconfirmed, density in range.
- CORRECTION (Pete, same evening): cobbler was berry. Entry swapped to a berry cobbler database entry at 175 g = 404 cal (~231 cal/100 g). Snacks 561, day total 2,333 of 2,160, -173. Delta +4 cal, immaterial — identity correction only.

## Case 30 — Nov 27 lunch, grilled ham & cheese on honey wheat + cheesy broccoli casserole + fruit salad

- Quick estimate ~960; council-ruled ~890 (range ~870-920), confidence MEDIUM, no Judge (seats converged round 2, centrals 890/890/900). Meal -7.3% vs the quick estimate, NOT material — but all three items were individually material: sandwich +15.8% (build correction), casserole -33.3% (Pete's correction), fruit salad +19.2% (heavier bowl, banana density).
- Lessons:
  - Item-level material flags can cancel at meal level — check the items, not just the meal (same lesson as Case 22).
  - A sandwich build is decided by the cheese count: the Nov 26 build (1 cheddar) was ~382; Pete's Nov 27 build (2 cheddar, thin ham) is ~440. Never carry a prior build forward without confirming the slices.
  - A leftover dish from a DIFFERENT batch does not inherit the old batch's density: Pete said this casserole isn't the one from Nov 25, so the 2.27 cal/g density is illustrative only. Rule on Pete's stated figure (~300) and flag the recipe as unconfirmed.
  - Pete's stated serving figure is ground truth even when it revises his own fraction: 1/24 (~202 cal if the old recipe applied) → "might be closer to 300" — rule on the latest figure, record both.
  - Round 2 arithmetic matters: one seat's headline (~180) did not match its own component sum (~149-159) and was corrected by cross-examination; the fruit salad settled at ~155.
- Values: sandwich ~440 (20P/27C/28F), casserole ~300 (Pete-ruled, different batch), fruit salad ~155 (~190-195 g, white pieces ruled marshmallows). Lunch ~890, ~27P/77C/56F. Day 890 of 2,160, 1,270 remaining.
- All in saved-foods: grilled ham & cheese build (Nov 27): 2 thin ham slices, 2 Member's Mark cheddar, 2 honey wheat, 1 Tbsp butter ≈ 440 cal; Nov 27 casserole is a DIFFERENT batch from Nov 25 — do not apply the Nov 25 density as fact; fruit salad with banana + marshmallows ~155 per ~190 g bowl.
- Status: logged/verified Nov 27, 2026. Lunch logged 895 (items sum to 895; the council's '~890' was rounded), day total 895 of 2,160, 1,265 remaining.

## Case 31 — Nov 27 dinner, white rice + turkey edamame coleslaw Asian dish + yum yum sauce

- Quick estimate ~550; Judge-ruled ~855 (range ~640-1,050), confidence LOW, Judge spawned (all three seats low, >2 NEED lines). Meal +55.5% vs the quick estimate, MATERIAL — driven entirely by the yum yum sauce (+240 cal, +240%).
- Lessons:
  - The brief's sauce rate was the error, not the photo: yum yum sauce is ~85 cal/Tbsp (Terry Ho's Original label 170 per 2 Tbsp), not ~25-30. A mayo-based drizzle sauce is never 25 cal/Tbsp — check the label before pricing any creamy sauce. The research phase caught it; all three seats priced from the pack rate.
  - A generous visible drizzle is 4 Tbsp, not 1-2: sauce volume from a photo is the load-bearing estimate on a sauced dish, and the range (255-425) is wide because the brand and Tbsp are both unconfirmed.
  - Hidden food is a real range driver: the rice bed under the mound is mostly hidden (ruled 0.85 cup, range 103-205 cal); a seat that inferred a 0.5-inch hidden bed conceded it in round 2.
  - Pod arithmetic: 8-10 edamame pods is ~16-20 g shelled, not 39 g — one seat's overstatement was corrected by cross-examination (pod math: ~2 g beans per pod).
  - Round 2 movement was real: Photo Comparator 835 → 819 (edamame), Portions 876 → 855 (rice), Dimensions 827 → 855 (mound volume + pods); the Judge ruled 855, the two-seat value.
- Values: rice ~174 (0.85 cup), turkey edamame coleslaw mixture ~341 (turkey 135 g cooked ~274, edamame ~22 g shelled ~27, cabbage/carrots ~40), yum yum sauce ~340 (4 Tbsp at ~85 cal/Tbsp). Dinner ~855, ~45P/54C/52F. Day 1,750 of 2,160, 410 remaining.
- All in saved-foods: yum yum sauce ~85 cal/Tbsp (Terry Ho's Original 170 per 2 Tbsp; homemade 80-103; Reduced Calorie ~45 — only if Pete confirms that bottle); ground turkey cooked generic 203 cal/100 g (93% lean ~213, 85% lean ~258 per 100 g — verify before using a lean-specific rate); shelled edamame 121 cal/100 g (~2 g beans per pod); white rice 130 cal/100 g (~205 cal/cup).
- Status: logged/verified Nov 27, 2026. Dinner logged 856 (USDA rice entry rounds to 175, not 174 — 1 cal rounding), day total 1,751 of 2,160, 409 remaining. Measure-and-verify council pending; correct if it changes the ruling.
- SAUCE CORRECTION (Pete, Nov 28, 2026): his yum yum is 60 cal/Tbsp — sauce 240, dish 643, dinner 807, Nov 27 day 2,000 of 2,160, 160 remaining. The 85 cal/Tbsp rate was the Terry Ho's Original label, not Pete's bottle. The 4.0 Tbsp amount stands; only the rate changed. Corrected and logged/verified via Chrome extension (18:01-18:32 EST).

## Case 32 — Nov 27 dinner MEASURE AND VERIFY (verification council)

- First council ~855 (LOW, Judge); verification council ~907 (LOW, Judge) — +52 / +6.1%, NOT material at meal level, no item material. The first ruling stands within materiality, but the verified central value is 52 higher: rice -10, mixture +22, sauce confirmed exactly, cooking oil +40 as a new line inside the dish entry.
- Lessons:
  - A shared double-count can look like independent confirmation: all three seats agreed 5.0 Tbsp of sauce in round 1 by counting the same continuous drizzle twice (top-centre pool + right ribbon are one drizzle). Cross-examination, not agreement, is what catches it — round 2 corrected it to 4.0 Tbsp.
  - Measure with a stated method: drizzle count, plate scale (visible patch + hidden bed), mound volume (half-ellipsoid minus rice bed), pod count. Each item's verified number carries its method, so a correction from Pete lands on the right line.
  - A verification pass is worth it on a LOW-confidence ruling with a load-bearing sauce: the sauce was the entire reason the meal was +55% vs the quick estimate, and verifying it at exactly 4.0 Tbsp (not 3.0, not 5.0) settles the biggest swing.
  - Cooking oil is a real line on a stir-fry: the first council counted none; verification added 1 tsp retained (~40 cal, range 0-80) inside the dish entry. Ask about oil on sauteed/stir-fried dishes.
- Values: verified dinner ~907, ~47P/55C/55F (rice 164 at 0.80 cup; dish 743 = mixture 363 + sauce 340 + oil 40). Day 1,802 of 2,160, 358 remaining.
- All in saved-foods: verification methods for sauced dishes (drizzle count with continuity check — a pool and a ribbon can be one drizzle); mound volume = half-ellipsoid minus the rice bed underneath; cooking oil on stir-fry ~1 tsp retained per serving as a default assumption (range 0-2 tsp).
- Status: verification complete; MFP correction logged/verified Nov 27, 2026. Dinner 907, day 1,802 of 2,160, 358 remaining — SUPERSEDED by the sauce-rate correction below.
- SAUCE CORRECTION (Pete, Nov 28, 2026): his yum yum is 60 cal/Tbsp — sauce 240, dish 643, dinner 807, Nov 27 day 2,000 of 2,160, 160 remaining. The cross-examination that settled 4.0 Tbsp stands; the rate it was priced at was the wrong bottle's label. Corrected and logged/verified via Chrome extension (18:01-18:32 EST).

## Case 33 — Nov 27 snack, Pioneer Coffee House mocha (lookup, not a photo estimate)

- Quick estimate 160 (Pete's homemade mocha value); ruled ~310 (range ~290-330), confidence LOW. +93.8% vs the quick estimate, MATERIAL on both tests — the error was using the homemade value for a shop drink, not a portion error.
- Lessons:
  - A coffee-shop mocha is not Pete's homemade mocha: his is 160 (2/3 cup 2% milk, 1 pump sauce, 2 shots); a medium (16 oz) shop mocha is ~310 without whip, ~370 with. When Pete names a shop, look the drink up — do not default to the saved homemade value. Pete caught this one himself ("No, look up pioneer coffee house mocha").
  - When the shop publishes no nutrition (Pioneer: none on their site, ordering page, or aggregators), price from published standard recipes and state the basis: 370 with whip (Starbucks official) minus ~80 whip plus ~20 whole-milk adjustment ≈ 310. An independent shop's published medium hot mocha at 310 corroborates the central value.
  - Hold the logging when the value is challenged: the browser task was stopped mid-form before saving, so no wrong entry ever hit the diary — correcting an unlogged value is free, correcting a logged one costs a delete-and-re-add.
  - Size and whip are the load-bearing facts on a shop drink: medium vs small swings ~80 cal, whip swings ~80 cal. Ask both before logging when the shop publishes nothing.
- Values: Pioneer mocha, 12 oz hot, no whip, ~250 cal (~11P/32C/12F, sugar ~25g). The 16 oz / 310 figure was corrected to 12 oz / 250 on Pete's word before the readback (the 310 version was never saved). Day 2,100 of 2,160, 60 remaining — the chat agent's 2,110 / 50 was an arithmetic slip (1,850 + 250 = 2,100); the diary readback is 2,100 / 60.
- All in saved-foods: Pioneer Coffee House mocha, 12 oz hot, no whip ≈ 250 cal (Pete, Nov 27, 2026); standard 12 oz shop mocha 290 with 2% milk + whip (Starbucks official), ~230 without whip; standard 16 oz shop mocha 370 with 2% milk + whip, ~290 without whip, iced ~350/270; whole milk adds ~20 cal vs 2% at these sizes; Pioneer publishes no nutrition — always price from standard recipes and flag it. Pete's "medium" for this drink meant a 12 oz cup — do not assume a shop's size names match Starbucks (12 oz = Tall/small there).
- Status: logged/verified Nov 27, 2026. Snacks 298, day 2,100 of 2,160, 60 remaining — SUPERSEDED by the Nov 28 sauce-rate correction (Pete's yum yum is 60 cal/Tbsp, not 85): Nov 27 day is 2,000 of 2,160, 160 remaining. Nov 27 is FINAL at 2,000.

## Case 34 — Nov 28 breakfast, sugar-free mocha (text report, no photo)

- Quick estimate ~100; Judge-ruled ~98 (range 87-137), confidence MEDIUM (with the caveat in Record #38: three open NEED lines remain, so LOW by the NEED-count test — the value is unaffected, seats converged 98-100). Delta vs quick estimate -2%, NOT material. Delta vs the 160 usual-mocha value -62 / -39%, MATERIAL — do not log at 160.
- Lessons:
  - A pump is not a pump: a SAUCE pump dispenses 0.5 fl oz (1 Tbsp) but a SYRUP pump dispenses 1/4 fl oz. The brief's "1 pump = 1 Tbsp" only holds for sauce pumps — when the product type (sauce vs syrup) is unknown, the pump volume is unknown too.
  - No like-for-like swap exists for every brand: Ghirardelli makes no sugar-free chocolate sauce, so the "same build, sugar-free sauce" assumption cannot be priced with a Ghirardelli sugar-free rate. The central value must come from an actual sugar-free product (DaVinci sauce midpoint here), not from scaling the regular rate.
  - A label value is only the central value if the brand is established: Hershey's Zero Sugar at 5 cal/Tbsp is undisputed but was correctly rejected as the central — nothing ties Pete's drink to Hershey's. The range (87-137) carries the brand uncertainty instead.
  - Judge-brief hygiene: when summarizing rounds for a Judge, carry the NEED lines forward — a Judge that reports "OPEN NEEDS: none" on a record with three open NEEDs misstates confidence. Record the discrepancy in the log when it happens.
- Values: sugar-free mocha (homemade assumption) ~98 cal (milk 2/3 cup 2% ~81, espresso double ~5-6, SF chocolate sauce 1 Tbsp ~11). Day 98 of 2,160, 2,062 remaining.
- All in saved-foods: sugar-free mocha (homemade, Pete's usual build with SF sauce) ~98 cal; DaVinci Gourmet sugar-free chocolate sauce 15-30 cal per 2 Tbsp (7.5-15 cal/Tbsp, midpoint ~11/Tbsp); Hershey's Zero Sugar syrup 5 cal/Tbsp; Smucker's sugar-free 50 cal/Tbsp; Torani/DaVinci sugar-free syrups ~0 cal; sauce pumps 0.5 fl oz vs syrup pumps 0.25 fl oz; Ghirardelli makes no sugar-free chocolate sauce.
- Status: logged/verified Nov 28, 2026. Breakfast 98, day 98 of 2,160, 2,062 remaining.

## Case 35 — Nov 28 lunch, small banana + 4 pc spicy crab roll (photo)

- Quick estimate ~275; Judge-ruled 280 (range 250-310), confidence LOW. Delta +5 / +1.8%, NOT material. Seats converged round 2 (275-285) but the Judge correctly applied LOW on >2 shared open NEED lines — convergence of centrals does not erase load-bearing unknowns (vendor label, weighed weight, mayo accounting).
- Lessons:
  - A visible drizzle justifies a high rate, it is not an addition on top of it: Dimensions' round-1 error was adding ~28-34 kcal/tsp of mayo on top of the EatBetter rate that already includes spicy mayo. When the published analogue already contains the component, the drizzle is evidence FOR the rate, not an extra line.
  - Density is a sanity check on vendor labels: a roll with seasoned rice (140-161 kcal/100 g floor), visible avocado, and mayo cannot plausibly sit at 106 kcal/100 g (Moji) — the label is either a different product or a different density. Reject the lean grocery entry when the photo contradicts it.
  - Piece weight is the load-bearing fact for sushi: 22 g/piece (EatBetter) vs 28.4 g/piece (Fusia direct) vs 25-32 g/piece (Dimensions' measure) swings the 4-piece total by ~50 cal. A weighed weight or a vendor label settles it; without either, the range (160-210) carries the uncertainty.
  - Judge-brief hygiene, done right this time: the Judge brief carried the NEED lines in full, so the Judge's LOW is an honest rubric application — contrast Case 34, where the summarized brief dropped them and the Judge overstated confidence.
- Values: small banana (101 g) 90 cal; spicy crab roll 4 pc ~185 cal (~46/piece, ~25 g/piece, EatBetter spicy California roll 183 kcal/100 g); wasabi dab ~5 cal. Lunch 280, day 378 of 2,160, 1,782 remaining.
- All in saved-foods: spicy crab roll 4 pc ~185 cal (~46/piece) — do NOT use a lean grocery entry (e.g. Moji 22.5 cal/piece); small banana 101 g = 90 cal (USDA FDC 173944); wasabi dab ~5 cal.
- Status: logged/verified Nov 28, 2026. Lunch 280, day 378 of 2,160, 1,782 remaining.

## Case 36 — Nov 28 snack, Fairlife Nutrition Plan chocolate shake (label photo)

- Quick estimate 150; ruled 150, tag `tracked`, confidence HIGH. Delta 0, NOT material. No Judge — seats converged 150/150/150, gate not met.
- Lessons:
  - The label serving size is the ruling: fairlife.com declares 1 bottle = 1 serving (340 mL), and the photo's front label matches the published label exactly. A packaged item with a matching label is a `tracked` value, not an estimate — no portion derivation, no scaling.
  - Log the label value, not the Atwater sum: 30x4 + 4x4 + 2.5x9 = 158.5 cal vs the 150 label (+5.7%) is label rounding, below the material-error threshold. Recomputing calories from macros does not correct a label.
  - Variant discipline matters for protein shakes: Core Power (26g, 14 oz, 170 cal) and Core Power Elite (42g, 14 oz, 230 cal) are different products from Nutrition Plan (30g, 11.5 oz, 150 cal). The photo's 30g / 11.5 fl oz / "Nutrition Plan" line rules both out. Reseller titles conflating the lines are naming errors, not products.
  - A 2022 label difference (0.5 g fat = 4.5 cal) is not a reformulation signal: nothing cited approaches the >100 cal / >15% threshold. Do not chase vintage differences on a label-verified item.
  - One honest gap: the back panel on Pete's bottle is unverified (the one shared open NEED) — it touches only minor macros beyond the front label, so HIGH confidence stands on the material values (150 cal, 30 g protein, 2 g sugar, 11.5 fl oz) printed on the bottle itself.
- Values: Fairlife Nutrition Plan chocolate, 1 bottle (11.5 fl oz / 340 mL) = 150 cal, 30P/4C/2.5F. Day 528 of 2,160, 1,632 remaining.
- All in saved-foods: Fairlife Nutrition Plan chocolate, 11.5 fl oz bottle = 150 cal, 30P/4C/2.5F (fat 2.5 g, sat 1.5 g; cholesterol 25 mg; sodium 230 mg; carbs 4 g, fiber 1 g, sugars 2 g, added sugars 0 g; vitamin D 5 mcg, calcium 730 mg, iron 1.9 mg, potassium 460 mg). Do NOT use a stale pre-2024 entry (10 mg cholesterol or maltodextrin), a Core Power / Elite entry, or a 14 fl oz entry.
- Status: logged/verified Nov 28, 2026. Snacks 240 (Fairlife 150 + Oikos Cherry 90), day 618 of 2,160, 1,542 remaining.

## Case 37 — Nov 28 afternoon snack, usual mocha + squirt of canned whipped cream (text report)

- Quick estimate ~175; Judge-ruled ~175 (range 167-190), confidence LOW. Delta 0, NOT material. The mocha (160) is settled and was not re-derived; only the squirt (~15) was new.
- Lessons:
  - A "squirt" is not a unit: no manufacturer, FDA, or USDA source defines a squirt in grams or Tbsp. The 2-Tbsp central rests on an editorial assertion, not a measurement — and the Judge correctly ruled an editorial cannot set a floor (the 167 cal lower bound stands). When the portion unit is undefined, the range carries the uncertainty and the central value says so.
  - The material-error flag is judged on the SNACK TOTAL, not the component in isolation: 175→190 is +8.6% (no flag), but the same 15→30 swing as a standalone item is +100% (would flag). State which level the flag applies to.
  - Check the tail's arithmetic, not just its source: the anecdotal 33 g / 75 cal "modest puff" implies ~2.27 cal/g, inconsistent with the label's 3.0 cal/g (which would give ~99 cal at 33 g). A tail figure that contradicts the label rate on its own arithmetic is weaker than it looks.
  - A weighed squirt settles it: one dispense onto a kitchen scale (tare, dispense as usual, record grams) plus the brand/variant is the cheap check — recommend it rather than debating the editorial.
- Values: usual mocha 160 cal (settled); canned whipped cream one squirt ~15 cal (Reddi-wip Original 15 cal per 2 Tbsp / 5 g; range 7-30; generous-squirt tail 60-75). Snack ~175, day 793 of 2,160, 1,367 remaining.
- All in saved-foods: canned whipped cream (Reddi-wip Original and equivalents) 15 cal per 2 Tbsp (5 g), 1 g fat / 1 g carbs / 1 g sugars; a "squirt" is ~2 Tbsp / 5 g by editorial convention only — unmeasured; Fat Free -10 cal and Non-Dairy -5 cal at 2 Tbsp. Pete's usual mocha + one squirt ≈ 175 cal.
- Status: logged/verified Nov 28, 2026. Snacks 415, day 793 of 2,160, 1,367 remaining.
- CORRECTION (Pete, Nov 28, 2026): his squirt is 2-3x the ruled 2 Tbsp — corrected to ~38 cal (5 Tbsp, range 30-45), snack ~198, day 816 of 2,160, 1,344 remaining. Correction logged/verified via Chrome extension (15:39 EST). Lesson: an editorial "typical" portion is not Pete's portion — when the unit is undefined ("a squirt"), his own multiplier beats the editorial central.

## Case 38 — Nov 28 dinner, turkey slaw Asian dish, no rice (photo)

- Quick estimate ~743 (yesterday's dish without rice); ruled ~755 (range ~640-920), confidence LOW (coordinator's NEED-count call, no Judge — seats converged 743-755, all medium). Delta +12 / +1.6%, NOT material.
- Lessons:
  - A leftover serving is measured fresh, not copied: tonight's photo-measured mixture (~375) is slightly larger than yesterday's verified 363, and the dish gets a NEW custom food — the Nov 27 dated entry (743 cal) must not be reused for a different serving, even when the dish is the same.
  - Count a continuous drizzle once: tonight's photo shows one continuous pour, and all three seats agreed to count it once — the Nov 27 round-1 error (pool + ribbon counted as two drizzles, 5.0 Tbsp) was not repeated. Continuity is checked, not assumed.
  - No Judge does not mean no confidence call: when seats converge but the verdict rests on 4+ shared open NEED lines (sauce variant, turkey leanness, same-batch oil), the coordinator applies the NEED-count test and rules LOW honestly. Convergence of centrals does not erase load-bearing unknowns.
  - The range top is the honest flag: +165 cal / +22% at the top of the range would cross the meal threshold, driven by sauce variant, turkey leanness, and oil — the central value is robust, but the levers that would move it are named and priced (Reduced Calorie sauce → ~595; 85% lean turkey → +82).
- Values: turkey/slaw/edamame mixture ~375 (turkey ~145 g = 294, slaw ~170 g = 51, edamame ~25 g = 30); yum yum sauce 4.0 Tbsp = 340; cooking oil 1 tsp retained = 40; rice 0. Dinner ~755, day 1,571 of 2,160, 589 remaining.
- All in saved-foods: turkey slaw Asian dish (Nov 28 serving, no rice) ~755 cal — do NOT reuse the Nov 27 custom food (743 cal) for it; yum yum sauce 4.0 Tbsp = 340 cal confirmed again tonight (one continuous drizzle, counted once).
- CORRECTION (Pete, Nov 28, 2026): his yum yum is 60 cal/Tbsp — sauce 240, dinner 655, day 1,471 of 2,160, 689 remaining. The council's 85 cal/Tbsp rate was the Terry Ho's Original label, not Pete's bottle. A label rate is only the central value if the brand is established — the same lesson as Case 34 (Hershey's Zero Sugar rejected as central because the brand was unconfirmed). Lesson: Pete's sauce rate is a fact he states, not a label to look up; when he names the rate, it supersedes any researched label.
- Status: logged/verified Nov 28, 2026 (Chrome extension). Custom food "Turkey Edamame Coleslaw with Yum Yum Sauce (Nov 28)" at 655 cal.

## Case 39 — Nov 28 dessert, white/vanilla layer cake slice (photo)

- Quick estimate ~280; ruled ~400 (range ~340-470), confidence LOW (coordinator's NEED-count call, no Judge — seats converged 390-400, all medium). Delta +120 / +42.9%, MATERIAL on both tests.
- Lessons:
  - A fraction needs the right denominator: Pete's 2/3 "small slice" rule was applied, but the quick estimate's full-slice denominator (~420) was wrong — the pack's full 2-layer slice is 530-628 cal. 2/3 of the wrong full slice is still wrong; check the full-slice value against the pack before applying the fraction.
  - A contested label with an agreed number is still a ruling: Dimensions called it a full 1/12 wedge, the other two a 2/3 slice — but all three agreed the wedge is ~110 g and ~400 cal. When the weight converges, the fraction label is a naming dispute, not a calorie dispute; record both readings and rule on the weight.
  - Arc-angle geometry is a real measurement: a ~28-30° arc and ~2.4 in outer width match a standard 30° 1/12 slice of a 9-inch cake — use the geometry, not the "looks small" impression.
  - No Judge does not mean no confidence call (same as Case 38): when seats converge but the verdict rests on 3+ shared open NEED lines (slice weight, cake diameter/slice count, homemade vs bakery), the coordinator applies the NEED-count test and rules LOW honestly.
- Values: white/vanilla layer cake slice with white frosting ~400 cal at ~110 g (USDA FNDDS 359 kcal/100 g, FDC 2707891); full-slice value ~530-628 (~580 midpoint). Dessert ~400, day 2,066 of 2,160, 94 remaining.
- All in saved-foods: white/vanilla layer cake with white frosting ~359 cal/100 g (USDA FNDDS FDC 2707891, bakery); full 2-layer slice 150 g = 530 cal (FDC 2707892) to 175 g = 628 cal; branded white-cake range 342-467/100 g. Do NOT reuse the Nov 24 Meijer cookies-and-cream custom food (410 cal) — different product.
- Status: logged/verified Nov 28, 2026 (Chrome extension, 20:01-20:28 EST). Custom food "White Vanilla Layer Cake with White Frosting (Nov 28)" at 400 cal. Snacks 1,033, day 2,066 of 2,160, 94 remaining.

## Case 40 — Nov 29 lunch, half steak-fries meal + half TCF chocolate mousse cheesecake + two poke bites (text)

- Quick estimate ~1,100; Judge-ruled ~1,250 (range 1,050-1,465), confidence LOW, Judge spawned. Delta +150 / +13.6%, MATERIAL at meal level.
- Lessons:
  - The restaurant slice is the value: TCF publishes its cheesecake nutrition (Chocolate Mousse Cheesecake 1,220 cal/slice, Summer 2026 guide) — half is 610, not the ~555 the quick estimate assumed from a ~1,110 full slice. A named restaurant's published value beats a remembered one; verify the slice before pricing a half.
  - The retail product is not the restaurant product: the TCF retail frozen slice (480 cal/127 g) is a different, smaller product — never price a restaurant slice from the grocery version.
  - An unnamed restaurant stays generic: lunch was very likely all at TCF (cheesecake + poke bowl both on the TCF menu), but the steak meal's restaurant was not named, so the council ruled the generic mid-case (~580) with the TCF plate (765) as the upper bound. A likely inference is not a fact — ask the one question that settles it (~360 cal swing) instead of assuming.
  - A "half meal" needs the full meal's build: the steak half's range (403-765) is driven by cut, cooked weight, fries weight, and butter — a half of an unknown full meal is a wide range; state the mid-case build (8 oz cooked steak + ~175 g fries + 1 Tbsp butter) so a correction lands on the right leg.
  - Two bites are a weight judgment: 30-50 g at ~130-165 cal/100 g → ~60 cal (range 40-90); a full-bowl calorie figure (TCF poke 830) does not yield a per-bite value without a bowl weight.
- Values: half TCF chocolate mousse cheesecake 610 (47F/42.5C/6.5P, sugars 34.5 g); half steak-fries meal ~580 (range 403-765); two poke bites ~60 (range 40-90). Lunch ~1,250, day 1,250 of 2,160, 910 remaining. If the steak meal was TCF Steak Frites: steak half 765, lunch ~1,435, day ~1,435.
- All in saved-foods: TCF Chocolate Mousse Cheesecake 1,220 cal per restaurant slice (94F/85C/13P, Summer 2026 guide); TCF Steak Frites full plate 1,530 cal; TCF Ahi Tuna Poke with Rice full bowl 830 cal (no bowl weight published).
- CORRECTION (Pete, Nov 29, 2026): the steak meal was the TCF Steak Frites — half = 765 (official plate 1,530), not the generic 580. Lunch 1,250 → 1,435, day 1,435 of 2,160, 725 remaining. Corrected and verified in MFP 16:53-16:58 EST.
- Status: logged/verified with correction, Nov 29, 2026.

## Case 41 — Nov 29 dinner, half cheesy broccoli casserole + half turkey slaw dish (text)

- Quick estimate ~530; ruled ~475 (range 447-503), confidence MEDIUM, no Judge (seats converged, all medium). Delta -55 / -10.4%, MATERIAL at meal level (just over the threshold), driven entirely by the casserole leg (150 vs 200, -25%).
- Lessons:
  - A voice-to-text garble is an identity question, not a new dish: "black broccoli casserole" matched no real dish (5 searches), and Pete confirmed it was the regular cheesy broccoli casserole. Ask the one-line identity question before ruling a dish that has no prior record — the council's research pack cannot settle a garble.
  - A "half serving" halves the serving, not the batch: tonight's casserole half is half of the regular ~300-cal serving (~66 g, ~150 cal), not half of a 220 g / 500-cal serving. State which serving is being halved; the Nov 25 151-cal serving and the Nov 26/27 ~300-cal servings are different denominators (dinner ~400 vs ~475).
  - Settled servings agree, so they halve cleanly: the Nov 27 (643) and Nov 28 (655) slaw servings agree within 12 cal, so the half (~325) is stable without re-deriving the recipe. The casserole is the swing leg (mayo density + unweighed grams), not the slaw.
  - A density swap is not a weight-fixed swap: light mayo at 1.44 cal/g on a fixed 66 g gives ~95 cal, but the brief's serving definition (half of a ~300-cal serving) at light-mayo density implies ~104 g, not 66 g — swapping density without re-solving the weight is an arithmetic error, caught in round 2.
  - Record gap (F8): no dedicated turkey-slaw dish entry exists in saved-foods.md — the 655/643 totals rest on the brief/council record alone. Add the dish entry so the next half-serving ruling has a saved reference.
- Values: half turkey slaw ~325 (mixture ~182-188 + yum yum 2.0 Tbsp x 60 = 120 + oil ~20); half cheesy broccoli casserole ~150 (~66 g at 2.27 cal/g, ~2.7P/4.8C/13.8F). Dinner ~475, day 1,910 of 2,160, 250 remaining.
- All in saved-foods: turkey edamame coleslaw with yum yum sauce, full serving — Nov 27 643 cal (mixture 363 + sauce 240 + oil 40, with rice on the side), Nov 28 655 cal (mixture 375 + sauce 240 + oil 40, no rice); half serving ~325 cal (mixture ~185 + sauce 120 + oil 20).
- Status: logged/verified Nov 29, 2026 (device browser, 20:34-20:39 EST). Dinner 475, day 1,910 of 2,160, 250 remaining. Nov 29 is FINAL at 1,910.

## Case 42 — Nov 30 lunch, two ham steak slices with Horsey Sauce + full serving broccoli casserole (photo + text)

- Quick estimate ~780; Judge-ruled ~680 (range 620-780), confidence LOW, Judge spawned. Delta -100 / -12.8%, MATERIAL at meal level.
- Lessons:
  - Ask the sauce question before ruling: the pale drizzle was horsey sauce (Pete, Nov 30, 2026) — neither mayo (~90/Tbsp) nor yum yum (60/Tbsp). A pale creamy drizzle has three plausible identities within 30 cal/Tbsp of each other; the photo alone cannot settle it, and the wrong identity swings the leg by ~60 cal at 2 Tbsp. Pete's one-word answer settled it.
  - A label slice beats a generic rate: the Smithfield Thick Cut label (130 cal per 114 g slice) gives two slices at 260, while the generic 145 cal/100 g compilation gave ~330 — the quick estimate's ham leg was the error. When a sliced product has a per-slice label, rule on the slice, not the per-100-g compilation.
  - Do not stack maximums: Photo Comparator's 800-cal upper end (120 g/slice at 145 cal/100 g) and Dimensions' 195-cal floor (smallest weight + leanest rate) were both rejected by the Judge as double-counting in opposite directions. A range's ends each need their own photo basis.
  - The casserole is the stable leg: the ~300-cal full serving held exactly (Nov 26 ruling reused, not re-derived); the mayo question (~110 cal swing to ~190 light) is the remaining lever, still unconfirmed.
- Values: ham two slices 260 (38 g protein; Smithfield Thick Cut 130 cal/114 g slice); Arby's Horsey Sauce 60 cal/Tbsp (16 g; retail bottle + Arby's Sept 2026 guide + Open Food Facts agree) — ~2 Tbsp = 120 cal (range 90-150); casserole full serving 300 (~132 g at 2.27 cal/g). Lunch ~680, day 840 of 2,160, 1,320 remaining.
- All in saved-foods: Arby's Horsey Sauce 60 cal per 1 Tbsp (16 g); Smithfield Thick Cut ham steak 130 cal per 114 g slice (19P); ham steak generic compilation 145 cal/100 g is the weaker figure — prefer the label slice.
- RE-RULE: ham is boneless slices, 3/16" thick (Pete, Nov 30, 2026) — re-ruled ~200 cal (~175 g total, ~112 cal/100 g, ~32P/3C/7F), confidence MEDIUM, no Judge (seats converged R2 195/205/195). Delta vs logged 260: -60 (-23.1%), MATERIAL on the % test. Lunch 680 → 620, day 840 → 780, 1,380 remaining. Correction staged to the main chat's diary window.
- Lessons:
  - A D-shaped slice is not its bounding box: the front slice alone spans ~73-76% of the plate diameter, and a half-moon slice is ~0.79-0.82 of its bounding rectangle. The brief's quick estimate (~255 cal) priced the rectangle and overstated the weight (~228 g implied vs ~175 g measured).
  - A combined-footprint claim needs checking against the tips: Photo Comparator's R1 claim that the ~7.5" width was both slices combined was rebutted by the left tips differing ~0.5-1" and the right tips aligning — each slice individually spans ~73% of the plate diameter. It conceded in R2.
  - Rate units matter: the brief's "~122 cal/100 g extra-lean" was a unit error — FDC 167871 is 145 kcal/100 g (123 kcal per 3 oz). The water-added whole boneless ham central is 106-117 cal/100 g (two USDA entries converge at 117; branded labels 106-107); 145 is the non-water-added upper bound, not the central.
  - The error was weight, not rate: the void ham-steak label rate (~114 cal/100 g) is close to the correct whole-ham rate (~112), so the whole -60 cal delta came from the ~53 g weight overstatement.
- Values: boneless ham slices 3/16" thick, two slices ~175 g total (~87-89 g each) at ~112 cal/100 g = ~200 cal (~32P/3C/7F). Lunch ~620, day 780 of 2,160, 1,380 remaining.
- All in saved-foods: water-added whole boneless ham, central rate ~112 cal/100 g (range 106-117; FNDDS 2705878 and SR Legacy FDC 169148 converge at 117; branded labels 106-107); density 17 g per cubic inch (~1.04 g/mL) for solid cooked ham — do NOT use diced/shredded cup weights (0.57-0.60 g/mL, air gaps); FNDDS thick slice 90 g; D-shaped/half-moon slice ≈ 0.79-0.82 of its bounding box.
- Status: logged/verified with correction, Nov 30, 2026 (device browser, 13:38-13:41 EST). Lunch 620, day 780 of 2,160, 1,380 remaining. Day protein 38 g.

## Case 43 — Nov 30 dinner, baked oatmeal with whole milk, berries, bananas (photo + text)

- Quick estimate ~550; ruled ~470 (range 415-530), confidence LOW, no Judge (seats converged R2 455/475/485). Delta -80 / -14.5%, MATERIAL at meal level.
- Lessons:
  - Baked oatmeal has no USDA anchor: there is no USDA baked-oatmeal entry or cup weight — the density rests on aggregator values (145-167 kcal/100 g) and a cooked-oatmeal proxy plus a stated sugar/butter gap (~30 cal). State the density source and the gap; do not present an aggregator midpoint as a label.
  - Bowl contents, not brim capacity: the brief's "1/4-1/3 of bowl contents" is a contents fraction, not a brim-capacity fraction — Portions' brim-fraction volume step overstated the base (~215 g) and was rebutted in R2. Read the fraction as written.
  - No visible pool rules out a large pour: the photo shows only a thin milk streak, so poured milk is ~2 Tbsp (~15 cal), not 1/2 cup (~75 cal). Milk baked into the oatmeal is already inside the base density — do not add it twice.
  - Fruit counts are stable: banana (~10-12 slices = one medium, 105 cal) and strawberries (~12-14 pieces = 1 cup, 50 cal) were fully agreed in both rounds; the fruit legs are not the swing — the base weight (180 vs 190 vs 200 g) and recipe density are.
- Values: baked oatmeal base ~295 cal (190 g at 155 kcal/100 g); banana ~105 (one medium, 118 g); strawberries ~50 (1 cup halves, 152 g); blueberries ~6 (5-6 berries); poured whole milk ~15 (~25 g / ~2 Tbsp). Dinner ~470, day 1,250 of 2,160, 910 remaining.
- All in saved-foods: baked oatmeal, mid-density 155 kcal/100 g (aggregator range 145-167; no USDA entry); whole milk 61 kcal/100 g (USDA FDC 171265), 150 cal/cup; medium banana 105 cal (118 g, USDA FDC 173944); strawberries 32 cal/100 g (USDA FDC 167762), ~50 cal per cup halves (152 g); blueberries ~57 cal/100 g (USDA FDC 171711), ~1 cal per berry.
- Status: LOGGED and VERIFIED (Nov 30, 2026, 18:03 EST): dinner 470, day 1,250 of 2,160, 910 remaining. Blueberries 5 in the diary vs 6 ruled (rounding). Second helping is a separate council, still running.

## Case 44 — Nov 30 dinner, second helping, "Another half serving" of the baked oatmeal bowl (photo + text)

- Quick estimate ~270; ruled ~270 (range 230-310), confidence LOW, Judge SPAWNED (milk line 25 vs 37 cal). Delta 0 / 0%, NO material-error flag. Independent photo read (proactive work) ~260 — within 10 cal, consistent.
- Lessons:
  - A second helping's milk is ruled fresh from its own photo, not halved, when the pool is visibly larger: the first serving's milk was ~15 cal on a thin streak with no pool; this photo shows a real pool under a new slab, so it cannot be carried-over milk. All three seats agreed it was a fresh pour in Round 2.
  - Pool depth, not pool area, sets the milk volume: the Judge ruled 25 cal (~40 mL) on the depth-geometry argument — bottom strawberries sit in the pool, not submerged ~1 cm deep — against 60-80 mL / 37-49 cal readings from area alone. A shallow pool over a wide bowl bottom is less milk than its footprint suggests; hidden milk under the slab lifts the visible-pool-only figure (~19 cal) but does not restore the area-based figure.
  - A "half serving" is not a straight halving of the total: the fruit does not halve exactly (strawberries ~35 here vs 50 in the first serving — ~10 pieces at ~11 g each, not half the cup; blueberries ~9 vs 6 — more berries this time) and the fresh milk pour adds its own line. Half of 470 is ~235; the ruled helping is ~270, +35 over a straight halving.
  - Strawberry piece weight is the fruit lever: the first-serving ruling implies ~11 g/piece (12-14 pieces per 152 g cup); a 7-10 g/piece figure understates the strawberries by ~10 cal. Use the implied piece weight from the settled cup, not a generic small-piece figure.
- Values: baked oatmeal base ~148 cal (~95 g at 155 kcal/100 g); banana ~53 (~half medium, ~59 g); strawberries ~35 (~10 pieces, ~100-120 g); blueberries ~9 (~8-9 berries, ~15 g); poured whole milk ~25 (~40 mL / ~41 g, fresh pour). Second helping ~270, dinner total 740, day 1,520 of 2,160, 640 remaining.
- All in saved-foods: baked oatmeal, mid-density 155 kcal/100 g (aggregator range 145-167; no USDA entry); whole milk 61 kcal/100 g (USDA FDC 171265), 150 cal/cup; medium banana 105 cal (118 g, USDA FDC 173944); strawberries 32 cal/100 g (USDA FDC 167762), ~11 g per piece implied; blueberries ~57 cal/100 g (USDA FDC 171711).
- Status: LOGGED and VERIFIED (Nov 30, 2026, 18:15 EST): dinner 740 (470 + 270), day 1,520 of 2,160, 640 remaining — exact match.

## Case 45 — Dec 1 breakfast, vanilla Oikos Triple Zero + 1/4 cup protein granola (text only, no photo)

- Quick estimate ~295; ruled ~195 (range 180-230), confidence LOW, no Judge (seats converged R2 195/195/205). Delta -100 / -33.9%, MATERIAL at meal level.
- Lessons:
  - The brief's rate can be the error, not the photo (Case 31 pattern, second occurrence): the brief's ~210 cal per 1/4 cup rested on a 45 g serving treated as 1/4 cup — 45 g is roughly 0.44 cup of protein granola. Check the serving weight against the volume before pricing a cup fraction: a 1/4-cup scoop of granola is ~23-30 g, not 45 g. Every label in the pack contradicted the brief's rate, and all three seats rejected it unanimously in Round 1.
  - A scaled inference is not a direct label: Nature Valley and KIND 1/4-cup figures are scaled from 2/3-cup bowls; only Bear Naked Peak has a direct 1/4-cup label (140 cal at 30 g). State which figures are scaled and which are direct; the scaled centre (~101-105) is corroborated independently by the saved-foods 1/3-cup entry (~101 per 1/4 cup), which is what makes it the centre rather than the direct-label 140.
  - Compaction is a tail, not a centre: a level scoop is the central assumption; heaped/pressed compaction (+15-20%, pressing up to +50%) widens the upper tail (~230) but does not move the centre — do not stack the densest brand with compaction to set the ruling.
  - Oikos flavor macros differ: vanilla Triple Zero is 15P/7C/5g sugars/0F — 7g carbs, not the 6g that matches Strawberry. Calories are 90 in both; record the flavor's carbs separately rather than carrying one flavor's macros across the line.
- Values: Oikos Triple Zero vanilla 90 cal (15P/7C/5g sugars/0F); protein granola ~105 cal per level 1/4 cup (~23-26 g, ~5P/15C/3F; cluster 90-140, centre ~100-110). Breakfast ~195, day 195 of 2,160, 1,965 remaining.
- All in saved-foods: Oikos Triple Zero vanilla 90 cal (15P/7C/5g sugars/0F) — vanilla carbs 7g, not 6g; protein granola cluster: Nature Valley Protein ~101-105 cal per 1/4 cup (2/3-cup bowl 270-280 cal, 62-68 g, scaled by 3/8); saved-foods 135 cal per 1/3 cup → ~101 per 1/4 cup; KIND Protein MAX ~90-98 per 1/4 cup; Bear Naked Peak 140 cal per 1/4 cup direct label (30 g).
- Status: LOGGED and VERIFIED (Dec 1, 2026, 09:27 EST): breakfast 195, day 195 of 2,160, 1,965 remaining — exact match. Granola logged via the Nature Valley Protein Crunchy Granola entry (210 cal per 0.5 cup) at 0.5 serving = 105 cal.

## Case 46 — Dec 1 lunch, chicken tender wrap, 1.5 Tyson tenders, hot sauce, Tillamook, ranch (text only, no photo)

- Quick estimate ~535 original / ~575 corrected (Pete's ~200 tenders); ruled ~630 (range 530-660), confidence LOW, no Judge (seats converged R2 630/630/630, identical). Delta vs corrected +55 / +9.6%, NOT material at meal level; vs original +95 / +17.8%, MATERIAL at meal level.
- Lessons:
  - The brief's rate can be the error, not the photo (Case 31 pattern, third occurrence): the brief's ~140-150 cal for a "10-inch" tortilla actually matches the Mission Soft Taco Size (50 g, 140 cal). A diameter label is not a size — "10-inch" covers both soft-taco and burrito-size products; check the gram weight (50 g vs 71 g) before pricing a tortilla. The burrito-size 10-inch is 210 cal (71 g).
  - Pete's figure can match the label exactly: his "closer to 200" for 1.5 tenders matches the Tyson Crispy Chicken Strips label (200 cal per 3 oz) exactly, and the FNDDS reconciliation (136 kcal per 50 g strip → ~204 cal for 1.5 strips) corroborates it independently. When Pete's stated figure and the label agree, the ruling is settled — do not re-derive it from per-strip retail estimates (0.75-1.5 oz/strip) that contradict both.
  - A foodservice portion is not a retail weight: the foodservice document's 5.14 oz/strip portion does not support a retail strip weight (a 5.14 oz strip would be ~343 cal at the label rate). Do not import foodservice portion weights into a retail product ruling.
  - "A few" and "a couple" are not quantities (Case 22 precedent, re-applied): state the assumed counts (Tillamook 3 Tbsp, ranch 2 Tbsp) with the per-Tbsp levers (±30 cal per Tbsp cheese; Light ranch −70 cal per 2 Tbsp).
- Values: Tyson Crispy Chicken Strips 200 cal per 3 oz (84 g), 13P/9F/15C, 66.7 cal/oz; Mission Super Soft Flour Tortillas Burrito Size 10-inch 210 cal (71 g, 4.5F/35C/6P); Mission Soft Taco Size 140 cal (50 g); Frank's RedHot Original 0 cal per 1 tsp; Tillamook Farmstyle Sharp Cheddar 120 cal per 1/4 cup (28 g), 30 cal/Tbsp (all Tillamook shredded varieties share this label); Hidden Valley Original Ranch 130 cal per 2 Tbsp, 13F; Hidden Valley Light Ranch 60 cal per 2 Tbsp. Lunch ~630, day 985 of 2,160, 1,175 remaining.
- All in saved-foods: Tyson Crispy Chicken Strips 200 cal per 3 oz (84 g); Mission burrito-size tortilla 210 cal (71 g) vs soft-taco size 140 cal (50 g) — check gram weight, not diameter; Tillamook shredded cheddar 120 cal per 1/4 cup (30 cal/Tbsp); Hidden Valley Original Ranch 130 cal per 2 Tbsp, Light 60 cal per 2 Tbsp.
- Status: LOGGED and VERIFIED (Dec 1, 2026, 13:21 EST): lunch 630, day 985 of 2,160, 1,175 remaining — exact match.

## Case 47 — Dec 1 snack, 2 oz cheese + 8 round entertainment crackers (CORRECTED quantities; text only, no photo)

- Quick estimate ~535 original qty / ~415 corrected qty; ruled ~415 (range 355-470; contested cracked-wheat tail to ~588), confidence MEDIUM, no Judge (seats converged R1 415/415/415, all medium; R2 no movement). Delta vs corrected 0 cal, 0% — NO flag; vs original −120 cal (−22.4%), MATERIAL — driven entirely by Pete's correction, not by a ruling error.
- Lessons:
  - A weight beats a slice count: Pete's correction from "5 snack-size slices" to "2 oz" removed the slice-weight inference entirely — 2 oz = 56.7 g = ~2.7-3.1 standard Sargento slices, not 5, so the correction is a real reduction, not a restatement. When Pete gives a weight, rule from the weight; do not convert back through a per-slice rate.
  - Correct the DELTA, not the ruling: the 120 cal reduction vs the original ~535 assumes standard slices. If the original 5 slices were Ultra Thin at 45 cal each, the original total would be ~458 cal and the correction worth only ~43 cal, almost all from 10 crackers to 8. A delta against a counterfactual baseline needs the baseline's own assumptions stated.
  - Round shape confirmed for Frederik's by Meijer entertainment crackers — the "round" descriptor is evidence for the standard-panel rate, not a separate variant. The cracker variant (Ritz-style −59 cal for 8; cracked wheat +53 to +173 cal) remains the largest uncertainty.
- Values: cheddar 114 cal/oz (USDA FDC 173414, 6.5P/9.4F per oz); wheat entertainment crackers 70 cal per 3 crackers (15 g), ~23.3 each (Private Selection / Frederik's by Meijer / Bowl & Basket); type levers at 2 oz — provolone −28, mozzarella ~−66, Swiss/Colby −4 to −6 cal vs cheddar; Ritz-style −59 cal for 8 vs wheat entertainment; cracked wheat +53 cal (at 30 each) to +173 cal (at contested 45 each) for 8. Snack ~415, day 1,400 of 2,160, 760 remaining.
- All in saved-foods: cheese by weight — cheddar 114 cal/oz (USDA FDC 173414); wheat entertainment crackers 70 cal per 3 crackers (~23.3 each), round shape confirmed for Frederik's by Meijer; when Pete gives a cheese weight, rule from the weight, not a per-slice rate.
- Status: LOGGED and VERIFIED (Dec 1, 2026, 17:52 EST): snacks 415, day 1,400 of 2,160, 760 remaining — exact match.

## Case 48 — Dec 1 dinner, multi-grain English muffin, 2 eggs, 2 slices of bacon (photo)

- Quick estimate ~365; ruled ~382 (range 360-402 narrowed; 332-434 full brand-unknown), confidence LOW, no Judge (seats converged R2 380/382/392, spread 12 cal). Delta +17 / +4.7%, NOT material at meal level; no item material; no material-error flags.
- Lessons:
  - Midpoint arithmetic is an expected value, not a label value: the ~140 cal muffin is the expected value across the plausible set {128 generic, 150 Thomas'}, not a label value — record it that way, and keep the set visible so a brand answer moves the ruling by a stated amount (Thomas' regular +10; Light −40; Fiber Goodness −30).
  - A bacon midpoint needs both USDA cooked-slice values: the Round 1 central of 88 cal privileged the baked low end (44 cal, FDC 167914, 8.1 g); the ruling midpoint of 98 cal uses both the baked 44 and the pan-fried 54 (FDC 168322, 12 g). Do not rule bacon from one cooking method when the method is unestablished.
  - Photo gloss is not cooking fat: the egg surface is pale and matte with no pooled oil and no sheen on the muffin cut face or plate — the gloss in the photo is the bacon's own rendered fat. Pete's no-added-fat egg rule stands on a fried-looking egg when the photo shows no fat evidence; the fried entry (90/egg) does not apply.
  - A hidden second slice keeps the thick-cut tail open: the visible slice's thin profile excludes thick-cut for that slice, but only the hidden second slice's edges are measured — the full brand-unknown range to 140 cal for 2 slices stays open even though the narrowed range caps at 108 cal. State which slices a dimension claim covers.
- Values: generic whole-wheat/multi-grain English muffin 128 cal per 57 g (USDA FDC 172686); Thomas' regular Multi-Grain 150 cal per 57 g (label); eggs raw 72 cal per large egg (USDA FDC 171287, 71.5 unrounded), fried 90/egg (FDC 173423); cooked bacon 44 cal baked per 8.1 g slice (FDC 167914) vs 54 cal pan-fried per 12 g slice (FDC 168322), midpoint ~98 cal for 2; center-cut −38 cal vs the ruling for 2; thick-cut +22 to +42 cal for 2. Dinner ~382, day 1,782 of 2,160, 378 remaining.
- All in saved-foods: multi-grain English muffin ~140 cal expected value (128 generic per 57 g / 150 Thomas' regular per 57 g — record the brand when known); eggs raw 72 cal each (Pete's no-added-fat rule; fried 90/egg only when fat was used); cooked bacon ~49 cal per slice midpoint (44 baked per 8.1 g / 54 pan-fried per 12 g — do not rule from one cooking method alone).
- Status: LOGGED and VERIFIED (Dec 1, 2026, 18:53 EST): dinner 382, day 1,782 of 2,160, 378 remaining — exact match. Bacon logged as two verified USDA entries (baked 44 + pan-fried 54 = 98) since no single verified 49-cal/slice entry existed. NOTE: Pete added 2 pats of butter after this logging — butter council running separately.

## Case 49 — Dec 1 dinner addition, 2 pats of butter on the English muffin sandwich

- Quick estimate ~70; ruled ~72 (range 54-130 plausible; 204 tail on the 1-Tbsp definition), confidence MEDIUM, no Judge (seats converged both rounds 72/72/72, identical). Delta +2 / +2.9%, NOT material on estimate-vs-ruled; the addition itself is +18.8% of the dinner total — material to the dinner total, but the flag test is estimate-vs-ruled.
- Lessons:
  - A "pat" is not a fixed regulatory size: FDA's RACC for butter is 1 Tbsp with no RACC for a pat, and Merriam-Webster defines it by shape/cut with no weight. The USDA household pat (1" square, 1/3" high, 5 g, 36 kcal) is the central value, not a definition — 72 is a central estimate with a range, not a derived certainty. Record the pat-size assumption with the ruling and the levers (7 g foil ~100-104; 9 g ~130; 14 g 1-Tbsp ~204; whipped ~54).
  - Volume math is a consistency check, not independent evidence: 1 x 1 x 1/3 in = 5.5 cu cm at ~0.92 g/cu cm = 5 g only restates the USDA 5 g value — the density is implied by that value itself. Do not present a volume derivation as a second source.
  - Check FDC code pairings before citing them: the brief paired FDC 173410 with unsalted and FDC 173430 with salted; the Researcher corrected it — FDC 173410 is salted, FDC 173430 is unsalted. Salted vs unsalted is calorie-identical (sodium only), so the swap did not change the ruling.
  - Totals must be recomputed when a meal changes mid-council: the butter council's "new totals" (dinner 454, day 1,854) were computed from the pre-bacon-slice dinner (382 / 1,782). The 3rd bacon slice (44 cal) was logged while the council ran, so the correct totals are dinner 426 + 72 = ~498 and day 1,826 + 72 = ~1,898 of 2,160, ~262 remaining. Always re-check the diary state before reporting totals from a council handoff.
- Values: salted butter 717 kcal/100 g, 102 kcal per 1 Tbsp (14.2 g), 34 kcal per 1 tsp; USDA household pat 5 g / 36 kcal (FDC 173410 salted; FDC 173430 unsalted); Land O'Lakes label 100 kcal per 14 g Tbsp; foil pats 7 g ~50-52 kcal each; intermediate 1.5 tsp/9 g ~65 kcal each; 1-Tbsp pats 14 g ~102 kcal each; whipped pats 3.8 g / 27 kcal each. Butter ~72, dinner ~498, day ~1,898 of 2,160, ~262 remaining.
- All in saved-foods: butter — USDA household pat 5 g / 36 kcal (FDC 173410 salted, FDC 173430 unsalted); 102 kcal per Tbsp (14.2 g), 34 kcal per tsp. A "pat" is not a fixed size — record the assumed gram weight with the ruling; foil pats 7 g ~50-52 kcal each, 1-Tbsp pats 14 g ~102 kcal each, whipped pats 3.8 g / 27 kcal each.
- Status: LOGGED and VERIFIED (Dec 1, 2026, 18:58 EST): butter 68 cal (2 tsp at 34/tsp per the entry's math, vs the council's 72 from 2 x 36-cal pats — 4 cal entry rounding, immaterial), dinner 494, day 1,894 of 2,160, 266 remaining.

## Case 50 — Dec 2 lunch, Los Tios Dalton carne asada lunch dish + half small basket chips, salsa, queso (text only, no photo)

- Quick estimate ~1,230; ruled ~1,150 (range ~950-1,600 before guacamole), confidence LOW, Judge SPAWNED (confidence low, 2 of 3 seats low, 7+ shared open NEED lines; seats converged R2 1,333/1,338/1,340, spread 7 cal). Delta −80 / −6.5%, NOT material at meal level; item-level material on % only (chips +22.6%, queso +44%, steak −22.5%, plate −177 to −187 driven by Pete's tortilla correction and the loose quick-estimate figure).
- Lessons:
  - A restaurant cheese dip is not the plain USDA cheese-dip entry: Portions' Round 1 queso at 98 cal (plain USDA cheese dip) understated restaurant-served queso — the ruling uses 180 cal per 1/4 cup, the low end of the restaurant-recipe range (180-250). Use a restaurant-style queso entry for restaurant queso, not the plain USDA dip entry.
  - Check the FDC code before citing it: FDC 167927 is NOT tortilla chips — it is "Toaster pastries, fruit, frosted". Tortilla chips are FDC 173143 at 141 kcal/oz. A wrong code in the brief/research pack can anchor a whole component.
  - Read the menu for the full plate: the menu lists guacamole salad on the carne asada plate, which the brief did not mention. It is uncounted for lack of a rate — record the omission explicitly rather than silently absorbing it; the logged total understates the plate by this unknown amount.
  - A price claim with no source is inadmissible: Dimensions' $7.99/$10.99 price claim appears in neither the brief nor the pack — flag and exclude it, do not let it anchor portion assumptions.
  - Do not stack maximums for a range's high end: Dimensions' 2,115 high end was a simultaneous-maxima arithmetic bound, not a plausible range — rebutted. Set range ends from plausible combinations, not max x max.
  - Totals must be recomputed when the day changes mid-council: the council's day math (0 + 1,150 = 1,150, breakfast unreported) was written before Pete's mocha (160) was logged to breakfast. Correct day total is 160 + 1,150 = 1,310 of 2,140, 830 remaining. Always re-check the diary state before reporting totals from a council handoff.
- Values: cooked grilled flank steak, lean only, 194 kcal/100 g (FDC 168611); Mexican rice 215 cal/cup (SR Legacy FDC 167665, 116 g/cup) vs FNDDS fat-added 279 cal/cup (243 g); refried beans canned traditional 161 kcal/cup (FDC 172438, 214/cup) vs lard-style ~240 kcal/cup (140-180 per 1/2 cup); flour tortillas 6-in 94 cal each (NOT EATEN); tortilla chips 141 kcal/oz (FDC 173143); red salsa 5 kcal/Tbsp (FDC 2709738); restaurant queso 180-250 kcal per 1/4 cup (low end 180 ruled). Los Tios Dalton publishes NO nutrition; Macros.menu has NO Dalton page — its Los Tios Sugar Land, TX CARNE ASADA (400 kcal) is a different restaurant's dish, not a Dalton fact. Lunch ~1,150, day 1,310 of 2,140, 830 remaining.
- All in saved-foods: Los Tios Dalton — publishes NO nutrition; carne asada lunch plate (steak + rice + beans, NO tortillas when Pete says so) ~663-673; restaurant queso 180-250 kcal per 1/4 cup (low end 180) — use a restaurant-style queso entry, not the plain USDA cheese-dip entry (~98); tortilla chips 141 kcal/oz (FDC 173143 — NOT FDC 167927, which is frosted toaster pastries); red salsa 5 kcal/Tbsp; guacamole salad on the Los Tios plate is uncounted (no rate) — flag the omission.
- Status: LOGGED and VERIFIED (Dec 2, 2026, 16:04 EST): lunch 1,147, day 1,307 of 2,140, 833 remaining — matches expected. Guacamole salad NOT counted (no rate); diary Food Notes control would not open, so no note was added to the diary. RESOLVED (Pete, 16:33 EST): "that sounds right about the guac but let's leave the qeso" — guacamole salad added at 65 cal (custom food; verified guac entries run ~90 cal per 1/4 cup, so the custom food kept Pete's confirmed figure); queso left as logged at 167 cal. Final lunch 1,212, day 1,372 of 2,140, 768 remaining — exact match (verified 16:37 EST).

## Case 51 — Dec 2 dinner, 2 breaded chicken tenders with cheese sauce, mashed potatoes, stuffing, white sauce dollop (photo)

- Quick estimate ~780; ruled ~970 (range ~650-1,265), confidence LOW, Judge SPAWNED (gate met: all three seats low confidence in Round 2, per-item disagreement material — tenders 280 vs 380, white sauce 130 vs 190; seats converged on a ~950-970 total but disagreed on composition). Delta +190 / +24.4%, MATERIAL at meal level; item-level material on % only (tenders +40.0%, cheese sauce +33.3%, white sauce +90.0%; mash and stuffing exactly on the quick estimate).
- Lessons:
  - A dollop's size sets its volume, not the assumed serving: the quick estimate priced the white sauce as a 2 Tbsp dollop (~100 cal midpoint), but the photo's dollop is ~2.5 in across on a 10.5-in plate — larger than a single 2 Tbsp serving — and the ruling is the 1/4-cup midpoint (~190 cal). Measure the dollop against the plate before pricing it.
  - Check a rate claim's arithmetic against the pack before crediting it: Portions and Photo Comparator both claimed cheese sauce ~80 cal is "consistent with Ricos Gourmet Nacho 70 cal per 1/4 cup" — Ricos is ~35 cal per 2 Tbsp, so 3 Tbsp is ~53 cal, not ~78 cal. A shared wrong arithmetic claim can look like agreement; the Judge caught it, not the seats.
  - A volume range and a ruled volume must be consistent: Photo Comparator's "drizzle plausibly 1/4-1/2 cup, ruled as ~3 Tbsp" is internally inconsistent — 3 Tbsp is 3/16 cup, below its own 1/4-cup lower bound. If the range says 1/4 cup minimum, the ruling cannot be 3 Tbsp.
  - A direct anchor beats unseen geometry: the Judge ruled tenders at ~280 cal on the direct USDA restaurant value of 142 cal per 50 g tender (284 for two) over Dimensions' ~380 cal, which rested on unseen thickness (0.7-1.0 in), shape factor and density not in the pack. Unseen dimensions are a tail, not a centre, even when the pack's inferred ~85 g larger tender would support a higher value.
  - Rule a midpoint for an unidentifiable sauce and state the lever: the white sauce is ruled at the 1/4-cup ranch/sour-cream midpoint (~190 cal) because the photo cannot settle ranch vs sour cream — faint dark specks are only consistent with ranch herb flecks, not proof. The identity is the question for Pete, with the stated swing (sour cream -> ~120 cal, dinner ~900; ranch -> ~260 cal, dinner ~1,040).
  - Do not use Ricos Spreadable Cheese Nacho (90 cal per 2 Tbsp) for the Ricos Gourmet Nacho sauce (70 cal per 1/4 cup) — different products, ~2.6x apart per volume.
- Values: USDA restaurant breaded tenders 142 cal per 1 tender (50 g), 284 cal/100 g; Tyson Crispy Chicken Strips 200 cal per 3 oz (label, no strip count stated); USDA fried breaded chicken (FDC 171475) ~260 cal/100 g; cheese sauce — Ricos Gourmet Nacho 70 cal per 1/4 cup (~35 cal/2 Tbsp), USDA ready-to-serve (FDC 171191) 174 cal/100 g (~52 cal/2 Tbsp), FNDDS (FDC 2705808) 163 cal/100 g (~49 cal/2 Tbsp), recipe (FDC 172200) 197 cal/100 g (~59 cal/2 Tbsp); mashed potatoes milk-and-butter (FDC 168555) 113 cal/100 g, 237 cal/cup, milk-only (FDC 170493) 83 cal/100 g, 174 cal/cup; bread stuffing FNDDS (FDC 2707687) 177 cal/100 g, 354 cal/cup, dry-mix prepared 178 cal/cup; Hidden Valley Original Ranch 130 cal per 2 Tbsp, Light Ranch 60, Daisy sour cream 60. Dinner ~970, day 2,342 of 2,140, 202 over.
- All in saved-foods: cheese sauce — Ricos Gourmet Nacho 70 cal per 1/4 cup (~35 cal/2 Tbsp); Ricos Spreadable Cheese Nacho is a DIFFERENT product at 90 cal per 2 Tbsp; USDA ready-to-serve cheese sauce 174 cal/100 g (~52 cal/2 Tbsp); mashed potatoes home-prepared whole milk and butter 113 cal/100 g, 237 cal/cup (FDC 168555) — do not stack extra butter on top; bread stuffing FNDDS 177 cal/100 g, 354 cal/cup; ranch vs sour cream — Hidden Valley Original 130 cal per 2 Tbsp, Light 60, Daisy sour cream 60; a 2.5-inch piped dollop is larger than a 2 Tbsp serving — 1/4-cup dollop ~260 cal as ranch vs ~120 cal as sour cream.
- Status: AWAITING LOGGING — ruled Dec 2, 2026, 17:53 EST; dinner 970, day 2,342 of 2,140, 202 over. CORRECTION (Pete, 17:57 EST): white sauce is ranch — dinner 1,040, day 2,412 of 2,140, 272 over. LOGGED AND VERIFIED Dec 2, 18:01 EST (main chat, fresh readback): dinner 1,040, day 2,412 of 2,140, 272 over — matches the corrected expected readback exactly. CORRECTION 2 (Pete, 18:03 EST): orange sauce is HOT SAUCE at 10 cal/tsp, not cheese sauce — dinner 1,052, day 2,424 of 2,140, 284 over; MFP corrections VERIFIED Dec 2, 18:06 EST (main chat, fresh readback): hot sauce 90 in place, ranch re-logged at 140 (2.16 Tbsp). CORRECTION 3 (Pete, 18:03 EST): ranch dollop measured, NOT 1/4 cup — ~2.2 Tbsp, ~140 cal — dinner 932, day 2,304 of 2,140, 164 over. FINAL. CORRECTION 4 (Pete, 18:04 EST): tenders are TYSON — brand SETTLED. Measured ~5.5-5.8 in each, ~4.2-4.5 oz total, ~280-300 cal at the Tyson label rate; logged 280 stands, NO CHANGE. Open questions: mash and stuffing recipes only. White-sauce identity SETTLED (ranch). Cheese-sauce identity question CLOSED (it was hot sauce, not cheese sauce).

## Case 52 — Dec 3 lunch, everything bagel sandwich with 2 eggs, 2 slices bacon, pat of butter, shredded cheese (photo + Pete-stated quantities)

- Quick estimate ~538; ruled 534 (range 480-620), confidence MEDIUM, Judge SPAWNED (gate met: 4 shared NEED lines including the load-bearing cheese amount, plus a Round 2 inconsistency — two seats moved cheese to 2.5 Tbsp on a film claim Dimensions retracted in the same round). Delta -4 / -0.7%, NOT material at meal level; no item material. Seats converged tightly in Round 2 (538/548/548, spread 10 cal), all medium.
- Lessons:
  - A retracted basis cannot support a move: Portions and Photo Comparator moved cheese to 2.5 Tbsp (~70 cal) on Dimensions' cheese-film interval, which Dimensions withdrew in the SAME round as a double-count (the yellow film is egg tinted yellow, already counted in its egg volume). Parallel seats cannot see each other's Round 2 concessions — a Judge is what catches a cross-round retraction. When a seat's Round 2 move rests on another seat's claim, check whether that seat still holds the claim in Round 2.
  - An interval midpoint is not a measurement: Photo Comparator adopted ~70 cal as the midpoint of a 40-100 cal interval whose own author withdrew the method behind it. A midpoint of a flawed interval inherits the flaw.
  - Add-back symmetry is an assumption, not a measurement: ~1 Tbsp visible + ~1 Tbsp eaten assumes even cheese distribution between halves, which the photo cannot show — the eaten half is unobservable. State it as a ruling assumption, not a photo reading.
  - A bite void is shared space: Dimensions' front-centre bite void (~25-40 cm3) is empty space left by bagel + egg + bacon together, not egg alone — it cannot be allocated wholly to one item (Photo Comparator's Round 2 rebuttal).
  - Pete-stated quantities outrank photo geometry even when the photo looks like a full-size bagel: Pete's 200 cal governs against USDA 277-290 cal for a 105 g bagel; the photo scale is tension only, not an override.
  - Scrambled eggs with no added fat price at the raw rate (72 cal/egg, FDC 171287), not the standard scrambled entry (91 cal/egg, FDC 172187) — the 91 embeds fat/milk (fat 4.8 g raw -> 6.7 g scrambled, weight 50 g -> 61 g). No USDA "scrambled, no fat" entry exists; the raw rate is the base because cooking alone adds no calories.
- Values: everything bagel — USDA FDC 174899 277 cal/105 g, USDA-derived everything 280 cal/105 g, branded 290 cal/104 g, Thomas' 260 cal/85 g, minis 120 each, Bagel Thins 110; 200 cal ≈ 75-76 g bagel. Egg raw FDC 171287 72 cal/50 g (6.3P/4.8F); fried FDC 173423 90 cal; scrambled FDC 172187 91 cal/61 g (6.1P/6.7F). Bacon baked FDC 167914 44 cal/8.1 g slice; pan-fried FDC 168322 54 cal/11.5-12 g slice; center-cut ~30-35/slice; thick-cut ~60-75/slice. Butter FDC 173410 salted / 173430 unsalted, 717 cal/100 g, 36 cal per 5 g pat, 102 cal/Tbsp; foil pat ~7 g ≈ 50 cal. Shredded cheddar — Tillamook 120 cal/1/4 cup (28 g), 30 cal/Tbsp; Kraft 110 cal/1/4 cup, 27.5 cal/Tbsp; generic USDA FDC 173414 28 cal/Tbsp, 113 cal/1/4 cup. Lunch 534, day 632 of 2,140, 1,508 remaining.
- All in saved-foods: scrambled eggs with no added fat price at the raw-egg rate (72 cal/egg, FDC 171287) — do NOT use the standard scrambled entry (91 cal/egg, FDC 172187) when Pete adds no fat/milk; everything bagel — Pete's 200 cal governs for his bagel (a ~75-76 g bagel at USDA rates), full-size USDA 277-290 cal does not override it; shredded cheddar 28-30 cal/Tbsp (Tillamook 30, Kraft 27.5, generic USDA 28); butter pat — USDA 5 g / 36 cal is the central value, foil 7 g ≈ 50 cal is the tail.
- Status: council complete; MFP logging pending (staged to the main chat's diary window). CORRECTION (Pete, 12:50 EST): cheese doubled to 4 Tbsp / 112 cal — lunch 590, day 688 of 2,140, 1,452 remaining; LOGGED AND VERIFIED Dec 3, 12:55 EST (main chat, fresh readback): lunch 592, day 690 of 2,140, 1,450 remaining — cheese at 114 (verified 1/4-cup entry), +2 cal entry rounding vs the 112 estimate.

## Case 53 — Dec 3 dinner, homemade pork fajita with onions/peppers, cheese, sour cream, cabbage slaw; plus pork/peppers/onions on ~8 tortilla chips (text only, no photo)

- Quick estimate ~631; ruled 595 (range ~500-800), confidence LOW, Judge SPAWNED (gate met: 2 of 3 seats low in Round 2, 7+ shared NEED lines). Delta -36 / -5.7%, NOT material at meal level; no item material on the >100 cal test (onions/peppers +20.0% on % only, +5 cal). Seats converged tightly in Round 2 (590/600/605, spread 15 cal) after correcting a range-width artifact.
- Lessons:
  - A range-width artifact is not a real disagreement: Round 1 centrals 585/600/631 looked spread, but the pork centrals were within ~25 cal of each other once the interval midpoint was applied — Photo Comparator's ~200 cal for 4 oz sat at the top of the 162-196 interval, implying a rate near 173 kcal/100 g with no basis for the top as the central. Correcting to the interval midpoint (~158 kcal/100 g) collapsed the spread to 15 cal. When centrals sit at interval edges, check the midpoint before treating the spread as disagreement.
  - A seat's narrowed range cap can be the error: Portions' lean-pork range 143-165 kcal/100 g omitted top loin at 173 kcal/100 g, which was in the evidence pack — the Judge caught it, not the seats. Check a seat's range against the pack's own bounds before adopting it.
  - Convergence on shared assumptions is not convergence on facts: the Judge rejected Photo Comparator's medium confidence — all three seats centred on the same unmeasured assumptions (4 oz + 2 oz lean pork, one 6-in tortilla), each swinging the total by >100 cal. Shared assumptions can look like agreement; the confidence rubric keys on unresolved NEED lines, not on central-case spread.
  - An unstated-but-customary item is an explicit assumption with levers, not a silent inclusion: Pete never said he ate the fajita in a tortilla. The central case assumes one 6-in (92 cal) with levers 0 / 210-220 cal stated — the ruling must show the assumption, not bury it.
  - Text-only ruling rests on standard plated-reference amounts: Photo Comparator has no photo to match and says so; the match is weak wherever Pete gave no amount, and the ruling must say that rather than borrowing photo language.
  - FDC code discipline (Case 50 precedent, re-verified): tortilla chips are FDC 173143 (141 kcal/oz, 497 kcal/100 g); FDC 167927 is frosted toaster pastries (385 kcal/100 g). The Researcher verified it again in this pack.
- Values: cooked pork COOKED basis — tenderloin lean only FDC 168250 143 kcal/100 g (26.2P/3.5F), 3 oz = 122; tenderloin lean and fat 147; top loin lean only FDC 168254 173, 3 oz = 147; loin whole lean only 209; loin whole lean and fat FDC 167821 248; shoulder lean and fat FDC 168259 269 (3 oz = 229); shoulder lean only FDC 168261 233. No meat-only cooked pork fajita USDA rate exists — the mixed-dish FNDDS FDC 2708605 (231 kcal/100 g incl. tortilla/vegetables) is NOT a meat-only rate. Flour tortilla FDC 175037 306 kcal/100 g: 6" 30 g = 92, 7-8" 49 g = 150, 10" 72 g = 220; Mission 6" Fajita 90 (31-32 g); Mission 10" Burrito 210 (71 g), Super Soft 190 (67 g). Shredded cheddar FDC 173414 403 kcal/100 g, 28/Tbsp, 114/1/4 cup; Tillamook 120/1/4 cup, ~30/Tbsp. Daisy sour cream full-fat 60/2 Tbsp; Light 35/2 Tbsp. Raw cabbage FDC 169975 25 kcal/100 g, 1 cup shredded 70 g = 18, chopped 89 g = 22. Tortilla chips yellow FDC 173143 497 kcal/100 g, 141/oz; white FDC 167558 472, 134/oz. Sauteed veg: FNDDS no-fat FDC 2710010 37 kcal/100 g; oil-inclusive 59; sauteed mixed peppers 77; green pepper+onion 78. Olive oil FDC 171413 40 kcal/tsp. Chip weight: standard 2.0-2.2 g/chip (12-14/oz); restaurant-style ~4 g/chip (~7/oz). Dinner 595, day 1,285 of 2,140, 855 remaining.
- All in saved-foods: cooked pork rates by cut (tenderloin 143, top loin 173, whole loin 209-248, shoulder 233-269 kcal/100 g, all cooked basis); flour tortilla by size (6" 92, 10" 210-220 — weight, not diameter, decides); tortilla chips FDC 173143 at 141 kcal/oz (NOT FDC 167927); raw cabbage 25 kcal/100 g, 1 cup shredded = 18 cal; sauteed onions/peppers 37 kcal/100 g no-fat to 77-78 oil-inclusive — the retained-oil fraction is unestablished, state the assumption.
- Status: council complete; MFP logging pending (staged to the main chat's diary window). CORRECTION (Pete, 18:44 EST): pork is 6 oz pulled pork shoulder, smoked — dinner ~783, day 1,473 of 2,140, 667 remaining; one tortilla confirmed (size assumed 6-in). MFP logging staged with corrected values, readback pending.
- CORRECTION 2 (Pete, 18:47 EST): oil used to cook the veg + 1 Tbsp salsa. Veg at oil-inclusive rate: fajita veg ~54, chips veg ~20 (+34); salsa +5. Dinner 783 -> ~822, day 1,473 -> 1,512 of 2,140, 628 remaining. LOGGED AND VERIFIED Dec 3, 18:52 EST (main chat, fresh readback): dinner 819, day 1,509 of 2,140, 631 remaining — entries landed 3 cal under the 822 target (pork 456, tortilla 90, cheese 29, chips 87).

## Case 54 — Dec 4 breakfast, sugar-free LARGE mocha + everything bagel with a schmear of cream cheese (text only, no photo)

- Quick estimate ~370; Judge-ruled 423 (range 345-460), confidence LOW, Judge SPAWNED (gate met: seats disagreed materially in Round 2). Delta +53 / +14.3%, MATERIAL at meal level; cream cheese +53 / +106% material on both tests. Seats converged in Round 1 (370/370/370) and split in Round 2 (370 brief-ruled / ~420 moved / 370-vs-423 equally plausible).
- Lessons:
  - A word is not a unit, but a quantified standard beats an unquantified word: "a schmear" has no size, yet every source that quantifies it uses 2 Tbsp as "one bagel schmear" (bodypalapp citing USDA FNDDS 2705760: 2 tbsp, 30 g, 103 kcal). The brief's 1-Tbsp central was a thin-schmear assumption with no source behind it, and the Judge ruled the sourced standard over it. When the brief's central rests on an unquantified word and the pack carries a quantified standard for that word, the standard wins — flag the conflict to the Judge rather than defending the brief's number.
  - A settled base can carry a stale rate: the Nov 28 sugar-free mocha base (98) was built on a DaVinci sauce rate of ~11 kcal/Tbsp (15-30 per 2 Tbsp), but the current manufacturer label is 90 kcal per 2 Tbsp (45/Tbsp). The 15/30 figures look like an old formulation or confusion with the 0-calorie thin syrup. The base is NOT re-derived on this finding alone (brand unconfirmed), but the verdict must surface the upside (+34 per Tbsp; +79 for a recipe-made 16 oz large at 2 pumps = 2 Tbsp) and the saved-foods DaVinci rate needs a re-check against the bottle in hand.
  - A bound is not a measurement: the 16-oz vs 12-oz mocha milk figures (12 vs 9 fl oz, ~3-4 fl oz / ~46-61 kcal difference) bound the large-vs-regular difference; they do not establish Pete's actual extra milk volume. Portions' "roughly 1/6 cup" central was correctly rebutted in Round 2 — the central extra milk (~20-25 cal) is an interpretation of Pete's "a small amount," not a derived volume.
  - Round 1 convergence on shared assumptions is not convergence on facts (Case 53 precedent, re-confirmed): all three seats opened at ~370 on the same unmeasured assumptions (1-Tbsp schmear, settled sauce rate), then split in Round 2 once the schmear standard was pressed. The confidence rubric keys on unresolved NEED lines, not on central-case spread.
- Values: 2% milk USDA FDC 171267 122 kcal/cup (1/4 cup ~31, 1/3 cup ~41, 1 Tbsp ~7.6); DaVinci Sugar Free Chocolate SAUCE current label 90 kcal/2 Tbsp = 45/Tbsp, sauce pump 0.5 oz = 1 Tbsp, DaVinci mocha recipe 2 pumps (1 oz) for 16 oz; DaVinci Sugar Free Chocolate SYRUP (thin, distinct product) 0 kcal/2 Tbsp; Hershey's Zero Sugar 5 kcal/Tbsp; Smucker's sugar-free ~45 kcal/Tbsp; Torani Sugar Free Chocolate Syrup 0 kcal/2 Tbsp, pump 1/4 oz (0.5 Tbsp). Philadelphia regular ~50-51 kcal/Tbsp (15 g), ~99-103 kcal/2 Tbsp (30 g), ~100 kcal/oz; whipped ~35 kcal/Tbsp (10 g); light/Neufchatel ~35-40 kcal/Tbsp, ~79 kcal/2 Tbsp. Everything bagel ~272-305 kcal/100 g; 75 g at 210 kcal, 81 g at 200 kcal (labels); full-size 95-105 g would be ~270-280 kcal. Breakfast 423, day 423 of 2,140, 1,717 remaining.
- All in saved-foods: DaVinci Sugar Free Chocolate Sauce rate corrected to current label 90 kcal/2 Tbsp (45/Tbsp) — supersedes the Nov 28 settled-record rate of 15-30 per 2 Tbsp (check bottle in hand); "a schmear" of cream cheese standard = 2 Tbsp / 30 g / ~103 kcal regular (FNDDS 2705760) — 1 Tbsp is a thin schmear, not the standard; 2% milk 122 kcal/cup with per-fraction values above.
- Status: council complete; MFP logged and verified (breakfast 423, day 423 of 2,140, 1,717 remaining). CORRECTION (Pete, 10:22 EST): schmear 1.5 oz = 3 Tbsp = 153 cal — breakfast 474, day 474 of 2,140, 1,666 remaining; MFP correction VERIFIED Dec 4, 10:24 EST (main chat, fresh readback): cream cheese 3 Tbsp at 152 (per-gram math, not 153), breakfast 473, day 473 of 2,140, 1,667 remaining.

## Case 55 — Dec 4 lunch, ranch tuna packet + 8 Mount Olive Sweet Heat petite gherkins (text only, no photo)

- Quick estimate ~140; Judge-ruled 177 (range 177-230 plain pouch, 177-240 if Bacon Ranch), confidence MEDIUM, Judge SPAWNED (gate met: Photo Comparator low both rounds; live Round 2 disagreement on the range floor, 163 vs 177). Delta +37 / +26.4%, MATERIAL at meal level; pickles +57 / +114% material on both tests; tuna −20 / −22.2% material on % only. Seats converged on the central in both rounds (177/177/177).
- Lessons:
  - A label rate belongs to its own product: the 35 cal/28g USDA Branded rate is for plain Mt. Olive Sweet Gherkins, not Sweet Heat Petites (label 40 cal/28g). Applying the plain-product rate to the sweet-heat product built a false 93-cal pickle floor and a false 163-cal meal low end; the Judge struck it. When two same-brand products share a serving weight but differ in brine, check which product the rate names before scaling.
  - The quick estimate's two errors cancelled in direction but not in size: tuna overpriced by 20 (90 vs the 70 label — the brief's 90 was never sourced) and pickles underpriced by 57 (a dill-like ~6 cal each for a sweet pickle at ~13.4 cal each). Item-level material flags can point opposite ways while the meal is still material — check the items, not just the meal (Case 22 precedent).
  - "Petite" does not mean small-calorie: 8 petite gherkins at ~107 cal carry ~24 g sugars — more than the tuna pouch's 70 cal. A sweet pickle's sugar load, not its size, sets the rate; the dill rate (~5 cal each) is not a fallback for any sweet pickle.
  - A contested count is a range, not a central: no Sweet Heat Petites-specific pickle count per serving exists (Nutribit 3 per 28g vs plain-label "about 2" per oz), so the pickle total is 107 central with a 107–160 range, and the meal range is 177–230. The central uses the product-specific aggregator (Nutribit, Sweet Petites named), not the plain-product label count.
  - Convergence on the central is not convergence on the range: all three seats held ~177 through both rounds while disputing the floor. The Judge's job was the range, not the central — and the confidence rubric keys on the unresolved NEED lines (tuna identity, pickle count), not on central-case spread.
- Values: StarKist Tuna Creations Ranch 2.6 oz (74g) 70 cal, 15P/1F/1C per pouch (ShopRite + starkist.com, 2026-12); Bacon Ranch 80 cal per 2.6 oz; no 3 oz or 5 oz Ranch pouch; Bumble Bee Ranch kit 310 cal total (can 230 + crackers 80), no plain Bumble Bee ranch pouch; Chicken of the Sea no ranch pouch. Mt. Olive Sweet Heat Petites 40 cal, 9g sugars, 0g fat per 1 oz (28g) (Hannaford, 2026-12); Nutribit 3 pickles per ~28g; plain Sweet Gherkins "about 2 pickles" per 1 oz, 40 cal; USDA Branded plain Sweet Gherkins 35 cal per 28g (NOT applicable to Sweet Heat Petites); USDA generic sweet pickle 91 kcal/100g, small gherkin 18 cal, midget 7 cal. Lunch 177, day 650 of 2,140, 1,490 remaining (tuna/pickles portion only — full lunch with the granola/milk addition is 605, full day 1,078 of 2,140, 1,062 remaining).
- All in saved-foods: StarKist Tuna Creations Ranch 2.6 oz = 70 cal (15P/1F/1C) — the 90-cal figure in the brief was unsourced and wrong; Mt. Olive Sweet Heat Petites 40 cal per 1 oz (28g), ~13.4 cal per pickle at 3 per 28g — do NOT use the dill rate (~5 cal each), the Dec 1 spear rate (35 cal/spear), or the plain Sweet Gherkins 35 cal/28g rate for this product; pickle count per oz for Sweet Heat Petites specifically remains unestablished (2 vs 3).
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 56 — Dec 4 dinner, plateful of lo mein + orange chicken from Ming Hing Orrville, plus 5 candy fruit slices (text only, no photo)

- Quick estimate ~1,250; ruled 1,390 (range ~1,135-1,690), confidence MEDIUM, NO JUDGE (gate not met: seats converged identically 1,390/1,390/1,390 in both rounds, no material disagreement, confidence medium not low). Delta +140 / +11.2%, MATERIAL at meal level; orange chicken +105 / +23% and candy +100 / +67% each material; lo mein -65 / -10% not material.
- Lessons:
  - Convergence on shared assumptions is not convergence on facts (Case 53 precedent, re-confirmed): all three seats landed on the identical 1,390 because all three used the same brief assumptions (2.25 cups lo mein, ~212 g orange chicken) — not because of independent measurement. Medium confidence, not high, is the correct rating when the load-bearing volumes are assumed.
  - A label-rate proxy is not an exact product (Photo Comparator R2 rebuttal): Pete said only "candy fruit slices" — no brand. Brach's Orange Slices at 50 cal/slice is the instructed label-rate proxy; calling it "the exact packaged product" overstates the identity. Calorie impact is nil here (per-100 g rates agree ~333-342 across labels), but the qualification belongs in the record.
  - Per-cup calories differ mainly because cups weigh different amounts (Researcher, contested): USDA FNDDS lo mein 1 cup = 200 g (260 cal) vs SR Legacy 1 cup = 136 g (165 cal) at nearly the same per-100 g rate (130 vs 121). Rule per 100 g and state the cup weight; never compare per-cup figures across sources without the gram weight.
  - An as-served USDA rate already includes the frying oil, batter, and sauce — no extra oil uplift on top (Portions R1, conceded by all seats in R2). Orange chicken 12.68 g fat/100 g and chicken lo mein 3.15 g fat/100 g are inside the rates. The generic-guide "300-600 kcal per cup" lo mein claim is contested, unsourced, and weightless in the pack — it marks upside risk, not a central.
  - A full restaurant "1 order" weight is a tail, not a central, when the brief defines a smaller plateful (Dimensions/Portions R2): SR Legacy lo mein 1 order 741 g = 897 kcal is ~3.7 FNDDS cups, outside the brief's 2-2.5 cup plateful range and shared with orange chicken on the same plate — retained as the largest swing (+312), not adopted.
  - The quick estimate's candy error was a per-slice rate error, not a count error: ~30/slice assumed vs the 50-cal current label slice. A "candy fruit slice" is a 15 g / 50 cal piece on the current Brach's label (older label 19 g / 65 cal) — state which slice weight the rate uses.
- Values: lo mein USDA FNDDS NFS 121 kcal/100 g (1 cup 200 g = 242), with chicken 130 (1 cup 200 g = 260), beef 129, pork 138; SR Legacy vegetable lo mein 121, 1 order 741 g = 897. Orange chicken USDA FNDDS/SR Legacy 262 kcal/100 g (1 cup 252 g = 660; 1 order 648 g = 1,698; 3 pieces 63 g = 165); Panda Express Original Orange Chicken 490 kcal per 5.7 oz (162 g), ~303 kcal/100 g — COMPARABLE ONLY, never Ming Hing's value. Brach's Orange Slices current label 3 pieces (45 g) = 150 kcal, 50 cal per 15 g slice, ~333 kcal/100 g; older label 2 pieces (38 g) = 130 kcal. Takeout pint filled ~300-400 g, quart ~600-800 g. Ming Hing (100 E Market St, Orrville): no published nutrition anywhere checked Dec 4-5, 2026; DoorDash C25 Orange Chicken $13.50 (combination plate), C5 Chicken Lo Mein $12.15, 77. Chicken Lo Mein (Pint) $8.55.
- All in saved-foods: restaurant lo mein and orange chicken USDA rates above; Brach's Orange Slices 50 cal per 15 g slice (current label); Ming Hing no-nutrition finding.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 57 — Dec 5 dinner, Julia's potato crust eggs dish + ketchup, a dozen grapes, 8 lil smokies (text only, no photo)

- Quick estimate ~600; Judge-ruled 705 (range ~595-790), confidence LOW, Judge SPAWNED (gate met: 4+ shared NEED lines + a Round 2 dispute over the eggs-dish internal breakdown). Delta +105 / +17.5%, MATERIAL at meal level; smokies +79 / +35.1% material on both tests; ketchup +20.0% on % only (+10 cal). Seats converged tightly in Round 2 (705/705/709, spread 4 cal), all medium.
- Lessons:
  - A per-link label rate beats a recalled pouch rate: the brief's ~140 cal per 4 links (~35/link) understated the current Lit'l Smokies label, 190 cal per 5 links (38/link); 8 links are 304 cal, not ~225 — the smokies alone were +79 cal (+35%), the whole meal-level material flag.
  - A component build-up must fit inside its own total: Portions' 2 eggs (144) + 1 oz cheddar (114) = 258 left only ~42 cal for the entire crust plus butter/oil, failing plausibility against the frozen hash-brown rate (81-82 cal/100 g) — the ~300 total stands on the recipe comparators, but that breakdown cannot stand; either the cheese is less ("a little cheese") or the dish is above 300 cal.
  - Grape weight is the load-bearing fact for a count-based fruit: 4.9 g/grape (FDC 174683) gives a dozen at 58.8 g ≈ 41 cal; the 7 g/grape supermarket figure gives ~84 g ≈ 58 cal. The seats swapped positions on this in Round 2 (Dimensions conceded up to ~45, Photo Comparator conceded down to ~41) — the Judge ruled the grounded 4.9 g figure.
  - A variant claim needs a pack source: Portions R2 claimed "no Cheddar variety value is in the brief or evidence pack" — the pack lists Cheddar Lit'l Smokies at 180 cal per 5 links; the Judge caught it. (Cheddar for 8 = 288, -16 vs original — immaterial, but the claim was wrong.)
  - Convergence on a total is not convergence on the build: all three seats ruled 705-709, but the eggs-dish internal breakdown disagreed; the Judge ruled LOW on the 4+ shared NEED lines despite total convergence (Case 38 NEED-count test, re-confirmed).
  - A serving-weight change moves the rate: Lit'l Smokies went from 50 g per 5-link serving (older USDA Branded, 170 cal) to 60 g (current label, 190 cal) — an old per-serving rate understates by 20 cal per 5 links.
- Values: Hillshire Farm Lit'l Smokies original 190 cal per 5 links (60 g), 38/link, 8 = 304; Beef 200 per 5 links (320 for 8); Cheddar 180 per 5 links (288 for 8). Heinz regular ketchup 20 cal/Tbsp; Heinz No Sugar Added 10 cal/Tbsp; Hunt's 20 cal/Tbsp. Grapes FDC 174683 69 cal/100 g, 4.9 g/grape (dozen 58.8 g ≈ 41 cal); red seedless FDC 2346412 77.2 cal/100 g; green seedless FDC 2346413 ~72 cal/100 g; 7 g/grape supermarket figure gives a dozen ~84 g ≈ 58 cal. Egg FDC 171287 72 cal/large. Cheddar FDC 173414 113-114 cal per 1/4 cup (28 g). Frozen shredded hash browns 81-82 cal/100 g unprepared; cooked/fried 219-265 cal/100 g. Hash-brown crust quiche/frittata comparables: Taste of Home 263 cal/piece (9-in pie, 2 eggs, 1 cup ham, 1 cup cheddar, 1/3 cup butter); RecipeTin Eats Quiche Lorraine 311 cal/serving (174 g, serves 8); Drool potato-crust frittata 380 cal/serving (serves 4). Dinner 705, day 1,210 of 2,140, 930 remaining.
- All in saved-foods: Lit'l Smokies label rates by variety (original 190, Beef 200, Cheddar 180 per 5 links); ketchup rates by brand/variant (Heinz regular 20, No Sugar Added 10, Hunt's 20 per Tbsp); grape per-grape weight 4.9 g (FDC 174683) vs 7 g supermarket figure; hash-brown crust quiche/frittata comparable range 263-380 cal per serving.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).
- CORRECTION (Pete, Dec 5, 17:12 EST): BBQ sauce on smokies ~50 cal (assumed 2 Tbsp); quiche one slice at 1/8 of a 9x13 pan = 250 cal (200 cal/slice is the 1/10-pan slice — a fraction needs the right denominator). Dish 300 -> 250, sauce +50, net 0: dinner 705, day 1,210 of 2,140, 930 remaining.

## Case 58 — Dec 5 snack, rum and coke + crackers + buffalo chicken dip (photo + Pete-stated quantities)

- Quick estimate ~490; Judge-ruled 536 (range ~505–570), confidence LOW, Judge SPAWNED (gate met: meal-level materiality flips on the 8-cal dip difference, 536 = +9.4% vs 544 = +11%; 4+ shared NEED lines). Delta +46 / +9.4%, NOT material at meal level (inside by 3 cal, call not robust); dip +39 / +17.3% material on % only. Seats converged tightly in Round 2 (536/536/544, spread 8 cal), two medium, one low-medium.
- Lessons:
  - A midpoint is arithmetic, not a vibe: Portions' Round 1 "~140 cal per 1/4 cup midpoint" between light 100 and full-fat 164 was wrong — the true midpoint is 132; the 16-cal error accounted for essentially the whole Round 1 spread (552 vs 530/536). Check midpoint arithmetic before crediting a central.
  - Splitting a difference with an admitted error is still an error: Photo Comparator's 272 averaged the correct 264 midpoint with Portions' admitted 140 error (136 cal per 1/4 cup) — no pack source supports 136; the Judge ruled 264.
  - Visible cheddar is direction-only: strands show cheese is present, but nothing in the pack ties a cheddar topping to the full-fat end of the rate range; a direction claim without a quantified increment cannot move the central.
  - A diameter can rule out a volume even when it cannot fix it: a 1/4-cup spread over a 4.7-in mound would be ~0.2 in thick, implausibly thin — that rules out 1/4 cup as central and narrows the volume to ~1/2 cup, though thickness and recipe stay open.
  - Agreement on a count is a fact; agreement on an assumed pour is not: 12 crackers counted by visual grounding vs the 1.5 oz rum central adopted identically by all three seats — convergence on one assumption is not three independent confirmations.
  - Materiality can flip on a rounding-scale difference: 536 (+9.4%, inside) vs 544 (+11%, over) — an 8-cal dip difference flips the meal flag; the Judge ruled NOT material but called the call not robust (3 cal inside the threshold).
  - An unaddressed pack tension stays open: the pack's typical 160–200 cal per 1/4 cup range vs the 132 midpoint — no seat addressed it; the Judge flagged it as an open question rather than resolving it.
- Values: Wheat Thins Original 140 cal per 16 pieces (31 g), 8.75 cal/cracker; Triscuit Original 120 cal per 6 crackers (28 g), ~20 cal/cracker. Buffalo chicken dip per 1/4 cup: light/Frank's 100, crockpot ~134, FatSecret Frank's 144, full-fat Wholesome Yum 164, typical range 160–200; per 1/2 cup 200–328, midpoint 264; generic 200 cal/100 g. Regular Coca-Cola 140 cal per 12 fl oz, ~11.7 cal/fl oz, 39 g sugar. Rum 80-proof USDA FDC 174817, 231 kcal/100 g, 97 cal per 1.5 fl oz shot, ~64.7 cal/fl oz; 100-proof 124 cal per 1.5 oz. No USDA standard entry for buffalo chicken dip; no USDA record for spiced rum. Snack 536, day 1,746 of 2,140, 394 remaining.
- All in saved-foods: Wheat Thins vs Triscuit per-cracker rates (8.75 vs ~20 — brand identity is a >2x lever); buffalo chicken dip rates by recipe (light 100, crockpot 134, FatSecret 144, full-fat 164 per 1/4 cup); Coke 11.7 cal/fl oz; 80-proof rum 64.7 cal/fl oz.
- Status: council complete; MFP logged and verified (snack 535, day 1,745 of 2,140, 395 remaining). VALIDATION CORRECTION (Judge, Dec 5, 23:01 EST): dip 264 -> 315 (snack 586, day 1,796 of 2,140) — material item error (+51, +19%); rum, Coke, crackers all STAND. MFP fix requires delete-and-re-add of the custom food at 315.
- Validation lesson: a midpoint is only as good as its anchors — the 132 midpoint paired a light anchor against the LOW end of the full-fat range (Wholesome Yum 164, ranch seasoning not dressing), not the full-fat midpoint (~175); and a 50/50 light/full-fat weight needs evidence, not symmetry — the standard homemade default is full-fat, and visible cheddar rules out the no-cheddar recipes that anchored the light side, though cheddar alone does not prove full-fat (lighter WellnessZing also has cheddar at 95/1/4 cup). The Judge's 3:1 full-fat weighting (~157/1/4 cup) is the corrected central.

## Case 59 — Dec 5 snack addition, 2 more crackers with dip (text only, Pete-stated quantities)

- Quick estimate ~95; Judge-ruled 70 (range ~57–97), confidence MEDIUM, Judge SPAWNED (gate met: Photo Comparator low; the load-bearing dip volume per cracker is unmeasured and the brief's ~1 Tbsp/cracker central was contested by the pack). Delta −25 / −26.3%, MATERIAL at meal level; dip −23 / −30.7% material on % only. Seats converged in Round 2 (57–70/70/70).
- Lessons:
  - A person's own same-evening observed ratio outranks generic serving guides: Pete's 0.67 Tbsp dip per cracker tonight (8 Tbsp over 12 crackers, same dip, same cracker, same evening) beat the generic 0.125–0.5 Tbsp/cracker serving ratios as the portion reference — all three seats moved from ~57 to ~70 on it.
  - The brief's central case can be the error: the ~1 Tbsp-per-cracker central had no dipping source behind it — no source in the pack states 1 Tbsp per cracker as a typical dipping load; the only 1-Tbsp-per-cracker figure was a spooned caramel topping, not dipping. A central case needs a source, not just symmetry between levers.
  - A weight ratio is a plausibility check on a dipped load: 1 Tbsp dip (~15 g) is ~8x one Wheat Thin (~1.9 g) — a thin flat cracker carrying 8x its own weight in dip is a heavy load, and no weighed adhesion study exists to set the limit, so it bounds but does not rule out a heaped/spooned load.
  - An average is not a per-serving measurement: Pete's 0.67 Tbsp/cracker is an average over 12 crackers; the final two could be lighter (scraping the bowl) or heavier (a heaped last scoop) — the average sets the central, the tail stays open (B ~97, C ~136).
- Values: Wheat Thins Original 140 cal per 16 pieces (31 g), 8.75 cal/cracker (Mondelēz SmartLabel, 2026-12). Buffalo chicken dip settled rate ~157 cal per 1/4 cup (~39.3/Tbsp) from Case 58 validation — NOT re-derived here; the pack's recipe panels cluster 164–220 per 1/4 cup, USDA branded dips imply ~75–120, so the settled 157 stays low-to-plausible against recipes and high against branded dips (tension noted, not resolved). Dip-per-cracker serving ratios: SnackWorks 0.125–0.4, KitchPrep 0.25–0.33 (table to 0.5–0.67), Ritz 0.33, HandyChef cracker bite 0.5 Tbsp.
- All in saved-foods: dip-per-cracker ratios (generic 0.125–0.5 Tbsp/cracker; Pete's own tonight 0.67) — the person's own observed load is the reference when it exists.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 60 — Dec 6 breakfast + lunch, sugar-free mocha + tuna sandwich on Meijer asiago bagel with 1 oz gouda (text only, Pete-stated quantities)

- Quick estimate breakfast 98, lunch ~470; Judge-ruled breakfast 98 (settled), lunch 622 (range 487–632), confidence LOW, Judge SPAWNED (gate met: Photo Comparator low; three load-bearing facts unestablished — tuna dressing type, tuna portion, bagel weight/label; range spans 145 cal). Delta lunch +152 / +32.3%, MATERIAL at meal level; bagel +60 / +26.1% and tuna salad +91 / +65.0% material on % only. Seats converged in Round 2 (622/622/622).
- Lessons:
  - A quick estimate can be wrong on the same item twice over: the bagel was priced at the 94 g plain Meijer bagel (230) instead of the 113 g asiago (290), and the tuna salad at the mayo-type rate (~129) instead of real-mayo (~231) — two independent wrong-rate errors in one sandwich, each material on %. Check the gram weight and the dressing type before pricing a bagel sandwich, not just the item name.
  - A range bound must fit inside the pack's build-up: Photo Comparator's Round 1 range (600–670) was rebutted because 670 exceeds the pack-maximum build-up (300+231+101 = 632) and a 600 floor excludes the valid low-end combination (257+129+101 = 487). A range whose ends cannot be built from the pack's own rates is not a range.
  - An analogue is a cross-check, not quantitative support, when the pack lacks the swap's terms: the Meijer 193 g tuna sandwich (459–481 kcal) cannot support a bread-to-bagel swap because the pack gives no wheat-bread weight, calories, or macros inside it. Both seats rebutted the swap arithmetic on the same ground.
  - A "not complete" page is not a proven transcription error: Portions read the Open Food Facts 257-cal bagel as an error; Dimensions held it as the low end because the pack only marks the page "not complete" and asiago comparators span ~256–282 cal/100 g — 227 cal/100 g is the low end, not a demonstrated error. The Judge kept 257 as the low end. Absence of a corroborating label is not evidence of a wrong label.
  - The brief's own FDC code can be the error: the brief cited FDC 173416 for gouda; the Researcher found no source links 173416 to gouda and every direct gouda citation points to FDC 171241. Check FDC codes before citing them (Case 50 precedent: 167927 was toaster pastries, not tortilla chips).
- Values: Meijer asiago bagel (Markets of Meijer, UPC 041250152576) 113 g, contested 257 (OFF transcription, 227/100 g) vs 290 (CalorieKing/CarbManager) vs 300 (FatSecret/EatThisMuch) — no direct Meijer.com page or USDA Branded FDC ID found; Meijer plain bagel 230 cal per 94 g (UPC 041250645221). Tuna salad: USDA FNDDS FDC 2706828 real mayo 194 kcal/100 g (1/2 cup = 231) vs FDC 2706830 mayo-type dressing 108 kcal/100 g (1/2 cup = 129) vs FDC 2706829 light mayo 106 kcal/100 g; plain canned light tuna in water FDC 171986 116 kcal/100 g (no salt) / FDC 173709 86 kcal/100 g (salted). Typical deli tuna-salad sandwich portion ~4.25 oz (~120 g) / ~1/2 cup. Meijer tuna salad on wheat bread sandwich UPC 708820529359, USDA Branded 2626930: 1 sandwich (193 g) = 481 kcal (second variant 459 kcal). Gouda: USDA SR Legacy FDC 171241, 356 kcal/100 g, 101 kcal per 1 oz (28.35 g); 100 kcal per 28 g label ounce.
- All in saved-foods: Meijer asiago bagel rates and the tuna-salad dressing-type fork — to be added after Pete confirms the tuna type and bagel label.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).
- Validation follow-up (Dec 6, 13:19 EST, validation council, CONFIRMED — no Judge, seats converged): (1) A single dressing change alone flips the verdict — light mayo alone drops lunch to ~517 (-104) and mayo-type alone to ~520 (-101); this rebuts the pre-logging framing that the low end needed both contested low ends at once. (2) The 257 bagel low end is weaker than Case 60 left it — its implied density (227 kcal/100 g) sits 15.6% below the label-verified Marketside density (269 kcal/100 g), and Open Food Facts' near-zero salt/sodium fields mark the transcription as not credible. (3) The tuna volume was never stated or measured — the logged 0.5 cup is a logging assumption, not a Pete-stated dimension, and a plated photo would not reliably settle it without a visible scale and depth. (4) The "Tuna Salad Sandwich Style" ~227 per 0.5 cup corroboration cited in the pre-logging pack could not be re-established — the Researcher searched the exact phrase and found no such Meijer product; the FDC 2706828 rate itself stands, only that corroboration is now unsupported. (5) FDC 173416's identity remains unverified (searched, no relevant USDA result) — still known only as "does not apply to gouda."

## Case 61 — Dec 6 snack, smoked pulled pork and veggies (photo, no stated weight)

- Quick estimate ~430; Judge-ruled 450 (range 370–580), confidence LOW, Judge SPAWNED (gate met: two seats low both rounds; 4+ shared NEED lines — bowl variant, pork weight, mushroom identity, oil quantity; range spans 210 cal). Delta +20 / +4.7%, NOT material. Seats converged on centrals in Round 2 (445/455/475) but not on the range.
- Lessons:
  - The skill's own scale reference can be the error: the "~2.4 cups to the brim" cereal-bowl figure matches the Pfaltzgraff Filigree SUPER variant (20 oz = 2.5 cups), not the standard bowl (12 oz = 1.5 cups) — a ~60% capacity overstatement if the bowl is standard. A tableware scale figure needs its variant nailed down once from the physical piece (measure diameter/height: 6 in x 2 in = standard, 6 5/8 in x 2 3/8 in = Super), not carried as a single number. The brief's 2.4-cup figure survived unchallenged into the council; only the Researcher caught it.
  - An aggregator rate without an FDC anchor is not a USDA rate: "Sauteed Mixed Peppers 77 kcal/100 g" traces only to EatBetter (Oct 19, 2026) with no FDC ID; the USDA rows bracket it widely (FNDDS fat-added 59 vs SR sauteed red/green 116–133). The Judge's pepper rate (85) is a midpoint of the bracket, not a label value. And "78 kcal/100 g" for green pepper+onion is likely a per-cup value misread as per-100 g (~54–59/100 g per FNDDS 2710011). Check the unit before citing a rate (Case 42 precedent: check rate units before using a figure).
  - FDC 169251 is raw mushrooms (22 kcal/100 g), not cooked — the cooked 28 belongs to boiled/drained FDC 169252, stir-fried no-fat is FDC 169253 at 26, cooked-with-oil is 70. Check the FDC description, not just the number (same class as Case 50's 167927 toaster-pastries error and Case 60's 173416 gouda error).
  - Do not double-count an ambiguous item: Portions priced the dark pieces as mushrooms in Round 1 while also counting the full pork volume, then dropped the mushroom line to 0 in Round 2 rather than counting bark as both pork volume and mushrooms. An unidentified piece gets one identity, not two — and the Judge's middle course (30 g assumed mushrooms, 21 cal) is an expected value across the identity uncertainty, not a confirmed fact.
  - Convergence on a central is not convergence on the range: seats converged on 445–475 in Round 2, but the range stayed 370–580 because the bowl variant was unresolved — and >2 open NEED lines still cap confidence at LOW (Case 57/Case 53 precedent). A tight central with a wide range is a low-confidence verdict, not a medium one.
- Values: cooked pork shoulder lean+fat FDC 168259: 269 kcal/100 g (229/3 oz, 23.1P/18.9F); whole shoulder lean+fat FDC 167844: 292; lean only FDC 167846: 230; FDC 168261 lean only braised 233 (roasted analogue 232). Smoked pulled pork branded: Hormel Austin Blues 290/100 g, Saucy Blues with sauce 250, H-E-B 235, generic 250 — no USDA smoked entry. Sauteed peppers: FNDDS fat-added FDC 2710011: 59/100 g; no-fat FDC 2710010: 37; SR sauteed red FDC 168550: 133; SR sauteed green FDC 170024: 116. Raw red bell pepper FDC 170108: 26/100 g; raw yellow 27. Mushrooms: raw FDC 169251: 22; boiled FDC 169252: 28; stir-fried no-fat FDC 169253: 26; cooked with oil: 70/100 g. Olive oil FDC 171413: 40 kcal/tsp. Pulled pork density: 140–225 g/cup (fine 140, medium 170, coarse 200, chopped 225; sauced branded 242 g/cup); 170 g/cup = 0.72 g/mL. Filigree bowl: standard 12 oz = 1.5 cups (6 in x 2 in); Super 20 oz = 2.5 cups (6 5/8 in x 2 3/8 in); Deep 24 oz = 3 cups.
- All in saved-foods: smoked pulled pork shoulder rates and the Filigree bowl variant question — to be added after Pete confirms the bowl variant (measure the bowl once) and the mushroom identity.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 62 — Dec 6 dinner, small red apple (text only, Pete-stated quantities)

- Quick estimate ~80; Judge-ruled 77 (range 77–93), confidence MEDIUM, Judge SPAWNED (gate met: one seat low in Round 2; genuine disagreement on the range top, 87 vs 93, and on confidence). Delta −3 / −3.8%, NOT material. All three seats held 77 in both rounds — the dispute was the range and confidence, not the central.
- Lessons:
  - The brief can be the error twice over in one item: the "2-1/4 in" diameter came from a diabetes-exchange serving-size list, not FDC (USDA small is 2-3/4 in, 149 g), and the "52–57 kcal/100 g" red-variety range was wrong under every USDA dataset (SR Legacy 57–63; Foundation specific 54.9–58.2; Foundation general 61–65) — the 52 is the generic apple, not any variety. Research caught both before the debate; the brief is not a source. When the brief carries a rate and a size, verify both against the pack before the seats argue over them.
  - A variety effect and a weight effect are two variables, not one: at fixed 149 g the red-variety rate adds only +5 to +10 kcal (82–87, within 15%); the 89–93 kcal SR Legacy variety-small figures add a heavier small weight (157–158 g) on top of the higher rate. Mixing them inflates the counter by 7–9 kcal. Hold weight fixed when isolating the rate effect — the same discipline as Case 41 (a density swap is not a weight-fixed swap).
  - Convergence on a central is not convergence on the range, and it is not high confidence: all three seats held 77 in both rounds, yet two seats widened the range to 77–93 and confidence fell (Portions high → medium, Photo medium → low). The Judge ruled MEDIUM because the range disagreement was unresolved — a tight central with a range crossing the material-error threshold is a medium verdict, not a high one (Case 57/61 precedent).
  - A USDA-published portion value beats the arithmetic: 149 × 52 / 100 = 77.48 rounds to the USDA-published 77; the minority "78" on secondary pages is a rounding-up error with no USDA source. And FNDDS survey-composite sizes (small = 165 g at ~61 kcal/100 g) must not be mixed with the SR Legacy generic record — different datasets, different size scales (same class as Case 60's 173416 gouda error and Case 50's 167927 toaster-pastries error: check the dataset and the description, not just the number).
- Values: FDC 171688 apples, raw, with skin: 52 kcal/100 g; small 149 g / 2-3/4 in = 77; extra small 101 g = 53; medium 182 g = 95; large 223 g = 116; 1 cup slices 109 g = 57. SR Legacy varieties: Gala FDC 168204 57; Red Delicious FDC 168201 59; Fuji FDC 167793 63; Golden Delicious FDC 168202 57; Granny Smith FDC 168203 58 kcal/100 g. Variety small portions: Gala 157 g = 89; Red Delicious 158 g = 93; Golden Delicious 129 g = 74; Granny Smith 144 g = 84. Foundation specific factors: Fuji FDC 1750340 58.2; Red Delicious FDC 1750339 55.6; Gala FDC 1750341 54.9; Honeycrisp 54.0; Granny Smith 53.0. Foundation general factors: Fuji 64.7; Red Delicious 61.8; Gala 61.0. Foundation variety records publish only a 140 g RACC portion. FNDDS "Apple, raw" FDC 2709215: small 165 g at ~61 kcal/100 g — do not mix with FDC 171688.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 63 — Dec 6 dinner addition, small plate of lo mein and orange chicken (text only, Pete-stated quantities)

- Quick estimate ~620; Judge-ruled 483 (range 483–621), confidence LOW, Judge SPAWNED (gate met: low confidence in Round 2 from two seats; material A-vs-B disagreement, 138 cal, in Round 1). Delta −137 / −22.1%, MATERIAL at meal level; both items material on % only. All three seats converged on B in Round 2 after two started at A — convergence by concession, not by measurement.
- Lessons:
  - A "small plate" is ruled from the portion rows that exist, not the portion you scale to: A's 1.25 cups of lo mein had no USDA portion behind it — the only FNDDS row for chicken lo mein is 1 cup (200 g). An unanchored 0.25-cup increment is not a central case, it is a guess with a decimal. Same class as Case 45 (45 g treated as 1/4 cup) — check the portion row before scaling.
  - A container anchor is not a plate anchor: the 12–14 oz filled-pint range describes a takeout container; the small/side container range is 8–12 oz. Using the pint to defend A was the Round 1 error Dimensions conceded in Round 2. Match the anchor to the vessel Pete named.
  - Convergence by concession is not convergence on facts: all three seats landed on B, but the move was driven by two anchor arguments, not by any new measurement — the portions are still unmeasured, which is why the Judge ruled LOW despite full convergence (Cases 53/56/57 precedent: convergence on shared assumptions is not convergence on facts).
  - A children's-meal serving is an anchor, not a floor: the Panda Cub Meal 4 oz orange chicken is real, but it does not set a minimum for a small plate — and the same table's 2.3 oz chow mein cuts the other way. One row of a table cannot be read as a bound while ignoring the row next to it.
  - The quick estimate can be wrong on portions while right on rates: both settled rates were correct and unchallenged; the entire −137 cal delta came from portion size (1.25 cups + 4 oz vs 1 cup + 3 oz). When rates are settled, the portion is the whole ruling — spend the debate there.
  - NOTE: the first Judge completed but its full text was never delivered to the coordinator (only a preview, which agreed: seats converged on B in Round 2, A retained as the plausible upper bound); the verdict recorded here is from a second, clean-context Judge spawned with identical inputs, whose ruling matches the first Judge's delivered preview. If a Judge's full text goes missing again, re-spawn rather than ruling from the preview alone.
- Values: FDC 2708803 lo mein, with chicken: 130 kcal/100 g; 1 cup 200 g = 260; variants per 100 g: pork 138 (2708801), beef 129 (2708802), meatless/NFS 121 (2708799/2708798), shrimp 121 (2708800). FDC 2706443 orange chicken: 262 kcal/100 g; 1 cup 252 g = 660; FNDDS portions: quantity not specified 189 g, 1/2 chicken breast with sauce 134 g, thigh 85 g, leg 156 g, drumstick 71 g, wing 47 g. SR Legacy FDC 167679 orange chicken: identical 262 kcal/100 g; 1 order 648 g = 1,698; 3 pieces 63 g = 165. Panda Express table 2026-11-21: Original Orange Chicken 560 kcal / 6.2 oz; Chow Mein 520 / 12 oz; Cub Meal orange chicken 360 / 4 oz, chow mein 100 / 2.3 oz. Small takeout containers 8–12 oz (side dish); pint usually filled to 12–14 oz of food. Sharing guidance (not a standard): noodles/rice 0.5–1 cup per person as a side with multiple dishes, 1 cup lo mein per person, 1–1.5 cups for a main dish.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 64 — Dec 6 dinner addition 2, 5 jelly wreaths, Pete-stated 200 cal (text only, Pete-stated quantities)

- Quick estimate 200 (Pete-stated); ruled 200, confidence MEDIUM, Judge NOT SPAWNED (gate not met: medium confidence, seats converged 200/200/200 both rounds, no material disagreement). Delta 0 cal (0%), NOT material. Pete's stated figure matched the candy labels exactly (Schnucks/Palmer 40 cal/piece).
- Lessons:
  - The brief can be the error: it assumed a wreath COOKIE, but "jelly wreath" is a candy name first — the gummy/jelly candy is the primary product and Pete's 40-cal figure matches its labels exactly. When a name covers two foods, check the name's primary referent before pricing the assumed one (Case 62 precedent: the brief wrong twice in one item).
  - Pete's stated figure can match the label exactly (Case 46 precedent reaffirmed): his 200 = 5 × 40, and Schnucks/Palmer labels are 40/piece. When his stated figure and the label agree, the ruling is settled; do not re-derive.
  - Identity changes macros, not the total, when the total is Pete-stated: candy macros ~45-50C/0F/0P vs cookie macros ~27-29C/7-8F/2-2.5P at the same 200 cal. Record both macro sets with the identity assumption; do not silently log one.
  - A bulk-count weight is not a corroboration of a serving weight: ~35/lb ≈ 13.0 g is 8-18% above the 11-12 g label serving weights and widens the range to 183-223 rather than tightening it (Dimensions' Round 2 rebuttal). Treat a count-derived weight as a range check, not a confirmation.
  - Absence of a found record is not proof none exists: Portions' "no distinct USDA record for a wreath cookie" was rebutted — the pack lists it as COULD NOT ESTABLISH. A search that didn't surface a record is not a finding that it doesn't exist.
  - Weight alone does not settle density: a 20 g piece is ~67 cal as candy (333 cal/100 g) but ~93-103 cal as a butter/shortbread cookie (467-514 cal/100 g) — identity, not weight, is the decisive fact (Portions' Round 2 rebuttal). One measurement settles identity only if you know the density.
  - Convergence with one shared NEED line is still medium: all seats agreed on 200 in both rounds, but the identity NEED (candy vs cookie) remains open, so confidence stays medium — the total is settled by Pete's ground truth plus exact label corroboration, the macros are not.
- Values: Jelly wreath candy (USDA Branded Foods): Schnucks 120 cal per 3 pcs (35 g) = 40/piece, 11.7 g, 343 cal/100 g, 0F/0P/30C per 3 (sugars 17 g); Palmer 120 per 3 (36 g) = 40/piece, 12 g, 333 cal/100 g, 0F/0P/30C per 3 (sugars 26 g); generic 150 per 4 (44 g) = 37.5/piece, 11 g, 341 cal/100 g (sugars 24 g); Weis 120 per 40 g, 300 cal/100 g; Blain's 80 per 24 g, 333 cal/100 g, Cherry & Lime 80 per 2 = 40/piece, 12 g; Eillien's 38 cal per wreath, 9 g carbs, 0F/0P; bulk ~35/lb ≈ 13.0 g each. 5 candies at 200 cal: ~45-50C (sugars ~28-43 g), 0F, 0P. Baked wreath cookie: Trader Joe's Dutch Assorted 160 per 3 (33 g) = ~53 each, 11 g, 485 cal/100 g; US Foods Holiday Wreath Butter Cookie 110 each, 5F/13C/1P, ~20.6 g; Taste of Home Jam-Filled Wreaths 166 each, 7F/25C/2P; USDA butter cookie FDC 172819: 467 cal/100 g; USDA shortbread FDC 2707964: 514 cal/100 g, 103 per small 20 g cookie; jelly-filled bakery cookies 150-170 each (38 g); thumbprint analogues 95-110 each. Inlivo 0-cal entry for jelly wreaths is broken data — ignore.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 65 — Dec 6 late addition, 1 chocolate caramel, Pete-stated 100 cal (text only, Pete-stated quantities)

- Quick estimate 100 (Pete-stated); ruled 100, confidence MEDIUM, Judge NOT SPAWNED (gate not met: medium confidence, seats converged 100/100/100 both rounds, no material disagreement). Delta 0 cal (0%), NOT material. Pete's stated figure matched three exact per-piece labels (Hershey's, Mrs. Call's, Private Selection).
- Lessons:
  - Pete's stated figure can match the label exactly — three times over (Case 46 precedent reaffirmed): Hershey's Milk Chocolate Caramels prints "100 calories per 1 piece" on the bag; Mrs. Call's 100 cal per 23 g piece (FDC 1978505); Private Selection 100 cal per 24 g piece. When his stated figure and the label agree, the ruling is settled; do not re-derive.
  - Plausibility is not likelihood: three exact 100-cal matches prove the figure is possible, not that it is the piece Pete ate — the common 8-26 g cluster at 4.3-5.0 kcal/g spans ~34-130 cal and contains the 70-78 cal class and the 130 cal class too (Portions' Round 2 rebuttal of Photo's "high" confidence). A seat claiming high confidence from label matches alone is overstating; the brand is the likelihood evidence, and it is missing.
  - A back-calculated weight is not an independent measurement: "20-23 g lands at ~90-115 cal" is circular when 20.0-23.3 g is what you get by dividing 100 cal by 4.3-5.0 kcal/g (Dimensions' Round 2 rebuttal). The weight-anchored label values (Mrs. Call's 23 g, Private Selection 24 g) are the independent evidence; the reverse check only shows consistency.
  - Being inside a wide range does not discriminate: 100 cal sits inside the ~34-130 cal common-cluster range, but so do the 70-75 cal and 130 cal classes (Photo's Round 2 rebuttal of Dimensions). A range-membership argument cannot pick between options A, B, and C — only a weight-anchored label or the brand can.
  - An outlier size class is a real counter, not a disproof: Russell Stover 57 g / 270 cal is outside the common 8-26 g cluster (more than twice its top), so it is less portion-relevant than the 15 g and 26 g classes inside/at the edge of the cluster — but it cannot be excluded without a brand or weight (Dimensions' and Portions' Round 2 agreement). Rank counters by cluster membership, do not drop them.
  - Macros need their own evidence: the pack carried calories and weights only, so all three seats flagged macros as NEED and the ruling carries no macro split. Do NOT invent macros for a Pete-stated total; the MFP entry used supplies them and validation checks them.
- Values: Hershey's Milk Chocolate Caramels 100 cal per 1 piece (bag print, GIANT label transcription, Dec 2026; piece weight not stated); Mrs. Call's Milk Chocolate Caramels with Sea Salt 100 cal per 1 piece (23 g), 435 kcal/100 g, USDA FDC 1978505; Private Selection Milk Chocolate Sea Salt Caramels 100 cal per 1 piece (24 g), retailer label transcription, Dec 2026 (dark also 100 cal, 24 g); Taste of Inspirations Dark Chocolate Caramels with Sea Salt 110 cal per 1 piece (24 g), 458 kcal/100 g, USDA FDC 1948195. Small class: Ghirardelli Milk Chocolate Caramel Squares 70 cal per 1 square (15 g), 467 kcal/100 g, USDA FDC 1960806, vs 75 cal per square on current retail labels (150/2 squares); Lindt LINDOR Salted Caramel ~73 cal (U.S. label 220/3 truffles), 78 cal (12.5 g, UK basis). Large class: Dove Large Promises 130 cal per 1 piece (26 g); Russell Stover Caramel 270 cal (57 g), Caramel Heart 160 cal (35 g), Ornament Caramel 170 cal (37 g). Small pieces: Rolo 27-28 cal per 1 piece (6 g); Werther's Chocolate Covered Caramels 40 cal (9 g); Dove Promises standard 40 cal (8 g); Ghirardelli Holiday Collection 60 cal/piece. Energy density ~4.3-5.0 kcal/g across the class.
- Status: council complete; MFP logging pending (staged to the main chat's diary window).

## Case 66 — Dec 7 dinner, fusilli with creamy white sauce, cucumber, roasted asparagus (photo)

- Quick estimate ~595 (with asparagus); Judge-ruled 685 (range 540-860), confidence LOW, Judge SPAWNED (gate met: seat spread 705/845/900, material disagreement). Pete's sauce answer re-ruled the sauce 325 → ~280, dinner ~640; logged 630 after the cucumber entry came in at 16. Delta vs quick +35 / +5.9%, NOT material at meal level (the 685-vs-595 +15.1% WAS material before the correction). Validation Judge SPAWNED, verdict: 630 STANDS, no correction.
- Lessons:
  - A blended ruling is not a rate: the Judge's sauce 325 was a blend across jarred (~180 at 0.5 cup) and homemade-cream (~522-714) identity uncertainty. When Pete resolved the identity, the blend had to be replaced by the milk-based homemade rate (~280), not kept. A blend across unresolved identities is a placeholder, not a value.
  - Pete's stated identity removes tails, not the central: "homemade butter milk Parm" ruled out jarred (dinner ~500-550) and cream-cheese (dinner ~840-900) — the remaining distribution is the milk-based homemade class (~90-185 cal per 1/4 cup, central ~140). Rule on the class that survives, not the blend that covered all of them.
  - A build-up central needs the yield: the validation build-up (butter 102/Tbsp, whole milk 149/cup, grated Parmesan 421/100 g; batch 526-771 kcal at 1.25-1.5 cup finished yield = 88-154 cal per 1/4 cup) shows the rate is yield-sensitive. Without the finished yield, the rate is a range judgment, not a verified rate. The logged 140 per 1/4 cup sits in the high-ingredient/low-yield corner but inside the range, and the 44-64 cal gap is below the 100-cal item threshold — within-range is not wrong.
  - Circular rate reuse: Dimensions' validation range (170-335 kcal sauce) reused the logged 140 rate — a range built from the value under review cannot validate it. Portions' rebuttal caught it. Check whether a range's inputs include the logged value itself (same class as Case 51's shared wrong arithmetic).
  - Single-lens discipline matters: the pre-logging seats ran full three-lens analyses (depth-2, can_spawn=no) with no round-2 cross-examination, and the shared pasta-density error (221/cup vs USDA 169/cup) survived in all three — the validation council, with true single-lens openings and real cross-examination, caught its own circular rate. Correlated blind spots survive when seats do the same work (Case 53/56/57 precedent: convergence on shared assumptions is not convergence on facts).
  - A verified entry beats the estimate's volume assumption: cucumber logged 16 vs estimated 25 — 1 cup sliced is ~104 g, not ~165 g. The entry is right; the estimate's gram assumption was the error. Same class as Case 45 (45 g treated as 1/4 cup): check the gram weight behind a cup fraction.
- Values: cooked rotini USDA FDC 169737: 158 kcal/100 g, 1 cup 107 g = 169 kcal; Barilla Protein+ cooked 238 per 1.25 cups (~190/cup). Alfredo jarred per 1/4 cup: Classico 50, Bertolli 90, Ragu 90, Rao's 100; Ragu Butter Parmesan 50; Mizkan light Parmesan Alfredo 60; renal cream-cheese+milk Alfredo 124; classic heavy-cream Alfredo ~220. Butter 102 kcal/Tbsp; whole milk 149 kcal/cup; grated Parmesan 421 kcal/100 g. Cucumber FDC 168409: 15 kcal/100 g, 1 cup sliced 104 g = 16 (peeled alternative 12). Asparagus FNDDS fat-added FDC 2709838: 45 kcal/100 g; no-fat 22. Dinner roll ~87 cal.
- Status: council complete; validation complete; LOGGED AND VERIFIED Dec 7, 18:38 EST (this chat's device-browser task, fresh readback): dinner 630, day 1,095 of 1,900, 805 remaining. Validation Dec 7, 18:44 EST: 630 STANDS, no correction.

- CORRECTION DONE AND VERIFIED (Dec 8, 2026, 11:51 EST): pasta identity was assumed regular — Pete later confirmed it was Barilla Protein+ (Dec 8) and approved the update. Regular rotini (254) deleted, Protein+ rotini (285) re-added. Dinner 630 -> 661, day 1,996 -> 2,027. Qualified under the Dec 8 day-aggregate rule (protein +~6 g >= 5 g/day). Lesson: when the pasta is Barilla Protein+, the +~32 at 1.5 cups is a live lever — ask the pasta type up front when the plate shows rotini. Standing rule saved Dec 8: home pasta (not spaghetti) = Barilla Protein+ by default.
## Case 67 — Dec 7 evening snack, Quest bar, trail bologna, cheese, crackers, ranch, broccoli (text only, voice-to-text)

- Quick estimate ~700; Judge-ruled 714 (range 500-930), confidence LOW, Judge SPAWNED (gate met: all three seats low). Logged 711 (Troyer's 134 vs 138 entry math, cheddar 194 vs 193). Delta vs quick +11 / +1.6%, NOT material at meal level. Validation Judge SPAWNED, verdict: values STAND, no calorie correction; Ritz label wrong (value right).
- Lessons:
  - A midpoint value needs a label decision, not just a value: the council ruled crackers at ~16 each (midpoint of Wheat Thins ~9 and entertainment ~23-27) and the logger used the Ritz entry at 16 each — the value is right but the diary now names a brand Pete never stated. A midpoint entry is a value, not an identity; log it as an unbranded/generic custom food unless the brand is confirmed.
  - "Small pieces" is not a weight: the cheese ruling rests on ~12 g/piece, inside the sourced 8-28 g cube range but with no source anchoring a 10-15 g "small piece" standard. A piece count without a piece weight is a range, not a central — the validation widened the range without proving an error.
  - Label rounding is not a ruling error: Troyer's at 69 g calculated 134 vs the ruled ~138 — MFP's per-gram math at the label rate (110/2 oz = 55/oz → 69 g = 134.4). A 4-cal entry-math difference is not a correction.
  - Cross-examination can fail on sourcing, not values: Photo rebutted Portions' "Dec 1 Quest-site check" (the pack says a direct official-page fetch could not be established) and the "Pete-confirmed Dec 2" ranch detail (not in the pack) — both values still stand on current-label rates. Check the pack before citing a corroboration (Case 51 precedent: a shared wrong claim can look like agreement).
  - Correlated blind spots survive even a well-run council: all three seats held (A) both rounds with genuine cross-examination, yet the cheese-piece weight remains unmeasured — the validation is a within-range judgment, not a verified rate (Case 53/56/57 precedent: convergence on shared assumptions is not convergence on facts).
- Values: Quest Chocolate Peanut Butter 190 cal per 60 g bar (20P/22C/9F); older USDA records 200/210 are reformulation-era. Troyer's Trail Bologna 110 cal per 2 oz (55 cal/oz, 200 cal/100 g). Cheddar FDC 173414: 403 cal/100 g, 114 cal/oz; cube sizes 8-28 g (USDA cubic-inch 17 g, Kraft 1-inch cube 28 g). Crackers: Ritz/Town House 16 each, Wheat Thins ~9, entertainment ~23-27. Hidden Valley Original Ranch 130 per 2 Tbsp (current retail label; the 140-cal USDA record is the older label). Raw broccoli FDC 170379: 34 cal/100 g, 1 cup chopped 91 g = 31.
- Status: council complete; validation complete; LOGGED AND VERIFIED Dec 7, 19:54 EST (this chat's device-browser task, fresh readback): snacks 788, day 1,806 of 1,900, 94 remaining. Validation Dec 7, 19:59 EST: values STAND, no calorie correction; cracker label to be relabeled as generic at 32 cal if the brand stays unconfirmed.

- CORRECTION (Pete, Dec 7, 22:00 EST): identity correction — the bar was homemade, not a Quest bar. Lessons:
  - A voice-to-text guess is an identity question, not a fact: "sequester" → Quest was ruled on the stated assumption with the identity as a NEED line, and Pete's "Sounds about right" confirmed the TOTAL, not the brand — a confirmation of the total does not confirm the identity (Case 41 precedent).
  - Geometry bounds the value: at ~5.2 kcal/g, a 2×2×0.5-in bar is ~40-45 g (~208-236 cal); 400 cal would need ~76 g in the same 2.0 in³ volume (~0.87-in thickness). A footprint without a thickness cannot anchor a value — Culinary Hill's 400 cal states the 2-in × 2-in footprint but no thickness.
  - Third-party per-bar figures must be re-derived from the batch: Sally's proportions re-derive to ~5,100 cal/batch / 16 = ~319 per full-batch bar — the published 247 was ~70 low and was rejected. But 319 also has no stated thickness and cannot be applied unchanged to a 1/2-in bar.
  - Macros need their own evidence — the correction entry carries blank macros rather than an invented split (Case 65 precedent).

## Case 68 — Dec 8 breakfast, sugar-free mocha + cherry Oikos Triple Zero + 1/3 cup Nature Valley Protein granola (text only)

- Quick estimate ~328; ruled ~329 (granola range 135-141; total range ~323-363), confidence LOW, no Judge (seats converged 329/329/329). Delta +1 / +0.3%, NOT material.
- Lessons:
  - A council that re-confirms settled values is a valid outcome: all three seats converged on the settled 98/90/141 without re-deriving — convergence on settled values still needs the sources checked (Oikos confirmed exactly by current label transcriptions; granola label contested 270 vs 280).
  - A contested label is a range, not a central: the granola's 2/3-cup label reads 280 on the manufacturer tub and 270 in USDA/retailers — 1/3 cup is 135-141, not a point. Record the range and the source of the contest.
  - An unsupported volume cannot ground a value: Dimensions' "2/3 cup milk (~158 mL)" for the mocha was rebutted — the brief states only "regular size." A figure not in the brief or pack is not evidence (Case 50 precedent: a price claim with no source is inadmissible).
  - The DaVinci flag persists because the settled rate matches NO current label: sauce 45/Tbsp, syrup 0/Tbsp, settled base implies ~11/Tbsp. Until Pete names the bottle, the base stays 98 by decision, not by evidence — and the re-rule values (~132 sauce / down syrup) are stated levers, not corrections.
- Values: sugar-free mocha settled 98 (9C/4F/6P); DaVinci Gourmet sugar-free chocolate sauce current label 90 cal per 2 Tbsp (45/Tbsp, davincigourmet.com, Dec 8, 2026; spec sheet Sep 6, 2023); DaVinci sugar-free syrup 0 cal per 2 Tbsp; Hershey's Zero Sugar syrup 5 cal/Tbsp; Smucker's Sugar Free Chocolate Sundae Syrup 100 cal per 2 Tbsp (50/Tbsp). Cherry Oikos Triple Zero 90 cal (15P/6C/0F). Nature Valley Protein Crunchy Granola: label serving 2/3 cup (65 g) only; manufacturer tub 280 cal, USDA FDC 2560855 + retailers 270 cal; 1/3 cup = 140 (280-label) / 135 (270-label).
- Status: council complete; LOGGED AND VERIFIED Dec 8, 08:27 EST (main chat, fresh readback): breakfast 329, day 329 of 1,900, 1,571 remaining. No whipped cream added.

- CORRECTION (Pete, Dec 8, 08:28 EST): sauce identity resolved — Torani sugar-free syrup, 0 kcal per 2 Tbsp (torani.com, Dec 8, 2026). Lessons:
  - The DaVinci flag was a product-identity question, not a rate question: the settled ~11/Tbsp rate matched no current DaVinci label (sauce 45/Tbsp, syrup 0/Tbsp) because the product was never DaVinci — it was Torani syrup all along. When a settled rate matches no current label for the assumed brand, ask the brand before re-deriving (the council's Dec 8 lever — "DaVinci syrup → mocha down" — pointed at the right class but the wrong brand).
  - A syrup pump is not a sauce pump, but at 0 cal the volume does not matter: Torani SF syrup is 0 cal per 2 Tbsp whether Pete uses 1 pump (0.25 fl oz) or more. A 0-cal ingredient removes the volume question entirely.
  - Immaterial by the thresholds is immaterial: −11 cal (−11.2% item, −3.3% meal) does not trigger a diary correction for Dec 8 or the Dec 3/4/6/7 mochas — but the BASE still changes going forward, because the rate was wrong, not noisy. Record the base change even when the single-day correction is skipped.

## Case 69 — Dec 8 lunch, Barilla Protein+ rotini + alfredo + cucumber (photo)
- Lessons:
  - Pete's mid-council corrections are ground truth and can wholesale replace the brief's core question: the ricotta-vs-cottage debate was closed by his alfredo identification, the spawned ricotta Researcher was discarded before returning anything, and the cucumber portion + marinade were settled by his answers. Relay corrections fast; a council briefed on a wrong identity is still salvageable if the correction lands before the verdict.
  - A warmed second photo confirms rather than moves a volume read: the melted alfredo spread confirmed the ~1/2 cup dollop in all three seats; cross-examination used the melted coverage to bound the sauce range (0.4-0.6 cup) against both the low and high ends.
  - Verify an MFP entry's serving BASIS, not just its calories: the Barilla Protein+ cooked entry's 56 g serving is dry-basis grams (2 oz dry = 190 cal), so the diary's "84 g" for 1.5 servings is 3 oz dry = ~1.5 cups cooked, not 84 g of cooked pasta on the plate (~160 g). Calories and macros matched the ruling; the gram display alone would have looked wrong.
  - A first logging attempt that computes wrong (2 oz -> 289) is caught by the readback and fixed by delete-and-re-add — the success check earns its keep even on a verified entry.
  - Dec 7 dinner implication: Pete's "same as last night's dinner" means Dec 7 dinner's pasta was also Protein+ but was ruled/logged at the regular rate (254) — Dec 7 dinner is ~662, not 630 (+32; +12.6% item, +5.1% meal — below both materiality thresholds, no diary correction; note carried on Record #71 / Case 66).
  - Half a container is a stated portion, not a photo estimate: Pete's "half the container" + "a little balsamic" settled the cucumber line at ~20 with no further debate — stated quantities end the range.

## Case 70 — Dec 8 bar question: measuring one square against the plate (photo, question only)
- Lessons:
  - A size claim that makes the group longer than its container is impossible — check the geometry before any density math: three bars at 4–4.5 in each would be 12–13.5 in end to end, longer than the 10.5-in plate they sit on. Pete's "that can't be six inches if the whole plate edge to edge is 10.5" is a geometry check, and it was right.
  - Count the items first, then size one: the ~480 quick estimate sized ONE bar as if it were the whole three-bar strip (~8.4–8.7 sq in at 5.0 kcal/g). A per-item estimate that accidentally prices the group is the failure mode here.
  - Perspective stretches the subject with the scale: the plate appears stretched vertically in the shot, which stretches the squares too — measure against the plate edge in the same axis, and cross-check with the row length (~5.1 in = ~49% of the 10.5-in edge) rather than a single bar's pixel length alone.
  - A mid-council correction sets direction, measurement sets the number: Pete's "~230, roughly that size" correctly killed the 480 read, but the measured size (~1.7 x 1.65 in, ~130 cal) came out smaller than both 2x2 and his rough figure. Do not convert a correction into a settled footprint — the council still has to measure.
  - Pixel-ratio agreement across three independent reads (~5.1–5.2 in strip) is the cross-check, but no seat independently verified its pixel counts against the image file — note the honest limitation rather than treating agreement as independent measurement.
  - A settled value for one cut does not transfer to another cut from the same batch: the Dec 7 2x2-in bar at ~230 is a larger bar than these photo squares (~2.8 sq in, ~0.40 in thick, ~130). Same recipe, different cut, different number.

## Case 71 — Dec 8 dinner: Judge anchoring on the quick estimate; two-stage logging
- Lessons:
  - A Judge must anchor on the seats' build-up, not the quick estimate: Judge 2 took the quick estimate's bowl (510) as the pre-trim central instead of the seats' component build-up (~545-570: chili 390-400 + cheddar 110 + sour cream 45-60), then applied Pete's -40 trim to it, landing the bowl at 470. The quick estimate is input, not evidence — when the seats' build-up and the quick estimate disagree, the ruling must say which one governs and why. The number here was defensible anyway (chili range + Pete's judgment), so this is a process defect to record, not a value to re-rule.
  - When Pete trims a number, the trim applies to the number he saw: his "a little high but not much" was about the ~510 he was shown, not the seats' ~560. Apply the trim to the shown figure and state the base explicitly.
  - A Judge that invents round numbers is invalid: Judge attempt 1 fabricated R1 centrals (890/905/880), dropped slaw to 115 with no seat support, and claimed ~13 chips — discarded and re-spawned with the actual centrals. Check a Judge's claimed inputs against the debate record before accepting its verdict.
  - Research failure caps the ruling: with browser.search returning 502, the chili rate was brief-only and unverified — confidence MEDIUM at best, and the chili leanness lever stays open. Record the research gap in the log, do not silently treat brief rates as verified.
  - Depth-2 limit is a real constraint: seats and Judges cannot spawn subagents, so the "council" is structured single-model analysis with cross-examination, not independent clean contexts — and seats/Judges appending their own log entries (7 unauthorized entries here) must be removed by the coordinator so only one council record stands.
  - Two-stage logging keeps verification clean: the +4 chips and slaw dip were staged to run only after the first readback confirmed the original three entries, and the second readback then confirmed all five. MFP proration (190 x 0.6/1.35 = 84.4, displayed 84) is a 1-cal display rounding — immaterial, but record it so the 961 vs expected 962 does not look like a missing entry.
  - A verified entry 1 cal off the ruling is not a reason to force it: the Santitas chips entry would have given 189/8F at 1.35 oz vs the ruled 190/9F — a custom food at exactly the ruled value is fine. Note the choice and the gap.
