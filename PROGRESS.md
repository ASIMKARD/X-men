# X-Men — progress

The X-Men tracker, moving onto Pull-List-template v3 in place (John, 16 Dec 2026). The rules are `CLAUDE.md`; the
approved plan and John's answers are Research-Repo `sessions/2026-12-16-x-men-1/PLAN.md` (branch
`claude/x-men-code-1`). Session: X-Men Code #1 (16 Dec on), its log in Master-Repo `log/x-men-code-1.md`.

- **The rollback:** the tag `v1` on `663fe46`, the app before v3 (checked 16 Dec: `v1` = `main` = `663fe46`).
- **The template:** template `main` at `0f85c77`. Its files are byte for byte the ones here; X-Men keeps its own
  `README.md`, and `index.html` carries the build's stamps.
  - **`e226290`:** John merged template PR ASIMKARD/Pull-List-template#25 at 12:51 UTC on 18 Dec: T-X1 and T-X2
    (`850742f`), T-X6 (`1aceb15`), T-X7 (`88bc428`, CI's limit 90 minutes), T-X8 (`f4d314b`, an event's own rows
    follow its relevance, and ALT events) and T-X9 (`a7f1337`, a row's own Complete only, and a row with two old keys).
  - **`0f85c77`:** John merged template PR ASIMKARD/Pull-List-template#26 at 06:39 UTC on 19 Dec: T-X10 (`fa6a12d`,
    the verify gate: one or two issues can't interleave).
  - **`3f871a2`** (template `main` on 21 Dec): template PRs #27 (X-Men's 43 event files in the template's `events/`,
    byte for byte) and #28 (the template's `CLAUDE.md`, "Working method": John's 20 Dec instruction). The only shared
    file that changed is `events/README.md`, copied here byte for byte in stage 3. The rest are X-Men's own copies
    (`CLAUDE.md`, `PROGRESS.md`) or already the same bytes (the 43 event files). Checked file by file on 21 Dec: every
    other difference from template `main` is X-Men's own (its data, icons, manifest, the build's stamps, its docs).
  - **`a455653`:** John merged template PR ASIMKARD/Pull-List-template#29 at 02:43 UTC on 26 Dec: T-X11 (`7e4d1fb`,
    the verify gate: a pair published apart isn't "shown as blocks"). Its two files, `tools/verify_gate.py` and
    `test/suites/23-verify-gate.test.js`, are copied here byte for byte.
  - **`49dc2f3`:** template PR ASIMKARD/Pull-List-template#31 (T-X12, CI's limit 180 minutes), merged 26 Dec;
    `.github/workflows/harness.yml` is the same bytes here.
  - **`c8cd615`:** template PR ASIMKARD/Pull-List-template#30 (every event file stage 4 changed, and Hellfire
    Gala in five), merged at 13:57 UTC on 26 Dec; its 57 event files are this repo's, byte for byte.
  - **`5e35bca`:** John merged template PR ASIMKARD/Pull-List-template#32 at 09:15 UTC on 27 Dec: T-X13 (`79f0500`,
    `a7d32ee`; S5-D5, John: "T-X13, era by era (Recommended)"). Its one shared file, `test/layout/45-root.test.js`, is
    copied here byte for byte (27 Dec).
  - **`8009795`, `6bfa553`:** John merged template PRs #33 (the event masters after stage 5) and #34 (after stage 6) at
    01:28 UTC on 28 Dec. Template `main`'s 57 event files equal this repo's `main` byte for byte (checked 28 Dec).
  - **`9abb6dd`:** template PR #35 (the event masters after stage 7), merged 14:49 UTC on 28 Dec.
  - **`30c31e4`, `fda0cd4`:** John merged template PRs #36 (T-X14: two volumes of one series that start in the same year
    take a letter after the year) and #37 (the event masters after stage 8) on 29 Dec. T-X14's five files and every
    event file equal this repo's `main` byte for byte (checked 29 Dec).

## Where it stands (2 Jan 2027): stage 14, the ALT era, built as v14

Stage 14 adds the ALT era's books (the plan's 795: Age of Apocalypse, Exiles, What If...?, X-Men 2099, Mutant X, X-Men
Forever, the First Class books, the Noir and MAX lines, other publishers' crossovers), on defaults asked together at the
end (John, 20 Dec). The research is Research-Repo `sessions/2026-12-16-x-men-1` ("Stage 14").
- **The era's issues:** 771 new ALT rows, the plan's 795 less the 21 stages 6-8 built at their dates (the Age of
  Apocalypse returns of 2005 and 2012, rule 3), the two moved to their dates and Spider-Man, Fire-Star and Iceman (1983),
  a giveaway with only a year on Marvel Database and GCD (Q19). X-Men of Apocalypse Alpha #1 (Age of Revelation) and
  Omega #1 (Shadows of Tomorrow) read at their dates with #1-4 (default S14-D1). Every ALT-era row is flagged ALT.
- **Dates:** GCD places 740 of the 771 (37 volumes found by hand, from any publisher); 6 volumes aren't on GCD and take
  Marvel Database's dates. What The--?! #25-26 take GCD's cover month (S4-D5, first used here). X-Men: Worst X-Man Ever
  #1-5 take GCD's cover months, April to August 2016 (default S14-D2, as John's 30 Dec cover fixes): Marvel Database
  reads March for #1-4, and on it the gate failed ("#2 after #3").
- **All New Exiles #∞:** the number rule can't spell ∞; the row has no number, its id ends `-infinity`.
- **Blurbs:** 104 of the 242 new arcs (the rest have no story synopsis on Marvel Database).
- **T-X17 (template PR ASIMKARD/Pull-List-template#43, not merged yet):** verify.py called What The--?! (1988) and Power
  Pack (1984) "blocked, not interleaved": #1-4 came out August to November 1988, Power Pack #42-44 (Inferno chapters)
  December 1988 to March 1989, no month shared. The gate now lists a "blocked" pair whose sides share no cover month in
  the window as a warning; one that shares a month still fails. Its three files (`tools/verify_gate.py`,
  `test/suites/23-verify-gate.test.js`, `BUILD-NOTES.md`) are copied here byte for byte from its branch (`d103194`).
- **The event masters (template PR ASIMKARD/Pull-List-template#44):** `age-of-apocalypse` and `secret-wars-2015` change
  in `seq` only.
- **The build** (`258c794ab750`, v14): 10,102 rows (10,000 checkable), 12 eras, 47 events, 2,232 creators. 773 added, none
  removed; 69 rows change `seq` only, and 6 a credit (Ethan Van Sciver's spelling follows most rows: capital V).
- **Gates:** `--check` fresh; harness 2229, 0 failed (+2, T-X17); verify gate passed, 0 failures, 33 warnings;
  layout suite 753, 0 failed (48 minutes); upgrade proof from v1 in Chromium, 53 checks, 0 failed
  (Research-Repo `proofs/upgrade-v1-stage14.json`).
- **Reports** (Research-Repo): `change-report-stage14.md`, `crosscheck-stage14.md` (CBRO; 5 pairs read the other way,
  each at its date, since the template refuses a place on an ALT row), `extras-stage14.md`, `stage14-questions.md`
  (S14-D1, S14-D2, T-X17), and the phone page `phone14/`.
- **Next:** the stage 14 form; CI; John merges template #43 and #44 and this stage's X-Men PR; then v14 live by hash, the
  tag, and stage 15 (Characters and Teams, and the Repeated events tag group).

## Stage 13 live as v13 (2 Jan 2027, 04:08 UTC)

X-Men #12 merged as `80aad8e` (2 Jan 02:40 UTC). Every live file by hash: 312 of 312 served files match (the two not
served are `.github/workflows/`); the page opens as v13, build `8927f5f0281a`; the tag `v13` is `80aad8e`, and `v1` is still
`663fe46` (Research-Repo `proofs/live-v13.json`, `proofs/live-v13-page.json`). John's S13-D2 (2 Jan): "Add it (Recommended)".

## Stage 13 (1 Jan 2027): stage 13, Shadows of Tomorrow, built as v13

Stage 13 adds Shadows of Tomorrow, the last era (cover months from March 2026), on defaults asked together at the end
(John, 20 Dec). The research is Research-Repo `sessions/2026-12-16-x-men-1` ("Stage 13").
- **The era's issues:** 160 to add. They are the plan's 154; Marvel Swimsuit Special: Brand New Beach Day #1 (Repeated
  events rule 3); and 5 the plan of 21 Dec found "not out" that came out on 23 and 30 Dec (Uncanny X-Men (2024) #40,
  X-Men (2024) #43, X-Orcists #2, Jean Grey #2, Wolverine: Paradise #3; default S13-D1, Q19).
- **Types:** 23 new volumes typed by X-Men's rules (one-character books SOLO, pairs MINI, several characters MINI, X-Force's
  own book SPIN-OFF); the seven carried runs keep their types.
- **Story time:** Captain Britain 50th Anniversary Special #1's first story is set in 1976, but it has two more, so it
  reads at its date (John, 31 Dec: an issue with one earlier story stays).
- **The first build** (`c9b37fae62ff`, v13): 9,326 rows (9,224 checkable), 12 eras, 47 events, 2,074 creators. 160 added, none
  removed, 48 moved by `seq` alone; 43 arcs added, 4 with a blurb. The order rule finds nothing 4+ sources agree on (no
  site has a guide to the era yet); the event files are unchanged; rule 3 adds the swimsuit special.
- **Gates** on that build, `c9b37fae62ff`: `--check` fresh; harness 2227, 0 failed; the verify gate passes (28 warnings: two more, the
  new Avengers guest issues too few to interleave, T-X10); the upgrade proof from v1 in Chromium, 53 checks, 0 failed;
  the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 41 minutes.
- **John's answer and additions (1 Jan 2027):**
  - S13-D1 "A".
  - Avengers (2023) #30 and #32 are added from the ideas list (the X-Men team guest-stars, as in #34), in the Age of
    Revelation, as guest stories (EVENT, Complete only); #29, #35 and #36 are skipped.
  - Comics Giveaway Day 2026: Armageddon/X-Men takes the Free Comic Book Day tag in stage 15. Its other Marvel giveaway
    books went through rule 3 (S7-D1; default S13-D2, kept 2 Jan), which adds Amazing Spider-Man/Queen in Black #1 (Jubilee).
- **Rebuilt as `8927f5f0281a`** (9,329 rows, 163 added): `--check` fresh; harness 2227, 0 failed; the verify gate passes
  (28 warnings); the upgrade proof 53/53; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 48 minutes.

## Stage 12 live as v12 (1 Jan 2027, 06:50 UTC)

Template #42 (T-X16) merged as `f0929d6` (31 Dec 13:05 UTC); X-Men #11 merged as `beacb8e` (1 Jan 06:40 UTC). Every live
file by hash: 312 of 312 served files match (the two not served are `.github/workflows/`); the page opens as v12, build
`d0ad5b446199`; the tag `v12` is `beacb8e`, and `v1` is still `663fe46` (Research-Repo `proofs/live-v12.json`,
`proofs/live-v12-page.json`). This repo's T-X16 files are template `main`'s.

## Stage 12 (31 Dec): stage 12, the Age of Revelation, built as v12 with John's past-set rows and the 1997 Flashback Month

**First in stage 12 (John, 31 Dec), before its new rows:** each at its story time by a cited place, flagged FB
(Research-Repo `story-time-31dec.json`; John's 29 Dec ruling).
- **From the past-set scan:**
  - New Mutants #81 reads after #44 (its note: "between New Mutants Vol 1 44 & New Mutants Vol 1 45").
  - Mystic Arcana: Magik #1 reads after New Mutants #34: "during" #32 (S10-D3), and #32-34 are one story (S11-D3).
  - Deadpool (2012) Annual #1 reads before Deadpool (2012) #1, its second part (default S12-D4).
  - Alpha Flight: In the Beginning #-1 reads before X-Men #1, after Wolverine #-1 (below).
  - John's other 9 stay at their dates.
- **The Flashback Month #-1 issues, by Marvel Database's appearance lists and notes and Crushing Krisis:**
  - **Before X-Men #1**, after Wolverine: The Origin: X-Men (1991) #-1, Uncanny X-Men #-1 (mostly set in the past:
    only its opening panel follows #345; default S12-D1), Wolverine #-1 ("a few years before the Age of Heroes"; default
    S12-D2) and Alpha Flight: In the Beginning #-1.
  - **Within the Silver and Bronze Ages:** Generation X #-1 before X-Men #28 (Banshee's previous appearance), X-Factor
    #-1 before X-Men #54 (Alex Summers's), and Excalibur #-1 and X-Force #-1 before Giant-Size X-Men #1 (Nightcrawler's
    and Thunderbird's).
  - **Cable #-1** before New Mutants #86 (Crushing Krisis, one source; default S12-D3).
  - **X-Man #-1**, an Age of Apocalypse prequel, reads in the ALT era, in its Age of Apocalypse arc, after X-Men
    Chronicles #2.
  - **Deadpool #-1 stays at its date:** no source ties it to an issue X-Men has.
  - New Mutants #81, Wolverine #-1 and Cable #-1 take their own arcs, as their runs now read apart (Q26).
- **T-X16, template PR #42 (opened for John's OK, under his 20 Dec rule):** New Mutants #81 before #45 broke the build's
  number check ("numbering goes backwards: New Mutants #45 shown after New Mutants #81"). In Story order a flashback is
  now checked against its series' other flashbacks, and every series with a flashback is checked whole in Publication
  order; T-X6's flashback series read out of order still fails. This repo carries the four changed files (`tools/build.py`,
  `tools/verify_gate.py`, `BUILD-NOTES.md`, `test/suites/23-verify-gate.test.js`), the same bytes as #42.
- **The Age of Revelation's own rows** (cover months October 2025 to February 2026): 37 issues added, 20 digital.
  - Types follow X-Men's likes. X-Men Infinity Comic is SPIN-OFF; Imperial War: Exiles EVENT; the two Deadpool/Batman
    one-shots MINI. X-Men of Apocalypse is MINI and reads in its publication era, as every later Age of Apocalypse book
    does. The Age of Revelation Infinity Comic is EVENT (default S12-D5). 36 Essential, 1 Complete only (The End 2099).
  - Emma Frost: The White Queen #3-5 and Wolverine and Kitty Pryde #5 continue their miniseries at story time.
  - Repeated events rule 3: 6 books checked, none to add. The order rule: no order 4+ sources agree on. The event files
    are unchanged.
  - The plan's 3 ideas (Avengers (2023) #29, #30, #32) wait for John.
- **The build** (`d0ad5b446199`, v12): 9,166 rows (9,064 checkable), 12 eras, 47 events, 2,061 creators; 138 placed rows.
- **Gates** on `d0ad5b446199`: `--check` fresh; harness 2227, 0 failed; the verify gate passes (26 warnings); the upgrade proof
  from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 47 minutes.
- **John's answers (31 Dec)** (Research-Repo `stage12-questions.md`): every default kept (S12-D1 to S12-D5), and T-X16
  approved: template PR #42 merges with this repo's stage 12 PR (#11).
- **Merge:** template PR #42 (T-X16) with this repo's stage 12 PR; this repo carries #42's four files.

## Stage 11 live as v11 (31 Dec, 04:55 UTC)

X-Men #10 merged (`69fa5bd`, 31 Dec 04:28 UTC). Every live file by hash: 312 of 312 served files match (the two not
served are `.github/workflows/`, as in v10); the page opens as v11, build `709249da1a76`; the tag `v11` is `69fa5bd`
(the version-tag workflow), and `v1` is still `663fe46` (Research-Repo `proofs/live-v11.json`, `proofs/live-v11-page.json`).

## Stage 11 (30 Dec): stage 11, From the Ashes, built as v11 with John's date fixes, new on-sale rule, answers and Rogue fix

**Stage 11 adds From the Ashes** (cover months August 2024 to September 2025), worked through on defaults and asked
together at the end (John, 20 Dec). The research, scripts and reports are Research-Repo `sessions/2026-12-16-x-men-1`
("Stage 11 begins" and "Stage 11").
- **John's dates first (30 Dec):** 18 on-sale dates now Marvel Database's (Deadpool & the Mercs for Money (2016A) #1-5,
  Monsters Unleashed (2017B) #1-5, Marvel's Voices: Legacy #1, Wolverine Annual (2019) #1, and six older rows) and three
  cover months GCD's (Wolverine: The Origin #5 and #6, Captain America Annual (1971) #4).
- **John's new on-sale rule:** where Marvel Database and GCD disagree, the date that falls 0-4 months before the cover
  month. It decides 22 of 556 disagreements; the 534 where both fit or neither does should go to Marvel.com, which
  refuses this session (403), so they keep GCD's date, as the old tie rule took it (default S11-D1). Every one of them
  names its reason in its citation.
- **The build** (`709249da1a76`, v11): 9,129 rows (9,027 checkable), 12 eras, 47 events, 2,056 creators.
  - 152 rows added: the plan's 151 and Marvel Swimsuit Special: Friends, Foes & Rivals (2025) by Repeated events rule 3.
  - 11 rows read at their story time, flagged FB: Wolverine and Kitty Pryde (after Kitty Pryde and Wolverine #6),
    Wolverine: Deep Cut (after Uncanny X-Men #246), Wolverine: Madripoor Knights #5 (after #4) and Emma Frost: The White
    Queen (after Uncanny X-Men #152, John's S11-D3 answer).
  - No row removed and no title changed. 11 live rows' "Enid Balam" reads "Enid Balám" (the accent rule, S7-D6).
- **The order rule:** 6 orders 4+ sources agree on, all X-Men's already.
- **Event files:** 17, by citation text and `seq`, one accent; master copy template PR #41 (S4-D15). Template PR #39
  is merged (`a1f2c37`): every event file matched this repo's `main` before this stage.
- **Gates** on `709249da1a76`: `--check` fresh; harness 2225, 0 failed; the verify gate passes (26 warnings); the upgrade
  proof from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 52 minutes.
- **John's answers (30 Dec)** (Research-Repo `stage11-questions.md`): S11-D1 "A" (the ties keep GCD until Marvel.com);
  S11-D2 "A" (Hellfire Vigil under the Hellfire Gala tag); S11-D3 changed: the White Queen reads after Uncanny X-Men #152,
  "so #151-152 is one story" (built first after #151). Template #41 is merged.
- **John's fix before the merge (30 Dec):** Rogue: The Savage Land (2025) #1-5, here since v1, now reads right after Uncanny
  X-Men #269, the issue its Marvel Database note says it "takes place during" (his 18 Dec rule and S10-D3). Its five rows
  sit in the Claremont era, flagged FB, and its arc moves with them; no id changes. The same check on every live row found
  13 more set in the past by their notes; none is moved, and they're listed for John (Research-Repo
  `past-set-scan-30dec.md`).

## Stage 10 live as v10 (30 Dec, 08:23 UTC)

**Stage 10 is merged and live as v10.** John merged X-Men PR #9 (https://github.com/ASIMKARD/X-men/pull/9) at 08:17 UTC on
30 Dec, as `531d986`, and template PR #40 (T-X15, `9c4a90d`). Template PR #39 (the stage 10 event masters) had a conflict
in `PROGRESS.md` once #40 was in; `main` is merged into it, both entries kept (`c74aea8`), and it waits for CI and John.
- The merge's tree is exactly that of `0cbed0c`, the PR's last commit (CI passed twice on it: harness 2225 and layout
  753, 0 failed).
- `version-tag.yml` tagged it `v10` (build `af19a28842e7`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v10.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files.
- In Chromium the live page opens as v10, build `af19a28842e7`; its worker controls the page, its only cache is
  `x-men-af19a28842e7`, and no script error is logged (`proofs/live-v10-page.json`).
- The branch `claude/x-men-code-1` restarted from `main` `531d986` for stage 11. Its first step is John's date fixes of
  30 Dec and his new rule for on-sale ties.

## Stage 10 (29 Dec): the Krakoa era, built as v10 with John's issue audit, his answers and T-X15; merged as v10

**Stage 10 adds the Krakoa era** (cover months October 2019 to July 2024), worked through on defaults and asked together
at the end (John, 20 Dec). The research, scripts and reports are Research-Repo `sessions/2026-12-16-x-men-1` ("Stage 10").
- **The build** (`af19a28842e7`, v10): 8,977 rows (8,875 checkable), 12 eras, 47 events, 2,028 creators.
  - 499 rows added: the plan's 456 less Giant-Size X-Men: Tribute to Wein & Cockrum (a retelling, S10-D5), 43 by
    Repeated events rule 3 (30 of them Marvel's Voices Infinity Comic issues), and X-Corp #3, an event chapter that
    joins its run (S4-D7). X-Men Unlimited Infinity Comic's 142 issues are among them.
  - 485 rows already here change by `seq` alone. No live id is lost but the one retired below, and no live title changes.
  - Two lone one-shots of 2022 take T-X14's letter: Marvel's Voices: Community (2022A) and (2022B). Wolverine Annual
    (2019) #1 and X-Men Annual (2023) #1 take their own volumes' titles.
- **Stories set in the past** (John, 29 Dec; his 18 Dec rule): 38 rows read at their story time, each in its target's
  era by a cited place, flagged `FB`; their dates and Publication order stay as published. X-Men Legends (2021) and
  (2022), Gambit (2022), Wolverine: Madripoor Knights, Wolverine: Patch (before Wolverine #31, S10-D4), X-23: Deadly
  Regenesis and X-Men: Marvels Snapshots. Storm (2023) has no source for its exact place: it stays at its date, listed.
- **T-X15** (template PR #40; John: "A, with two conditions"): X-Men Legends' 18 rows are flagged `ANTHOLOGY`, so their
  numbers are checked in Publication order, not Story order; they stay SPIN-OFF. `schema/dataset.schema.json`,
  `tools/build.py`, `tools/verify_gate.py`, `test/suites/23-verify-gate.test.js` and `BUILD-NOTES.md` are the template
  PR's files byte for byte (`BUILD-NOTES.md` also brings T-X11's and T-X14's paragraphs, missing here until now).
- **The order rule:** four orders move, all in Sins of Sinister, each a cited place (4 sources agree, none disagrees).
- **John's issue audit (29 Dec):** Giant-Size Astonishing X-Men #2 is a reprint of #1, so its row is removed and
  `giant-size-astonishing-x-men-2008-2` is in `retiredIds`; the other 30 single-source issues cite their second sources
  in `date.source` (27 match, 3 year or range only). No date changes.
- **Event files:** Sins of Sinister, Secret Wars (Armor Wars #½'s second source), and five by `seq`; master copy
  template PR #39 (updated, `f945fb7`).
- **Gates** on `af19a28842e7`: `--check` fresh; harness 2225 (T-X15's two tests), 0 failed; the verify gate passes (26
  warnings); the upgrade proof from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 51 minutes.
- **John's answers (29 Dec)** (Research-Repo `stage10-questions.md`): S10-D1 to S10-D5 "A", every default kept; T-X15 "A,
  with two conditions". Merge: template #40 (T-X15) and #39 (event masters) with this repo's PR #9.

## Stage 9 live as v9 (29 Dec, 10:51 UTC)

**Stage 9 is merged and live as v9.** John merged X-Men PR #8 (https://github.com/ASIMKARD/X-men/pull/8) at 10:49 UTC on
29 Dec, as `d174d16`, and template PR #38 (the stage 9 event masters, `d9e03f6`).
- The merge's tree is exactly that of `21ab4c7`, the PR's last commit (CI passed twice on it, and twice on `718cdfb`, the
  build: harness 2223 and layout 753, 0 failed).
- `version-tag.yml` tagged it `v9` (build `6fbe886b8f6a`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v9.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files.
- In Chromium the live page opens as v9, build `6fbe886b8f6a`; its worker controls the page, its only cache is
  `x-men-6fbe886b8f6a`, and no script error is logged (`proofs/live-v9-page.json`).
- **The template:** `main` at `d9e03f6`; every event file equals this repo's `main` byte for byte.
- The branch `claude/x-men-code-1` restarted from `main` `d174d16` for stage 10.

## Stage 9 (29 Dec): ResurrXion, built as v9 with John's answers; merged as v9

**Stage 9 adds ResurrXion** (cover months June 2017 to September 2019), worked through on defaults and asked together at
the end (John, 20 Dec). The research, scripts and reports are Research-Repo `sessions/2026-12-16-x-men-1` ("Stage 9").
- **The build** (`6fbe886b8f6a`, v9): 8,480 rows (8,378 checkable), 12 eras, 47 events, 1,867 creators.
  - 288 rows added: 287 in ResurrXion (the plan's 288, less the canceled Dazzler #43 and Secrets of Uncanny X-Men, a
    preview with no story (default S9-D1), plus FCBD 2018 (Avengers/Captain America) by Repeated events rule 3), and
    The Wedding Album (1994) in the 90s: rule 3, missed in stage 5.
  - 238 rows already here change by `seq` alone. Monsters Unleashed Vol 2's three live rows take T-X14's letter
    ("(2017A)", `monsters-unleashed-2017a-*`) beside Vol 3's (2017B), and keep their old ids as their progress key. No
    row removed; no live id lost.
  - X-Force Vol 5 reads "X-Force (2018)" by its first issue's sale date (default S9-D2), beside X-Force (2019).
- **Event files:** A.X.E.: Judgment Day and Age of Apocalypse (`seq` only); master copy template PR #38 (S4-D15).
- **The order rule:** Age of X-Man, 1 agreed order, X-Men's already.
- **Gates** on `6fbe886b8f6a`: `--check` fresh; harness 2223, 0 failed; the verify gate passes (26 warnings); the upgrade
  proof from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 44 minutes.
- **CI on `718cdfb`:** both runs passed, harness 2223 and layout 753, 0 failed each, in 73 and 57 minutes (Research-Repo
  `proofs/ci-time-stage9.json`). Template #38 passed twice.
- **John's answers (29 Dec)** (Research-Repo `stage9-questions.md`): S9-D1 "No story, leave out (Recommended)", S9-D2
  "Vol 5 is X-Force (2018) (Recommended)". Every default kept, so nothing is rebuilt. Merge: template #38 and this
  repo's PR #8.

## Stage 8 live as v8 (29 Dec, 03:33 UTC)

**Stage 8 is merged and live as v8.** John merged X-Men PR #7 (https://github.com/ASIMKARD/X-men/pull/7) at 03:21 UTC on
29 Dec, as `33d0e09`, and template PRs #36 (T-X14, `30c31e4`) and #37 (the stage 8 event masters, `fda0cd4`).
- The merge's tree is exactly that of `969889f`, the PR's last commit (CI passed twice on it, and twice on `72abca6`, the
  build: harness 2223 and layout 753, 0 failed).
- `version-tag.yml` tagged it `v8` (build `acf2ee7af5f9`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v8.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files.
- In Chromium the live page opens as v8, build `acf2ee7af5f9`; its worker controls the page, its only cache is
  `x-men-acf2ee7af5f9`, and no script error is logged (`proofs/live-v8-page.json`).
- **The template:** `main` at `fda0cd4`. T-X14's five files (`tools/build.py`, the two schemas, `10-schema` and
  `30-identity`) and all 56 event files equal this repo's `main` byte for byte.
- The branch `claude/x-men-code-1` restarted from `main` `33d0e09` for stage 9.

## Stage 8 (28-29 Dec): Bendis to IVX, built as v8 with John's answers; merged as v8

**Stage 8 adds Bendis to IVX** (cover months December 2012 to May 2017), worked through on defaults and asked together
at the end (John, 20 Dec). The research, scripts and reports are Research-Repo `sessions/2026-12-16-x-men-1` ("Stage 8").
- **John's three points (28 Dec):** (1) Manny Galán on every row (Marvel Database's "Galàn" is a typo), built in;
  (2) and (3), the House of M and Necrosha pairs by the corrected order rule, answered in Research-Repo
  `order-pairs-28dec.md` (neither reaches 4 sources with none against, so X-Men's order stays).
- **The build** (`acf2ee7af5f9`, v8): 8,192 rows (8,090 checkable), 12 eras, 47 events, 1,822 creators.
  - 661 rows added (503 Essential, 158 Complete only), 165 arcs: the plan's 648, 9 by Repeated events rule 3 (Age of
    Apocalypse (2012) #8-14, FCBD 2013 (Infinity), FCBD 2016 (Civil War II)), 4 event chapters joining a run (S4-D7).
  - 299 rows already here changed: 294 by `seq` alone and 5 by Manny Galán. No row removed; no live id, title or date
    changes.
  - GCD's on-sale dates for every row GCD holds (8,004 of 8,107 with a GCD issue); 5 Infinite Comics keep Marvel
    Database's dates. 83 new arcs have a blurb.
- **T-X14 (template PR ASIMKARD/Pull-List-template#36, for John's OK; default S8-D4):** Uncanny Avengers Vol 2 and
  Vol 3 both start in 2015, and Deadpool & the Mercs for Money Vol 1 and Vol 2 in 2016, so each pair's #1 would share
  an `issueId`. Each takes a letter after the year (`uncanny-avengers-2015a-1`, "Uncanny Avengers (2015A) #1").
  `tools/build.py`, `schema/dataset.schema.json`, `schema/event.schema.json`, `test/suites/10-schema.test.js` and
  `test/suites/30-identity.test.js` are copied here byte for byte from its branch (`192d901`); `CLAUDE.md` states it.
  Mercs for Money (2016) #7-8, live as event chapters, keep their ids as the rows' `id`.
- **Event files:** Inhumans vs. X-Men, Secret Wars (2015) and Avengers vs. X-Men change. Their master copy is template
  PR #37, on top of #36 (S4-D15).
- **The order rule** in the era's 4 events: 251 orders 4+ sources agree on, all X-Men's already.
- **Gates** on `acf2ee7af5f9`: `--check` fresh; harness 2223 (2218 + T-X14's 5), 0 failed; the verify gate passes (26
  warnings); the upgrade proof from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 44 minutes.
- **CI on `72abca6`:** both runs passed, harness 2223 and layout 753, 0 failed each, in 69 and 61 minutes (Research-Repo
  `proofs/ci-time-stage8.json`). Template #36 and #37 passed twice each.
- **John's answers (29 Dec)** (Research-Repo `stage8-questions.md`): S8-D1 "MINI, a pairing (Recommended)", S8-D2 "MINI
  (Recommended)", S8-D3 "MINI (Recommended)", S8-D4 "T-X14, a letter (Recommended)". Every default kept, so nothing is
  rebuilt. Merge order: template #36 (T-X14), then template #37 and this repo's PR #7.

## Stage 7 live as v7 (28 Dec, 14:54 UTC)

**Stage 7 is merged and live as v7.** John merged X-Men PR #6 (https://github.com/ASIMKARD/X-men/pull/6) at 14:49 UTC on
28 Dec, as `2f632ec`, and template PR #35 as `9abb6dd`.
- The merge's tree is exactly that of `dd7020b`, the commit every gate and CI ran on (CI passed twice: harness 2218 and
  layout 753, 0 failed, 41 and 68 minutes).
- `version-tag.yml` tagged it `v7` (build `a6ef0f97fd12`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v7.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files.
- In Chromium the live page opens as v7, build `a6ef0f97fd12`; its worker controls the page, its only cache is
  `x-men-a6ef0f97fd12`, and no script error is logged (`proofs/live-v7-page.json`).
- Template `main`'s event files equal this repo's `main` byte for byte.
- The branch `claude/x-men-code-1` restarted from `main` `2f632ec` for stage 8.

## Stage 7 (28 Dec): the Utopia era, built as v7 with John's answers; merged as v7

**Stage 7 adds the Utopia era** (cover months April 2008 to November 2012), worked through on defaults and asked
together at the end (John, 20 Dec). The research, scripts and reports are Research-Repo `sessions/2026-12-16-x-men-1`
("Stage 7").
- **The build** (`a6ef0f97fd12`, v7, with John's answers of 28 Dec): 7,535 rows (7,433 checkable), 12 eras, 47 events, 1,741 creators.
  - 770 rows added (604 Essential, 166 Complete only), 275 arcs: the plan's 746, 8 from Repeated events rule 3 (Marvel
    Holiday Special 2011, Age of Apocalypse (2012) #1-7), and 16 event chapters that join a run added here (S4-D7).
  - 404 rows already here changed: 331 by `seq` alone, 71 by a creator's spelling (S7-D6), and Wolverine and the X-Men
    #9 and #16 by the order rule's cited places (S6-D3). 4 stage 6 arcs change type (S7-D5). No row is removed and no
    existing id, title or date changes.
  - Dates: GCD's on-sale dates where GCD has the issue (7,388 of 7,450 rows with a GCD issue); 10 Marvel digital comics
    GCD doesn't hold keep Marvel Database's dates.
  - 149 new arcs have a blurb (S3-D7, S4-D6); 126 have no synopsis on Marvel Database.
- **The order rule** in the era's 6 events: 250 orders 4+ sources agree on with none against, all kept. Four cited
  places put Avengers vs. X-Men's rows in the sources' order: Wolverine and the X-Men #9 before Avengers vs. X-Men #2,
  X-Men Legacy #267 before Avengers vs. X-Men #4, X-Men Legacy #270 before Wolverine and the X-Men #14, Wolverine and
  the X-Men #16 before Avengers vs. X-Men #11.
- **Event files:** Messiah War, Utopia, Necrosha, Second Coming, Avengers vs. X-Men and Fall of the House of X change
  (chapter `seq`, Avengers vs. X-Men's order, and S7-D6's accented names). Their master copy is in template PR
  ASIMKARD/Pull-List-template#35 (S4-D15).
- **Gates** on `a6ef0f97fd12`: `--check` fresh; harness 2218, 0 failed; the verify gate passes (26 warnings); the
  upgrade proof from v1 in Chromium, 53 checks, 0 failed; the layout suite (on a copy of this tree), 753 assertions, 0 failed, in 35 minutes. On the first build (`749fa70d8408`, `850678e`)
  every gate passed too, and CI passed twice.
- **John's answers (28 Dec)** (Research-Repo `stage7-questions.md`), built in:
  - S7-D1 "Any with a member": every Marvel Free Comic Book Day book of 2008-12 goes through rule 3's appearance check;
    none adds a row (no X-Men member in a new story, reprints only, or no member by its date).
  - S7-D2 "No story, leave out (Recommended)"; S7-D4 "MAIN (Recommended)": as built.
  - S7-D3 "SOLO if one character": Dark Reign: The List - Wolverine, Fear Itself: Deadpool and Fear Itself: Wolverine
    are SOLO.
  - S7-D5 "SOLO too": X-Men: Colossus Bloodline, Kitty Pryde - Shadow & Flame, Phoenix Endsong and Emperor Vulcan are
    SOLO.
  - S7-D6, a standing rule: "when two spellings of a creator differ only by accents, the accented one wins, whatever the
    row counts". George Pérez, José Ladrönn, Daniel Acuña, Jerome Opeña, Ramón Pérez and Manny Galàn on every row.

## Stage 6 live as v6 (28 Dec, 01:32 UTC)

**Stage 6 is merged and live as v6.** John merged X-Men PR #5 (https://github.com/ASIMKARD/X-men/pull/5) at 01:28 UTC on
28 Dec, as `92b33cc`.
- The merge's tree is exactly that of `203dead`, the commit every gate and CI ran on (runs passed twice: harness 2218 and
  layout 753, 0 failed, 52 minutes each).
- `version-tag.yml` tagged it `v6` (build `cf60c2db6937`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v6.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files.
- In Chromium the live page opens as v6, build `cf60c2db6937`; its worker controls the page, its only cache is
  `x-men-cf60c2db6937`, and no script error is logged (`proofs/live-v6-page.json`).
- The branch `claude/x-men-code-1` restarted from `main` `92b33cc` for stage 7.

## Stage 5 live, T-X13 copied, and stage 6 (27 Dec): Morrison and the 2000s, with John's answers; merged as v6

**Stage 5 is merged and live as v5.** John merged X-Men PR #4 (https://github.com/ASIMKARD/X-men/pull/4) at 09:15 UTC on
27 Dec, as `9c8746a`.
- CI passed twice on `56d24c4`, the PR's last commit, whose tree the merge's is (runs 52046295774 and 52046291164,
  harness 2218 and layout 752, 0 failed each, 77 and 102 minutes).
- `version-tag.yml` tagged it `v5` (build `4bdc13faaa04`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v5.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files, which Pages never serves.
- In Chromium the live page opens as v5, build `4bdc13faaa04`; its worker controls the page, its only cache is
  `x-men-4bdc13faaa04`, and no script error is logged (`proofs/live-v5-page.json`).
- The branch `claude/x-men-code-1` restarted from `main` `9c8746a` for stage 6.

**T-X13 copied** (template `5e35bca`, above): `test/layout/45-root.test.js` checks the list one era at a time in every skin
and size, and the whole list open once. On v5's data the layout suite ran 753 assertions, 0 failed (+1, T-X13's guard),
in 22 minutes locally, against 48 before. The harness: 2218, 0 failed; `--check` fresh.

**Stage 6, Morrison and the 2000s (27 Dec): built on GCD's dates with John's answers of 27 Dec, every gate green; its
pull request is ASIMKARD/X-men#5.** Worked through on defaults (S6-D1 to S6-D7), asked together at the end of the stage. Research-Repo `README.md`,
"Stage 6", has the counts.
- **John's two order fixes (27 Dec)**, each a cited place (Research-Repo `order-fixes.md`):
  - Daredevil #238 just before Uncanny X-Men #213, after Power Pack #27, Thor #374 and X-Factor #11 (in place of
    S4-D12's after #212). Power Pack #27, a chapter X-Men lacks, moves to just before #212 in Mutant Massacre's order,
    so #238 reads after it.
  - Wolverine #147 just before Cable #76.
  - Built as John gave them, with what each source reads next to his words. Crushing Krisis reads #238 just after #212,
    then X-Factor #11; Comic Book Reading Orders and Marvel Database also read Wolverine #147 before Uncanny X-Men #377
    (S6-D4, S6-D5).
- **Rows:** 681 new issues, read from Marvel Database. The plan's 662; 11 from Repeated events rule 3 (the Marvel Holiday
  Specials 2004-07, the 2005 Age of Apocalypse #1-6 and its one-shot); 8 event chapters that join a run (S4-D7: Uncanny
  X-Men #462-468, X-Men Unlimited (2004) #13).
  - Types by S5-D1's rule; where it leaves a choice, default S6-D1.
  - S5-D4's B from here: a member counts only if they had joined by the book's cover month (Wikipedia's "List of X-Men
    members"). S6-D2: the Age of Apocalypse's own X-Men count for its tag.
- **Dates:** GCD's on-sale dates in three runs, the last after 7 volumes were placed by hand (Research-Repo
  `gcd-series.json`).
- **Blurbs:** 98 of the 185 new arcs; 87 have no synopsis on Marvel Database.
- **The order rule** (Research-Repo `order-rule-morrison-and-the-2000s.md`):
  - Its reading of the sources is corrected. Crushing Krisis is read from each era page's own order, page by page, and
    Marvel Guides is read.
  - Every order 4+ sources agree on with none against is kept by the build: 524 here. 10 House of M chapters X-Men
    lacks move in the event's own order.
  - Black Panther (2005) #7 and Captain America (2005) #10 can't be fitted to X-Men's own order and keep their place
    (S6-D6).
  - In the eras already built only Secret Wars II reaches 4 with none against; stage 4's item 1 keeps it at its own
    dates (S6-D3).
- **John's answers (27 Dec,** Research-Repo `stage6-questions.md`): S6-D1 **"One-character books SOLO"** (X-Statix
  Presents: Dead Girl and the five Weapon X: The Draft one-shots are SOLO); S6-D2 "Yes, for its tag (Recommended)"; S6-D3
  **"The order rule"** (it wins over stage 4's item 1: Dazzler #40, The Thing #30, Thor #363 and Amazing Spider-Man #274
  take cited places in Secret Wars II, and the order rule covers the Claremont era and the 90s too); S6-D4 "As you gave
  it (Recommended)"; S6-D5 "Before Cable #76 (Recommended)"; S6-D6 "Keep their place (Recommended)"; S6-D7
  "Research-Repo and PR (Recommended)".
- **The build:** v6, build `cf60c2db6937`, 6781 rows (6679 checkable), 12 eras, 47 events.
- **Gates:** `--check` fresh; harness 2218 assertions, 0 failed; layout suite 753 assertions, 0 failed (27 minutes locally); the verify gate passes (24 warnings); the
  upgrade proof from v1 in Chromium, 53 checks, 0 failed (Research-Repo `proofs/upgrade-v1-stage6.json`).
- **The event files** stage 6 changes (Mutant Massacre, Apocalypse: The Twelve, House of M, Decimation, Secret Wars II):
  template PR ASIMKARD/Pull-List-template#34 (S4-D15), on top of #33.
- **The phone page:** the artifact "X-Men stage 6: Morrison and the 2000s" (Research-Repo `phone6/`).

**Where the next step begins:** John's merges: template #33, the stage 6 event-files PR, then X-Men's stage 6 PR. After
the X-Men merge: every live file by hash and the tag `v6`. Then stage 7, the Utopia era.

## Stage 5 (27 Dec): The 90s, with John's answers; merged as v5

**Stage 4 is merged and live as v4.** John merged X-Men PR #3 (https://github.com/ASIMKARD/X-men/pull/3) at 13:28 UTC on
26 Dec, as `c621429`.
- The merge's tree is exactly that of `4d7071d`, the commit every gate and CI (runs 51937034618 and 51937038744, harness
  2218 and layout 752, 0 failed) ran on.
- `version-tag.yml` tagged it `v4` (build `4af21e9b2403`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v4.json`): all 312 files GitHub Pages serves match their blob's
  SHA-256; the two not served are the workflow files, which Pages never serves. The one file stage 4 removed,
  `events/hellfire-gala.json`, is gone (404).
- In Chromium the live page opens as v4, build `4af21e9b2403`; its worker controls the page, its only cache is
  `x-men-4af21e9b2403`, and no script error is logged (`proofs/live-v4-page.json`, `scripts/live_page.js`).
- `.github/workflows/harness.yml` equals template `main`'s byte for byte (T-X12, merged as template `49dc2f3`).
- John merged template PR ASIMKARD/Pull-List-template#30 (the event masters) at 13:57 UTC on 26 Dec, as template
  `c8cd615`. All 57 of its `events/` files equal this repo's `main` byte for byte; every other shared file that
  differs is X-Men's own (its data, docs, icons, manifest and the build's stamps).
- The branch `claude/x-men-code-1` restarted from `main` `c621429` for stage 5.

**Stage 5, The 90s (26–27 Dec): built on GCD's dates with John's answers of 27 Dec, every gate green; its pull request is
ASIMKARD/X-men#4.** The rules are the
stage 4 ones (S4-D1 to S4-D10), the order rule's ("where 4+ of these sources agree on an order and none disagrees, follow
it with a cited place") and Repeated events rule 3. Research-Repo `README.md`, "Stage 5", has the counts.
- **Rows** (Research-Repo `stage-rows.json`): 951 new issues, read from Marvel Database. 6 have a year alone there and on
  GCD, so they are left out and listed. The types follow S4-D1 with the type X-Men gives books like them (default
  S5-D1). Marvel Comics Presents #85 is built here, as S4-D8 carried it, and joins "Blood Hungry" (#85–92).
- **Repeated events rule 3** adds 8: Marvel Swimsuit Special #1–4 and Marvel Holiday Special 1991, 1992, 1994 and 1996,
  each with an X-Men member in a new story by Marvel Database's appearance lists (S5-D2, S5-D3). **S5-D4 (John, 27 Dec):
  "S5-D4 Change answer to B Kepp firestar issue":** a book counts only through a member who had joined the X-Men by its
  date, so Marvel Holiday Special 1993 (Spider-Man alone) is left out; 1992, the Firestar issue, is kept
  (Research-Repo `scripts/repeated_events.py`, `LATE_ONLY`). Later stages apply B to every rule 3 book.
- **Dates:** GCD's on-sale dates in four runs; 40 of the 45 90s volumes GCD's search missed are placed by hand
  (Research-Repo `gcd-series.json`). 5 keep Marvel Database's dates alone.
- **Wizard's half issues** (Wolverine, X-Men (1991) and Generation X #½) are numbers below 1, as #-1 and #0 already are
  (Green Lantern's rule), so the per-series number check passes over them.
- **Blurbs:** 161 of the 291 new arcs, 22 from the arc's first issue with a synopsis (S4-D6). 130 have no issue with a
  story synopsis on Marvel Database, and are listed.
- **The order rule** (Research-Repo `order-rule-the-90s.md`): 9 events, 689 pairs some source reads the other way, none
  with 4 sources agreeing. 20 have 3 agreeing and none disagreeing; X-Men's order stays.
- **The build:** v5, build `4bdc13faaa04`, 6108 rows (6006 checkable), 12 eras, 47 events.
- **Gates:** `--check` fresh; harness 2218 assertions, 0 failed; layout suite 752 assertions, 0 failed (48 minutes locally); the verify gate passes (22
  warnings); the upgrade proof from v1 in Chromium, 53 checks, 0 failed (Research-Repo `proofs/upgrade-v1-stage5.json`).
- **Template PRs open, for John:**
  - ASIMKARD/Pull-List-template#32, T-X13 (**S5-D5, John: "T-X13, era by era (Recommended)"**): 45-root checks the
    list one era at a time, plus the whole list once. Stage 5's PR passed CI in 68 and 76 minutes (the trial build's
    three runs at once: 114 to 140; v4's data: 47 to 70), 43 to 51 of them in that sweep (Research-Repo
    `proofs/ci-time-stage5.json`). Its CI passed. This repo copies `test/layout/45-root.test.js` once it is merged.
  - ASIMKARD/Pull-List-template#33: the seven event files stage 5 changes, byte for byte (S4-D15), updated for S5-D4
    (`044ac14`).
- **John's answers (27 Dec,** Research-Repo `stage5-questions.md`): S5-D1 "Like X-Men's (Recommended)"; S5-D2 "Complete
  only (Recommended)"; S5-D3 "Member, cameo counts (Recommended)"; S5-D4 "S5-D4 Change answer to B Kepp firestar issue"
  (built in, above); S5-D5 "T-X13, era by era (Recommended)".

Stage 5's PR was merged by John on 27 Dec (above); template #32 (T-X13) too, and #33 (the event files) waits for him.

## Stage 4 (26 Dec): the Claremont era, with every answer of John's; merged as v4

**The stage 4 pull request was ASIMKARD/X-men#3,** merged on 26 Dec as `c621429`. Every stage 4 question is answered
(Research-Repo `stage4-questions.md`). John's end-of-stage form (26 Dec):
- **S4-D16, "Raise the limit to 180":** template PR ASIMKARD/Pull-List-template#31 (T-X12), CI's `timeout-minutes` 90 →
  180. This repo already has it, byte for byte from that PR's branch (`6bf7a51`): CI on `6f6dbbe` ran twice on the same
  tree, and its pull-request run passed in 58 minutes while its push run was cancelled at the 90-minute limit, still in
  the layout suite (https://github.com/ASIMKARD/X-men/actions/runs/51927043747). Stage 4 can't wait for stage 5.
- **S4-D17, "Hellfire Gala (2021) … (Recommended)":** the names as built.
- **S4-D18, "Each gala's own":** each split gala's tie-ins take the Mandatory of that gala's own arcs. Hellfire Gala Guide
  (2022) #1 and X-Men: The Hellfire Murder #1 turn optional; Mandatory 590 (v3: 592).

**John's 26 Dec answers, built in:** "S4-D11: A. S4-D12: A (sources split 3–2, so its own release date decides: 23 Sep
1986, before UXM #213's 7 Oct). S4-D13: B, and the 2021 guide the same way: both came out about five weeks before their
galas (Marvel Database: 28 Apr 2021 and 8 Jun 2022), and only Marvel Database lists them after. S4-D14: A."
- **S4-D13:** Hellfire Gala Guide (2022) #1 reads directly before X-Men: Hellfire Gala (2022) #1, and Hellfire Gala
  Guide (2021) #1, a chapter X-Men lacked, is now a row (as S4-D11's are) directly before Marauders #21, the 2021 gala's
  first issue. Each place cites John's answer and both dates.
- **S4-D12:** kept; the place now cites John's answer and every date. His dates are Marvel Database's; X-Men's vote
  takes GCD's where they differ (Daredevil #238 2 Sep 1986, Uncanny X-Men #213 16 Sep), and by either #238 reads first.

**Repeated events (John, 26 Dec):**
1. **"Each Hellfire Gala is its own event, read at its own point in time … Do it in stage 4."** Done: Hellfire Gala
   (2021), (2022) and (2023), Hellfire Vigil (2025) and The Hellfire Murder (2026) replace `hellfire-gala`
   (Research-Repo `scripts/events_split.py`), each chapter in the year Marvel Database's "Hellfire Gala" page files it
   under. Every chapter keeps its id and its view. v3's arc "Hellfire Gala: the tie-ins" gives way to one per gala;
   The Hellfire Murder, its event's one chapter, takes an arc of its event's name, as Hellfire Vigil (2025) has.
   Mandatory is each gala's own (S4-D18). **"The event files' master copy is the template's, so open that as its own
   PR and keep working":** template PR ASIMKARD/Pull-List-template#30, every event file stage 4 changes, byte for byte
   (this repo's `events/README.md` too).
2. **The "Repeated events" tag group:** stage 15 (Research-Repo `PLAN.md`).
3. **A tagged book X-Men lacks, with an X-Men character, goes in at its own date in its era's stage:** in the Claremont
   era they are all here already (Giant-Size X-Men #1–2, Uncanny X-Men #175, X-Men vs. the Avengers #1–4). Marvel
   Holiday Special #1 (cover December 1991) is stage 5's.

**The order check (John, 26 Dec):** "Before you open the stage 4 PR, build in the Master Chat's order check (24 Dec,
7 sources …). Check each against the sources yourself and cite them in each place (T6)." His eight orders are each
checked against the seven sources (Research-Repo `order-check-stage4.md`, `scripts/order_check.py`) and built in:
- **Rows (S4-D11, John: A):** 49 chapters X-Men lacked become rows, so each can read at its own date or a cited place:
  38 of Secret Wars II at their own dates (item 1), X-Terminators #1–3, Daredevil #238, Captain America #339, Free
  Comic Book Day 2022 and 2023, Eve of Judgment, both Gala Guides and The Hellfire Murder. Each keeps its id, so
  saved marks carry over, and its view (19 Essential, 30 Complete only).
- **12 cited places,** each quoting John's item or answer and naming the sources that agree and disagree.
- **Item 5:** Point One #1 (January 2012) replaces Marvel NOW! Point One #1 in Avengers vs. X-Men; the old id is in
  `retiredIds`.
- **Standing rule for later stages:** "In each later stage, where 4+ of these sources agree on an order and none
  disagrees, follow it with a cited place." (Research-Repo `PLAN.md`, the stages, step 2.)
- Comic Book Herald refuses automated requests (403, 18 and 26 Dec) and is not tried any other way.

**The build, v4** (`4af21e9b2403`): 5,165 rows, 47 events. The views' counts are unchanged: Essential 4,328, Complete
5,063. Mandatory 590 (v3: 592; S4-D18). Two existing rows move, each to its cited place: New Mutants #73
and Dark Web #1.

**The gates:**
- `--check` is fresh. The harness: 2218 assertions, 0 failed (+4 in `10-schema`: 47 event files). The verify gate:
  0 failures, 17 warnings.
- The layout suite in Chromium: 752 assertions, 0 failed, 15 suites. The upgrade proof from v1: 53 checks, 0 failed.
- CI: green on the first build, `022c28a`, and on `dcdeb97` (harness 2214 and layout 752, 0 failed each), in 73 of its 90
  minutes (39 on v3's data). The reachability sweep on X-Men's own data took 54 of them, and it grows faster than the
  rows (Research-Repo `proofs/ci-time-stage4.json`). John's answer (S4-D16): "Raise the limit to 180", T-X12.

**John's 24 Dec answers** stay built in: he kept S4-D1 to S4-D4 and S4-D7 to S4-D10, changed S4-D5 ("GCD's
cover date") and S4-D6 ("From the next issue with one"), and chose "Open it then (Recommended)" for the pull request.

## Stage 3 live as v3 (23 Dec)

**Stage 3 is merged and live.** John merged X-Men PR #2 (https://github.com/ASIMKARD/X-men/pull/2) at 10:54 UTC on
23 Dec, as `f27ddc2`.
- The merge's tree is exactly that of `0f10f6d`, the commit every gate and CI (run 51033802103) ran on.
- `version-tag.yml` tagged it `v3` (build `e36c8c223b10`). `v1` stays at `663fe46`, John's rollback.
- Every live file, by hash (Research-Repo `proofs/live-v3.json`): all 308 files GitHub Pages serves match their blob's
  SHA-256. The two not served are the workflow files, which Pages never serves.
- In Chromium the live page opens as v3, its worker controls the page, and no script error is logged
  (`proofs/live-v3-page.json`).
- The branch `claude/x-men-code-1` restarted from `main` `f27ddc2` for stage 4.

## Stage 3 (22 Dec): Foundations, built (v3) with John's answers; every gate passed

Stage 1 is live as v2 (`075780e`, tag `v2`, merged 19 Dec). Stage 2, the census and the plan, ended with John's
answers of 21 Dec (Research-Repo `stage2-questions.md`). Stage 3 is the first era built from that plan, on the branch
`claude/x-men-code-1`, restarted from `main` `075780e` (the stage 1 branch had merged).
- **What it adds** (Research-Repo `change-report-stage3.md`): 32 issues in Foundations (1963-75), each a row of its own
  with its Marvel Database page and revision, its cited cover month and on-sale date, and its credits. Nothing is
  removed, and no existing row moves; 8 rows' `seq` went up a step inside their cover month, because an added issue
  went on sale earlier that month. 15 new arcs, each with a one-line blurb written from its first issue's Marvel
  Database synopsis (John, 22 Dec, S3-D7; each cited in Research-Repo `arc-blurbs.json`, as arcs have no source
  field); no existing arc changed.
  - **7 Essential:** Amazing Adventures #11-17, the Beast's own feature (SOLO).
  - **25 Complete only** (T-X9's `"complete": {"source"}`; John, 21 Dec: "every issue from another hero's book added as
    an extra is Complete only"): 16 guest stories, 4 first appearances, 4 first looks (Incredible Hulk #180-182,
    Daredevil #111) and Avengers #137. Typed EVENT, optional, as v1 typed other heroes' crossover issues.
  - **Essential** shows 3,868 issues (was 3,861); **Complete** 4,260 (was 4,228).
- **Its dates:** GCD placed all 32 (one request every 12 s). Both sources agree on 27; 4 disagree (GCD taken, answer
  7); Avengers #137 has only Marvel Database's date (GCD has none; Marvel.com refuses automated requests, 403).
- **The checks** (Research-Repo `sessions/2026-12-16-x-men-1/`):
  - **The cross-check** (`crosscheck-stage3.md`): CBRO's 55 entries for these years are all in X-Men, in the same
    order (54 pairs, none the other way). CBRO lists none of the 32 added: its X-Men order has only the X-Men's own
    issues here. Comic Book Herald refuses automated requests (403) and is not tried any other way.
  - **The extras** (`extras-stage3.md`): the 32 by group, each with John's answer; no ideas in this era.
  - **The questions** (`stage3-questions.md`): seven defaults used (S3-D1 to S3-D7), each with the rows it touched,
    asked together at the end of the stage (John, 20 Dec). **John's answers, 22 Dec:** he kept six ("Complete only",
    "Essential", "Series' name, flagged", "EVENT and SOLO, as v1", "Keep with the note", "As X-Men's annuals") and
    changed S3-D7 to "One line from the synopsis", now built in. The pull request: "Open it now".
  - **The phone page:** "X-Men stage 3: Foundations" (private), the era in story order with the added issues marked,
    John's answers and the blurbs; updated 22 Dec at 95%, its live files matching by hash.
- **The gates on this data:**
  - `build.py --check` fresh: v3, build `e36c8c223b10` (4,362 rows, 12 eras, 43 events). Built from `main`'s v2
    `data.js`, so the stage goes live as one version.
  - The verify gate: 4,362 rows, 0 failures, 12 warnings (the five old era colours, credits at 99.2% and the lone
    issues, as v2).
  - Harness: 2,210 assertions, 0 failed, 44 suites.
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
  - The upgrade proof from `v1` (Research-Repo `proofs/upgrade-v1-stage3.txt`): 53 checks, 0 failed. v3's worker
    takes over behind the first reload in 2.8 s, and every mark, the bookmark, the review and Night carry over.

## Stage 1 (19 Dec): built with John's 18 Dec answers; every gate and CI passed

**19 Dec:** John merged template PR #26 (T-X10) as `0f85c77`; it is recorded above, and no file changed with it.

**Step 11 (this commit):** John's 18 Dec answers are built in, with T-X9 and T-X10 from the template. Every gate passes
on the new data, and the report, the cross-check, the phone page and the upgrade proof are run again (below, "Step
11"). Stage 1 has no open questions. What's left is John's check on the phone page, then the pull request that takes
stage 1 to `main`, when he asks for it.

The steps before it:

Stage 0 is complete: the branch `claude/x-men-code-1` holds the template, X-Men's own files and the rows, and its CI
passed every step at `bfff4ba` (35 minutes, under T-X7's 90-minute limit). Stage 1 is built:
- the bundles (`aa3cb9b`);
- every row's dates from the complete GCD fetch, with T-X8 copied in (`6adb389`);
- the volumes GCD's search missed, placed by hand (`c209ee3`);
- the 43 events, with the chapters X-Men lacked (`5295095`).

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
- **The events (step 9, `5295095`; Research-Repo `scripts/events.py`, `events-draft.json`, `scripts/build_stage1.py`):**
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
- **The gates on that data** (`5295095`):
  - `build.py --check` fresh: v2, build `a46f89f865c0` (4,264 rows, 12 eras, 43 events).
  - The verify gate: 4,264 rows, 0 failures. 6 warnings: the five old era colours under 4.5:1, kept as John chose, and
    credits at 99.2%. The 33 issues without a writer are X-Men #67–93 and the two King-Size Specials (the 1970–75
    reprints), and X-Men '92 (2015) #1–4 (Marvel Database's pages carry no story credits).
  - Harness: 2,171 assertions, 0 failed, 44 suites.
  - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
  - CI on `aa3cb9b` (the bundles): every step passed (run 50043105210, 58 minutes, under the 90-minute limit).
  - CI on `6adb389` (the dates, T-X8): every step passed (run 50058072530, 46 minutes).
  - CI on `c209ee3` (every row on GCD): every step passed (run 50073808269, 41 minutes).
- **Step 11: John's 18 Dec answers, built in (this commit; Research-Repo `scripts/bundles.py`, `events.py`,
  `build_stage1.py`).**
  - **Stories set earlier** ("Story order should always put them at story time and publication order to put them at
    cover time or publication time"):
    - Death of X #1–4 read before Extraordinary X-Men #1 (T6 `place`, citing CBRO's X-Men page);
    - Civil War: House of M #1–5, House of M: Masters of Evil #1–4 and House of M: Avengers #1–5 read after House of
      M #2, in the event's order;
    - Avengers: X-Sanction #1–4, Marvel NOW! Point One #1 and Avengers (2010) #24.1 read before Avengers vs. X-Men
      #0. CBRO reads Point One first; the template reads an event's first lacking chapter (X-Sanction #1) at its own
      date and each later one after its chapter before (T8), so Point One reads after X-Sanction #4.
    - Publication order keeps every one of them at its cover month.
  - **The Twelve** ("Build in all 27"): Uncanny X-Men #368–375 and #378, X-Men (1991) #88–95 and #98, Astonishing
    X-Men (1999) #1–3, Gambit (1999) #8–9, X-Men Unlimited #25–26, Bishop: The Last X-Man #1 and Hulk (1999) #8 are the
    v1 bundle row's members, each with its own dates and credits, and each carries the bundle's old key. Hulk #8 is
    Complete only.
  - **The 39 tie-ins from other lines** ("All 39, Complete only"): 22 are chapters of X-Men's events (Daredevil #238,
    Incredible Hulk #340, Giant-Size Ms. Marvel #1, A-Babies vs. X-Babies #1, Mary Jane & Black Cat #3–5 and the House
    of M and AvX issues above). The other 17 are in no X-Men event, so they are X-Men's own rows saying
    `"complete": {"source": …}` (T-X9; John: "Template change T-X9"): Avengers Academy #22 in Utopia, and 16 in
    Krakoa, each in the era of X-Men's rows of its cover month, citing CBRO's page. They are typed EVENT and optional,
    as v1 typed other heroes' crossover issues.
  - **X-Men (1991) Annual 2001** ("Carry to New X-Men Annual"): left out; New X-Men (2001) Annual 2001 carries both
    old keys (T-X9), so a mark on either lands on it. Its old arc, "X-Men (1991) annuals", is dropped. That arc's old
    key maps to nothing, so a review saved on it stays in the backup file and shows on no arc.
  - **Thor #383** ("Leave it out, with a note"): left out, with the reason.
  - **Comic Book Herald** ("CBRO alone this stage"): not checked; tried again at stage 2 with the same user agent.
  - **A chapter X-Men lacks now carries a `seq`:** the place it reads. The event's first one reads at its on-sale
    date among its cover month's rows in the stated era, as X-Men's own rows read (Q21). Each later one reads just
    after its chapter before when both share a month, else first or last in its own month. The verify gate now reads
    each chapter where the app shows it. That fixed one real finding (Invincible Iron Man (2023) #10 after #11), and
    five false ones appeared: a lone issue of another line counted as "blocked". T-X10 lists those as warnings (John:
    "Approve, add to PR #25"). Own rows' `seq` is now spaced 100 (a gap note +50), so chapters fit between. 13 of
    X-Men's events start with a chapter X-Men lacks; each now reads by its on-sale date in its month, not first in
    it. 12 rows read in a new place, each inside its own cover month and era.
  - **Totals:** 4,330 rows (4,228 issues and 102 gap notes): 3,383 from v1's rows, 292 bundle members, 536 chapters
    v1 lacked, the 17 tie-ins. Essential shows 3,861 issues and Complete 4,228 (367 Complete only). 44 flashbacks
    placed. 3,395 old keys and 296 old arc keys carry over.
  - **6 rows are left out,** each with its reason: New Mutants Summer Special #1 and Iron Man: House of M #2 (no cover
    month), Phoenix #16 and #17 (no Marvel Database page), X-Men (1991) Annual 2001 (carried) and Thor #383.
  - **The checks again** (Research-Repo):
    - **The change report:** 1,761 of v1's rows move: 1,134 for the cover month, 488 within the month, 135 into ALT, 4
      flashbacks.
    - **The cross-check:** every difference has its rule; nothing is open. The 16 issues CBRO reads months early are
      its reading of a series ahead, the 2020 pause, and Point One (above).
    - **The phone page:** "X-Men stage 1 order", updated.
    - **The upgrade proof from `v1`:** 53 checks, 0 failed.
  - **The gates on this data:**
    - `build.py --check` fresh: v2, build `153c03610394` (4,330 rows, 12 eras, 43 events).
    - The verify gate: 4,330 rows, 0 failures. 11 warnings: the five old era colours and credits at 99.2%, as before,
      and the five lone issues (T-X10).
    - Harness: 2,210 assertions, 0 failed, 44 suites (+39: T-X9's 34 and T-X10's 5).
    - Layout suite (Chromium): 752 checks, 0 failed, 15 suites.
    - CI on `7ede2ea`: every step passed (run 50304533805, 39 minutes).
- **John's decisions:**
  - 16 Dec: T-X6 "Approve, add to PR #25"; era colours "Old colours exactly"; T-X7, CI's time limit, "90 minutes".
  - 17 Dec: the GCD fetch "Resume in 2-hour runs"; Endangered Species "Also add the 9 hosts now"; the open-ended
    bundle titles "The events' own issues"; the volumes "Iceman (2018) #1–5, Hellverine (2024) #1–4"; Age of X-Man
    "Main continuity"; the Twelve's preludes "Decide at the cross-check"; the emptied arcs' blurbs "First member arc";
    T-X8 "Approve, add to PR #25"; Essential view "X-books + crossover parts" (every X-book chapter, each event's own
    series and a crossover's numbered parts, so Guardians of the Galaxy #11–13 stay in the Trial of Jean Grey; other
    heroes' tie-ins Complete only).
  - 18 Dec: the borderline volumes "Marvel Database's 5, X-characters' books, Deadpool and team-ups"; Dark Web's
    Amazing Spider-Man #15–18 "Essential, as parts"; Uncanny Avengers (2023) "Complete only"; stories set earlier
    "Story order should always put them at story time and publication order to put them at cover time or publication
    time"; the Twelve "Build in all 27"; Comic Book Herald "CBRO alone this stage"; X-Men (1991) Annual 2001 "Carry to
    New X-Men Annual"; the tie-ins "All 39, Complete only"; Thor #383 "Leave it out, with a note"; the 17 tie-ins in no
    event "Template change T-X9"; T-X9 and T-X10 "Approve, add to PR #25".

## Where the next step begins

**Stage 7, the Utopia era, begins** (the top of this file). Its rows (Research-Repo `scripts/repeated_events.py
utopia-era`, then `scripts/stage_rows.py utopia-era`), GCD's dates, the build (add `utopia-era` to `RULE_ERAS` in
`scripts/build_stage1.py`), blurbs, the order rule, the reports, every gate, the phone page and its PR.

The rebuild, from Research-Repo `sessions/2026-12-16-x-men-1`:
- `ORDER_CACHE=… python3 -I scripts/order_check.py` (only when a source page changes; it writes
  `order-check-stage4.json`, which the build reads)
- `python3 -I scripts/events_split.py` (only after `scripts/events.py`, which calls it too: the Hellfire Gala in five)
- `ORDER_CACHE=… python3 -I scripts/order_fixes.py` (John's order fixes, 27 Dec: `order-fixes.json`, which the build reads)
- `ORDER_CACHE=… python3 -I scripts/order_rule.py morrison-and-the-2000s /home/user/x-men` (the era's agreed orders, which
  the build reads; a stage's era is added to `RULE_ERAS` in `scripts/build_stage1.py`)
- `GCD_OFFLINE=1 MDB_OFFLINE=1 python3 -I scripts/dates.py`
- `XMEN_WORKBOOK=… GCD_OFFLINE=1 MDB_OFFLINE=1 python3 -I scripts/build_stage1.py /home/user/x-men`
- here: `git checkout origin/main -- data.js index.html sw.js`, then `python3 tools/build.py`

**The first test:** `node test/run.js` (2218 expected), then `python3 tools/verify_gate.py`.
