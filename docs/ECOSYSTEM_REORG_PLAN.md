# COSY Ecosystem Reorganisation Plan

Status: **proposal — approved; Phase 1 rescues executed and merged.**
Owner: founder.
Last surveyed: 2026-11-17 (all 13 repositories under `cosylanguages/`, read-only).
Last updated: 2026-11-17 (Phase 1 rescues merged; two plan corrections, sections 8.6–8.7).

Nine changes outside this document have been made, all scoped to Phase 1:

- The `COSYlanguagesss` vocabulary import into `COSYdictionary` is done (section 8.4).
- The files damaged by the lossy rescue in `COSYmanuals` have been repaired (section 8.3).
- The orphan classification is written (`docs/ORPHAN_CLASSIFICATION.md`).
- The canonical `curriculums/` tree is restored to `COSYplatform` (section 8.5).
- The grammar reference and its schemas are restored to `COSYplatform` (section 8.6).
- The 153 authored lessons are restored to `COSYplatform`, sanitized (section 8.6).
- The three derived lessons `classroom.html` pointed at are restored, sanitized, so all
  nine classroom lesson options resolve (section 8.6).
- The scene art is rescued into `COSYgames` (section 8.6).
- The legacy blog is adopted into `COSYmagazine` (section 8.6).

One further project is scoped but **not** started: bringing the session converter up to
the stored lessons, so the `spoken-en` set can be regenerated safely (section 9). Until
then those artifacts are authoritative and must not be regenerated.

**Two plan corrections found while scoping section 9, both material:**

- **`COSYplatform-source` is the live content factory, not stale legacy** (section 8.7).
  It holds the converter, the sanitizer, the publisher, the validators and 450 lessons.
  Its deletion is now blocked, and the Phase 1 deletion order is reversed.
- **Regeneration would be a downgrade, not a refresh** (section 8.6). The converter is
  behind the artifacts it nominally produces.

Everything else below is a proposal. No studio, schema, or site has been moved or
deleted.


---

## 1. Purpose

The ecosystem grew to 13 repositories with no shared ownership of the things they
all duplicate. This document records what is actually there, proposes one target
layout, and sets an order of work that is safe to run one repository at a time.

It does not propose a rewrite. Every step below is either a deletion of dead
weight or a move of existing, working files.

---

## 2. The decision that has to come first

Right now the ecosystem is 13 separate repositories. The question is how much to
change that.

**Option A — keep 13 repositories, clean up what is inside them (recommended).**
Each product keeps its own repository and its own live website. We only fix the
duplication: the six copies of the CMS editor become one, the copied CSS files become
one, and the studios move into `COSYstudio`. Nothing about how the sites are served
changes, and no URL changes.

**Option B — merge everything into one big repository.**
One repository holding all the products in subfolders. It removes duplication
completely, but every product's website would have to be rebuilt and redeployed from
the new location, all 13 repositories would need migrating at once, and it breaks the
current rule that each thing lives in the repository that owns it. It is a much bigger
and riskier job for a similar end result.

Recommendation: **Option A.** It fixes the real problems (duplication and drift) with
work that can be done one repository at a time and checked as it goes.

In plain terms: Option A is "tidy the house". Option B is "knock down the house and
rebuild it".

---

## 2b. Who owns the shared layer

"Shared layer" means the files that more than one product needs: the design tokens,
the base CSS, the CMS editor, the studio kernel.

Today nobody owns them. That is the actual problem. Each repository keeps its own
copy, so there are six CMS editors, four `base.css` files, and so on. When one copy is
fixed, the others are not. That is why the six CMS editors have all drifted apart.

"Who owns it" just means: **when a shared file needs a change, whose pull request is
it, and who approves it?** Somebody has to be the owner, or the copies drift again.

The proposal is that `COSYstudio` owns them, and the work is: move each shared file
there once, then have the products use that one copy instead of keeping their own.

This is a process question, not a technical one. It needs one name: the person who
reviews changes to shared files. It can be you. If there is only one maintainer, the
answer is simply "the founder", and this decision is already made.

---

## 3. Current state (evidence)

### 3.1 Repository inventory

| Repository | Size | Files | Pages | Last push | Notes |
|---|---|---|---|---|---|
| COSYstudio | 364K | 16 | yes | 2026-10-29 | Spec only: no UI, no CI |
| COSYdictionary | 68M | 2432 | yes | 2026-11-17 | Canonical datasets |
| COSYevents | 62M | 1148 | yes | 2026-11-16 | Events Studio |
| COSYgames | 19M | 411 | yes | 2026-11-12 | 20 games + CMS editor |
| COSYlanguages | 5.5M | 172 | yes | 2026-11-16 | Gateway (source of truth) |
| COSYlanguagesss | 333M | 2460 | yes | 2026-11-12 | **Legacy** — old COSYlanguages, planned for deletion |
| COSYmagazine | 24M | 464 | yes | 2026-11-16 | Magazine Studio |
| COSYmanuals | 84M | 5466 | yes | 2026-11-16 | Manuals Studio |
| COSYplatform | 5.9M | 233 | yes | 2026-11-17 | Lesson Studio (app) |
| COSYplatform-source | 33M | 1749 | **no** | 2026-10-15 | **Live content factory** — see 8.7; NOT stale legacy |
| COSYpractice | 43M | 474 | yes | 2026-11-16 | Practice engine |
| COSYtools | 83M | 856 | yes | 2026-11-16 | Reference engines |
| COSYworld | 15M | 245 | yes | 2026-11-12 | Open-world RPG |

### 3.2 Studios

Six real authoring studios exist, in five different shapes, with no shared contract.

| Studio | Repository | Entry point | Core files | Lines | Who may use it | How it publishes |
|---|---|---|---|---|---|---|
| Events Studio | COSYevents | `studio.html` | `shared/js/studio.js`, `styles/studio.css` | ~5,140 | founder/admin/owner | Export JSON/MD, then a GitHub Action opens a PR |
| Lesson Studio | COSYplatform | `lesson-studio.html` | `shared/js/lesson-studio.js`, `studio-games.js`, `studio-media.js`, `shared/css/lesson-studio.css` | ~5,450 | signed-in teacher | Draft and publish to a course through Supabase |
| Studio Results | COSYplatform | `studio-results.html` | inline + Supabase RPC | ~86 | teacher | Read-only analytics |
| Manuals Studio | COSYmanuals | `shared/studio/studio.html` | `manual-studio.js`, `manual-core.js`, `manual-studio.css` | ~640 | local only | Publishes nothing; exports files |
| Magazine Studio | COSYmagazine | `editor.html` | `js/editor.js`, `editor-blocks.js`, `issue-studio.js`, `cms-auth.js` | ~470 + editor | founder/admin/owner | Build to static pages, in-browser PDF upload |
| Print Studio | COSYlanguages **and** COSYlanguagesss | `print-studio/` | `print-cards.html`, `print-zine.html`, `print-box.html`, `print-boardgame.html`, `print-grammar.html` (sss only) | ~1,715 / ~2,151 | none (static) | Browser print, pulls live COSYdictionary |

`COSYstudio` is the intended central home for these. Today it holds the ULO schema
(`schemas/ulo.schema.json`, `schemas/blocks.schema.json`) and roughly 350 lines of
TypeScript (types, CID helper, validator, transformer). It has no HTML and no CI.
Its README describes twelve modules and twenty-one AI actions that do not exist yet.

### 3.3 Duplication found

Verified by content hash.

| File | Copies | Are they identical? | Repositories |
|---|---|---|---|
| `cms-editor.js` (Founder visual CMS) | 6 | **No — all six differ** | COSYevents, COSYgames, COSYmanuals, COSYplatform, COSYplatform-source, COSYtools |
| `studio-core.js` (studio kernel) | 2 | Yes (md5 `9f4293bd…`) | COSYmagazine, COSYmanuals |
| `base.css` | 4 | Yes | COSYlanguages, COSYlanguagesss, COSYmagazine, COSYpractice |
| `layout.css` | 3 | Yes | COSYlanguages, COSYmagazine, COSYpractice |
| `cosy-icons.css` | 4 | Yes | COSYevents, COSYgames, COSYtools, COSYworld |
| `design-tokens.css` | 2 | Yes | COSYevents, COSYworld |
| `tokens.css` | 2 | Yes | COSYplatform, COSYplatform-source |
| `vocab-resolver.js`, `ui-toast.js`, `lazy-script.js`, `tools-resolver.js`, `manuals-resolver.js`, `irregular-verbs.js` | 2 | Yes | COSYplatform, COSYplatform-source |
| `curriculums/*.js`, `workbook_data.js`, `vocabulary-template.js` | 2 | Yes | COSYmanuals, COSYplatform-source |
| Print Studio pages | 2 | **No — drifted** | COSYlanguages, COSYlanguagesss |
| `cosy-tokens.css` | 3 | **No — three different files** | COSYgames, COSYtools, COSYworld |

The six `cms-editor.js` copies are the largest single problem: about 2,200 lines of
duplicated authentication and HTML-sanitisation logic, all writing to the same
Supabase table `cms_page_overrides`, and each copy drifting on its own. This is a
security-sensitive surface (role checks, key validation, sanitisation), so divergence
here is a risk, not just untidiness.

### 3.4 Structural problems

1. **`COSYstudio` is a plan, not a product.** It cannot absorb anything yet.
2. **`COSYlanguagesss` is the old `COSYlanguages`.** It is a near-duplicate gateway
   with its own Pages site and is planned for deletion. `COSYlanguages/AGENTS.md`
   already flags it as out-of-band. Because it is a superset snapshot, it also holds
   copies of content owned elsewhere — it shares hundreds of files with
   `COSYpractice` (for example the whole confusion-pair set) and one file with
   `COSYmanuals`. Deletion must therefore be preceded by a sweep for anything that
   exists only there.
3. **`COSYplatform-source` is not stale legacy — it is the live content factory.** The
   plan first called it "the old `COSYplatform`, stale, planned for deletion". That was
   wrong and dangerous. It holds the content-production pipeline that the current
   `COSYplatform` does not: `scripts/convert-session-to-lesson.py`,
   `scripts/batch-convert-english-sessions.py`, `scripts/sanitize-student-lesson.js`,
   `scripts/validate-lessons.js`, `scripts/publish_to_supabase.js`, and three active
   workflows (Validate, Publish, Pages). It also holds 450 of the 451 `spoken-en`
   lessons. `COSYplatform` has no publish workflow and no sanitizer at all. Deleting
   this repository first, as the plan's Phase 1 ordering proposed, would destroy the
   pipeline and the content together. Section 8.7 records the evidence and the corrected
   ordering.
4. **The studio kernel is vendored, not shared.** `studio-core.js` says so in its
   own header.
5. **Design tokens are copied** rather than imported, and three of the copies have
   already diverged.
6. **The one shared-import mechanism that exists is under-used.** COSYplatform-source
   imports `cosy-tokens.css` and a logo from a pinned COSYlanguages commit
   (`raw.githubusercontent.com/.../f59a291e…`). That is the right pattern; almost
   nothing else follows it.

---

## 4. Target architecture (Option A)

One shared layer, in `COSYstudio`.

The important correction: **studio access is not controlled by where the code lives.**
Every studio is reached only by a signed-in founder, and the gate is Supabase — a
founder login plus row-level security (`is_founder` policies, present across the
studio migrations). `studio-core.js` states this in its own header: "The real gate for
publishing is always the database (row level security)."

So moving studio code into `COSYstudio` does not change who can use a studio. The
files may be publicly readable and it would still be safe, because the data behind
them is not. This removes the need for any public/private split of the studios.

### 4.1 One caveat, and only one

If the `COSYstudio` repository is private, then a public page cannot import a file
from it (a browser cannot read `raw.githubusercontent.com` for a private repo).

That matters for exactly one thing: the handful of assets that *public* pages load —
design tokens and base CSS. Those must stay in a public repository. `COSYlanguages`
is public, already serves them, and is the natural home.

Everything else — studios, schemas, the studio kernel — has no public consumer, so it
can live in `COSYstudio` either way.

| Layer | Repository | Owns |
|---|---|---|
| Shared platform | **COSYstudio** | Studios, ULO and block schemas, studio kernel, content pipeline tooling |
| Public shared assets | COSYlanguages | Design tokens, base CSS, shared components |
| Gateway | COSYlanguages | Hub, placement quiz, course catalogue |
| Products | practice, tools, games, events, magazine, manuals, world, platform | Their own content and engines |
| Data | COSYdictionary | Canonical datasets |

Every product keeps its own repository, its own Pages site, and its own URL. Each
shared file gets exactly one home.

---

## 5. Migration plan

Ordered so that each step is independently reviewable and reversible. Steps 0 and 1
carry no functional risk.

### Phase 0 — Freeze and document (no code moves)
- Land this document.
- Add a one-page "where does X live?" decision table to each affected README so the
  boundary is written down before anything moves.

### Phase 1 — Delete the legacy repositories
Both legacy repositories are decided for deletion. They are **not** duplicates of their
replacements, so deleting them blind would lose content. An orphan sweep was run and
the results are in section 8.2.

The finding: of 1,747 files in `COSYplatform-source`, 1,638 exist nowhere else in the
target repositories. Of 2,460 files in `COSYlanguagesss`, 1,978 exist nowhere else.
These are not stray copies; they are content with no current home.

Each repository gets the same treatment.

1. **Classify the orphans.** Split them into (a) content that should move, (b)
   generated output that can be regenerated, and (c) genuine junk. Only (a) is work.
   The `project/docs/` pass is done and is recorded in section 8.3.
2. **Re-home the keepers.** Move each into the repository that owns that content now,
   as its own reviewed change. `COSYmanuals/docs/from-cosylanguages/` is the precedent;
   section 8.3 records that this rescue was partly lossy and that the damage has since
   been repaired.
3. **Archive, then delete.** Archive first so the repository becomes read-only and its
   Pages URL keeps resolving; delete only after an agreed period and a link check.

The vocabulary import that previously blocked this phase is done (section 8.4), so
`COSYlanguagesss` no longer needs to be held back for it. What remains is the
classification of its non-vocabulary orphans.

Order: `COSYlanguagesss` first (it has a Pages site, so it needs the archive window),
then `COSYplatform-source` **last, and only after its pipeline and content have been
moved to `COSYplatform`** (section 8.7). The original ordering had this backwards: it
put `COSYplatform-source` first on the reasoning that it had no Pages site. But its value
is the content factory it holds, not a URL, and `COSYplatform` cannot yet produce or
publish content without it.

This is the largest clarity win, but it is **not** the lowest-risk step, because it
depends on classifying roughly 3,600 files. One pass (`project/docs/`) is done; the
rest is the real work of this phase.

### Phase 2 — Make the shared layer real
- Move `studio-core.js` into `COSYstudio/packages/studio-core`, with the existing
  tests from `COSYmagazine/tests/test_studio_core.mjs`.
- Keep the ULO and block schemas beside it.
- Leave the public shared assets (design tokens, base CSS) in `COSYlanguages`, which is
  public and already serves them. They cannot move to a private `COSYstudio`, because
  public pages load them.
- Add a CI check that every pinned URL resolves, so a dead pin cannot be committed
  again (see section 8.1).

### Phase 3 — Consolidate the studios
Move the studios into `COSYstudio/studios/<name>/` behind one entry page. Order,
easiest first:

1. **Print Studio** — already earmarked for this move by the repository's own audit
   (`DUP-003`, `ARCH-01`). Static, no backend, lowest risk.
2. **Manuals Studio** — local-only, publishes nothing, already depends on the kernel.
3. **Magazine Studio** — already depends on the kernel.
4. **Events Studio** — self-contained, publishes through a GitHub Action.
5. **Lesson Studio** — last, because it is coupled to the platform's Supabase schema
   and student pages.

### Phase 4 — Collapse the CMS editors (highest value)
Replace the six `cms-editor.js` copies with one implementation in
`COSYstudio/packages/cms-editor`, imported by pinned URL. Before replacing, reconcile
the six behaviours into one contract (role set, key pattern, sanitisation rules) and
port the strictest checks. This step removes roughly 1,800 lines and closes a real
security divergence.

### Phase 5 — Guards
- Add a CI check in each repository that fails when a shared file is copied back in
  instead of imported.
- Add the same pinned-URL check COSYgames already has (`tests/site-urls.test.js`),
  which already guards against mistyped site names such as `COSYlanguagesss`.

---

## 6. Open decisions (blocking)

1. **Option A or Option B?** Section 2. Recommendation: A.
2. **Legacy deletion window**: how long should an archived repository sit read-only
   before it is deleted? Section 5, Phase 1.
3. **The 32 audit reports** in `COSYlanguagesss/project/docs/audits/`: archive them, or
   delete them? Section 8.3.
4. **How should the content factory move?** `COSYplatform-source` holds the pipeline and
   450 lessons that `COSYplatform` needs (section 8.7). Decide whether to move the
   pipeline into `COSYplatform`, or to keep a publishing repository separate and
   deliberate. This blocks the `COSYplatform-source` deletion.

Resolved:
- **Vocabulary import** — done. 5,532 entries that existed only in `COSYlanguagesss` are
  now in COSYdictionary, flagged `needs_review`. This cleared the blocker on deleting the
  legacy repository. Section 8.4.
- `COSYlanguagesss` is the old `COSYlanguages`, and is planned for deletion.
- `COSYplatform-source` is **not** simply the old `COSYplatform`. It is the live content
  factory, and its deletion is blocked until the pipeline and lessons move (section 8.7).
- **Studio access is gated by Supabase, not by repository location.** Every studio is
  reached only by a signed-in founder, enforced by `is_founder` row-level security.
  Section 4 reflects this: no public/private split of the studios is needed.
- **Shared-layer ownership**: if the founder is the only maintainer, the founder owns
  it, and this is already decided. Section 2b.

---

## 7. Non-goals

- No rewrite of any studio's behaviour. Phase 3 moves files; it does not redesign them.
- No change to public URLs. Products keep their Pages sites throughout.
- No change to linguistic data or its schemas.
- No new repository unless a decision in section 6 requires one.

---

## 8. Risks

| Risk | Mitigation |
|---|---|
| Pinned-URL imports break if the commit is gone | Import by immutable commit SHA and check it resolves in CI. See section 8.1 |
| A private repo is imported by a public page | Keep the public assets (tokens, base CSS) in `COSYlanguages`; never import those from `COSYstudio` if it is private |
| Archiving a repository breaks inbound links | Diff and grep for inbound links first; archive (not delete) so URLs keep resolving |
| The six CMS editors have real behavioural differences | Reconcile into one contract and port the strictest checks before replacing |
| Moving studios breaks their Supabase coupling | Move Lesson Studio last, after the shared package boundary is proven |
| Two repositories both claim the same content | Decide which repository owns that content in Phase 1, before any move |

### 8.1 Live findings that need a fix regardless of this plan

**Dead pinned imports.** Nineteen files import from COSYlanguages commit
`f59a291e8929a116b0c7d96505d67da7c16b287a`, which no longer exists (the API returns
`422`). Two files also import from `ba14a13d3c32e84f5c8ebbabd2d8b85c060d04a4`, which
is equally dead. One further file references a placeholder SHA
(`a1b2c3d4…abcdef…`) that never existed.

Impact today is limited, because every affected file sits in a legacy repository
(`COSYlanguagesss`) or in template and curriculum files inside `COSYplatform-source`.
But section 8.7 shows `COSYplatform-source` is live, so those templates are not safely
dormant, and it is the exact failure mode the pinned-URL pattern is supposed to avoid —
live in the plan's own recommended mechanism.

The comment-only references have since been removed (COSYmanuals PR #110); the
`COSYmanuals` bootcamp pages use relative imports that all resolve. The remaining dead
imports are the real ones in the legacy repositories, which Phase 1 disposes of.

The lesson is that a pinned SHA must be verified at the moment it is written and
checked by CI thereafter. Phase 5 should include a check that every pinned URL
resolves.

**`COSYstudio` is public with Pages enabled.** The repository is `public`, Pages is
enabled, and `https://cosylanguages.github.io/COSYstudio/` returns `200`. This is
harmless for the studios, because they are gated by Supabase rather than by repository
visibility. It is worth confirming it is intended, since the repository is described as
founder-only. Making it private is safe as long as the public shared assets (tokens and
base CSS) live in `COSYlanguages`, per section 4.1.

### 8.2 Orphan sweep results (Phase 1 input)

Each legacy repository was compared to its replacement set by content hash. "Truly
unique" means the file's content appears nowhere in the target repositories, under any
path or name.

**`COSYplatform-source` (1,747 files) vs `COSYplatform` + `COSYmanuals`:**

| Class | Files |
|---|---|
| Content exists elsewhere (moved or renamed) | 109 |
| **Content exists nowhere else** | **1,638** |

Unique content is concentrated in `drafts/` (686), `lessons/` (604), `curriculums/`
(147) and `reference/` (56).

The `lessons/` case is concrete. `COSYplatform-source/lessons/` holds 604 files;
`COSYplatform/lessons/` holds 62. **They share zero filenames** — the 604 are not
copies, they are a separate body of lesson material, mostly XML and JSON lessons for
English and Russian. They also carry a provenance trail: each XML header names its
origin, for example `source: .../COSYevents/main/sessions/debatable-relatable/4-day-work-week.html`.

**`COSYlanguagesss` (2,460 files) vs the other seven repositories:**

| Class | Files |
|---|---|
| Content exists elsewhere | 482 |
| **Content exists nowhere else** | **1,978** |

Unique content is concentrated in `vocabulary/` (690), `images/` (424), `project/`
(343) and `blog/` (148).

Two of these need a decision rather than a move:

- `vocabulary/` (690 files) overlaps `COSYdictionary/vocabulary/` (1,750 files), which
  suggests COSYdictionary already owns this data and the legacy copy is an earlier state.
- `project/docs/` (57 files) holds strategic documents, several of which were already
  rescued into `COSYmanuals/docs/from-cosylanguages/`. The rest are candidates for the
  same treatment.

The sweep is reproducible: index each repository by content hash, then compare the
legacy set against the union of its targets.

### 8.3 Classification pass: `project/docs/` (57 files)

The 57 documents in `COSYlanguagesss/project/docs/` were classified by reading each
one and checking whether its subject already has an owner.

| Class | Count | Action |
|---|---|---|
| Already rescued | 7 | None — copies already exist in `COSYmanuals/docs/from-cosylanguages/` |
| Unique, valuable | 13 | Re-home to the owning repository |
| Audit reports | 32 | Archive under `COSYdictionary/reports/archive/`, or delete |
| Superseded | 2 | Delete |
| Mangled during rescue | 1 | **Repaired** — see below |

**Unique, valuable (13) — re-home these:**

| Document | Owning repository |
|---|---|
| `THEMES.md` | COSYdictionary (it already holds `theme-domain-regional-audit`) |
| `SCHEMA.md` | COSYdictionary (word ID format) |
| `UNIFIED_VOCABULARY_TAXONOMY_AND_SCENE_MATCH_MATRIX.md` | COSYdictionary |
| `CONTENT_ARCHITECTURE.md` | COSYlanguages (current copy differs from the legacy one) |
| `LANGUAGES.md` | COSYlanguages (language registry) |
| `ROADMAP.md` | COSYlanguages (consolidated master roadmap) |
| `MULTI_REPO_MIGRATION_ARCHITECTURE.md` | COSYstudio (ecosystem architecture) |
| `DEEP_REPOSITORIES_COMPARISON_AND_MIGRATION_MANIFEST.md` | COSYstudio |
| `REPOSITORIES_DECOUPLING_AND_DATA_SYNC_GUIDELINES.md` | COSYstudio |
| `PRACTICE_UX_UI_DESIGN.md` | COSYpractice |
| `B1_PLUS_CURRICULUM_POLICY_AND_READINESS.md` | COSYmanuals |
| `COSYMANUALS_PRACTICE_BUTTONS_SPECIFICATION.md` | COSYmanuals (already present and repaired — see below) |
| `SCENE_MATCH_A1_OPEN_WORLD_AND_IMAGE_PROMPTS.md` | COSYgames (owns `scene-match/`) |

**The rescue was partly lossy, and the loss was larger than first recorded.** A full
re-audit of all 24 files in `COSYmanuals/docs/from-cosylanguages/` was run against the
originals in `COSYlanguagesss`, comparing both byte-for-byte and after whitespace
normalisation. The result:

| Finding | Count | Detail |
|---|---|---|
| Byte-identical to the legacy original | 9 | The copy was clean |
| Differs from the original only by an internal path reference | 2 | Harmless; a link gained an `active/` segment |
| Unique — no legacy original exists | 11 | Authored in `COSYmanuals`; nothing to compare |
| Whitespace-mangled | 2 | Listed below |

The two mangled files were `project/docs/COSYMANUALS_PRACTICE_BUTTONS_SPECIFICATION.md`
and `grammar/GRAMMAR_STANDARD.md`. Both had all whitespace removed, so each became a
single long line (0 newlines), and their URLs lost their slashes
(`https:cosylanguages.github.ioCOSYlanguagespractice`). This confirms the copy step was
not reliable, which is why a full re-audit was worth running.

**Both have been repaired.** Each was rebuilt from the intact earlier revision in git,
aligning the damaged text against the revision with whitespace and slashes ignored, then
re-inserting the spacing and structure from the revision. `GRAMMAR_STANDARD.md` had no
single intact ancestor, so it was rebuilt from three references; 62.3% of its characters
were recovered and the remainder (a later revision's new content) was left as recovered
prose. `COSYMANUALS_PRACTICE_BUTTONS_SPECIFICATION.md` matches its original byte-for-byte
after normalisation.

**Nine further files were damaged by the same commit** (`51688390d5`), which is not
mentioned in the original plan because the sweep that found it ran later. They are
`docs/PLATFORM_CONTENT_OVERLAP.md`, the three `templates/*-template.html`, the three
`shared/templates/*-template.html`, `templates/lesson-plan-template.md` and
`teacher-guides/lesson-plans/lesson-plan-template.md`. These files carried the same
damage — whitespace removed and forward slashes dropped, so `</title>` had become
`<title>` and `../shared/styles/style.css` had become `..sharedstylesstyle.css`. Each was
rebuilt from its intact earlier revision, then the script block and inline-code backticks
that only exist in the newer revision were re-inserted. Recovery was 94.9–100% of
characters, and every rebuilt HTML file has balanced tags.

Verified after repair: the repository's own `check-internal-links.mjs` reports exactly the
same 865 findings as before the repair (no new breakage, and the rebuilt asset paths now
resolve), and `check_raw_dumps.py` passes.


### 8.4 The vocabulary risk — resolved

`COSYlanguagesss/vocabulary/` was not redundant. `COSYdictionary` had already classified this
content (`COSYdictionary/reports/LEGACY_CLASSIFICATION.md` and
`COSYLANGUAGES_ONLY_ENTRIES.csv`, 6,229 entries classified as `dictionary-word` or
`phrase/idiom`), which showed COSYdictionary is the intended owner, but the import was never
completed. `COSYdictionary/scripts/migrate-cosylanguages-levels.cjs` only merges CEFR level
metadata for entries that already exist; it never adds missing ones.

Sampling 300 of the 6,229 classified entries and searching `COSYdictionary/vocabulary/` gave
211 entries present only in the legacy repository, implying roughly 4,400 in total.

**The import has now been done.** `COSYdictionary/scripts/import-cosylanguages-vocab.cjs`
reads the legacy files, matches them against COSYdictionary by language, word and form, and
writes the ones with no match. It reported 5,532 missing entries across 14 languages
and 171 files.

Imported entries carry `status: "needs_review"`, the repository's existing mechanism for
entries awaiting enrichment. That waives the emoji, antonym and transcription
requirements and marks them for a human pass. `countability` and `plural_form` are
required without waiver, so nouns take the source value when valid and default to
`countable` otherwise, also flagged by `needs_review`. Theme and sub-theme are dropped
unless they exist in `schemas/themes.json`, `domain` is restricted to its permitted set,
and `gender` is emitted only on nouns.

Verified: `npm run validate` passes with 0 schema errors and 0 added warnings,
`npm run build` succeeds and is idempotent, and re-running the importer reports 0
missing. Merged as COSYdictionary PR #231.

This clears the item that blocked deleting `COSYlanguagesss`.

---

### 8.5 The curriculum risk — resolved

The orphan classification (`docs/ORPHAN_CLASSIFICATION.md`) found that
`COSYplatform` had no `curriculums/` directory, so the path its own migration map and
Supabase schema designate as canonical returned 404. Three live breakages shared that
root cause:

- The gateway could not load course-preview curriculum data. `COSYlanguages/js/core/engine.js`
  (`loadCurriculum()`) fetches
  `raw.githubusercontent.com/cosylanguages/COSYplatform/main/curriculums/...`, which 404s.
- 83 curriculum files in `COSYmanuals` were stubs pointing at the same dead path
  (`{"source": ".../COSYplatform/curriculums/...", "note": "canonical data lives in COSYplatform"}`).
- The only copy of the data (144 JSON, 14 languages, 5.8 MB) was in `COSYplatform-source`,
  scheduled for deletion.

**Ownership was contested and is now resolved in favour of `COSYplatform`.**
`COSYplatform-source/docs/MIGRATION_MAP.md` records the migration from `COSYmanuals` to
`COSYplatform` for exactly this tree; `COSYplatform/supabase/migrations/20261030000000_protected_content_schema.sql`
opens with `-- Upstream Canonical Curriculum Owner: COSYplatform`; and the consuming
code fetches from `COSYplatform`. `COSYmanuals/CANON_SOURCE_OF_TRUTH.md` names
`COSYlanguages`, which has no such directory — a stale claim to correct.

**The restore was merged as COSYplatform PR #48.** It adds the tree at the path the
migration map records, and repins five `A1.html` files that referenced a deleted
COSYlanguages commit (`f59a291e`, 404) to `273b517`, with `cosy-tokens.css` moved to
`css/tokens.css`. Verified: 144/144 JSON parse, 118/118 non-archive files carry the
schema's required fields, 83/83 COSYmanuals stub paths resolve, both repinned URLs
return 200, and all three CI checks pass.

Pages serves `COSYplatform` from `main`, so merging PR #48 fixed the gateway fetch and
the 83 stub targets at once. `COSYplatform/main/curriculums/` now holds 172 files, the
gateway fetch returns 200, and 83/83 `COSYmanuals` stubs resolve. Replacing the stubs
with the real files in `COSYmanuals` remains a separate, smaller change.

---

### 8.6 The remaining Phase 1 rescues — merged

Four further rescues were executed and merged. Each is scoped, verified and reversible.

**The grammar reference and its schemas → `COSYplatform` (PR #51).** The `reference/`
tree and the two safe schemas (`lesson-stage.schema.json`, `ccq.schema.json`) were
restored to the repository that consumes them: `COSYpractice/types/concept-check/concept-check.js`
fetches them. `schemas/lesson.schema.json` was deliberately withheld — it declares
`teacherNotes` and `answers`, so committing it trips the repository's own
`check_protected_keys.js`. The guard now passes.

**The 153 authored lessons → `COSYplatform`, sanitized (PR #52).** The lesson bodies
lived only in `COSYplatform-source`. All 153 carried teacher notes and answer keys
(`teacherNotes`/`answers` properties in 148 JSON, `<cosy-teacher-notes>` in the 5 XML),
so committing them raw would fail `check_protected_keys.js` and break the
`PROTECTED_CONTENT_CONTRACT.md` rule that bodies come from git-ignored folders and are
seeded into Supabase. They were run through the repository's own
`scripts/sanitize-student-lesson.js` — the same sanitizer that produced the committed
`science-en` set — which strips the protected halves and keeps titles, slides, stages,
durations, modes, elements and XML structure. The protected halves stay in
`COSYplatform-source` / Supabase. Result: 42 roadmap `lessonFile` references and the
`classroom.html` `general-english-a1/daily-routine.json` option resolve, where all 43
were 404 before; the guard passes.

The three derived files `classroom.html` referenced
(`discussion-en/4-day-work-week.xml`, `spoken-en/4-day-work-week.xml`,
`spoken-en/how-to-love-your-work.xml`) were restored in a follow-up (PR #53). All nine
`classroom.html` lesson options now resolve, up from six.

**Regeneration would be a downgrade, not a refresh.** The 451 `spoken-en/*.xml` files
carry a provenance header pointing at a COSYevents session, and
`scripts/convert-session-to-lesson.py` can rebuild them, so the plan first recorded them
as "regenerable". Trialling the converter on eight representative sessions showed the
opposite: every regenerated file is materially poorer than the stored one.

| | Stored | Regenerated |
|---|---|---|
| Total size (8 files) | 171,093 B | 105,224 B (62%) |
| `stage="round-N"` per file | 4 | 0 |
| group/individual mode pairs per file | 6 | 1 |

Across the whole set, 450/451 files carry `round-N` stages, 450/451 carry an individual
mode, and 451/451 carry teacher notes — none of which the converter emits. It produces
generic `warm-up`/`freer-practice` stages and a single mode instead.

The history explains it. The stored files come from `00f9a81` ("curriculum-enrichment
pass 1 and 2"), while the converter's last change is `86bbf1f` ("Adapt Special Discussion
lessons for multi-duration formats ... group-only"). The converter is **behind** the
artifacts it nominally produces: the lessons were hand-enriched after generation. Running
it now would strip the round structure, the group/individual mode pairing and the
multi-duration support from 450 live lessons. It also rewrites `roadmaps/*.json` as a
side effect.

The artifacts were therefore rescued and sanitized rather than regenerated. **The stored
files are the good copies.** Bringing the converter up to their standard, and only then
regenerating, is scoped separately in section 9; until that is done the remaining 448
`spoken-en` files must not be regenerated.

**The scene art → `COSYgames` (PR #108).** 13 scene backgrounds from
`COSYlanguagesss/images/scenes` were restored to `COSYgames/images/scenes`.
`COSYgames` owns `scene-match/tools/hotspot-editor.html`, which expects
`images/scenes/{id}.png`; the repository had no `images/scenes` at all, because its
scenes use inline `svgBackground`.

**The legacy blog → `COSYmagazine` (PR #92).** The legacy blog lived in
`COSYlanguagesss/blog` (43 posts). `COSYmagazine` is its successor and already holds the
same publishing pipeline (`build-blog.js`, `generate-blog-art.js`,
`validate-blog-schema.js`), so 27 of the 43 slugs were already published. The remaining
16 were adopted: 13 `top-100-a1` vocabulary master lists, `welcome-to-cosy-blog`, and
`building-cosy-master-curriculum` (marked `draft` in the source, so the build holds it
back). Verified: the schema validator passes, the full build succeeds (97 → 112
published posts, 100 → 115 sitemap URLs, zero URLs dropped), and the only test change is
the August-issue article count, which moves 17 → 32 because every addition carries the
legacy `Vol. 2026.08` tag and August is the foundations issue. The remaining issues are
unchanged.

A follow-up also removed a stale commit-pin comment from six `COSYmanuals` bootcamp
pages (PR #110). Nothing was actually pinned there — the files use relative imports, and
all 102 references resolve — but the comment pointed at `f59a291e`, which returns 404.
The `COSYplatform` `A1.html` files carry a similar comment, but theirs points at
`273b517`, which resolves and is genuinely imported, so those were left alone.

### 8.7 `COSYplatform-source` is the live content factory, not stale legacy

Found while scoping section 9. The plan called `COSYplatform-source` "the old
`COSYplatform`, stale, planned for deletion" and put it **first** in the deletion order
because it has no Pages site. Both claims are wrong, and the ordering is backwards.

**It is live.** The repository has three active workflows — "Validate Content &
Integrity", "Publish Content to Supabase" and "Deploy to GitHub Pages" — and was last
pushed 2026-10-15. The publish workflow triggers on pushes to `lessons/**` and to the
publisher and sanitizer scripts themselves.

**It holds the pipeline that `COSYplatform` does not have:**

| Artefact | `COSYplatform-source` | `COSYplatform` |
|---|---|---|
| `scripts/convert-session-to-lesson.py` | yes | no |
| `scripts/batch-convert-english-sessions.py` | yes | no |
| `scripts/sanitize-student-lesson.js` | yes | no |
| `scripts/validate-lessons.js` | yes | no |
| `scripts/publish_to_supabase.js` | yes | no |
| `.github/workflows/publish-content.yml` | yes | no |
| `.github/workflows/validate-content.yml` | yes | no |
| `lessons/spoken-en/` | 450 files | 4 files |

**The sanitizer is a security control, not a utility.** `publish_to_supabase.js` calls
`sanitizeStudentLessonContent()` on every lesson before it reaches Supabase
(line 366), which is what keeps teacher notes and answer keys out of the student-facing
view. `COSYplatform` has no sanitizer and no protected-keys check on publish. If the
factory is deleted before that control is re-homed, content would be published to
students unsanitised.

**The content is not yet in `COSYplatform`.** Of the roadmap `lessonFile` references in
`COSYplatform`, 214 resolve and **448 do not** (447 `spoken-en`, 1 `spoken-ru`). All 448
are present in `COSYplatform-source`. So the lessons the current site's roadmaps point at
live in the repository the plan wants to delete first.

**What this changes:**

1. The Phase 1 deletion order is reversed: `COSYplatform-source` goes **last**, after its
   pipeline and content are moved. `COSYlanguagesss` goes first.
2. Section 9 (the converter project) has a hard prerequisite: the converter must survive.
   It lives only here, so it must be moved into `COSYplatform` before this deletion, or
   section 9 is unachievable.
3. A blocking decision is added (section 6, item 4): move the pipeline into
   `COSYplatform`, or keep a separate publishing repository on purpose.
4. The 33M/1,749-file inventory row is re-labelled. The earlier finding that "1,638 of
   1,747 files exist nowhere else" should now be read as *content with no current home*,
   which is exactly why it cannot simply be deleted.

The safest immediate step is a move, not a deletion: bring `convert-session-to-lesson.py`,
`batch-convert-english-sessions.py`, `sanitize-student-lesson.js`, `validate-lessons.js`
and `publish_to_supabase.js` into `COSYplatform/scripts/`, together with the three
workflows, and the `spoken-en`/`discussion-en` lessons. That is a reviewed change of its
own, and it is a prerequisite for both this phase and section 9.

---

## 9. Scoped project: bring the session converter up to the stored lessons

Separate from this reorganisation. Not started, and deliberately not bundled with the
Phase 1 rescues.

### Why it is needed

`scripts/convert-session-to-lesson.py` nominally regenerates the 451 `spoken-en/*.xml`
lessons from `COSYevents/sessions/*`. It cannot today, because the stored lessons are
richer than anything it emits (section 8.6): round stages, group/individual mode pairs
and multi-duration support are all missing from its output. Regenerating with it as it
stands would delete that enrichment from 450 live lessons.

### What the converter has to produce

Derived by comparing its output to the stored set:

| Feature | Stored lesson | Converter today |
|---|---|---|
| Stages | `warm-up`, `round-1`, `round-2`, `speak-together`, `error-correction` | `lead-in`, `warm-up`, `adaptation`, `freer-practice`, `cool-down` |
| Modes | `mode="group"` and `mode="individual"` per round | a single mode |
| Durations | one lesson serving 50/80/110m | a fixed `duration` per slide |
| Vocabulary | `<cosy-blockquote importance="basic">` items | `<cosy-vocabulary-item>` |
| Round content | `round-item-main` and `round-item-personal` split | not split |

### Suggested shape

1. **Freeze the target.** Pick one stored lesson and one `COSYevents` session and write
   down, side by side, exactly what the output must contain. That pairing is the spec.
2. **Extend the converter** to emit round stages, both modes per round, the duration
   variants and the round-item split.
3. **Make it idempotent.** Regenerating a lesson that is already current must produce a
   byte-identical file, so a clean `git status` means "no change". Today it is not
   idempotent, and it rewrites `roadmaps/*.json` as a side effect, which it should stop
   doing or do behind an explicit flag.
4. **Verify on one session** before scaling: run it, diff against the stored file, and
   confirm the only differences are intended.
5. **Then regenerate the set**, one club at a time, with a diff review per club. The
   `karaoke-club` sessions are excluded from the current set and need a decision.

### Definition of done

- Regenerating a current lesson yields no diff.
- Regenerating the full `spoken-en` set yields only intended changes, reviewed club by
  club.
- Sanitisation still passes (`scripts/sanitize-student-lesson.js`, then
  `scripts/check_protected_keys.js`).

Until this is done, the stored artifacts are authoritative and must not be regenerated.

---

## Appendix A — Studio file inventory

| File | Lines | Bytes |
|---|---|---|
| `COSYevents/studio.html` | 599 | 32,582 |
| `COSYevents/shared/js/studio.js` | 2,891 | 124,795 |
| `COSYevents/styles/studio.css` | 1,471 | 30,523 |
| `COSYevents/scripts/test_studio.js` | 181 | 12,169 |
| `COSYplatform/lesson-studio.html` | 116 | 8,646 |
| `COSYplatform/shared/js/lesson-studio.js` | 1,584 | 85,684 |
| `COSYplatform/shared/js/studio-games.js` | 888 | 42,377 |
| `COSYplatform/shared/js/studio-media.js` | 151 | 7,451 |
| `COSYplatform/shared/css/lesson-studio.css` | 59 | 9,372 |
| `COSYplatform/studio-results.html` | 86 | 5,230 |
| `COSYplatform/shared/js/authoring.js` | 88 | 2,795 |
| `COSYplatform/supabase/migrations/*studio*.sql` | 1,466 | 8 migrations |
| `COSYplatform/supabase/tests/studio_*.test.sql` | 1,027 | 9 tests |
| `COSYmanuals/shared/studio/studio.html` | 97 | 4,524 |
| `COSYmanuals/shared/studio/manual-core.js` | 388 | 23,558 |
| `COSYmanuals/shared/studio/manual-studio.js` | 109 | 6,097 |
| `COSYmanuals/shared/studio/manual-studio.css` | 21 | 1,856 |
| `COSYmanuals/shared/studio/studio-core.js` | 189 | 6,541 |
| `COSYmanuals/tests/test_manual_studio.js` | 95 | 5,651 |
| `COSYmagazine/js/studio-core.js` | 189 | 6,541 |
| `COSYmagazine/js/issue-studio.js` | 176 | 7,366 |
| `COSYmagazine/tests/test_studio_core.mjs` | 101 | 5,197 |
| `COSYlanguages/print-studio/print-cards.html` | 381 | 15,828 |
| `COSYlanguages/print-studio/print-boardgame.html` | 439 | 20,927 |
| `COSYlanguages/print-studio/print-zine.html` | 379 | 16,075 |
| `COSYlanguages/print-studio/print-box.html` | 215 | 9,311 |
| `COSYlanguages/print-studio/monthly-zine-issue-1.html` | 287 | 11,339 |
| `COSYlanguagesss/print-studio/print-grammar.html` | 476 | 18,149 |
| `COSYstudio/schemas/ulo.schema.json` | 181 | 5,138 |
| `COSYstudio/schemas/blocks.schema.json` | 43 | 1,011 |
| `COSYstudio/src/types/ulo.ts` | 108 | 2,871 |
| `COSYstudio/src/utils/transformer.ts` | 79 | 1,947 |
| `COSYstudio/src/utils/validate.ts` | 38 | 1,144 |
| `COSYstudio/src/utils/cid.ts` | 18 | 550 |
| `COSYstudio/scripts/validate-ulo.js` | 27 | 875 |

## Appendix B — Adjacent builders (not named "studio")

- `COSYgames/scene-match/tools/hotspot-editor.html` (663 lines)
- `COSYworld/js/world/world_builder.js` (250 lines) with `tests/world_builder.test.mjs`
