# Orphan classification — Phase 1 input

Companion to `ECOSYSTEM_REORG_PLAN.md`. Section 8.2 of that plan established *how many*
files in the two legacy repositories exist nowhere else. This document answers the
question Phase 1 step 1 actually asks: **what each orphan is, and what to do with it.**

Method: content-hash each legacy repository, compare against the union of its targets,
then read the surviving files and group them by what they are. Read-only pass; nothing
was moved.

Targets compared against:

- `COSYplatform-source` → `COSYplatform` + `COSYmanuals`
- `COSYlanguagesss` → the other eleven repositories

---

## Summary

| Repository | Files | Unique | Class (a) move | Class (b) regenerate | Class (c) junk |
|---|---|---|---|---|---|
| `COSYplatform-source` | 1,746 | 1,637 | ~300 | ~1,300 | ~40 |
| `COSYlanguagesss` | 2,455 | 1,951 | ~500 | ~1,100 | ~350 |

"Move" means content that must be re-homed before deletion. "Regenerate" means the file
is produced from a source that still exists, or is superseded by a newer owner.
"Junk" means caches, drafts with no consumer, and abandoned experiments.

Seven findings below are **live defects that need a fix regardless of this plan** and
are not merely reorganisation work. They are flagged in place.

Four rescues are executed and in review: `curriculums/` (COSYplatform PR #48),
`activities/`, `data/` and `docs/` (COSYplatform PR #49), and `cefr/`
(COSYplatform PR #50).

### Progress since the survey (2026-11-22)

A fresh content-hash sweep of `COSYplatform-source` against the other eleven
repositories now finds **1,437 unique files**, down from 1,637. The remaining unique
files are concentrated in `drafts/` (686), `lessons/` (604), `curriculums/` (58),
`scripts/` (26) and `shared/` (18).

The content pipeline has been re-homed to `COSYplatform`: `publish_to_supabase.js`,
`check-content-integrity.js`, `sanitize-student-lesson.js`,
`convert-session-to-lesson.py` and `batch-convert-english-sessions.py` are present and
byte-identical to the source copies. The publish and validate workflows are in
`COSYplatform`, and the publish workflow now installs dependencies and runs the
integrity, language and protected-key checks before it uploads anything. `COSYplatform/lessons/spoken-en`
holds 443 files; the seven missing source files are the French and Russian lessons
that were moved to `spoken-fr` and `spoken-ru`. The curriculum and grammar reference
trees are restored, and 756 legacy placeholder lessons now carry draft metadata.

A path-level comparison corrects the remaining blocker. Every one of the 604
`lessons/` paths and all 141 `curriculums/` paths already exist in `COSYplatform`. The
hashes differ because the platform copies are sanitized, not because content is
missing. The seven `spoken-en` files absent by path are the French and Russian lessons
that now live in `spoken-fr` and `spoken-ru`.

`templates/` and `teacher-guides/` have now been restored to `COSYplatform`; both were
listed in its migration map but never copied. They contain no protected keys.

What still blocks deleting `COSYplatform-source` is therefore:

- `student-workbooks/` — the JSON workbooks now have a protected, git-ignored home in
  `COSYplatform/student-workbooks/`. `scripts/seed-workbooks.js` splits each topic
  into `lessons` (`kind='workbook'`), sanitized `lesson_student_content`, and
  `lesson_protected` answer keys. `publish_to_supabase.js` skips the folder. The
  remaining step is to run the seed with Supabase credentials, then remove the public
  copy from `COSYplatform-source`. `workbook_data.js` is superseded and is not migrated.
- `drafts/` — generated output, reproducible from `build_all_modules.py`; do not
  migrate.
- The remaining build/test scripts, reports and fixtures — classify individually; none
  is student content.

---

## 1. `COSYplatform-source` (old `COSYplatform`)

1,637 unique files. Concentrated in `drafts/` (686), `lessons/` (604),
`curriculums/` (147), `reference/` (56).

### 1.1 `curriculums/` — 147 unique · **MOVE (urgent) — to `COSYplatform`**

**This is the most important finding in the pass, and it corrects the assumption in
the plan that `COSYmanuals` is the destination.**

`COSYmanuals/curriculums/` contains 96 JSON files, of which **83 are stubs** of this
form:

```json
{
  "source": "https://cosylanguages.github.io/COSYplatform/curriculums/ru/general/A1.json",
  "note": "canonical data lives in COSYplatform"
}
```

That URL **returns 404** — `COSYplatform` has never contained a `curriculums/`
directory (verified across all branches). The stub asserts `COSYplatform` is the
canonical owner; the only copy of the data is in `COSYplatform-source`. All 83 stub
paths exist there, so nothing is lost yet.

**The owner is `COSYplatform`, not `COSYmanuals`.** Three independent documents say so:

- `COSYplatform-source/docs/MIGRATION_MAP.md` records the migration **from
  `COSYmanuals` to `COSYplatform`** for exactly this tree
  (`curriculums/{iso}/{course_type}/{LEVEL}.json` → same path), with the legacy
  `curriculums/{english,french,italian,russian,greek}/` folders "skipped pending
  reconciliation".
- `COSYplatform/supabase/migrations/20261030000000_protected_content_schema.sql` opens
  with `-- Upstream Canonical Curriculum Owner: COSYplatform`.
- `COSYmanuals/README.md` calls `COSYplatform` the "canonical curriculum authority" and
  declares its own curriculum files read-only mirrors.

**This is a second live breakage, not just a preservation problem.** The live gateway
fetches the same dead path at runtime:

```js
// COSYlanguages/js/core/engine.js:1321  — loadCurriculum()
const standardPath = `https://raw.githubusercontent.com/cosylanguages/COSYplatform/main/curriculums/${lang}/general/${levelUp}.json`;
```

That URL returns 404, so course-preview curriculum data does not load on the gateway.

**One restore fixes both.** Putting the real files back into
`COSYplatform/curriculums/` resolves the 83 `COSYmanuals` stub pointers *and* the
gateway fetch. The 97 unique files that share a path with an existing `COSYmanuals`
stub are a straight stub → data replacement.

**Ownership is contested and needs a decision.** `COSYmanuals/CANON_SOURCE_OF_TRUTH.md`
names a third candidate: "`curriculum/en/general/*.json` in **COSYlanguages** is the
sole writable master copy". `COSYlanguages` has no such directory, so that policy is
stale — but it is a live written claim. Resolve the owner (recommended:
`COSYplatform`, per the two documents above) before moving 5.8 MB.

The remaining 50 unique files have no stub: `en/` (45), `_archive/` (25, of which 22
are archive-only), `_schema/` (1), and per-language `C1` files.

Do this **before** anything else in Phase 1: it fixes two live breakages and preserves
the only copy of the data.

### 1.2 `lessons/` — 604 unique · **SPLIT: 451 regenerate, 153 move**

Every one of the 450 `spoken-en/*.xml` files carries a provenance comment naming its
origin, e.g.:

```xml
<!-- source: https://raw.githubusercontent.com/cosylanguages/COSYevents/main/sessions/cinema-club/101-and-102-dalmatians.html -->
```

Checking all 450 against `COSYevents`: **445 origins still exist**. These files are
derived output from `scripts/convert-session-to-lesson.py`, and the converter is
present. They are class (b): regenerable, not unique content.

Three origins are gone (`template-quotes.xml`, `template-celebrate.xml`,
`template-mind.xml` — the session templates themselves, not real lessons), and two
reference `fixtures/` paths. These five are class (c).

The remaining **153 lessons are authored, not derived** — they carry no
`source:` comment. By directory:

| Directory | Files | What it is |
|---|---|---|
| `french-pronunciation/` | 59 | Authored pronunciation course |
| `general-english-a1/` | 32 | Authored entry (A1) course |
| `english-pronunciation/` | 30 | Authored pronunciation course |
| `russian-pronunciation/` | 16 | Authored pronunciation course |
| `general-english-a1/` | 8 | Authored A1 lessons |
| `introductory/` | 2 | Onboarding lessons |
| `english-c1/`, `english-b2/` | 2 + 2 | Authored C1/B2 lessons |
| `spoken-en/` | 2 | The two `fixtures/` outliers |

These 153 are class (a) and need a home. `COSYmanuals` has no `lessons/` directory, so
either it gains one or the authored lessons move to `COSYplatform`.

### 1.3 `drafts/` — 686 unique · **REGENERATE (mostly)**

`drafts/README.md` states plainly: "English-language skeleton templates generated for
general language course modules... placeholder quiz distractors and English structural
text... must never be served or published directly."

`scripts/build_all_modules.py` (161 KB) is the generator, and it writes exactly to
`drafts/blueprints/{course}/`. The output is 685 JSON files across five courses
(general-{english,french,greek,italian,russian}-a1), all reproducible from the
`curriculums/{lang}/general/A1.json` input.

Class (b), with one caveat: **the generator is the asset, not its output.** If
`curriculums/` is rescued (§1.1) and `build_all_modules.py` is kept, the 685 files
regenerate. Do not migrate 686 placeholder files.

### 1.4 `reference/` — 56 unique · **SPLIT — needs a decision**

Two different things share this tree.

**The portal** — `reference/{manuals,grammar,vocabulary}/README.md`. These are index
pages that deep-link out to `COSYmanuals` (`https://cosylanguages.github.io/COSYmanuals/manuals/{iso}/grammar/{level}/topics/{topic}.html`).
`MIGRATION_MAP.md` records them as "placeholder README created" for
"COSYlanguages (Separate migration)", so they belong to `COSYplatform` as the
platform-side portal.

**The lesson plans** — 53 CELTA-style unit plans under `reference/grammar/en/lessons/`
(`leadIn`, `meaningCheck`, `targetStructure`), plus two READMEs. These are authored
content, not portal pages. All 53 filenames match published
`COSYmanuals/manuals/en/grammar/*/topics/*.html` topics exactly (53 of 53), which
suggests `COSYmanuals` is the natural owner, but no generator or consumer references
them, so the link is by name only.

**Blocking contradiction.** `COSYmanuals/docs/MANUALS_MIGRATION_STATUS.md` states that
`reference-grammar/` and `curriculum/` belong to `COSYlanguages` and "remain live in
`COSYlanguages`". That is stale — `COSYlanguages` has never contained either directory
(checked across all history). Resolve the intended owner before moving.

### 1.5 `cefr/` — 17 unique · **MOVED (done — PR #50)**

The canonical CEFR master: `CEFR_Universal_Master.md`, `CHANGELOG.md`, `README.md`,
eight data files (`abilities`, `descriptors`, `functions`, `levels`, `meta`, `scales`,
`themes`, `toolkit`), five schemas, and `docs/repo-comparison-2026-09-30.md`.

`COSYdictionary` was the first guess, because it holds the ecosystem's taxonomy. The
directory's own README settles it against that guess:

> **COSYplatform/cefr is the canonical source for the CEFR reference.** Other
> repositories must treat copies as read-only mirrors and propose changes by Issue/PR
> here.

`COSYplatform` is the owner, and the directory is missing there — the same gap as
`curriculums/`. The build and validate tooling (`build-cefr-json.py`, `validate-cefr.js`)
is wired into the source repository's `validate` chain (`check:cefr`). Restored as
COSYplatform PR #50, verified by `build-cefr-json.py --check` (data already current)
and `validate-cefr.js` (all schemas and relational checks pass).

The three name collisions with `COSYdictionary` (`levels.json` in `taxonomy/`, `themes.json`
in `schemas/` and `taxonomy/`, `descriptors.json` under `vocabulary/{lang}/b2/`) are
between genuinely different files, so restoring to `COSYplatform` avoids the merge
hazard entirely.

### 1.6 `scripts/` — 35 unique · **SPLIT**

The build/convert/validate/publish toolchain: `build_all_modules.py`,
`convert-session-to-lesson.py`, `publish_to_supabase.js`, `validate-{cefr,curriculums,lessons}.js`,
`check-content-integrity.js`, and ~20 test scripts. `COSYplatform` has 15 scripts, none
of them these. Class (a) for the tooling — but only if the content it builds is kept.

`__pycache__/*.pyc` (2 files) are class (c).

### 1.7 `docs/` — 19 unique · **MOVED (done — PR #49)**

Architecture and specification documents: `CONTENT_MODEL.md`, `DATABASE.md`,
`MIGRATION_MAP.md`, `architecture.md`, `lesson-format-spec.md`,
`lesson-stage-taxonomy.md`, `schema-decision-brief.md`, `data-sources.md`, `i18n.md`,
`known-limitations.md`, `a1-unit-crosswalk.md`, `lesson-spec-a1-general.md`,
`roadmap-dedup-report.md`, `level-coverage-report.md`, `live-class-audit.md`,
`supabase-live-class.md`, `teacher-catalog-guide.md`, plus
`curriculum-enrichment-log.md` (175 KB) and `roadmap-lesson-resolution.json` (247 KB).

These describe `COSYplatform` itself ("COSYplatform Internationalisation",
"Supabase Live Classroom Integration", "CosyLanguages Platform Architecture"), so
`COSYplatform` is the owner — not `COSYmanuals`, as the plan first assumed. Restored
as COSYplatform PR #49.

Two filenames collide with existing `COSYmanuals/docs/` files
(`a1-unit-crosswalk.md`, `lesson-spec-a1-general.md`). They are genuinely
different documents of the same name, so there is no conflict — but note that a
later name-based dedup would wrongly merge them.

### 1.8 `shared/` — 18 unique · **SPLIT**

- `i18n/{el,en,fr,it,ru}.json` — these are **older** than `COSYplatform`'s (19.5 KB vs
  25 KB for `en.json`). Class (b): superseded.
- `js/cms-editor.js` — one of the six diverged copies already recorded in the plan
  (§3.3). Class (b): to be replaced by the single implementation in Phase 4.
- `js/{auth-guard,auth-sso,config,i18n,lang-switcher,lesson-resolver,progress,vocab-resolver}.js`
  — names match `COSYplatform/shared/js/`; content differs (older). Class (b).
- `templates/{curriculum,unit}-template.html`, `styles/style.css` — class (a)/(b) by
  whether `COSYmanuals/shared/templates/` already holds a newer copy (it holds
  `curriculum-template.html` and `unit-template.html`).

### 1.9 `supabase/` — 10 unique · **SUPERSEDED**

Nine numbered migrations (`0001`–`0009`) plus `schema.sql`. `COSYplatform` has 23
timestamped migrations that supersede this schema — the newer set declares itself
"Canonical Curriculum Owner: COSYplatform" and redefines the same tables
(`profiles`, `lessons`, `session_content`). Class (b): historical, keep only as a
migration-history record if wanted.

### 1.10 Remaining small groups

| Path | Unique | Class | Note |
|---|---|---|---|
| `templates/` | 6 | (b) | **Superseded, not orphan.** All six (`curriculum-template.html`, `unit-template.html`, `communication/{index,unit}-template.html`, `grammar/{lesson,roadmap}-template.html`) reference the dead pinned SHA `f59a291e`; `COSYmanuals/templates/` holds a same-named copy of each, newer, using the local split `tokens.css`/`base.css`/`components.css`/`layout.css` styles. Drop. |
| `roadmaps/` | 4 | (b) | **Superseded, not orphan.** `discussion-en-{a2,b1,b2,c1}.json` are empty stubs (`totalLessons` 0, 0, 0, 1); `COSYplatform` already holds the same four with 8, 28, 15 and 7 lessons, and the one source lesson id appears there. Drop. |
| `activities/` | 3 | (a) | `games.json`, `print.json`, `tools.json` — **moved (PR #49)** |
| `data/` | 2 | (a) | `conversion-map.json`, `platform-stats.json` — **moved (PR #49)** |
| `teacher-guides/` | 2 | (b) | **Superseded, not orphan.** `COSYmanuals/teacher-guides/` already holds both files in a newer form (split `tokens.css` styles, added wording); the source copies are older. Drop. |
| `reports/` | 3 | (b)/(c) | Two audit reports (point-in-time) + one `needs-review` note |

---

## 2. `COSYlanguagesss` (old `COSYlanguages`)

1,951 unique files (1,978 by the plan's count; the difference is files added to targets
since — chiefly the vocabulary import).

### 2.1 `vocabulary/` — 669 unique · **DONE**

Resolved. 5,532 entries imported into `COSYdictionary`, flagged `needs_review`
(plan §8.4, COSYdictionary PR #231). No further action; listed for completeness.

### 2.2 `project/` — 342 unique · **SPLIT: 13 move, 32 decide, ~290 junk**

Four subdirectories:

- **`project/docs/` (63 files)** — classified in plan §8.3: 13 unique/valuable to
  re-home, 32 audit reports to archive-or-delete, 2 superseded, 7 already rescued.
- **`project/scripts/` (167 files)** — 161 Python build scripts
  (`build_all_sessions.py`, `build_english_a1_grammar_manual.py`, and similar). These
  generated the *old* site's pages. Class (c) unless a specific script is still the
  only producer of content that survives; nothing in the sample is.
- **`project/tests/` (156 files)** — Playwright specs (`*.spec.ts`, `*.spec.js`) for the
  old site's pages. Class (c): they test routes that no longer exist.
- **`project/planning/` (9 files)** — notebooks and general planning. Class (c).

### 2.3 `images/` — 424 unique · **MOVE (selectively)**

Site imagery. Two groups:

- **Language-specific assets** (`images/{ba,br,de,es,pt,ru}/a1/*.png`, e.g. `to_be.png`)
  — vocabulary illustrations. `COSYdictionary` or the owning language page should take these.
- **Scene images** (`images/scenes/`, 13 files) — scene-match art: six named
  backgrounds stored without a file extension (`Cafe`, `City Street (outdoor hub)`,
  `Clothing Boutique`, `Living Room (Home Hub)`, `Park & Nature`,
  `Seasons Window View (bedroom window portal)`), one `market-sub-scene-...` file, one
  `apartment.png`, and five UUID-named `.jpg` files. `COSYgames` owns `scene-match/`
  and `data/scenes/` (24 JS descriptors) but holds **no scene images at all** — its
  only image is a logo. Class (a) → `COSYgames` (or `COSYworld`, which does hold
  `assets/images/scenes/`).
- Plus `cosyexamchallenge.png`, `cinema-club-*.png` and similar one-off art.

Class (a) for the scene and language sets; the rest needs eyeballing per file.

### 2.4 `blog/` — 148 unique · **MOVE (no owner today)**

A complete blog: 30+ published posts, translated variants
(`top-100-a1-{breton,tatar,georgian,...}.html`), `posts.json`, `guides.json`,
`audio-scripts/`, a design system, and its own CSS.

Overlap with the other repositories is negligible: 3 of 151 files appear in
`COSYmagazine`, 0 in `COSYlanguages`, 0 in `COSYpractice`. So this is genuinely
homeless content. `COSYmagazine` is the closest owner (it is the publishing product),
but the blog is not currently part of it.

Class (a) — but **this needs a decision, not just a move**: either the blog is adopted
by `COSYmagazine`, or it is declared retired and dropped. It should not silently vanish
with the repository.

### 2.5 `languages/` — 61 unique · **MOVE (selectively)**

Per-language landing pages (`{lang}/index.html`, `pronunciation.html`,
`curriculum.html`, `vocabulary.html`, `grammar.html`) for 15 languages, plus
`coming-soon.html`.

`COSYlanguages/languages/` holds 31 files with a different structure (flat
`{lang}.html` plus a `ru/` directory). The legacy set is more complete for the
languages it covers. Class (a), but this is the gateway's own content and overlaps
`COSYlanguages` directly — reconcile rather than copy.

### 2.6 `docs/` — 36 unique · **MOVE**

Strategic and process documents: `ECOSYSTEM_ARCHITECTURE.md`,
`ECOSYSTEM_MIGRATION_BLUEPRINT.md`, `CONTENT_ARCHITECTURE.md`,
`cosy-languages-route-inventory.json`, `proposed-migration-map.json`,
`ecosystem-inventory.json`, `ecosystem-duplicate-candidates.json`,
`design-tokens.md`, `passport-schema.md`, `BLOG_*.md` (3),
`PAID_CONTENT_AUDIT.md`, `PREMIUM_COURSES_DIFF.md`, `PR_TRIAGE.md`, and others.

`COSYlanguages/docs/` holds a single file. Class (a) → `COSYstudio` for ecosystem
documents, `COSYmagazine` for the `BLOG_*` set.

### 2.7 `sounds/` — 37 unique · **DECIDE**

`sounds/draft{1..37}.mp3`. Named "draft", no index, no references found. Class (c) by
name; worth one listen before deletion.

### 2.8 `js/` — 32 unique · **SPLIT**

`js/core/` (`engine.js`, `linguistics.js`, `morphology.js`, `i18n.js`, `config.js`,
`auth-sso.js`), `js/pages/`, `js/data/`, `js/i18n/`, `js/utils/`. The linguistics and
morphology engines are the interesting part and may have no equivalent elsewhere.
Class (a) if `COSYtools` or `COSYpractice` has no equivalent; otherwise (b).

### 2.9 `print-studio/` — 7 unique · **MOVE**

`print-{cards,zine,box,boardgame,grammar}.html`, `monthly-zine-issue-1.html`,
`package.json`. These are the *drifted* copies the plan records in §3.3 (Print Studio
exists in both `COSYlanguages` and `COSYlanguagesss`, and the two differ). The plan
already earmarks Print Studio for `COSYstudio/studios/` in Phase 3. Class (a) — but
reconcile the drift first; `print-grammar.html` exists only here.

### 2.10 Remaining small groups

| Path | Unique | Class | Note |
|---|---|---|---|
| `data/` | 37 | (a) | `a1_benchmark.json`, `a2_benchmark.json`, `courses/*.json`, per-language index files |
| `scripts/` | 46 | (b) | Build scripts for the old site; superseded |
| `tests/` | 23 | (c) | Tests for retired routes |
| `css/` | 15 | (b) | `base.css`, `layout.css` copies already recorded as duplicated |
| `templates/` | 10 | (a) | `blog-post-template.html`, `communication/`, `grammar/` |
| `courses/` | 7 | (a) | Course definitions |
| `apps/` | 6 | (c) | Unreferenced experiments |
| `hybrid/` | 5 | (b) | Superseded by current gateway |
| `shared/` | 5 | (b) | Older copies of shared assets |

---

## 3. Live defects found in this pass

These are not reorganisation work. They are broken today.

1. **The canonical curriculum data is missing from its owner.** `COSYplatform` has no
   `curriculums/` directory, so the path its own migration map and Supabase schema
   designate as canonical returns 404. The only copy (5.8 MB, 144 files, 14 languages)
   is in `COSYplatform-source`, which is scheduled for deletion.

2. **83 broken curriculum pointers in `COSYmanuals`.** Its curriculum files are stubs
   aimed at the same 404 (§1.1).

3. **The live gateway cannot load curriculum data.** `COSYlanguages/js/core/engine.js`
   fetches `raw.githubusercontent.com/cosylanguages/COSYplatform/main/curriculums/…`,
   which returns 404, so course-preview curriculum data fails to load.

   Defects 1–3 are one root cause and one fix: restore the tree into `COSYplatform`.
   That is the single highest-value action in Phase 1.

4. **The dead pinned imports** already recorded in plan §8.1 (19 files pinned to
   `f59a291e…`, 2 to `ba14a13d…`, 1 placeholder SHA). Confirmed still present. The
   five in `curriculums/` were fixed by PR #48; the rest remain.

5. **Three documents disagree on curriculum ownership.**
   `COSYplatform-source/docs/MIGRATION_MAP.md` and the `COSYplatform` Supabase schema
   say `COSYplatform`; `COSYmanuals/CANON_SOURCE_OF_TRUTH.md` says `COSYlanguages`
   (which has no such directory, so the claim is stale). Two say `COSYplatform`, and
   the code that consumes the data fetches from `COSYplatform`, so `COSYplatform` is
   the owner. The stale document should be corrected.

6. **A second stale ownership claim.** `COSYmanuals/docs/MANUALS_MIGRATION_STATUS.md`
   says `reference-grammar/` and `curriculum/` "remain live in `COSYlanguages`". Neither
   directory has ever existed there, so this blocks the `reference/` rescue (§1.4) and
   should be corrected.

7. **A second directory missing from `COSYplatform`.** `cefr/` declares itself canonical
   for `COSYplatform` but is absent here, the same gap as `curriculums/`. Its build and
   validate scripts are missing too. Restored by PR #50.

---

## 4. Recommended order for Phase 1 step 2

1. **Restore `curriculums/` into `COSYplatform`** (§1.1) — fixes three live breakages
   from one root cause. **Done, in review as PR #48.**
2. **Rescue the platform's own content** — `activities/`, `data/`, `docs/` (§1.7, §1.10).
   **Done, in review as PR #49.**
3. **Restore `cefr/` into `COSYplatform`** (§1.5). **Done, in review as PR #50.**
4. **Decide the owner of `reference/`** (§1.4) — the 53 English lesson plans, blocked
   by the stale `COSYmanuals/docs/MANUALS_MIGRATION_STATUS.md` claim.
5. **Rescue the 153 authored lessons** (§1.2) — needs a decision on the owning repo.
6. **Rescue scene and language images** (§2.3).
7. **Rescue the blog** (§2.4) — needs an owner decision.
8. **Rescue strategic docs** (§2.6) and the remaining small groups.
9. **Drop** the regenerable sets (`drafts/`, derived lessons, superseded i18n and
   Supabase schema, the stub roadmaps, the older teacher-guides and templates) and the
   junk (`__pycache__`, old tests, planning notes).

Steps 4, 5 and 7 need a decision before they can be executed. Everything else is
mechanical once the target repository is agreed.

`scripts/` (§1.6) is not a standalone step: the CEFR pair is restored with `cefr/`
(PR #50), and the remaining build/validate scripts move with the content they build —
`build_all_modules.py` with the curriculum, `validate-curriculums.js` with the
curriculum, and so on. They should not move ahead of their content.
