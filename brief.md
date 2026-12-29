# Operation Dust Veil — intelligence problem

2026-12-16 · Jon

## Situation

The enemy 14th Combined Arms Brigade (14 CA-BDE) defended the Calder Basin on 8 December and pulled back on 10 December. Your task force must judge whether it is rebuilding to attack, and with how much combat power.

The scenario is fictional. The enemy is organized and equipped along the lines of ATP 7-100.3, so you can look up every unit and vehicle role there. The ground in the frames is real terrain from a U.S. Army training area in the western United States, under invented names. The sheet in your data pack (`PACK.txt`) says which one.

**Enemy.** 14 CA-BDE fields three maneuver battalions and an artillery battalion:

- 1st Tank Battalion: three tank companies of ZTZ-96A tanks.
- 2nd and 3rd Mechanized Battalions: three mechanized companies each, on ZBD-04A infantry fighting vehicles.
- Artillery Battalion: three batteries of PLZ-07 self-propelled howitzers, each with ammunition trucks.

A tank or mechanized company has 10 combat vehicles: three platoons of 3 and the company commander's vehicle. A battery has 6 guns.

Each company and battery paints a four-digit number on its vehicle roofs: battalion, company, then the vehicle (01 is the company commander). Tank 1203 is the third vehicle of 2nd Company, 1st Tank Battalion.

**Friendly.** Task Force RIDGEBACK holds the south of the basin along Phase Line COPPER, the line of contact. Its drone flies imagery sweeps over the enemy side.

**Timeline.**

1. 8 December: 14 CA-BDE defends from battle positions north of Phase Line COPPER. The drone flies sweep 1 along the enemy defense.
2. Night of 8 to 9 December: coalition long-range fires strike 14 CA-BDE positions.
3. 9 December: no collection.
4. 10 December: 14 CA-BDE has pulled back about 17 km into assembly areas deeper in the basin. It retrograded north, outside the effective range of coalition cannon artillery, and nothing so far suggests it knows the drone has found it again. The drone flies sweep 2 over them.

## Your role

You are the task force S2, the intelligence officer. During planning the commander has set three priority intelligence requirements (PIR) and wants each answered with the evidence behind it:

1. PIR 1: What is 14 CA-BDE's composition after the strike? Update the running estimate of what it has left, its infantry above all.
2. PIR 2: How has 14 CA-BDE changed its disposition between 8 and 10 December?
3. PIR 3: Protection. What affected the survivability of 14 CA-BDE's infantry under the strike: spacing, digging in or depth? And which mechanized company should a second strike take first?

He then wants your judgment of what 14 CA-BDE will do next. Your briefing ends by naming the enemy course of action the evidence favors and saying how likely it is (see Courses of action below).

Your evidence is imperfect. The imagery cell's sighting table misses vehicles under camouflage nets, misreads worn roof numbers, undercounts soldiers on foot, and occasionally reports a bush. Treat it as you would real reporting: test it before you trust it. You can answer all three PIR from the two CSV files with a few cleaning rules. The frames are there to check a report you doubt, to recover what the table lost, and to show the commander what you mean.

## The collection

You have 24 drone frames, one enemy company or battery in each, the imagery cell's sighting table, and two situation templates from the S2 section. Sweep 1 (IMG-101 to IMG-112) was flown on 8 December and sweep 2 (IMG-201 to IMG-212) on 10 December. The times of each sweep, the local time and the grid zone printed on the frames are on the sheet in your data pack (`PACK.txt`).

**Map grid.** Positions are on the Calder grid: easting and northing in meters. Phase Line COPPER runs east to west along northing 40 000. Distance behind COPPER, in kilometers, is (northing − 40 000) / 1000.

**Imagery.** Each frame is an oblique drone photograph with an overview of the whole unit and, under it, a zoom chip of every position the table reports. Vehicles stand 100 to 250 m apart in a platoon on 8 December, so the overview is taken from up to a kilometer above and a vehicle is small in it. The overlay gives the frame number, date-time group, the grid of the frame center, drone altitude, look direction and a north arrow. The grid is written the way a military grid reference (MGRS) is, for example CTR 11S CB 31255 42723: 11S is the grid zone, CB is the 100 km square of the Calder grid, and the two groups of digits are center_e and center_n in frames.csv.

Each frame covers one named area of interest (NAI), the position of one company or battery, and the NAI has the frame's number: NAI 105 is the ground in IMG-105. Inside it the imagery cell has boxed each group of vehicles standing together and numbered the boxes, so NAI 105-2 is the second box in NAI 105. A box is the cell's own grouping and can hold a single vehicle. A letter beside each vehicle names its zoom chip, and the chip carries the same label, for example NAI 105-2 F. Where a company stands by platoons, each platoon has a box. A company scattered in a hide is boxed in threes, and a battery in two halves of three guns. The commander's vehicle, the support vehicles and the command post are boxed with the platoon they stand in, or apart.

Roof numbers can be read only in the zoom chips. On 8 December a dug-in vehicle sits in a shallow pit with a crescent berm around its front. In the sweep 2 frames of the six mechanized companies, the infantry squads are out of their vehicles and can be counted in the zoom chips. In every other frame the squads are mounted or the unit has none: a soldier or two on foot beside a vehicle there is its crew, the figures around a command post are its staff, and the table gives none of them a dismount count. In those frames each IFV's chip also comes as its own full-size image, for example IMG-201_zoom_A.jpg.

**frames.csv** — one row per frame.

| Column | Meaning |
| --- | --- |
| image_id | Frame number, e.g. IMG-104 |
| sweep | 1 (8 December) or 2 (10 December) |
| dtg | Date-time group the frame was taken, Zulu |
| center_e, center_n | Calder grid of the frame center, meters |
| alt_m | Drone height above the frame center, meters |
| look_deg | Compass direction the camera looked |

**sightings.csv** — one row per report by an imagery analyst.

| Column | Meaning |
| --- | --- |
| report_id | Report number |
| image_id | Frame the vehicle was seen in |
| nai | The box the report lies in, e.g. NAI 105-2, the second box in NAI 105. For a whole company or battery, group by image_id: each frame is one NAI |
| dtg | Date-time group of that frame |
| reported_type | ZTZ-96A, ZBD-04A, PLZ-07, SX2190, EQ2058, or UNKNOWN ARMOR |
| bumper_read | Roof number as read; blank when unreadable |
| grid_e, grid_n | Calder grid of the vehicle, meters |
| confidence | HIGH, MEDIUM or LOW, the analyst's own rating |
| dug_in | YES when the vehicle sits in a dug position behind a berm, NO otherwise |
| dismounts | Soldiers on foot counted beside a ZBD-04A, each assigned to the nearest IFV; sweep 2 only, blank otherwise |
| dismounts_qc | Quality control: a second analyst's careful recount of the same squad, done for about a third of the squads; blank otherwise. The squads were chosen by lining them up by first count and taking every third one from a random start, not because their counts looked wrong. |

Combat vehicles are the ZTZ-96A, ZBD-04A and PLZ-07. The SX2190 cargo truck and the EQ2058 light utility vehicle do not count toward a unit's strength. A ZBD-04A has a crew of 3 and carries an infantry squad of 7 dismounts ([source](https://www.weaponsystems.net/system/398-ZBD04A)).

## Courses of action

The S2 section has drawn a situation template for each day: sittemp_8dec.jpg and sittemp_10dec.jpg in the data pack. Each sheet shows 14 CA-BDE at that day's positions under two enemy courses of action, COA 1 and COA 2, with a task and purpose for the brigade and each battalion. The 8 December sheet is background. The 10 December sheet is the one you must judge.

Your conclusion names the course of action on the 10 December sheet that your evidence favors and attaches one of the likelihood terms below. These are the terms the intelligence community uses (Intelligence Community Directive 203).

| Term | Probability |
| --- | --- |
| Almost no chance | 1 to 5% |
| Very unlikely | 5 to 20% |
| Unlikely | 20 to 45% |
| Roughly even chance | 45 to 55% |
| Likely | 55 to 80% |
| Very likely | 80 to 95% |
| Almost certainly | 95 to 99% |

A p-value is not the probability that a course of action is true. For each of your results, ask what you would expect to see under COA 1 and under COA 2. A result that would look the same under both does not help you choose, however small its p-value. Say which of your results bear on the choice, pick the term they support, and say why you did not pick the term above it or the term below it.

## Task 1: build the picture

Before any test, turn the raw collection into two clean tables: one row per vehicle with its spacing, distance behind COPPER, dug-in status and dismounts, and one row per frame with its unit, formation, strength and support.

1. **Count by NAI.** Count the reports of combat vehicles in each box, UNKNOWN ARMOR included. A platoon has 3 combat vehicles, so expect 3 in a box. In a tank or mechanized company expect 4 where the commander (01) stands with a platoon and 1 where he stands apart. A battery's two boxes hold 3 guns each. On 8 December every platoon was whole. List the boxes that do not fit and say what could explain each one. Count again after step 2 and report what the cleaning settled.
2. **Clean the sighting table.** Find and fix the problems below. Rules applied to the table are enough, and a frame will settle any report you still doubt:
   - duplicate reports of one vehicle (same frame, a few meters apart);
   - roof numbers that do not fit the unit in that frame, which are usually misreads;
   - a roof number read on two vehicles in one frame: at least one is a misread;
   - UNKNOWN ARMOR reports: a netted vehicle counts, a bush does not;
   - vehicles you can see in a frame that no report mentions, if you check the frames;
   - dismount counts: soldiers lying down or in shadow are easy to miss, so the table undercounts. Measure by how much with the dismounts_qc sample, or recount each squad yourself in the zoom chips.
3. **Name each unit and its formation.** The first two digits of the roof numbers give the unit. Classify each frame's layout with the diagram below.
4. **Strength.** Count combat vehicles and support vehicles (trucks and EQ2058s) per frame. Compare each unit's combat-vehicle count on 8 and 10 December.
5. **Spacing.** For every combat vehicle, compute the distance to its nearest neighbor in the same frame and its own distance behind COPPER, from its northing. Keep one row per vehicle.
6. **Describe before you test.** Give the mean, standard deviation and range of strength and spacing for each day, and of dismounts per IFV on 10 December. Sketch the enemy deployment on each day from the frame centers.

![The five formations in the frames: battle position, firing line, coil, herringbone and hide](formations.svg)

On 8 December units face Phase Line COPPER in battle positions and firing lines. On 10 December they sit in coils, herringbones and hides.

## Task 2: what is 14 CA-BDE's composition? (one-sample test)

PIR 1 asks you to update the running estimate of 14 CA-BDE's composition. Your unit table from Task 1 gives the vehicles. They are only part of the answer: an IFV without its infantry squad cannot take or hold ground. A ZBD-04A carries 7 dismounts. The commander's planning line is 5 dismounts per vehicle, about 70% of a full squad. Below that line, a squad can no longer fight as a squad.

On 10 December the squads are out of their vehicles in the assembly areas, so the drone can count them. Use the cleaned dismount count of every ZBD-04A in the six mechanized companies' sweep 2 frames, one count per vehicle. Let μ be the mean number of dismounts per IFV.

```latex
H_0: \mu = 5 \qquad H_1: \mu < 5 \qquad t = \frac{\bar{x} - 5}{s / \sqrt{n}}
```

1. State why the alternative is one-sided here, and what a Type I error would cost the task force.
2. Plot the counts before you test. A count is a whole number from 0 to 7: describe the shape of the distribution.
3. Run the test at α = 0.05. Report n, the mean, standard deviation, t, degrees of freedom and p-value.
4. Give a 95% confidence interval for μ and turn it into combat power: about how many dismounted infantry does 14 CA-BDE have left across its IFVs?
5. Check the conditions. Single counts are not normal, so explain with the Central Limit Theorem and your sample size why the t procedure still works. Then show it: resample your counts with replacement 5,000 times, take the mean each time, and plot those means.
6. Squads in the same company went through the same strike. Why might their counts be more alike than counts from different companies, what would that do to your p-value, and do the six company means bear it out?
7. Run the same test on the raw, uncleaned counts, and again after correcting for missed soldiers with the dismounts_qc sample or your own recount. Which way do missed soldiers, duplicate reports and uncounted netted vehicles push the answer, and did cleaning change your conclusion?

## Task 3: has 14 CA-BDE changed its disposition? (two-sample test)

PIR 2 asks how 14 CA-BDE has changed its disposition. Your sketch from Task 1 shows where its units went, and this task measures what changed inside them. On 8 December 14 CA-BDE sat in battle positions, where vehicles stand far enough apart to cover a frontage and support each other by fire. A unit that leaves the defense for an assembly area parks closer, because fuel, ammunition and replacements have to reach every vehicle. Test whether the spacing inside 14 CA-BDE's units changed, and by how much. What the change says about what 14 CA-BDE will do next is a separate question, and you take it up in your conclusion.

Use the nearest-neighbor distance of every combat vehicle, one group from sweep 1 and one from sweep 2. Let μ be the mean distance from a combat vehicle to its nearest neighbor on each day.

```latex
H_0: \mu_{8\,Dec} = \mu_{10\,Dec} \qquad H_1: \mu_{8\,Dec} \neq \mu_{10\,Dec}
```

1. Plot the two groups side by side before you test. Do the shapes and spreads look similar?
2. Run a Welch two-sample t-test. Report both sample sizes and means, the difference with its 95% confidence interval, t, degrees of freedom and p.
3. Single distances need not be normal. Explain why the t procedure still works with samples this size.
4. Is a two-sided alternative right here? Argue for or against a one-sided test before you look at the data, not after.
5. Vehicles in one unit were placed by one commander, so they are not independent observations. As a check, average the distances within each unit and run a paired t-test on the 12 units' changes. Do the two tests agree, and which p-value would you brief?
6. Write two sentences for the commander that answer PIR 2: what changed, by how much, and what it suggests 14 CA-BDE is doing.

## Task 4: what affected the survivability of 14 CA-BDE's infantry? (multiple regression)

PIR 3 is a protection question: what affected the survivability of 14 CA-BDE's infantry under the strike? The strike did not hit every squad equally. On 10 December some IFVs still have six soldiers beside them and others have one or two. The commander wants to know why. The answer tells him where a second strike would do the most, and it tells our own companies what is worth the effort when they halt.

Three things about an IFV's position on 8 December, the evening before the strike, could have protected its squad:

- **spacing:** the distance to its nearest neighbor in meters. Fires aimed at one vehicle also reach the squad next to it.
- **dug_in:** whether it sat in a dug position behind a berm (YES or NO in the sighting table).
- **dist:** its distance behind COPPER in kilometers. Deeper positions are harder to find and to reach.

Follow each IFV from sweep 1 to sweep 2 by its roof number, so that one row holds the vehicle's position on 8 December and the dismounts counted beside it on 10 December. Let y be the dismounts, and code dug_in as 1 for YES and 0 for NO.

```latex
y_i = \beta_0 + \beta_1\,\text{spacing}_i + \beta_2\,\text{dug\_in}_i + \beta_3\,\text{dist}_i + \varepsilon_i
```

1. **Build the table.** How many IFVs can you follow across both sweeps, and what happened to the rest?
2. Plot y against each predictor, and fit each predictor alone. Which look useful on their own?
3. Fit the model. Interpret each coefficient with the other two held fixed, give its 95% confidence interval, and report R², adjusted R² and the overall F-test.
4. **The hidden predictor.** One predictor looks useless by itself and matters in the model. Find it, and explain what 14 CA-BDE's companies did that hides it. Plot the predictors against each other before you answer.
5. Check the residuals and the correlation among predictors (VIF). Is the model a fair summary?
6. **Predict.** Two IFVs sit 3 km behind COPPER: one dug in with its nearest neighbor 140 m away, one in the open with a neighbor 60 m away. Estimate the dismounts each squad keeps, with a 95% prediction interval. Then tell the commander in two sentences what protected 14 CA-BDE's infantry, and by how much.
7. **Which company first.** The commander can strike one mechanized company again. For each of the six, as it sits on 10 December, estimate how many dismounts a strike of the same weight would take. Use your model for what a squad keeps at each IFV's spacing and dug-in status, and the dismounts beside that IFV now. Hold dist at a value inside your data, and show why you cannot use the brigade's real depth. Rank the companies, say whether the first can be told from the second, and recommend one.

**Go further.** The seven steps above answer the question. If you want to take it further, choose one or two of these lines of inquiry and do them well. Do not attempt them all.

- **Does spreading out matter as much to a dug-in vehicle as to one in the open?** Let the spacing slope differ between the two, and decide whether the extra term is worth keeping.
- **Who is missing?** Your table holds only the squads whose IFV survived and could be followed. What do you know about the IFVs that are no longer there, and what does leaving them out do to your estimates?
- **The undercount.** The table misses soldiers. What does that do to each coefficient, and can the dismounts_qc sample or a recount put it right?
- **Squads in the same company.** Squads in a company share a commander and a strike, and dist varies little inside a company. Which of your three standard errors does that undermine?
- **A bounded response.** y can only be a whole number from 0 to 7. Where would a straight line give an impossible answer, and does that happen inside your data?

## Deliverable: the intelligence briefing

Hand in one presentation that synthesizes all four tasks for the commander: a Quarto document or slides (revealjs), or a slide deck. Every number must come from your R code; in Quarto, keep the code in the document itself.

Build it in this order, with at least one plot per task:

1. **Introduction.** The situation, the commander's three PIR, and the collection you worked from.
2. **Building the picture (Task 1).** The count by NAI, your cleaned unit table, a sketch of the deployment on each day, and a data-quality note: how many reports and dismount counts you corrected or removed.
3. **Composition (Task 2, PIR 1).** The plot of dismounts per IFV, the one-sample test against the 5-dismount line, the confidence interval and the infantry strength it implies; raw versus cleaned result.
4. **Disposition (Task 3, PIR 2).** The side-by-side plot of vehicle spacing, the Welch result with the unit-level paired check, and the change in meters.
5. **Survivability (Task 4, PIR 3).** Plots of dismounts against each predictor, the regression table with each coefficient and its interval, the predictor that shows only in the model, the two predictions, the company you would strike first, and the line of inquiry you chose to press.
6. **Key takeaways and conclusion.** Each of the three PIR answered in one sentence with its number and uncertainty. Then the course of action you judge 14 CA-BDE to be following, with its likelihood term, the results that bear on it and the ones that do not, and what it means for the task force.

| Part | Weight | What earns full marks |
| --- | --- | --- |
| Data cleaning | 20% | The count by NAI used to find problems; every correction traced to a report and the rule or frame behind it; raw and cleaned results compared |
| Task 2, one-sample | 20% | Right hypotheses and direction, conditions justified with the Central Limit Theorem, interval turned into combat power |
| Task 3, two-sample | 15% | Welch test on vehicles checked against the paired test on units, independence discussed, change stated in meters |
| Task 4, regression | 25% | Coefficients interpreted with the others held fixed, the hidden predictor explained, the model checked, predictions with their uncertainty, a defensible first target with dist held inside the data |
| Course of action | 10% | One course of action named with an ICD 203 term that the evidence supports; results that discriminate told apart from results that do not |
| Presentation for the commander | 10% | Intro frames the PIR; takeaways answer them with numbers and uncertainty; no unexplained jargon |
