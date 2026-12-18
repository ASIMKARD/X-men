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

## Where it stands (18 Dec): stage 1 built, events in, its checks done; John's answers next

Stage 0 is complete: the branch `claude/x-men-code-1` holds the template, X-Men's own files and the rows, and its CI
passed every step at `bfff4ba` (35 minutes, under T-X7's 90-minute limit). Stage 1 is built:
- the bundles (`aa3cb9b`);
- every row's dates from the complete GCD fetch, with T-X8 copied in (`6adb389`);
- the volumes GCD's search missed, placed by hand (`c209ee3`);
- the 43 events, with the chapters X-Men lacked (this commit).

The stage's checks are done (Research-Repo, below): the change report, the CBRO cross-check, the extras list, the phone
page and the upgrade proof from `v1`. What's left are John's answers to their questions. Nothing goes live: the work
reaches `main` only through a pull request John merges.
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
- **The dates are complete, and every row is on GCD** (Research-Repo `dates.json`; `0da04d9`, then `0692ea0`):
  - **GCD (step 7):** run 3 got through every volume; nothing is left unfetched.
  - **What GCD's search missed, placed (step 8, Research-Repo `0692ea0`, `gcd-series.json`).** 34 volumes (461 rows) are placed
    by hand from GCD series searches, each cached:
    - **Other names:** Uncanny X-Men (1963) is GCD's The Uncanny X-Men (1981), and New X-Men is New X-Men (2001).
    - **Split volumes:** Cable / Deadpool and Cable & Deadpool; X-Men (1991) and X-Men (2004); the #900 and #1000
      one-shots.
    - **Annuals as their own series:** the 1995–2001 annuals (Uncanny X-Men '95 and so on).
    - **Legacy numbers:** the 2024 relaunches' "1 (701)" now reads as #1. That also corrects Deadpool (2024) #1–10 and
      Storm (2024) #1–5, which had been matched to the 2023 volumes and set aside.
    - All 3,649 rows now have a GCD record, and no earlier match was lost. 719 rows still carry Marvel Database's
      on-sale date alone, because GCD gives none.
  - **On sale, by the vote (answer 7):**
    - both sources agree 2,760;
    - they disagree and GCD is taken (a tie) 165;
    - GCD only 5;
    - Marvel Database only 719;
    - none 0.

    94 cover months differ from GCD's key date (Marvel Database's is kept, each listed).
  - **Set aside:** 2 GCD records that are another issue's (X-Men: Blue #13 and X-Men: Gold #13, key dates a year off),
    and Uncanny X-Men (2016) #19's GCD on-sale date (impossible).
  - **Worth a second look** (Research-Repo `date-checks.json`; nothing changed by it):
    - 22 on-sale dates four weeks or more apart. Most are the 1970s issues, where GCD's dates run about a month
      earlier; GCD's is used.
    - 20 cover months not one to four months after the on-sale date: Wolverine: The Origin #6, Uncanny X-Men Annual
      #3, and the late Astonishing X-Men issues.
    - They go into the change report.
  - **Against `aa3cb9b`:** every issue matches its row by old key, and no cover month, era or arc moved. 38 on-sale
    dates changed, and 87 issueIds took GCD's series name and first year: X-Force (2019) → `x-force-2020-*` (50),
    X-Men: Legacy (2012) (25), Deadly Genesis (6), The Search for Cyclops (4), X-Men: Alpha (1) and Age of Revelation
    Finale (1).
  - **Against `6adb389`:**
    - The same 3,750 rows in the same order: 0 positions moved, and no cover month, era or arc.
    - 54 on-sale dates moved, 32 of them three weeks earlier: Uncanny X-Men 1980–87 and Secret Wars (1984), where GCD
      is three weeks earlier and the tie goes to GCD.
    - 296 issueIds changed. `ident()` now takes GCD's name and year only where the whole volume is one GCD series of
      the same name:
      - Uncanny X-Men (1963) #142–544 → `uncanny-x-men-1981-*` (243), and its annuals (9);
      - Uncanny X-Men (2018) → `uncanny-x-men-2019-*` (19);
      - Cable & Deadpool #1–24 → `cable-and-deadpool-2004-*` (24), one identity for the volume;
      - Wolverine and the X-Men Annual #1 → `…-annual-2014`.
  - None of these ids were ever live: `main` is `v1`, and the old keys didn't change.
  - **Research-Repo `924d737`'s type fix:** X-Men (1991) #177–181's three arcs are MAIN, optional, no longer EVENT.
  - **5 rows are left out, each listed** in Research-Repo `stage1-build.json`:
    - the Twelve's preludes (John, 17 Dec: "Decide at the cross-check");
    - Phoenix #16 and #17 (no Marvel Database page);
    - New Mutants Summer Special #1 (cover "Summer 1990", and GCD's date is the year alone);
    - X-Men (1991) Annual 2001, which is the same book as New X-Men (2001) Annual 2001, a row already. X-Men (1991)
      became New X-Men with #114. GCD's "X-Men 2001" has the cover title "New X-Men Annual 2001", on sale 2001-08-15.
- **T-X8 is copied in** (template `f4d314b`; John, 17 Dec: "Approve, add to PR #25"): `tools/build.py`, the dataset
  schema, `50-events`, `9d-story-filters`, `BUILD-NOTES.md` and `events/README.md`.
- **The events (step 9, this commit; Research-Repo `scripts/events.py`, `events-draft.json`, `scripts/build_stage1.py`):**
  - **43 event files in `events/`**, and `dataset.json` `events` gives each one's era and arc. Age of Apocalypse and
    Secret Wars (2015) say `"alt": true` (T-X8).
  - **The chapters** come from Marvel Database: the issues whose page names the event, the event page's Part and
    TieIns lists, and X-Men's own rows in the event's arcs. There are 1,209; 693 are X-Men's rows.
  - **The 514 chapters X-Men lacked are built in** as rows, each with its dates, by the same vote, and its credits.
    They go in a "<event>: the tie-ins" arc, read in each event's order (T8). Two are left out: Thor #383, which can't
    read at its story time without Thor reading backwards, and Iron Man: House of M #2, which has no cover month.
  - **Role and relevance** (John, 17 and 18 Dec):
    - Essential holds the X-books (by the borderline answer), each event's own series and a crossover's numbered parts.
    - Other heroes' tie-ins are Complete only, as are Thor #373–374 and Uncanny Avengers (2023) #1–5 of X-Men's own
      rows.
    - Dark Web's Amazing Spider-Man #15–18 are Essential, as parts.
  - **The order:** each event's order is X-Men's own story order (v1 lists John's event rows in his reading order,
    Q21). A lacking chapter reads after the last chapter of its date or earlier.
  - **GCD:** the fetch for the chapters finished on 18 Dec. 13 more volumes are placed by hand, and 4 stay off GCD,
    each with its reason (Research-Repo `gcd-series.json`). The 516 chapters' on-sale dates: both sources agree 406;
    they disagree and GCD is taken 34; Marvel Database alone 76.
  - **The gap notes'** "reads above/below" is recomputed from the new order.
  - **Totals:** 4,264 rows (4,162 issues and 102 gap notes) in 370 arcs that hold rows. Essential shows 3,835 issues
    and Complete 4,162.
  - **One arc holds no row:** v1's "X-Men (1991) annuals" in the Morrison era. Its one row, X-Men (1991) Annual 2001,
    is left out as a duplicate. It goes with John's answer on that annual's marks; the List draws nothing for it.
- **7 rows are left out,** each listed with its reason: the 5 above, Thor #383 and Iron Man: House of M #2.
- **The stage's checks** (Research-Repo `sessions/2026-12-16-x-men-1/`, its README's step 10):
  - **The change report** (`change-report-stage1.md`). 1,759 of v1's 3,383 rows move:
    - 1,134 for their cited cover month;
    - 490 within their month;
    - 135 into the ALT era.

    1,788 of v1's rows have a new cover month.
  - **The cross-check** against Comic Book Reading Orders' X-Men page and 37 event pages (`crosscheck-stage1.md`).
    Every difference has its rule, or goes to John: 9 stories set earlier, and the Twelve's preludes. Comic Book Herald
    answers automated requests with 403, so it goes to John too.
  - **The extras list** (`extras-stage1.md`): 40 tie-ins from other lines that CBRO reads in X-Men's events, and Thor
    #383. None is added without John's OK.
  - **The phone page:** the artifact "X-Men stage 1 order", private to John.
  - **The upgrade proof from `v1`** (`proofs/upgrade-v1.txt`): 53 checks, 0 failed, in real Chromium with Pages'
    headers. v1's worker shows v1 once more after the deploy (cache-first); v3's takes over in 2.8 s, and the next open
    is v2 with every mark, the bundle, the bookmark, the review and the dark theme (Night). v1's keys are untouched.
- **The gates on this data** (this commit):
  - `build.py --check` fresh: v2, build `a46f89f865c0` (4,264 rows, 12 eras, 43 events).
  - The verify gate: 4,264 rows, 0 failures. 6 warnings: the five old era colours under 4.5:1, kept as John chose, and
    credits at 99.2%. The 33 issues without a writer are X-Men #67–93 and the two King-Size Specials (the 1970–75
    reprints), and X-Men '92 (2015) #1–4 (Marvel Database's pages carry no story credits).
  - Harness: 2,171 assertions, 0 failed, 44 suites.
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
  - CI on `aa3cb9b` (the bundles): every step passed (run 50043105210, 58 minutes, under the 90-minute limit).
  - CI on `6adb389` (the dates, T-X8): every step passed (run 50058072530, 46 minutes).
  - CI on `c209ee3` (every row on GCD): every step passed (run 50073808269, 41 minutes).
- **John's decisions:**
  - 16 Dec: T-X6 "Approve, add to PR #25"; era colours "Old colours exactly"; T-X7, CI's time limit, "90 minutes".
  - 17 Dec: the GCD fetch "Resume in 2-hour runs"; Endangered Species "Also add the 9 hosts now"; the open-ended
    bundle titles "The events' own issues"; the volumes "Iceman (2018) #1–5, Hellverine (2024) #1–4"; Age of X-Man
    "Main continuity"; the Twelve's preludes "Decide at the cross-check"; the emptied arcs' blurbs "First member arc";
    T-X8 "Approve, add to PR #25"; Essential view "X-books + crossover parts" (every X-book chapter, each event's own
    series and a crossover's numbered parts, so Guardians of the Galaxy #11–13 stay in the Trial of Jean Grey; other
    heroes' tie-ins Complete only).
  - 18 Dec: the borderline volumes "Marvel Database's 5, X-characters' books, Deadpool and team-ups"; Dark Web's
    Amazing Spider-Man #15–18 "Essential, as parts"; Uncanny Avengers (2023) "Complete only".

## Where the next step begins

**Stage 1, John's answers.** Nothing is half-made: the data, the events and the stage's checks are complete and
committed. The questions go to John as forms, with the phone page:
1. **Stories set earlier** (the cross-check): Death of X #1–4 and House of M: Avengers #1–5. Should they read at their
   story time, citing CBRO (T6 `place`), or by their cover month (Q20, as now)?
2. **The Twelve's preludes** (his answer of 17 Dec, "Decide at the cross-check"). CBRO lists 27 issues the v1 bundle
   row stood for, so the question is whether to build them in as that row's members.
3. **Comic Book Herald** answers automated requests with 403. How should the check against it go ahead?
4. **X-Men (1991) Annual 2001's marks:** carry them to New X-Men (2001) Annual 2001, or let them go? Its empty arc
   goes either way.
5. **The extras** (`extras-stage1.md`): the 40 tie-ins from other lines, and Thor #383.

Then:
- **The first file:** Research-Repo `scripts/build_stage1.py`, for any answer that changes the rows (a `place` for each
  story-time issue, the preludes as members), then the build and every gate here.
- **The first test:** `node test/run.js` and the verify gate on the new data.
- **After that:** the event files go to the template's `events/` by a pull request, the same bytes with their hashes
  checked, once John approves that exact change. Then the pull request that takes stage 1 to `main`, when John asks
  for it, with the after-merge check by hash.
