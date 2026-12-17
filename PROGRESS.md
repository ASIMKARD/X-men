# X-Men — progress

The X-Men tracker, moving onto Pull-List-template v3 in place (John, 16 Dec 2026). The rules are `CLAUDE.md`; the
approved plan and John's answers are Research-Repo `sessions/2026-12-16-x-men-1/PLAN.md` (branch
`claude/x-men-code-1`). Session: X-Men Code #1 (16 Dec on), its log in Master-Repo `log/x-men-code-1.md`.

- **The rollback:** the tag `v1` on `663fe46`, the app before v3 (checked 16 Dec: `v1` = `main` = `663fe46`).
- **The template:** copied from template branch `claude/x-men-code-1-tx1-tx2` at `f4d314b`. That is template `main`
  `6663787` plus T-X1 and T-X2 (`850742f`), T-X6 (`1aceb15`), T-X7 (`88bc428`, CI's limit 90 minutes) and T-X8
  (`f4d314b`, an event's own rows follow its relevance, and ALT events; John, 17 Dec), all in
  template PR ASIMKARD/Pull-List-template#25, waiting for John's merge. Once John merges it, the merged commit is
  copied in and recorded here.

## Where it stands (17 Dec): stage 0 done; stage 1, every date cited, T-X8 in, the events next

Stage 0 is complete: the branch `claude/x-men-code-1` holds the template, X-Men's own files and the rows, and its CI
passed every step at `bfff4ba` (35 minutes, under T-X7's 90-minute limit). Stage 1 is under way: the bundles built in
(`aa3cb9b`), then every row's dates from the complete GCD fetch, with T-X8 copied in (this commit). Nothing goes live: the
work reaches `main` only through a pull request John merges, after stage 1's report.
- **The template's files,** as listed above. X-Men keeps its own `CLAUDE.md`, `README.md` and `PROGRESS.md`, and
  doesn't carry `FEATURE-INVENTORY.md` (the template keeps it).
- **The old app's files go:** `index.html` and `sw.js` are now the template's. The old app had no other files.
- **X-Men's icons,** byte for byte from the old manifest's images (the navy X):
  - `icons/icon-192.png` (sha256 `0e820d71…`), which is also the apple-touch icon;
  - `icons/icon-512.png` and `icons/icon-maskable.png` (both `5702e068…`).
- **`dataset.json` and `data/eras/`,** written by Research-Repo `sessions/2026-12-16-x-men-1/scripts/build_stage1.py`:
  - `franchise.key` is `x-men`;
  - the old keys are read through `storage.legacy` (`keymap-v1`, prefix `xmen_`, cache `pull-list-v2`);
  - `publicationEras` is on, with `versionStart: 2`, the skins Pull (the default), Paper, Newsprint and Night, and
    `deliverables.workbook: false`.
  - **12 eras.** The eleven are word for word, in their old colours exactly as v1 drew them; ALT is in X-Men's navy
    `#1C3A5E` (John, 16 Dec: "Old colours exactly").
  - **347 arcs, and 3,750 rows:** 3,648 issues and 102 gap notes.
    - **The ten bundle rows are expanded into 265 issues** (Research-Repo `bundles-draft.json`, with John's answers of
      17 Dec). Each carries its bundle's old key, so an old mark on a bundle lands on every issue in it (T-X1). Each
      has its own dates, credits and arc (Q26); 14 of the 58 new arcs fall back on the series' name, flagged. The 16
      Endangered Species hosts each carry a note naming their back-up part. Each emptied bundle arc's blurb heads its
      members' earliest arc, so all 297 blurbs are kept.
    - 153 rows are ALT: Age of Apocalypse, Exiles and the Secret Wars minis. Age of X-Man is main continuity (John).
    - 40 flashbacks are placed at their story time (T6 `place`, cited to `v1`).
    - 15 rows are `SPECIAL_NUMBERING`: the #-1s, the #0s, the point issues, and the #900 and #1000 one-shots.
- **The dates are complete** (Research-Repo `0da04d9`, `dates.json`):
  - **GCD:** run 3 got through every volume. No issue is left unfetched; what GCD can't place (461 rows in 34
    volumes it doesn't have, 409 rows with no on-sale date there, 85 issues missing from their series) carries Marvel
    Database's date alone, cited, and is checked in the next step.
  - **On sale, by the vote (answer 7):** both sources agree 2,455; they disagree and GCD is taken (a tie) 111; GCD only
    5; Marvel Database only 1,078; none 0. 72 cover months differ from GCD's key date (Marvel Database's kept, each
    listed).
  - **Set aside:** 17 GCD records that are another issue's (key date more than six months from Marvel Database's
    cover), and Uncanny X-Men (2016) #19's GCD on-sale date (impossible).
  - **Against `aa3cb9b`:** every issue matches its row by old key, and no cover month, era or arc moved.
    - 38 on-sale dates changed.
    - 87 issueIds follow GCD's series name and first year now that GCD's series matches. X-Force (2019) is
      `x-force-2020-*` (50), and so are X-Men: Legacy (2012) (25), Deadly Genesis (6), The Search for Cyclops (4),
      X-Men: Alpha (1) and Age of Revelation Finale (1). They were never live: `main` is `v1`, and the old keys didn't
      change.
  - **Research-Repo `924d737`'s type fix:** X-Men (1991) #177–181's three arcs are MAIN, optional, no longer EVENT.
  - **5 rows are left out, each listed** in Research-Repo `stage1-build.json`: the Twelve's preludes (John, 17 Dec:
    "Decide at the cross-check"); Phoenix #16 and #17 and X-Men (1991) Annual 2001 (no Marvel Database page); New
    Mutants Summer Special #1 (cover "Summer 1990").
- **T-X8 is copied in** (template `f4d314b`; John, 17 Dec: "Approve, add to PR #25"): `tools/build.py`, the dataset
  schema, `50-events`, `9d-story-filters`, `BUILD-NOTES.md` and `events/README.md`. X-Men has no event files yet, so
  its build is the same with or without it.
- **Not built yet:** the events, the gap notes' text, the CBH/CBRO cross-check, the extras list, the phone page and the
  change report.
- **The gates on this data:**
  - `build.py --check` fresh: v2, build `dd391de4415e`.
  - The verify gate: 3,750 rows, 0 failures. 6 warnings: the five old era colours under 4.5:1, kept as John chose, and
    credits at 99.1%. The 33 rows without a writer are X-Men #67–93 and the two King-Size Specials (the 1970–75
    reprints), and X-Men '92 (2015) #1–4 (Marvel Database's pages carry no story credits).
  - Harness: 2,128 assertions, 0 failed, 44 suites (the template's 2,129: on X-Men, 9i-pwa checks X-Men's own icons in
    one check where the template has two on its placeholder icons).
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
  - CI on `aa3cb9b` (the bundles): every step passed (run 50043105210, 58 minutes, under the 90-minute limit).
- **John's decisions:**
  - 16 Dec: T-X6 "Approve, add to PR #25"; era colours "Old colours exactly"; T-X7, CI's time limit, "90 minutes".
  - 17 Dec: the GCD fetch "Resume in 2-hour runs"; Endangered Species "Also add the 9 hosts now"; the open-ended
    bundle titles "The events' own issues"; the volumes "Iceman (2018) #1–5, Hellverine (2024) #1–4"; Age of X-Man
    "Main continuity"; the Twelve's preludes "Decide at the cross-check"; the emptied arcs' blurbs "First member arc";
    T-X8 "Approve, add to PR #25"; Essential view "X-books + crossover parts" (every X-book chapter, each event's own
    series and a crossover's numbered parts, so Guardians of the Galaxy #11–13 stay in the Trial of Jean Grey; other
    heroes' tie-ins Complete only).

## Where the next step begins

**Stage 1, the events.** Nothing is half-made: the dates are complete and T-X8 is in.
1. **Check what GCD can't place** (Research-Repo `dates.json` flags, `gcd-map.json` `unplaced`):
   - the Cable '99 and Deadpool/Death '98 annuals, and X-Men (1991) Annual 2001;
   - the 72 cover months that differ from GCD's;
   - the 17 GCD records set aside, and Uncanny X-Men (2016) #19's on-sale date.
2. **The event files.** The first file is a new Research-Repo script, `scripts/events.py`, built on
   `events-census.json`. For each of the 43 events (`scripts/events_census.py` maps X-Men's 72 EVENT arcs to them):
   - **The chapters:** the event's own collected edition in its reading order (its Marvel Database page's
     `ReprintOfN`, the omnibus where there is one), the issues whose page names the event in its Event field, and the
     event page's `PartN` fields. A chapter outside the collection reads by its on-sale date.
   - **Role and relevance** (John, 17 Dec: "X-books + crossover parts"): `core` for the event's own series and the
     crossover's numbered parts (`PartN`); `tie-in` for the rest. `relevant: ["x-men"]` for an X-book. An X-book is a
     volume X-Men carries outside its event arcs, or, for one it doesn't carry yet, an X-title by Q17's rule (Marvel
     Database plus Wikipedia's list of X-Men comics, borderline titles to John). Other heroes' tie-ins are Complete only
     (Q34): Thor #373–374, X-Men's own rows, through T-X8.
   - **Dates:** every chapter X-Men lacks needs its Marvel Database cover month and an on-sale date. GCD fetches those
     in the same two-hour runs (`gcd_dates.py` learns the event chapters).
   - **`dataset.json` `events`:** each event's era and arc. Age of Apocalypse and Secret Wars (2015) carry
     `"alt": true` (T-X8).
   - Then the gap notes are recomputed from the new order.
   - When the stage closes, the event files go to the template's `events/` by a pull request, the same bytes, hashes
     checked.
   - **The first test:** `50-events` and the verify gate on X-Men's data; `9d-story-filters` boots it.
3. Then the rest of stage 1, as `PLAN.md` lists it: the change report, the CBH/CBRO cross-check (with the Twelve's
   preludes), the extras list, the phone page, and the upgrade proof from `v1`.
