# Tree Expansion: Millheim Family, Northampton County PA

Push every branch of the Millheim family tree as far back as possible using web research.

## Autoresearch Configuration

**Goal**: For every ancestor currently in `Family_Tree.md`, search for their parents, siblings, spouses' families, and any additional generations. Start with Gladys Millheim and Richard Millheim, then expand outward to Gilbert C. and Mae M. Millheim. Update the vault after each discovery. Keep iterating until no more ancestors can be found through free web sources.

**Metric**: Number of new ancestors/individuals added to Family_Tree.md

**Direction**: Maximize

**Verify**: Count the number of named individuals in Family_Tree.md before and after each iteration. Log the delta in Research_Log.md.

**Guard**:
- Do not fabricate ancestors. Every addition must cite a source.
- Do not trust user-contributed trees (Geni, Ancestry hints) without corroboration from at least one independent source.
- Do not modify existing dates or names during expansion; that is the cross-reference audit's job.
- Mark any unverified additions with `(unverified)` in the tree.
- Search both spellings: "Millheim" and "Millhiem." Use whichever the source uses, but note the discrepancy in Data Discrepancies.

**Iterations**: 8

**Protocol**:

1. **Baseline**: Read `Family_Tree.md` completely. Count every named individual. Record this as the baseline in `Research_Log.md`. Current baseline: 4 individuals (Gladys Millheim, Richard Millheim, Gilbert C. Millheim, Mae M. Millheim).

2. **Priority targets for first iteration** (in order):
   a. Gladys Millheim obituary (death approximately 2022, Northampton County PA) — most likely to yield: full name, birthdate, maiden name, children, and confirmation of family relationships
   b. Find a Grave: Northampton County PA, search "Millheim" and "Millhiem"
   c. Richard Millheim vital records or obituary
   d. Gilbert C. Millheim records (census, obituary, vital records)

3. **Search strategy per ancestor**:

   For Gladys Millheim:
   - `"Gladys Millheim" obituary Northampton Pennsylvania 2022`
   - `"Gladys Millhiem" obituary Pennsylvania 2022`
   - `site:findagrave.com "Gladys Millheim" Pennsylvania`
   - `site:findagrave.com "Gladys Millhiem" Pennsylvania`
   - `"Gladys Millheim" Nazareth Pennsylvania`
   - `"Gladys Millheim" Hecktown Pennsylvania`
   - Social Security Death Index: search SSDI on FamilySearch for "Gladys Millheim" Pennsylvania

   For Richard Millheim:
   - `"Richard Millheim" Northampton Pennsylvania obituary`
   - `site:findagrave.com "Richard Millheim" Pennsylvania`
   - `"Richard Millheim" Nazareth Pennsylvania`

   For Gilbert C. Millheim:
   - `"Gilbert Millheim" Nazareth Pennsylvania`
   - `"Gilbert C Millheim" obituary`
   - `site:findagrave.com "Gilbert Millheim" Nazareth Pennsylvania`
   - US Census 1940, 1950: search Ancestry or FamilySearch for Millheim household, Northampton County PA

   For Millheim family generally:
   - `site:wikitree.com "Millheim" "Northampton" Pennsylvania`
   - `site:geni.com "Millheim" Nazareth Pennsylvania`
   - `"Millheim" genealogy Northampton County Pennsylvania`

4. **Evaluate results**: For each search hit:
   - Does the person match on name, dates, AND location? All three must align.
   - Is the source a primary record (vital record, church register, newspaper) or secondary (user tree)?
   - If secondary, does at least one other independent source corroborate?
   - Note: Northampton County is in eastern Pennsylvania (Lehigh Valley). Do not confuse with Northampton County, Virginia or other locations.

5. **Update the vault**: For each confirmed new ancestor:
   - Add to `Family_Tree.md` in the correct position
   - Create a person file using the template at `templates/person.md`
   - Note the source in the person file's Document Sources section
   - If the obituary is found, extract: full name, birth date, birthplace, maiden name, surviving family members, burial location

6. **Log the search**: In `Research_Log.md`, record:
   - Date and search target
   - Queries used
   - Results (positive or negative)
   - New individuals added (if any)
   - What remains unresolved

7. **Update the count**: After each iteration, recount named individuals in Family_Tree.md. Report the delta.

8. **Repeat**: Move to the next set of expansion targets. After Gladys and Richard, focus on:
   - Gilbert C. and Mae M. Millheim's parents and siblings
   - Any children of Gladys and Richard (to confirm family structure)
   - Earlier Millheim generations in Northampton County

## Pennsylvania-Specific Tips

- Northampton County records are partially digitized on FamilySearch and Ancestry.
- The Lehigh Valley (which includes Northampton County) has strong German-heritage families. Millheim is a German-origin name.
- Local newspaper archives: The Morning Call (Allentown) and Express-Times (Easton) cover Northampton County. Many obituaries from the 2000s-2020s are online.
- Legacy.com aggregates obituaries from many PA newspapers.
- Pennsylvania death certificates from 1906 onward are available; recent deaths (post-2000) require next-of-kin access.
- FamilySearch has Northampton County church and vital records.
