# Trail catalogue: design record

This is for whoever builds the full version. It records what the prototype set out to test, what was decided and why, what worked, what didn't, and what is still open.

Each design point is marked:

- **Decided**: agreed by the owner, or in the original brief.
- **Proposed**: a recommendation nobody has agreed or tested yet.
- **On trial**: built into the prototype to be tried out, and not yet confirmed.
- **Rejected**: tried in the prototype and not accepted.
- **Open**: needs a decision.

Last updated 22 December 2026. The prototype is `index.html`, and all its path data is invented.

**Start with section 5b.** How to display access, terrain and verdicts together is the hardest open problem.

## 1. What the product is for

A private catalogue of the owner's own verdicts on specific sections of local paths, per activity, with dated history, over a map. The area runs roughly from Langsett to Bakewell and from Edale to central Sheffield. It is used at home after a ride or run, on a laptop or phone, not out on the hill.

The full version should answer three questions:

1. What did I think of this path, and when?
2. What will it probably be like in the conditions I expect?
3. What is on the route I am planning? (See section 7.)

The prototype answers the first, has a trial answer to the second, and does not attempt the third.

## 2. Decisions so far

- **Decided: rate sections, not whole paths.** A section is a line between two points on the network, with optional via points, or a freehand line.
- **Decided: assessments are dated and added to, never overwritten.** Adding one does not change the section's geometry.
- **Decided: verdicts are per activity.** Road, gravel, MTB and trail running. It began as bikes only; running was added on 22 December.
- **Decided: six ratings.** Good, OK, poor, walk, unfeasible, not assessed.
- **Decided: unfeasible is separate from walk and not assessed.** It means the activity cannot and should not be done there, such as a road bike on a trail-centre black run.
- **Decided: colour is never the only signal.** Every rating also has its own line pattern and a text label.
- **Decided: legal status is shown separately from the verdict.** A path can ride well and still carry no right to cycle.
- **Decided: footpath warnings depend on activity.** They apply to cycling, not running.
- **Decided: conditions must not hide evidence.** The filter was replaced by the model in section 5.
- **Decided: verdicts, rights of way and surface must be easy to tell apart.** The first solution, in section 5a, did not work. Section 5b sets out the problem again.
- **Decided: the user's order of decisions** is access, terrain, too extreme or not, range of conditions, then today's conditions. See section 5b.
- **Decided: rights of way follow OS conventions**, with one line per path however many sources there are.
- **Decided: layout.** Map with a side panel on a laptop; full-screen map with a bottom sheet on a phone. Nothing needs hover.

## 3. What worked

- Tap a start, tap an end, and let the app find the route between them. Dragging the ends and adding a via point were enough to correct it.
- Undo, and freehand as a way out when no path fits.
- Legal status as a proportional bar with lengths, shown before rating.
- Dated history with a "Shown on the map" marker, which explains why a line has its colour.
- Hiding other controls on a phone while selecting. The map needs all the space there.

## 4. What didn't work, and what changed

### Fixed in the prototype

- **A 25 m snap was too small to tap when zoomed out.** It is now 25 m or about 22 screen pixels, whichever is larger.
- **Overlays covered the map on small phones.** The activity selector, key and banner now hide while selecting, and taps pass through messages.
- **Opened sections could sit behind the banner.** The map now allows for the banner and key.
- **Early taps could miss**, because the opening view was animated. It now opens in position.
- **Back lost an unfinished assessment.** It is now kept.
- **Footpath flags appeared for every activity.** They no longer show for running.
- **The condition filter hid useful evidence.** The most important finding. See section 5.
- **The map key was unreadable.** Several verdicts, rights of way and surfaces were all dark or brown solid lines. See section 5a.
- **The "no path" message contradicted the map.** It now says the app has no data there. See section 6.
- **The rating form was long.** Lasting facts now sit in their own part, closed when adding to an existing section.
- **CyclOSM competed with the app's lines.** It is now faded and less colourful. This may have been the wrong fix, because the owner values its lines. See section 5b.

### Not fixed

- **The display layer does not work.** Splitting it into three views did not help. See section 5b.
- **Paths visible on the basemap may not exist to the app.** The message is better, but the cause remains. See section 6.
- **Overlapping sections blur together** on the main map: one line shows through the gaps in another. Opening a section fades the others, but the overview needs a rule, such as side-by-side lines or one merged verdict per stretch.
- **"Latest" can still mislead** when no expected conditions are chosen, because one frozen day replaces a good summer verdict. Consider asking for expected conditions first.
- **One rating covers a whole mixed section**, even where only part is rough or footpath. Offer to split where legal status or surface changes.
- **"No right of way recorded" is too broad.** It covers public roads, permissive paths and paths with no known access. Only "not in the app's data" has been separated so far.
- **There is no way to edit or delete** a section or assessment.

## 5. Rethinking conditions

### The problem

The first design treated conditions as a filter: choose "dry" and every damp, wet or frozen record disappeared. That threw away evidence. If a path was good when damp, that says a lot about how it will be when dry.

The cause was that the design mixed three things that behave differently:

- **What is always there**: surface, rocks, steps, steepness, unfeasibility.
- **What changes with the weather**: mud, standing water, ice, softness.
- **What the user wants to know**: what it will be like next time, which is a question about the future and not a search of past records.

### On trial: keep the observation, change the question

Assessments stay dated, with the conditions seen. The filter is replaced by one question, **"What conditions do you expect?"** Nothing is ever hidden. Each section shows the best available answer, and says how it was reached:

- **Seen**: assessed in those conditions.
- **Inferred**: worked out from other conditions, naming the source, such as "likely good, from damp in April 2026".
- **Unknown**: nothing useful either way. Say so, and show the nearest record.

### On trial: inference rules

Dry, damp, wet and waterlogged form a scale. Frozen and snow do not belong on it.

1. A verdict in wetter conditions sets a floor for drier ones. Good when damp suggests at least good when dry.
2. A verdict in drier conditions sets a ceiling for wetter ones. Poor when dry suggests no better than poor when wet.
3. A good dry verdict says little about wet. Show "unknown, was good when dry", never "good".
4. With evidence on both sides, show the range. One step apart, such as good to OK, counts as inferred and is drawn as the worse of the two. Two or more steps apart counts as unknown, with the range in words.
5. Frozen and snow are only ever reported as seen. They infer nothing about other conditions, and nothing infers them.
6. Unfeasible applies in all conditions until a newer verdict replaces it.
7. A direct observation beats an inference. Newer beats older.

Rule 1 has an exception: it is switched off for dry when the main ground is sand or loose gravel, which can be worse when very dry. Test all the rules against real assessments before trusting them.

### Worked examples, from the demo data for gravel

- **Weaver's Climb**: dry good, damp OK, waterlogged walk. Expecting wet gives "between OK and walk".
- **Mast track**: dry good, waterlogged walk. Expecting damp gives "between good and walk", which is honest but weak. It also flags the section as weather-sensitive.
- **Quarry line**: damp good, waterlogged OK, frozen good. Expecting dry gives "likely good". The frozen record plays no part.

### How it appears

- **Section page**: leads with every condition for the chosen activity, each marked as seen, worked out or unknown, with its source. Dated history sits below.
- **Map**: thick lines were seen, thin lines were worked out, and a hollow line with a question mark means assessed but unknown for these conditions. A plain hollow line means not assessed.
- **"Depends on the weather"** appears when dry-to-waterlogged verdicts differ by two steps or more. It is calculated, not typed in.
- **What's always there** (ground, features, grade, direction) belongs to the section. Each assessment records what varied that day, such as mud or ice.
- **Mud moved** from the ground list to "that day", because it comes and goes.
- **The age filter was removed.** Evidence over a year old says so, and is still used.

### Still to try

- Let age lower confidence. Mud verdicts date quickly; "steep and rocky" does not.
- A plain search of past records inside the history list, once there are enough to need it.

### Open

- Is technical grade one value, or one per activity? Proposed: keep one, defined as how rough the ground is.
- Are four steps from dry to waterlogged more than people can judge reliably? Try dry, damp, wet and waterlogged on real outings before fixing it.

## 5a. Separating verdicts, rights of way and surface

### The problem

All three were drawn at once as coloured, patterned lines. Together with six ratings that made 17 line styles, and "not assessed", BOAT, compacted and gravel ended up as similar dark or brown lines. Better shades would not have fixed it: nobody can reliably match that many styles to a key.

### Rejected: one subject at a time

Built on 22 December and not accepted by the owner the same day. It made each view readable, but it split up one decision, and its rights of way did not follow OS conventions. It is still in the prototype. Kept here so it is not tried again without a reason.

- The map shows **My sections**, **Rights of way** or **Surface**, chosen from the key or the Layers tab. The key lists only what is showing.
- Each view can therefore use strong, well-separated colours, and reuse them.
- **Rights of way carry their name on the line**: FP, BW, RB, BOAT. The colour is a help, not the only clue.
- **Surfaces also carry their name on the line**, such as Gravel or Grass, and are coloured in five groups: sealed, firm, loose, soft, rocky.
- **My sections can be outlined** in the other two views, so they can still be found and opened.
- **Not assessed is now a hollow line**, so it no longer looks like an ordinary path.

### Cost and open question

You can no longer see a verdict and its right of way at the same moment on the map. The footpath flag covers the case that matters most, and the section page shows both. If comparing them on the map turns out to matter, try a split view before putting the layers back together.

## 5b. The display problem: five decisions, many sources

**Status: open. This is the hardest problem in the project, and nothing here is decided except where marked.** The one-subject-at-a-time views in section 5a were tried and did not solve it.

### The challenge

**Decided: the user decides in this order.**

1. **Can I ride (or run) there?** Rights of way and permission.
2. **What terrain will I meet?**
3. **Is that terrain too extreme** for my choice of bike, or for running?
4. **What range of conditions** does this place see?
5. **What might it be like today?**

**Decided: rights of way should follow Ordnance Survey conventions**, because they are already familiar.

**Decided: there must not be several versions of a right of way drawn on top of each other**, even when several sources describe it.

What makes this hard:

- The five answers come from different sources, of different quality, which sometimes disagree.
- Each answer depends on the one before. If the answer to 1 is no, the rest hardly matter.
- Answers 1 and 2 exist for almost every path. Answers 3 to 5 exist mainly where the owner has been.
- Answer 1 is close to a fact. Answer 5 is a guess. They should not look equally certain.
- A map line can carry only two or three signals before it stops being readable. There are five answers, plus how sure we are.

Section 5a failed because it split the map by type of data. The user is not asking for a type of data. They are making one decision in five steps, and switching views breaks the chain.

### Finding 1: CyclOSM's dashes do not show rights of way

CyclOSM looks like an OS map, so its dashed lines are easily read as footpaths and bridleways. Its published style code shows they mean something else:

- **Dash pattern shows surface.** Near-continuous for smooth, longer dashes for rougher, short dashes for roughest. It is worked out from the OpenStreetMap smoothness, track grade and surface tags.
- **Colour shows cycle access**, from the OpenStreetMap `bicycle` tag. Blue is designated for cycling, dark green is the default, pale grey is not allowed.
- **Legal status is not used at all.** The `designation` tag, which records public footpath, bridleway or byway, appears nowhere in the style.
- **Paths tagged `path` with no cycling information are drawn in the same dark green** as those where cycling is permitted. "Unknown" looks like "yes".

So a bridleway and a permissive route can look identical, and the same bridleway changes pattern when its surface changes. CyclOSM is a good answer to a mixture of questions 1 and 2. It is not a rights of way map.

It still has real value. Around Burbage it fades the paths where cycling is not allowed and makes the permitted route stand out, which is what decision 1 needs. What it cannot say is why, or how sure it is.

It also arrives as pictures. Its path lines cannot be removed, restyled or corrected, so anything the app draws goes on top of them.

### Finding 2: Burbage, checked against the council's data

**The report:** the route from Upper Burbage down to near Fox House is a footpath on OS maps, but a byway with cycle access on Sheffield's definitive map.

**What Sheffield's open data shows** for the 2.8 km route on the east side of the valley, below Burbage Rocks:

- `SHE/15`, **footpath**, for the full length.
- `SHE/PERMBW/11`, **permissive bridleway**, on the same line for the full length. The two stay within 30 m of each other throughout.
- `SHE/51`, **byway open to all traffic**, is a separate piece of about 200 m at the Upper Burbage end.
- `SHE/24`, **byway open to all traffic**, is Houndkirk Road, which also comes down near Fox House.

**So cycle access is supported, but by permission and not as a byway**, if this is the route meant. The path along the valley floor (`SHE/18`) is recorded only as a footpath. The council says this data is a working copy and not the legal definitive map, so the definitive map itself still needs checking.

**OpenStreetMap largely agrees.** It tags parts of the route as `public_footpath;permissive_bridleway`, citing a sign at each end, and tags the short byway too. Not every piece is tagged the same way.

**The lesson:** this was not really a contradiction. The path is a public footpath **and** a permissive bridleway. A map that shows one status per line has to drop one of them, and OS and CyclOSM each lose something different.

### Finding 3: Eastern Moors

**The report:** a permissive bridleway provided by the Eastern Moors Partnership appears as a footpath on most maps.

- Ride Sheffield reported in 2014 that a bridleway along Froggatt and Curbar Edges was nearly complete, and describes others on Big Moor. Later forum posts call the Curbar to A625 route a permissive bridleway.
- No current official map or statement of the terms was found. The OpenStreetMap check for this area failed because the server was busy, so its tagging there is **not known**.
- Whether Derbyshire's data includes permissive routes has not been checked. Sheffield's does: 25 permissive bridleway and 19 permissive footpath records.

**The lesson:** permission comes from a landowner and can be withdrawn. It needs a source and a date, in a way a legal right does not.

### Sources, and what each is good for

- **Council definitive maps**: the legal record of public rights. They do not record permission.
- **Council open data**: a working copy of the above, usable by an app. Sheffield's is under the Open Government Licence and was last updated in October 2024. Derbyshire offers its whole network under the same licence. Barnsley's is listed by rowmaps.com, but its licence is not confirmed.
- **Landowners**, such as the Eastern Moors Partnership and National Trust: the authority on permissive routes. Often only a web page, leaflet or sign.
- **OS Explorer maps**: familiar, and show permissive routes, but can be out of date. A picture, under licence.
- **OpenStreetMap**: the best single source for path lines and surface, and can hold both legal status and permission. Quality varies. Around Burbage, of 280 path and track pieces, 247 have cycling access tagged, 229 surface, 105 legal designation, 44 smoothness and 9 an MTB grade. That is probably better than average.
- **Signs on the ground**: often the newest evidence, but not always official.
- **The owner's own knowledge**: matters most where the others are wrong, and exists nowhere else.

### Bringing sources together: options

This comes before drawing anything. The map needs one answer per path, however many sources there are.

- **A. Trust one source.** Simple and consistent. Wrong in both examples above, with no way to correct it.
- **B. Resolve to one answer, and keep the evidence.** Each path holds a list of claims: source, status, who may use it, date. Rules produce one answer for the map. Tapping shows the claims.
- **C. As B, and flag disagreements.** A small marker appears only where sources truly conflict.
- **D. As C, plus the owner's own correction**, with a reason and date, which wins on the map. The claims underneath are kept.

**Suggested: D.** It meets the "one line, not three" rule and handles both examples. Suggested rules to test:

1. Rights and permissions **add together**. Permission never cancels a right, and a footpath record does not cancel permission to cycle.
2. For legal rights, the council's record beats OpenStreetMap and OS.
3. For permission, the landowner beats the council's record, then signs, then OpenStreetMap.
4. A closure beats everything while it lasts.
5. No evidence means "unknown". It never means yes or no.

### Drawing it: options

**1. Keep CyclOSM and draw only what it gets wrong or lacks.**
Least work, and keeps a map the owner likes. But its dashes will go on being read as rights of way, and corrections would sit on top of a wrong line.

**2. A quiet basemap, with the app drawing every path in OS style.**
One line per path, showing the resolved answer. Solves the duplicate problem and Finding 1. Needs real path data for the whole area, and a basemap with contours and names but no paths. CyclOSM could remain as a separate choice for looking around.

**3. OS Explorer mapping as the basemap.**
The most familiar, with true OS symbols. But it carries the same out-of-date statuses that prompted this section, cannot be corrected except by drawing on top, and has licence and cost questions.

**4. Draw the answer, not the status.**
For the chosen activity, paths are simply yes, by permission, no or unknown, and "no" fades back. The fastest way through decision 1, but it loses the OS convention unless combined with option 2.

**5. Follow the decision order.**
The map answers 1 strongly and hints at 3. Selecting a path answers all five, in order, in one panel. Fits how the decision is made and keeps the map calm. The risk is needing a tap to learn about terrain, so scanning a whole area is slower.

**6. Start from a route.**
Draw or upload a route and get the five answers along its length (section 7). Strong for planning, no help for browsing.

### Suggested direction to test, not a decision

Combine 2, 4 and 5, with each decision given one place:

- **1. Can I ride there? The line itself**, in OS-style patterns, one line per path from the resolved answer. A path that is a footpath and a permissive bridleway is drawn as a permissive bridleway when cycling. Paths not open to the chosen activity fade.
- **2. Terrain: in words when a path is selected**, and perhaps on the map only when zoomed in.
- **3. Too extreme? A soft coloured band behind the line**, only where there is a verdict. The line stays readable as a right of way. Unfeasible needs a stronger mark.
- **4. Range of conditions: the condition list in the panel**, with at most one small "depends on the weather" mark on the map.
- **5. Today: a choice of expected conditions**, which changes the band and never the line. Anything worked out rather than seen looks less certain.

Why this might work: line and band are different kinds of mark, so they can sit together without two sets of dashes competing. Rights stay constant, while the band changes with activity and conditions.

Why it might not: bands may clutter dense areas such as Burbage, green OS lines may be hard to see on green ground, and hiding terrain behind a tap may put decision 2 too far away.

### What a good solution must do

Use these to judge any option:

1. Show the Burbage route as **one** line, and make clear within a few seconds that cycling is allowed and that it is by permission.
2. Show an Eastern Moors permissive bridleway correctly even where other maps show a footpath.
3. Never show "unknown" as "yes".
4. Let someone who knows OS maps read the lines without a key.
5. Change from MTB to trail running and have the footpaths open up.
6. Tell "allowed but too extreme" apart from "not allowed" at a glance.
7. Work on a phone, and for colour-blind users.
8. Say where an answer came from in one tap.

### Suggested next step

Do not add another layer to the prototype. Make two or three still pictures of the **same real place**, the Burbage valley, using real lines from Sheffield's open data and OpenStreetMap. Compare options 1, 2 and the suggested combination against the list above. It is a small, dense area with a footpath, a permissive bridleway, two byways and a known disagreement, so it will expose weak ideas quickly. Build only the one that survives.

### Questions for the owner

1. Is the Burbage route meant here the one below Burbage Rocks, or another? If another, where does it run?
2. When deciding whether to ride, does "by permission" count the same as a legal right, or should it look different?
3. When sources disagree and there is no way to check, should the map show the cautious answer, or "disputed"?
4. Is it more useful to see terrain on the map while browsing, or only for a selected path?
5. Should paths that are not open to the chosen activity fade, or disappear?
6. Is CyclOSM wanted for its paths, or for its contours and general look? That decides whether option 2 is a loss.

### Still to check

- Sheffield's definitive map itself, for the Burbage route.
- Current terms and map for the Eastern Moors permissive routes, from the partnership.
- Whether Derbyshire's and Barnsley's data include permissive routes, and Barnsley's licence.
- The exact OS 1:25,000 symbols for each type, from the official legend. Only "green dashes for footpath" was confirmed here. Also check whether copying the symbols raises licence issues.
- A basemap with contours but no paths, and its cost.
- How well OpenStreetMap is tagged away from well-mapped Burbage.

### Where this came from

Checked on 22 December 2026.

- CyclOSM style code: [roads.mss](https://github.com/cyclosm/cyclosm-cartocss-style/blob/master/roads.mss) and [views.sql](https://github.com/cyclosm/cyclosm-cartocss-style/blob/master/views.sql)
- [Sheffield public rights of way data](https://www.data.gov.uk/dataset/a527a1ea-438e-4287-9f8c-58fc3c60a35c/sheffield-public-rights-of-way) and the council's [rights of way page](https://sheffield.gov.uk/roads-pavements/prow)
- [Derbyshire rights of way downloads](https://www.derbyshire.gov.uk/leisure/countryside/access/rights-of-way/downloads) and [rowmaps datasets](https://rowmaps.com/datasets)
- OpenStreetMap data for the Burbage area, through the Overpass service, and the [UK access tagging guide](https://wiki.openstreetmap.org/wiki/UK_access_provisions)
- OS Maps [guide to public rights of way](https://osmaps.com/discover/guides/public-rights-of-way/)
- Ride Sheffield on the [Curbar and Froggatt bridleway](http://www.ridesheffield.org.uk/2014/02/curbarfroggatt-bridleway-nears-completion/) and the [Eastern Moors Partnership](https://ridesheffield.org.uk/project/eastern-moors-partnership/); forum thread on [Froggatt Edge](https://singletrackworld.com/forum/topic/froggat-edge/)

## 6. Why a visible path could not be assessed

**Reported:** adding an assessment to a path clearly visible on CyclOSM failed, because the app said there was no path.

**Cause: a prototype limitation.** CyclOSM arrives as pictures. The app cannot tell that a line in a picture is a path. Taps snap only to a separate network, which in the prototype is 29 invented lines around Edale and the Hope Valley. They do not match the real paths drawn beneath them.

**There was also a design fault, now fixed.** The message, "No path close enough there", contradicted what the user could see. It now says the app has no path data there, even if the basemap shows a path, and offers freehand. Paths that can be selected are also drawn darker while selecting.

Freehand works in the meantime. Where the app has no data, it now says it cannot tell the legal status, instead of implying there is no right of way.

**For the full version:**

- Load a real path network for the whole area, from OpenStreetMap, as data and not only as pictures.
- Take the network and the basemap from similar dates, or newly mapped paths will show the same fault.
- Highlight the path that would be selected before the user commits.
- Keep freehand for paths missing from the data, and never let a gap in the data block an assessment.
- Tell "no right of way recorded here" apart from "we have no data here".

## 7. Future feature: check a planned route

**Requested:** upload a GPX file for a planned route and get feedback on the conditions to expect and the terrain ahead.

### Proposed flow

1. Upload a GPX file and choose an activity and date.
2. Match the line to the path network, and show any parts that could not be matched.
3. Set the expected conditions, by hand at first and later suggested from recent weather.
4. Read the result as a summary, then as stretches in order along the route.

### What the result should contain

- **Coverage first**: how much of the route has a verdict seen, inferred or unknown. A route with 20% coverage must not look like a clean bill of health.
- **Things to act on**: unfeasible, walk and poor stretches, with distance from the start.
- **Terrain**: ground, features, technical grade, climbs and descents.
- **Legal status**: lengths by type, with footpath warnings when cycling.
- **Weather-sensitive stretches**, given the expected conditions.
- **Own notes** from past assessments, dated.
- **Source for each statement**: own assessment, OpenStreetMap tag or inference. These are not equally reliable.

### What it depends on

- The real network and rights of way (section 6).
- The condition model (section 5), once tested. Without it, most stretches would come back as unknown.
- Direction, since a section can be good down and poor up. Direction is only a free-text note today and would need to be structured.
- Height data, for climbs. Not every GPX file includes it.
- A weather source, if conditions are to be suggested. Rain over several previous days matters more than the forecast alone, and different ground dries at different speeds.

### Build it in this order

1. Match and report coverage, legal status and past verdicts, with conditions set by hand.
2. Add terrain from OpenStreetMap tags and height data.
3. Suggest conditions from recent weather, always editable.
4. After the outing, use the recorded track to prompt for assessments along the way. This may be the best way to fill the catalogue.

### Open

- Should the app suggest alternatives to bad stretches, or only report them?
- Are uploaded routes kept, or discarded after the check?

## 8. Notes for the full build

- **Privacy**: GPX files and real assessments reveal where and when someone goes out. This repository is public, so real data must never enter it; `.gitignore` blocks GPX, FIT and TCX files. Build the real app in a private repository, behind a sign-in.
- **Storage**: the prototype saves in one browser only. Laptop and phone need shared storage, plus backup and export.
- **Geometry**: store each section's own line as well as the network paths it was matched to. OpenStreetMap changes, and an assessment must not move or break when it does.
- **Rights of way**: Sheffield, Derbyshire and Barnsley cover the area, and section 5b lists what each publishes. Published data can differ from the legal definitive map, so present it as guidance.
- **Map tiles**: check the CyclOSM server's usage terms before relying on it, and keep a fallback basemap.
- **Hosting**: claude.ai artifacts block remote map tiles, so that copy uses a plain schematic map. GitHub Pages does not block them.
- **Attribution**: keep the OpenStreetMap, CyclOSM and Open Government Licence credits.
- **Code**: the prototype redraws whole panels and scans every path on each tap. That is fine for 29 paths and not for a real network. Reuse the ideas, not the code.

## 9. How it was tested, and what wasn't

All four workflows were run by script in Chrome at laptop and phone sizes, with tiles working and blocked. The artifact was also used by hand in Chrome. Hands-on use found faults the scripts missed, so do both.

Not tested: a real phone, screen readers, colour-blind simulation, measured text contrast, pinch-zoom while drawing, damaged saved data, or real path data.

## 10. Change log, 22 December 2026

- First version: select, rate, view and browse, on synthetic data.
- Tablet layout: stopped controls and messages overlapping.
- After hands-on use: fixed hidden start points, early taps and lost form entries, and faded other sections when one is open.
- Added trail running and the unfeasible rating, and made footpath warnings depend on activity.
- Design review: recorded the condition rethink, the missing-path report and route checking.
- Replaced the condition and age filters with expected conditions and inference, and split lasting facts from what varied that day.
- Split the map into three views with names written on the lines, and faded CyclOSM.
- Corrected the "no path" message and separated "no data" from "no right of way recorded".
- Display layer reviewed: the three views were rejected. Set out the problem again around the user's five decisions, checked CyclOSM's style code and Sheffield's data, and listed options. Nothing built.
