# Trail catalogue: design record

This is for whoever builds the full version. It records what the prototype set out to test, what was decided and why, what worked, what didn't, and what is still open.

Each design point is marked:

- **Decided**: agreed by the owner, or in the original brief.
- **Proposed**: a recommendation nobody has agreed or tested yet.
- **On trial**: built into the prototype to be tried out, and not yet confirmed.
- **Rejected**: tried in the prototype and not accepted.
- **Open**: needs a decision.

Last updated 22 December 2026. The prototype is `index.html`, and all its path data is invented.

**The prototype is finished, and no further development is planned on it.** Building the server version? Read [ARCHITECT.md](ARCHITECT.md) first. This file is the detailed record behind it.

**Start with section 5b.** It covers how access, terrain and verdicts are shown together. The chosen design, line and band, is now in the prototype.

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
- **Changed: verdicts show on the map by colour alone.** The original rule was that colour is never the only signal, with a pattern and label for every rating. The owner tried both and rejected them as too much. Worked-out verdicts still have a hollow band, and tapping a path gives the verdict in words.
- **Decided: legal status is shown separately from the verdict.** A path can ride well and still carry no right to cycle.
- **Decided: footpath warnings depend on activity.** They apply to cycling, not running.
- **Decided: conditions must not hide evidence.** The filter was replaced by the model in section 5.
- **Decided: verdicts, rights of way and surface must be easy to tell apart.** The first solution, in section 5a, did not work. Section 5b sets out the problem again.
- **Decided: the user's order of decisions** is access, terrain, too extreme or not, range of conditions, then today's conditions. See section 5b.
- **Decided: rights of way follow OS conventions**, with one line per path however many sources there are.
- **Decided: one access answer per path**, collated from several sources, which the owner can override. See section 5b.
- **Decided: permission counts as yes.** A permissive path can be used without asking. It differs from a right only in that it can be withdrawn.
- **Decided: there will be a process for spotting changes** in the sources, though they are rare.
- **Decided: CyclOSM can be replaced** by a cleaner basemap carrying the app's own access lines.
- **Decided: the map uses design A, line and band.** The line is access and the band behind it is the verdict. See section 5b.
- **Decided: paths closed to the chosen activity fade.** They do not disappear.
- **Decided: permissive routes carry no mark on the map**, as long as "who says so" is complete.
- **Decided: surface is off by default**, and written surface labels are rejected as clunky.
- **Decided: one switch for what the bands show**, verdict or surface, each with its own colours and key. The owner's idea. The surface groups are "good to start", so expect to adjust them.
- **Decided: a split is a mark, moved by dragging its marker on the map.** The slider was rejected. See section 5b.
- **Decided: where sections overlap, the most recent verdict shows.** For the full version.
- **Decided: the prototype is finished.** It stays as the reference for the server version.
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

### Fixed by line and band, 22 December 2026

- **Three separate views** are replaced by one map. See section 5b.
- **"No right of way recorded" was too broad.** Public roads, permission, not known and "no path data" are now told apart.
- **One rating for a mixed section.** It can be split, and each stretch rated.
- **A path with no section could not be opened.** Tapping it now answers access and terrain, and offers to rate it.

### Not fixed

- **Paths visible on the basemap may not exist to the app.** The message is better, but the cause remains. See section 6.
- **Overlapping sections hide each other.** Decided: the most recent verdict should show. Not built: the prototype shows whichever was drawn last.
- **"Latest" can still mislead** when no expected conditions are chosen, because one frozen day replaces a good summer verdict. Consider asking for expected conditions first.
- **The app does not offer to split** where access or surface changes. Splitting by hand works.
- **There is no way to edit or delete** a section or assessment.
- **The basemap has no contours.** Noticed by the owner. The Burbage trial page has them, and the full version needs them.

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
- **Map**: a solid band was seen, a hollow band was worked out, and a hollow grey band means assessed but not known for these conditions. No band means no verdict for the activity.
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

Built on 22 December and not accepted by the owner the same day. It made each view readable, but it split up one decision, and its rights of way did not follow OS conventions. It has been removed from the prototype. Kept here so it is not tried again without a reason.

- The map shows **My sections**, **Rights of way** or **Surface**, chosen from the key or the Layers tab. The key lists only what is showing.
- Each view can therefore use strong, well-separated colours, and reuse them.
- **Rights of way carry their name on the line**: FP, BW, RB, BOAT. The colour is a help, not the only clue.
- **Surfaces also carry their name on the line**, such as Gravel or Grass, and are coloured in five groups: sealed, firm, loose, soft, rocky.
- **My sections can be outlined** in the other two views, so they can still be found and opened.
- **Not assessed is now a hollow line**, so it no longer looks like an ordinary path.

### Cost and open question

You can no longer see a verdict and its right of way at the same moment on the map. The footpath flag covers the case that matters most, and the section page shows both. If comparing them on the map turns out to matter, try a split view before putting the layers back together.

## 5b. The display problem: five decisions, many sources

**Status: display decided and built into the prototype. How access is worked out is settled in outline.** The one-subject-at-a-time views in section 5a were tried and did not solve it.

### The challenge

**Decided: the user decides in this order.**

1. **Can I ride a bike there? Can I walk or run there?** The legal label matters less than the answer.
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
- **The owner's view:** it is frustrating that a map uses OS-style markings that cannot be relied on.
- **Paths tagged `path` with no cycling information are drawn in the same dark green** as those where cycling is permitted. "Unknown" looks like "yes".

So a bridleway and a permissive route can look identical, and the same bridleway changes pattern when its surface changes. CyclOSM is a good answer to a mixture of questions 1 and 2. It is not a rights of way map.

It still has real value. Around Burbage it fades the paths where cycling is not allowed and makes the permitted route stand out, which is what decision 1 needs. What it cannot say is why, or how sure it is.

It also arrives as pictures. Its path lines cannot be removed, restyled or corrected, so anything the app draws goes on top of them.

### Finding 2: Burbage, checked against the council's data

**The report:** the path below Burbage Rocks, from Upper Burbage to near Fox House, is a footpath on OS maps, where it is also marked as the Sheffield Country Walk. The owner knew it had cycle access.

**What Sheffield's open data shows** for this 2.8 km path:

- `SHE/15`, **footpath**, for the full length.
- `SHE/PERMBW/11`, **permissive bridleway**, on the same line for the full length. The two stay within 30 m of each other throughout.
- `SHE/51`, **byway open to all traffic**, is a separate piece of about 200 m at the Upper Burbage end.
- `SHE/24`, **byway open to all traffic**, is Houndkirk Road, which also comes down near Fox House.

**The Eastern Moors Partnership's own map agrees**, showing the same path as a concessionary bridleway for its full length.

**So the answer is yes, you can cycle it**, by permission. Whether part of it is a byway does not change that answer, and the owner has confirmed that the distinction is not important. The path past Higger Tor and Carl Wark (`SHE/18`) is recorded only as a footpath. The council says its data is a working copy and not the legal definitive map.

**OpenStreetMap largely agrees.** It tags parts of the route as `public_footpath;permissive_bridleway`, citing a sign at each end, and tags the short byway too. Not every piece is tagged the same way.

**The lesson:** this was not really a contradiction. The path is a public footpath **and** a permissive bridleway. A map that shows one status per line has to drop one of them, and OS and CyclOSM each lose something different.

### Finding 3: Eastern Moors

**The report:** permissive bridleways provided by the Eastern Moors Partnership appear as footpaths on most maps.

**Confirmed by the partnership.** Its bridleways page says it has opened a network of concessionary bridleways since 2011, on Big Moor, Totley Moss, Ramsley Moor and Burbage Moor. Its map shows four types: byway open to all traffic, concessionary bridleway, public bridleway and restricted byway. The concessionary routes include:

- the path below Burbage Rocks, continuing through Longshaw
- Froggatt Edge and Curbar Edge
- a north to south route across Big Moor
- a route from Totley Moor south along Flask Edge
- Ramsley Moor

Points to carry into the design:

- **The map is dated 25 January 2019**, nearly eight years ago. It is still the partnership's published map, so it is good evidence, but the date must be shown.
- **It has "Please Dismount" signs** in places. Short stretches can be walk-only for bikes within a route that is otherwise open.
- **It is a picture on Ordnance Survey mapping under Crown copyright.** Record the status against path lines from another source; do not trace its lines without checking the licence.

**The lesson:** a landowner's own map can be the best source for a whole area, and beats every general map. It covers moorland that council data describes poorly. The app needs a way to bring in local sources like this one, area by area.

### Finding 4: cross-checking both councils

Burbage falls mainly under Sheffield's definitive map and the Eastern Moors mainly under Derbyshire's. Both councils' open data was compared with OpenStreetMap on 22 December 2026.

- **Derbyshire's data has no permissive routes in this area.** It lists only footpaths, bridleways and restricted byways. Froggatt and Curbar Edges appear as **footpath**, and the concessionary routes on Big Moor and Flask Edge mostly do not appear at all. Sheffield's data does include permissive routes. This probably explains why the Eastern Moors routes are so often wrong elsewhere.
- **OpenStreetMap already has most of them.** Over 4 km of Froggatt and Curbar Edges is tagged as both public footpath and permissive bridleway. Big Moor, Flask Edge and Ramsley Moor have long stretches tagged as permissive bridleway. These were compared by area, not route by route against the partnership's map.
- **Derbyshire's lines came out about 110 m from OpenStreetMap's.** The likely cause is a map projection step in the council's download service. Moving them raised the match from 11% to 81% of points. Without that check, nearly every match would have failed without any warning.
- **Matching by distance gives false disagreements.** Four short paths near Burbage first looked like conflicts between sources. All four were a neighbouring or crossing path matched to the wrong record. Each council record should be given to the one line that fits it best.

**What this means:** OpenStreetMap is the best starting point here, the councils confirm legal rights, and landowner maps confirm permission.

### Sources, and what each is good for

- **Council definitive maps**: the legal record of public rights. They are not a record of permission.
- **Council open data**: a working copy of the above, usable by an app. Sheffield's is under the Open Government Licence and was last updated in October 2024. Derbyshire offers its whole network under the same licence, but without permissive routes in the area checked. Barnsley's is listed by rowmaps.com, but its licence is not confirmed.
- **Landowners**, such as the Eastern Moors Partnership and National Trust: the authority on permissive routes. Usually a web page, leaflet, picture or sign, so someone has to enter it by hand.
- **Open access land**: many of these moors can be walked or run on away from paths. That right is on foot and does not include cycling, so it affects only half of the answer. Whether national access land data can be used here needs checking.
- **OS Explorer maps**: familiar, and show permissive routes, but can be out of date. A picture, under licence.
- **OpenStreetMap**: the best single source for path lines and surface, and can hold both legal status and permission. Quality varies. Around Burbage, of 280 path and track pieces, 247 have cycling access tagged, 229 surface, 105 legal designation, 44 smoothness and 9 an MTB grade. That is probably better than average.
- **Signs on the ground**: often the newest evidence, but not always official.
- **The owner's own knowledge**: matters most where the others are wrong, and exists nowhere else.

### Decided: one answer, from many sources, with an override

Three simpler approaches were considered and set aside: trusting one source, which is wrong in both examples; resolving sources with no way to correct the result; and only flagging disagreements.

**What each path stores (proposed):**

- **Two answers**: can I cycle, and can I go on foot. Each is yes, no, dismount or unknown.
- **The basis for each**: public right, permission, open access land, or owner's override. Always say who a permission is for, because one path can be a public right on foot and permissive for bikes.
- **The claims behind it**: source, what it says, its date, and when it was last checked.
- **An override, if any**: the answer, the reason and the date. The claims underneath are kept.

The legal label (footpath, bridleway, byway) stays in the detail. It explains the answer but is not the answer.

**Rules for working it out (proposed, to test):**

1. The owner's override wins.
2. A current closure comes next, for as long as it lasts.
3. Rights and permissions add together. A footpath record never cancels permission to cycle.
4. For permission, the landowner beats the council, then signs, then OpenStreetMap.
5. For legal rights, the council beats OS maps and OpenStreetMap.
6. No evidence means unknown. It never means yes or no.

**Burbage under these rules:** cycle yes, by permission, from the partnership's map and Sheffield's data. Foot yes, by public right. One line on the map.

### Decided: check for changes. Proposed: how

Changes are rare, so the process should be quiet and never alter an answer by itself.

1. **Keep a dated copy** of what each source said, for paths in the area.
2. **Compare every six months**, and on request. Council data and OpenStreetMap can be compared automatically. For landowner pages, compare the file itself: the Eastern Moors map reports a "last modified" date of 1993, so that date cannot be trusted.
3. **List only differences that would change an answer**, such as cycle yes becoming no. Ignore redrawn lines and renumbering.
4. **The owner accepts or rejects each one.** Nothing changes on the map until then.
5. **Prompt for a re-check of permissive routes** after a set time, perhaps two years, because permission can be withdrawn without any data changing.
6. **Review overrides too.** If the sources come to agree with one, offer to retire it.
7. **Report it from the path.** "This was wrong on the ground" should create an override in one step.

Temporary closures, for fire risk, nesting birds or works, change much faster and need a separate check on the day.

### Drawing it: options

With the app drawing its own access lines and CyclOSM no longer needed, **option 2 is accepted as the base**. Options 1 and 3 are set aside. Options 4 to 6 can be combined with it.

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

- **1. Can I ride there? The line itself**, one per path, from the single answer. The OS convention can be reduced to what matters here:
  - **long dashes**: bikes and feet, whether bridleway, byway or permissive
  - **short dashes**: feet only
  - **a clearly different, faint line**: unknown

  Paths not open to the chosen activity fade. The basis, including "by permission", appears on tapping.
- **2. Terrain: in words when a path is selected**, and perhaps on the map only when zoomed in.
- **3. Too extreme? A soft coloured band behind the line**, only where there is a verdict. The line stays readable as a right of way. Unfeasible needs a stronger mark.
- **4. Range of conditions: the condition list in the panel**, with at most one small "depends on the weather" mark on the map.
- **5. Today: a choice of expected conditions**, which changes the band and never the line. Anything worked out rather than seen looks less certain.

Why this might work: line and band are different kinds of mark, so they can sit together without two sets of dashes competing. Rights stay constant, while the band changes with activity and conditions.

Why it might not: bands may clutter dense areas such as Burbage, green OS lines may be hard to see on green ground, and hiding terrain behind a tap may put decision 2 too far away.

### What a good solution must do

Use these to judge any option:

1. Show the path below Burbage Rocks as **one** line, clearly open to bikes within a few seconds. One tap says it is by permission, and who says so.
2. Show Froggatt and Curbar Edges as open to bikes, even though other maps show a footpath.
3. Never show "unknown" as "yes".
4. Let someone who knows OS maps read the lines without a key.
5. Change from MTB to trail running and have the footpaths open up.
6. Tell "allowed but too extreme" apart from "not allowed" at a glance.
7. Work on a phone, and for colour-blind users. The second half is now only met by tapping a path.
8. Say where an answer came from in one tap.

### On trial: three mock-ups of Burbage

A private page draws the real valley three ways, with real paths and access and made-up verdicts. It is separate from the prototype.

- **A. Line and band.** The line is access. A wide band behind it is the verdict.
- **B. Coloured line.** Dashes show access and colour shows the verdict, in one line.
- **C. Access with labels.** The map shows access only, with a small worded label for each verdict.

All three use long dashes for bikes and feet, short dashes for feet only, and dots for not known. A verdict worked out rather than seen says "Likely". Tapping a path answers the five decisions in order, and stops after terrain if access is "no". Switches on the page tried out surface, hiding closed paths and marking permissive routes.

First impressions, before the owner has tried it:

- **A** shows access and verdict together without either hiding the other, and is the one to beat.
- **B** is tidy, but one line carries two meanings.
- **C** is the calmest, but does not show where a section ends until it is tapped.
- Fading closed paths makes the few routes open to bikes stand out clearly. For running, nearly every path is open and the map gets busy.
- Only four sections have verdicts, so crowding has not really been tested.

**Outcome:** the owner chose A, because it is clean. B and C are set aside.

### On trial: crowding, and splitting a path

A second private page draws design A alone, with invented verdicts on up to nearly all paths. Counts are for the whole valley with "nearly all" chosen.

- **Bikes: no crowding.** Few paths are open to bikes, so there are 17 verdicts for gravel and 13 fit a label at the widest view.
- **Running: the bands hold up, but the labels do not.** There are 189 verdicts and 96 fit a label at the widest view. The labels take over the map and hide junctions. Zooming in helps.
- **Rejected by the owner: verdict labels**, at any zoom. They are far too much, and the colours work.
- **Rejected by the owner: patterns in the bands.**

Without labels, the running map stays readable with nearly every path rated.

**The cost:** someone who cannot tell the colours apart must tap a path to learn its verdict. Requirement 7 below asked for colour-blind users to be served, and this has not been tested. If the app is ever shared, offer patterns as a setting.

### Decided: bands show verdict or surface

Written surface labels felt clunky. The owner suggested switching the band between verdict and surface instead, and the trial page now does this.

- The band starts on verdict. The access line, the selected path and its five answers stay the same in both.
- OpenStreetMap's words are grouped into eight kinds: paved or cobbled, gravel or compacted, dirt, grass, rock, loose rock, mud, and "unpaved, no detail". A path with no surface recorded has no band.
- Only paths open to the chosen activity get a band.
- A corrected surface shows its corrected colour, not that it is a correction. That is in the panel.
- **Different from section 5a**, which was rejected for splitting one decision across three views. Here access never leaves the map. Verdict and surface still cannot be compared at a glance, so watch for that.

### Splitting a path

**Requested by the owner:** if a path is one line on the map but changes significantly part way, mark the change by hand or split it.

**Decided, and built into the prototype:** do both with one action. A split is a **mark on the path**, not a cut into separate paths.

- The path keeps one name, one access answer and one set of sources. The access line does not change.
- Each stretch between marks has its own surface and its own verdicts.
- A corrected surface is an override: it says "your correction" and still shows what OpenStreetMap says.
- Any number of splits, and changes can be undone.
- **Decided: drag the white circle on the map** to move a split. It slides along the path and cannot pass its neighbour. The first version used a slider, which seemed to work backwards: it moved the start of the stretch, so dragging right made the stretch smaller. Arrow keys also work.
- A new split lands where the path was last tapped, or in the middle.
- To remove a split, join the stretch to a neighbour, which is named by its length.
- After a split, both stretches start with the old verdict, labelled "carried over from before the split", until each is rated again.

Why not separate paths: access would have to be stored and checked twice, and the past verdicts would have to belong to one half or be copied.

**Limits and points to settle:**

- OpenStreetMap already breaks a path where its own tags change, so many changes need no mark.
- If **access** changes part way, such as a "Please Dismount" stretch, the same mark could carry an access override. Not built.
- Joining two stretches in the prototype keeps both histories. The surface and lasting facts come from the longer one.
- Marks must be stored as positions on the app's own copy of the line, so an OpenStreetMap edit cannot move them (section 8).

### How it is built into the prototype

- **Data is still invented.** The page is public, so it keeps the made-up paths. It gains made-up permissive paths, a path with unknown access, dated sources and one split section.
- **The plain basemap is now the default.** CyclOSM is a choice on the Map tab, and its tiles are not requested until it is chosen.
- **Sections are what gets split**, because the prototype rates sections rather than whole paths. Each stretch has its own surface, lasting facts and history.
- **Access is worked out along the line**, so one section can say "Yes for 1.33 km. Feet only for 510 m." A band is not drawn where the activity is not allowed.
- **A section wholly closed to the activity stops after terrain**, but its history stays visible.
- **Sections saved by earlier versions still open.**
- **Undo** covers splits, joins and surface corrections. Rating a stretch clears it, so undo can never remove an assessment.

### "Who says so" must be complete

This is the condition for not marking permissive routes on the map. Every path must show:

- the answer for bikes **and** for feet, whichever activity is chosen
- whether each is a right or a permission, and who gives it
- every source, what it says, and its date where there is one
- when OpenStreetMap is the only source for a permission, that it is the only one
- anything still to be checked, such as the signs on the path into Longshaw

**The owner is happy with this.** In the prototype every invented source has a date. On the Burbage trial page only the partnership's map does, so real council and OpenStreetMap dates are still to be collected.

### Answered by the owner, 22 December 2026

- **Which Burbage route?** The path below Burbage Rocks.
- **Does permission count the same as a right?** Yes. Permission has already been granted and needs no asking, but it can be revoked.
- **Which design?** A, line and band.
- **Fade or hide closed paths?** Fade.
- **Mark permissive routes on the map?** No, if "who says so" is complete.
- **Surface while browsing?** A switch, off by default.
- **Labels or patterns for verdicts?** Neither.
- **Is "who says so" complete enough?** Yes.
- **How should a split be moved?** By dragging it on the map.
- **Is CyclOSM needed?** No. Contours and general mapping are useful, but a cleaner basemap with the app's own access lines is fine.

### Questions still open

1. Should the map show open access land when the activity is running?

### Still to check

- **The 396 m path from Burbage Bridge into Longshaw.** It is a public footpath with permission for bikes and horses, according to OpenStreetMap and the partnership's 2019 map. The owner accepts this and will check the signs on their next visit. Evidence is in [HANDOVER.md](HANDOVER.md).
- With the partnership, whether its 2019 map is still current.
- Each concessionary route on the partnership's map against OpenStreetMap, one by one.
- What open data exists for access land, and its licence.
- Whether Barnsley's data includes permissive routes, and its licence.
- Why Derbyshire's lines are offset, and the exact correction.
- The exact OS 1:25,000 symbols for each type, from the official legend. Only "green dashes for footpath" was confirmed here. Also check whether copying the symbols raises licence issues.
- A basemap with contours but no paths, and its cost.
- How well OpenStreetMap is tagged beyond Burbage and the Eastern Moors.

### Where this came from

Checked on 22 December 2026.

- CyclOSM style code: [roads.mss](https://github.com/cyclosm/cyclosm-cartocss-style/blob/master/roads.mss) and [views.sql](https://github.com/cyclosm/cyclosm-cartocss-style/blob/master/views.sql)
- [Sheffield public rights of way data](https://www.data.gov.uk/dataset/a527a1ea-438e-4287-9f8c-58fc3c60a35c/sheffield-public-rights-of-way) and the council's [rights of way page](https://sheffield.gov.uk/roads-pavements/prow)
- [Derbyshire rights of way downloads](https://www.derbyshire.gov.uk/leisure/countryside/access/rights-of-way/downloads) and [rowmaps datasets](https://rowmaps.com/datasets)
- OpenStreetMap data for the Burbage area, through the Overpass service, and the [UK access tagging guide](https://wiki.openstreetmap.org/wiki/UK_access_provisions)
- OS Maps [guide to public rights of way](https://osmaps.com/discover/guides/public-rights-of-way/)
- Eastern Moors Partnership [bridleways page](https://www.visit-eastern-moors.org.uk/visit/explore-the-moor/bridleways/) and [map](https://www.visit-eastern-moors.org.uk/files/Bridleway%20colours%20hi%20res.pdf), supplied by the owner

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
- Access model agreed in outline: one answer per path for cycling and for foot, from several sources, with an override and a change check. Eastern Moors routes confirmed from the partnership's map. CyclOSM no longer required.
- Three display designs mocked up on the real Burbage valley. Both councils cross-checked against OpenStreetMap: Derbyshire's data has no permissive routes in this area.
- Session closed with the mock-ups not yet reviewed. Traced the source of the permissive path into Longshaw, and wrote HANDOVER.md for the next session.
- Owner accepted the Eastern Moors Partnership's permission for the path into Longshaw, with signs to be checked on site.
- Owner chose design A, with closed paths faded, no mark for permissive routes, and surface as a switch that starts off. Asked for a way to mark a change part way along a path.
- Built a second trial page: design A with up to 189 invented verdicts, a full "who says so", and splitting. Bands cope with crowding; labels do not when running. The prototype is still unchanged.
- Owner feedback on the trial page: verdict labels and band patterns removed, splits dragged on the map instead of by slider, "who says so" accepted. Surface labels replaced by a switch between verdict and surface bands, on trial.
- Owner confirmed dragging and the verdict or surface switch, and accepted the surface groups as a start. Line and band built into `index.html`, replacing the three views.
- Owner approved the built prototype, noting that contours are missing. Agreed that the most recent verdict wins where sections overlap. Development stopped, and ARCHITECT.md written to hand over to the server architect.
