# Trail catalogue: design record

This is for whoever builds the full version. It records what the prototype set out to test, what was decided and why, what worked, what didn't, and what is still open.

Each design point is marked:

- **Decided**: agreed by the owner, or in the original brief.
- **Proposed**: a recommendation nobody has agreed or tested yet.
- **On trial**: built into the prototype to be tried out, and not yet confirmed.
- **Open**: needs a decision.

Last updated 22 December 2026. The prototype is `index.html`, and all its path data is invented.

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
- **Decided: verdicts, rights of way and surface must be easy to tell apart.** The solution on trial is in section 5a.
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
- **CyclOSM competed with the app's lines.** It is now faded and less colourful.

### Not fixed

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

### On trial: one subject at a time

- The map shows **My sections**, **Rights of way** or **Surface**, chosen from the key or the Layers tab. The key lists only what is showing.
- Each view can therefore use strong, well-separated colours, and reuse them.
- **Rights of way carry their name on the line**: FP, BW, RB, BOAT. The colour is a help, not the only clue.
- **Surfaces also carry their name on the line**, such as Gravel or Grass, and are coloured in five groups: sealed, firm, loose, soft, rocky.
- **My sections can be outlined** in the other two views, so they can still be found and opened.
- **Not assessed is now a hollow line**, so it no longer looks like an ordinary path.

### Cost and open question

You can no longer see a verdict and its right of way at the same moment on the map. The footpath flag covers the case that matters most, and the section page shows both. If comparing them on the map turns out to matter, try a split view before putting the layers back together.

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
- **Rights of way**: check which councils cover the area, what they publish and under what licence. Published data can differ from the legal definitive map, so present it as guidance.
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
