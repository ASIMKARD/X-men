# X-Men — progress

The X-Men tracker, moving onto Pull-List-template v3 in place (John, 16 Dec 2026). The rules are `CLAUDE.md`; the
approved plan and John's answers are Research-Repo `sessions/2026-12-16-x-men-1/PLAN.md` (branch
`claude/x-men-code-1`). Session: X-Men Code #1 (16 Dec on), its log in Master-Repo `log/x-men-code-1.md`.

- **The rollback:** the tag `v1` on `663fe46`, the app before v3 (checked 16 Dec: `v1` = `main` = `663fe46`).
- **The template:** copied from template branch `claude/x-men-code-1-tx1-tx2` at `88bc428`. That is template `main`
  `6663787` plus T-X1 and T-X2 (`850742f`), T-X6 (`1aceb15`) and T-X7 (`88bc428`, CI's limit 90 minutes), all in
  template PR ASIMKARD/Pull-List-template#25, waiting for John's merge. Once John merges it, the merged commit is
  copied in and recorded here.

## Where it stands (16 Dec): stage 0, the branch on v3

Stage 0's branch, `claude/x-men-code-1`, holds the template, X-Men's own files, and stage 1's first build of the
rows. Nothing goes live: the work reaches `main` only through a pull request John merges, after stage 1's report.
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
  - **297 arcs, and 3,485 rows:** 3,383 issues and 102 gap notes.
    - 135 rows are ALT (Age of Apocalypse, Exiles).
    - 40 flashbacks are placed at their story time (T6 `place`, cited to `v1`).
    - 13 rows are `SPECIAL_NUMBERING`: the #-1s, the #0s, the point issues, and the #900 and #1000 one-shots.
- **This build is provisional.** Stage 1 finishes it:
  - **The on-sale dates.** GCD throttles its API: about 500 requests an hour, with waits of up to 40 minutes. The fetch
    stopped at the session's two-hour limit for a background run, with 117 of 241 volumes placed and 1,684 responses
    cached. This build used the 558 rows whose GCD issue was cached at the time. The rest carry Marvel Database's
    release date alone, each cited.
  - **Suite ids.** A volume GCD hasn't placed yet takes Marvel Database's name and first year. `uncanny-x-men-1970-…`
    becomes GCD's year once GCD has the series.
  - **15 rows are left out, each listed** in Research-Repo `stage1-build.json`: the 10 bundles and the Twelve
    preludes, to expand; Phoenix #16 and #17 (never published); X-Men (1991) Annual 2001 (no Marvel Database page; GCD
    to check); New Mutants Summer Special #1 (cover "Summer 1990").
  - **Not built yet:** the events, the gap notes' text, the CBH/CBRO cross-check, the extras list, the phone page and
    the change report.
- **The gates on this data:**
  - `build.py --check` fresh: v2, build `1dda53542271`.
  - The verify gate: 3,485 rows, 0 failures. 6 warnings: the five old era colours under 4.5:1, kept as John chose, and
    credits at 99.1%. The 29 rows without a writer are X-Men #67–93 and the two King-Size Specials, the 1970–75 reprints.
  - Harness: 2,100 assertions, 0 failed, 44 suites (the template's 2,101: on X-Men, 9i-pwa checks X-Men's own icons in one check where the template
    has two on its placeholder icons).
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
  - **CI:** at `f537f5c`, CI passed the build check, the verify gate and the harness, then was cancelled at the old
    25-minute limit partway through the layout suite, with nothing failed. Locally the layout suite takes about 40
    minutes on this data, 19 of them in 45-root. T-X7 raises the limit to 90 minutes.
- **John's decisions this step (16 Dec):**
  - T-X6: "Approve, add to PR #25".
  - Era colours: "Old colours exactly".
  - T-X7, CI's time limit: "90 minutes".

## Where the next step begins

**Stage 1, the GCD dates.** Nothing is half-made.
1. Run Research-Repo `scripts/gcd_dates.py` again (`python3 -I scripts/gcd_dates.py`, in the background). It reads
   its cache first, so it picks up where it stopped, and waits out GCD's throttle by itself. About 2,000 issues
   remain, roughly four or five hours at GCD's rate, so it may take more than one two-hour background run.
2. Run `scripts/gcd_dates.py` once more from the cache, then `scripts/dates.py`, then
   `XMEN_WORKBOOK=<the workbook> python3 -I scripts/build_stage1.py <this repo>`. The workbook is John's
   `Copy of xmen-reading-order-Final.xlsx`, from Research-Repo branch `claude/x-men-files-2026-12-16`,
   `sessions/2026-12-16-x-men-files/` (read only; its sha256 is in that folder's `SHA256SUMS`).
   - On this repo: delete `data.js` and `manifest.json`, then run `python3 tools/build.py` once, so the version stays
     v2.
   - Then the verify gate, `node test/run.js` and `npm run test:layout`.
3. Check what GCD can't place:
   - the Cable '99 and Deadpool/Death '98 annuals;
   - X-Men (1991) Annual 2001;
   - the cover months that differ (Avengers Annual #10, Deadpool (2015) #26).
4. Then the rest of stage 1, as `PLAN.md` lists it: the bundles, the events, the report, the cross-check, the extras,
   the phone page, and the upgrade proof from `v1`.
