# X-Men — progress

The X-Men tracker, moving onto Pull-List-template v3 in place (John, 16 Dec 2026). The rules are `CLAUDE.md`; the
approved plan and John's answers are Research-Repo `sessions/2026-12-16-x-men-1/PLAN.md` (branch
`claude/x-men-code-1`). Session: X-Men Code #1 (16 Dec on), its log in Master-Repo `log/x-men-code-1.md`.

- **The rollback:** the tag `v1` on `663fe46`, the app before v3 (checked 16 Dec: `v1` = `main` = `663fe46`).
- **The template:** copied from template branch `claude/x-men-code-1-tx1-tx2` at `88bc428`. That is template `main`
  `6663787` plus T-X1 and T-X2 (`850742f`), T-X6 (`1aceb15`) and T-X7 (`88bc428`, CI's limit 90 minutes), all in
  template PR ASIMKARD/Pull-List-template#25, waiting for John's merge. Once John merges it, the merged commit is
  copied in and recorded here.

## Where it stands (17 Dec): stage 0 done; stage 1, the bundles built in

Stage 0 is complete: the branch `claude/x-men-code-1` holds the template, X-Men's own files and the rows, and its CI
passed every step at `bfff4ba` (35 minutes, under T-X7's 90-minute limit). Stage 1 is under way. Nothing goes live: the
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
- **This build is provisional.** Stage 1 finishes it:
  - **The on-sale dates.** GCD's fetch runs in two-hour runs (John, 17 Dec), each ending itself before the limit; run 2
    is under way. This build used the GCD records cached so far (2,090 rows with GCD's on-sale date); the rest carry
    Marvel Database's release date alone, each cited.
  - **GCD records set aside:** a record whose cover is more than six months from Marvel Database's is another issue (16
    rows: Deadpool (2024) #1–10, X-Force (2019) #1–2, Hellverine (2025) #1–4), and an on-sale date more than six months
    out isn't a vote (Uncanny X-Men (2016) #19). Each is listed. The next GCD run looks for the right series.
  - **Suite ids.** A volume GCD hasn't placed yet takes Marvel Database's name and first year.
  - **5 rows are left out, each listed** in Research-Repo `stage1-build.json`: the Twelve's preludes (John, 17 Dec:
    "Decide at the cross-check"); Phoenix #16 and #17 and X-Men (1991) Annual 2001 (no Marvel Database page); New
    Mutants Summer Special #1 (cover "Summer 1990").
  - **Not built yet:** the events, the gap notes' text, the CBH/CBRO cross-check, the extras list, the phone page and
    the change report.
- **The gates on this data:**
  - `build.py --check` fresh: v2, build `17b2fa289360`.
  - The verify gate: 3,750 rows, 0 failures. 6 warnings: the five old era colours under 4.5:1, kept as John chose, and
    credits at 99.1%. The 33 rows without a writer are X-Men #67–93 and the two King-Size Specials (the 1970–75
    reprints), and X-Men '92 (2015) #1–4 (Marvel Database's pages carry no story credits).
  - Harness: 2,100 assertions, 0 failed, 44 suites (the template's 2,101: on X-Men, 9i-pwa checks X-Men's own icons in
    one check where the template has two on its placeholder icons).
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
- **John's decisions:**
  - 16 Dec: T-X6 "Approve, add to PR #25"; era colours "Old colours exactly"; T-X7, CI's time limit, "90 minutes".
  - 17 Dec: the GCD fetch "Resume in 2-hour runs"; Endangered Species "Also add the 9 hosts now"; the open-ended
    bundle titles "The events' own issues"; the volumes "Iceman (2018) #1–5, Hellverine (2024) #1–4"; Age of X-Man
    "Main continuity"; the Twelve's preludes "Decide at the cross-check"; the emptied arcs' blurbs "First member arc".

## Where the next step begins

**Stage 1, the GCD dates, then the events.** Nothing is half-made.
1. Run Research-Repo `scripts/gcd_dates.py` in two-hour runs (`GCD_BUDGET_S=6600 python3 -I scripts/gcd_dates.py`,
   in the background with a two-hour limit). Each reads the cache first, waits out GCD's throttle, and exits with code
   3 at its own limit; the next run carries on. It also fetches every bundle candidate.
2. When a run gets through every volume, run `scripts/gcd_dates.py` once more from the cache (`GCD_OFFLINE=1`), then
   `scripts/dates.py`, then `XMEN_WORKBOOK=<the workbook> python3 -I scripts/build_stage1.py <this repo>`. The
   workbook is John's `Copy of xmen-reading-order-Final.xlsx`, from Research-Repo branch
   `claude/x-men-files-2026-12-16`, `sessions/2026-12-16-x-men-files/` (read only; its sha256 is in that folder's
   `SHA256SUMS`).
   - On this repo: delete `data.js` and `manifest.json`, then run `python3 tools/build.py` once, so the version stays
     v2.
   - Then the verify gate, `node test/run.js` and `npm run test:layout`.
3. Check what GCD can't place:
   - the Cable '99 and Deadpool/Death '98 annuals;
   - X-Men (1991) Annual 2001;
   - the cover months that differ (Avengers Annual #10, Deadpool (2015) #26, Wolverine: The Origin #6, New Mutants
     Annual #2);
   - the GCD records set aside (`dates.json` flags).
4. Then the rest of stage 1, as `PLAN.md` lists it: the events (A.X.E.'s and Dark Web's other heroes' chapters as
   Complete only), the report, the cross-check (with the Twelve's preludes), the extras, the phone page, and the
   upgrade proof from `v1`.
