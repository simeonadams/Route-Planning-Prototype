# Trail catalogue: handover to the architect

22 December 2026. The prototype is finished and will not be developed further. This document says what the server version has to do, why, and what is still undecided.

**The product:** a private catalogue of one person's verdicts on local paths, shown on a map, so they can decide where to ride or run. The prototype settled how it should look and behave. It has no server, sign-in or real path data.

**Your main job:** real paths and access data for the whole area, shared storage for a laptop and a phone, and privacy.

| Read or open | For |
|---|---|
| [Live prototype](https://simeonadams.github.io/Route-Planning-Prototype/) | The agreed look and behaviour. Every path, source and verdict in it is invented |
| This document | Requirements, decisions with reasons, proposed data model, open questions |
| [DESIGN.md](DESIGN.md) | The full record: evidence, rejected options, change log |
| Burbage trial page | The same design on real paths, with contours. It is private, so ask the owner to share it |

Three labels are used throughout. **Decided** means the owner agreed it. **Proposed** is a recommendation that nobody has agreed or tested on real data. **Open** needs an answer.

## 1. What to build

### The user and the setting

- One user, the owner. Nothing in the brief asks for sharing or several accounts.
- Used at home after an outing or when planning one, on a laptop or a phone. It is not for use out on the hill, so offline use is not a requirement.
- The area runs roughly from Langsett to Bakewell and from Edale to central Sheffield. The prototype's box is 53.19 to 53.52 north and 1.92 to 1.43 west, about 33 by 37 km.
- Four activities: road, gravel, MTB and trail running.

### The question it answers

**Decided.** The user decides in this order, and the app answers in this order:

1. Can I ride, or run, there?
2. What terrain will I meet?
3. Is it too much for this bike, or for running?
4. What range of conditions does it see?
5. What might it be like today?

If the answer to 1 is no, the app stops after 2.

This order matters more than any other finding. An earlier version split access, surface and verdicts into separate map views. Each view was clear, but it was rejected because it broke one decision into three.

### What a user can do

All of this works in the prototype:

- **Browse** the map by activity, by expected conditions, and by verdict or surface.
- **Tap any path** for the five answers and who says so, even if it has never been rated.
- **Select a section** by tapping a start and an end. The app finds the route between them. Ends can be dragged, via points added, and freehand used where there is no path data.
- **Rate it** for each activity, with the date and conditions seen.
- **Add later assessments.** Old ones are kept.
- **Split a section** where the ground changes, and rate or correct each stretch.

### Not in the prototype, but needed

- **Contours on the basemap.** The owner noticed they were missing. The prototype's basemap is a rough schematic. The Burbage trial page has real ones, with a heavier line every 50 m, made from the open [Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) height data.
- **Overlapping sections show the most recent verdict.** Decided, but not built. The prototype shows whichever was drawn last.
- **An access override** for the owner, with a reason and date. Decided, but not built.
- **A check for changes** in the access sources. Decided, but not built.
- **Editing and deleting** sections and assessments. Only splits, joins and surface corrections can be undone today.
- **Backup and export.**

### Wanted later

Upload a GPX file for a planned route and see access, terrain, past verdicts and likely conditions along it. It should lead with how much of the route is unknown, so that a thinly covered route does not look safe. The flow and build order are in [DESIGN.md, section 7](DESIGN.md#7-future-feature-check-a-planned-route). It affects the data model now, because it needs a joined-up path network and direction of travel.

## 2. Decisions and why

### Map display

| Decision | Why | Tried or considered, and rejected |
|---|---|---|
| **Line and band.** A dashed line shows access. A wide coloured band behind it shows the verdict | Two kinds of mark can sit together without being confused. The line never changes with the weather | One coloured line doing both jobs: two meanings in one mark. Access with word labels: no sign of where a section ends. Three separate views: see above |
| **Long dashes** for bikes and feet, **short** for feet only, **dots** for not known | Reduces rights of way to what affects the choice, while staying close to Ordnance Survey habits | CyclOSM's dashes. They look like rights of way but show surface |
| **One line per path**, however many sources describe it | Several versions drawn on top of each other cannot be read | Showing each source as its own layer |
| **Closed paths fade** | They still help the user find their place | Hiding them |
| **Permissive paths are not marked** on the map | Permission counts as yes. The detail is one tap away. This depends on "who says so" being complete | A "P" marker |
| **One switch: bands show verdict or surface**, starting on verdict | The owner's idea. The access line stays on the map in both | Surface names written along the paths: clunky |
| **Verdicts show by colour alone** | Tried with nearly every path rated: the colours stay readable | Word labels and patterns: too much |
| **Hollow band** means worked out, not seen | A guess must not look like an observation | Thin lines and question marks, from an earlier version |
| **CyclOSM is not the basemap** | Its dashes mislead, and it arrives as pictures, so its paths cannot be corrected or removed | Fading it behind the app's lines |

**A known cost of colour alone:** someone who cannot tell the colours apart must tap a path to get its verdict. That was accepted for a private app and has not been tested. If it is ever shared, offer patterns as a setting.

### Access

| Decision | Why |
|---|---|
| **One resolved answer per path**, for bikes and for feet separately | A single legal label is not enough. The path below Burbage Rocks is a public footpath and a permissive bridleway, so other maps show it as closed to bikes when it is open |
| **Built from several sources, with an owner override** | No source is right everywhere. The owner sometimes knows better than all of them |
| **"Who says so" lists every source**, what it says, its date, and who a permission is for | "Permissive" alone does not say whether it means bikes or feet. Old evidence needs a visible date |
| **Unknown is never shown as yes** | Other maps draw both the same way, which is how people get caught out |
| **Permission counts the same as a right** | It has already been given and needs no asking. The only difference is that it can be withdrawn |
| **Changes are found by a check, and the owner accepts each one** | They are rare, and an answer should never change silently |

### Verdicts, conditions and sections

| Decision | Why |
|---|---|
| **Rate sections, not whole paths** | Named paths do not match the stretches people ride |
| **Six ratings:** good, OK, poor, walk, unfeasible, not assessed | Unfeasible is separate because it does not depend on the weather: a road bike on a black run |
| **Assessments are dated and only ever added** | The history explains the verdict |
| **Conditions never hide evidence** | An early filter hid every record that did not match. A path that was good when damp says a lot about how it will be when dry |
| **Lasting facts are kept apart from that day's conditions** | Rock stays and mud does not. Mixing them caused the filter problem |
| **A split is a mark on the section, not two sections** | Name, line and access stay whole, so access is not stored and checked twice |
| **Splits are dragged on the map** | A slider was tried and seemed to work backwards |

## 3. Data model (proposed)

This is a starting point. The prototype stores sections, stretches and assessments in roughly this shape. The access and override parts come from the design work and have never been built.

```mermaid
erDiagram
  PATH ||--o{ CLAIM : "described by"
  SOURCE ||--o{ CLAIM : makes
  PATH ||--o{ OVERRIDE : "corrected by"
  SECTION }o--o{ PATH : "runs along"
  SECTION ||--|{ STRETCH : "divided into"
  STRETCH ||--o{ ASSESSMENT : has
```

- **Path**: line, surface and other tags, the source's own id, and the date it was imported.
- **Source**: name, licence, the date of its data, and when it was last checked.
- **Claim**: what one source says about one path. Who it covers (bikes, feet), the answer, the basis (right or permission), a reference, and the date. A claim may cover only part of a path, and may need its own line for matching.
- **Override**: the owner's answer, reason and date. The claims underneath are kept.
- **Section**: name, its own copy of the line, whether it was routed or drawn freehand, and the paths it follows.
- **Stretch**: start and end as positions along the section's line, a surface correction if any, and lasting facts: ground, features, technical grade and direction. An unsplit section has one stretch.
- **Assessment**: date, conditions, a rating for each activity, what varied that day, notes, and an optional activity reference.

**Rules that must hold**

- A section keeps its own line. OpenStreetMap changes, and an update must never move or break a past assessment.
- Splitting copies the past assessments to both stretches, marked as carried over. Joining keeps both histories and drops exact duplicates. Surface and lasting facts come from the longer stretch.
- Undoing a split must never remove an assessment.
- A correction shows what it replaced: "Your correction. OpenStreetMap says gravel."
- "No access recorded" and "no path data here" are different answers.

**Direction** is a free-text note today. Route checking needs it structured, because a section can be good down and poor up.

## 4. Rules to carry over

### Working out access (proposed, not tested in code)

1. The owner's override wins.
2. A current closure comes next, for as long as it lasts.
3. Rights and permissions add together. A footpath record never cancels permission to cycle.
4. For permission, the landowner beats the council, then signs on the ground, then OpenStreetMap.
5. For legal rights, the council beats Ordnance Survey maps and OpenStreetMap.
6. No evidence means unknown.

The prototype does not run these rules. Its answers are invented and written in directly.

### Working out likely conditions (on trial, working in the prototype)

Dry, damp, wet and waterlogged form a scale. Frozen and snow stand outside it.

- A verdict in wetter ground sets a minimum for drier ground, and the reverse sets a maximum. Good when damp suggests at least good when dry. A good dry verdict says nothing useful about wet.
- Where the evidence is one step apart, show the worse, as worked out. Two or more steps apart is unknown, with the range in words.
- Frozen and snow are only reported as seen.
- Unfeasible holds in all conditions until a newer verdict replaces it.
- What was seen beats what was worked out, and newer beats older.
- One exception: sand and loose gravel can be worse when very dry, so nothing is assumed about them in the dry.

The code is the `est` function in `index.html`. Worked examples are in [DESIGN.md, section 5](DESIGN.md#5-rethinking-conditions). It has only been tried on invented data, so check it against real assessments before trusting it.

### Checking for changes (the need is decided, the method is proposed)

Keep a dated copy of what each source said. Compare every six months and on request. List only differences that would change an answer, and let the owner accept or reject each. Prompt a re-check of permissive routes about every two years, because permission can be withdrawn without any data changing. Temporary closures move faster and need their own check on the day.

## 5. What we learned about the real data

Checked on 22 December 2026, around Burbage and the Eastern Moors only.

| Source | Good for | Watch for |
|---|---|---|
| **OpenStreetMap** | The best starting point: path lines, surface, and often permission | Quality varies, and has not been checked beyond this area |
| **Sheffield council open data** | Legal rights, and it includes permissive routes | A working copy, not the legal definitive map. Last updated October 2024 |
| **Derbyshire council open data** | Legal rights | No permissive routes in the area checked. Lines arrived about 110 m out of place |
| **Barnsley** | Not checked | Its licence is not confirmed |
| **Landowner maps**, such as the Eastern Moors Partnership | The best authority on permission | Pictures or leaflets, entered by hand. That map is from January 2019, and copying its lines may breach copyright |

**Traps already found**

- **Derbyshire's offset.** The likely cause is a map projection step in the download service. Before correction only 11% of points matched OpenStreetMap; after, 81%. Nothing gave a warning. Check alignment on every import.
- **Matching by distance gives false conflicts.** All four near Burbage were a neighbouring or crossing path matched to the wrong record. Give each council record to the one line that fits it best.
- **A tag can outlive its evidence.** One path's bike tag still cites a 2015 survey that said the opposite. Check when a tag last changed.
- **File dates can lie.** The Eastern Moors map reports it was last modified in 1993. Compare the file itself.

**Scale:** the Burbage trial covers about 2.5 by 3.3 km and has 349 path pieces. At the same density the whole area would have around 50,000. That is a rough guide, and Burbage may be busier than most of it.

## 6. What the server must provide

**Requirements**

- **Privacy first.** Real assessments and GPX files show where and when someone goes out. Everything personal sits behind a sign-in.
- **A private repository for the real app.** This one is public. No real rides, GPX files or personal details may ever go in it.
- **The same data on laptop and phone.** The prototype saves in one browser only.
- **Backup and export**, in a form that can be used without the app.
- **Path data served by map area.** The prototype loads everything and scans every path on each tap, which works for its 29 paths and will not work for thousands.
- **A gap in the data never blocks a rating.** Freehand must always work.
- **A phone is a main screen**, not an afterthought. Nothing may depend on hover.

**Licences and credits to confirm**

- OpenStreetMap is under the ODbL, which has share-alike terms. Confirm what applies when its data is stored and combined with council records and private verdicts.
- Council data is under the Open Government Licence and needs its credit line.
- Check terms and cost for the basemap, and for CyclOSM's tile server if it stays as an option.
- Copying Ordnance Survey symbols exactly may raise licence questions. The prototype uses its own simplified dashes.

**Reuse from the prototype:** the behaviour, wording, colours, conditions rules and split rules. **Do not reuse** the code structure. It is one page with no build step, made to be thrown away.

## 7. Open questions

**For the architect**

1. Hosting, sign-in and database. Nothing has been chosen or assumed.
2. Which basemap has contours and place names but no paths, and what does it cost?
3. How are council records matched to OpenStreetMap lines, and how are matches kept when either changes?
4. How do sections stay linked to the network after an OpenStreetMap update?

**For the owner**

1. Should the map show open access land when the activity is running? Many of these moors can be walked or run on away from paths, but not cycled.
2. When sections overlap and expected conditions are chosen, should a newer worked-out verdict beat an older one that was seen in those conditions?
3. Are the access rules in section 4, and the six-month and two-year checks, about right?
4. Is dry, damp, wet and waterlogged more detail than people can judge reliably?
5. Should a split also be able to mark a change in access, such as a "Please Dismount" stretch?
6. Are uploaded planned routes kept, or thrown away after the check?

**Still to check on the ground or with others**

- The signs at each end of the 396 m path from Burbage Bridge into Longshaw. The owner accepts it as open to bikes by permission meanwhile.
- With the Eastern Moors Partnership, whether its 2019 map is still current.
- The rest of the list is in [DESIGN.md, section 5b](DESIGN.md#still-to-check).

## 8. Suggested build order (proposed)

1. **Real paths for one small area**, such as Burbage, with access from OpenStreetMap and both councils, and the contour basemap. This tests the riskiest part first: matching the sources.
2. **Sign-in, storage and backup**, then the prototype's features on top. Real verdicts can start going in here.
3. **Overrides**, and entering landowner permissions by hand.
4. **The whole area**, once matching is trusted.
5. **The change check.**
6. **Checking a planned route.**

## 9. How to tell it works

The first eight are the design's own tests, from section 5b. The rest protect the data.

1. The path below Burbage Rocks is one line, clearly open to bikes. One tap says it is by permission, and who says so.
2. Froggatt and Curbar Edges show as open to bikes.
3. Unknown never appears as yes.
4. Someone used to Ordnance Survey maps can read the lines without a key.
5. Changing from MTB to trail running opens up the footpaths.
6. "Allowed but too extreme" and "not allowed" look different at a glance.
7. It works on a phone. Colour-blind users can get every verdict by tapping.
8. One tap says where an answer came from.
9. A re-import of path data leaves every section and assessment as it was.
10. A rating added on the phone appears on the laptop.
11. An export can be restored to an empty system.

## 10. What has and hasn't been tested

**Tested by script in Chrome**, at laptop, tablet and phone sizes: selecting, rating, history, conditions, both band views, splitting, dragging, joining, undo, access answers, saved data from an earlier version, and blocked map tiles. The Burbage trial page was tested the same way for splitting, and with 189 invented verdicts for crowding.

**Not tested:** other browsers, screen readers, colour-blind users, measured text contrast, damaged saved data, the access rules, or any real assessments. The owner has approved dragging splits and the final look. No scripted test has run on a real phone.

**Not in this repository:** the Burbage map data, its import scripts, and the test scripts. They are on the owner's computer. The import scripts were written for one-off use, but show how the sources were matched, so ask for them.
