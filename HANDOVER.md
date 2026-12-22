# Handover: where we stopped

22 December 2026. Read this first, then `DESIGN.md`. Section 5b covers the hardest problem and most of the recent work.

## Where things stand

- **The owner likes the overall concept** and feels it is getting close. A lot is still undecided.
- **The owner chose design A, line and band.** Closed paths fade, permissive routes are not marked as long as "who says so" is complete, and surface is a switch that starts off.
- **A second trial page is ready and not yet reviewed.** It tests crowding, and splitting a path where the ground changes.
- **The prototype (`index.html`) is unchanged.** It still has the three-view map that was rejected.

## Where to start next time

1. Ask the owner to try the line and band trial, then go through the questions below.
2. Record the answers in `DESIGN.md`.
3. With the owner's agreement, build the design into the prototype.

## Links

- [Line and band trial](https://claude.ai/artifact/Uf51LohMvDmqSPMvdJ8UvN): private, opens only for the owner. **Review this one.**
- [First mock-ups, A, B and C](https://claude.ai/artifact/AN8icvdXA3HkwX8cFSsDj6): private, opens only for the owner.
- [Live prototype](https://simeonadams.github.io/Route-Planning-Prototype/): public.
- [Prototype as a private page](https://claude.ai/artifact/WMziyzrNstXnv3kbM9neKj).

## The first mock-ups

A map of the real Burbage valley drawn three ways. The paths and access are real, and the verdicts are made up. Switch design, activity, and dry or wet ground, then tap a path. It answers the owner's five decisions in order, and stops after terrain if access is "no".

| Design | How it works | Main drawback |
|---|---|---|
| **A. Line and band** | The line shows access, with a coloured band behind it for the verdict | Could get crowded with lots of verdicts |
| **B. Coloured line** | Dashes show access, colour shows the verdict | One line carries two meanings |
| **C. Labels** | The map shows access only, with a small label per verdict | You can't see where a section ends until you tap it |

**Chosen by the owner:** A, because it is clean.

In all three, long dashes mean bikes and feet, short dashes mean feet only, and dots mean not known.

## What the cross-check found

- **Derbyshire's data has no permissive routes in this area.** It lists Froggatt and Curbar Edges as footpath, and mostly leaves out the concessionary routes on Big Moor and Flask Edge. That is probably why other maps get them wrong.
- **OpenStreetMap already has long stretches of them as permissive bridleway.** It looks like the best starting point, with the councils confirming legal rights and landowner maps confirming permission. This was compared by area, not route by route against the Eastern Moors Partnership's map.
- **Derbyshire's lines came through about 110 m out of place.** They were shifted to fit, so those matches are good but not exact.

## Questions for the owner

**About the line and band trial**

1. Does splitting work as you would expect? It stays one path, with a surface and verdict for each stretch.
2. For running, labels crowd the map. When zoomed out, should only the selected path and poor, walk and unfeasible verdicts be labelled?
3. Should the bands carry patterns, so colour is not the only signal? Try "Add patterns to the bands".
4. Is "who says so" complete enough?

**Wider**

5. Should the map show open access land when the activity is running?
6. Are the proposed rules for combining sources right? See "one answer, from many sources" in section 5b.
7. Is a six-monthly check for changes, plus a two-yearly re-check of permissive routes, about right?
8. Older open points are in `DESIGN.md`, sections 4, 5 and 7.

## Accepted, with a check to come: the path from Burbage Bridge into Longshaw

**Decided by the owner, 22 December 2026:** the Eastern Moors Partnership's permission is good enough. Treat the path as open to bikes by permission. The owner will check the signs on their next visit.

**Raised by the owner:** at the southern end of the Burbage path, across the road, a 396 m path runs into the Longshaw Estate towards Fox House. The mock-up marks it as permissive. Is that for feet or for bikes, and who says so?

**Answer from the evidence so far:** the permission is for **bikes and horses**. On foot it is a public footpath, so walkers and runners have a legal right and need no permission.

- **Derbyshire County Council** records it as a public **footpath**: Grindleford 52, route code `WD115/52/3`. It says nothing about bikes.
- **OpenStreetMap** ([way 4699259](https://www.openstreetmap.org/way/4699259)) has `designation=public_footpath`, `foot=designated`, `bicycle=permissive` and `horse=permissive`. **This is where the mock-up's "by permission" came from.**
- **The Eastern Moors Partnership map**, January 2019, shows a **concessionary bridleway** crossing the road at Burbage Bridge and running on to Longshaw Lodge, along this path. This was read by eye from the enlarged map. It is the strongest evidence for bikes.

**How far to trust the OpenStreetMap tag**

- In 2015 it said bikes were **not** allowed, citing a survey.
- In June 2019 it changed to permissive, citing "local knowledge".
- In April 2023 it was edited again in a [National Trust path project](https://wiki.openstreetmap.org/wiki/Organised_Editing/Activities/National_Trust_Paths), which kept the bike permission.
- It still carries `source:bicycle=survey`, but that note dates from the 2015 "no". **It does not support today's "permissive".**

**To check on the visit:** the signs at both ends, for bikes, horses and any "Please Dismount" notice. The partnership's map is nearly eight years old and permission can be withdrawn. Ask the owner what they found, and record it with the date.

**What it means for the design**

- "Permissive" on its own is ambiguous. The app must always say **who** the permission is for, such as "Bikes: by permission. On foot: public right."
- The first mock-up fell short here. The line and band trial now shows both answers and lists the partnership's map for this path.
- A source note can outlive the fact it supported. Check when a tag last changed, not just that it has a source.

## Files on the owner's computer only

The `local/` folder in this project is not on GitHub. It holds both mock-up pages (the trial is built from `a.src.html` by `build-a.mjs`), the map data and scripts behind it, and the prototype's test scripts. The scripts contain paths to a temporary folder that need updating before they run again. Everything needed to continue the discussion is in this file and `DESIGN.md`.
