# Estimate-variance log

Records of how the council's blind estimates compare with what was finally logged, so bias corrections can be built from data instead of guessed from one meal.

## Convention

- One record per confirmed meal. Never for unconfirmed estimates.
- Variance % = (final − estimate) / estimate × 100, per item and per meal.
- Source type: `official` (the restaurant's own published nutrition) or `third-party` (e.g. Macros.menu estimate). Never present a third-party value as the restaurant's own published nutrition.
- Macro-consistency check: protein×4 + carbs×4 + fat×9 should be within ~10% of the stated calories. Flag failures in Notes.
- Correction rule (see SKILL.md): a bias adjustment may be applied only when, for one item category, n ≥ 5 records, at least 4 of 5 point the same direction, and |mean bias| > 5%. The adjustment is a stated, dated log entry — never silent, never from one meal.
- Retrospective records (backfill, Nov 18, 2026): records #2–#6 below were reconstructed from the primary records (calibration.md, council logs, dated memory files) for meals Nov 16–17, 2026. They use a compact table because no council/Judge/automatic values exist for them: Item | Category | Type | Quantity (est → final, var %) | Estimate (cal) | Final (cal) | Var % (cal). Type is `size` (amount/volume wrong) or `rate` (calorie rate/basis wrong, amount right). Quantity variance and calorie variance are recorded separately where they differ. "Estimate" is the first logged / first estimated value, stated per row. Do not invent per-item seat values for backfill records.
- A scale-reference record (#6, the Filigree bowl) is not a meal; it is logged separately because the vessel error affected more than one meal's estimates.

## Running statistics

Recomputed Nov 19, 2026 after Record #9 (Nov 19 lunch); earlier recompute Nov 18, 2026 after the retrospective backfill (records #2–#6) and Record #7 (Nov 18 dinner). "Final vs first estimate" throughout; Record #1's first estimate is the Judge blind value, backfill records' first estimate is the first logged / first estimated value stated per row.

- Records: 8 meal records (#1–#5, #7, #8, #9) + 1 scale-reference record (#6, not a meal). No correction in effect — no category has n ≥ 5 (max n=3, cheese).
- Meal-level mean variance, final vs first estimate: +14.0% (range −33.1% to +50.0%, n=8). By source type: third-party +10.3% (n=1, Record #1); Pete-confirmed / MyFitnessPal home meals +14.6% (range −33.1% to +50.0%, n=7).
- By category, final vs first estimate (calorie variance; n = item rows): wraps/sandwiches +15.4% (n=1); fries/sides +4.6% (range +1.7% to +7.4%, n=2); condiments 0.0% (n=1); fruit −62.6% (n=1); pasta/grains +4.1% (n=2, range −16.8% to +25.0%); cereal/granola +50.0% (n=1); cheese +64.2% (range −5.2% to +194.4%, n=3); sauce +142.7% (n=2, range +82.0% to +203.3%); eggs +1.6% (n=1); meat/sausage +23.5% (n=1, rate/basis error, amount unverified); vegetables +17.3% (n=1); crackers +25.0% (range 0.0% to +50.0%, n=2); yogurt 0.0% (n=1).
- Portion-fraction errors (meal-level rows, no item category): second helping −46.4% (n=1, Record #5).
- Size errors by quantity (where recorded): granola +50.0%, grapes −62.5%, pasta +25.0%, feta +200.0%, home fries (plate 1) −26.7%, bowl brim −57.8%. Directions are mixed — no consistent under- or over-estimation direction in the size errors so far. The Nov 18 meal's +10.3% does not generalise to a systematic underestimate: meal-level mean across 5 meals is +2.4%.

## Record #1 — Nov 18, 2026 lunch, Fatheads Brewery (half Turkey Club Wrap + fries + ketchup)

Photo: `~/workspace/user/files/45927_7_kmr5.jpg`. Scale: Filigree dinner plate 10.5". Council log: `~/workspace/council_log_2026-11-18.md`. Calibration: Case 2 in `references/calibration.md`. Confidence: medium. Meal precision tag: `estimated`.

Official menu (fatheads.com, North Olmsted): Turkey Club Wrap = smoked turkey, bacon, roasted red pepper, cheddar, chopped romaine, tomato & chipotle mayo; all wraps served with a side of fries. Fatheads publishes description only — no official nutrition. Published values below are Macros.menu, third-party estimate, crawled Jan 27, 2026.

| Item | Category | Automatic | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Turkey Club Wrap, 0.5 wrap | wraps/sandwiches | ~300 | meal-level only | meal-level only | meal-level only | 260 (220–300) | 300 (whole 600; 35g protein, 50g carbs, 30g fat) | 300 | +15.4% | 0.0% | +15.4% |
| French Fries, side | fries/sides | ~340 | meal-level only | meal-level only | meal-level only | 340 (250–420) | 365 (4g protein, 63g carbs, 17g fat) | 365 | +7.4% | +7.4% | +7.4% |
| Ketchup, ~2 tbsp | condiments | ~35 | meal-level only | meal-level only | meal-level only | 30 (20–40) | no entry found | 30 | 0.0% | −14.3% | n/a |
| Meal total | — | ~675 (580–800) | 625–720 central (510–850) | ~675 (615–735) | ~590 (450–725) | 630 (490–760) | 695 (300 + 365 + 30; ketchup has no published value) | 695 | +10.3% | +3.0% | +10.3% |

Notes:
- Per-item seat centrals were not recorded (seats reported meal-level only) — record meal-level seat values instead; do not invent per-item seat splits.
- Wrap identity resolved by the menu check: smoked turkey + bacon + chipotle mayo, not ham. That is the stated reason the final (300) sits at the top of the Judge range.
- Fries macros inconsistent: 4×4 + 63×4 + 17×9 = ~421 cal vs 365 stated (+15%, outside the ~10% band). Calories used (365); carbs not taken literally — final used ~50g carbs.
- Wrap macros consistent: 35×4 + 50×4 + 30×9 = 610 cal vs 600 stated (+1.7%, inside band).
- Final = Pete-confirmed values, Nov 18, 2026 ("go ahead and log it"). MyFitnessPal readback confirmed Nov 18: calories match exactly (695 cal). Logged entries were the closest database entries (no exact Fat Head's entries): Market Sandwich Turkey Club Wrap 0.5 wrap 300, French Fries 1 serving medium 365, Portland Ketchup Company Organic Ketchup 2 tbsp 30. MyFitnessPal lunch macros are 85g carbs, 30g fat, 18g protein — vs the council final 83g carbs, 32g fat, 22g protein (protein −4g, fat −2g, carbs +2g, from the closest-entry substitution, not a calorie change).

## Record #2 — Nov 16, 2026 lunch, home (RETROSPECTIVE backfill)

Source: `memory/2026-11-16.md` (food-logging section; grapes correction) and `references/saved-foods.md` (red grapes, corrected by Pete from 4 cups on the stems). No council ran on this meal; no automatic estimate recorded. Meal precision tag: `tracked` rates, portions as corrected by Pete.

| Item | Category | Type | Quantity est → final (var %) | Estimate (cal) | Final (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Red grapes | fruit | size | 4 cups on the stem → 1.5 cups off the stem (−62.5%) | 417 (4 cups) | 156 (1.5 cups) | −62.6% |
| Meal total | — | size | — | 788 | 527 | −33.1% |

Notes:
- The error was stem vs edible volume, not a miscount of what was eaten: ~3–4 cups on the stems held only ~1.5 cups off the stems. Other lunch items unchanged (Oikos Pro vanilla yogurt 130, Cheez-It Grooves Bold Cheddar ~30 crackers 234, Coke Zero 7). Durable rule from this correction: grapes on the stem do not count, only what comes off the stem.
- Final = Pete-corrected MyFitnessPal entry (red grapes 1.5 cups = 156 cal at 104 cal/cup).

## Record #3 — Nov 16, 2026 dinner, home (RETROSPECTIVE backfill)

Source: `memory/2026-11-16.md` (food-logging section; dinner corrected) and `references/saved-foods.md` (Barilla Protein+ pasta 238 cal / 1.25 cups). No council ran on this meal. Meal total is approximate: the 1-cup pasta figure is ~190 cal (238 / 1.25).

| Item | Category | Type | Quantity est → final (var %) | Estimate (cal) | Final (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Barilla Protein+ pasta, cooked | pasta/grains | size | 1 cup → 1.25 cups (+25.0%) | ~190 (1 cup) | 238 (1.25 cups) | +25.0% |
| Athenos crumbled feta | cheese | size | 1 tbsp → 3 tbsp (+200.0%) | 18 (1 tbsp) | 53 (3 tbsp) | +194.4% |
| Homemade cream-cheese alfredo | sauce | rate | 1/3 cup → 1/3 cup (0.0%) | ~150 (quick estimate) | 273 (1/3 cup) | +82.0% |
| Meal total | — | mixed | — | ~637 | 720 | +13.0% |

Notes:
- Feta was corrected after Pete's salad photo showed more feta than logged, and Pete agreed (1 tbsp → 3 tbsp).
- Alfredo amount (1/3 cup) was right; the calorie rate was wrong — the cream-cheese recipe is far denser than the ~150 cal quick estimate. This is a rate error, not a size error.
- Meal total first-logged ≈ 637 (pasta ~190 + alfredo 273 + garden salad 76 + dressing 80 + feta 18); final 720 (238 + 273 + 76 + 80 + 53). The +13.0% is approximate because the 1-cup pasta figure is ~190.
- Salad greens are NOT given a variance row here (see "could not verify" in the backfill handoff): the fork-scale recalculation put the salad at ~3.5 cups vs 1 cup logged, but the reference file later flags that scale as suspect and no MyFitnessPal change was made (differential ~−30 cal, within noise).

## Record #4 — Nov 17, 2026 breakfast, home (RETROSPECTIVE backfill)

Source: `memory/2026-11-17.md` (food-logging section, ~10:05–10:22 EST) — Quaker Simply Granola, Oats, Honey, Raisins & Almonds with 2% milk, photo. No council ran on this meal. Quick estimate ~300 cal was the automatic estimate for the meal.

| Item | Category | Type | Quantity est → final (var %) | Estimate (cal) | Final (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Quaker Simply Granola | cereal/granola | size | 0.5 cup → ~0.75 cup (+50.0%) | 210 (0.5 cup) | 315 (0.75 cup) | +50.0% |
| Meal total | — | size | — | 272 (granola 210 + milk 62) | 377 (granola 315 + milk 62) | +38.6% |

Notes:
- Pete corrected the amount ~10:22 EST: granola was almost 3/4 cup, not 1/2 cup. Milk (0.5 cup 2%, 62 cal) unchanged. Final vs the ~300 cal quick estimate: +25.7%.
- Final = Pete-corrected MyFitnessPal entry (0.75 cup = 1.5 servings = 315 cal at 420 cal/cup), confirmed in the diary.

## Record #5 — Nov 17, 2026 dinner, home (RETROSPECTIVE backfill)

Source: `references/calibration.md` Case 1; `~/council_log_2026-11-17.md` (council verdict, confidence LOW); `memory/2026-11-17.md` (Judge verdict, medium-low). Council + Judge ran on this meal; the Judge's figures are the final logged values.

| Item | Category | Type | Quantity est → final (var %) | Estimate (cal) | Final (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Scrambled eggs, plate 1 | eggs | size | 2 large → 2 large (0.0%) | 182 | 185 | +1.6% |
| Cheddar cheese, plate 1 | cheese | size | 1 oz → 1 oz (0.0%) | 116 | 110 | −5.2% |
| Home fries, plate 1 | fries/sides | size | 1.5 cups → ~1.1 cups (−26.7%) | 236 (1.5 cups at 157 cal/cup) | 240 (~1.1 cups at ~215 cal/cup) | +1.7% |
| Turkey sausage, plate 1 | meat/sausage | rate | 3 oz → 3 oz (0.0%; amount is Pete's unweighed guess, kept) | 132 (raw basis) | 163 (Jimmy Dean Fully Cooked patties, MyFitnessPal) | +23.5% |
| Second helping (plate 2, whole) | — | size (fraction) | ~2/3 of a full repeat plate → whole small helping as served (fraction basis not comparable) | 474 | 254 | −46.4% |
| Meal total | — | mixed | — | 1,140 (666 + 474) | 949 | −16.8% |

Notes:
- Second helping, step by step: first logged 474 cal as ~2/3 of a full repeat plate; Pete corrected it to the whole small helping as served, 225 cal (eggs 0.7, cheddar 0.3 oz, home fries 0.33 cup, sausage 1 oz, shredded cheddar 0.25 oz); the Judge then revised plate 2 to 254 cal (eggs 65, cheddar 60, home fries 75, sausage 54). Final vs Pete-corrected 225: +12.9%.
- Home fries plate 1 is the two-errors-cancel case: volume was overestimated (−26.7%) while the rate was underestimated (157 vs ~215 cal/cup, +36.9%), so calories barely moved (+1.7%). The council central implied ~1.2 cups; the Judge settled ~1.1 cups. Plate 2 home fries: 0.33 cup at 157 (52 cal) → 0.35 cup at 217 Ginnie's (75 cal).
- Sausage: the 3 oz amount was never verified — Pete's unweighed guess, kept per his instruction. The error is rate/basis only: raw 44 cal/oz logged vs Jimmy Dean Fully Cooked 54 cal/oz (label: 130 cal per 3 links / 68 g / 2.4 oz). Judge proper figure 160 cal; MyFitnessPal patties entry 163 cal is what was logged.
- Meal total, step by step: first logged 1,140 → Pete-corrected 891 → Judge-final 949. Final vs Pete-corrected: +6.5%. Council verdict was 988 cal, +4.1% vs the Judge-final 949.
- Final = Judge figures applied to MyFitnessPal Nov 17, 19:40–19:45 EST (dinner 949 cal, day 2,271 cal, 139 cal remaining vs 2,410 goal).

## Record #6 — Filigree cereal/salad bowl capacity (RETROSPECTIVE backfill, scale reference — not a meal)

Source: `~/workspace/user/reference/flight-silverware-plates.md` (§ "The salad/cereal bowl") and `memory/2026-11-16.md` (22:23 cross-check; correction the same evening). No calories — this is a vessel-size error that affected later food estimates.

| Measure | Estimate (first) | Corrected (final) | Var % |
|---|---|---|---|
| Bowl rim diameter | ~7.5" (fork-scale photo measurement) | 6" (standard Filigree soup/cereal bowl, Pete's direct observation) | −20.0% |
| Bowl brim volume | ~45 oz (8 3/4" Individual Salad Bowl match) | ~19 oz (~2.4 cups to the brim) | −57.8% |
| Bowl practical volume | ~4 cups / ~33 oz (geometric estimate from the 8 3/4" match) | Basis mismatch — the corrected figure is a brim volume (2.4 cups), not a practical volume; no % computed | n/a |

Notes:
- Timeline: Nov 16, 22:23 EST the bowl was identified as the 8 3/4" Individual Salad Bowl (~4 cups practical, ~45 oz brim), with a pasta cross-check (~1.6 cups filling it ~2/3 → ~3–3.5 cups total) taken as consistent. Later the same evening Pete rejected it ("No way those hold 4 cups, not even close") and corrected it from his own fill: ~1.6 cups (1.25 cups pasta + 1/3 cup sauce) at ~2/3 full → ~2.4 cups (~19 oz) to the brim. The 45 oz brim / ~33 oz practical estimate is withdrawn. Pete confirmed: "Yeah, that sounds about right." A tape measure across the rim would settle it definitively (6" = standard, 6 5/8" = Super soup/cereal bowl).
- Meals affected: Nov 16 dinner (the pasta fill was the cross-check that first seemed to confirm the wrong size) and the Nov 16 salad volume estimate (~3.5 cups, which used the same overstated fork scale and was later flagged suspect in the reference file).
- The skill's scale reference now uses ~2.4 cups to the brim for this bowl.

## Record #7 — Nov 18, 2026 dinner, home (Barilla Protein+ penne + alfredo + green beans)

Photo: `workspace/user/files/45940_12_wz4f.jpg`. Scale: Filigree dinner plate 10.5", Flight fork 7 3/8". Council log: `~/workspace/council_log_2026-11-18.md`. Confidence: medium. Meal precision tag: `mixed`.

No Judge — gate not met (seats converged). No published/third-party value — home meal; saved-food rates used.

| Item | Category | Automatic | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Penne, Barilla Protein+, 1.75 cups | pasta/grains | ~400 | 338 | 390 | not recorded per-item | none | none | 333 | n/a | −16.8% | n/a |
| Alfredo sauce, 2/3 cup | sauce | ~180 | 150 | 155 | not recorded per-item | none | none | 546 | n/a | +203.3% | n/a |
| Green beans with butter, 1.25 cups | vegetables | ~75 | 115 | 110 | not recorded per-item | none | none | 88 | n/a | +17.3% | n/a |
| Meal total | — | ~650 (550–800) | ~600 (485–860) | ~655 (555–850) | ~665 (555–850) | none | none | 967 | n/a | +48.8% | n/a |

Notes:
- Variance final vs council synthesis (640 cal): penne −10.0%, sauce +252.3%, beans −20.0%, meal +51.1%.
- The sauce variance is driven by Pete's corrections (identity unknown white sauce → alfredo; volume 1/3 → 2/3 cup), not estimator error on a fixed basis.
- Penne: Pete confirmed Barilla Protein+ and "a little less" than 2 cups; logged 1.75 cups at the tracked 190 cal/cup.
- Beans: closest cup-based buttered entry (Birds Eye, 70 cal/cup) vs ~73 target, so 88 vs 90 target.
- MyFitnessPal dinner macros 81g carbs, 64g fat, 33g protein; macro-consistency 33×4 + 81×4 + 64×9 = 1,032 vs 967 stated (+6.7%, inside the ~10% band).
- Final = Pete-confirmed values, Nov 18, 2026 ("Log it"), MyFitnessPal readback: penne 333, sauce 546, beans 88, meal 967.

## Record #8 — Nov 18, 2026 snack, home (Cheez-It Grooves Sharp White Cheddar, 25 crackers)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-18.md` (pre-logging verdict 21:29; post-logging validation same file). Confidence: medium. Meal precision tag: `estimated`.

No Judge in the validation council — gate not met (seats converged, no material disagreement). The Judge blind value below is from the pre-logging council (21:29).

| Item | Category | Automatic | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Cheez-It Grooves Sharp White Cheddar, 25 crackers | crackers | ~130 | ~195 | ~194 | ~194 | ~194 (190–200) | ~194 (label 140 cal per 18 crackers / 29 g, scaled ×25/18; cheezit.com, official, Nov 2026) | 195 | +0.5% | +50.0% | 0.0% |
| Meal total | — | ~130 | ~195 | ~194 | ~194 | ~194 (190–200) | ~194 | 195 | +0.5% | +50.0% | 0.0% |

Notes:
- The automatic estimate (~130) was wrong on the serving basis: it took the label as 140 cal per 27 crackers (30 g) — that serving belongs to Cheez-It Original, not Grooves. Grooves serving is 18 crackers (29 g) = 140 cal. The Nov 16 Bold Cheddar MFP entry (234 cal / 30 crackers) was correct per label all along; the Nov 16 automatic estimate (160) was the error — the same serving-basis mistake, a day earlier.
- Validation council (post-logging) confirmed: all three seats CONFIRM, positions unchanged in round 2. Logged 195 vs label-scaled ~194 (+0.5%); meal total +0.5% vs the ~194 verdict.
- Sugar: MFP shows 0 g vs ~2.8 g scaled from the current label (2 g per 18 crackers). Database data-quality note, not a material error: ~2.8 g sugars ≈ 11 kcal, inside the 26 g carbs. The non-Grooves wrong-product inference (0 g sugar matches the non-Grooves White Cheddar profile) is refuted by the calories: a non-Grooves profile would log ~150 cal for 25 crackers, not 195; fat (8 g vs ~8.3 g) and sodium (334 mg vs ~333 mg) also track Grooves. Sugars figure is contested across sources (1 g Mar 2025 label capture, 2 g current label, 3 g stale Jul 2018 USDA record).
- Carbs: MFP 26 g vs 27.8 g scaled (−6.5%). Macro-consistency: 3×4 + 26×4 + 8×9 = 188 vs 195 stated (+3.7%, inside the ~10% band).
- Count stated by Pete (25 crackers), not weighed — the estimate is conditional on the count at ~7.8 cal per cracker. Open NEEDs (weighed mass, photo, physical box label) would change the verdict only if they showed a different product or count.
- Final = Pete-reported values logged directly (log-without-asking rule, Nov 18, 2026), MyFitnessPal readback: "Kellogg's Cheez It - Cheez It Grooves Sharp White Cheddar, 25.02 Cracker Chips (29 g)", 1.39 servings, 195 cal; Snacks subtotal 195; day 2,248 cal, 162 remaining vs 2,410 goal.

## Record #9 — Nov 19, 2026 lunch, home (Oikos Triple Zero peach yogurt + 2 Member's Mark sharp cheddar slices + wheat crackers)

Photo: cheese package and plate photographed; yogurt stated by Pete, not photographed. Scale: Filigree dinner plate 10.5". Council log: `~/workspace/council_log_2026-11-19.md` (11:52 pre-logging council). Confidence: medium. Meal precision tag: `mixed`.

No Judge — gate not met (council confidence medium; inter-seat disagreement immaterial — cheese central 170 vs 174 cal, identical ranges). Published values are packaged-product labels, not restaurant values. The automatic estimate put to the council was 404 cal; Pete's parent quick estimate was ~410 cal.

| Item | Category | Automatic | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Oikos Triple Zero Peach yogurt, 1 container (150 g) | yogurt | 90 | 90 | 90 | 90 | none | 90 (label per container; ShopRite label, Directions For Me / Danone US, Open Food Facts) | 90 | n/a | 0.0% | n/a |
| Member's Mark Sharp Cheddar Cheese Slices, 2 slices | cheese | 174 | 174 (160–180) | 174 | ~170 | none | 160 or 180 (two label vintages, UPC 078742145013: 80 cal/slice, USDA Branded / Open Food Facts; 90 cal/slice, LabelINSIGHT 2023-03-14 via EWG, FatSecret and Carb Manager agree) | 180 | n/a | +3.4% | n/a |
| Wheat crackers, 16 pieces | crackers | 140 | 140 | 140 | 140 | none | 140 (Wheat Thins Original label, 16 pieces / 31 g; brand unconfirmed — crackers matched Wheat Thins-type on form and size) | 140 | n/a | 0.0% | n/a |
| Meal total | — | 404 | 404 (373–419) | 404 (373–419) | ~400 (373–419) | none | 390 or 410 (label sum; the cheese vintage decides) | 410 | n/a | +1.5% | n/a |

Notes:
- Post-logging validation: logged vs council final — yogurt exact; cheese 180 vs central 174 (+3.4%, inside the 160–180 range); crackers exact; meal 410 vs 404 (+1.5%). No item off by more than 100 cal or 15%, meal not off by more than 10%, no wrong identity. No material error, no correction — validation confirms the numbers.
- Cheese label conflict: the MyFitnessPal entry used carries 90 cal/slice, so 180 was logged, at the top of the council range. The physical package panel would settle the vintage (80 vs 90 cal/slice moves the 2 slices by ±20 cal, inside the range either way). USDA cheddar cross-check 403–410 kcal/100 g supports the council central.
- Crackers: count 16 estimated from the photo (14 clearly distinct + 2 partially hidden), range 14–17 (123–149 cal). Identity Wheat Thins-type from the flat, thin, smooth squares with docking holes (not woven) and the measured 1.37–1.47 in size, matching the Wheat Thins Original label serving. Brand unconfirmed; logged as Nabisco Wheat Thins Original, 16 pieces (31 g).
- Yogurt: Pete-stated, 1 container; 90 cal confirmed across label sources and in the MyFitnessPal entry's Nutrition Info (15 g protein, 0 g fat). Carbs are contested across formulations (7 g current vs 10 g + 3 g fiber older) — calories unaffected.
- Council macros ~27 g protein, ~19 g fat, ~29 g carbs. Macro-consistency: 27×4 + 29×4 + 19×9 = 395 vs the 404 council central (−2.2%, inside the ~10% band).
- Final = Pete-reported values logged directly (log-without-asking rule, Nov 18, 2026). MyFitnessPal readback confirmed Nov 19: yogurt 90, cheese 180, crackers 140; lunch subtotal 410 cal; day total 1,020 cal vs 2,410 goal.

## Record #10 — Nov 20, 2026 dinner, Viaggio, Orrville (pizza — CORRECTION PENDING in MyFitnessPal, recorded Nov 21, 2026 at Pete's instruction)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-21.md` (15:01 EST section). Council: custom panel (Dimensions / Portions / Photo Comparator), 2 rounds, research ran (13 findings), Judge ruled — confidence LOW, because Viaggio's cut counts could not be established. Meal precision tag: `estimated`. Viaggio publishes no nutrition (`official` — none); macros.menu Viaggio entry: none found. Published values below are a comparable only (Gionino's, other restaurant, `third-party` for this meal), NOT Viaggio's value.

Judge primary (Option C: 18" cut 10 / 12" cut 8). Alternatives: Option A (18" cut 12 / 12" cut 8) dinner ~1,465 cal; Option B (18" cut 8 / 12" cut 6) dinner ~2,050 cal. Coordinator automatic estimate given to the seats: Mac ~600, Savannah ~300, Fall River ~280 each, dinner ~1,460. Seat R2 centrals: Dimensions Mac 700 / Savannah 320 / Fall River 280 each, dinner ~1,580; Portions Mac ~708 / Savannah 315 / Fall River 280 each, dinner ~1,583 (67g protein, 174g carbs, 69g fat); Photo Comparator held Option A, dinner ~1,475 (dissent recorded in the council log).

| Item | Category | Type | Quantity est → final | Estimate — first logged (cal) | Final — council corrected (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Mac & cheese pizza, 6-cheese, 1 slice of 18" | pizza | size + rate (generic entry was a 1/12-pie slice definition, ~262-265 cal at Gatti's; mac density 25-28 cal/sq in vs ~14.7 plain cheese, plus 6-cheese load over Gionino's 2-cheese) | 1 slice (generic large) → 1 slice of 18", cut 10 (25.4 sq in) | 260 | 700 (range 635-790; 12-cut ~590, 8-cut ~880-900) | +169.2% |
| Savannah pizza, 1 slice of 12" | pizza | rate (generic white-pizza entry, no garlic-butter/bacon load) | 1 slice → 1 slice of 12", cut 8 (14.1 sq in) | 288 | 320 (range 295-340; 6-cut ~420) | +11.1% |
| Fall River pizza, 2 slices of 12" | pizza | rate (generic seafood entry, no pesto premium ~+50/slice over tomato base) | 2 slices at 240 each → 2 slices at 280 each, cut 8 | 480 | 560 (range 510-620; 6-cut ~355-375 each) | +16.7% |
| Meal total | — | size + rate | — | 1,028 | 1,580 (range ~1,440-1,750) | +53.7% |

Notes:
- Material-error flags (Pete's thresholds, Nov 18, 2026 — item >100 cal or >15%; meal >10%): Mac & cheese MATERIAL on both tests (+440 cal, +169.2%); Savannah NOT material (+32 cal, +11.1%); Fall River MATERIAL on the % test only (+40 cal/slice, +16.7%; +80 cal for 2 slices fails the >100 cal test — borderline, all seat ranges cross the 276 cal/slice threshold); meal MATERIAL (+552 cal, +53.7%).
- Corrected day total: Nov 20 other meals 1,257 (undisputed) + 1,580 = 2,837 cal vs 2,410 goal — 427 over. As first logged the day read 2,285, 125 under; the error flipped the day from under to over goal.
- Root cause: the meal was logged Nov 21 from closest generic MyFitnessPal entries with no council, no size scaling, and no menu check — exactly the failure Pete's Nov 21, 2026 standing rule now prohibits (estimate first, then always the full skill, every time; recorded in AGENTS.md).
- Macro-consistency (council corrected meal): 67×4 + 174×4 + 69×9 = 1,585 vs 1,580 stated (+0.3%, inside the ~10% band).
- STATUS: errors recorded here at Pete's instruction on Nov 21, 2026, before the MyFitnessPal correction is applied. The MyFitnessPal correction is pending Pete's answer on Viaggio's cut counts (asked Nov 21, 15:02 EST, with the council primary 1,580 as the default if he does not remember). Once the correction is logged and verified by diary readback, update this record's status, the Final column if a different cut option is chosen, and recompute the running statistics (pizza is a new category, n=3 item rows from this record; do not fold this record into the running statistics until the correction is confirmed in MyFitnessPal, per the one-record-per-confirmed-meal convention).

## Record #11 — Nov 21, 2026 lunch, home (Pete's Mocha + Quaker Simply Granola + 2% milk)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-21.md` (15:33 EST section). Council: custom panel, 2 rounds, research ran (21 findings), Judge ruled — confidence MEDIUM. Meal precision tag: `mixed`. No restaurant named — no restaurant/menu check. This lunch was logged on estimates before Pete's Nov 21 standing rule; this record is the rule's first post-logging validation pass.

| Item | Category | Type | Quantity est → final | Estimate — first logged (cal) | Final logged (cal) | Var % (cal) |
|---|---|---|---|---|---|---|
| Pete's Mocha, 1 serving | coffee drink | rate (unverified — saved entry NOT changed) | 1 serving → 1 serving | 160 | 160 | 0.0% |
| Quaker Simply Granola, 0.88 cup | cereal/granola | none (validated) | 0.88 cup → 0.88 cup | 368 | 368 | 0.0% |
| 2% milk, over granola | dairy/milk | size (amount assumed, not stated) | 0.5 cup → 0.75 cup (+50.0%) | 62 | 93 | +50.0% |
| Meal total | — | size | — | 590 | 621 | +5.3% |

Notes:
- Milk: Pete said only "plus milk in a bowl"; 0.5 cup was assumed at logging. Council: rate correct (USDA plain 2% 122 cal/cup; entry rate 124 cal/cup), amount at the low end of the implied range for 0.88 cup granola (~0.58-1.17 cups). Pete confirmed Nov 21, 15:56 EST: about 0.75 cup. Correction applied to MyFitnessPal the same day and verified by diary readback: milk 0.75 cup / 93 cal, lunch subtotal 621, day total 893 of 2,410 (1,517 remaining).
- Material-error flags: milk MATERIAL on the >15% test only (+31 cal; logged 62 is 33.3% below the corrected 93), NOT on the >100 cal test. Meal NOT material (+5.3% vs >10% test).
- Mocha: council component sum 137-142 cal (2/3 cup 2% milk ~81-83 + 1 pump Ghirardelli ~50-55 at ~1 Tbsp/pump + double espresso ~5-6), so the saved custom entry at 160 is 18-23 cal high — NOT material centrally on the >15% test (12.7-16.8% against the corrected value, central ~14.3%), borderline only at the 137-cal low end. Tag corrected from `tracked` to `mixed` (pump volume unestablished). Per the Judge, the saved entry was left unchanged; do not revise it unless the pump is confirmed at 2 Tbsp (which would put the mocha near 190 cal, the opposite direction). The saved entry's 24g sugars matches a full 2-Tbsp sauce figure, not a 1-Tbsp share — its carbs/sugars are ~5-7g high even though its calories are close.
- Granola: council corrected 356-386 cal (current label scales to 405 cal/cup = ~356 at 0.88 cup; contested USDA branded entries scale to 421-439 cal/cup). Logged 368 sits inside the range — validated, unchanged. Note the saved rate (420 cal/cup, 315 per 0.75 cup) is +3.6% above the current-label scaling (405 cal/cup).
- Running statistics: not recomputed for this record yet — recompute together with Record #10 once the Viaggio correction is confirmed in MyFitnessPal, so the statistics pass covers both records at once.

## Record #12 — Nov 21, 2026 dinner, home (cauliflower + French onion dip, 3 Viaggio pizza slices — reported "small", corrected by Pete to medium, fraction 2/3)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-21.md` (19:04 EST section). Council: custom panel, 2 rounds, research ran (21 findings), NO Judge — gate not met (the one material disagreement, the small-slice fraction, was resolved in round 2 by the dissenting seat's concession; final values unanimous). Confidence: MEDIUM. Meal precision tag: `estimated`. First full meal run under Pete's Nov 21 standing rule: quick estimate first, then the full skill, then logging.

Quick estimate (chat agent, before the council): cauliflower ~35, dip ~125, small mac ~350, small Savannah ~160, small Fall River ~140; dinner ~810.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Cauliflower, raw, large handful (~1 cup) | vegetables | ~35 | 27 | 27 | 27 | none | 27 (USDA SR Legacy FDC 169986: 25 kcal/100g, 1 cup chopped 107g = 27 kcal) | 27 | n/a | −22.9% | n/a |
| French onion dip, 4.5 tbsp | condiments/dip | ~125 | 124 | 124 | 124 | none | 113-135 at 4.5 tbsp (branded labels 25-30 kcal/tbsp: Heluva Good 25, Dean's/Lay's 30; no USDA generic entry) | 124 | n/a | −0.8% | n/a |
| Mac & cheese pizza, medium slice (Viaggio 18", 6-cheese) | pizza | ~350 | 350 | 350 | 350 (conceded from 2/3 fraction) | none | none (Viaggio publishes no nutrition; scaled from Record #10 full slice ~700 at fraction 2/3, 16.9 sq in — fraction corrected by Pete after logging) | 467 | n/a | +33.4% | n/a |
| Savannah pizza, medium slice (Viaggio 12") | pizza | ~160 | 160 | 160 | 160 (conceded) | none | none (scaled from Record #10 full slice ~320 at fraction 2/3, 9.4 sq in) | 213 | n/a | +33.1% | n/a |
| Fall River pizza, medium slice (Viaggio 12") | pizza | ~140 | 140 | 140 | 140 (conceded) | none | none (scaled from Record #10 full slice ~280 at fraction 2/3, 9.4 sq in) | 187 | n/a | +33.6% | n/a |
| Meal total | — | ~810 | ~800 | ~800 | ~800 | none | none | 1,018 | n/a | +25.7% | n/a |

Notes:
- CORRECTION AFTER LOGGING (Nov 21, 19:15-19:19 EST): Pete corrected the slice size — "probably closer to medium, not half, maybe 2/3". The three pizza entries were rescaled to fraction 2/3 (mac 350 → 467, Savannah 160 → 213, Fall River 140 → 187), the custom foods renamed "small slice" → "medium slice", and the correction verified by MyFitnessPal readback: dinner subtotal 1,018, day total 1,911 of 2,410, 499 remaining. (As first logged at fraction 1/2, dinner was 801 and the day 1,694 — the item values at 1/2 sum to 801, not the council's rounded 800.)
- Small-slice fraction: the council ruled 1/2 as an explicit assumption, not a sourced standard — no source defines a "small slice" of a leftover pie. Round 1: Photo Comparator held 2/3 (~1,018 dinner) from the USDA FNDDS piece-weight ratio; round 2 it conceded that ratio is scoped to slices from differently sized pies, not a piece trimmed from the same pie. Pete's own correction after the fact landed on the Photo Comparator's round-1 value: fraction 2/3, dinner ~1,018. The concession was methodologically tidy and numerically wrong — Pete's "small" meant medium, ~2/3. Recorded here as a council error, not just an estimate variance: when the eater's own size word is the only evidence, weight it over a scope-matched technical ratio.
- Material-error flags (quick estimate AND council ruling vs final logged, after Pete's fraction correction): meal MATERIAL (+25.7% vs the ~810 quick estimate, >10% test). Mac & cheese MATERIAL on both tests (+117 cal, +33.4%); Savannah MATERIAL on the % test (+53 cal, +33.1%); Fall River MATERIAL on the % test (+47 cal, +33.6%); cauliflower flag unchanged (% test only, −8 cal, artifact); dip not material. The wrong-size error was the fraction, shared by the quick estimate and the council — both took "small" as 1/2.
- Macro-consistency (pizza slices only, final logged macros): 35×4 + 94×4 + 39×9 = 867 vs 867 stated (467 + 213 + 187) (0.0%, inside the ~10% band). Cauliflower and dip macros were not determinable from the evidence pack (rates sourced as calories only); their custom entries carry 0g macros in MyFitnessPal — a data-completeness note, not a calorie error.
- Running statistics: deferred again — recompute Records #10-#12 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #13 — Nov 22, 2026 breakfast, home (Oikos Triple Zero Cherry + Pete's Mocha)

Text-only report, no photo. Council log: `~/workspace/council_log_2026-11-22.md`. Council: custom panel, 2 rounds, research ran (9 findings), NO Judge — gate not met (seats converged on identical values in both rounds). Confidence: MEDIUM. Meal precision tag: `mixed` (yogurt `tracked`, mocha `mixed`).

Quick estimate (chat agent, before the council): yogurt ~90, mocha 160 (saved entry); breakfast ~250.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Oikos Triple Zero Cherry yogurt, 1 container (150 g) | yogurt | ~90 | 90 | 90 | 90 | none | 90 (current label: 15g protein, 6g carbs, 5g sugars, 0g fat; Kroger / ShopRite / Food Lion listings Nov 2026, LabelINSIGHT/EWG capture Aug 4, 2026) | 90 | n/a | 0.0% | n/a |
| Pete's Mocha, 1 serving | coffee drink | 160 | 160 (log at saved) | 160 | 160 | none | none (saved custom food; component sum ~121-143 — see notes) | 160 | n/a | 0.0% | n/a |
| Meal total | — | ~250 | 250 | 250 | 250 | none | — | 250 | n/a | 0.0% | n/a |

Notes:
- No material error: quick estimate exact, council unanimous, logged values match by MyFitnessPal readback Nov 22, 2026 (breakfast subtotal 250; day total 250 of the NEW 2,160 goal — Pete changed the goal from 2,410 to 2,160 the same morning, 1 lb/wk rate; 1,910 remaining).
- Yogurt: the 120-cal USDA record (FDC 2619047, Aug 2023) is the superseded pre-reformulation product (chicory root fiber, 14g carbs, 6g fiber); current stock is 90 cal (tapioca starch, no chicory root). The MFP database entry used was checked against the current label before logging — the outdated 120 entry was avoided.
- Mocha: logged at the saved entry 160 per standing handling. Pump volume settled the same morning — Pete confirmed a 0.5 fl oz dispense = 1 Tbsp — so the component sum is ~121-143 cal (sauce ~55 + milk 61-83 at Pete's 1/2-2/3 cup + espresso ~5-6), central ~140. The saved entry overcounts by ~17-39 cal, not material (>100 cal test fails; ~14% on the recipe basis vs the >15% test). Revising the saved entry to ~140 vs keeping 160 as a buffer was put to Pete Nov 22, 2026; Pete decided the same day: keep 160 as a deliberate buffer. No revision; the overcount is intentional and closed.
- Macro-consistency (meal, logged): 21×4 + 32×4 + 4×9 = 248 vs 250 stated (−0.8%, inside the ~10% band).
- Running statistics: deferred — recompute Records #10-#13 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #14 — Nov 22, 2026 lunch, Gionino's (photo: mac & cheese slice + pepperoni slice)

Photo report (`~/workspace/user/files/46088_0_j4wr.jpg`): two slices on a printed paper plate in Pete's hand, from 16" Gionino's pizzas, pieces on the small side (Pete). Council log: `~/workspace/council_log_2026-11-22.md` (13:34 entry); research pack `~/workspace/council-runs/nov22-lunch-round2-pack.md`. Council: custom panel, 2 rounds, research ran (17 findings + contested set), Judge SPAWNED (gate met — one seat at low confidence, contested official anchors). Confidence: LOW (plate diameter, slice weight, and Pete's location menu vintage all unestablished). Meal precision tag: `estimated`.

Quick estimate (chat agent, before the council): mac & cheese ~550, pepperoni ~420; lunch ~970.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Gionino's Mac & Cheese Pizza slice, 16" pie, 8-cut, small-side piece (0.90 × 1/8 = 22.6 sq in) | pizza | ~550 | 620 | 620 | 620 | 620 | 550 official per 1/10 slice (Gionino's Orwell page; contested Nordonia page 470) | 530 (REVISED post-logging — Orrville page, see notes; MFP logging pending) | n/a (Judge superseded by location page) | −3.6% | n/a |
| Gionino's Pepperoni Pizza slice, 16" pie, 8-cut, small-side piece (0.90 × 1/8 = 22.6 sq in) | pizza | ~420 | 480 | 480 | ~465 | 480 | 425 derived official per 1/10 (cheese 360 + topping 65, Nordonia) | 480 (pending; Orrville page confirms both components) | 0.0% | +14.3% | n/a |
| Meal total | — | ~970 | 1,100 | 1,100 | ~1,085 | 1,100 | — | 1,010 (REVISED) | n/a | +4.1% | n/a |

Notes:
- REVISED after the council (same day): Pete named his store — Orrville — and the Orrville location menu page (verified live Nov 22, 2026) publishes the 470 set for Mac N Cheese (16" 470 per 1/10; 9" 240, 12" 350), NOT the 550 Orwell set the Judge kept. Rebased: mac = 470 × 1.125 = ~530; pepperoni unchanged at 480 (Orrville page confirms cheese 360 + pepperoni topping 65). Revised meal: 1,010. Against the quick estimate (~970): +40 cal, +4.1% — the meal-level MATERIAL flag below is REVERSED; the quick estimate was not materially wrong. The Judge's own "what would change the verdict" named exactly this case. Lesson: for a franchise with per-location menu pages, the store's own page outranks chain-majority values — get the location BEFORE the council when the location pages are known to diverge.
- MEAL-LEVEL MATERIAL ERROR in the quick estimate AS RULED BY THE COUNCIL (+130 cal, +13.4% > the 10% meal threshold) — superseded by the Orrville revision above; kept for the record. Neither item was individually material (mac +70 / +12.7%; pepperoni +60 / +14.3% — both under >100 cal and >15%). Root cause is structural: the quick estimate priced near-1/8 pieces at Gionino's 1/10-serving calories (550 + ~425 ≈ 975) and never applied the 8-cut conversion (×1.25), partly offset by the council's 0.90 small-side fraction (net ×1.125). Rule going forward: when a pie's cut count differs from the chain's serving count, convert by AREA first, then apply the piece-size fraction.
- Plate scale: Pete asked for the plate diameter from the print codes (BPI COMPOSTABLE 105298617; OK compost HOME OKH-S2829). Research could NOT establish it: neither code resolves to a holder/product in indexed sources, and both code families are printed across multiple plate sizes (the closest print family, Dixie Pathways under a different OKH code, spans 6 7/8" to 11 1/2"). All seats used the slice-geometry fallback (8" slice length, ~6.3" crust arc at 1/8, plate bounded ~10"). Do not present a guessed plate diameter for this plate in future meals; a Pete measurement is the only fix.
- Contested official anchor — RESOLVED: Gionino's Nordonia Hills page lists Mac N Cheese at 470 cal per 1/10 vs 550 on the Orwell page and five delivery listings. The Judge kept the majority 550 set, but Pete's store is Orrville, and the Orrville page itself publishes 470 — the store's own page wins (see the REVISED note above). Location vintage is no longer an open NEED.
- Macros (values to log): mac 32F/75C/24P (third-party Eat This Much / Carb Manager set scaled ×1.125 for the piece, then ×470/550 for the Orrville calorie basis — Gionino's publishes no macros; the source set is internally hot, ~+29% on its own calorie anchor, so treat these macros as indicative only); pepperoni 20F/42C/22P (third-party Eat This Much "Pepperoni Large By The Slice 8 Cut" 500-cal entry scaled ×0.90). Macro-consistency on the council's original 1,100 basis: +12.1%, OUTSIDE the ~10% band — calories are anchored on the official values, macros are the weakest part of this record. Flagged, not adjusted.
- MyFitnessPal logging status: PENDING at record time — the device browser (the only route past MyFitnessPal's Cloudflare) was unavailable in this chat on the routed turn. Per Pete's Nov 22, 2026 workaround, the logging runs through the phone browser in the main chat (where Pete reported the food) while reporting stays here. Custom entries at the REVISED values (mac 530 / pepperoni 480) to be logged and readback-verified (expected: lunch 1,010; day 1,260 of 2,160; 900 remaining). Update this record when verified. First main-chat attempt (Nov 22, ~13:40): device browser not available on that handoff turn either — availability attaches to turns carrying Pete's own phone-app messages, not to private-task turns. The task is staged in the main chat; it can start on Pete's next phone-app message there. LOGGED AND VERIFIED Nov 22, 2026 (device-browser task ran 13:54-14:01 via the main chat): both custom foods created and added; readback after fresh reload matched expectations exactly — lunch subtotal 1,010 for the two slices (combined lunch 1,150 with Record #15's add-on), day total 1,260 at that step, goal 2,160.
- Running statistics: deferred — recompute Records #10-#14 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #15 — Nov 22, 2026 lunch add-on, home (cauliflower + Heluva Good onion dip)

Text-only report, no photo. Pete's words: "Large handful of cauliflower and a few tbsp of hellaluvugood onion dip too" — placed in Lunch (said "too" right after the lunch report). Council log: `~/workspace/council_log_2026-11-22.md` (13:54 entry). Council: custom panel, 2 rounds, research ran (20 findings + contested set), Judge SPAWNED (gate met — Photo Comparator at low confidence). Confidence: LOW (dip spoon count, dip variant, and cauliflower weight all unestablished). Meal precision tag: `mixed`.

Quick estimate (chat agent, before the council): cauliflower ~30, dip ~75 (at ~3 Tbsp, generic rate); add-on ~105.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Cauliflower, raw, large handful (ruled 107 g, ~1 cup) | vegetable | ~30 | 27 | 27 | 27 | 27 | 27 (USDA SR Legacy 25 kcal/100 g at 107 g) | 27 (MFP logging pending — browser unavailable) | 0.0% | −10.0% | n/a |
| Heluva Good! French Onion Dip, 4.5 Tbsp | dip | ~75 | 113 | 113 | 113 | 113 | 50 per 2 Tbsp label (Kroger / ShopRite / USDA Branded / Open Food Facts, Nov 2026) = 25/Tbsp | 113 (pending) | 0.0% | +50.7% | n/a |
| Meal total | — | ~105 | 140 | 140 | 140 | 140 | — | 140 (pending) | 0.0% | +33.3% | n/a |

Notes:
- MATERIAL errors in the quick estimate: dip item +38 cal / +50.7% (crosses the >15% item test; not >100 cal); meal +35 / +33.3% (crosses the >10% meal test). Cauliflower not material (−3).
- Two stacked causes: (1) AMOUNT — the quick estimate read "a few tbsp" literally as 3 Tbsp; the council carried Pete's own Nov 21 calibration, where the same phrasing for the same food resolved to 4-5 Tbsp (ruled 4.5). (2) IDENTITY/RATE — the quick estimate used a generic dip rate; research verified the actual product, Heluva Good! French Onion Dip, at 25 cal/Tbsp (label). At 3 Tbsp the label rate gives 75 — exactly the quick estimate — so the entire variance is the spoon count, not the rate. If Pete confirms 3 level Tbsp, the dip is 75 and the add-on ~102, and this record's material flags reverse. Asked Pete Nov 22, 2026; his answer belongs here as a follow-up.
- Variant risk: Heluva Good! Bodacious Onion (60 cal per 2 Tbsp) cannot be excluded from the words alone; at 4.5 Tbsp it would make the dip ~135 and the add-on ~162. The flagship French Onion was ruled on brand-popularity grounds.
- Cauliflower: ruled 107 g / ~1 cup / 27 cal, identical to the Nov 21 ruling for Pete's identical wording; the range is wide (13-30) because no authoritative handful weight exists (tennis-ball handful reference 50-70 g sets the low end).
- Macro-consistency (meal, ruled): 10.4×9 + 9.8×4 + 4.4×4 = 150 vs 140 stated (+7.4%, inside the ~10% band).
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 22, 2026 (device-browser task 13:54-14:01 via the main chat, after the browser re-attached). Dip logged via the database entry matching the verified Heluva Good label (50 cal per 2 Tbsp) at 2.25 servings = 113 cal — the pre-existing personal "French onion dip" entry (124 cal per 4.5 Tbsp, the Nov 21 generic basis) was correctly NOT used. Cauliflower via a generic raw entry, 1 cup (107 g), 27 cal. Final readback: lunch subtotal 1,150 (1,010 + 140), day total 1,400 of 2,160, 760 remaining, breakfast untouched at 250, no other meals or dates touched.
- Running statistics: deferred — recompute Records #10-#15 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #16 — Nov 22, 2026 dinner, El Fogon Mexican Grill, Green OH (steak nachos, 1/2 platter, photo)

Photo report (~/workspace/user/files/46091_1_7rf2.jpg): a large yellow oval platter of steak nachos, roughly half eaten, remaining half visible. Pete's words: "I had 1/2 platter of steak nachos from El fogon in green for dinner." Council log: `~/workspace/council_log_2026-11-22.md` (17:34 entry). Council: custom panel, 2 rounds, research ran (17 findings), Judge SPAWNED (all seats at low confidence after round 2). Confidence: LOW (cheese form, steak cut, platter scale unestablished). Precision tag: `estimated`.

Restaurant check: El Fogon Mexican Grill pinned at 1080 Interstate Pkwy, Green, OH 44312 (+1 330-644-7700). A menu aggregator for that address (updated Nov 16, 2026) lists under Appetizers "Nachos Grilled Chicken/Steak" $12.00 and "Nachos Fajita" $16.75 — names and prices only, no ingredient description, portion weight, or serving count. The restaurant's own site carries no menu or nutrition. NO published nutrition for this El Fogon exists (official or third-party) — every value below is component-estimated from USDA rates. The menu neither confirms the photo's simple build nor shows the platter served loaded.

Quick estimate (chat agent, before the council): ~1,000 (chips ~500, steak ~280, cheese ~250).

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| El Fogon steak nachos, 1/2 platter (chips 3.5 oz / steak 3.5 oz / cheese ~2.25 oz) | restaurant platter | ~1,000 | 910 | 920 | 930 | 920 | none (no published nutrition exists) | 920 (MFP logging pending — staged via main chat) | 0.0% | −8.0% | n/a |
| Meal total | — | ~1,000 | 910 | 920 | 930 | 920 | — | 920 (pending) | 0.0% | −8.0% | n/a |

Notes:
- NOT material on any test (−80 cal, −8.0%; under >100 cal, >15% item, and >10% meal thresholds). No wrong identity or size. The quick estimate's component split was close; its steak figure implicitly used the fattier skirt rate the council rejected (USDA top sirloin ~60 cal/oz ruled; skirt ~76, flank ~54).
- Component basis (ruled): chips 3.5 oz at USDA FDC 167558 (134 cal/oz) = 469; grilled steak 3.5 oz cooked at ~60 cal/oz = 210; melted white cheese ~2.25 oz shredded-equivalent priced near Monterey Jack (106 cal/oz) = ~240. Sum 919 ≈ 920. Macros 39P/69C/53F; macro-consistency check 909 vs 920 (−1.2%, inside the ~10% band).
- The photo build is SIMPLE — chips, steak, melted white cheese; no beans, pico, sour cream, guacamole, or jalapeños visible — and every published full-platter anchor (Chili's Classic Nachos Fajita Beef Large 1,580; On The Border Grande Fajita Nachos Steak 1,600; Applebee's beef nachos 1,950-2,060) is a LOADED build, so anchor-halving was rejected as a method and the anchors served only as outer brackets. Chips alone (~67 g carbs) exceed Chili's Regular's total carbs (42 g), invalidating that anchor outright.
- Cheese form is the main open variable: stringy pulled cheese in the photo supports shredded; the sauce sheen/pooling on the eaten side supports some queso. Ruled as a blend priced near shredded. Confirmed queso-only moves the ruling toward ~800; confirmed skirt steak with fully shredded cheese toward ~1,040. Ruled range 800-1,050.
- Day impact: Nov 22 final 1,400 + 920 = 2,320 of 2,160 goal — 160 OVER.
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (12:42-12:52 EST, via Pete's Chrome extension browser — the route that replaced the phone in-app browser). Custom entry "El Fogon Steak Nachos, 1/2 Platter (Nov 22)" created at 920 cal, 53F/69C/39P and added to Nov 22 Dinner. Readback after fresh reload matched expectations exactly: dinner 920, day total 2,320, goal 2,160, remaining −160; breakfast 250 and lunch 1,150 untouched.
- Running statistics: deferred — recompute Records #10-#16 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #17 — Nov 23, 2026 breakfast, home (3 large eggs over easy + Pete's Mocha)

Text-only report. Pete's words: "Breakfast is one of my mochas and three large eggs over easy." Council log: `~/workspace/council_log_2026-11-23.md`. Council: custom panel, 2 rounds, research ran (15 findings + contested set), Judge NOT spawned (gate not met — seats converged fully in round 2; confidence MEDIUM, not low; the round-1 spread was below the material thresholds and resolved by concession). Meal precision tag: `mixed`.

Quick estimate (chat agent, before the council): eggs ~255 (3 × ~85), mocha 160; breakfast ~415.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Eggs, 3 large, over easy (home) | egg | ~255 | 271 | 271 | 271 | n/a (no Judge) | 271 (USDA FDC 173423 fried egg, 90.2 per large, ×3) | 215 (MFP logging pending — staged via main chat; corrected by Pete's no-fat confirmation, see notes) | n/a | −15.7% | n/a |
| Pete's Mocha (saved custom food) | coffee drink | 160 | 160 | 160 | 160 | n/a | 160 (saved entry; true ~121-143, kept as buffer per Pete Nov 22) | 160 (pending) | n/a | 0.0% | n/a |
| Meal total | — | ~415 | 431 | 431 | 431 | n/a | — | 375 (pending) | n/a | −9.6% | n/a |

Notes:
- NOT material on any test (meal +16 / +3.9%; eggs +16 / +6.3%; mocha unchanged). No wrong identity or size. The council's change is the logging BASIS, not the magnitude: the standardized USDA fried-egg entry (FDC 173423, SR Legacy) replaces the quick estimate's unanchored 85 cal/egg midpoint.
- The double-count trap, settled with sources: FDC 173423's derivation is a recipe calculation that already embeds ~+2.07 g fat / ~+18.7 cal per egg over the analytical raw entry (FDC 171287, 71.5 cal/egg). Logging the fried entry AND a butter/oil entry would double-count the pan fat. Round 1 split B/B/C (Dimensions at a 243 midpoint); Dimensions conceded in round 2 — the midpoint had no measured anchor, and the one measured absorption study (Sâmia et al. 2022: whole eggs absorb 64-73% of pan fat at a 1:10 charge) brackets at or above the fried entry's implied fat. No source nutritionally distinguishes over easy from fried.
- Open variable RESOLVED the same day: the council named Pete's pan fat as the one unknown capping confidence. Pete confirmed Nov 23, 2026 at 10:34 EST: "No butter or other fat added." With zero added fat, the correct basis is the raw entry (FDC 171287, 71.5 cal/egg): eggs corrected 271 → 215 BEFORE logging. This is the council's own Option A endpoint (its stated range for a specified-fat basis was ~215-250; zero fat lands at the 215 floor). Materiality of the correction vs the council ruling: −56 cal, −20.7% on the egg item — crosses the >15% item test (not the >100 cal test). Vs the quick estimate, the final eggs are −15.7% (also crosses the item % test, marginally) and the meal −9.6% (does not cross the >10% meal test). Standing default changed accordingly: Pete's eggs log at the raw basis unless he says fat was used (saved-foods updated).
- Macros (final meal): eggs 18.8P / 1.1C / 14.3F + mocha 6P / 26C / 4F = 24.8P / 27.1C / 18.3F; total 375. Protein 24.8 g of the 108 g/day goal — noted because Pete's recent days ran low on protein.
- Day impact: breakfast 375 of 2,160 — 1,785 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (12:42-12:52 EST, via Pete's Chrome extension browser, same session as Records #16 and #18). Mocha via the saved entry (160); eggs via the database entry "USDA - Large Egg, Raw" at quantity 3 = 216 (the entry is 72 cal/egg; the council basis is 71.5 × 3 = 214.5 → 215). Readback: breakfast 376, day total 376 of 2,160 at that step. The +1 cal vs the ruled 375 is per-egg entry rounding (+0.5% on the eggs, +0.3% on the meal) — immaterial on every test; no correction made. Final logged meal 376 vs quick estimate ~415 = −9.4%, still not material.
- Running statistics: deferred — recompute Records #10-#17 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #18 — Nov 23, 2026 lunch, home (nuggets plate, photo + Pete's additions and corrections)

Photo report (~/workspace/user/files/46161_2_06cm.jpg): paper plate with breaded chicken nuggets, raw cauliflower, a white dip dollop, a BBQ sauce dollop, and red grapes. Pete's additions at report time: "+1 Tbsp Woodside Kitchen BBQ and two more nuggets"; addendum minutes later: "Also a Marsha's buckeye." Pete's mid-council correction (12:35 EST): "I had 8 nuggets. 6 is 280 cal" — 8 total, label serving 6 pieces = 280 cal. Council log: `~/workspace/council_log_2026-11-23.md` (12:25 entry). Council: custom panel, 2 rounds, research ran, Judge SPAWNED (dip identity unresolved, open NEEDs from all seats). Confidence: MEDIUM. Meal precision tag: `mixed`.

Quick estimate (chat agent, before the council): nuggets ~500 (~9 large pieces at ~55), cauliflower ~35, white dip ~120 (~3.5 Tbsp), BBQ ~75 (~3 Tbsp), grapes ~80 (~15); plate ~850. No quick estimate existed for the buckeye (added after).

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Chicken nuggets, 8 pieces | chicken | ~500 | — | — | — | 373 | 280 per 6 pieces (Pete-stated label; matches Tyson Restaurant Style Crispy, Hannaford listing) | 373 (MFP logging pending — staged as Job C) | n/a | −25.4% | n/a |
| White dip, 3.5 Tbsp (unidentified) | dip | ~120 | — | — | — | 110 | ~60-65 per 2 Tbsp sour-cream dip basis (Dean's Ranch Dip 60; HV packet dip derived) | 110 (pending) | n/a | −8.3% | n/a |
| Woodside Kitchen BBQ, 2.5 Tbsp total | sauce | ~75 | — | — | — | 63 | 50 per 2 Tbsp (manufacturer label, Southern Classic, Feb 2025) | 63 (pending) | n/a | −16.0% | n/a |
| Cauliflower, raw, ~140 g | vegetable | ~35 | 35 | 35 | 35 | 35 | 35 (USDA FDC 169986 at 140 g) | 35 (pending) | 0.0% | 0.0% | n/a |
| Red grapes, 13 off stem | fruit | ~80 | — | — | — | 72 | 72 (Pete's saved rate, USDA FDC 174683, 69 kcal/100 g at ~104 g) | 72 (pending) | n/a | −10.0% | n/a |
| Marsha's Buckeye, 1 piece | candy | n/a (added later) | — | — | — | 90 | 180 per 35 g serving (EWG/LabelINSIGHT, Jun 2025); 2 pieces per serving per FatSecret | 90 (pending) | n/a | n/a | n/a |
| Meal total (with buckeye) | — | ~850 (plate only) | — | — | — | 743 | — | 743 (pending) | n/a | −12.6% (not like-for-like) | n/a |
| Meal total (plate only) | — | ~850 | — | — | — | 653 | — | 653 (pending) | n/a | −23.2% | n/a |

Notes:
- MATERIAL errors in the quick estimate: nuggets −127 / −25.4% (BOTH tests — the estimate assumed ~9 pieces at ~55 cal from photo size; Pete's stated count of 8 and his label rate of 280/6 settled it at 373; the council's photo-based piece sizing was superseded mid-run by Pete's facts, which is the correct hierarchy); BBQ −12 / −16.0% (percentage test only — the pictured dollop ruled 1.5 Tbsp, not ~2, once the plate scale settled at 7 in, and the manufacturer's label is 25 cal/Tbsp, not a generic ~30); plate-only meal −197 / −23.2% (meal test, driven by the nuggets). Dip (−8.3%), grapes (−10.0%), cauliflower (0.0%) not material. The buckeye is an added item, not an error.
- Pete's correction also settled the plate scale: the label-derived ~20.2 g/piece nugget weight lands inside the 7-inch-plate piece range and nowhere near a 9-inch-derived ~45 g piece, so the plate is effectively 7 in.
- Dip identity remains the top open unknown: ruled on a sour-cream-based dip basis (~60-65 cal per 2 Tbsp; the dollop is a stiff, peaked mound, not pourable dressing at 130/2 Tbsp). If the container is bottled Hidden Valley Classic Ranch Dip (100 cal per 2 Tbsp), the dip is ~175 and lunch is ~808 (+65). Pete naming the container settles it.
- Buckeye size is the second open unknown: 90 rests on FatSecret's reading that Marsha's 35 g / 180 cal serving is 2 pieces (~17.5 g each). If Pete's piece is a full 35 g piece, it is 180 and lunch is ~833 (+90).
- Protein note: meal protein ~25 g — the settled Tyson label basis carries ~18.7 g nugget protein, far below the ~38-41 g the round-1 Just Bare basis implied. Product identity changes protein more than calories here.
- Day impact: Nov 23 = breakfast 375 (staged) + lunch 743 = 1,118 of 2,160 — 1,042 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (12:42-12:52 EST, via Pete's Chrome extension browser, same session as Records #16 and #17 — the staging queue is now empty). All six items added: custom "Chicken Nuggets (Nov 23)" 373 (created because the database entries checked were 295 cal/15P per 6 pieces, not the required 280/14); custom "Ranch Dip, Sour Cream Style (Nov 23)" 110; custom "Woodside Kitchen BBQ (Nov 23)" 63 (database Woodside entries were 35 or 60 cal per 2 Tbsp, not the label's 50); cauliflower raw 140 g = 35; red grapes 104 g = 72; "Marsha's Buckeyes" 0.5 serving of the 180/35 g entry = 90. Readback: lunch 743 — matches the ruled total exactly; Nov 23 day total 1,119 (breakfast logged 376, see Record #17), remaining 1,041.
- Running statistics: deferred — recompute Records #10-#18 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #19 — Nov 23, 2026 snack, home (1/2 cup triple berry nut mix)

Text-only report. Pete's words: "Record 1/2c of triple berry nut mix for a snack" — logged directly per his instruction (no estimate requested). Council log: `~/workspace/council_log_2026-11-23.md` (16:03 entry). Council: custom panel, 2 rounds, research ran (25 findings + contested set), Judge NOT spawned (gate not met — full convergence at MEDIUM confidence; the one factual dispute, 300 vs 320, resolved by concession in round 2 as a cross-vintage scaling artifact). Confidence: MEDIUM. Precision tag: `estimated`.

Product identity: NOT uniquely confirmed. Research found exactly one product sold under this name: Member's Mark (Sam's Club) Triple Berry Nut Trail Mix, 40 oz (dried cranberries, blueberries, cherries, dark chocolate, almonds, walnuts, pumpkin seeds, cashews). Current label transcriptions: 150 cal per 1/4 cup (30-32 g) — FatSecret (Jun 2024) and Nutribit (Nov 2026), corroborated by USDA Branded Foods FDC 707132 (Apr 2026) as an older vintage (140 cal/28 g, 500 cal/100 g). All sources are third-party transcriptions; no official samsclub.com nutrition panel could be obtained. Nature's Garden sells no product under this name. Pete's records contain no prior berry/nut-mix brand. Ruled on exact-name match alone; Pete could settle it with the brand/UPC off his bag or his bag's per-serving line.

Quick estimate (chat agent, before the council): ~320.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Triple berry nut mix, 1/2 cup (ruled 60-64 g) | trail mix | ~320 | 300 | 300 | 300 | n/a (no Judge) | 300 (Member's Mark label transcriptions: 150 per 1/4 cup × 2) | 300 (MFP logging pending — staged) | n/a | −6.3% | n/a |

Notes:
- NOT material (−20 cal, −6.3%; under the >100 cal and >15% item thresholds). Identity is flagged UNCONFIRMED, not wrong.
- The 300 vs 320 question was a cross-vintage artifact: scaling one vintage's weight (64 g) at another vintage's density (500 cal/100 g) gives 320; within any single label vintage the value is 300 (label density: 1/4 cup = 30-32 g, so 1/2 cup = 60-64 g at 150 per 1/4 cup).
- Macros (ruled): 20F / 30C / 7P, sugars ~23 g, fiber ~4 g. Macro-consistency: midpoint macros sum to ~328 vs 300 stated (+9%, inside the ~10% band — an artifact of per-serving label rounding).
- What would change the verdict: a different brand on Pete's bag; a weighed 1/2 cup materially outside 60-64 g (a generic-density cup at ~75 g would support ~347 on the USDA regular trail-mix basis).
- Day impact: Nov 23 = 1,119 + 300 = 1,419 of 2,160 — 741 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (16:16-16:17 EST, Chrome extension browser started from this chat). Database entry "Member's Mark - Triple Berry Nut Trail Mix (Correct)" used — its Nutrition Facts matched the ruled label (150 cal per 30 g / 1/4 cup; 10F/14C/3P, sugars 11 g); quantity 2 servings = 60 g / 1/2 cup = 300 cal. Readback after reload matched expectations exactly: snacks 300, day total 1,419, goal 2,160, remaining 741; breakfast 376 and lunch 743 untouched. Logged entry macros (28C/20F/6P, sugar 22 g) differ from the ruled macros (30C/7P, sugar 23 g) by per-serving label rounding only — calories exact; immaterial, no correction.
- Running statistics: deferred — recompute Records #10-#19 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #20 — Nov 23, 2026 dinner, home (tomato soup + croutons, half bagel with chicken salad + cheese)

Photo report (~/workspace/user/files/46163_4_4uxm.jpg): Filigree plate, bowl of smooth tomato soup with croutons, toasted half-bagel sandwich with chicken-salad filling visible at the split, spoon in soup. Pete's words: "Dinner that's a half Meijer plain bagel with homemade chicken salad tomato soup with croutons." Addendum minutes later: "Also had a slice of members mark cheese on the bagel." Council log: `~/workspace/council_log_2026-11-23.md` (21:35 entry). Council: custom panel, 2 rounds, research ran, Judge NOT spawned (gate not met — seats converged at MEDIUM confidence, totals within ~15 cal). Confidence: MEDIUM. Meal precision tag: `estimated`.

Quick estimate (chat agent, before the council): ~560 — soup ~110 (1 cup), croutons ~65 (~13 pieces), half bagel ~135, chicken salad ~150-180 (~3 oz midpoint 165), cheese ~110.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Tomato soup, ~1.5 cups | soup | ~110 | — | — | — | n/a (no Judge) | 135 (Campbell's Condensed Tomato prepared with water, 90/cup) | 135 (MFP logging pending) | n/a | +22.7% | n/a |
| Croutons, 14 pieces | topping | ~65 | — | — | — | n/a | 140 (Texas-toast-style, ~10/piece, 30 per 3 pieces) | 140 (pending) | n/a | +115.4% | n/a |
| Half Meijer plain bagel, ~47 g | bread | ~135 | — | — | — | n/a | 115 (label 230 per 94 g bagel, halved; USDA Branded same UPC 220) | 115 (pending) | n/a | −14.8% | n/a |
| Homemade chicken salad, ~2.5 oz / ~70 g | filling | ~165 | — | — | — | n/a | ~140 (photo layer 0.35-0.6" over ~7.6 sq in at ~55 cal/oz) | ~140 (pending) | n/a | −15.2% | n/a |
| Member's Mark cheese, 1 slice (21 g) | cheese | ~110 | — | — | — | n/a | 80 (most common Member's Mark sliced value; variety not determinable from photo) | 80 (pending) | n/a | −27.3% | n/a |
| Meal total | — | ~560 | — | — | — | n/a | — | ~610 (pending) | n/a | +8.9% | n/a |

Notes:
- Meal NOT material (+50 cal, +8.9%, under the 10% meal threshold — Portions R2 noted it sits just at the line). Item-level material flags: croutons +75 / +115% (percentage test; quick estimate priced them ~5/piece, they are chunky Texas-toast-style at 10); soup +25 / +23% (volume ruled 1.5 cups vs the assumed 1); cheese −30 / −27% (quick estimate used ~110; the most common Member's Mark slice is 80); bagel −20 / −15% (borderline); chicken salad −25 / −15% (borderline; Portions conceded its round-1 3 oz was taken uncritically from the quick estimate).
- Top open unknown: soup identity/preparation — canned tomato with water is ruled; bisque would be 165 (+30); homemade or milk/cream-prepared ranges 160-360 at 1.5 cups (+25 to +225). Pete saying canned vs homemade and water vs milk/cream settles it. Second: chicken-salad amount/composition (±40; edge measurement understates the hidden interior mound, and no chicken-salad rate was in the evidence pack).
- Cheese note: ruled 80; the saved Nov 19 entry carries 90 cal/slice (older vintage, same UPC) — the browser must not reuse it without noting the vintage difference. If the variety is a 90-cal listing, dinner is +10.
- Day impact: Nov 23 = 1,419 + 610 = 2,029 of 2,160 — 131 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (21:36-21:39 EST, Chrome extension browser). All five items via database entries except the chicken salad, which was created as a custom food ("Generic - Chicken Salad, Homemade (Nov 23)", 2.5 oz, 140 cal): soup — "Soup - Tomato Campbell's condensed, 1.5 cup, diluted" (135); croutons — "Texas Toast - Seasond Croutons, 14 pieces" (140); bagel — "Meijer - Plain Bagels, 0.5 bagel" (115); cheese — "Member's Mark - Cheddar cheese slice, 1 slice" (80, verified as the 80-cal entry, not the older 90-cal one). Readback after reload matched expectations exactly: dinner 610, day total 2,029, goal 2,160, remaining 131; breakfast, lunch, and snacks untouched. Minor macro rounding in the database entries only (croutons 23C/5F vs ruled 21C/6F; bagel 1F vs 0.5F; cheese 1C vs 0C) — calories exact; immaterial, no correction.
- Running statistics: deferred — recompute Records #10-#20 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #21 — Nov 23, 2026 evening snack, home (one good-size piece of Meijer chocolate cake)

Text-only report. Pete's words: "Ok, just had a good size piece of chocolate cake from Meijer so that blows my calorie cap, but let's record it anyway." Council log: `~/workspace/council_log_2026-11-23.md` (21:41 entry). Council: custom panel, 2 rounds, research ran (25 findings + contested set), Judge NOT spawned (gate not met — seats converged on Option B at MEDIUM confidence in both rounds; the only divergence was point vs range framing, resolved by ruling a central value with a range). Confidence: MEDIUM. Precision tag: `estimated`.

Product identity: NOT confirmed. Meijer.com publishes no nutrition facts for its bakery cakes. The ruling rests on "good size" meaning a cut larger than the 71-92 g Meijer label servings (300-320 cal), not on any single product's label. Candidate products: generic Meijer chocolate cake 320 cal per 92 g; 1/4 Sheet Decorated Choc Cake 300 cal per 80 g (= 375 cal/100 g, the density used); 8" single-layer dessert cake 300 cal per 71 g; Frederik's Truffle Bomb 430 cal per 133 g (32 oz cake) and 370 cal per whole 4 oz single-serve; Triple Chocolate Creme Cake ring 220 cal per 57 g slice (FatSecret). What would settle it: the specific cake name (a single-serve pack would drop the piece to ~370 cal) or the cut weight (≤~100 g → 300-370; ≥~200 g → ~750).

Quick estimate (chat agent, before the council): ~400.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Chocolate cake, 1 good-size piece (~150 g, 130-175 g) | cake | ~400 | 450-700 | ~560 | ~560 (central) | n/a (no Judge) | ~560 (1/4 Sheet Decorated Choc Cake density 375/100 g × 150 g) | ~560 (MFP logging pending) | n/a | +40.0% | n/a |

Notes:
- MATERIAL on both tests (+160 cal, +40.0%). The quick estimate sat near the single-serve / 1-layer slice values (370-397 cal) and understated a "good size" cut; the council's central cut is ~150 g at 375 cal/100 g. Macro ranges: ~490 cal at 130 g; ~655 cal at 175 g. Macro-consistency: midpoint macros sum to ~584 vs 560 stated (+4%, inside the ~10% band).
- No cooking-fat addition applies — baked cake, fat already in the label values. The two Frederik's Truffle Bomb figures (430 per 133 g vs 370 per 4 oz) are different pack sizes at the same density (~323-327 cal/100 g), not a contradiction.
- Day impact: Nov 23 = 2,029 + 560 = 2,589 of 2,160 — 429 cal OVER the goal (range 2,479-2,729; 319-569 over).
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 23, 2026 (21:46-21:49 EST, Chrome extension browser). Custom food created as instructed — displayed as "Meijer Bakery - Chocolate Cake (Nov 23)", 1 piece (~150 g), 560 cal, 28F/77C/6P, sugar 62 g — and added to Snacks. The duplicate-check page showed only lower-calorie database candidates (230-320 cal label servings), none used. Readback after reload matched expectations exactly: snacks 860 (300 nut mix + 560 cake), day total 2,589, goal 2,160, remaining −429; breakfast, lunch, and dinner untouched.
- Running statistics: deferred — recompute Records #10-#21 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #22 — Nov 24, 2026 lunch, HD Smash (Massillon) — smashburger + half onion rings + ketchup

Photo report (~/workspace/user/files/46176_1_t3d8.jpg): tray with a smashburger (toasted brioche bun, melted cheese, smashed patty) and a pile of onion rings. Pete's words: "Lunch but I had about 3 tbsp of ketchup and only ate half the onion rings." He ate the whole burger. Council log: `~/workspace/council_log_2026-11-24.md` (19:04 entry). Council: custom panel, 2 rounds, research ran (14 findings), Judge SPAWNED (clean context). Confidence: MEDIUM. Meal precision tag: `estimated`.

PROCESS NOTE (matters for trust): all six seat outputs adopted a 14:06 council log entry that answered a DIFFERENT brief — it stated "No Pete-stated quantities" and priced the FULL ring pile with no ketchup and no day context. All three round-2 seats ignored the coordinator's written correction and re-returned that entry's 1,330 total. The Judge (clean context, brief + evidence + all rounds) corrected the arithmetic against this brief's hard facts. The verdict below is the JUDGE's ruling, not a seat consensus. The 1,330 figure and the full-pile 550-cal ring figure must never be logged for this meal.

Quick estimate (chat agent, before the council): ~930 — burger ~650, half rings ~225, ketchup ~55.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| HD Smash burger, 1 double | burger | ~650 | — | — | — | 780 | None (menu heading "SIGNATURE DOUBLE SMASH BURGERS", Sep 2026 menu $12.49; no nutrition published; no macros.menu entry) | 780 (MFP logging pending — staged as Job F) | n/a | +20.0% | n/a |
| Onion rings, HALF pile (~100 g / ~5 rings) | side | ~225 | — | — | — | 275 | None (menu lists only "Onion Rings $3.99", no count/weight/batter) | 275 (pending) | n/a | +22.2% | n/a |
| Ketchup, 3 Tbsp | condiment | ~55 | — | — | — | 60 | 60 (Heinz label 20/Tbsp, Pete-stated amount) | 60 (pending) | n/a | +9.1% | n/a |
| Meal total | — | ~930 | — | — | — | 1,115 | — | 1,115 (pending) | n/a | +19.9% | n/a |

Notes:
- MATERIAL errors in the quick estimate: burger +130 / +20.0% (both tests — the estimate priced a single-patty burger; the menu says double); rings +50 / +22.2% (percentage test); meal +185 / +19.9% (meal test). Ketchup +5 / +9.1% not material.
- "Beer-battered" was NOT verified for HD Smash — the chat agent's brief asserted it from the photo's appearance; the menu gives no batter description. The rings are priced on generic fried-ring anchors (USDA 352 cal/100 g; Denny's 400/serving).
- Burger bounds: Smashburger Double Classic 970 (ceiling) and USDA single smash cheeseburger 488 (floor); ruled 780 (range 680-880) on patty weight and cheese/sauce build being unknown. If Pete confirms single-patty, burger ~580 and meal ~915 (−200).
- Ring bounds: full pile ~10 rings / ~200 g = ~550; half 225-325. Pete confirming a materially larger/smaller pile moves the half by ±~50-75.
- Day impact: Nov 24 = breakfast 160 (mocha, staged as Job E) + lunch 1,115 = 1,275 of 2,160 — 885 remaining (range 1,125-1,425, remaining 735-1,035).
- MyFitnessPal logging status: LOGGED AND VERIFIED Nov 24, 2026 (15:46-15:49 EST, Pete's Chrome device browser). Breakfast (Job E): "Homemade - Pete's Mocha" ×1, 160 cal. Lunch (Job F): custom "HD Smash Burger, Double (Nov 24)" 780 cal (the 970-cal Smashburger Double Classic entry was NOT used); custom "Onion Rings, Fried (Nov 24)" 275 cal (half portion; the full 550 was NOT logged); Generic Ketchup 3 Tbsp, 60 cal. Readback after fresh reload matched the staged expectations exactly: breakfast 160, lunch 1,115, day total 1,275, goal 2,160, remaining 885. Diary tab left open.
- Running statistics: deferred — recompute Records #10-#22 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #23 — Nov 24, 2026 dinner, home (salmon + white rice + roasted asparagus)

Photo report (~/workspace/user/files/46189_2_n97t.jpg): Filigree dinner plate, two salmon halves, white rice, roasted asparagus spears, Oneida Flight fork. Pete's corrections mid-council: "That was two halves of one salmon piece, probably an 8oz piece" and "Check the rice qty definitely smaller than 1c, maybe 2/3c or 3/4c." Council log: `~/workspace/council_log_2026-11-24.md` ("Correction — 18:52" entry, alongside the invalid passes). Confidence: formal council LOW (Judge unavailable); confidence in the coordinator computation MEDIUM. Meal precision tag: `estimated`.

PROCESS FAILURE (recorded explicitly): the formal council did NOT produce a usable verdict. The spawned clean-context Judge did not rule — it ran a third independent estimate (764 cal) and appended it. All three depth-2 seat agents ran full in-turn councils instead of single-seat openings, and all three IGNORED both of Pete's corrections — every pass priced the rice at 0.85-1.0 cup and the salmon at ~12 oz. The invalid passes (665, 665, 764) are logged in the council log and must NEVER be logged to MyFitnessPal. The verdict below is the COORDINATOR's computation — checkable arithmetic from Pete's stated ground-truth quantities + USDA rates — not a Judge ruling and not a seat consensus. Same process deviation as the 19:04 lunch entry (stale-log adoption), second occurrence in one day.

Quick estimate (chat agent, before the council): ~900 — salmon ~650 (two ~6 oz fillets), rice ~200 (1 cup), asparagus ~50.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Salmon, one 8 oz piece halved (~209 g cooked) | fish | ~650 | — | — | — | n/a (Judge did not rule) | 430 (8 oz raw 227 g × 0.92 yield ≈ 209 g cooked × 206 cal/100 g, USDA FDC 175168 farmed dry-heat) | 430 (MFP logging pending — staged as Job G) | n/a | −33.8% | n/a |
| White rice, 0.7 cup | grain | ~200 | — | — | — | n/a | 144 (Pete's 2/3-3/4 cup × 205 cal/cup, USDA FDC 168878) | 144 (pending) | n/a | −28.0% | n/a |
| Roasted asparagus, ~160 g cooked with oil | vegetable | ~50 | — | — | — | n/a | 80 (FNDDS cooked-with-oil 49 cal/100 g, FDC 2709841) | 80 (pending) | n/a | +60.0% | n/a |
| Meal total | — | ~900 | — | — | — | n/a | — | ~654 (pending) | n/a | −27.3% | n/a |

Notes:
- MATERIAL errors in the quick estimate: salmon −220 / −33.8% (both tests — the estimate read two fillets at ~6 oz each; Pete's piece is one 8 oz piece); rice −56 / −28.0% (percentage test — Pete's portion is 2/3-3/4 cup, not 1 cup); asparagus +30 / +60.0% (percentage test — the estimate underpriced the roasting oil); meal −246 / −27.3% (meal test).
- Largest single judgment call: whether Pete's "8 oz" is the raw fillet weight (ruled: cooks to ~209 g, 430 cal) or the cooked weight on the plate (salmon 467, meal ~691, +~40). Pete's own dimension check (19:01 EST) corroborates the 8 oz ruling: the piece was ~2 in across × ~7 in long, and at ~1 in thick that is ~14 cu in ≈ 230 g ≈ 8 oz raw. A 12 oz piece at those dimensions would need to be ~1.5 in thick edge to edge — physically implausible for this fillet — so the ~12 oz passes are ruled out on geometry as well as on Pete's stated weight. Wild salmon instead of farmed would be meal ~609. Asparagus with no oil would be meal −~25; a full Tbsp of oil for this portion would be meal +~40.
- Macro-consistency: 53P/37C/31F sums to 639 vs 654 stated (−2.3%, inside band).
- Day impact: Nov 24 = 1,275 + 654 = 1,929 of 2,160 — 231 remaining (range ~1,845-2,015, remaining ~145-315).
- MyFitnessPal logging status: LOGGED AND VERIFIED (device-browser task, Nov 24, 21:41-21:48 EST, fresh reload readback). Salmon 431 (database entry, 209 g at 206 cal/100 g — rounds up from 430.54), rice 144, asparagus 78 (USDA FDC 2709841, 160 g at 49 cal/100 g — rounds down from 78.4); dinner 653 (53P/37C/31F), not 654 — rounding only, no correction. Day total with snacks: 2,493 of 2,160, 333 over.
- Running statistics: deferred — recompute Records #10-#23 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.


## Record #24 — Nov 24, 2026 evening snack, cookies and cream chocolate cake from Meijer (one medium slice)

Text-only report, no photo. Pete's words: "Had a medium slice of cookies and cream chocolate cake from Meijer." Council log: `~/workspace/council_log_2026-11-24.md` ("20:39 — Nov 24 evening snack" section). Confidence: LOW (product identity not confirmed). Snack precision tag: `estimated`. This council ran CLEANLY — Researcher + 3 seats × 2 rounds + a clean-context Judge that ruled properly (adjudicating the debated options rather than running a third estimate), unlike the two Nov 24 councils that failed (lunch stale-log adoption; dinner seats ignoring Pete's corrections and a non-ruling Judge).

Quick estimate (chat agent, before the council): ~450.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Cookies and cream chocolate cake, Meijer, one medium slice (~110 g) | dessert | ~450 | ~380-410 (Option B, low confidence) | ~410 (top of Option B, medium-low) | ~380-410 (Option B, medium-low) | 410 (Option B upper end) | 375 cal/100 g — Open Food Facts transcription (UPC 713733150897, Dec 2024, single contributor, incomplete, NOT Meijer-published); Meijer publishes no nutrition for any of its cookies-and-cream cakes | 410 (MFP logging pending — staged as Job H) | 0% | −8.9% | n/a |
| Meal total (snack) | — | ~450 | — | — | — | 410 | — | 410 (pending) | 0% | −8.9% | n/a |

Notes:
- NO material-error flags: −40 cal / −8.9% vs the quick estimate, under both thresholds.
- Product identity NOT confirmed. Three Meijer 8-inch cookies-and-cream layer cakes found (Meijer.com): 29.1 oz / 825 g $14.99; 23 oz / 652 g split-layer $15.39; 44.8 oz / 1,270 g double-layer $24.79; plus a single-serve Treat Yourself Slice $3.49. The ruling rests on the 375 cal/100 g density applied to the two guide-consistent cuts landing in Option B: 1/8 of the 825 g cake (~103 g) and 1/6 of the 652 g cake (~109 g).
- Round 2 dismantled the round-1 convergence: Dimensions showed the 1/12 cut of the double-layer cake is assumed, not guide-backed (guide says double-round serves 8-10, giving 127-159 g, Option C range), and 100-110 g is the low end of the 825 g range, not the middle. All three seats conceded Option A stays live if the product was the 23 oz cake cut in 8 (1/8 ≈ 81.5 g). The Judge picked B at its upper end (~110 g / 410 cal): the only weight appearing in the guide range of two of the three cakes, clearly distinct from the Nov 23 "good size" ~150 g piece (which weighs against C), and Option A rests on only one product/cut combination plus a contested label portion.
- What would change the verdict: confirmation the product was the 23 oz cake cut in 8, or a weighed slice of ~80 g, flips it to Option A (~300 cal); confirmation it was the 44.8 oz double-layer cake cut at the guide's 8-10 servings, or a weighed slice of ~130-140 g, flips it to Option C (~490-530 cal). Pete was asked which cake and how it was cut.
- The Nov 23 plain-chocolate 560-cal ruling was NOT reused — different product.
- Day impact: Nov 24 = 1,929 (incl. staged dinner 654) + 410 = 2,339 of 2,160 — 179 over (range 2,309-2,339, 149-179 over).
- MyFitnessPal logging status: LOGGED AND VERIFIED (device-browser task, Nov 24, 21:41-21:48 EST, fresh reload readback). Cake 410 as the custom entry "Meijer Bakery - Cookies and Cream Chocolate Cake, Medium Slice (Nov 24)"; Cheez-It Grooves 155 via the Kellogg's database entry (1.11 servings of 18 crackers = 19.98 crackers at 140/18 — rounds down from 155.4); snacks 565, not 566 — rounding only, no correction. Nov 24 FINAL: breakfast 160, lunch 1,115, dinner 653, snacks 565, day total 2,493 of 2,160, 333 over. Protein for the day 64 g vs the 108 g goal.
- Running statistics: deferred — recompute Records #10-#24 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #25 — Nov 25, 2026 lunch, Oikos Triple Zero Cherry + one slice Viaggio mac & cheese pizza

Text-only report, no photo. Pete's words: "Lunch oikos triple zero cherry and a slice of Mac pizza from viaggio". Council log: `~/workspace/council_log_2026-11-25.md` ("17:37 — Nov 25 lunch" section). Confidence: LOW (pie size and cut count not established). Lunch precision tag: `mixed` (Oikos `tracked`, pizza `estimated`). Clean council run — no stale-log adoption, no ignored corrections, Judge ruled properly by adjudicating the debated options.

Quick estimate (chat agent, before the council): ~790 — Oikos 90 + mac slice ~700 assuming the 18" pie from Nov 20.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Oikos Triple Zero Cherry, 1 container (150 g) | yogurt | 90 | 90 (settled) | 90 (settled) | 90 (settled) | 90 | 90 (current label; the 120-cal USDA 2023 record is the superseded pre-reformulation product) | 90 (logged/verified) | 0% | 0% | n/a |
| Viaggio mac & cheese pizza, 1 full slice — ruled 18" | pizza | ~700 | ~700 (Option A, low) | ~700 (Option A, low) | ~700 (Option A, low) | ~700 (Option A) | ~700 (Nov 20 council Option C basis; Gionino's official density 25-28 cal/sq in corroborates: 12" 400 ÷ 14.1 ≈ 28, 16" 550 ÷ 20.1 ≈ 27) | ~700 (logged/verified) | 0% | 0% | n/a |
| Meal total | — | ~790 | — | — | — | ~790 | — | ~790 (logged/verified) | 0% | 0% | n/a |

Notes:
- NO material-error flags: delta 0 cal / 0% vs the quick estimate — the council confirmed the estimate exactly (the estimate assumed the 18" pie from Nov 20, and the council held that assumption).
- Pizza size ruled: Option A, 18" full slice (~700, range 635-790; wider 590-900 if the 18" cut count differs from cut 10). Alternatives: 12" full slice cut 8 → ~350-400 (lunch ~440-490); 8" full slice → ~180-235 (lunch ~270-325); 18" cut 12 → slice ~590 (lunch ~680); 18" cut 8 → slice ~880-900 (lunch ~970-990). Macros for the ruled slice not established in the evidence pack; linear scaling of the Nov 21 medium-slice custom food (467 cal, 17P/49C/23F at 2/3 of a full slice) gives ≈ 26P/74C/35F (macro check 715 vs 700, +2.1%, inside band).
- Round 2 did real work: all seats conceded the cut count was never established, so an 18" pie spans ~590-900, not just 635-790. The 8" lunch-menu argument failed for this item because mac & cheese is not on Viaggio's Express Lunch Menu list.
- What would change the verdict: Pete confirming the pie size and cut count, or whether the slice was a leftover from the Nov 20 18" pie vs fresh. Pete was asked that question.
- Day impact: Nov 25 = 160 (breakfast mocha, logged/verified) + 790 = 950 of 2,160 — 1,210 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED (device-browser task, Nov 25, 12:44-12:47 EST, fresh reload readback). Pre-check confirmed breakfast mocha 160 already present and lunch empty — no duplicate, mocha not re-logged. Oikos 90 via the verified database entry (the 120-cal entry not used); pizza 700 as the custom food "Viaggio - Mac & Cheese Pizza, 1 Slice 18in (Nov 25)" (no database entry showed ~700; the 260-cal generic entry not used). Lunch 790, day total 950 of 2,160, 1,210 remaining — exact match, no discrepancy.
- Running statistics: deferred — recompute Records #10-#29 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #26 — Nov 25, 2026 snack, wheat entertainment crackers + cheese + pepperoni

Text-only report, no photo. Pete's words: "several wheat entertainment crackers and a few ounces of cheese plus a few slices of pepperoni." Council log: `~/workspace/council_log_2026-11-25.md` ("19:45 — Nov 25 snack" section). Confidence: LOW (all three quantities vague). Snack precision tag: `estimated`. Clean council run — Judge ruled properly by adjudicating the debated options.

Quick estimate (chat agent, before the council): ~350 — crackers ~75 (5-6 at ~13-15 each), cheese ~220 (2 oz cheddar at ~110/oz), pepperoni ~60 (4 slices at ~15 each).

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Wheat entertainment crackers, 5 crackers | cracker | ~75 | ~117 | ~117 | ~117 | ~117 | ~117 (standard panel 70 cal per 3 crackers / 15 g, identical across Private Selection/Kroger, Frederik's by Meijer, Bowl & Basket — ~23.3 cal per 5 g cracker; Cracked Wheat variants 30-45 cal/cracker) | ~117 (logged/verified) | 0% | +56.0% | n/a |
| Cheese, 2 oz (cheddar, default assumption) | cheese | ~220 | ~228 | ~228 | ~228 | ~228 | ~228 (USDA FDC 173414, 114 cal/oz; Swiss 110-111, Colby Jack ~110, provolone ~98-100 cal/oz — type unconfirmed) | ~228 (logged/verified) | 0% | +3.6% | n/a |
| Pepperoni, 4 slices | meat | ~60 | ~40 | ~40 | ~40 | ~40 | ~40 (Hormel retail label 150 cal per 15 slices, ~10 cal/~2 g per slice; the 140-cal "per slice" aggregator figure is a per-ounce serving mislabeled — rejected) | ~40 (logged/verified) | 0% | −33.3% | n/a |
| Meal total | — | ~350 | — | — | — | ~385 | — | ~385 (logged/verified) | 0% | +10.0% | n/a |

Notes:
- Meal +35 cal / +10.0% vs the quick estimate — AT the meal material-error threshold, not over it. Crackers +42 / +56.0% MATERIAL (both tests — the quick estimate's ~13-15 cal/cracker is contradicted by the pack's dominant panel); pepperoni −20 / −33.3% MATERIAL (% test — the quick estimate's ~15 cal/slice overstates by ~50%); cheese +8 / +3.6% not material. The per-unit errors partly cancel in the total; each item on its own is materially wrong.
- Round 2 did real work: Portions corrected its fat figure 28.7 g → 27.5 g; Dimensions conceded its 348-418 cal range wrongly excluded the 45 cal/cracker variant (upper tail now ~493 cal); Portions rebutted Photo Comparator's ~147 cal provolone low cheese bound (realistic low ~165-171 cal for the indicated cheddar/Colby Jack types). All three seats held Option B; no seat moved its central ruling.
- Macro-consistency: 16P/18.7C/27.5F sums to ~386 vs 385 stated — inside band. Cooking fat: none — cold, as-sold snack items.
- What would change the verdict: a weighed cheese amount differing from 2 oz (each 0.5 oz cheddar = ±57 cal — the largest single lever); a cracker count/brand showing the Cracked Wheat panel at 30-45 cal/cracker (+33 to +108 cal on 5 crackers); a pepperoni count/thickness differing from 4 retail slices. Pete was asked for the cracker count/brand, cheese type and ounces, and pepperoni slice count.
- Day impact: Nov 25 = 950 + 385 = 1,335 of 2,160 — 825 remaining (range on the dominant panel 1,244-1,425; with the Cracked Wheat upper tail up to ~1,443).
- MyFitnessPal logging status: LOGGED AND VERIFIED (main-chat diary window on Pete's phone, Nov 25, 14:51-14:56 EST, fresh reload readback). Snacks section was empty before logging; mocha and lunch not re-logged. Crackers 117 via the database entry (1.67 servings of 3 at 70 cal, 5.01 crackers); cheddar 228 at 2 oz / 114 per oz (type unconfirmed, logged as cheddar); pepperoni 40 via the Sugardale 15-slice serving at 0.267 servings — first attempt logged 10 cal (1-slice serving misread), caught and corrected in-session. No custom foods needed; no ~140-cal-per-slice entry used. Snacks 385, day total 1,335 of 2,160, 825 remaining — exact match.
- Running statistics: deferred — recompute Records #10-#27 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #27 — Nov 25, 2026 dinner, holiday plate (ham, turkey, mashed potatoes, broccoli casserole, stuffing, olives, pickles, orange juice, pumpkin cake, berry cobbler)

Photo report (photo ~/workspace/user/files/46217_0_w4yb.jpg) + text. Pete's words: "Dinner. I also had a small serving of pumpkin cake and one of berry cobbler." The two desserts were not in the photo. Home meal — no restaurant/menu check. Council log: `~/workspace/council_log_2026-11-25.md` ("21:05 — Nov 25 dinner" section). Confidence: LOW (homemade recipes/butter-cheese loads unknown, dessert portions not photographed, OJ volume not stated, mound depths not visible). Dinner precision tag: `estimated`. Clean council run — Judge ruled properly by adjudicating the debated options. Researcher phase was coordinator-run web research (to stay inside the governor bundle's 7 children).

Quick estimate (chat agent, before the council): ~1,625 — ham steak ~180 (4 oz), turkey ~150 (3 oz), mashed potatoes ~170 (3/4 cup), broccoli casserole ~200 (3/4 cup), stuffing ~180 (1/2 cup), green olives ~75 (15 at ~5 each), pickles ~10, orange juice ~110 (8 oz), pumpkin cake ~250 (small serving), berry cobbler ~300 (1 serving).

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ham steak slice, ~130 g / ~4.6 oz | meat | ~180 | 185 | 185 | 185 | 185 | 185 | 185 (MFP logging pending) | 0% | +2.8% | n/a |
| Turkey, 2 slices breast no skin, ~80 g / ~2.8 oz | meat | ~150 | 118 | 118 | 118 | 118 | 118 | 118 (pending) | 0% | −21.3% | n/a |
| Mashed potatoes, ~195 g / ~0.93 cup | side | ~170 | 220 | 220 | 220 | 220 | 220 | 220 (pending) | 0% | +29.4% | n/a |
| Cheesy broccoli casserole, ~220 g / ~0.94 cup | side | ~200 | 260 | 260 | 260 | 260 | 260 | 260 (pending) | 0% | +30.0% | n/a |
| Stuffing / dressing, ~0.65 cup | side | ~180 | 230 | 230 | 230 | 230 | 230 | 230 (pending) | 0% | +27.8% | n/a |
| Green olives, ~15 | condiment | ~75 | 60 | 60 | 60 | 60 | 60 | 60 (pending) | 0% | −20.0% | n/a |
| Pickles, 2 dill spears | condiment | ~10 | 9 | 9 | 9 | 9 | 9 | 9 (pending) | 0% | −10.0% | n/a |
| Orange juice, ~6 fl oz | drink | ~110 | 85 | 85 | 85 | 85 | 85 | 85 (pending) | 0% | −22.7% | n/a |
| Pumpkin cake, 1 small serving | dessert | ~250 | 250 | 250 | 250 | 250 | 250 (range 170-440) | 250 (pending) | 0% | 0% | n/a |
| Berry cobbler, 1 serving | dessert | ~300 | 300 | 300 | 300 | 300 | 300 (range 230-410) | 300 (pending) | 0% | 0% | n/a |
| Meal total | — | ~1,625 | — | — | — | 1,717 | — | 1,717 (pending) | 0% | +5.7% | n/a |

Notes:
- Meal +92 cal / +5.7% vs the quick estimate, NOT material at meal level. Item-level material flags (item >100 cal or >15%): turkey 150→118 (−21.3%), mashed potatoes 170→220 (+29.4%), broccoli casserole 200→260 (+30.0%), stuffing 180→230 (+27.8%), green olives 75→60 (−20.0%), orange juice 110→85 (−22.7%). Ham (+2.8%), pickles (−10.0%), pumpkin cake (0%), berry cobbler (0%) not flagged. The item errors largely offset, which is why the meal total stayed close.
- Round-2 seat centrals: Dimensions 1,690, Portions 1,715, Photo Comparator 1,771 — narrowed from 1,640 / 1,807 / 1,720 in round 1. Full agreement on olives, pickles, orange juice, and both desserts.
- Day impact: Nov 25 = 1,335 + 1,717 = 3,052 of 2,160 — 892 OVER the goal.
- What would change the verdict: a weighed portion or stated cup volume for any plated item; the actual recipe (cheese/butter amounts) for the broccoli casserole, stuffing, or mashed potatoes; the actual orange-juice volume; a stated size/weight for the pumpkin cake and berry cobbler. Most material: the broccoli casserole load and the two dessert sizes. Open NEEDs also include whether the table butter was eaten.
- MyFitnessPal logging status: LOGGED AND VERIFIED (Chrome diary window on Pete's Windows PC, Nov 25, 21:06-21:17 EST, fresh reload readback). Pre-check confirmed dinner empty and breakfast 160 / lunch 790 / snacks 385 already present. All 10 dinner items created as custom foods at the council-ruled values (no database entry matched the same calories for the same portion): ham 185, turkey 118, mashed potatoes 220, casserole 260, stuffing 230, olives 60, pickles 9, OJ 85, pumpkin cake 250, cobbler 300. Dinner 1,717, Nov 25 FINAL day total 3,052 of 2,160, 892 over — exact match. Staging queue is empty.
- Running statistics: deferred — recompute Records #10-#27 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #28 — Nov 25, 2026 dinner CORRECTION, cheesy broccoli casserole re-ruled from Pete's recipe

Correction to Record #27 (Nov 25 dinner). Pete's words, Nov 25, 9:19 PM EST: "Casserole was broccoli caswrole. Double recipe has 2c shredded cheese and 2c mayo with 48oz broccoli, some butter and bread crumbs." Council log: `~/workspace/council_log_2026-11-25.md` ("21:24 — Nov 25 dinner correction" section). Confidence: MEDIUM as ruled by the Judge, effectively LOW on the mayo question (see note below). Casserole precision tag: `estimated`. Clean council run — Judge ruled properly by adjudicating the debated options. Researcher phase was coordinator-run web research (to stay inside the governor bundle's 7 children).

Previously ruled (Record #27, logged and verified): casserole 260 cal for ~220 g / ~0.94 cup, 11 g protein — from generic casserole values, no recipe known. Nov 25 dinner 1,717; day 3,052 of 2,160, 892 over.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Cheesy broccoli casserole, ~220 g / ~0.94 cup — CORRECTED from Pete's recipe | side | ~460-530 (chat agent's quick estimate from the recipe) | ~480 (photo-central ~210 g) | ~454 (centre ~200 g) | ~430 (~190 g) | ~500 (Option A, regular mayo) | ~500 (batch ~4,836 cal over ~2,132 g, density ~2.27 cal/g: cheddar 2 cups 880 [Kraft label 110 per 1/4 cup]; Hellmann's Real mayo 2 cups 2,880 [~90 cal/Tbsp]; broccoli 48 oz / 1,361 g ~476 [USDA FDC 169967, 35 cal/100 g cooked]; butter 3 Tbsp 300; bread crumbs 3/4 cup 300 [4C label 100 per 1/4 cup]) | SUPERSEDED by Pete's serving fraction — see serving correction below: ~151 at 1/32 batch (MFP correction pending) | 0% vs the 500 Judge ruling for the 220 g serving; −41.9% vs the 260 originally ruled value | n/a |
| Meal total (dinner) | — | ~1,625 (original quick est) | — | — | — | 1,957 (at the 220 g serving) | — | 1,608 (pending, at Pete's 1/32 serving) | 0% | −1.0% vs the ~1,625 original quick estimate; −6.3% vs the 1,717 ruled dinner | n/a |

Notes:
- Corrected casserole 500 vs ruled 260: +240 cal / +92.3% — MATERIAL on both tests (exceeds >100 cal and >15%). The +240 is +14.0% on the 1,717 dinner (exceeds the >10% meal threshold). The previously ruled 11 g protein was also wrong: the recipe's batch protein (~90 g: cheese 48 + broccoli 33 + crumbs 9) supports ~9.3 g per 220 g serving, so the corrected macros are ~9P/16C/46F.
- Round 2 did real work: Dimensions revised its photo-central up to ~210 g / ~480 cal (mean depth 0.85-1.40 in, conceding the heaped-mound point), so the held 220 g now sits at the centre of the photo range rather than above it; Portions moved its centre down to ~200 g / ~454 cal and corrected its protein (batch 90 g, not 8 g as in round 1 and not 11 g as previously ruled); Photo Comparator moved down to ~190 g / ~430 cal. All three seats converged on the Option A density (~2.27 cal/g); the remaining disagreement is serving weight (190 vs 200 vs 210-220 g) and mayo type.
- Confidence note (coordinator flag): the Judge ruled MEDIUM, but the record lists 6 open NEED lines and the mayo type is a load-bearing fact the research could not establish — both are criteria the rubric assigns to LOW. The medium ruling rests on the "one option is better on the stated constraints" clause (regular mayo as the unqualified default; held serving supported by Dimensions' revised photo-central). Treat as medium-at-best, effectively low on the mayo question.
- Light-mayo alternative (Option B, live until Pete answers): Hellmann's Light 35 cal/Tbsp → batch ~3,076 cal, density ~1.44 cal/g, serving ~317 cal at 220 g (~274-300 at the 190-210 g photo-centrals). If light, dinner corrects to 1,774 and the day to 3,109.
- Day impact (at the 220 g serving): Nov 25 = 3,052 − 260 + 500 = 3,292 of 2,160 — 1,132 OVER the goal (was 892 over).
- SERVING CORRECTION (Pete, Nov 25, 9:27 PM EST): "My serving was about 1/32 of the casserole." Pete's stated fraction is ground truth and supersedes the council's photo-estimated ~220 g serving. Batch 4,836 cal ÷ 32 = ~151 cal (regular mayo); serving weight ~2,132 g ÷ 32 ≈ 67 g (~1/3 cup). Macros from batch ÷ 32: ~2.8P/4.8C/13.6F (batch ~90P/152C/435F; check 2.8×4 + 4.8×4 + 13.6×9 ≈ 153, inside band). Corrected casserole 151 vs ruled 260: −109 cal / −41.9% (the 500 was a density ruling for a serving Pete did not eat). Corrected dinner: 1,717 − 260 + 151 = 1,608. Corrected Nov 25 day: 3,052 − 260 + 151 = 2,943 of 2,160 — 783 OVER (was 892 over at the 260 ruling, 1,132 over at the 500). Light-mayo alternative at 1/32: batch ~3,076 ÷ 32 ≈ 96 cal → dinner 1,553, day 2,888, 728 over. Note: 67 g is much smaller than the photo suggested (~220 g) — the fraction was applied as stated; if Pete meant a different fraction, correct again from the batch totals.
- MyFitnessPal logging status: LOGGED AND VERIFIED (Chrome diary window on Pete's Windows PC, Nov 25, 21:27-21:29 EST, fresh reload readback). The original Job L (500 cal) executed first (21:25-21:27 EST; readback dinner 1,957, day 3,292, −1,132 — verified at the time, superseded). The revised correction then ran in the same window: the 500-cal diary entry was deleted and re-added as the custom food "Cheesy Broccoli Casserole (Nov 25)" at 151 cal, 2.8P/4.8C/13.6F (diary displays rounded macros 3P/5C/14F). Final readback: dinner 1,608, Nov 25 FINAL day total 2,943 of 2,160, 783 over — exact match. No other dinner item, meal, or date touched. Staging queue is empty.
- Running statistics: deferred — recompute Records #10-#28 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #29 — Nov 26, 2026 breakfast, 2 eggs + 2 Jimmy Dean turkey sausage patties

Text-only report, no photo. Pete's words: "2 eggs, 2 turkey sausages jimmy dean for breakfast". Pete confirmed the sausages are PATTIES (Nov 26, 11:15 AM EST), relayed to the running council as ground truth. Council log: `~/workspace/council_log_2026-11-26.md` ("11:12 — Nov 26 breakfast" section, NEW file for Nov 26). Confidence: MEDIUM (one shared NEED remains — a live direct fdc.nal.usda.gov page for FDC ID 2676159; three direct label sources agree exactly, so the ruling does not depend on it). Breakfast precision tag: `mixed` (eggs settled-default, patties label-exact). Clean council run — no Judge (seats converged unanimously, gate not met); verdict is the seat consensus.

Quick estimate (chat agent, before the council): ~230 — eggs 144 (2 × 72, raw, no fat), sausage ~87 (2 links at the saved rate: 130 cal per 3 links → ~43.3 per link). The quick estimate priced LINKS; Pete confirmed PATTIES.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Eggs, 2 large, no added fat | egg | 144 | 144 | 144 | 144 | — (no Judge) | 144 (USDA raw entry FDC 171287, 71.5 cal per egg — Pete's settled default, confirmed Nov 23, 2026; fried entry does not apply) | 144 (MFP logging pending) | 0% | 0% | n/a |
| Jimmy Dean Fully Cooked Turkey Sausage Patties, 2 patties (68 g) | meat | ~87 (priced as LINKS) | 130 | 130 | 130 | — | 130 (current label: 2 patties / 68 g = 130 cal; 65 cal per 34 g patty; corroborated exactly by ShopRite ~Nov 24, 2026, Kroger Nov 26, 2026, LabelINSIGHT Mar 9, 2026, USDA FDC ID 2676159 Nov 16, 2023; UPC 00077900194160) | 130 (pending) | 0% | +49.4% | n/a |
| Meal total | — | ~230 | — | — | — | — | — | 274 (pending) | 0% | +19.1% | n/a |

Notes:
- Meal +44 cal / +19.1% vs the quick estimate — MATERIAL (exceeds the >10% meal threshold). Sausage item +43 / +49.4% — MATERIAL on the % test (under the 100-cal absolute item bar). Cause is wrong food identity (links vs patties), not portion size. Eggs 144 vs 144 — no delta.
- The saved Nov 17 rate (54 kcal/oz) still holds and matches the current label exactly — but the saved entry's piece basis was wrong: it read "130 cal per 3 links / 68 g" while the label is 2 patties / 68 g = 130 cal. The saved-foods entry has been corrected to 65 cal per patty, 2 patties = 130 cal (68 g).
- Rejected alternatives: links (~43.3 cal per link, 130 cal per 3 links — Pete confirmed patties); aggregator figures of 70 cal/patty (140/serving, contradicts the 68 g label serving) and 50 cal/patty (100/serving, matches the superseded 2013 formulation); Heat 'n Serve patties (120 cal per 2) and Maple patties (110 cal per 2) — different products.
- Round 2 did real work: all three seats corrected the shared round-1 error that egg macros were missing from the brief (they are in the brief and now included in the ruled total); Dimensions conceded the 68 g cooked-serving-weight point; Portions conceded the secondary-citation weakness of the USDA leg. No seat moved its central ruling.
- What would change the verdict: a current box label or live USDA FDC page for UPC 00077900194160 showing a serving other than 2 patties / 68 g = 130 cal; Pete stating the eggs were cooked with added fat (+~36 cal for 2 eggs); the patties being a different variant (Heat 'n Serve 120, Maple 110 per 2 patties); a weighed serving showing the patties eaten did not total 68 g.
- Day impact: Nov 26 = 0 + 274 = 274 of 2,160 — 1,886 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED (Chrome extension browser, Nov 26, 11:19-11:21 EST, fresh reload readback). Pre-check confirmed the Nov 26 diary empty (0 cal, goal 2,160). Eggs 144 via the USDA raw large-egg entry (72/egg; diary shows 12P/10F/1C); patties 130 via the Jimmy Dean entry verified at 130 cal per 2 patties (13P/2C/8F) — the saved entry with the wrong piece basis was NOT used, nor any 70-cal/patty, 50-cal/patty, or links entry; no butter/oil entry added. Breakfast 274, day total 274 of 2,160, 1,886 remaining — exact match. Diary tab left open.
- Running statistics: deferred — recompute Records #10-#29 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #30 — Nov 26, 2026 lunch, tomato soup with Texas-toast croutons and shredded cheese

Photo report, photo ~/workspace/user/files/46240_2_ca6s.jpg. Pete's words: "Lunch but he ate three bites before I forgot to take the picture" — three bites were already eaten before the photo, so the visible amount is slightly less than the full serving. Council log: `~/workspace/council_log_2026-11-26.md` ("14:06 — Nov 26 lunch" section). Confidence: MEDIUM (soup identity/preparation unconfirmed and load-bearing; household bowl's 2.4-cup brim volume unverified; starting crouton/cheese counts unknown). Lunch precision tag: `estimated`. Clean council run — no Judge (seats converged in round 2 to a 17-cal spread, gate not met); verdict is the seat consensus.

Quick estimate (chat agent, before the council): ~270 — tomato soup ~135 (1.5 cups at 90/cup, Campbell's condensed water-prepared basis), croutons ~80 (~8 pieces at ~10 each), shredded cheese ~55 (~2 Tbsp). The three-bites add-back was NOT separately priced in the quick estimate.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Tomato soup, ~1.42 cups total (visible ~1.2 cups + ~0.25 cup add-back) | soup | 135 | ~128 | ~128 | ~128 | — (no Judge) | ~128 (Campbell's Condensed Tomato Soup prepared with water, 90 cal/cup, label Nov 2026 direct; thin, bright-red, non-creamy appearance supports water-prepared over milk/bisque) | ~128 (MFP logging pending) | 0% | −5.2% | n/a |
| Texas-toast croutons, 9–10 pieces (8 visible + 1–2 in the three bites) | topping | ~80 | ~93 | ~93 | ~93 | — | ~93 (~10 cal per piece, 30 cal per 3 pieces / 7 g, Fresh Gourmet / Giant Eagle, direct) | ~93 (pending) | 0% | +16.3% | n/a |
| Shredded cheese, ~1.25–1.5 Tbsp | topping | ~55 | ~39 | ~39 | ~39 | — | ~39 (Kraft Finely Shredded Sharp Cheddar, 110 cal per 1/4 cup / 28 g, ShopRite Nov 2026 direct; USDA FDC 173414 gives 114) | ~39 (pending) | 0% | −29.1% | n/a |
| Three-bites add-back | — | not priced | ~44 | ~44 | ~44 | — | — | included in the items above | — | — | n/a |
| Meal total | — | ~270 | — | — | — | — | — | ~260 (pending) | 0% | −3.7% | n/a |

Notes:
- Meal −10 cal / −3.7% vs the quick estimate — NOT material. Croutons +16.3% — MATERIAL on the % test only (under the 100-cal absolute bar). Cheese −29.1% — MATERIAL on the % test. Soup −5.2% — not material.
- Three-bites add-back, stated separately: ~44 cal — soup ~0.25 cup (~22 cal) + 1–2 croutons (~15 cal) + cheese ~0.25–0.5 Tbsp (~7 cal) — on a visible-only subtotal of ~216 cal.
- Round 2 did real work: Portions conceded Dimensions' lower visible volume (~1.15 cups central) and cheese count, moving ~290 → ~258; Photo Comparator conceded the same visible-volume centre, moving ~300 → ~253, and rebutted Portions' 2 croutons in the three bites; Dimensions conceded the other seats' higher visible soup (~1.25 cups) and crouton count (10 total), moving ~253 → ~270, while rebutting both seats' ~2 Tbsp cheese total as far above the ~10–15 visible shreds. Remaining disagreement: soup volume (1.35 vs 1.40 vs 1.5 cups), croutons (9 vs 10), cheese (35 vs 41 cal).
- What would change the verdict: Pete confirming the soup was prepared with milk/cream (+~100–115 cal at this volume) or was a bisque (condensed bisque +~30 cal at 1.42 cups; Slow Kettle +~243 cal); a measured bowl fill showing the full serving was ≤1.25 cups or ≥1.75 cups; a count showing ≥12 croutons or ≥2 Tbsp cheese served; the physical can label showing the older 110-cal condensed serving (+~28 cal at 1.42 cups).
- Day impact: breakfast is now 434 (eggs 144 + patties 130 + mocha 160, logged and verified Nov 26, 14:10-14:12 EST — see the mocha note below), so lunch ~260 puts the day at 434 + 260 = 694 of 2,160, 1,466 remaining. The council's own day total (274 + 260 = 534) was computed before the mocha was logged and is superseded.
- MyFitnessPal logging status: LOGGED AND VERIFIED (device browser window, Nov 26, 14:12-14:16 EST, fresh reload readback). Pre-check confirmed breakfast 434, lunch empty. All three items via database entries, no customs needed: Campbell's Tomato Soup 128 (entry verified 90 cal per 0.5 cup condensed, quantity 1.42 servings, prepared with water); Texas Toast Seasond Croutons 93 (30 cal per 3 pieces, quantity 9.3 pieces — entry macros 15C/3F vs the council's approximate 12C/5F, calories exact); Kroger Shredded Cheddar Cheese 39 (110 cal per 1/4 cup, quantity 1.42 Tbsp). No milk-prepared/bisque soup or New York Bakery crouton entry used. Lunch 260, breakfast 434, day total 694 of 2,160, 1,466 remaining — exact match. Dinner and snacks empty. Diary tab left open.
- Mocha note (Nov 26, 14:07-14:12 EST): Pete asked whether the mocha was logged; a fresh read-only diary check confirmed no mocha anywhere in the Nov 26 diary. Pete confirmed he had the usual mocha and set a standing rule — if he hasn't mentioned it by noon on a day, ask whether he had one (recorded in ~/MEMORY.md). The mocha was then logged via the device browser: "Homemade - Pete's Mocha" ×1 = 160 (26C/4F/6P/24 sugar). The browser task briefly added Oikos Triple Zero yogurt (90 cal) by a wrong-checkbox selection and removed it immediately; the fresh-reload readback is clean: breakfast 434 (eggs 144 + patties 130 + mocha 160), day 434 of 2,160, 1,726 remaining, lunch/dinner/snacks empty.
- Running statistics: deferred — recompute Records #10-#30 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #31 — Nov 26, 2026 lunch add-on, 3 bites of a grilled ham and cheese sandwich corner (honey wheat)

Text-only report, no photo. Pete's words: "I also have three bites of the corner of a ham and cheese that Julia grilled" / "Made with honey wheat". Council log: `~/workspace/council_log_2026-11-26.md` ("15:08 — Nov 26 lunch add-on" section). Confidence: LOW (Judge ruling — more than 2 open NEED lines; the bite fraction is judged, not measured). Add-on precision tag: `estimated`. Judge SPAWNED — gate met (Dimensions low confidence; bite fraction unresolved; >2 open NEED lines).

Quick estimate (chat agent, before the council): ~60 — full sandwich ~400, three bites of a corner ≈ 1/6 to 1/8 of the sandwich ≈ 50–67.

| Item | Category | Automatic (quick est) | Dimensions (R2) | Portions (R2) | Photo Comparator (R2) | Judge blind | Published / third-party | Final logged | Var final vs Judge | Var final vs automatic | Var published vs Judge |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Grilled ham and cheese sandwich bites, 3 bites of the corner, honey wheat (~1/6 of a ~382-cal sandwich) | sandwich | ~60 | ~60 | ~60 | ~60 | ~60 | ~60 (three independent routes converge: volume ~40–70 central ~60; portions build 382 ÷ 6 ≈ 64; published references ~400 ÷ 6 ≈ 67) | ~60 (MFP logging pending) | 0% | 0% | n/a |
| Meal total (lunch) | — | 320 (260 + 60) | — | — | — | — | — | 320 (pending) | 0% | 0% | n/a |

Notes:
- Add-on 0 cal (0%) vs the quick estimate — NO material-error flags. Full lunch 320 vs 320 — 0%. Even at the range ends (A ~45 / C ~80), the lunch total would be 305 or 340 vs 320 — a 4.7–6.3% meal-level difference, below the 10% meal threshold.
- Full sandwich ruled ~380–400 cal. Pack-consistent build ~382: 2 slices honey wheat at 70 cal (26 g, Sara Lee / Nature's Own, USDA FDC 2569022) + 2 oz deli ham at 30 cal/oz (Boar's Head, 60 cal per 2 oz) + 1 slice cheddar at 80 cal (Sargento, 19 g) + 1 Tbsp butter at 102 cal (USDA FDC 173410). Published cluster corroborates: Home Chef 400, Tastes Better From Scratch 410, generic 410. Heavy end 427–473 cal (UMD Dining, honey wheat/cheddar — internally inconsistent pair).
- Fraction eaten ruled ~1/6 (range ~1/8–1/5). Three corner bites; the tapered corner tip argues against 1/5. No published value exists for "three bites of the corner" — the fraction is judged, not measured.
- Round 2 did real work: Dimensions conceded the tapered-corner point (range trimmed 40–80 → 40–70); Portions and Photo Comparator both caught that Dimensions' "USDA-derived buttered build-up 410 (2 bread 154 + 2 cheese 154 + 1 Tbsp butter 102)" omits ham and matches neither the pack's bread (70 vs 120) nor cheese (80 vs 113–114) values. That rebuttal was partly misaimed — the 154-cal build is in the evidence pack itself as a USDA-derived American-cheese build-up (77 cal/slice bread and cheese, no ham) — but the conclusion stands: it is the wrong build for honey wheat/cheddar/ham, and the corrected ~382-cal build is pack-consistent. The Judge weighed this accordingly. No hollow self-counters.
- What would change the verdict: Julia confirming a heavy build (120-cal bread slices, two cheese slices, or ~2 Tbsp butter absorbed, pushing the whole sandwich to ~470 cal) or bites totalling ~1/5 of the sandwich → C ~80 cal; confirmation the bites were only ~1/8 of a light ~360-cal sandwich → A ~45 cal.
- Day impact: lunch 260 + 60 = 320; Nov 26 day 694 + 60 = 754 of 2,160, 1,406 remaining.
- MyFitnessPal logging status: LOGGED AND VERIFIED (device browser window, Nov 26, 15:14-15:17 EST, fresh reload readback). Pre-check confirmed breakfast 434, lunch 260, no sandwich-bites entry. The earlier diary tab was gone when the session resumed, so the diary was reopened in a new tab; the state matched exactly. Custom entry created as "Generic - Grilled Ham & Cheese Sandwich Bites, Honey Wheat (Nov 26)", 1 serving = 60 cal (4C/4F/3P), not shared with the database; no 330-cal or 470+-cal database entry used. Lunch 320, day total 754 of 2,160, 1,406 remaining — exact match. Dinner and snacks empty. Diary tab left open.
- Running statistics: deferred — recompute Records #10-#31 together once Record #10's Viaggio correction is confirmed in MyFitnessPal.

## Record #32 — 2026-11-26 — Nov 26 dinner, Thanksgiving plate (ham, potatoes, casserole, fruit salad, olives, cider sips)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Ham steak (~115-120 g) | 185 | 160 | -25 | -13.5% | No |
| Mashed potatoes (~180-185 g) | 220 | 205 | -15 | -6.8% | No |
| Cheesy broccoli casserole (~132 g) | 500 | 300 | -200 | -40.0% | Yes (both tests) |
| Fruit salad (~150-180 g) | 120 | 125 | +5 | +4.2% | No |
| Green olives (15 assumed) | 60 | 60 | 0 | 0.0% | No |
| Apple cider sips (~1.5 fl oz) | 20 | 22 | +2 | +10.0% | No |
| **Dinner** | **~1,100** | **~870** | **-230** | **-20.9%** | **Yes (meal, Pete's correction)** |

- Confidence: MEDIUM. Precision tag: estimated. Judge: not spawned (seats converged in round 2, centrals 862-882, no material disagreement).
- Root cause of the meal flag: the quick estimate photo-sized the casserole at ~220 g / ~500 cal; Pete corrected it twice mid-council — first to 1/24 of the Nov 25 batch (~202 cal), then to "Maybe 300cal" (~1/16 of the batch, ~132 g at the 2.27 cal/g recipe density). Vs the corrected ~900 baseline the meal is -3.3%, NOT material. The casserole was ruled on Pete's revised figure, not the photo.
- Casserole basis: Nov 25 double-recipe batch, ~4,836 cal / ~2,132 g, density ~2.27 cal/g on REGULAR mayo (mayo type still unconfirmed; light-mayo alternative at the same weight ~190 cal). Pete's serving: ~300 cal, ~5.4P/9.6C/27.6F.
- Ham basis: USDA FDC 168555-style spread — Smithfield boneless label 90 cal/3 oz vs FNDDS generic 117 vs extra-lean cured 122 vs generic compilation 145 cal/100 g; ruled ~160 at ~115-120 g. Potatoes: USDA FDC 168555 home-prepared whole milk and butter, 113 cal/100 g, 237 cal/cup, ~0.85 cup = ~205; no extra butter stacked on.
- Fruit salad: apple 52, orange 47, grapes 69 cal/100 g; white pieces unidentified (sweetened coconut 501 vs mini marshmallows 318 cal/100 g) but visibly small. Olives: USDA FDC 169096, ~4 cal per pitted olive, count from the shared bowl unknown — 15 assumed, stated. Cider: USDA FDC 2709319, 114 cal/8 fl oz; glass was about half full, Pete drank a couple of sips only — ~1.5 fl oz = ~22 cal ruled, not the half glass (~60) or a full glass (~114-120).
- Day: 844 + 870 = 1,714 of 2,160, 446 remaining.
- Status: logged/verified Nov 26, 2026 (device browser, 18:26-18:34 EST). Dinner logged 866 vs ruled 870 (-4 cal, entry rounding only: ham 159 vs 160, potatoes 201 vs 205, cider 21 vs 22). Day total 1,710 of 2,160, 450 remaining.
- CORRECTION (Pete, Nov 26, 6:54 PM EST, same evening): olives were 30-40, not the assumed 15 — corrected to the midpoint 35 olives = 140 cal (+80, +133%, MATERIAL on the % test). Cider: Pete drank the whole glass, which was 6-7 oz, not the sips only — corrected from 1.5 fl oz (21 cal) to 6.5 fl oz (93 cal, +72, +343% vs the sips, MATERIAL on the % test; the interim 4 fl oz instruction was superseded before it was applied). Corrected dinner 1,018 (+152, +17.5% vs the logged 866, MATERIAL at meal level), corrected day 1,862 of 2,160, 298 remaining. Verified by diary readback (device browser, 18:54-18:56 EST).
- Open: mayo type (light would cut the casserole ~110 cal at the same weight); olive count (each 5 olives = +/-20 cal); white fruit-salad pieces identity; potato recipe (heavy-cream holiday mash would add ~150 cal); ham weight unmeasured.

Running statistics: deferred — recompute Records #10-#32 together once the Nov 20 correction is confirmed.

## Record #33 — 2026-11-26 — Nov 26 evening snack, fruit cobbler (medium bowl) + 3 Hershey's Kisses

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Fruit cobbler (~3/4 cup, ~160-190 g) | 350 | 400 | +50 | +14.3% | No |
| Hershey's Kisses (3) | 70 | 67 | -3 | -4.3% | No |
| **Snack** | **~420** | **~467** | **+47** | **+11.2%** | **Yes (meal, marginal)** |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED (gate met — Dimensions Estimator low confidence both rounds; load-bearing bowl volume unestablished; >2 open NEED lines). Text-only report, no photo.
- Cobbler basis: FNDDS density range 217-237 cal/100 g across fruit types (apple 217, berry 231 FDC 2708020, cherry 237, peach 217); berry cobbler 499 cal/cup (217 g), apple 423 cal/cup (217 g); commercial branded 350 cal/113 g (310 cal/100 g); generic 250 cal/150 g (167 cal/100 g). Ruled ~3/4 cup / ~160-190 g, midpoint ~400 cal (range 350-450). The quick estimate's ~300 cal/cup density is implausible (120-138 cal/100 g, below every density in the pack) — it was right-ish for the wrong reasons (volume overstated at 1-1.5 cups, density understated).
- Kisses basis: official label 200 cal per 9 pieces (41 g), ~22.2 cal each, 3 = ~67 cal, tag label-verified. Contested: FatSecret 220, EatThisMuch 230, URochester 219 per 9 pieces; some packages photographed "160 CALORIES PER 9 PIECES" (smaller-piece variant suspected) — do not use aggregator or variant entries.
- Nov 25 berry cobbler (~300/serving, range 230-410) used as a reference check only, not copied — different serving. Pack contradiction flagged: seats anchored the Nov 25 serving at 125 g, but the pack states the Nov 25 serving weight was not stated (125 g is only the FNDDS generic "quantity not specified" measure).
- Day: 1,862 + 467 = 2,329 of 2,160, 169 over (range 119-219 over).
- Status: logged/verified Nov 26, 2026 (device browser, 21:15-21:18 EST). Snacks logged 557 (Oikos Peach 90 + cobbler 400 + Kisses 67), day total 2,329 of 2,160, -169 — exact match. Cobbler first logged via Kroger Apple Fruit Cobbler database entry (250 cal/110 g slice, 227 cal/100 g) at 1.6 slices = 176 g = 400 cal; macros 3P/58C/18F vs the ruled ~4P/70C/15F. Fruit type was not Pete-confirmed, so the apple identity was an assumption — the density sits inside the ruled 217-237 range, so the calories hold regardless of fruit.
- CORRECTION (Pete, Nov 26, 9:23 PM EST): the cobbler was BERRY. Entry swapped the same evening (device browser, 21:23-21:25 EST): apple entry deleted, berry cobbler database entry added at 175 g = 404 cal (578 cal/cup, ~231 cal/100 g, FNDDS berry density; 5P/63C/16F). Snacks 561, day total 2,333 of 2,160, -173. Delta vs the apple entry: +4 cal, immaterial — the swap corrects the food identity, not the calories. Verified by diary readback.
- Open: cobbler fruit type; served bowl volume/weight and bowl capacity; whether it is the Nov 25 leftover; Kisses variety (milk chocolate assumed). A weighed bowl moves the ruling: ~125 g → Option A (~357 total); ~217-250 g → Option C (~570-650 total).

Running statistics: deferred — recompute Records #10-#33 together once the Nov 20 correction is confirmed.

## Record #34 — 2026-11-27 — Nov 27 lunch, grilled ham & cheese on honey wheat + cheesy broccoli casserole + fruit salad

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Grilled ham & cheese, honey wheat (full, homemade) | 380 | 440 | +60 | +15.8% | Yes (% test) |
| Cheesy broccoli casserole (~300 cal, Pete-ruled) | 450 | 300 | -150 | -33.3% | Yes (both tests) |
| Fruit salad (~190-195 g) | 130 | 155 | +25 | +19.2% | Yes (% test) |
| **Lunch** | **~960** | **~890** | **-70** | **-7.3%** | **No** |

- Confidence: MEDIUM. Precision tag: estimated. Judge: not spawned (seats converged in round 2, centrals 890/890/900, no material disagreement).
- Sandwich basis (Pete-stated build, supersedes the Nov 26 build): 2 slices honey wheat at 70 cal = 140, 2 slices Member's Mark cheddar at 80 cal = 160, 1 Tbsp butter 102, 2 thin ham slices ~1-1.5 oz at 30 cal/oz = ~30-45. Total ~440 (range 432-447). The +15.8% vs the quick estimate is a BUILD correction (second cheddar slice), not an estimation error.
- Casserole basis: DIFFERENT batch from Nov 25 — recipe/density unconfirmed. Pete first said maybe 1/24 of it, then revised to "might be closer to 300" cal — ruled on the revised ~300 (macros ~5.4P/9.6C/27.6F scaled from the Nov 25 batch as an approximation; at the Nov 25 density 2.27 cal/g, 300 cal would imply ~132 g, illustrative only). The -33.3% vs the quick estimate is Pete's correction from the photo-sized ~450, not a council error.
- Fruit salad basis: bowl ~190-195 g — apple ~70 g at 52 cal/100 g, banana ~55-60 g at 89 cal/100 g, orange/mandarin ~45-55 g at ~50 cal/100 g, white pieces ruled mini marshmallows ~10-14 g at 318 cal/100 g (~32-45 cal). Ruled ~155 (range 135-170). White-pieces identity is the load-bearing open question: coconut at 501 cal/100 g would push the salad to ~185 and lunch to ~925.
- Day: 0 + 890 = 890 of 2,160, 1,270 remaining. Nothing else logged today (no breakfast; Pete had no mocha this morning).
- Status: logged/verified Nov 27, 2026 (device browser, 13:12-13:17 EST). Lunch logged 895, day total 895 of 2,160, 1,265 remaining. Note: the council's '~890' total was a rounded figure — the ruled items sum to 895 (440 + 300 + 155), and the diary total is 895. No items were changed.
- Open: white-pieces identity (coconut vs marshmallow); casserole recipe/batch; fruit-salad weight; ham-slice weight.

Running statistics: deferred — recompute Records #10-#34 together once the Nov 20 correction is confirmed.

## Record #35 — 2026-11-27 — Nov 27 dinner, white rice + turkey edamame coleslaw Asian dish + yum yum sauce

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| White rice (0.85 cup, ~134 g) | 150 | 174 | +24 | +16.0% | Yes (% test) |
| Turkey edamame coleslaw mixture | 300 | 341 | +41 | +13.7% | No |
| Yum yum sauce (4 Tbsp) | 100 | 340 | +240 | +240.0% | Yes (both tests) |
| **Dinner** | **~550** | **~855** | **+305** | **+55.5%** | **Yes (meal)** |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED (gate met — all three seats low confidence; >2 open NEED lines).
- KEY CORRECTION: the brief's yum yum sauce rate (~25-30 cal/Tbsp) was WRONG. Research establishes ~75-103 cal/Tbsp (Terry Ho's Original bottled label 170 cal per 2 Tbsp = ~85 cal/Tbsp, Food Lion Nov 2026; homemade recipes cluster 80-103/Tbsp; Reduced Calorie ~45/Tbsp). The sauce alone is ~340 cal at 4 Tbsp — the quick estimate understated it roughly 2-3x. Do NOT use a generic yum yum entry at ~25-30 cal/Tbsp, and do NOT use the Reduced Calorie rate unless Pete confirms that bottle.
- Rice basis: USDA FDC 168878, 130 cal/100 g, 0.85 cup (~134 g) = ~174 cal (range 103-205); only a patch is visible at the plate edge, the rest is hidden under the mound.
- Mixture basis: ground turkey 135 g cooked (~4.8 oz) at the generic cooked rate 203 cal/100 g (FDC 171506) = ~274 cal (93% lean would be ~287, 85% lean ~348 at the same weight; lean % unknown); edamame ~22 g shelled (~10 pods, ~2 g beans/pod) at FDC 168411, 121 cal/100 g = ~27 cal; cabbage ~100-130 g (FDC 169975, 25 cal/100 g) + carrots ~30-40 g (FDC 170393, 41 cal/100 g) = ~40 cal. Mixture total ~341 (range ~279-410).
- Day: 895 + 855 = 1,750 of 2,160, 410 remaining (range ~215-625).
- Status: logged/verified Nov 27, 2026 — first at the first council's 855 (diary 856), then CORRECTED to the verified 907 (Record #36) by device browser 19:11-19:14 EST: dish 681 → 743, rice 175 → 164, dinner 907, day 1,802 of 2,160, 358 remaining — SUPERSEDED by the sauce-rate correction below.
- SAUCE CORRECTION (Pete, Nov 28, 2026): his yum yum is 60 cal/Tbsp, NOT the Terry Ho's Original 85 cal/Tbsp priced here. Sauce 4.0 Tbsp = 240 (not 340); dish 643 (not 743), dinner 807 (not 907), Nov 27 day 2,000 (not 2,100). Corrected in the diary and verified via Chrome extension (18:01-18:32 EST): the 743-cal entry was deleted and re-added as a new custom food at 643 cal (same name); the original 743-cal My Foods definition was left untouched, so no other date is affected. Note: the re-added 643-cal food carries the original entry's macros (55F/17C/43P) — fat is ~12 g high for a 643-cal food (should be ~43F); calories and day total are exact, macros on that one entry are overstated.
- Open: sauce brand and Tbsp poured (Reduced Calorie would cut ~160 cal); turkey lean %/weight; rice cups served (hidden bed); cooking oil (each retained tsp ~40 cal, a full Tbsp ~120 cal — no seat counted it); pods eaten.

Running statistics: deferred — recompute Records #10-#35 together once the Nov 20 correction is confirmed.

## Record #36 — 2026-11-27 — Nov 27 dinner MEASURE AND VERIFY (verification council, Pete-requested)

| Item | First council | Verified | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| White rice | 174 (0.85 cup) | 164 (0.80 cup) | -10 | -5.7% | No |
| Turkey edamame coleslaw mixture | 341 | 363 | +22 | +6.5% | No |
| — Ground turkey, cooked | 274 (135 g) | 284 (140 g) | +10 | +3.6% | No |
| — Edamame, shelled | 27 (~22 g) | 29 (~24 g) | +2 | +7.4% | No |
| — Cabbage / carrots / onion | 40 | 50 (~166 g) | +10 | +25.0% | No (10 cal absolute) |
| Yum yum sauce | 340 (4.0 Tbsp) | 340 (4.0 Tbsp) | 0 | 0.0% | No |
| Cooking oil (new line, in dish entry) | — | 40 (1 tsp retained) | +40 | — | — |
| **Dinner** | **855** | **907** | **+52** | **+6.1%** | **No (meal threshold 10%)** |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED (gate met by construction — first council LOW with >2 NEED lines).
- Verification methods: sauce by drizzle count (top-centre pool + right ribbon are ONE continuous drizzle — round 1's 5.0 Tbsp agreement was a shared double-count, not independent confirmation; verified 4.0 Tbsp, range 3.5-4.5); rice by plate scale (visible patch ~0.25 cup + hidden bed ~0.55 cup under a 6-6.5 in mound → 0.80 cup); mixture by mound volume (half-ellipsoid ~620 mL minus rice bed ~150-170 mL → ~450-470 mL mixture at ~0.70 g/mL ≈ 315-330 g; turkey ~41-42% share); edamame by pod count (7-10 visible + hidden, ~2 g beans/pod).
- Round 2 movement was real: Dimensions 1,007 → ~853, Portions 1,089 → ~904, Photo Comparator 795 → ~990 (all three conceded the sauce double-count). Judge ruled the median sauce 4.0 Tbsp and mixture ~330 g.
- The first council's 855 is CONFIRMED within materiality — no material error — but the verified central value is 52 cal higher. The single biggest verification lesson: a shared double-count can look like independent confirmation (all three seats agreed 5.0 Tbsp in round 1 by counting the same drizzle twice).
- Day: 895 + 907 = 1,802 of 2,160, 358 remaining (was 1,750 / 410 remaining).
- Status: verification complete; MFP correction logged/verified Nov 27, 2026 (device browser, 19:11-19:14 EST). Dinner 907, day 1,802 of 2,160, 358 remaining — SUPERSEDED by the sauce-rate correction below.
- SAUCE CORRECTION (Pete, Nov 28, 2026): his yum yum is 60 cal/Tbsp, NOT the Terry Ho's Original 85 cal/Tbsp priced here. Sauce 4.0 Tbsp = 240 (not 340); dish 643 (not 743), dinner 807 (not 907), Nov 27 day 2,000 (not 2,100). Corrected in the diary and verified via Chrome extension (18:01-18:32 EST): the 743-cal entry was deleted and re-added as a new custom food at 643 cal (same name); the original 743-cal My Foods definition was left untouched. The verified 4.0 Tbsp sauce amount stands — only the rate changed. Note: the re-added 643-cal food carries the original entry's macros (55F/17C/43P) — fat ~12 g high for a 643-cal food (should be ~43F); calories and day total are exact.
- Final Nov 27: breakfast 0, lunch 895, dinner 807, snacks 298, day 2,000 of 2,160, 160 remaining — logged/verified.
- Open: turkey leanness (85% lean at 258 cal/100 g vs generic 203 swings ±77 cal at 140 g); sauce product (Original 85/Tbsp vs Reduced Calorie 45/Tbsp swings ±160 cal at 4 Tbsp; bottle not legible); retained cooking oil 0-2 tsp (0-80 cal, assumed 1 tsp); no Pete-stated quantities; rice mostly hidden.

Running statistics: deferred — recompute Records #10-#36 together once the Nov 20 correction is confirmed.

## Record #37 — 2026-11-27 — Nov 27 snack, Pioneer Coffee House mocha, medium hot, no whipped cream

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Pioneer Coffee mocha, medium hot, no whip | 160 (Pete's usual) | 310 | +150 | +93.8% | Yes (both tests) |

- Confidence: LOW. Precision tag: estimated. No council — this was a lookup, not a photo estimate: Pioneer Coffee House (Dalton, OH) publishes NO nutrition for its mocha (checked their site, their Square ordering page, and menu aggregators — no menu nutrition anywhere), so the value is priced from published standard shop-mocha recipes, not a photo portion.
- Basis: standard 16 oz (Grande/medium) hot mocha with 2% milk and whipped cream = 370 cal (Starbucks official, corroborated across 5 sources, Nov 2026; 15F/43C/14P, 35g sugar). Without whipped cream ~290 (whip ≈ 80 cal). Pioneer uses Hartzler Dairy milk (whole milk per reviews), adding ~20 cal vs 2% → central value ~310 (range ~290-330). An independent coffee shop's published menu lists a medium hot mocha at 310 cal, corroborating the central value.
- Pete's answers, in order: had the mocha after lunch; from Pioneer Coffee in Dalton; medium; hot, no whipped cream; then "It was 12oz" — the 12 oz figure is ground truth and supersedes "medium" (12 oz is the small/Tall at most shops; Pioneer's size naming is unconfirmed). Corrected value ~250 cal (range ~230-260): standard 12 oz hot mocha with 2% milk and whip = 290 (Starbucks official); without whip ~230; whole milk adds ~20 → ~250. The initial 160 (his homemade mocha value) was NOT used — Pete said "No, look up pioneer coffee house mocha" and the logging was held before anything was entered (the unsaved 160 custom-food form was discarded; diary verified at 1,850 with no mocha). The 310 figure (16 oz) was sent to the browser task and then corrected to 250 by an update before the readback — verify the diary shows 250, not 310.
- Day: 1,850 + 250 = 2,100 of 2,160, 60 remaining. (Note: the chat agent's message to Pete said 2,110 / 50 remaining — arithmetic slip; 1,850 + 250 = 2,100, and the diary readback confirms 2,100 / 60. The browser task caught it.)
- Status: logged/verified Nov 27, 2026 (device browser, 20:05-20:08 EST). The 310-cal 16 oz version was never saved — the custom-food form was corrected to 250 before saving. Snacks 298 (olives 48 + mocha 250), day 2,100 of 2,160, 60 remaining. Nov 27 is FINAL at 2,100.
- Open: Pioneer publishes no nutrition, so 310 is a comparable-based estimate; if Pete recalls the milk (2% vs whole) or sauce amount, adjust by ~20 cal (milk) or ~25 cal per sauce pump.

Running statistics: deferred — recompute Records #10-#37 together once the Nov 20 correction is confirmed.

## Record #38 — 2026-11-28 — Nov 28 breakfast, sugar-free mocha (homemade, text report)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Sugar-free mocha (2/3 cup 2% milk, 2 shots, 1 Tbsp SF sauce) | ~100 | ~98 | -2 | -2.0% | No |
| vs usual Pete's Mocha value | 160 | 98 | -62 | -38.8% | Yes (both tests) |

- Confidence: MEDIUM (with a caveat — see below). Precision tag: estimated. Judge: SPAWNED (gate met — one seat low; load-bearing sauce-brand fact open).
- Basis: 2% milk 2/3 cup ~81 cal (USDA FDC 171267, 122 cal/cup); espresso double shot ~5-6 cal (USDA FDC 171891, 9 cal/100 g); sugar-free chocolate sauce 1 Tbsp ~11 cal (DaVinci Gourmet sugar-free chocolate sauce, midpoint of 15-30 cal per 2 Tbsp = 7.5-15 cal/Tbsp). Total ~98 (range 87-137), macros ~5-6P/8-10C/3-4F, most from the milk.
- Key Round 2 finding: pump mismatch — the brief's "1 pump = 0.5 fl oz = 1 Tbsp" matches a SAUCE pump only (syrup pumps dispense 1/4 fl oz). Ghirardelli makes NO sugar-free chocolate sauce, so no like-for-like sauce swap exists. Hershey's Zero Sugar (5 cal/Tbsp, label undisputed) was REJECTED as the central value — nothing establishes Pete used Hershey's.
- Confidence caveat (coordinator's honest note, recorded in the log): the Judge reported "OPEN NEEDS: none" because the Judge brief summarized the rounds without the NEED lines. The record actually has three shared open NEED lines (sauce brand/label, homemade vs shop, milk/sauce macros). By the ">2 open NEED lines" test alone the confidence would be LOW; the Judge's MEDIUM is defensible on the medium row (the decision hinges on a cheap-to-check fact — asking Pete the brand). Ruled value (~98) unaffected — seats converged at 98-100.
- What would change it: sauce brand (Smucker's at 50 cal/Tbsp → ~137; a 0-cal Torani/DaVinci syrup → ~87), milk amount (1/2 vs 2/3 cup moves the base ~20 cal), shop vs homemade.
- Day: 0 + 98 = 98 of 2,160, 2,062 remaining. This counts as Pete's morning mocha for Nov 28 (noon mocha check covered).
- Status: logged/verified Nov 28, 2026 (device browser, 09:37-09:40 EST). New custom food "Sugar-Free Mocha, Homemade (Nov 28)" at 98 cal (6P/9C/4F), breakfast 98, day 98 of 2,160, 2,062 remaining — exact match.

Running statistics: deferred — recompute Records #10-#38 together once the Nov 20 correction is confirmed.

## Record #39 — 2026-11-28 — Nov 28 lunch, small banana + 4 pc spicy crab roll (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Small banana | ~90 | 90 | 0 | 0.0% | No |
| Spicy crab roll, 4 pc | ~180 | 185 | +5 | +2.8% | No |
| Wasabi dab | ~2-5 | 5 | ~0 | ~0% | No |
| Lunch total | ~275 | 280 | +5 | +1.8% | No |

- Confidence: LOW (Judge). Precision tag: estimated.
- Basis: banana USDA FDC ID 173944 (SR Legacy), small 101 g = 90 kcal — Pete's "small" rules. Sushi: EatBetter spicy California roll, 183 kcal/100 g (USDA-compiled, Oct 19 2026), closest analogue matching the visible composition (surimi + avocado + cucumber + spicy mayo); piece weight ~25 g/piece (~100 g for 4), between EatBetter's 22 g/piece and Dimensions' measured 110-130 g. Wasabi ~2-5 g dab, 5 cal (prepared paste 19 kcal/tsp vs raw root 5 kcal/tsp — immaterial either way).
- Judge's key findings: the real disagreement is grocery surimi pack (~90-136 kcal) vs heavier restaurant-style roll (~160-210 kcal), driven by piece weight and density — FACTUAL, checkable. Evidence supports the heavier cluster: Moji at 106 kcal/100 g sits below the seasoned-rice range (140-161 kcal/100 g) and is implausible for a roll with visible avocado and mayo; Fusia lists no avocado, contradicting the photo; Fusia's direct 28.4 g/piece supports heavier pieces. Round-2 corrections: Dimensions' ~28-34 kcal/tsp drizzle added on top of the EatBetter rate (double-count — the drizzle justifies the high rate, not an addition on top of it) and Portions treating EatBetter's 22 g/piece as Pete's piece weight.
- Round-2 finals: 280 / 275 / 285 (Dimensions / Portions / Photo Comparator). All three agreed the drizzle is NOT additive on top of the EatBetter rate and the plastic wrap is a weak signal next to the visible avocado and heavy drizzle.
- What would change it: vendor label at ~110 kcal/100 g or weighed weight <=90 g for the 4 pieces → sushi ~110-135, lunch ~205-230; weighed weight >=130 g → sushi ~210-238, lunch ~305-333. Open NEEDs: vendor/product label and recipe (avocado and mayo quantity); weighed piece/roll weight (and true plate diameter); whether the mayo drizzle is already included in the published roll value or additional; whether Pete ate the wasabi and whether prepared paste or raw root; banana macros and exact banana weight.
- Day: 98 + 280 = 378 of 2,160, 1,782 remaining (range 348-408).
- Status: logged/verified Nov 28, 2026 (device browser, 12:33-12:38 EST). Banana via USDA small-banana database entry (101 g, 90 cal); spicy crab roll as new custom food "Spicy Crab Roll, 4 pc (Nov 28)" at 185 cal (no database entry matched ~46/piece; closest 4-piece entry was 180, lean Moji entries not used); wasabi via Kizami Wasabi 5 g entry at 5 cal. Lunch 280, day 378 of 2,160, 1,782 remaining — exact match.

Running statistics: deferred — recompute Records #10-#39 together once the Nov 20 correction is confirmed.

## Record #40 — 2026-11-28 — Nov 28 snack, Fairlife Nutrition Plan chocolate shake, 11.5 fl oz (label photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Fairlife Nutrition Plan chocolate, 1 bottle (11.5 fl oz) | 150 | 150 | 0 | 0.0% | No |

- Confidence: HIGH. Precision tag: tracked. Judge: NOT spawned (gate not met — all three seats high confidence, full convergence, no material disagreement).
- Label serving size (the standing check): the whole bottle is ONE serving — fairlife.com declares serving size 1 bottle (340 mL), servings per container 1 (crawled 2026-11-28). The photo's front label prints all three headline claims (30g protein, 2g sugar, 150 calories) plus "11.5 FL OZ (340 mL)", matching the published label exactly. No scaling, no portion estimate.
- Full panel: fat 2.5 g (sat 1.5 g), cholesterol 25 mg, sodium 230 mg, carbs 4 g (fiber 1 g, sugars 2 g, added sugars 0 g), protein 30 g, vitamin D 5 mcg, calcium 730 mg, iron 1.9 mg, potassium 460 mg.
- Macro-consistency check: 30x4 + 4x4 + 2.5x9 = 158.5 cal vs the 150 label (+5.7%, label rounding) — below the material-error threshold, so log the label value, not the Atwater sum. The ~159-cal argument was rebutted in round 2 on exactly this ground.
- Variant check: this is the 30g Nutrition Plan, NOT Core Power (26g, 14 oz, 170 cal) or Core Power Elite (42g, 14 oz, 230 cal) — ruled out by the photo's 30g / 11.5 fl oz / Nutrition Plan line. No 42g Nutrition Plan exists; reseller titles conflating the lines are a naming error. The reported 14 fl oz Nutrition Plan (160 cal) is unverified and not on fairlife.com.
- What would change it: a back-panel photo showing a different serving size or calorie value; visible remaining volume showing only part of the bottle was drunk; a different bottle size/protein amount in the photo. The one shared open NEED (back-panel photo/transcription) touches only minor macros beyond the front label.
- Day: 378 + 150 = 528 of 2,160, 1,632 remaining.
- Status: logged/verified Nov 28, 2026 (device browser, 14:23-14:29 EST). No database entry matched the label (four checked, all showed 3g fat vs the label's 2.5g) — logged as new custom food "Fairlife - Nutrition Plan, Chocolate (Nov 28)" at 150 cal, 30P/4C/2.5F (diary displays fat rounded to 3g). Oikos Triple Zero Cherry added in the same snack via the verified database entry at 90 cal. Snacks 240, day 618 of 2,160, 1,542 remaining — exact match.

Running statistics: deferred — recompute Records #10-#40 together once the Nov 20 correction is confirmed.

## Record #41 — 2026-11-28 — Nov 28 afternoon snack, usual mocha + squirt of canned whipped cream (text report)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Pete's usual mocha (settled) | 160 | 160 | 0 | 0.0% | No |
| Canned whipped cream, one squirt | ~15 | ~15 | 0 | 0.0% | No |
| Snack total | ~175 | ~175 | 0 | 0.0% | No |

- Confidence: LOW (Judge). Precision tag: estimated.
- Basis: mocha 160 cal SETTLED ("Homemade - Pete's Mocha", Nov 22, 2026 decision, not re-derived). Whipped cream: Reddi-wip Original label 15 cal, 1 g fat, 1 g carbs, 1 g sugars per 2 Tbsp (5 g), convergent across ShopRite (crawled Nov 28, 2026), Conagra Quality Attribute Sheets (Feb/Sep 2024), USDA Branded mirror, and EWG (Aug 2026 capture); Kroger Original/Extra Creamy and Great Value canned Extra Creamy identical at 15 cal per 2 Tbsp. Squirt assumed 2 Tbsp / 5 g; range 1-4 Tbsp (2.5-10 g) = 7-30 cal. Total ~175 (range 167-190), macros ~27C/5F/6P, 25 g sugar.
- The squirt itself is NOT established: no manufacturer, FDA, or USDA source defines a "squirt" in grams or Tbsp. The 2-Tbsp central rests on a BodyPal editorial assertion ("two tablespoons, the amount most people push onto a mug"), not a measurement — the Judge ruled that editorial cannot set a floor, so the 167 cal lower bound stands. The upper tail is real but weakly sourced: a Facebook creator's weighed "modest puff" was 33 g = 75 cal (Apr 29, 2026, anecdotal) and a weak-source tall-beverage serving 19 g ≈ 60 cal — either would put the snack at ~220-235 cal. (Portions noted the 33 g / 75 cal figure implies ~2.27 cal/g, inconsistent with the label's 3.0 cal/g, which would give ~99 cal at 33 g.)
- Judge's threshold ruling: the SNACK TOTAL governs the material-error flag, not the squirt in isolation. 175→190 cal is +15 / +8.6%, under both the item >15% and meal >10% limbs — no material-error flag on the ruled range. If the squirt were logged as its own standalone item, 15→30 cal is +100%, which would exceed the >15% relative limb. A 220-235 cal snack would be +25.7-34.3% over 175 cal and would flag.
- What would change it: a weighed squirt in grams plus brand/variant — if ~19-33 g, the squirt central moves to ~60-75 cal and the snack to ~220-235 cal; if ~2.5-3 g, the snack central moves to ~167 cal; Fat Free or Non-Dairy adjusts the squirt by -10 or -5 cal respectively at 2 Tbsp. A photo of the dollop size would also narrow the range.
- Day: 618 + 175 = 793 of 2,160, 1,367 remaining (range 785-808; generous-squirt tail 838-853).
- This is a SECOND mocha today — the sugar-free mocha (98 cal) is already in breakfast. Do not merge or re-log it.
- Status: logged/verified Nov 28, 2026 (device browser, 15:31-15:33 EST). Mocha via the settled "Homemade - Pete's Mocha" entry at 160 cal; whipped cream via the "Reddi-wip - Whipped Cream" database entry at 15 cal per 2 Tbsp — two separate entries, not merged. Snacks 415, day 793 of 2,160, 1,367 remaining — exact match.
- CORRECTION (Pete, Nov 28, 2026, 15:38 EST): "I probably get more like 2-3x that" — his squirt is 2-3x the ruled 2-Tbsp squirt. Pete's stated quantity is ground truth: squirt corrected to ~38 cal (2.5x, 5 Tbsp, range 30-45), snack ~198 (range 190-205), day 816 of 2,160, 1,344 remaining. Correction logged/verified via Chrome extension (15:39 EST): Reddi-wip entry changed from 1 serving (2 Tbsp, 15 cal) to 2.5 servings (5 Tbsp, 38 cal); mocha untouched at 160. The council's 2-Tbsp central understated Pete's actual squirt by ~23 cal (+153% on the squirt, +13.1% on the snack) — the editorial "2 Tbsp is what most people push" did not describe Pete's squirt.

Running statistics: deferred — recompute Records #10-#41 together once the Nov 20 correction is confirmed.

## Record #42 — 2026-11-28 — Nov 28 dinner, turkey slaw Asian dish with edamame and yum yum, NO rice (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Turkey/slaw/edamame mixture | ~363 | ~375 | +12 | +3.3% | No |
| Yum yum sauce (4.0 Tbsp) | 340 | 340 | 0 | 0.0% | No |
| Cooking oil (1 tsp retained) | 40 | 40 | 0 | 0.0% | No |
| Rice | 0 | 0 | 0 | — | No |
| Dinner total | ~743 | ~755 | +12 | +1.6% | No |

- Confidence: LOW (coordinator's rubric call — no Judge spawned, but 4+ shared open NEED lines). Precision tag: estimated.
- Basis: mixture ~375 cal — turkey ~145 g cooked = 294 at generic 203 cal/100 g (USDA SR Legacy FDC 171506); slaw ~170 g = 51 at ~30 cal/100 g blend; edamame ~25 g shelled = 30 at 121 cal/100 g (FDC 168411). Sauce 340 cal at 4.0 Tbsp (Terry Ho's Original, 170 cal per 2 Tbsp, Food Lion panel 2026-11, = 85 cal/Tbsp); tonight's photo shows one continuous drizzle counted once — not separate dollops — avoiding yesterday's double-count error. Oil 40 cal (1 tsp retained, carried from yesterday's verified dish entry — assumption, not a photo measurement; range 0-80 cal if not the same batch). Rice 0 — Pete: "no rice".
- Round-2 finals: 755 / 755 / 743 (Dimensions / Portions / Photo Comparator). Dimensions 767 → 755 (conceded Photo Comparator's empty rim band — mixture centre 387 → ~375); Portions 743 → 755 (conceded part of Dimensions' mixture claim, turkey 140 → 145 g, but rebutted the full move to 387 since the volume/density conversion isn't in the evidence pack); Photo Comparator held 743 centre but widened its range to 640-920 (conceded Dimensions' hidden-depth point and 55-65% sauce coverage). All three agreed the sauce is one continuous pour counted once.
- Judge note: no Judge was spawned — the brief's gate is low confidence OR material disagreement; seats self-reported medium and centrals differ by only 12 cal. The coordinator ruled confidence LOW on the rubric's NEED-count test instead: the verdict rests on 4+ shared open NEED lines, including load-bearing sauce variant and turkey leanness. The central value is robust across the debate; the LOW reflects the unestablished facts, not seat disagreement.
- What would change it: sauce bottle label (Reduced Calorie at 4 Tbsp = 180 → dinner ~595); turkey package lean % (85% lean at 258 cal/100 g adds ~82 cal at 145 g); whether tonight is the same batch as yesterday (oil 0-80 cal); a weighed serving weight or the bowl's actual volume/depth. The range top (+165 cal, +22%) would cross the meal threshold — driven by sauce, turkey leanness, and oil uncertainty.
- Day: 816 + 755 = 1,571 of 2,160, 589 remaining (range 1,456-1,736).
- CORRECTION (Pete, Nov 28, 2026, 17:50 EST): "My yum yum is 60cal/tbsp" — his sauce is 60 cal/Tbsp, NOT the Terry Ho's Original 85 cal/Tbsp the council priced. Pete's stated rate is ground truth: sauce 4.0 Tbsp = 240 cal (not 340), dinner 655 (not 755), day 1,471 of 2,160, 689 remaining. The correction reached the running Chrome task before the custom food was saved — no 755-cal food was ever saved and none needed deleting.
- Status: logged/verified Nov 28, 2026 (Chrome extension, 17:49-17:59 EST). Custom food "Turkey Edamame Coleslaw with Yum Yum Sauce (Nov 28)" at 655 cal (~44P/15C/43F). Dinner 655, day 1,471 of 2,160, 689 remaining — exact match.

Running statistics: deferred — recompute Records #10-#42 together once the Nov 20 correction is confirmed.

## Record #43 — 2026-11-28 — Nov 28 dessert, white/vanilla layer cake slice with white frosting (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| White/vanilla layer cake slice (~110 g) | ~280 | ~400 | +120 | +42.9% | Yes (both tests) |
| Dessert total | ~280 | ~400 | +120 | +42.9% | Yes (both tests) |

- Confidence: LOW (coordinator's rubric call — no Judge spawned, but 3 shared open NEED lines). Precision tag: estimated.
- Basis: USDA FNDDS white cake with white icing, bakery, 359 kcal/100 g (FDC 2707891, published 10/31/2024); macros per 100 g 2.4P/14.3F/55C → at ~110 g ≈ 2.6P/60C/16F (sugars ~45 g). Full-slice value it is 2/3 of: ~530-628 cal (~580 midpoint) — FNDDS from-mix 2+ layer regular slice 150 g = 530 cal (FDC 2707892) to bakery 2+ layer regular 175 g = 628 cal.
- The fraction label is genuinely contested, but the number is not: Dimensions (R2) calls the wedge a full (or near-full) 1/12 wedge of a 9-inch 2-layer cake (~28-30° arc, ~2.4 in outer width match a standard 30° 1/12 slice, so the full-slice value would be ~400); Portions (R2) and Photo Comparator (R2) call it a small (2/3) slice of a 150-175 g full 2-layer slice (full-slice value ~530-628). Either way the wedge is ~108-110 g and ~390-400 cal.
- Round-2 finals: 400 / 400 / 390 (Dimensions / Portions / Photo Comparator). Dimensions 420 → 400 (conceded the arc-angle geometry and that its 628-kcal denominator was a tall bakery portion, not this ~2-in-high cake); Portions 410 → 400 (conceded the fraction label — its round-1 1-layer anchor was a mismatch for a 2-layer cake — while keeping the weight ~110 g); Photo Comparator 340 → 390 (conceded its arc was at the low end; its round-1 implied full slice of ~143 g fell below the pack's 150 g from-mix floor).
- Judge note: no Judge was spawned — the brief's gate is low confidence OR material disagreement; seats converged and self-reported medium. The coordinator ruled confidence LOW on the rubric's NEED-count test instead (3 shared open NEED lines: actual slice weight, cake diameter/slice count, homemade vs bakery/label). The LOW reflects unestablished facts, not seat disagreement.
- Quick-estimate error: the ~280 estimate treated ~420 as the full slice, but the pack's full 2-layer slice is 530-628 cal; ~400 is the 2/3 portion, not the full slice. A "small slice" at Pete's 2/3 rule still needs the right full-slice denominator — 2/3 of the wrong full slice is still wrong.
- Density check: USDA generic 353-359 sits below the 375 chocolate-cake density in the pack; branded white-cake range is 342-467/100 g. At branded densities (370-400) the same ~110 g slice would be ~410-440 cal — inside the ruled range.
- What would change it: a weighed slice weight (95 g → ~340; 117 g → ~420); the bakery label or cake diameter/slice count (settles the fraction label and the density, 359 USDA vs 370-400 branded); homemade vs bakery identity.
- Day: 1,666 + 400 = 2,066 of 2,160, 94 remaining (range 2,006-2,136).
- Status: logged/verified Nov 28, 2026 (Chrome extension, 20:01-20:28 EST). Custom food "White Vanilla Layer Cake with White Frosting (Nov 28)" at 400 cal (3P/60C/16F). Snacks 1,033, day 2,066 of 2,160, 94 remaining — exact match. (Note: the direct /food/create URL returned a 404; the task used the site's CREATE FOOD button instead.)

Running statistics: deferred — recompute Records #10-#43 together once the Nov 20 correction is confirmed.

## Record #44 — 2026-11-29 — Nov 29 lunch, half steak-fries meal + half chocolate mousse cheesecake slice (TCF) + two bites poke bowl (text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Half chocolate mousse cheesecake slice, TCF | 555 | 610 | +55 | +9.9% | No |
| Half steak-fries meal | 500 | ~580 | +80 | +16.0% | Yes (% test) |
| Two bites poke bowl | 70 | ~60 | -10 | -14.3% | No |
| Lunch total | ~1,100 | ~1,250 | +150 | +13.6% | Yes (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED (gate met — Photo Comparator low confidence, steak-half swing of ~360 cal unresolved, >2 open NEED lines).
- Basis: cheesecake 610 — official TCF Nutritional Guide, Summer 2026: restaurant slice 1,220 cal, 94F/85C/13P (menu page corroborates; FatSecret/EatThisMuch agree exactly); half = 610 (47F/42.5C/6.5P, sugars 34.5 g). The retail frozen slice (480 cal/127 g) is a different, smaller product — not used. No seat disputed this figure. Steak half ~580 central (range 403-765): generic mid-case full meal ~1,100-1,220 cal (8 oz cooked steak + ~175 g sit-down fries + 1 Tbsp butter), halved; low end ~403 (lean sirloin 6 oz cooked + 150 g fries, no butter); high end 765 (TCF Steak Frites full plate 1,530 cal, official guide). Restaurant NOT named — the TCF plate is the upper bound, not the central. Poke bites ~60 (range 40-90): 30-50 g total at ~130-165 cal/100 g for a typical mixed bowl; TCF Ahi Tuna Poke with Rice full bowl is 830 cal, but no bowl weight is published so no per-bite value derives from it directly.
- Round-2 finals: Dimensions ~1,050-1,465 (central ~1,200-1,295), Portions ~1,250 (range ~1,050-1,450), Photo Comparator ~1,050-1,465. All three converged on central ~1,250; the remaining disagreement is the steak-half reference (generic mid-case vs full evidence span) and therefore whether the quick estimate is materially low. Judge's ruling: the real disagreement is factual, not value — the steak-fries restaurant, cut, cooked weight, fries weight, and butter/sauce. The evidence pack directly supports every figure used; no seat contradicted the pack. The Judge ruled the generic mid-case central (~580 for the steak half) with the TCF plate as the upper bound, since the brief forbids assuming the unnamed restaurant.
- Quick-estimate error: the cheesecake leg priced the full slice at ~1,110, but the official slice is 1,220, so the half is 610, not 555. Caveat from Dimensions R2 (confirmed by the Judge): at the low end of the range (1,200 cal) the meal is only 9.1% above the quick estimate, below the 10% threshold — the quick estimate is materially low against the central ruling but not excluded at the lean low end.
- Load-bearing unknown: was the steak meal at The Cheesecake Factory too? Lunch was very likely all at TCF (the cheesecake is from TCF and TCF also serves an Ahi Tuna Poke bowl) — which raises the prior that the steak meal was the TCF Steak Frites (half = 765, total ~1,435). But that is NOT established (no photo, no receipt, restaurant not named), so the council ruled the generic mid-case central and kept TCF as the upper bound. Pete was asked the restaurant/cut — that one answer settles ~360 cal.
- Day: 0 + 1,250 = 1,250 of 2,160, 910 remaining (range 1,050-1,465; remaining 695-1,110).
- CORRECTION (Pete, Nov 29, 2026, 16:52 EST): "Did you look at their menu? Because I think you underestimated the steak freak" — Pete confirmed the steak meal was the TCF Steak Frites and that the 580 generic half was too low. Verified against TCF's own menu (menu.thecheesecakefactory.com, San Francisco) and the official August 2026 nutrition guide: Steak Frites full plate 1,530 cal (58P/121C/90F), charbroiled rib-eye with red wine sauce, grilled onions, garlic-herb butter, parmesan French fries. Half = 765 cal (29P/61C/45F). Steak half 580 → 765 (+185, +31.9%, MATERIAL on both tests); lunch 1,250 → 1,435 (+185, +14.8%, MATERIAL at meal level). The council's upper bound was the right value — the generic mid-case was the error, and Pete's challenge caught it. Corrected and verified in MFP (device browser, 16:53-16:58 EST): the 580 diary entry was deleted and re-added as a NEW custom food at 765 with the same name (the original 580 saved-food definition was left untouched); a duplicate poke-bowl entry added by mistake in-session was immediately deleted. Final readback: lunch 1,435 (cheesecake 610 + steak half 765 + poke bites 60), day 1,435 of 2,160, 725 remaining — exact match.
- Status: logged/verified with correction, Nov 29, 2026.

Running statistics: deferred — recompute Records #10-#44 together once the Nov 20 correction is confirmed.

## Record #45 — 2026-11-29 — Nov 29 dinner, half cheesy broccoli casserole + half turkey slaw dish (text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Half turkey slaw dish (no rice) | 328 | ~325 | -3 | -0.9% | No |
| Half cheesy broccoli casserole | 200 | ~150 | -50 | -25.0% | Yes (% test) |
| Dinner total | ~530 | ~475 | -55 | -10.4% | Yes (meal) |

- Confidence: MEDIUM. Precision tag: estimated. Judge: NOT SPAWNED (gate not met — seats converged on identical totals/ranges in both rounds, all medium confidence; the load-bearing identity question was settled by Pete's correction, not by debate).
- Basis: slaw half ~325 (322-328): settled full servings Nov 28 = 655 cal and Nov 27 = 643 cal, halved — mixture ~182-188 + yum yum sauce 2.0 Tbsp x Pete's stated 60 cal/Tbsp = 120 + 0.5 tsp retained oil ~20. Recipe NOT re-derived. Casserole half ~150 (125-175, ~2.7P/4.8C/13.8F): Pete's correction is ground truth — "black broccoli casserole" was a voice-to-text error for the regular cheesy broccoli casserole; half of the regular ~300-cal serving (~132 g Nov 26 serving at 2.27 cal/g) = ~66 g ≈ 150 cal. Slaw macro split is not in the record, so total dinner macros cannot be stated.
- Researcher: no dish named "black broccoli casserole" exists (5 searches); blackened broccoli is a skillet side (160-192 kcal/serving), not a casserole; broccoli+black-bean casseroles exist under other names, none matching Pete's cheesy profile. CONTESTED: Terry Ho's Original 75 vs 85 cal/Tbsp by variant — does not affect Pete's bottle. Record gap confirmed (F8): no dedicated turkey-slaw dish entry exists in saved-foods.md; the 655/643 totals rest on the brief/council record alone.
- Round 2: no seat moved its total. Portions concedes Dimensions' claim that weighed casserole grams would most change the numbers, and rebuts Photo Comparator's claim that the Nov 28 slaw serving is the most-changeable reference (settled slaw nights agree within 12 cal; casserole carries the F11 ambiguity + mayo density). Dimensions rebuts Portions' light-mayo counter (66 g at 1.44 cal/g = ~95 cal holds weight fixed while swapping density; the brief defines tonight as half of the regular ~300-cal serving, which at 1.44 cal/g would weigh ~104 g, not 66 g).
- Flags: the -10.4% meal delta is just over the 10% threshold, driven entirely by the casserole leg (150 vs 200). The shared NEED lines (weighed grams tonight, slaw macro split, mayo type confirmation, F8 record gap) keep confidence at medium rather than high, but do not move the central: the ruling rests on Pete's stated "half serving" and settled serving values.
- Levers: weighed grams for tonight's portions (casserole 33 g → ~75 cal, dinner ~400; casserole 132 g → ~300 cal, dinner ~625); Pete confirming light mayo (changes the implied weight, not the ~150 central); Pete stating the half serving halved the smaller Nov 25 151-cal serving instead of the regular ~300-cal serving (dinner ~400).
- Day: 1,435 + 475 = 1,910 of 2,160, 250 remaining (range 1,882-1,938; remaining 222-278).
- Status: logged/verified Nov 29, 2026 (device browser, main-chat diary window, 20:34-20:39 EST). Two new custom foods at the ruled values (calories only, other nutrients 0): slaw half 325, casserole half 150. Dinner 475, day 1,910 of 2,160, 250 remaining — exact match. Nov 29 is FINAL at 1,910 (breakfast 0, lunch 1,435, dinner 475, snacks 0), 250 remaining.

Running statistics: deferred — recompute Records #10-#45 together once the Nov 20 correction is confirmed.

## Record #46 — 2026-11-30 — Nov 30 lunch, two ham steak slices with Horsey Sauce + full serving broccoli casserole (photo + text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Ham steak, two slices | 330 | 260 | -70 | -21.2% | Yes |
| Horsey Sauce, ~2 Tbsp | 150 | 120 | -30 | -20.0% | Yes (% test) |
| Broccoli casserole, full serving | 300 | 300 | 0 | 0.0% | No |
| Lunch total | ~780 | ~680 | -100 | -12.8% | Yes (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED (gate met — two of three seats low confidence in round 2, >2 open NEED lines).
- Basis: ham 260 (range 230-330, 38 g protein) — Smithfield Thick Cut label: 1 slice (114 g) = 130 cal, 19P (manufacturer's own site, Nov 30, 2026); as-eaten cooked/cured weight; no added cooking fat assumed (unestablished). Horsey Sauce 120 (range 90-150, 0P/6C/10F) — Pete's correction is ground truth (sauce is Arby's Horsey Sauce, not mayo or yum yum); label verified 60 cal per 1 Tbsp (16 g) — Kroger/Fred Meyer/Pick 'n Save retail bottle, Open Food Facts, Arby's Sept 2026 Nutrition Guide (60 cal/packet); amount from photo: several zigzag ribbons + small pool, ~1.5-2.5 Tbsp. Casserole 300 (macros unknown) — saved-foods full serving, Nov 26 ruling: ~1/16 of the Nov 25 batch ≈ 132 g at 2.27 cal/g (regular mayo); not re-derived; light-mayo alternative ~190 cal NOT adopted (mayo type still unconfirmed).
- Round 2: all three seats converged on the same central (~680; ham 260, sauce 120, casserole 300) in both rounds. Dimensions moved up 665 → 680 (low end 585 → 605) conceding the 114 g label slice fits the photo better than the 90 g low end, and rebutted Photo Comparator's ham upper end as stacking max weight with max rate. Portions raised its low end 570 → 620 and downgraded confidence medium → low after rebutting Dimensions' 195 cal ham floor as double-discounting (smallest weight + leanest rate). Photo Comparator widened its upper range 780 → 800 conceding thickness foreshortening, and rebutted Dimensions' ~195 cal floor. Only remaining disagreement is the ham leg's upper end and therefore range width (605-745 vs 620-780 vs 650-800).
- Judge's ruling: the label-backed Smithfield Thick Cut value (130 cal/114 g slice) is the strongest ham evidence and supports the 260 cal central; the 145 cal/100 g generic rate is a weaker compiled figure. The Judge rejected Photo Comparator's 800 cal upper end (stacking 120 g/slice with 145 cal/100 g has no photo basis) and Dimensions' 195 cal floor (double-discount). Sauce identity and 60 cal/Tbsp are settled by Pete plus multiple retail labels.
- Flags: the -12.8% meal delta is driven by the ham leg (the quick estimate's generic 145 cal/100 g rate overstated vs the label 130 cal/114 g slice) and the sauce leg (horsey sauce at 60/Tbsp vs the quick estimate's ~75/Tbsp midpoint).
- Levers: Pete confirming light mayo in the casserole → lunch ~570 cal; a weighed ham weight/brand showing regular-cure ham near 145 cal/100 g at ~120 g/slice → lunch ~800 cal; a measured sauce volume outside 1.5-2.5 Tbsp.
- Day: 160 + 680 = 840 of 2,160, 1,320 remaining (range 780-940; remaining 1,220-1,380). Whipped cream on the mocha remains unanswered and is not added.
- Status: logged/verified Nov 30, 2026 (device browser, main-chat diary window, 13:29-13:36 EST). Ham via Smithfield "Ham slices" database entry at 260 cal for 2 slices; Horsey Sauce as its own entry at 120 (2 Tbsp, verified 60/Tbsp); casserole as new custom food at 300. Lunch 680, day 840 of 2,160, 1,320 remaining — exact match on calories. NOTE: the diary's ham entry carries 14 g protein/slice (28 g total), not the 19 g/slice (38 g) cited in the staged job — calories match, protein reads 10 g low in the diary (day protein 34 g as logged vs ~44 g at the label rate). Pete's 13:30 correction (boneless ham slices, 3/16" thick, NOT ham steaks) arrived mid-logging; a single-item re-rule council is running, and the ham entry will be corrected if the re-rule moves it materially.
- RE-RULE (single-item council, logged in council_log_2026-11-30.md; coordinator completed but returned no final answer — verdict recovered from the log): ham re-ruled ~200 cal (range ~180-215), ~175 g total (~87-89 g per slice), rate ~112 cal/100 g, macros ~32P/3C/7F, confidence MEDIUM, no Judge (seats converged R2: centrals 195/205/195, ranges overlapping 190-210). Researcher: water-added whole boneless ham central rate 106-117 cal/100 g — FNDDS 2705878 (117 kcal, 19.0P/3.87F/1.58C per 100 g; regular/thin slice 60 g, thick slice 90 g, 1 cu in 17 g) and SR Legacy FDC 169148 (117 kcal, 18.0P/4.39F per 100 g) converge at 117; unheated FDC 169149: 110; branded water-added labels 106-107 (Smithfield Anytime Favorites Pre-Sliced 90 cal per 3 oz; HORMEL Cure 81 FDC 167909: 106). The brief's "~122 cal/100 g extra-lean" was a unit error: FDC 167871 extra-lean roasted is 145 kcal/100 g (123 kcal per 3 oz); 145 is a real USDA number but an upper bound (non-water-added), not the central. Density 17 g per cubic inch (~1.04 g/mL) for solid cooked ham. Photo Comparator R1 (~135 cal) claimed the ~7.5" width was the COMBINED footprint of both slices; it conceded in R2 (the front slice alone spans ~73-76% of the plate diameter) and corrected to ~195 cal. The error was weight, not rate: the logged 260 implied ~228 g at the void ham-steak label rate; the photo volume gives ~175 g. The rectangle was the original error: a D-shaped/half-moon slice is ~0.79-0.82 of its bounding box. Delta vs logged 260: -60 cal (-23.1%), MATERIAL on the % test, not the absolute test; lunch 680 → 620 (-8.8%, not material at meal level); day 840 → 780, 1,380 remaining. Correction staged to the main chat's diary window: delete the Smithfield ham-steak entry, log a new custom food at 200 cal.
- Status: logged/verified with correction, Nov 30, 2026 (device browser, main-chat diary window, 13:38-13:41 EST). The 260-cal Smithfield diary entry was deleted (saved definition untouched) and re-added as new custom food "Boneless Ham Slices, 2 slices 3/16 inch (Nov 30)" at 200 cal (32P/3C/7F). Final readback: lunch 620 (ham 200 + sauce 120 + casserole 300), day 780 of 2,160, 1,380 remaining — exact match. Day protein now 38 g (the corrected ham carries 32P vs the diary entry's 28P).

Running statistics: deferred — recompute Records #10-#46 together once the Nov 20 correction is confirmed.

## Record #47 — 2026-11-30 — Nov 30 dinner, baked oatmeal with whole milk, berries, bananas (photo + text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Baked oatmeal base | 350 | ~295 | -55 | -15.7% | Yes (% test) |
| Banana | 105 | ~105 | 0 | 0.0% | No |
| Strawberries | 50 | ~50 | 0 | 0.0% | No |
| Blueberries | 15 | ~6 | -9 | -60.0% | Yes (% test, small absolute) |
| Poured whole milk | 30 | ~15 | -15 | -50.0% | Yes (% test, small absolute) |
| Dinner total | ~550 | ~470 | -80 | -14.5% | Yes (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in Round 2 (centrals 455/475/485, ranges overlapping 415-530, unanimous materiality call); nothing to adjudicate. LOW on the coordinator's NEED-count test (4 shared open NEED lines: recipe/butter-sugar, finished weight, poured-milk volume, no USDA baked-oatmeal entry/cup weight), per the Case 38 precedent.
- Basis: oatmeal base ~295 cal (190 g at mid-density 155 kcal/100 g; aggregator range 145 EatBetter / 155 FatSecret / ~167 SnapCalorie; no USDA baked-oatmeal entry exists; finished weight is the midpoint of the three Round 2 bases 180/190/200 g). Banana ~105 (one medium banana, 118 g, USDA FDC 173944; ~10-12 thin slices counted). Strawberries ~50 (~1 cup halves, 152 g, USDA FDC 167762; ~12-14 pieces counted). Blueberries ~6 (5-6 berries at ~0.8-1.1 kcal each, USDA FDC 171711). Poured whole milk ~15 (~25 g / ~2 Tbsp at 61 kcal/100 g, USDA FDC 171265; no milk pool visible — only a thin streak — so a larger pour is ruled out; milk baked into the oatmeal is already inside the base density). Macros ~14P/~71C/~11F (base via FNDDS milk-fat-added proxy FDC 2708384 + fruit from USDA). Atwater sum ~440 vs ruled 470 — the ~30 cal gap is the baked recipe's sugar/butter above the cooked-oatmeal proxy, stated not hidden.
- Round 2: Dimensions conceded down 515 → 475 (re-measured slab ~190 g, not 215 g; rebutted Portions' brim-fraction volume step — the brief says 1/4-1/3 of bowl contents, not brim capacity). Portions 460 → 455 (conceded poured milk 37 → 15 cal; rebutted Dimensions' 215 g base; partially conceded the hidden extension, base 170 → 180 g). Photo Comparator 455 → 485 (conceded Dimensions' hidden-extension point, base 180 → 200 g, but rebutted its 215 g magnitude). Fruit values fully agreed in both rounds; poured milk agreed at ~15 cal in Round 2. Remaining disagreement is only the base weight (180 vs 190 vs 200 g, ~30 cal spread).
- Flags: the -14.5% meal delta is driven by the oatmeal base (295 vs 350) — the quick estimate's base was heavier and denser than the photo's ~190 g slab at 155 cal/100 g.
- Levers: the actual recipe — a butter/sugar-rich recipe at 211-254 kcal/100 g would put the base at ~400-480 cal and dinner at ~580-660 cal; a weighed portion above ~225 g restores ~550 cal; a poured-milk volume of 1/2 cup adds ~60 cal vs the ruled 15.
- Day: 780 + 470 = 1,250 of 2,160, 910 remaining (range 1,195-1,310; remaining 850-965). Whipped cream on the mocha remains unanswered and is not added.
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Nov 30, 2026, 18:03 EST): dinner 470 (Baked Oatmeal (Nov 30) custom food 295 + banana 105 + strawberries 152 g 50 + blueberries raw 8 g 5 + whole milk 0.1 cup 15); day total 1,250 of 2,160, 910 remaining. Blueberries read 5 in the diary vs the 6 estimate (rounding, immaterial). Starting state matched exactly (breakfast 160, lunch 620, dinner empty, snacks 0, total 780). Diary window left open. Second helping ("Another half serving", 6:00 PM) is a separate council, still running — NOT in this total.

Running statistics: deferred — recompute Records #10-#47 together once the Nov 20 correction is confirmed.

## Record #48 — 2026-11-30 — Nov 30 dinner, second helping, "Another half serving" of the baked oatmeal bowl (photo + text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Baked oatmeal base | 148 | ~148 | 0 | 0.0% | No |
| Banana | 53 | ~53 | 0 | 0.0% | No |
| Strawberries | 25-35 | ~35 | 0 to +10 | 0.0% to +40.0% | No (central) |
| Blueberries | 5 | ~9 | +4 | +80.0% | Yes (% test, small absolute) |
| Poured whole milk | 40 | ~25 | -15 | -37.5% | Yes (% test) |
| Second helping total | ~270 | ~270 | 0 | 0.0% | No |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — all seats low confidence + material disagreement on the milk line (25 vs 37 cal). Judge ruled the milk at 25 cal.
- Basis: oatmeal base ~148 cal (~95 g, half of the first serving's ruled 190 g, at 155 kcal/100 g; aggregator range 145-167; no USDA baked-oatmeal entry). Banana ~53 (~half a medium banana, ~59 g of 118 g, at 89 kcal/100 g, USDA FDC 173944). Strawberries ~35 (~10 pieces, ~100-120 g at 32 kcal/100 g, USDA FDC 167762; the first-serving ruling implies ~11 g/piece — 12-14 pieces per 152 g cup — supporting the higher end over the 7-10 g/piece figure). Blueberries ~9 (~8-9 berries, ~15 g at 57 kcal/100 g, USDA FDC 171711). Poured whole milk ~25 (FRESH POUR, not halved — ~40 mL / ~41 g at 61 kcal/100 g, USDA FDC 171265; the visible pool is shallow — bottom strawberries sit in it, not submerged ~1 cm — so the 60-80 mL / 37-49 cal readings are not supported by the photo geometry; hidden milk under the slab lifts it above the visible-pool-only ~19 cal). Macros ~7P/~49C/~6F (estimated from USDA components; baked-oatmeal base macros approximated, as no USDA baked-oatmeal entry exists).
- The milk call: all three seats agreed in Round 2 the pool is a fresh pour, not residual milk — the first serving was ruled ~15 cal on a thin streak with no pool, so a larger pool under a new slab cannot be carried-over milk. Round 1 milk ranged 19 cal (Dimensions, ~20-45 mL geometry) vs 43 cal (Portions, ~70 mL) vs 40 cal (Photo Comparator, ~60-80 mL); in Round 2 Dimensions conceded up to 37 cal while Portions and Photo Comparator conceded down to 25 cal (~40 mL). The Judge ruled 25 cal on the depth-geometry argument. Centrals converged 260/280/291 → 265/265/280 (spread 15 cal). Base (148/148/150), banana (50/53/53), blueberries (8/9/9) effectively converged. Strawberries: Portions conceded 38 → 30, Dimensions conceded 28 → 35.
- Flags: NO material-error flag vs the ~270 quick estimate (0 cal, 0%). NOT a straight half of 470 (~235 cal): the milk is a fresh pour and the fruit does not halve exactly, adding ~35 cal over a straight halving.
- Cross-check: an independent ruling read directly from the second photo (proactive work, 18:04 EST) landed at ~260 (range 230-285; milk ~30 cal at ~45 mL) — within 10 cal of the council's 270; no material difference.
- Levers: a measured milk pour under ~30 mL or over ~60 mL would move the total by ~±12 cal or more; a weighed slab well under or over ~95 g moves the base proportionally; a weighed strawberry count showing pieces averaging ~7 g would cut strawberries to ~22-25 cal and the total to ~260 cal. Judge's calibration suggestion: pour a measured 40 mL of whole milk into the empty Filigree bowl, photograph the pool from the same top-down angle, and compare its coverage to this photo.
- Day: 1,250 + 270 = 1,520 of 2,160, 640 remaining (range 1,480-1,560; remaining 600-680). Whipped cream on the mocha remains unanswered and is not added.
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Nov 30, 2026, 18:15 EST): second helping added as five separate ADDITIONAL dinner entries (Baked Oatmeal, half serving (Nov 30) 148 + banana 0.5 medium 53 + strawberries 110 g 35 + blueberries 15 g 9 + whole milk 0.17 cup 25); first serving's five entries untouched; dinner 740 (470 + 270), day total 1,520 of 2,160, 640 remaining — exact match. Starting state matched exactly (breakfast 160, lunch 620, dinner 470, snacks 0, total 1,250). Diary window left open.

Running statistics: deferred — recompute Records #10-#48 together once the Nov 20 correction is confirmed.

## Record #49 — 2026-12-01 — Dec 1 breakfast, vanilla Oikos Triple Zero + 1/4 cup protein granola (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Oikos Triple Zero, vanilla, 1 container | 90 | 90 | 0 | 0.0% | No |
| Protein granola, 1/4 cup | 205 | ~105 | -100 | -48.8% | Yes (both) |
| Breakfast total | ~295 | ~195 | -100 | -33.9% | Yes (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in Round 2 (centrals 195/195/205, spread 10 cal); nothing to adjudicate. LOW on the coordinator's NEED-count test (3 shared open NEED lines: granola brand; level vs scooped/heaped/pressed; weighed grams of the scoop), per the Case 38 precedent.
- Basis: Oikos 90 (SETTLED saved food; current vanilla label: 15P/7C/5g sugars/0F — vanilla is 7g carbs, NOT the 6g in the brief; 6g matches Strawberry; calories unchanged at 90; the 120-cal USDA record is the superseded pre-reformulation product). Protein granola ~105 (level 1/4 cup, ~23-26 g, ~5P/15C/3F; Nature Valley Protein 2/3-cup bowl 270-280 cal, 62-68 g, scaled by 3/8 = ~101-105 cal, corroborated independently by the saved-foods entry 135 cal per 1/3 cup → ~101 per 1/4 cup; cluster centre ~100-110 cal).
- THE BRIEF'S RATE WAS THE ERROR (Case 31 pattern): the brief's ~210 cal per 1/4 cup (45 g) is contradicted by every label in the pack — 45 g is roughly 0.44 cup of this product, not 1/4 cup, and no protein-granola label supports 200-220 cal per 1/4 cup. The full protein-labeled cluster is 90-140 cal per 1/4 cup (KIND Protein MAX ~90-98, Nature Valley Protein ~101-105, Bear Naked Peak 140 direct label at 30 g). All three seats rejected the brief's rate unanimously in Round 1.
- Round 2: Dimensions moved UP (190-200 → 180-230, centre ~205), conceding Photo Comparator's point that the Nature Valley/KIND 1/4-cup figures are scaled inferences, not direct labels — only Bear Naked Peak has a direct 1/4-cup label (140 cal). Portions held ~195, widening only the upper tail to ~230, noting saved-foods corroborates Nature Valley independently and that ~160 cal granola requires stacking the densest brand with 15-20% compaction. Photo Comparator firmed to ~195, conceding Portions' 45 g ≈ 0.44 cup point and rebutting Dimensions' low carb end (granola alone is ~15 g carbs, so ~22 g total, not 18 g). Centrals converged 195/195/205.
- Flags: the -33.9% meal delta is entirely the granola leg — the quick estimate's rate was a unit error (45 g treated as 1/4 cup).
- Levers: granola brand — Bear Naked Peak (direct 140 cal per 1/4 cup) would put the meal at ~230 cal; a weighed scoop over ~30 g, or a heaped/pressed scoop (compaction +15-20%, pressing up to +50%); a label photo of Pete's actual bag. The stacked worst case (Bear Naked Peak 140 + compaction → granola ~160-168, meal ~250-258) is the upper tail, not the centre.
- Day: 0 + 195 = 195 of 2,160, 1,965 remaining (range 180-230; remaining 1,930-1,980).
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 1, 2026, 09:27 EST): breakfast 195 (Oikos Triple Zero Vanilla 90 via the verified entry, 15P/7C/5g sugars/0F; Nature Valley Protein Crunchy Granola 0.25 cup 105 via the entry at 210 cal per 0.5 cup, logged at 0.5 serving, 5P/16C/3F); day total 195 of 2,160, 1,965 remaining — exact match. The 120-cal USDA Oikos entry was not used. Diary window left open.

Running statistics: deferred — recompute Records #10-#49 together once the Nov 20 correction is confirmed.

## Record #50 — 2026-12-01 — Dec 1 lunch, chicken tender wrap, 1.5 Tyson tenders, hot sauce, Tillamook, ranch (text only, no photo)

| Item | Quick estimate (original) | Quick estimate (corrected) | Ruled | Delta vs corrected | Delta % vs corrected | Material? |
|---|---|---|---|---|---|---|
| Tyson chicken tenders, 1.5 | 160 | 200 (Pete) | ~200 | 0 | 0.0% | No |
| Flour tortilla | 150 | 150 | ~210 | +60 | +40.0% | Yes (% test) |
| Hot sauce | 5 | 5 | ~0 | -5 | -100.0% | Yes (% test, immaterial) |
| Shredded Tillamook | 80 | 80 | ~90 | +10 | +12.5% | No |
| Ranch | 140 | 140 | ~130 | -10 | -7.1% | No |
| Lunch total | ~535 | ~575 | ~630 | +55 | +9.6% | No (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in Round 2 (centrals 630/630/630, identical); nothing to adjudicate. LOW on the coordinator's NEED-count test (4 shared open NEED lines: tortilla brand/size, ranch variety, exact Tillamook tablespoon count, tender/strip weight), per the Case 38 precedent.
- Basis: tenders ~200 (Pete's stated figure, ground truth — "Chicken probably closer to 200", superseding the brief's ~160; matches the Tyson Crispy Chicken Strips label exactly: 200 cal per 3 oz (84 g), 13P/9F/15C, tyson.com Dec 2026; implies ~3.0 oz total, ~2.0 oz/strip at the label rate 66.7 cal/oz — above every retail per-strip estimate (0.75-1.5 oz/strip), but Pete's figure rules on its own authority; label states weight only, no strip count). Tortilla ~210 (Mission Super Soft Flour Tortillas, Burrito Size 10-inch, 210 cal per tortilla, 71 g, 4.5F/35C/6P, label Dec 2026). Hot sauce ~0 (Frank's RedHot Original, 0 cal per 1 tsp on the label; FDA rounding allows <5 cal; true value 0-4 cal/tsp either way, immaterial). Tillamook ~90 ("a few tablespoons" assumed as 3 Tbsp at 30 cal/Tbsp — Tillamook Farmstyle Sharp Cheddar, 120 cal per 1/4 cup (28 g), 10F/6P, label Dec 2026; all Tillamook shredded varieties share the same 120 cal/1/4 cup label, so variety does not change the rate; lever ±30 cal per Tbsp). Ranch ~130 ("a couple tablespoons" assumed as 2 Tbsp of Hidden Valley Original Ranch, 130 cal per 2 Tbsp, 13F, label Dec 2026; Light Ranch would be 60 cal per 2 Tbsp — a 70-cal lever; variety not stated). Macros ~23.5P/~50C/~34F (cheese/ranch carbs not stated in the pack).
- Round 2: no central moved — all three seats hold 630 cal. Ranges converged to 530-660 after Photo Comparator caught Portions' 5-cal arithmetic slip (665-cal high end corrected to 660: 200+210+0+120+130) and widened its own range to allow cheese at 2-4 Tbsp. Concessions: Dimensions conceded Photo Comparator's FNDDS reconciliation of Pete's tender figure (136 kcal per 50 g strip → ~204 cal for 1.5 strips); Portions conceded the ~2.0 oz/strip figure is an inference from Pete's ground truth, not a measured weight; Photo Comparator conceded the 10-inch tortilla is an assumption, not evidence. Rebuttals that landed: the foodservice document's 5.14 oz/strip portion does not support a retail strip weight (a 5.14 oz strip would be ~343 cal at the label rate); Portions' "label weight is the heated product as served" claim is unsupported by the pack.
- Flags: vs the corrected quick estimate (~575, with Pete's ~200 tenders) +55 (+9.6%) — NOT material at meal level (just under the 10% threshold). Vs the ORIGINAL uncorrected quick estimate (~535) +95 (+17.8%) — MATERIAL at meal level, driven by Pete's tender correction (+40) and the tortilla label correction (+60). Tortilla item-level +40% MATERIAL on the % test.
- THE BRIEF'S TORTILLA FIGURE WAS THE ERROR (Case 31 pattern, third occurrence): the brief's ~140-150 cal for a "10-inch" tortilla actually matches the Mission Soft Taco Size (50 g, 140 cal) — a 10-inch burrito-size tortilla is 210 cal (71 g). A diameter label is not a size: "10-inch" covers both the soft-taco and burrito-size products; check the gram weight (50 g vs 71 g) before pricing.
- Levers: tortilla brand/size — soft-taco size (140 cal) → lunch ~560 cal; Light ranch instead of Original → -70 cal, lunch ~560 cal; a weighed tender weight under ~3.0 oz total; exact cheese/ranch tablespoon counts (cheese 2 Tbsp → -30 cal; 4 Tbsp → +30 cal).
- Day: 355 + 630 = 985 of 2,160, 1,175 remaining (range 885-1,015; remaining 1,145-1,275).
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 1, 2026, 13:21 EST): lunch 630 (Tyson Crispy Chicken Breast Strips 3 oz 200 + Mission Super Soft Burrito Flour Tortillas 1 tortilla 71 g 210 + Frank's RedHot Original 1 tsp 0 + Tillamook Sharp Cheddar Farmstyle Shreds 3 Tbsp 90 + Hidden Valley Original Ranch 2 Tbsp 130); day total 985 of 2,160, 1,175 remaining — exact match. Lunch contained none of these before logging. Diary window left open.

Running statistics: deferred — recompute Records #10-#50 together once the Nov 20 correction is confirmed.

## Record #51 — 2026-12-01 — Dec 1 snack, 2 oz cheese + 8 round entertainment crackers (CORRECTED quantities; text only, no photo)

| Item | Quick estimate (original qty) | Quick estimate (corrected qty) | Ruled | Delta vs corrected | Delta % vs corrected | Material? |
|---|---|---|---|---|---|---|
| Cheese, 2 oz (was 5 snack-size slices) | ~300 | ~228 | ~228 | 0 | 0.0% | No |
| Round entertainment crackers, 8 (was 10) | ~233 | ~187 | ~187 | 0 | 0.0% | No |
| Snack total | ~535 | ~415 | ~415 | 0 | 0.0% | No |

- Confidence: MEDIUM. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in Round 1 (centrals 415/415/415, all medium) and Round 2 added no movement; confidence medium, not low; no material disagreement.
- Quantities ruled: CORRECTED — 2 oz cheese + 8 crackers (Pete's correction, ground truth, 17:46 EST: "Correction, it is 2oz of cheese and 8 crackers"). Original report was 5 snack-size slices + 10 crackers.
- Basis: cheese ~228 (cheddar as central type, USDA FDC 173414, 114 cal/oz, 6.5P/9.4F per oz → 13.0P/0C/18.8F; no per-slice rate used — Pete corrected the quantity to a weight). Crackers ~187 (standard-panel rate, wheat entertainment crackers 70 cal per 3 crackers (15 g), ~23.3 each — Private Selection / Frederik's by Meijer, round shape confirmed for Frederik's / Bowl & Basket → 2.7P/26.7C/8.0F). Macros ~16P/~27C/~27F.
- Round 2: no position movement — all three seats held at 415 cal, medium. Concessions: Photo Comparator conceded Dimensions' cracker-range claim (cracker variant is the largest uncertainty); Portions conceded Photo Comparator's weight-plausibility claim (2 oz = 56.7 g = ~2.7-3.1 standard Sargento slices, not 5, so the correction is a real reduction); Dimensions conceded Photo Comparator's weight claim and corrected the DELTA (not the ruling): the 120 cal reduction vs the original ~535 assumes standard slices — if the original 5 slices were Ultra Thin at 45 cal each, the original total would be ~458 cal and the correction worth only ~43 cal, almost all from 10 crackers to 8. No seat asserted a fact contradicting the evidence pack.
- Flags: vs the corrected-quantity quick estimate (~415) 0 cal, 0% — NO material-error flag (item and meal deltas below Pete's thresholds). Vs the original-quantity quick estimate (~535) −120 cal (−22.4%) — MATERIAL, driven entirely by Pete's correction of the quantities, not by a ruling error. Conditional: if the original slices were Ultra Thin, the original total would be ~458 and the delta only −43 cal (−9.4%), not material.
- Levers: cheese type/brand — Provolone −28 cal vs cheddar at 2 oz; Mozzarella ~−66 cal; Swiss/Colby −4 to −6 cal. Cracker brand/variant: Ritz-style −59 cal for 8; cracked wheat +53 cal (at 30 each) to +173 cal (at contested 45 each) vs wheat entertainment. A label photo of Pete's actual cheese and cracker packages settles both levers.
- Range: ~355-470; contested cracked-wheat tail to ~588.
- Day: 985 + 415 = 1,400 of 2,160, 760 remaining.
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 1, 2026, 17:52 EST): snacks 415 (Medium Cheddar 2 oz 228 + Monet Vegetable-entertainer Crackers 8 crackers 187, verified entry 70 cal per 3 crackers at 2.6667 servings); day total 1,400 of 2,160, 760 remaining — exact match. Snacks was empty before logging. Diary window left open.

Running statistics: deferred — recompute Records #10-#51 together once the Nov 20 correction is confirmed.

## Record #52 — 2026-12-01 — Dec 1 dinner, multi-grain English muffin, 2 eggs, 2 slices of bacon (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Multi-grain English muffin, 1 | 130 | ~140 | +10 | +7.7% | No |
| Eggs, 2 | 144 | ~144 | 0 | 0.0% | No |
| Bacon, 2 slices | 90 | ~98 | +8 | +8.9% | No |
| Dinner total | ~365 | ~382 | +17 | +4.7% | No |

- Confidence: LOW. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in Round 2 (centrals 380/382/392, spread 12 cal), nothing to adjudicate. LOW on the coordinator's NEED-count test: 3 shared open NEED lines (bacon brand/cut + cooked weight; muffin brand/variant; egg size), per the Case 38 precedent and the Dec 1 breakfast precedent (3 shared NEED lines → LOW). The central is robust across the debate (380-392) but the range is wide and the load-bearing bacon fact is unestablished.
- Basis: muffin ~140 (midpoint of generic whole-wheat/multi-grain 128 cal per 57 g, USDA FDC 172686, and Thomas' regular Multi-Grain 150 cal per 57 g, label corroborated by three mirrors crawled Dec 1, 2026; brand/variant unestablished; range 128-150). Eggs ~144 (USDA FDC 171287 raw, 72 cal per large egg, 71.5 unrounded, 12.6P/9.6F/0.8C; Pete's standing no-added-fat rule governs — all three seats found no photo evidence of cooking fat: no pooled oil, no sheen on the muffin cut face or plate, egg surface pale and matte; the gloss is the bacon's own rendered fat; fried entry 90/egg does NOT apply). Bacon ~98 (midpoint of the two USDA cooked-slice values: 44 cal baked, FDC 167914, 8.1 g, and 54 cal pan-fried, FDC 168322, 12 g; ~6.8P/~7.5F). Macros ~23P/~28C/~20F.
- Round 2 movement: Portions moved 382 → 392 and Photo Comparator moved 372 → 382, both on the bacon-midpoint concession (+10 each); Dimensions held at ~380 and narrowed its range to 359-402, rebutting the 434/438-cal upper tails as not dimension-consistent for this photo (thick-cut excluded by the measured thin bacon profile; the fried-egg step has no photo evidence). Photo Comparator rebutted the thick-cut exclusion for the hidden second slice (only its edges are measured), so the full brand-unknown range to 140 cal for 2 slices stays open even though the narrowed range caps at 108 cal. Portions rebutted the "~140 cal" muffin as midpoint arithmetic with no pack reference — the ruling keeps 140 as the expected value across the plausible set {128 generic, 150 Thomas'}, not as a label value.
- Range: 360-402 narrowed; 332-434 full brand-unknown.
- Flags: vs the ~365 quick estimate +17 cal (+4.7%) — NOT material at meal level. Item level: muffin +10 (+7.7%), eggs 0, bacon +8 (+8.9%) — none material. No material-error flags.
- Levers: bacon brand/cut or weighed cooked weight — center-cut → −38 cal (dinner ~344); thick-cut → +22 to +42 cal (dinner ~404-424); pan-fried 12 g slices → +10 cal (dinner ~392). Muffin brand/variant: Thomas' regular → +10 cal (dinner ~392); Light → −40 cal (dinner ~342); Fiber Goodness → −30 cal (dinner ~352). Pete stating fat was used for the eggs: fried entry → +36 cal (dinner ~418).
- Day: 1,400 + 382 = 1,782 of 2,160, 378 remaining (range 1,760-1,802 narrowed; 1,732-1,834 full brand-unknown).
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 1, 2026, 18:53 EST): dinner 382 (Wegmans English Muffins Multi Grain 1 muffin 57 g 140 + USDA Large Egg Raw 2 large 144 + cooked bacon 2 slices 98, logged as two verified USDA entries — baked 1 slice 44 + pan-fried 1 slice 54, no single verified 49-cal/slice entry existed); day total 1,782 of 2,160, 378 remaining — exact match. Dinner was empty before logging. Diary window reopened in a new tab (earlier tab had closed) and left open. NOTE: Pete added 2 pats of butter to the sandwich after this logging (18:53 EST) — butter council running separately; dinner/day totals will rise when it is ruled and logged.

Running statistics: deferred — recompute Records #10-#52 together once the Nov 20 correction is confirmed.

## Record #53 — 2026-12-01 — Dec 1 dinner addition, 2 pats of butter on the English muffin sandwich

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Butter, 2 pats | ~70 | ~72 | +2 | +2.9% | No |

- Confidence: MEDIUM. Precision tag: estimated. Judge: NOT SPAWNED — seats converged in both rounds (centrals 72/72/72, identical); confidence medium, not low; one shared open NEED line; nothing to adjudicate.
- Basis: butter ~72 (USDA household measure: 1 pat (1" square, 1/3" high) is 5 g and 36 kcal, FDC 173410 salted; FDC 173430 is unsalted — the brief's parenthetical pairing was reversed, corrected by the Researcher. Salted butter 717 kcal/100 g, 102 kcal per 1 Tbsp (14.2 g), 34 kcal per 1 tsp; Land O'Lakes label 100 kcal per 14 g Tbsp corroborates the density, 714 vs 717 kcal/100 g is label rounding). Macros ~0P/0C/~8F.
- Pat-size assumption: the USDA 5 g household pat is the central value. A "pat" is not a fixed regulatory size — FDA's RACC for butter is 1 Tbsp with no RACC for a pat, and Merriam-Webster defines it by shape/cut with no weight. Contested sizes: restaurant/USDA pats 4-5 g (~29-36 kcal each), food-service foil pats 7 g (~50-52 kcal each), intermediate 1.5 tsp/9 g (~65 kcal each), 1-Tbsp pats 14 g (~102 kcal each). Salted vs unsalted is calorie-identical (sodium only), so the unknown salt status does not change the ruling.
- Round 2 movement: no central moved — all three seats hold 72 kcal in both rounds. Concessions: Dimensions conceded the whipped-butter floor (range floor 58 → 54 kcal; 2 whipped pats at 3.8 g / 27 kcal each = ~54); Photo Comparator conceded Dimensions' volume math and Portions' density check in part, and widened the plausible range to 54-130 kcal (whipped floor + 9 g intermediate pat at ~65 kcal each = ~130 for two); Portions conceded Dimensions' range but weighted the 7 g foil-pat end lower for a home sandwich (no evidence Pete used foil-wrapped pats). Rebuttals that landed: the volume derivation (1 x 1 x 1/3 in = 5.5 cu cm at ~0.92 g/cu cm = 5 g) is a consistency check, not independent evidence — the density is implied by the USDA 5 g value itself; and "2 pats therefore total 72 kcal" overstates it, since no formal definition fixes a pat at one gram weight — 72 is a central estimate with a range, not a derived certainty.
- Range: 54-130 plausible non-tablespoon; 204 tail on the 1-Tbsp definition.
- Flags: vs the ~70 quick estimate +2 cal (+2.9%) — NOT material on estimate-vs-ruled (item and meal thresholds). The addition itself is +18.8% of the dinner total (72/382) — material to the dinner total, per the brief's note; the flag test is estimate-vs-ruled, which is not material.
- CORRECTED TOTALS (the council's "new totals" were computed before the 3rd bacon slice was logged): dinner was 382 at ruling time but is now 426 after the 3rd bacon slice (44 cal, logged 18:55 EST), so dinner becomes 426 + 72 = ~498; day was 1,782 at ruling time but is now 1,826, so day becomes 1,826 + 72 = ~1,898 of 2,160, ~262 remaining (range on the widened range: at 54 cal, dinner ~480 and day ~1,880; at 130 cal, dinner ~556 and day ~1,956).
- Levers: pat gram weight/form — 7 g foil pats → ~100-104 cal (dinner ~526-530, day ~1,926-1,930); 9 g pats → ~130 cal (dinner ~556, day ~1,956); 14 g (1-Tbsp) pats → ~204 cal (dinner ~630, day ~2,030); whipped pats → ~54 cal (dinner ~480, day ~1,880). Open NEED (shared by all three seats): the actual gram weight/form/brand of the 2 pats Pete used (stick-cut vs foil-wrapped vs whipped); salted vs unsalted (sodium only).
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 1, 2026, 18:58 EST): butter logged at 68 cal, not 72 — the verified entry is 102 cal per Tbsp, so MFP computes 2 tsp as 68 cal (34 per tsp); the correct 2-tsp serving was kept rather than forcing the quantity to hit 72. Dinner 494, day total 1,894 of 2,160, 266 remaining — 4 cal under the council's 72-cal expectation (entry rounding, immaterial). Dinner had no butter entry before logging. Diary window left open.

Running statistics: deferred — recompute Records #10-#53 together once the Nov 20 correction is confirmed.

## Record #54 — 2026-12-02 — Dec 2 lunch, Los Tios Dalton carne asada lunch dish + half small basket chips, salsa, queso (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Carne asada plate — steak | 320 | ~248 | -72 | -22.5% | Yes (% only) |
| Carne asada plate — Mexican rice | 200 | ~215 | +15 | +7.5% | No |
| Carne asada plate — refried beans | 190 | ~200-210 | +10-20 | +5.3-10.5% | No |
| Carne asada plate — tortillas | 280 (2 flour, brief assumption) | 0 — NOT EATEN | -280 | -100.0% | Yes (% only) |
| Carne asada plate — guacamole salad | not estimated | uncounted | — | — | — |
| Plate subtotal | ~850 (loose) | ~663-673 | -177 to -187 | — | Yes (% only) |
| Tortilla chips, half small basket | 230 | ~282 | +52 | +22.6% | Yes (% only) |
| Salsa | 25 | ~15-20 | -5 to -10 | -20.0 to -40.0% | Yes (% only, immaterial) |
| Queso | 125 | ~180 | +55 | +44.0% | Yes (% only) |
| Lunch total | ~1,230 | ~1,150 | -80 | -6.5% | No (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — confidence was low (2 of 3 seats low) with 7+ shared open NEED lines; seats converged in Round 2 (centrals 1,333/1,338/1,340, spread 7 cal). LOW reflects unestablished facts, not seat disagreement.
- Basis: steak ~248 (4.5 oz cooked grilled flank, lean only, 194 kcal/100 g, FDC 168611; assumed cooked weight; cut unconfirmed). Mexican rice ~215 (1 cup, SR Legacy restaurant entry, FDC 167665, 116 g/cup; FNDDS fat-added entry is 279/cup, 243 g — density contested). Refried beans ~200-210 (3/4 cup, midpoint between canned traditional 161 kcal, FDC 172438, 214/cup, and lard-style ~240 kcal, 140-180 per 1/2 cup; cooking fat unconfirmed). Tortillas 0 — NOT EATEN (Pete's correction, Dec 2, 15:53 EST, ground truth: "I did not eat the tortillas on the carne asada plate." The Judge's ruling had included 2 flour 6-in tortillas at 94 each = 188 kcal; subtracted in full). Guacamole salad uncounted — on the menu ("served with guacamole salad") but no rate in the evidence pack, NOT in the total; the logged total understates the plate by this unknown amount. Plate subtotal ~663-673 (steak + rice + beans only). Chips ~282 (half of a 4 oz small basket = 2 oz at 141 kcal/oz, FDC 173143). Salsa ~15-20 (3-4 Tbsp red salsa at 5 kcal/Tbsp, FDC 2709738). Queso ~180 (1/4 cup, low end of the restaurant-recipe range 180-250 kcal/1/4 cup). Macros ~58P/~114C/~49F (component macros sum to ~1,130 against the 1,150 ruling — rounding in the component macro estimates).
- Pre-correction ruling (for the record): the Judge ruled ~1,335-1,340 kcal with the tortillas included (plate ~851-861). Pete's correction removed the 188 kcal tortilla line: 1,335-1,340 − 188 = ~1,147-1,152, ruled ~1,150. Applied by the coordinator as arithmetic on the Judge's ruled components; no new debate was needed.
- Round 2 movement: Dimensions revised 1,410 → ~1,340 (conceded chips: 4 oz full small basket, half = 2 oz = 282, −71; conceded queso: adopted 180 as central). Portions moved 1,251 → ~1,333 (conceded queso 98 → 180, +82 — its Round 1 plain-USDA-cheese-dip rate understated restaurant-served queso; rebutted Dimensions' 2,115 high end as a simultaneous-maxima arithmetic bound, not a plausible range). Photo Comparator unchanged at ~1,338 (rebutted Portions' 98 queso; conceded the tortilla range; flagged Dimensions' $7.99/$10.99 price claim as inadmissible — it appears in neither the brief nor the pack). All three excluded guacamole salad rather than inventing a rate.
- Restaurant check (after the council, per the skill): Los Tios Dalton publishes NO nutrition — verified by research (no nutrition page, PDF, or aggregator listing). Macros.menu has NO Dalton page; its Los Tios Sugar Land, TX CARNE ASADA (400 kcal, skirt steak + pico + guac, no rice/beans/tortillas) is a different restaurant's dish and was NOT used as a Dalton fact. Ruled from USDA/restaurant-analogue rates.
- Flags: vs the ~1,230 quick estimate −80 cal (−6.5%) — NOT material at meal level. Item level: chips 282 vs 230 = +52 (+22.6%, material on % only); queso 180 vs 125 = +55 (+44%, material on % only); steak 248 vs 320 = −72 (−22.5%, material on % only); plate without tortillas 663-673 vs the quick estimate's loose plate figure 850 = −177 to −187 (material on %, driven by Pete's tortilla correction and the loose quick-estimate figure, not a ruling error). The quick estimate's plate figure was internally loose; the council re-derived the plate at 851-861 with tortillas.
- Two Researcher corrections worth recording: FDC 167927 is NOT tortilla chips — it is "Toaster pastries, fruit, frosted"; chips are FDC 173143 at 141 kcal/oz. And the menu lists guacamole salad on the plate, which the brief did not mention — it is uncounted for lack of a rate.
- Range: ~950-1,600 before guacamole.
- CORRECTED DAY TOTAL (the council's day math was written before the mocha was logged): breakfast is NOT unreported — Pete's mocha (160) was logged to breakfast at 15:52 EST. Day is 160 + 1,150 = 1,310 of 2,140, 830 remaining.
- Levers: steak cut/weight — 6 oz fatty sirloin instead of 4.5 oz flank → +~190 cal; queso volume/richness — more than 1/4 cup, or the 250 kcal/1/4 cup end → +~70 cal; chip basket weight — 6 oz full basket → half 3 oz → +141 cal; bean fat — lard-style at the high end → +~60 cal; rice density — FNDDS 279 kcal/cup vs SR Legacy 215 → +~64 cal; a guacamole portion/rate being supplied (currently uncounted, unknown amount); tortilla type/count/size is now SETTLED — not eaten.
- Status: LOGGED and VERIFIED by fresh diary readback (main chat's diary window, Dec 2, 2026, 16:04 EST): lunch 1,147 (Grilled Lean Flank Steak 4.5 oz 248 + Mexican Rice 1 cup 220, ruled ~215 + Refried Beans 0.75 cup 210 + Santitas Tortilla Chips 18 chips/2 oz 280 + Salsa 4 Tbsp 22 + Applebees Queso Dip 0.25 cup 167); day total 1,307 of 2,140, 833 remaining — matches the expected ~1,150 / ~1,310 / ~830. Lunch was empty before logging; no tortillas added. Guacamole salad NOT counted (no rate available); the diary's Food Notes control would not open in the browser, so no note was added to the diary itself. CORRECTIONS RESOLVED (Pete, 16:33 EST): "that sounds right about the guac but let's leave the qeso" — guacamole salad ADDED at 65 cal (custom food "Generic - Guacamole Salad", 1/4 cup guac on shredded lettuce; no verified database entry matched ~60 cal at 1/4 cup — verified guac entries run ~90 cal per 1/4 cup, e.g. 45 cal per 2 Tbsp — so the custom food kept Pete's confirmed figure); queso LEFT as logged (Applebee's 0.25 cup, 167 cal). Final lunch 1,212, day 1,372 of 2,140, 768 remaining — exact match (verified 16:37 EST). Diary reopened in a fresh tab (earlier tab had closed) and left open.

Running statistics: deferred — recompute Records #10-#54 together once the Nov 20 correction is confirmed.

## Record #55 — 2026-12-02 — Dec 2 dinner, 2 breaded chicken tenders with cheese sauce, mashed potatoes, stuffing, white sauce dollop (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Breaded chicken tenders (2) | 200 | ~280 | +80 | +40.0% | Yes (% only) |
| Cheese sauce | 60 | ~80 | +20 | +33.3% | Yes (% only) |
| Mashed potatoes | 190 | ~190 | 0 | 0.0% | No |
| Stuffing | 230 | ~230 | 0 | 0.0% | No |
| White sauce dollop | 100 | ~190 | +90 | +90.0% | Yes (% only) |
| Dinner total | ~780 | ~970 | +190 | +24.4% | Yes (meal) |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (all three seats low confidence in Round 2, per-item disagreement material: tenders 280 vs 380; white sauce 130 vs 190); seats converged on a ~950-970 total but disagreed on its composition. LOW reflects unestablished facts, not total disagreement.
- Basis: tenders ~280 (USDA restaurant breaded tenders, 142 cal per 50 g tender, 2 tenders = 284; Tyson Crispy Chicken Strips label 200 cal/3 oz as the low anchor; Dimensions' ~380 on unseen thickness not adopted). Cheese sauce ~80 (~3 Tbsp at the USDA ready-to-serve rate 174 cal/100 g, ~78 cal for ~45 g — NOT the Ricos Gourmet Nacho rate, which is ~35 cal per 2 Tbsp and would give ~53 cal for 3 Tbsp). Mashed potatoes ~190 (~170 g / ~3/4-4/5 cup milk-and-butter home-prepared mash, FDC 168555, 113 cal/100 g). Stuffing ~230 (~2/3 cup at FNDDS 177 cal/100 g, 354 cal/cup). White sauce ~190 (1/4-cup ranch/sour-cream midpoint: 260 cal as Hidden Valley Original Ranch vs 120 cal as Daisy sour cream; identity OPEN — faint dark specks are only consistent with ranch herb flecks, not proof; the photo cannot settle it). Macros ~33P/~93C/~54F (component macros sum to ~990 cal against the 970 ruling — rounding in the component macro estimates).
- Round 2 movement: Dimensions 900 -> ~960 (conceded stuffing 150 -> ~210, applying the FNDDS 200 g/cup density to its measured footprint; held tenders at ~380; flagged Portions' Ricos-consistency claim and Photo Comparator's "plausibly 1/4-1/2 cup, ruled as ~3 Tbsp" as arithmetically inconsistent). Portions 915 -> ~950 (tenders 260 -> ~280, partial concession to the plate-scale point; white sauce 150 -> ~170, partial concession to the 1/4-cup midpoint). Photo Comparator 930 -> ~970 (tenders 240 -> ~280, conceding Portions' direct USDA 142-cal-per-tender weight; held the white sauce at the 1/4-cup midpoint). Centrals converged to 950/960/970 (spread 20 cal), all three seats low confidence.
- Flags: vs the ~780 quick estimate +190 cal (+24.4%) — MATERIAL at meal level. Item level: tenders +80 (+40.0%, material on % only, not on the >100 cal test); cheese sauce +20 (+33.3%, material on % only); mash 0; stuffing 0; white sauce +90 (+90.0%, material on % only — driven by the dollop measuring ~2.5 in across, larger than the brief's assumed 2 Tbsp, and by the midpoint of a 1/4-cup dollop rather than a 2 Tbsp midpoint). The quick estimate's white-sauce figure (~100 cal) was the error: it assumed a 2 Tbsp dollop, but the photo's dollop is ~2.5 in across, larger than a single 2 Tbsp serving.
- Two seat-arithmetic errors worth recording: Portions and Photo Comparator both claimed cheese sauce ~80 cal is "consistent with Ricos Gourmet Nacho 70 cal per 1/4 cup" — Ricos is ~35 cal per 2 Tbsp, so 3 Tbsp is ~53 cal, not ~78 cal. Photo Comparator's "drizzle plausibly 1/4-1/2 cup, ruled as ~3 Tbsp" is internally inconsistent (3 Tbsp = 3/16 cup, below its own 1/4-cup lower bound). Both seats had access to the evidence pack.
- Range: ~650-1,265 (from the seats' ranges; the Judge did not set a narrowed range).
- Day total: 1,372 + 970 = 2,342 of 2,140, 202 over (breakfast 160, lunch 1,212, dinner 970, snacks 0).
- CORRECTION (Pete, Dec 2, 17:57 EST): white sauce confirmed RANCH. White sauce 190 -> 260 (Hidden Valley Original, 1/4 cup), dinner 970 -> 1,040, day 2,342 -> 2,412 of 2,140, 272 over. Item delta +70 (+36.8%, material on % only). Staged MFP logging corrected before logging (ranch 4 Tbsp = 260, no sour cream). LOGGED AND VERIFIED Dec 2, 18:01 EST (main chat, fresh readback): tenders 280 (Tyson Crispy Chicken Breast Strips 4.2 oz), cheese sauce 78 (45 g), mash 192 (170 g), stuffing 230 (130 g), ranch 260 (4 Tbsp) — dinner 1,040, day 2,412 of 2,140, 272 over. Matches the corrected expected readback exactly; the ranch/sour-cream split was never entered.
- CORRECTION 2 (Pete, Dec 2, 18:03 EST): orange sauce is HOT SAUCE, not cheese sauce, at Pete's stated 10 cal/tsp. Volume stands at ~3 Tbsp (9 tsp) = 90 cal. Cheese sauce 78 -> hot sauce 90 (+12 cal, +15.4%, material on % only; wrong food identity is a material error regardless of size). Dinner 1,040 -> 1,052, day 2,412 -> 2,424 of 2,140, 284 over. MFP correction VERIFIED Dec 2, 18:06 EST (main chat, fresh readback): cheese sauce gone, Original Homemade Hot Sauce 9 tsp = 90 cal in place.
- CORRECTION 3 (Pete, Dec 2, 18:03 EST): "I don't think that was 1/4 cup, measure." Measured from the photo: dollop 242 px wide vs plate 1,000 px (10.5 in) = ~2.5 in diameter, ~2.4 in after perspective (dollop sits nearer the camera). A 1/4 cup (4 Tbsp = 59 mL) would need a near-hemispherical mound ~1.1 in tall; the photo shows a flattened piped swirl. Spherical-cap volume at realistic 0.5-0.75 in peak height = ~2-2.2 Tbsp. Ranch 260 -> ~140 (-120 cal, -46.2%, material). Dinner 1,052 -> 932, day 2,424 -> 2,304 of 2,140, 164 over. MFP correction VERIFIED Dec 2, 18:06 EST (main chat, fresh readback): ranch re-logged as 1.08 servings of 2 Tbsp = 2.16 Tbsp at 140 cal (same verified Hidden Valley entry, fractional serving; custom-food fallback not needed). Final readback: tenders 280, mash 192, stuffing 230, hot sauce 90, ranch 140 — dinner 932, day 2,304 of 2,140, 164 over. Matches the expected readback exactly.
- CORRECTION 4 (Pete, Dec 2, 18:04 EST): tenders confirmed TYSON. Measured from the photo: each tender ~5.5-5.8 in long (bbox diagonal corrected for the plate's ~37 deg tilt; plate 10.5 in = 95 px/in), ~1.4 in wide, ~0.5 in thick -> ~4.2-4.5 oz total. At the Tyson label rate (66.7 cal/oz) that is ~280-300 cal — the logged 280 (4.2 oz) sits at the center of the range. NO CHANGE to the tenders line. Dinner stays 932, day 2,304 of 2,140, 164 over (pending hot-sauce + ranch correction readbacks).
- Levers: white-sauce identity — sour cream confirmed -> white sauce ~120 cal, dinner ~900 cal, day ~2,272; ranch confirmed at 1/4 cup -> white sauce ~260 cal, dinner ~1,040 cal, day ~2,412. Tender brand/weight — one 3 oz Tyson serving -> tenders ~200 cal, dinner ~890 cal, day ~2,262; two large ~85 g homemade tenders -> tenders ~440-460 cal, dinner ~1,130-1,150 cal. Cheese-sauce brand — canned nacho (Ricos ~35 cal per 2 Tbsp) -> sauce ~53 cal for 3 Tbsp, dinner ~943 cal. Mash/stuffing recipes — milk-only mash -> ~147 cal for the scoop, dinner ~927 cal; dry-mix stuffing at 178 cal/cup -> stuffing ~119 cal for 2/3 cup, dinner ~859 cal.

## Record #56 — 2026-12-03 — Dec 3 lunch, everything bagel sandwich with 2 eggs, 2 slices bacon, pat of butter, shredded cheese (photo + Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Everything bagel | 200 | 200 | 0 | 0.0% | No |
| Eggs (2) | 144 | 144 | 0 | 0.0% | No |
| Bacon (2 slices) | 98 | 98 | 0 | 0.0% | No |
| Butter (1 pat) | 36 | 36 | 0 | 0.0% | No |
| Shredded cheese | 60 | 56 | -4 | -6.7% | No |
| Lunch total | ~538 | 534 | -4 | -0.7% | No |

- Confidence: MEDIUM. Precision tag: estimated. Judge: SPAWNED — gate met (4 shared NEED lines including the load-bearing cheese amount, plus a Round 2 inconsistency: two seats moved cheese to 2.5 Tbsp on a film claim Dimensions retracted in the same round). Seats converged tightly in Round 2 (538/548/548, spread 10 cal), all medium.
- Basis: bagel 200 (Pete-stated, ground truth — NOT re-derived from USDA full-size 277-290 cal; 200 matches only a ~75-76 g bagel). Eggs 144 (2 × 72 cal raw, FDC 171287, 50 g each; Pete cooks with no added fat — the standard scrambled entry FDC 172187 at 91 cal/egg embeds fat/milk and was NOT used). Bacon 98 (2 × ~49 cal midpoint, baked 44 cal/8.1 g slice FDC 167914, pan-fried 54 cal/11.5-12 g slice FDC 168322; two strips visible in the photo). Butter 36 (1 USDA household pat, 5 g, FDC 173410 salted / 173430 unsalted, 717 cal/100 g; foil 7 g pat would be ~50). Cheese 56 (assumed 2 Tbsp at generic 28 cal/Tbsp, FDC 173414, 113 cal/1/4 cup; Tillamook 30 cal/Tbsp, Kraft 27.5 cal/Tbsp). Macros ~31P/41C/28F (component macros sum to ~523 cal against the 534 ruling — rounding).
- Round 2 movement: Dimensions ~538 -> ~538 (held total; conceded its film-volume cheese method as a double-count — the yellow film is egg tinted yellow, already counted in its egg volume — and accepted Portions' ~1 Tbsp visible + ~1 Tbsp add-back = 2 Tbsp). Portions 534 -> ~548 (cheese 2 -> 2.5 Tbsp / ~70 cal, on Dimensions' film-coverage claim). Photo Comparator 538 -> ~548 (cheese 60 -> ~70 cal, adopting the midpoint of Dimensions' 40-100 cal film interval). Judge ruled cheese back to 2 Tbsp / 56 cal: both moves rested on the film interval Dimensions withdrew in the same round.
- Flags: vs the ~538 quick estimate -4 cal (-0.7%) — NOT material at meal level; no item material. The quick estimate was essentially exact; the council's value was adjudicating the cheese central (56 vs 70), a 14-cal difference.
- Half-eaten add-back (separate line, Case 26 precedent): visible remainder is ~half the sandwich; the whole-sandwich ruling adds back an approximately equal eaten half for bagel, egg, bacon, butter, and cheese. Add-back symmetry is an assumption, not a measurement — the eaten half is unobservable and cheese distribution between halves may not be even.
- Range: 480-620 (Judge's range; seats' ranges 480-620 / 495-610 / 480-640).
- Day total: 98 + 534 = 632 of 2,140, 1,508 remaining (breakfast 98, lunch 534, dinner 0, snacks 0).
- CORRECTION (Pete, Dec 3, 12:50 EST): "Please baby 2x that shredded cheese" — double the cheese: 2 Tbsp -> 4 Tbsp (1/4 cup), 56 -> 112 cal (+56, +100%, material on % only). Lunch 534 -> 590, day 632 -> 688 of 2,140, 1,452 remaining. Matches the record's stated 1/4-cup lever (113-120 cal -> lunch ~591). MFP correction VERIFIED Dec 3, 12:55 EST (main chat, fresh readback): cheese logged at 114 (closest verified 1/4-cup entry; per-Tbsp entry would have been 116), not the ~112 estimate — lunch 592, day 690 of 2,140, 1,450 remaining (+2 cal entry rounding, immaterial).
- Levers: cheese amount — 1/4 cup (28 g, 113-120 cal) -> lunch ~591 cal, day ~689; 1 Tbsp (28 cal) -> lunch ~506 cal, day ~604. Butter pat — 7 g foil pat -> lunch ~548 cal, day ~646. Bacon cut — center-cut 2 slices ~60-70 cal -> lunch ~496-506; thick-cut 2 slices ~120-150 cal -> lunch ~556-586. Bagel — Pete's 200 governs; a weighed ~105 g full-size bagel would be ~277-290 cal but does NOT override his stated figure.
- Status: LOGGED AND VERIFIED Dec 3, 12:55 EST (main chat, fresh readback): lunch 592, day 690 of 2,140, 1,450 remaining.

## Record #57 — 2026-12-03 — Dec 3 dinner, homemade pork fajita with onions/peppers, cheese, sour cream, cabbage slaw; plus pork/peppers/onions on ~8 tortilla chips (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Fajita pork (4 oz cooked) | 200 | 179 | -21 | -10.5% | No |
| Extra pork on chips (2 oz cooked) | 100 | 90 | -10 | -10.0% | No |
| Flour tortilla (6-in) | 94 | 92 | -2 | -2.1% | No |
| Onions/peppers, sauteed (fajita) | 25 | 30 | +5 | +20.0% | Yes (% only) |
| Shredded cheese (1 Tbsp) | 30 | 28 | -2 | -6.7% | No |
| Sour cream (2 Tbsp) | 60 | 60 | 0 | 0.0% | No |
| Cabbage slaw, raw (1 cup) | 20 | 18 | -2 | -10.0% | No |
| Tortilla chips (~8) | 92 | 88 | -4 | -4.3% | No |
| Extra peppers/onions on chips | 10 | 10 | 0 | 0.0% | No |
| Dinner total | ~631 | 595 | -36 | -5.7% | No |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (2 of 3 seats low in Round 2, 7+ shared NEED lines: pork cut/weight, tortilla existence/size, cheese amount, chip brand/weight, sour-cream type, retained oil). Seats converged tightly in Round 2 (590/600/605, spread 15 cal) after correcting a range-width artifact.
- Basis: fajita pork 179 cal (4 oz = 113 g × ~158 kcal/100 g, midpoint of lean tenderloin 143 FDC 168250 to top loin 173 FDC 168254); extra pork 90 cal (2 oz = 57 g × 158); tortilla 92 cal (6-in, 30 g, FDC 175037 306 kcal/100 g; Mission 6-in Fajita 90 cal — central-case assumption, existence UNCONFIRMED); sauteed onions/peppers 30 cal (~70 g, midpoint of 19-39 cal from 37 no-fat FNDDS FDC 2710010 to 77-78 oil-inclusive per 100 g); cheese 28 cal (1 Tbsp, 7.1 g, FDC 173414 403 kcal/100 g); sour cream 60 cal (Pete-stated 2 Tbsp, Daisy full-fat assumed); slaw 18 cal (1 cup shredded raw cabbage, 70 g, FDC 169975 25 kcal/100 g, no dressing); chips 88 cal (8 × ~2.2 g = 17.6 g at 141 kcal/oz, FDC 173143 yellow plain salted 497 kcal/100 g); extra peppers/onions 10 cal. Macros cannot be fully fixed: pork alone ~45 g protein, ~6 g fat (tenderloin rate 26.2P/3.5F per 100 g); total carbs and fat not ruleable from the pack.
- Round 2 movement: Photo Comparator ~631 -> ~600 (conceded pork top-of-interval bias: 4 oz central ~200 implied ~173 kcal/100 g; midpoint ~158 gives ~179; extra pork ~100 -> ~90). Portions ~585 -> ~590 (conceded lean-pork range 143-165 omitted top loin at 173; corrected to 143-173, total pork ~269). Dimensions ~600 -> ~605 (conceded shoulder lever; rebutted Photo Comparator's medium confidence; rebutted Portions' 143-165 cap; total ~596 before rounding to the three-seat mean, reported ~605). Judge ruled ~595 (sum of components 179+90+92+30+28+60+18+88+10).
- Flags: vs the ~631 quick estimate -36 cal (-5.7%) — NOT material at meal level; no item material on the >100 cal test; onions/peppers +20.0% material on % only (+5 cal). The quick estimate was close; the council's value was adjudicating the pork central (top-of-interval ~200 vs midpoint ~179).
- Range: ~500-800 (seats' converged plausible range; full extremes wider if all levers coincided).
- Day total: 690 + 595 = 1,285 of 2,140, 855 remaining (breakfast 98, lunch 592, dinner 595, snacks 0).
- CORRECTION (Pete, Dec 3, 18:44 EST, mid-council — applied after the council returned): pork is 6 oz PULLED PORK SHOULDER, SMOKED — not lean. Council's shoulder lever applied: pork 269 -> ~457 (+188), dinner 595 -> ~783, day 1,285 -> 1,473 of 2,140, 667 remaining. Pete also confirmed ONE tortilla (size unstated; 6-in 92 cal assumption kept). MFP logging STAGED to main chat (task f6202d1c-9c76-483c-9cd3-58318b040741) with the corrected values; readback pending.
- CORRECTION 2 (Pete, Dec 3, 18:47 EST): oil was used to cook the veg + 1 Tbsp salsa added. Veg ruled at the oil-inclusive rate (77-78 kcal/100 g): fajita veg 30 -> ~54 (+24), chips veg 10 -> ~20 (+10); salsa +5. Dinner 783 -> ~822, day 1,473 -> 1,512 of 2,140, 628 remaining. Delta +39 (+5.0% at meal level) — NOT material. LOGGED AND VERIFIED Dec 3, 18:52 EST (main chat, fresh readback): dinner 819 (pork 456, tortilla 90, cheese 29, chips 87, sour cream 60, slaw 18, salsa 5, oil-inclusive veg 74 — entries landed 3 cal under the 822 target, immaterial), day 1,509 of 2,140, 631 remaining.
- Levers: no tortilla (-92 -> ~503); 10-in tortilla (+128 -> ~723); shoulder pork instead of lean (+~188 on 6 oz -> ~783); restaurant-style chips at ~4 g/chip (+73 -> ~668); light sour cream (-25 -> ~570); pork weight ±2 oz swings ±~90 cal; cheese at 2 Tbsp (~56-60 -> dinner ~623); cheese at 1/4 cup (~113-120 -> dinner ~680).
- Status: LOGGED AND VERIFIED Dec 3, 18:52 EST (main chat, fresh readback): dinner 819, day 1,509 of 2,140, 631 remaining.

## Record #58 — 2026-12-03 — Dec 3 dessert, peach Oikos Triple Zero + 1/3 cup protein granola (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Oikos Triple Zero Peach (1 container) | 90 | 90 | 0 | 0.0% | No |
| Protein granola (1/3 cup) | 140 | 140 | 0 | 0.0% | No |
| Dessert total | 230 | 230 | 0 | 0.0% | No |

- Confidence: HIGH (settled values). Precision tag: settled. No council: both values settled by prior councils and Pete's decisions — Oikos Triple Zero 90 (label-verified, all flavors), protein granola 105 per 1/4 cup (Nature Valley Protein, 210 per 0.5 cup) scaled by 4/3 to 140 for 1/3 cup; saved-foods direct figure is 135 per 1/3 cup (5 cal difference, immaterial). Same combination logged Dec 1 and Dec 2 at 1/4 cup (195) without a new council.
- Pete's words: "Orange no sorry. Peach oikos triple zero and a third of a cup of protein granola for dessert" — no orange.
- Day total: 1,509 + 230 = 1,739 of 2,140, 401 remaining (breakfast 98, lunch 592, dinner 819, snacks 230).
- Status: LOGGED AND VERIFIED Dec 3, 21:50 EST (main chat, fresh readback): snacks 231, day 1,740 of 2,140, 400 remaining. Granola logged at 141 (0.67 x 210 = 140.7, rounds up), +1 cal vs the 140 estimate — immaterial.

## Record #59 — 2026-12-04 — Dec 4 breakfast, sugar-free LARGE mocha + everything bagel (200 cal, Pete-stated) with a schmear of cream cheese (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Sugar-free large mocha | 120 | 120 | 0 | 0.0% | No |
| Everything bagel | 200 | 200 | 0 | 0.0% | No |
| Cream cheese schmear | 50 | 103 | +53 | +106.0% | Yes |
| Breakfast total | ~370 | 423 | +53 | +14.3% | Yes |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (seats disagreed materially in Round 2: Portions moved central to ~420 on the standard-schmear evidence; Dimensions kept ~370 as brief-ruled but rated ~423 more plausible; Photo Comparator rated both equally plausible; 2 of 3 seats low in Round 2).
- Basis: mocha ~120 (settled base 98, NOT re-derived, + ~20-25 for extra 2% milk, ~1.3-1.6 fl oz / ~1/6 cup at 122 kcal/cup, USDA FDC 171267; below the 16-vs-12 oz cafe bound of ~3-4 fl oz / ~46-61 kcal). Bagel 200 (Pete-stated, ground truth — NOT re-derived; plausible for a ~75-81 g everything bagel at ~272-305 kcal/100 g; labels 75 g at 210 kcal, 81 g at 200 kcal). Cream cheese ~103 (standard 2-Tbsp schmear, regular, 30 g, USDA FNDDS 2705760 rate ~50-51 kcal/Tbsp, ~99-103 kcal/2 Tbsp — Judge ruled the sourced standard over the brief's 1-Tbsp central). Macros not ruleable (no macro rates in brief or pack).
- Round 2 movement: Portions ~370 -> ~420 (conceded the standard-schmear evidence cited by both other seats). Dimensions held ~370 as brief-ruled but rated ~423 the more plausible realized total; refined the sauce upside to +79 for a recipe-made large (2 pumps = 2 Tbsp sauce at 45/Tbsp vs 11 in the settled base). Photo Comparator held brief central 370 but treated reference-matched 423 as equally plausible; rebutted Portions' "roughly 1/6 cup" extra-milk claim (pack figures bound the difference, not Pete's actual volume).
- Flags: vs the ~370 quick estimate +53 cal (+14.3%) — MATERIAL at meal level (>10% = >37 cal); cream cheese +53 (+106%) material on both tests. The quick estimate's error was the schmear: it priced 1 Tbsp, but the only quantified "schmear" standard is 2 Tbsp.
- Range: 345-460 on brief levers (low: mocha 120 + bagel 200 + thin 1/2-Tbsp schmear ~25; high: mocha ~160 + bagel 200 + 2-Tbsp schmear ~103). Flagged sauce upside beyond range, not in central: +34 kcal per Tbsp if DaVinci Sugar Free Chocolate Sauce at the current manufacturer label (45/Tbsp vs settled ~11/Tbsp) was used; up to +79 kcal if the 2-Tbsp recipe amount, total ~457-502 kcal.
- Day total: 0 + 423 = 423 of 2,140, 1,717 remaining (breakfast 423, lunch 0, dinner 0, snacks 0).
- Levers: schmear amount/type — confirmed ~1 Tbsp regular -> ~370; 1/2 Tbsp -> ~345; 4-Tbsp deli -> ~470+; whipped/light at 2 Tbsp -> ~70-79 (total ~390-399). Sauce — DaVinci sauce at 45/Tbsp adds +34 per Tbsp; Torani/DaVinci thin syrup (0 kcal) or Hershey's (5/Tbsp) would leave the base near the settled figure. Extra milk — confirmed 1/2 cup extra -> mocha ~160, total ~463 before any sauce adjustment. Milk fat — whole milk (~150 kcal/cup) would add ~+8-10 on the extra milk; skim (~83 kcal/cup) would subtract ~-8.
- Status: LOGGED AND VERIFIED Dec 4, 10:21 EST (main chat, fresh readback): breakfast 423, day 423 of 2,140, 1,717 remaining. Cream cheese landed at 102 (51/Tbsp verified entry) vs the 103 ruled — 1 cal entry difference, immaterial; a first 103-cal add was deleted and re-added at 102.
- CORRECTION (Pete, Dec 4, 10:22 EST): schmear was "probably closer to a 1.5oz schmear" — 1.5 oz = 3 Tbsp = 153 cal at the verified 51/Tbsp entry (not 2 Tbsp / 102). Breakfast 423 -> 474, day 423 -> 474 of 2,140, 1,666 remaining. Delta +51 (+12.1% at meal level) — MATERIAL, correction required. MFP correction VERIFIED Dec 4, 10:24 EST (main chat, fresh readback): cream cheese 3 Tbsp logged at 152 (the entry's per-gram math gives 152, not 153 — 153 is not reachable with this entry), breakfast 473, day 473 of 2,140, 1,667 remaining. 1 cal under the 474 target — immaterial.

## Record #60 — 2026-12-04 — Dec 4 lunch, ranch tuna packet + 8 Mount Olive Sweet Heat petite gherkin pickles (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Ranch tuna packet | 90 | 70 | -20 | -22.2% | Yes (% only) |
| Sweet Heat petite gherkins (8) | 50 | 107 | +57 | +114.0% | Yes |
| Lunch total | ~140 | 177 | +37 | +26.4% | Yes |

- Confidence: MEDIUM. Precision tag: estimated. Judge: SPAWNED — gate met (Photo Comparator low in both rounds; live Round 2 disagreement on the range floor, 163 vs 177; 2 load-bearing NEED lines). Seats converged on the central in both rounds (177/177/177 in R1 and R2).
- Basis: tuna 70 cal (StarKist Tuna Creations Ranch 2.6 oz / 74 g pouch, 15P/1F/1C — ShopRite label transcription + starkist.com, 2026-12, direct; central case only, brand/size unconfirmed). Pickles ~107 cal (Mt. Olive Sweet Heat Petites label 40 cal per 1 oz / 28 g, Hannaford, 2026-12, direct; scaled at Nutribit 3 pickles per ~28 g, 2026-11: 8 pickles ≈ 74.7 g × 1.43 cal/g ≈ 107 cal, ~13.4 cal each, ~24 g sugars). Macros: tuna 15P/1C/1F; pickles ~24C/0P/0F; meal ~15P/25C/1F.
- Round 2 movement: no seat moved the central (~177 held all rounds). Photo Comparator corrected its range floor 163 -> 177 (the 35 cal/28g rate is for plain Sweet Gherkins, not Sweet Heat Petites); Dimensions conceded the swing ranking to Portions (largest absolute swing = Bumble Bee kit, largest likely = pickle weight); Portions conceded the OpenFoodFacts snack-pack caveat (different UPC); Photo Comparator withdrew R1 sodium/sugar figures not in the pack (0.5g sugars / 360mg sodium tuna, 170mg sodium pickles). Dimensions flagged Photo Comparator's cited time as unsupported — wrong, the brief header gives ~12:53 PM EST, immaterial to calories.
- Flags: vs the ~140 quick estimate +37 cal (+26.4%) — MATERIAL at meal level (>10% = >14 cal); pickles +57 (+114%) material on both tests; tuna −20 (−22.2%) material on % only. The quick estimate's errors were opposite: tuna overpriced (90 vs the 70 label) and pickles priced at a dill-like ~6 cal each instead of the sweet rate ~13.4 cal each.
- Range: 177-230 (plain pouch; 177-240 if Bacon Ranch at 80 cal). NOT the 163 low end — the 93-cal pickle floor wrongly applies the plain Sweet Gherkins 35 cal/28g rate to Sweet Heat Petites labelled at 40 cal/28g. Bumble Bee Ranch kit tail: ~417 cal (310 kit + 107 pickles), ruled out only if Pete confirms no kit/crackers.
- Day total: 473 + 177 = 650 of 2,140, 1,490 remaining (tuna/pickles portion only — council math predates the granola/milk addition).
- LUNCH ADDITION (Pete, Dec 4, 12:54 EST, settled values, no new council — logged and verified 12:58 EST): 3/4 cup Quaker Simply Granola 315 + 3/4 cup whole milk 113 = 428. FULL LUNCH: 428 + 177 = 605; FULL DAY: 473 + 605 = 1,078 of 2,140, 1,062 remaining. Tuna/pickles LOGGED AND VERIFIED Dec 4, 13:03 EST (main chat, fresh readback): lunch 605 (granola 315 + milk 113 + tuna 70 + pickles 107), day 1,078 of 2,140, 1,062 remaining — matches expected exactly.
- Levers: tuna brand/size — Bumble Bee Ranch kit with crackers -> meal ~417; Bacon Ranch -> ~187 (240 at high pickles). Pickle count per oz — 2 per oz (112 g) -> pickles 160, meal ~230; weighed pickle weight settles it. Pickle rate — USDA Branded 35 cal/28g is the plain-product rate, NOT applicable to Sweet Heat Petites.
- Status: LOGGED AND VERIFIED Dec 4, 13:03 EST (main chat, fresh readback): lunch 605, day 1,078 of 2,140, 1,062 remaining.

## Record #61 — 2026-12-04 — Dec 4 dinner, plateful of lo mein + orange chicken from Ming Hing Orrville, plus 5 candy fruit slices (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Lo mein (plateful) | 650 | 585 | -65 | -10.0% | No |
| Orange chicken (plateful) | 450 | 555 | +105 | +23.3% | Yes |
| Candy fruit slices (5) | 150 | 250 | +100 | +66.7% | Yes |
| Dinner total | ~1,250 | 1,390 | +140 | +11.2% | Yes (meal) |

- Confidence: MEDIUM. Precision tag: estimated. Judge: NOT SPAWNED — gate not met (seats converged identically 1,390/1,390/1,390 in both rounds, no material disagreement, confidence medium not low). Ruling is the seats' converged central.
- Basis: lo mein 585 cal (assumed 2.25 cups / 450 g at USDA FNDDS "Lo mein, with chicken" 130 kcal/100 g, FDC 2708803, 2021-2023 survey); orange chicken 555 cal (assumed ~212 g at USDA FNDDS "Orange chicken" 262 kcal/100 g, FDC 2706443; 1 cup 252 g = 660); candy 250 cal (5 slices at current Brach's Orange Slices label 50 cal per 15 g slice, 3 pieces 45 g = 150 — used as a label-rate proxy, brand unconfirmed). Macros ~72P/~184C/~41F (~77 g sugars, from FNDDS macros + Brach's label). Ming Hing publishes NO nutrition (own site, DoorDash, aggregators all checked Dec 4-5, 2026) — generic USDA rates used, stated explicitly; Panda Express 490 cal / 162 g used as comparable only, never as Ming Hing's value.
- Round 2 movement: none — all three seats held 1,390. Concessions: Dimensions conceded Portions' as-served fat point (USDA rates already include frying oil/batter/sauce, no extra uplift); Portions conceded the smaller-plateful arithmetic (1,135) and the oil-heavy lo mein direction as possible but unsourced; Photo Comparator conceded in part the as-served fat point and rebutted Portions' "exact packaged product" candy claim (Brach's is a proxy, brand unconfirmed — calorie impact nil, per-100 g rates agree ~333-342 across labels).
- Flags: vs the ~1,250 quick estimate +140 cal (+11.2%) — MATERIAL at meal level; orange chicken and candy each material on their own. The quick estimate's errors: candy priced at ~30/slice vs the 50-cal label slice, and orange chicken priced at a ~200 cal/cup rate vs the 262 kcal/100 g USDA rate.
- Range: ~1,135-1,690 (low lever case 1.5 cups lo mein 390 + 3/4 cup orange chicken 495 + 250; high case 3 cups lo mein 780 + 1 cup orange chicken 660 + 250; simultaneous maxima 2,020).
- Day total: 1,078 + 1,390 = 2,468 of 2,140, 328 OVER (breakfast 473, lunch 605, dinner 1,390, snacks 0).
- Levers: lo mein 1.5 cups (300 g) -> 390, dinner ~1,195, day ~2,273; 3 cups (600 g) -> 780, dinner ~1,785; full 741 g restaurant order -> ~897, dinner ~1,700+. Orange chicken 3/4 cup (189 g) -> 495, dinner ~1,330; 1.5 cups (378 g) -> 990, dinner ~1,825. Lo mein protein other than chicken: vegetable 121 kcal/100 g -> -40; pork 138 -> +36 at 450 g. Candy brand at 19 g/slice (older label) -> 325, dinner ~1,465.
- Status: LOGGED AND VERIFIED Dec 4, 22:06 EST (main chat, fresh readback): dinner 1,390 (lo mein 585, orange chicken 555, candy slices 250 — all exactly at ruled targets), day 2,468 of 2,140, 328 over. Lo mein logged via a new private custom food "Generic - Chicken Lo Mein - Restaurant Style, 2.25 cups (450 g)" (no verified entry matched the ruled portion); orange chicken via the verified 4 oz entry at 212 g; candy via the verified Brach's Orange Slices entry at 5 pieces.

## Record #62 — 2026-12-05 — Dec 5 dinner, Julia's potato crust eggs dish + a few tbsp ketchup, a dozen grapes, 8 lil smokies (text only, no photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Julia's potato crust eggs dish | 300 | 300 | 0 | 0.0% | No |
| Ketchup (3 Tbsp) | 50 | 60 | +10 | +20.0% | Yes (% only) |
| Grapes (a dozen) | 40 | 41 | +1 | +2.5% | No |
| Lil smokies (8) | 225 | 304 | +79 | +35.1% | Yes |
| Dinner total | ~600 | 705 | +105 | +17.5% | Yes |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (4+ shared NEED lines including the load-bearing eggs-dish recipe/portion, plus a Round 2 dispute over the eggs-dish internal breakdown). Seats converged tightly in Round 2 (705/705/709, spread 4 cal), all medium.
- Basis: eggs dish ~300 cal (1 serving, ~1/4 of a 9-in pie-dish bake, eggs + shredded-potato crust + a little cheese; between Taste of Home Hash Brown Quiche 263 cal/piece and RecipeTin Eats Hash Brown Crust Quiche Lorraine 311 cal per 174 g serving). Smokies 304 cal (8 links × 38 cal; Hillshire Farm Lit'l Smokies original, 190 cal per 5 links / 60 g, Kroger label transcription Dec 2026). Ketchup 60 cal (3 Tbsp × 20 cal, Heinz regular). Grapes ~41 cal (a dozen, 58.8 g at 4.9 g/grape × 69 cal/100 g, USDA FDC 174683). Macros ~28P/46F/43C.
- Round 2 movement: Photo Comparator conceded grapes 45 -> 41 (709 -> 705) to Portions' grounded 4.9 g/grape figure; Dimensions conceded grapes 41 -> 45 (705 -> 709) — the two seats swapped grape positions; Portions unchanged at 705. Dimensions rebutted Portions' eggs-dish breakdown (2 eggs 144 + 1 oz cheddar 114 = 258 leaves only ~42 cal for the whole crust plus fat — fails plausibility against the frozen hash-brown rate of 81-82 cal/100 g); the ~300 total stands on the recipe comparators but that breakdown cannot stand. Portions rebutted Photo Comparator's Cheddar counter by claiming no Cheddar value was in the pack — wrong, the pack lists Cheddar Lit'l Smokies at 180 cal per 5 links (288 for 8, -16 vs original, immaterial); the Judge caught it.
- Flags: vs the ~600 quick estimate +105 cal (+17.5%) — MATERIAL at meal level; smokies +79 (+35.1%) material on both tests; ketchup +20.0% material on % only (+10 cal). The quick estimate's error was the smokies (brief's ~140 cal per 4 links understated the current label 190 per 5 links).
- Range: ~595-790 (Judge's range; low case no-cheese/dry-baked dish ~190-220 -> dinner ~595-625; high case full-cheese/fried-crust dish ~380/serving -> dinner ~785-790).
- Day total: 505 + 705 = 1,210 of 2,140, 930 remaining (breakfast 310, lunch 195, dinner 705, snacks 0).
- Levers: eggs dish no cheese (~-110 -> dinner ~595); 1/3-dish serving (+~100-150 -> dinner ~805-855); fried crust toward Drool frittata 380/serving (dinner ~785-790). Beef smokies 200/5 links (320 for 8 -> dinner ~721); Cheddar smokies 180/5 links (288 for 8 -> dinner ~689). Ketchup 2 Tbsp (40 -> dinner ~685); 4 Tbsp (80 -> dinner ~725); No Sugar Added 10/Tbsp (30 -> dinner ~675). Grapes at 7 g each (~84 g, ~58 cal -> dinner ~722).
- Status: LOGGED AND VERIFIED Dec 5, 17:12 EST (main chat, fresh readback): dinner 705 (eggs dish 300, ketchup 60, grapes 41, smokies 304), day 1,210 of 2,140, 930 remaining. Eggs dish logged via a new private custom food "Julia's - Potato Crust Eggs Dish" at 300 cal. OPEN: the main chat asked Pete the portion question (Julia's settled numbers: 200 cal/slice, slice = 1/10 pan, 10P/15C/11F) — if one slice, correct the dish entry 300 -> 200 (dinner 605, day 1,110); if a quarter pan, 2.5 slices = 500 (dinner 905, day 1,410). Awaiting Pete's answer.
- CORRECTION (Pete, Dec 5, 17:12 EST): (1) BBQ sauce on the lil smokies, amount unmeasured — ruled ~50 cal (assumed 2 Tbsp at the saved Woodside rate 25/Tbsp; Sweet Baby Ray's would be ~70). (2) Quiche portion: ONE slice, cut at 1/8 of a 9x13 pan — Julia's settled 200 cal/slice is a 1/10-pan slice, so a 1/8 slice is 200 x 10/8 = 250 cal (NOT 200 — the fraction needs the right denominator, Case 39 precedent). Dish 300 -> 250 (-50). Net: -50 + 50 = 0 — dinner stays 705, day stays 1,210 of 2,140, 930 remaining. MFP correction VERIFIED Dec 5, 17:28 EST (main chat, fresh readback): dinner 705 (eggs dish 250 + ketchup 60 + grapes 41 + smokies 304 + Woodside BBQ 50), day 1,210 of 2,140, 930 remaining — matches expected exactly. NOTE: the custom-food definition edit (300 -> 250) did NOT propagate to the diary entry — fix was delete-and-re-add; lesson recorded in SKILL.md (Logging success check).

## Record #63 — 2026-12-05 — Dec 5 snack, rum and coke + 12 crackers + buffalo chicken dip (photo + Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Rum and coke | 165 | 167 | +2 | +1.2% | No |
| Crackers (12) | 95 | 105 | +10 | +10.5% | No |
| Buffalo chicken dip (~1/2 cup) | 225 | 264 | +39 | +17.3% | Yes (% only) |
| Snack total | ~490 | 536 | +46 | +9.4% | No |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (meal-level materiality call flips on the 8-cal dip difference: 536 = +9.4% inside threshold, 544 = +11% over; 4+ shared NEED lines including the load-bearing cracker brand, dip recipe, and rum amount/proof). Seats converged tightly in Round 2 (536/536/544, spread 8 cal), two medium, one low-medium.
- Basis: drink 167 (half a can of regular Coke ~6 fl oz × 11.7 cal/fl oz ≈ 70, Pete-stated; rum ~1.5 oz 80-proof × 64.7 cal/oz ≈ 97, unstated central case; USDA SR Legacy FDC 174817). Crackers 105 (12 counted by visual grounding — 11 in top cluster + 1 under the dip — at the Wheat Thins Original rate 140 cal per 16 pieces / 31 g, 8.75 cal/cracker; cracker ~1.4 in square on the 10.5-in plate). Dip ~264 (~1/2 cup at 132 cal per 1/4 cup, the true midpoint of light/Frank's 100 and full-fat 164; mound ~4.7 in across, ~17.4 sq in — a 1/4-cup spread would be only ~0.2 in thick, implausibly thin, so ~1/2 cup is central; centre height unseen/foreshortened). Macros ~40C/~23F/~15P plus ~14 g alcohol.
- Round 2 movement: Portions conceded dip 280 -> 264 — its Round 1 "~140 cal per 1/4 cup midpoint" was arithmetic error: (100 + 164) / 2 = 132, not 140; the 16-cal error accounted for essentially the whole Round 1 spread (552 vs 530/536). Dimensions moved 530 -> 536 on the same correction. Photo Comparator moved 536 -> 544, conceding the cheddar direction but splitting the difference to ~272 (averaging the 264 midpoint with Portions' admitted 140 error — no pack source for 136/1/4 cup); the Judge ruled 264. All three agreed the 12-cracker count is a counted fact and the drink 167 is a shared assumption, not independent confirmation.
- Flags: vs the ~490 quick estimate +46 cal (+9.4%) — NOT material at meal level, inside the 10% threshold by only 3 cal (call not robust); dip +39 (+17.3%) material on % only (+39 cal, under the 100-cal item threshold). The quick estimate's error was the dip (priced ~225 vs the ruled ~264).
- Range: ~505–570 on the stated assumptions (Judge's plausible range); full extremes wider — Triscuit crackers + full-fat 2/3-cup dip stack to ~845.
- Day total: 1,210 + 536 = 1,746 of 2,140, 394 remaining (breakfast 310, lunch 195, dinner 705, snacks 536).
- Levers: Triscuit crackers (~20/cracker, +135 -> snack ~671, day ~1,881); full-fat dip 328 per 1/2 cup (+64 -> ~600); rum 2 oz (+33 -> ~569); rum 1 oz (-32 -> ~504); dip 2/3 cup full-fat (~437, +173 -> ~709); light dip 200 per 1/2 cup (-64 -> ~472).
- Status: LOGGED AND VERIFIED Dec 5, 22:53 EST (main chat, fresh readback): snacks 535 (rum 96, Coke 70, crackers 105, dip 264), day 1,745 of 2,140, 395 remaining. Rum landed at 96 (64/fl oz verified entry) vs the ~97 ruled — 1 cal, immaterial. Dip logged via a new private custom food "Generic - Buffalo Chicken Dip, 0.5 cup" at 264 (no database entry matched the ruled rate). Post-logging validation council dispatched (LOW confidence trigger).
- VALIDATION CORRECTION (Judge, Dec 5, 23:01 EST, validation council): dip 264 -> 315, snack 535 -> 586 (+51, +9.5%), day 1,745 -> 1,796 of 2,140. The logged 132 cal per 1/4 cup was built on a low-end full-fat anchor (Wholesome Yum 164, ranch seasoning not dressing) midpointed against light ~100; the pack's full-fat ranch-plus-cheddar class runs 150-200 (midpoint ~175), and visible cheddar rules out the no-cheddar Frank's recipes (100-122) that anchored the light side — but cheddar alone does not prove full-fat (lighter WellnessZing also has cheddar at 95/1/4 cup), so the Judge weighted full-fat ~175 3:1 over light-with-cheddar ~105 = ~157/1/4 cup. Dip error +51 (+19%) is MATERIAL on the item rule (>15%) though the meal stays just under the 10% threshold. Rum 96, Coke 70, crackers 105 all STAND. MFP fix VERIFIED Dec 5, 23:05 EST (main chat, fresh readback): definition edited 264 -> 315 (diary stayed at 264, confirming the edit never propagates), entry deleted and re-added at 315; snacks 586, day 1,796 of 2,140, 344 remaining. FINAL.

## Record #64 — 2026-12-05 — Dec 5 snack addition, 2 more crackers with dip (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Crackers (2) | 18 | 18 | 0 | 0.0% | No |
| Buffalo chicken dip (~1.33 Tbsp) | 75 | 52 | -23 | -30.7% | Yes (% only) |
| Addition total | ~95 | 70 | -25 | -26.3% | Yes (meal) |

- Confidence: MEDIUM. Precision tag: estimated. Judge: SPAWNED — gate met (Photo Comparator low confidence; the load-bearing dip volume per cracker is unmeasured, and the brief's ~1 Tbsp/cracker central case was contested by the evidence pack). Seats converged in Round 2 (57–70/70/70).
- Basis: crackers 18 (2 × 8.75 at the settled Wheat Thins rate 140 cal per 16 pieces / 31 g, Mondelēz SmartLabel 2026-12). Dip ~52 (~1.33 Tbsp total at 0.67 Tbsp per cracker — Pete's own tonight ratio: 8 Tbsp dip over 12 crackers in the earlier snack — at the settled ~157 cal per 1/4 cup, ~39.3/Tbsp). Macros ~4C/~5F/~2P (approximate; no settled dip macro split in the pack).
- Round 2 movement: all three seats moved up from ~57 — Dimensions 57 -> 57–70 (conceded Pete's ratio lifts the generic-guide ceiling); Portions 57 -> 70 (conceded Pete's same-evening observed load outranks generic party-serving guides); Photo Comparator 57 -> 70 (conceded Pete's own plate is the closest reference). All three rejected B (~97) and C (~136).
- Flags: vs the ~95 quick estimate −25 cal (−26.3%) — MATERIAL at meal level; dip −23 (−30.7%) material on % only (−23 cal, under the 100-cal item threshold). The quick estimate's error was the dip volume (assumed ~1 Tbsp per cracker; no dipping source supports 1 Tbsp/cracker — the only 1-Tbsp-per-cracker figure in the pack is a spooned caramel topping, not dipping; 1 Tbsp dip ~15 g is ~8x one Wheat Thin ~1.9 g).
- Range: ~57–97 (candidate A to candidate B); Judge's central 70. A heaped/spooned final scoop is the open tail (B ~97, C ~136).
- Day total: 1,796 + 70 = 1,866 of 2,140, 274 remaining (breakfast 310, lunch 195, dinner 705, snacks 656).
- Levers: dip 1 Tbsp total (~57 total); dip 2 Tbsp total (~97 total); dip 3 Tbsp total (~136 total); Triscuit crackers would add ~22 for 2 (~92 total).
- Status: LOGGED AND VERIFIED Dec 5, 23:28 EST (main chat, fresh readback): snacks 657 (addition: crackers 18, dip 53), day 1,867 of 2,140, 273 remaining. Dip addition landed at 53 vs 52 ruled (MFP rounds 0.167 x 315 = 52.6 up) — 1 cal, immaterial. FINAL.

## Record #65 — 2026-12-06 — Dec 6 breakfast, sugar-free mocha (regular) + lunch, tuna sandwich on Meijer asiago bagel with 1 oz gouda (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Sugar-free mocha (regular) | 98 | 98 | 0 | 0.0% | No |
| Asiago bagel (113 g) | 230 | 290 | +60 | +26.1% | Yes (% only) |
| Tuna salad (~1/2 cup) | 140 | 231 | +91 | +65.0% | Yes (% only) |
| Gouda (1 oz) | 100 | 101 | +1 | +1.0% | No |
| Lunch total | ~470 | 622 | +152 | +32.3% | Yes (meal) |
| Day total | 568 | 720 | +152 | +26.8% | — |

- Confidence: LOW. Precision tag: estimated (breakfast item settled). Judge: SPAWNED — gate met (Photo Comparator low confidence; three load-bearing facts unestablished: tuna dressing type, tuna portion, bagel weight/label; range spans 145 cal, wider than the 100-cal material threshold). Seats converged in Round 2 (622/622/622).
- Basis: mocha 98 settled (saved custom food "Homemade - Sugar-Free Mocha, Homemade (Nov 28)"; DaVinci stale-rate flag stands, base NOT re-derived). Bagel 290 central (113 g, contested 257 OFF transcription vs 290 CalorieKing/CarbManager vs 300 FatSecret/EatThisMuch; corroborated by Dierbergs 258/100 g × 113 g ≈ 292 and Einstein Bros 310/110 g). Tuna salad 231 (~1/2 cup / 119 g real-mayo, USDA FNDDS FDC 2706828, 194 kcal/100 g; corroborated by Meijer "Tuna Salad Sandwich Style" 227 per 0.5 cup and typical deli ~120 g). Gouda 101 (1 oz Pete-stated, USDA SR Legacy FDC 171241, 356 kcal/100 g; FDC 173416 does NOT apply to gouda — brief's premise corrected by the Researcher). Lunch macros NOT established (pack gives no macros for FDC 2706828 tuna salad); partial components only: bagel (290-cal version) 57C/10P/2.5F; gouda 7.1P/7.8F per oz.
- Round 2 movement: Photo Comparator moved 630 → 622 and widened its range to 487–632, withdrawing its Round 1 macros (~25–29 g protein, ~22–24 g fat) as ungrounded on Portions' concession point; Dimensions and Portions unchanged at 622. Photo's Round 1 range (600–670) was rebutted: 670 exceeds the pack-maximum build-up (300+231+101 = 632) and a 600 floor excludes the valid low-end combination (257+129+101 = 487). The bread-to-bagel swap arithmetic was rebutted by both seats: the pack gives no wheat-bread calories/macros in the 193 g Meijer analogue, so the swap cannot be quantified.
- Flags: vs the ~470 lunch quick estimate +152 (+32.3%) — MATERIAL at meal level; bagel +60 (+26.1%) and tuna salad +91 (+65.0%) both material on % only (each under the 100-cal item threshold). The quick estimate's errors: bagel priced at the 94 g plain Meijer bagel (230) instead of the 113 g asiago (290); tuna salad priced at the mayo-type rate (~129) instead of real-mayo (~231).
- Range: lunch 487–632 (low end: OFF bagel 257 + mayo-type tuna salad 129 + gouda 101; high end: 300 + 231 + 101). Day range 585–730 (remaining 1,410–1,555).
- Day total: 98 + 622 = 720 of 2,140, 1,420 remaining (breakfast 98, lunch 622).
- Levers: mayo-type/light tuna salad → lunch ~520 (central bagel) or ~487 (low-end bagel); plain tuna (~99 per 3 oz, ~139 per 119 g) → lunch ~530; bagel actually 94 g / 230 cal → lunch ~562; butter/spread added → lunch rises (1 Tbsp butter +102).
- Status: LOGGED AND VERIFIED Dec 6, 12:49 EST (main chat, fresh readback): breakfast 98, lunch 621 (bagel 290, tuna salad 230, gouda 101), day 719 of 2,140, 1,421 remaining. Tuna salad entry is 230, not 231 — 1 cal, immaterial. Bagel logged via the verified Marketside asiago entry (290 cal / 108 g) — no Meijer asiago entry at 1 bagel / 113 g / ~290 was found (Meijer entries shown were 280/300/310 with no gram weight). Day macros 68C/34F/36P.
- Validation CONFIRMED Dec 6, 13:19 EST (validation council, no Judge — seats converged CONFIRM, medium, both rounds): logged values stand, day 719 of 2,140, 1,421 remaining. Marketside bagel 290/108 g = ruled Meijer central 290/113 g (5 g weight difference, 0 cal difference); tuna salad 230 is 1 cal from the ruled real-mayo 231; gouda 101 exact. No material error. NOTE: a single dressing change alone would flip it (light mayo -> lunch ~517, mayo-type -> ~520); the 257 bagel low end is weaker than Case 60 left it (implied density 227 kcal/100 g is 15.6% below the label-verified Marketside 269 kcal/100 g, plus OFF's near-zero salt/sodium); the logged 0.5 cup tuna is a logging assumption, never stated or measured.

## Record #66 — 2026-12-06 — Dec 6 snack, smoked pulled pork and veggies (photo, no stated weight)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Smoked pulled pork shoulder (~4.5 oz) | 340 | 377 | +37 | +10.9% | No |
| Sauteed bell peppers (~65 g) | 50 | 51 | +1 | +2.0% | No |
| Mushrooms, assumed (~100 g) | 40 | 21 | -19 | -47.5% | Yes (% only) |
| Snack total | ~430 | 450 | +20 | +4.7% | No |
| Day total | 1,149 | 1,169 | +20 | +1.7% | — |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (two seats low in both rounds; 4+ shared NEED lines: bowl variant, pork weight, mushroom identity, oil quantity; range 370–580 spans 210 cal, wider than the 100-cal material threshold). Seats converged on centrals in Round 2 (445/455/475) but not on the range.
- Basis: pork 140 g (5 oz) smoked shoulder at 269 kcal/100 g (FDC 168259 lean+fat, 23.1P/18.9F per 100 g; inside the smoked pulled pork working band 250–290, no USDA smoked entry); peppers 60 g at oil-inclusive 85 kcal/100 g (midpoint of FNDDS 2710011 fat-added 59 and SR sauteed red FDC 168550 at 133; oil was used Dec 3); mushrooms assumed present (UNCONFIRMED) 30 g at 70 kcal/100 g cooked-with-oil. Macros ~33P/32F/7C (Judge's values).
- Round 2 movement: Dimensions 510 → 475 (central), range narrowed 360–710 → 370–580 (empty near-side crescent cut the fill; Photo Comparator's 5–6 oz pork reading raised the low end). Portions 445 → 455 (pork 140 g → 150 g, peppers 35 → 51 cal, mushrooms 21 → 0 — dropped the assumed mushroom line rather than double-counting bark as both pork volume and mushrooms). Photo Comparator moved from "no match possible, ~430 only if standard bowl" toward ~445 as the best central, conceding pork ~5 oz and that the dark pieces look more like mushroom slices/caps than bark (broad, flat, smooth-edged) while still not pricing them as confirmed.
- Flags: vs the ~430 quick estimate +20 (+4.7%) — NOT material at meal level; no item is material on calories (pork +37, peppers +1, mushrooms −19 — all under the 100-cal item threshold); mushrooms −19 (−47.5%) is material on % only. The quick estimate was close because its errors partly cancelled (pork −37 on the low side, mushrooms +19 on the high side).
- Range: snack 370–580 (low end: standard bowl, ~120 g pork, no mushrooms; high end: Super bowl, ~180 g pork, mushrooms at the top of the assumed range). Day range 1,089–1,299 (remaining 841–1,051).
- Day total: 719 + 450 = 1,169 of 2,140, 971 remaining (breakfast 98, lunch 621, snack 450).
- Levers: Super 20-oz bowl or weighed pork near 8 oz / 225 g → snack ~550–650; dark pieces confirmed as pork bark (not mushrooms) → −21 cal but pork volume rises instead, roughly offsetting; pork actually ~120 g → snack ~395; barbecue sauce added → snack rises (Woodside 25 cal/Tbsp).
- Status: LOGGED AND VERIFIED Dec 6, 16:33 EST (main chat, fresh readback): snacks 454 (pork 380, peppers 53, mushrooms 21), day 1,173 of 2,140, 967 remaining. Pork via verified "Generic - Pork Shoulder - Pulled Pork - JB" at 5 oz = 380 (268 kcal/100 g, matches the 269 settled rate; +3 vs ruled 377); peppers via Nutritionix Sauteed Bell Peppers 60 g = 53 (+2 vs ruled 51); mushrooms via The Counter Sauteed Mushrooms 30 g = 21 (exact; identity assumed from the photo). +4 total vs ruled 450 — entry rounding, immaterial. Day macros 73C/67F/71P.

## Record #67 — 2026-12-06 — Dec 6 dinner, small red apple (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Small red apple (149 g, generic) | 80 | 77 | -3 | -3.8% | No |
| Dinner total (apple only, so far) | ~80 | 77 | -3 | -3.8% | No |
| Day total | 1,253 | 1,250 | -3 | -0.2% | — |

- Confidence: MEDIUM. Precision tag: estimated. Judge: SPAWNED — gate met (one seat low in Round 2; genuine disagreement on the plausible-range top, 87 vs 93 kcal, and on confidence, high/medium/low across rounds; the 77–93 range crosses the >15% material-error threshold on the upside).
- Basis: USDA FDC 171688 "Apples, raw, with skin" 52 kcal/100 g (SR Legacy, published 2019-04-01); USDA small = 149 g, 2-3/4 in diameter; 149 × 52 / 100 = 77.48 → USDA-published 77 kcal. Variety unstated and no USDA record exists for a generic "red apple," so the generic record is the correct default. Macros ~20.6C (sugars ~15.5 g, fiber ~3.6 g) / 0.4P / 0.3F. No cooking fat/oil — raw apple with skin.
- Round 2 movement: no POSITION changed — all three seats held 77 cal in both rounds. Dimensions widened its range 77–87 → 77–93 (medium); Photo widened 77–87 → 77–93 and dropped confidence medium → low; Portions downgraded high → medium on conceding the fixed-weight red-variety range ~82–87. The dispute is the range top and confidence, not the central. Key correction: the 89–93 kcal counter mixes a rate effect (+5 to +10 at fixed 149 g) with a weight effect (+7 to +9 from adopting 157–158 g variety-small weights) — hold weight fixed when isolating the rate.
- Flags: vs the ~80 quick estimate −3 (−3.8%) — NOT material at meal level; no item is material on calories or %; no wrong food identity. The brief was wrong twice over in one item and research caught both before the debate: the "2-1/4 in" diameter came from a diabetes-exchange list, not FDC (USDA small is 2-3/4 in), and the "52–57 kcal/100 g" variety range is wrong under every USDA dataset (SR Legacy 57–63; Foundation specific 54.9–58.2; Foundation general 61–65) — the 52 is the generic apple, not any variety.
- Range: dinner 77–93 (low end: generic 149 g; high end: named red variety at its variety-specific small weight — Gala small 157 g = 89, Red Delicious small 158 g = 93). Day range 1,250–1,266 (remaining 874–890).
- Day total: 1,173 + 77 = 1,250 of 2,140, 890 remaining (breakfast 98, lunch 621, snacks 454, dinner 77 so far).
- Levers: weighed weight different from 149 g (extra-small 101 g = 53; medium 182 g = 95); named variety with its own USDA small-portion value (Gala small 89, Red Delicious small 93); photo showing the apple is not a USDA small; other dinner items Pete reports (dinner is apple-only so far, not necessarily the whole dinner).
- Status: LOGGED AND VERIFIED Dec 6, 18:33 EST (main chat, fresh readback): dinner 77 (Generic - Small Apple, 1 small, 77 kcal), day 1,250 of 2,140, 890 remaining — matches expected exactly.

## Record #68 — 2026-12-06 — Dec 6 dinner addition, small plate of lo mein and orange chicken (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Lo mein, 1 cup / 200 g | 325 | 260 | -65 | -20.0% | Yes (% only) |
| Orange chicken, ~3 oz / 85 g | 296 | 223 | -73 | -24.7% | Yes (% only) |
| Dinner addition | ~620 | 483 | -137 | -22.1% | Yes |
| Dinner total (77 apple + addition) | ~697 | 560 | -137 | -19.7% | Yes |
| Day total | 1,870 | 1,733 | -137 | -7.3% | — |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (low confidence in Round 2 from two seats; material A-vs-B disagreement, 138 cal, in Round 1; the 483–621 range crosses the >10% meal threshold on the upside).
- Basis: SETTLED RATES from Dec 4 (Case 56), not re-derived: lo mein with chicken 130 kcal/100 g (USDA FNDDS FDC 2708803; 1 cup 200 g = 260); orange chicken 262 kcal/100 g (USDA FNDDS FDC 2706443; FNDDS thigh portion 85 g = 223). As-served rates already include frying oil, batter, and sauce — no extra oil uplift. Restaurant unstated — do NOT assume Ming Hing. Macros ~30.6P/17.1F/51.4C for the addition; dinner ~31P/17F/72C; day ~145C/84F/102P.
- Round 2 movement: Dimensions A → B (621 → 483, low) and Photo Comparator A → B (621 → 483, low); Portions held B 483 (medium). All three converged on B in Round 2; the Round 1 disagreement was resolved by concession (the pint-vs-side-container anchor and the "1 cup is the only FNDDS portion row" claim), not by new facts — the portions are still unmeasured, which is why the Judge ruled LOW despite full convergence.
- Flags: vs the ~620 quick estimate −137 (−22.1%) — MATERIAL at meal level; both items material on % only (lo mein −65/−20.0%, orange chicken −73/−24.7%, each under 100 cal); no wrong food identity (rates settled and correct; lo mein protein assumed chicken, unconfirmed). The quick estimate's error was the portions, not the rates.
- Range: addition 483–621 (B central, A upper bound — a small dinner plate rather than a side plate); dinner 560–698; day 1,733–1,871 (remaining 269–407).
- Day total: 1,250 + 483 = 1,733 of 2,140, 407 remaining (breakfast 98, lunch 621, snacks 454, dinner 560 = apple 77 + addition 483).
- Levers: Pete confirming ~1.25 cups lo mein + ~4 oz orange chicken moves the ruling to A (621, dinner 698, day 1,871, 269 remaining); a photo, weighed grams, or restaurant serving weights showing a different amount; confirmation the lo mein had no chicken (vegetable 121 kcal/100 g → lo mein 242, addition ~465; pork 138 → lo mein 276, addition ~499, at 200 g).
- Status: LOGGED AND VERIFIED Dec 6, 22:01 EST (main chat, fresh readback): dinner 560 (apple 77 + lo mein 260 + orange chicken 223), day 1,733 of 2,140, 407 remaining — matches expected exactly. Display quirk (not a logging error): the lo mein row shows 1.0 cups with 0 g macros, calories correct at 260 — the entry used carries no macros, so the day's macro totals understate the ruled values (lo mein ~17P/9F/34C at 200 g). Macro fix to be staged with the jelly-wreaths logging.

## Record #69 — 2026-12-06 — Dec 6 dinner addition 2, 5 jelly wreaths, Pete-stated 200 cal (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Jelly wreaths, 5 pieces (40 cal each) | 200 | 200 | 0 | 0.0% | No |
| Dinner addition 2 | 200 | 200 | 0 | 0.0% | No |
| Dinner total (560 + addition) | 760 | 760 | 0 | 0.0% | No |
| Day total | 1,933 | 1,933 | 0 | 0.0% | — |

- Confidence: MEDIUM. Precision tag: estimated (Pete-stated figure, label-corroborated). Judge: NOT SPAWNED — gate not met (medium confidence; seats converged 200/200/200 in both rounds, no material disagreement; figure found plausible, not implausible).
- Basis: Pete's stated 200 cal is GROUND TRUTH (Dec 3 bagel precedent) — the council checked plausibility and set macros, did not re-derive. KEY CORRECTION: the brief assumed a wreath COOKIE, but research found "jelly wreaths" are primarily a gummy/jelly CANDY (Schnucks 120 cal per 3 pcs = 40/piece, 11.7 g; Palmer 120 per 3 = 40/piece, 12 g; generic 150 per 4 = 37.5/piece; Eillien's 38/piece; Blain's Cherry & Lime 80 per 2 = 40/piece). Pete's 40 each sits exactly on the candy labels. Macros as candy ~45-50C (sugars ~28-43 g, brand-dependent), 0F, 0P. Cookie-identity macros at the same 200 cal would be ~27-29C, ~7-8F, ~2-2.5P. A baked wreath cookie does NOT fit 40 each (Trader Joe's Dutch ~53 each = 265 for 5; US Foods butter wreath 110 each = 550 for 5; jelly-filled bakery cookies 150-170 each).
- Round 2 movement: No position changes — all three held 200 cal with candy macros (medium). Concessions/rebuttals: Dimensions conceded Portions' per-piece convergence; Dimensions rebutted Photo's bulk-count consistency claim (13.0 g is 8-18% above 11-12 g — widens the range to 183-223, does not corroborate) and Portions' "no USDA wreath-cookie record" as identity support (absence of a found record is not proof none exists); Portions conceded Photo's Trader Joe's 265-for-5 point (identity, not portion, is the decisive uncertainty) and rebutted Dimensions' "weight is the decisive measurement" (weight alone does not settle density — a 20 g piece is ~67 cal as candy vs ~93-103 cal as cookie); Photo conceded Dimensions' weight-bracket check, rebutted Portions' USDA-category claim as adding no independent grounding (FDC IDs COULD NOT ESTABLISH), and demoted the US Foods brand reference below a weighed weight.
- Flags: delta 0 cal (0%) — NOT material on any threshold. No wrong food identity under the candy reading; the candy-vs-cookie identity is unconfirmed and is the one open fact.
- Range: candy identity 183-223 cal (55-65 g at 333-343 cal/100 g); cookie identity 265-850 cal for 5 (Trader Joe's 265 to standard bakery 550-850). Dinner 760 (candy) to 825-1,410 (cookie); day 1,933 (candy) to 1,998-3,143 (cookie).
- Day total: 1,733 + 200 = 1,933 of 2,140, 207 remaining (breakfast 98, lunch 621, snacks 454, dinner 760 = apple 77 + lo mein 260 + orange chicken 223 + jelly wreaths 200). Day macros (candy identity, ruled values): ~193C/84F/102P. NOTE: the diary's macro totals understate the ruled values because the lo mein row logged Dec 6, 22:01 EST carries 0 g macros (lo mein ~17P/9F/34C at 200 g) — macro fix to be staged with this logging.
- Levers: Pete confirming baked wreath cookies moves 5 to ~265 (Trader Joe's) up to 550-850 (standard bakery); a weighed per-piece weight ~20 g or above does the same; a named candy brand settles the macros (sugars 28-43 g range by brand).
- Status: LOGGED AND VERIFIED Dec 6, 22:10 EST (main chat, fresh readback): dinner 760 (apple 77 + lo mein 260 + orange chicken 223 + jelly wreaths 200), day 1,933 of 2,140, 207 remaining — matches expected exactly. Jelly wreaths logged as Palmer, 5 pieces, 200 cal (50 g carbs — candy identity, matches the ruled 45-50C range). Lo mein macro fix also verified: row deleted and re-added as a new private custom food "Generic - Chicken Lo Mein - Restaurant Style, 1 cup (200 g)", 260 cal, 34C/9F/17P.

## Record #70 — 2026-12-06 — Dec 6 late addition, 1 chocolate caramel, Pete-stated 100 cal (text only, Pete-stated quantities)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Chocolate caramel, 1 piece | 100 | 100 | 0 | 0.0% | No |
| Snacks addition | 100 | 100 | 0 | 0.0% | No |
| Snacks total (454 + addition) | 554 | 554 | 0 | 0.0% | No |
| Day total | 2,033 | 2,033 | 0 | 0.0% | — |

- Confidence: MEDIUM. Precision tag: estimated (Pete-stated figure, label-corroborated). Judge: NOT SPAWNED — gate not met (medium confidence; seats converged 100/100/100 in both rounds, no material disagreement; figure found plausible, not implausible).
- Basis: Pete's stated 100 cal is GROUND TRUTH (Dec 3 bagel precedent) — the council checked plausibility and set macros, did not re-derive. Three direct label values are exactly 100 cal per 1 piece: Hershey's Milk Chocolate Caramels, printed on the bag (GIANT label transcription, Dec 2026; piece weight not stated); Mrs. Call's Milk Chocolate Caramels with Sea Salt, 100 cal per 1 piece (23 g), 435 kcal/100 g, USDA FDC 1978505; Private Selection Milk Chocolate Sea Salt Caramels, 100 cal per 1 piece (24 g), retailer label transcription, Dec 2026 (dark version also 100 cal, 24 g). Energy density ~4.3-5.0 kcal/g, so a 20-23 g piece lands ~90-115 cal. Macros NOT ESTABLISHED — the evidence pack carries calories and piece weights only, no per-piece fat/carbohydrate/protein values; all three seats flagged macros as NEED. Do NOT invent a macro split; the MFP entry used will carry its own macros (check at validation).
- Round 2 movement: No position changes — all three held 100 cal (Option A) in both rounds. Concessions/rebuttals: Photo rebutted Dimensions' "100 cal sits inside the range rather than at an extreme" as comparator evidence (the 8-26 g cluster at 4.3-5.0 kcal/g spans ~34-130 cal, so it also contains the 70-75 cal and 130 cal classes — being inside a wide range does not discriminate between options A, B, and C), and conceded Dimensions' reverse check (20.0-23.3 g at 4.3-5.0 kcal/g = 100 cal; Mrs. Call's 23 g at 435 kcal/100 g = 100 cal) as the strongest comparator evidence; Photo partly conceded/partly rebutted Portions' "three direct label values" (conceded Mrs. Call's and Private Selection as weight-anchored matches; rebutted Hershey's as a comparator match — no piece weight stated, so the amount cannot be matched on size). Dimensions rebutted Portions' "20-23 g lands at ~90-115 cal" as circular (20.0-23.3 g is what you get by back-calculating from 100 cal itself, not an independent measurement) and conceded Portions' day arithmetic; Dimensions rebutted Photo's Russell Stover counter as an outlier size class (57 g is outside the common 8-26 g cluster, more than twice its top). Portions conceded Dimensions' weight-bracket claim (15 g → ~70-75, 23 g → ~100, 26 g → ~130) and rebutted Photo's "CONFIDENCE: high" (three exact 100-cal matches prove plausibility, not likelihood, when the brand is unstated and the cluster spans ~34-130 cal — high is overstated).
- Flags: delta 0 cal (0%) — NOT material on any threshold. No wrong food identity. The 70-78 cal small-piece class (Ghirardelli square 70-75, Lindor truffle ~73-78) and the 130-170 cal large-piece class (Dove Large Promises 130 at 26 g; Russell Stover 160-270 at 35-57 g) both exist in the pack but no evidence ties Pete's unstated piece to either.
- Range: ruled 100 cal; plausible per-piece range for the common cluster 70-130 cal (15 g square to 26 g large promise); full pack range 27-270 cal (Rolo 6 g to Russell Stover 57 g). Snacks 524-584 (common cluster); day 2,003-2,063 (common cluster), 107 remaining at the ruled 100.
- Day total: 1,933 + 100 = 2,033 of 2,140, 107 remaining (breakfast 98, lunch 621, snacks 554 = 454 + caramel 100, dinner 760). Day macros: not fully ruled — caramel macros not established (see Basis).
- Levers: brand/product name or weighed piece weight showing a 15 g square/truffle-class piece at 70-78 cal, a 26 g piece at 130 cal, or a 35-57 g boxed piece at 160-270 cal; a label for the exact product at a different per-piece value.
- Status: LOGGED AND VERIFIED Dec 7, 07:58 EST (main chat, fresh readback): snacks 554 (Mrs. Call's Milk Chocolate Caramels with Sea Salt, 1 piece, 100 cal), day 2,033 of 2,140, 107 remaining — matches expected exactly. Dec 6 FINAL: 2,033 of 2,140, 107 under (against the old 2,140 goal; the new 1,900 goal applies from Dec 7).

## Record #71 — 2026-12-07 — Dec 7 dinner, fusilli with creamy white sauce, cucumber, roasted asparagus (photo)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Fusilli, cooked, ~1.5 cups | 300 | 254 | -46 | -15.3% | Yes (% only) |
| White creamy sauce, ~0.5 cup | 220 | 280 | +60 | +27.3% | Yes (% only) |
| Chopped cucumber, ~1 cup | 25 | 16 | -9 | -36.0% | Yes (% only) |
| Roasted asparagus, ~170 g | 50 | 80 | +30 | +60.0% | Yes (% only) |
| Dinner total | ~595 | 630 | +35 | +5.9% | No |
| Day total | 1,060 | 1,095 | +35 | +3.3% | — |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED in the pre-logging council — gate met (seat spread 705/845/900, material disagreement); validation Judge also SPAWNED and ruled no correction.
- Basis: USDA FDC 169737 cooked rotini 158 kcal/100 g, 1 cup 107 g = 169 kcal → 1.5 cups 254. Sauce: Pete confirmed homemade butter + milk + Parmesan (NOT jarred, NOT cream-cheese based) — jarred scenario (~500-550 total) and cream-cheese scenario (~840-900 total) both ruled out; butter/milk/Parmesan build-up ~90-185 cal per 1/4 cup, central ~135-140 → ~280 at 0.5 cup (jarred comparators: Rao's 100, Ragu Butter Parmesan 50, classic heavy-cream ~220 per 1/4 cup). Cucumber FDC 168409, 15 kcal/100 g, 1 cup sliced 104 g = 16 (verified entry). Asparagus FNDDS fat-added FDC 2709838, 45 kcal/100 g × 170 g = 77, logged 80 (glossy roasted appearance supports fat-added over the 22 kcal/100 g no-fat rate). Day macros (logged entries): not fully ruled — sauce macros are estimated (12P/5C/24F per 0.5 cup).
- Round 2 movement / process: pre-logging council seats ran full three-lens analyses (depth-2, can_spawn=no) instead of single-lens openings; no round-2 cross-examination ran — the Judge adjudicated the three analyses. All three seats priced pasta at ~221 cal/cup (using ~140 g/cup), contradicting the pack's direct USDA household measure (107 g/cup = 169 kcal); the Judge corrected it. The Judge also rejected Seat 3's direct use of Pete's saved cream-cheese Alfredo rate (brief said comparator only) and Seat 2's dense-build assumption from texture alone, landing the sauce at a blended ~325 for ~0.5 cup. Pete's sauce answer then replaced the blend with the milk-based homemade rate (~280). Validation council ran properly: true single-lens openings, 2 rounds with genuine concession (Dimensions widened the pasta range to 0.9-1.8 cups after Photo's point that the sauce blanket hides the pasta edge/depth) and genuine rebuttal (Portions caught Dimensions reusing the logged 140 rate in its validation range — circular).
- Flags: final logged delta +35 (+5.9%) — NOT material at meal level. NOTE: the Judge-ruled 685 vs the ~595 quick estimate was +90 (+15.1%), MATERIAL — but Pete's sauce correction brought it to ~640 and the cucumber entry to 630, so the logged delta is not material. Items material on % only: pasta −46/−15.3%, sauce +60/+27.3%, cucumber −9/−36.0%, asparagus +30/+60.0% (each under 100 cal). No wrong food identity. The cucumber 16 is the verified 1-cup entry — the 25 estimate assumed ~165 g; 1 cup sliced is ~104 g, so the entry is right and the estimate's gram assumption was the error.
- Range: Judge-ruled dinner 540-860; after Pete's sauce answer ~510-780; logged 630. Day range ~975-1,245 (remaining 655-925).
- Day total: 465 + 630 = 1,095 of 1,900, 805 remaining (breakfast 188, lunch 200, snacks 77, dinner 630).
- Levers: sauce recipe amounts/finished yield (a weighed recipe putting 0.5 cup at or below ~180-200 cal, or Protein+ confirmation combined with a lower sauce rate, would push a correction above 10%); pasta regular vs Barilla Protein+ (Pete did not answer; Protein+ → +32); dinner roll ~87, not logged — Pete has not said he ate one.
- Status: LOGGED AND VERIFIED Dec 7, 18:38 EST (this chat's device-browser task, fresh readback): dinner 630 (rotini 254, sauce 280, cucumber 16, asparagus 80), day 1,095 of 1,900, 805 remaining — 10 under the expected 640/1,105, entirely the cucumber entry. Validation Dec 7, 18:44 EST: 630 STANDS, no correction.

- CORRECTION DONE AND VERIFIED (Dec 8, 2026, 11:51 EST): Pete confirmed Dec 8 that the Dec 7 dinner pasta was also Barilla Protein+, not regular rotini, and approved the update on the protein ground (+~6 g). Regular rotini entry (254 cal) deleted; Barilla Protein+ rotini re-added at 285 cal (15P/57C/3F). Dinner 630 -> 661, day 1,996 -> 2,027 of 1,900 (127C/80F/107P, -127 remaining). Qualified under the Dec 8 day-aggregate correction rule (protein +~6 g >= 5 g/day) even though calories (+31) were below the 50-cal leg and below the Nov 18 item/meal thresholds.
## Record #72 — 2026-12-07 — Dec 7 evening snack, Quest bar, trail bologna, cheese, crackers, ranch, broccoli (text only, voice-to-text)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Quest Bar, Chocolate Peanut Butter, 1 bar 60 g | 200 | 190 | -10 | -5.0% | No |
| Trail bologna, 2 slices ~69 g | 160 | 134 | -26 | -16.3% | Yes (% only) |
| Cheese, 4 small pieces ~48 g | 150 | 194 | +44 | +29.3% | Yes (% only) |
| Crackers, 2 | 40 | 32 | -8 | -20.0% | Yes (% only) |
| Ranch, 2 Tbsp | 130 | 130 | 0 | 0.0% | No |
| Broccoli, raw ~1 cup ~91 g | 20 | 31 | +11 | +55.0% | Yes (% only) |
| Snack total | ~700 | 711 | +11 | +1.6% | No |
| Day total | 1,795 | 1,806 | +11 | +0.6% | — |

- Confidence: LOW. Precision tag: estimated. Judge: SPAWNED — gate met (all three seats low confidence).
- Basis: Quest current label 190 cal per 60 g bar (20P/22C/9F); Troyer's Trail Bologna 110 cal per 2 oz (55 cal/oz); cheddar USDA FDC 173414, 114 cal/oz → 48 g = 193 (logged 194); crackers ~16 each midpoint (Wheat Thins ~9, entertainment ~23-27); Hidden Valley Original Ranch 130 per 2 Tbsp (settled, Pete-confirmed Dec 2); raw broccoli FDC 170379, 34 kcal/100 g → 91 g = 31. Council-ruled snack total was 714 (bologna ~138, cheese ~193); logged 711 — the 3-cal difference is entry math (Troyer's 134 at 69 g, cheddar 194 at 1.7 oz).
- Round 2 movement: all three seats held (A) in both rounds, medium confidence each, with genuine cross-examination — Photo rebutted Portions' "Dec 1 Quest-site check" corroboration (the pack says a direct official-page fetch could not be established) and the "Pete-confirmed Dec 2" ranch detail (not in the pack); Dimensions rebutted Photo's "no pack reference for a materially larger cheese size" (pack lists 17 g USDA cubic-inch and 28 g Kraft 1-inch cube) but conceded no evidence ties Pete's pieces to those sizes; Portions conceded a 17 g piece cannot be excluded without a photo, only made less likely by "small pieces."
- Flags: final logged delta +11 (+1.6%) — NOT material at meal level. Items material on % only: bologna −26/−16.3%, cheese +44/+29.3%, crackers −8/−20.0%, broccoli +11/+55.0% (each under 100 cal). No wrong food identity except the cracker LABEL: the diary says "Ritz Crackers" though Pete never named the type — the value (32) is the council's midpoint and stands, but the brand is a proxy, not a fact.
- Range: snack 500-930; day 1,595-2,025 (remaining −125 to +305).
- Day total: 1,095 + 711 = 1,806 of 1,900, 94 remaining (breakfast 188, lunch 200, snacks 788 = apple 77 + snack items 711, dinner 630).
- Levers: weighed cheese pieces at ~17 g each (68 g, ~274 cal, +80 cal / +41% on the item, +11% on the snack); bologna thick slices ~1.5 oz each; crackers identified as an entertainment type ~23-27 each (~46-54 for 2, +14-22); Quest variant (Dipped 50 g / Crispy Hero 54 g) instead of the standard 60 g bar.
- Status: LOGGED AND VERIFIED Dec 7, 19:54 EST (this chat's device-browser task, fresh readback): snacks 788, day 1,806 of 1,900, 94 remaining — 3 under the expected 791/1,809, entirely Troyer's entry math. Validation Dec 7, 19:59 EST: values STAND, no calorie correction; Ritz label flagged as a proxy — relabel as a generic custom food at 32 cal if the brand stays unconfirmed (no MFP edit made now, per the Judge).

- CORRECTION (Pete, Dec 7, 22:00 EST): the "Chocolate Peanut Butter Quest bar" was a 2-in × 2-in square homemade chocolate peanut butter graham cracker bar — wrong food identity (the Quest assumption was a voice-to-text guess, "sequester", never Pete-confirmed as a brand). Re-rule council (Judge, LOW confidence, tag `estimated`): bar ~230 cal at an assumed ~1/2-in thickness (range ~170-300; levers ~173 at 3/8 in, ~345 at 3/4 in; macros NOT established). Quest 190 → homemade bar 230 (+40, +21.1% on the item — material by identity; snack total +5.6%, not material at meal level). Snack items 711 → 751; with the Fairlife shake (150, logged 22:01 EST) the day is 1,996 of 1,900, 96 over. CORRECTION VERIFIED Dec 7, 22:11 EST: Quest row deleted, new private custom food "Homemade - Chocolate Peanut Butter Graham Cracker Bar, 2x2 in" logged at 230 (macros blank); snacks 978, day 1,996, no Quest bar remains. Thickness still unanswered — if Pete answers, re-correct from the levers.

## Record #73 — 2026-12-08 — Dec 8 breakfast, sugar-free mocha + cherry Oikos Triple Zero + 1/3 cup Nature Valley Protein granola (text only)

| Item | Quick estimate | Ruled | Delta | Delta % | Material? |
|---|---|---|---|---|---|
| Sugar-free mocha, homemade, regular | 98 | 98 | 0 | 0.0% | No |
| Cherry Oikos Triple Zero, 1 container | 90 | 90 | 0 | 0.0% | No |
| Nature Valley Protein granola, 1/3 cup | 140 | 141 | +1 | +0.7% | No |
| Breakfast total | ~328 | 329 | +1 | +0.3% | No |
| Day total | 328 | 329 | +1 | +0.3% | — |

- Confidence: LOW. Precision tag: estimated. Judge: not spawned (seats converged 329/329/329, no material disagreement to adjudicate).
- Basis: mocha settled 98 (9C/4F/6P), NOT re-derived — DaVinci flag re-confirmed (current sauce 45/Tbsp, syrup 0/Tbsp; if Pete's bottle is the current sauce, mocha ~132, total ~363); cherry Oikos 90 confirmed exactly (Food Lion + ShopRite label transcriptions, Dec 2026; cherry 6g carbs, not vanilla's 7g); granola 141 (range 135-141; label serving 2/3 cup only, 65 g; manufacturer tub 280, USDA FDC 2560855 + retailers 270 — contested; 1/3 cup = 140 at 280-label / 135 at 270-label). Pete naming the brand Nature Valley Protein confirms the Dec 3 entry choice.
- Round 2 movement: all three seats held Option A. Genuine cross-examination: Portions + Photo jointly rebutted Dimensions' unsupported "2/3 cup milk (~158 mL)" volume (the brief states only "regular size"); Dimensions + Portions converged on granola as a 135-141 range, not a point.
- Flags: final logged delta +1 (+0.3%) — NOT material. Range: total ~323-363 (+38 if whipped cream).
- Day total: 329 of 1,900, 1,571 remaining.
- Levers: DaVinci sauce confirmed → mocha ~132, total ~363; DaVinci syrup → mocha down; 270-cal granola tub → granola 135, total ~323; whipped cream → +~38.
- Status: LOGGED AND VERIFIED Dec 8, 08:27 EST (main chat, fresh readback): breakfast 329, day 329 of 1,900, 1,571 remaining. No whipped cream added. Diary window left open on today's page.

- CORRECTION (Pete, Dec 8, 08:28 EST): the sugar-free mocha sauce is **Torani sugar-free syrup**, NOT DaVinci sauce. Verified Dec 8, 2026: Torani Sugar Free Chocolate syrup, 0 kcal per 2 Tbsp serving, 0g carbs, 0g sugars (torani.com manufacturer page). The settled 98 base rested on a DaVinci sauce rate of ~11/Tbsp; with syrup at 0, the base is **~87** (2/3 cup 2% milk ~81 + double espresso ~5-6 + syrup 0). The DaVinci flag (Case 54) is now RESOLVED — the base was wrong because the product was misidentified, not because the rate was stale. Base going forward: **87**. Today's logged mocha stays at 98: the −11 cal difference is −11.2% on the item and −3.3% at meal level — below both materiality thresholds (item >100 cal or >15%; meal >10%) — so no diary correction for Dec 8, and no corrections to the Dec 3, 4, 6, 7 sugar-free mochas (each ~11 high, each immaterial). The custom food definition is being updated 98 → 87 for future servings (definition edit does not propagate to already-logged entries).

## Record #74 — 2026-12-08 — Dec 8 lunch, Barilla Protein+ rotini + homemade butter-milk-Parmesan alfredo + cucumber with balsamic (photo, 3 photos)
- Meal: lunch, home. Items: (1) Barilla Protein+ rotini, cooked, ~1.5 cups; (2) homemade butter-milk-Parmesan alfredo sauce (Dec 7 batch), ~1/2 cup; (3) cucumber ~3/4 cup + ~1 tsp balsamic vinegar.
- Automatic estimate: ~559 (revised quick estimate for the corrected meal: pasta 254 at regular rate + alfredo 280 + cucumber ~25). The first quick estimate (~550: pasta ~350 + ricotta ~215) was superseded by Pete's correction before the council — the dollop was alfredo, not ricotta.
- Dimensions Estimator: R1 ~554 (medium); R2 ~585 (medium), range 482-689. Pasta 285 (238-333); sauce 280 (224-336); cucumber 20 settled.
- Portions Estimator: R1 ~554 (medium); R2 ~585 (medium), range 482-689. Same centrals.
- Photo Comparator: R1 ~554 (medium); R2 ~585 (medium), range 468-703.
- Judge: none — gate not met (seats converged on ~585, confidence medium, no material disagreement).
- Published/third-party: Barilla Protein+ Rotini label, per 2 oz dry (56 g) = 190 cal, 10P/38C/1F, 5 g fiber — three corroborating label transcriptions (ShopRite, Hannaford, EWG LabelINSIGHT capture Sep 25, 2026), verified Dec 8, 2026, source type: label. Alfredo: settled custom food 280 per 0.5 cup (Dec 7 council). Cucumber: FDC 168409, 15/100 g; 1 cup sliced 104 g = 16 cal. Balsamic: ~5 cal/tsp.
- Final logged: 582 (pasta 285 + alfredo 280 + cucumber 12 + balsamic 5). Ruled total was 585; logged cucumber line is 17 (0.75-cup entry 12 + 1 tsp balsamic 5) vs ruled ~20 (range 17-25) — inside the range, -3 cal, immaterial.
- Variance % (final - estimate)/estimate: final vs automatic +4.1% ((582-559)/559). Final vs Judge: no Judge. Published vs Judge: n/a.
- Confidence: MEDIUM. Precision tag: estimated.
- Day total: 911 of 1,900, 989 remaining.
- Status: LOGGED AND VERIFIED Dec 8, 11:46 EST (main chat, fresh readback): lunch 582, day 911 of 1,900, 989 remaining. Breakfast untouched at 329; dinner/snacks empty.
- Post-logging validation: NOT RUN — no trigger fired (council confidence medium, not low; items familiar from Dec 7 dinner; numbers in normal range; no closest-entry substitution — all entries verified: Barilla Protein+ verified entry, alfredo custom food, cucumber verified, balsamic verified). Pasta entry note: the diary shows 84 g for 1.5 servings of the 56 g entry — the 56 g is the DRY-basis serving (2 oz dry = 190 cal), so 84 g = 3 oz dry = the amount cooking to ~1.5 cups; calories (285) and macros (15P/57C/3F) match the ruling. A first attempt at 2 oz computed 289 and was deleted and re-logged at 56 g to hit 285 exactly.
- Levers: weighed pasta mass or stated sauce volume in cups (collapse the ranges); oil/butter tossed on pasta (+~40 per tsp retained, not counted — no oil line, slight sheen only); sauce above 1/2 cup (5/8 cup = ~350, meal ~655).

## Record #75 — Dec 8 bar question: homemade chocolate peanut butter graham cracker square (photo, question only — no MFP logging)
- Quick estimate: ~480 per square (range ~400–550), main chat — sized one bar as if ~4–4.5 in long x ~2 in wide against the 10.5-in plate.
- Council: Dimensions Estimator R1 ~140 -> R2 ~125 (medium), range ~100–170; Portions Estimator R1 ~165 -> R2 ~125 (medium), range ~105–160; Photo Comparator R1 ~150 -> R2 ~140 (medium), range ~125–165. Judge: none — gate not met (R2 centrals 125/125/140, ranges overlapping, confidence medium, no material disagreement).
- Published/third-party: graham crackers 430/100 g (FDC 2708133); peanut butter smooth 588 / creamy 589 / Jif 576; powdered sugar 389 (FDC 2710259); semi-sweet chocolate 480 (FDC 167976); butter 717 (FDC 173410). Standard recipe 1 cup crumbs : 1 cup PB : 1 cup powdered sugar : 1/2 cup butter + 1 cup chips; finished-bar density ~5.3 kcal/g with butter, ~5.0 kcal/g without (inferred build-up; Pete stated no butter). Generic PB bar entry 5.2 kcal/g. Direct FDC page reads 404'd (values via secondary mirrors citing FDC IDs).
- Measurement: strip (3 bars end to end) 583–600 px vs left plate edge 1,201 px = 10.5 in -> ~5.1 in end to end (~49% of the plate edge), ~1.7 in per bar; width ~1.6–1.7 in via local scales; footprint ~2.8 sq in; thickness central ~0.40 in (range 0.35–0.50); weight ~25–27 g; density 5.0 kcal/g governing.
- Final: QUESTION ONLY — nothing logged to MFP. Ruled ~130 cal per square (range ~100–170). Macros NOT established.
- Variance % (final - estimate)/estimate: (130-480)/480 = -72.9% — the quick estimate sized one bar as if it were the whole three-bar strip. Final vs Judge: no Judge.
- Confidence: MEDIUM. Precision tag: estimated.
- Day total: unchanged, 911 of 1,900, 989 remaining.
- Status: QUESTION ONLY — verdict reported to Pete Dec 8, 12:03 EST. No MFP logging (he asked what one would be, did not report eating one).
- Levers: weighed bar 33 g+ -> ~165+; under 22 g -> under ~110; ruler-measured 2x2x1/2-in bar -> ~220–230; Pete confirming butter used -> density ~5.3 kcal/g (+~8 cal at this weight). Open: weighed weight of one bar from this batch; ruler-measured thickness; batch proportions/pan size/yield (are the cuts equal thirds or uneven); PB and chocolate brands (PB spans 576–625/100 g by brand).
- NOTE (Dec 8): Pete's challenge ("Are they even 2x2? That can't be six inches if the whole plate edge to edge is 10.5") is confirmed — the row of three is ~5.1 in, not 6 in; ~1.7 in per bar, not 2 in. The Dec 7 bar (~230 at Pete-stated 2x2 in, ~1/2 in thick, ~44 g) is a LARGER bar than these photo squares, smaller in both footprint (~2.8 vs 4.0 sq in) and thickness (~0.40 vs 0.50 in). Dec 7 record stands at 230 (Pete-stated size, ground truth for that bar).

## Record #76 — Dec 8 dinner: chili bowl + cheddar/sour cream, tortilla chips, creamy slaw + 4 extra chips with slaw dip (photo)
- Quick estimate: ~830 (bowl ~510, chips ~150, slaw ~170), main chat.
- Council: Dimensions Estimator R1 ~855 -> R2 ~830 (medium-low); Portions Estimator R1 ~969 -> R2 ~930 (medium-low); Photo Comparator R1 ~940 -> R2 ~955 (medium). Judge attempt 1 DISCARDED (invented R1 centrals 890/905/880, dropped slaw to 115 with no seat support, claimed ~13 chips); Judge attempt 2 ruled the verdict. Research UNAVAILABLE — browser.search upstream 502 on all queries; seats cited only the brief.
- Published/third-party: brief-stated rates only (no fresh verification): cheddar 114/oz (FDC 173414); sour cream regular 60/2 Tbsp; tortilla chips FDC 173143, 141/oz; raw cabbage 25/100 g (FDC 169975); Hellmann's Real ~90/Tbsp, Light ~35/Tbsp; chili canned ~200-250/cup, homemade beef/bean ~250-350/cup; slaw full-fat mayo ~150-200/cup, yogurt ~100-130/cup. No saved chili/slaw entry.
- Verdict (Judge 2): bowl 470 (27P/32C/25F) — pre-trim central 510, trimmed -40 per Pete ("a little high but not much", bowl only); chips 190 (3P/26C/9F), ~8-9 large triangles ~1.35 oz; slaw 170 (2P/14C/12F), ~0.9 cup, mayo-heavy dressing. Meal ~830, range ~720-950, ~32P/72C/46F. Atwater exact.
- Second addition (Pete, after the verdict): 4 more chips + slaw as dip, ruled by arithmetic on the council rates (no new council): chips +85 (0.6 oz at 141/oz), slaw dip +47 (4 Tbsp ~ 0.25 cup at the ruled ~189/cup rate).
- Final logged: 961 (bowl 470 + chips 190 + slaw 170 + extra chips 84 + slaw dip 47). Extra chips logged 84, not 85: MFP prorates 190 x 0.6/1.35 = 84.4 and displays 84 — 1 cal, immaterial. Entries: bowl as new private custom food "Homemade - Chili with Cheddar and Sour Cream, 1 bowl" 470; chips as new private custom food "Generic - Tortilla Chips, 1.35 oz" 190 (verified Santitas entry would have given 189/8F — custom food used at exactly the ruled 190/9F); slaw as new private custom food "Generic - Creamy Coleslaw, 0.9 cup" 170; extra chips same chips custom food at 0.6 oz; slaw dip same slaw custom food at 0.25 serving.
- Variance % (final - estimate)/estimate: meal as estimated 830 vs 830 = 0.0%. With the post-verdict addition, dinner 961 vs 830 = +15.8% — the +131 is a separate addition Pete reported after the estimate, not estimate error. Final vs Judge: no separate Judge figure for the addition (ruled arithmetically).
- Confidence: MEDIUM. Precision tag: estimated.
- Day total: 1,872 of 1,900, 28 remaining.
- Status: LOGGED AND VERIFIED Dec 8, 18:18 EST (two readbacks): first readback dinner 830, day 1,741; second readback dinner 961, day 1,872. Breakfast 329, lunch 582 unchanged; snacks empty.
- Post-logging validation: VALUES STAND, no correction. Logged values match the ruling exactly. Judge 2's bowl anchor (quick estimate 510, not the seats' ~545-570 build-up) is a process note, not a correctable error: the 470 is defensible — the chili line alone ranges ~300-560 (1.2-1.6 cups at 250-350/cup, unverified) and Pete's own judgment says the bowl is below 510. Correcting upward on an unverified chili rate would contradict Pete's stated judgment. Meal total 830 sits at the low end of the seats' R2 range (830-955), not outside it.
- Levers: chili recipe/leanness or a weighed portion; chip count/weight (10+ large chips -> ~230+); slaw dressing confirmed light (~120-140) or full mayo (~190-200); whether Pete ate all chips/slaw; dip heaviness on the extra chips (4 Tbsp assumed; light ~25, heaped ~60).
