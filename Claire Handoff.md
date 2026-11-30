# Claire collection handoff

This is the operational handoff for the Claire image collection, its local
gallery, visual classifications, scene prompts and Windows intake helper.
It was prepared for the approved 2026-11-29 cleanup. Transaction IDs use UTC.
Counts below are a completion snapshot, not permanent constants.

## 1. Start here

- Open [Claire Style Gallery](Style%20Analysis/Claire%20Style%20Gallery.html)
  directly in a modern browser. No server or internet connection is required.
- Edit future generation text in the
  [current scene prompts](claire%20prompts%20-%20S%20Level%20Headshot%20Style.txt).
  Copy only the text after a scene's `Prompt:` marker for generation.
- For new images, use `Incoming`, get the user's scene/grade/keeper decisions,
  view the actual pixels, complete reviews, then use the native helper.
- Read the [intake guide](Style%20Analysis/Claire%20Intake%20Guide.txt)
  for the full command reference and review schemas.
- Do not initialize again, overwrite references, delete archive images,
  fabricate reviews or remove a live intake lock to get past an error.

### Current collection

| Item | Count |
|---|---:|
| Cataloged image files / distinct image hashes | 172 / 172 |
| Active favorites | 31 |
| Retired favorites | 14 |
| Ungraded archive versions | 125 |
| Ungraded root reference files | 2 |
| Exact-hash regional reviews | 172 |
| Standalone prompts | 46 |
| Active / retired prompts | 32 / 14 |

Active grades are **3 S++, 7 S+, 8 S, 11 A and 2 B**. S/A is
**29/31 = 93.5%**. There are 45 favorites altogether.
Scene 42 has a prompt but no ingested favorite, explaining the difference
between active prompt and active-image counts.

Latest added scenes: 44 Aquarium (B), 45 Railway Piano (A), 46 Orchard (S).
The navy orchard image is the favorite; the different green orchard image
remains an ungraded archive. The birthday/bubble-hem and stage-flute/flat-shoe
alternatives were chat-only drafts, not additional saved scenes.

## 2. Decisions that must survive future work

### Character and references

Claire is a fictional adult in her early-to-mid 30s. The target is polished,
animation-forward semi-realistic CGI, not photographic skin or a real person.

- **Body authority:** the current
  [Claire 1](Claire%201/Claire%201%20-%20Level%20S%2B.png).
- **Facial authority:** the explicitly approved current
  [Claire 6](Claire%206/Claire%206%20-%20Level%20S.png).
- [Original headshot](Claire%20headshot.png) is a permanent supporting identity
  reference and a Face/Eyes gallery comparison anchor, not a replacement for 6.
- [Designer 2 shots](Designer%202%20shots.png) is a cataloged design-board
  reference, not disposable Incoming material.

Protected hashes at handoff:

```text
Body: C1F3F6290EEE5556A40BC28432ACC5D9E356AEEB03542C27843EBB79C85AB49E
Face: 8749ACA65B534FABA7BBFFA49B6E2CE0DD2889A60234EE0789F58EB19C8A826E
```

The scene-state reference numbers are 1 and 6. The intake state's
`ReferenceHashes` protects the actual approved pixels. Replacing an authority
requires explicit user approval and the corresponding `--approve-reference`.
Changing a grade alone does not authorize changing reference pixels.

An attachment used experimentally as a loose appearance guide does not
automatically change collection authority. Current prompts 44-46 deliberately
use a simpler single-image guide. Preserve scene-specific exceptions.

Anatomical left/right and viewer left/right are different. The requested nose
stud belongs on Claire's anatomical right. Do not mirror reference pixels.

### Grades and image history

- The user assigns grades. The assistant supplies observed classifications.
  CGI alignment, technical correctness and user preference are separate.
- Rank order: `S++`, `S+`, `S`, `A`, `B`, `C`, `D`. Other plus grades are rejected.
- S/A includes `S++`, `S+`, `S` and `A`; it is not an automatic grade upgrade.
- A scene's sole direct image is its favorite. Its filename supplies its grade.
- Nested `Archive` images are individually ungraded, even when an old filename
  contains a grade. `SelectedFavoriteGrade` is scene context, not their grade.
- Replaced favorites are archived, not overwritten. Distinct older versions
  are valuable history, not duplicates merely because the outfit is similar.
- Observations and crops follow SHA256, not a reused filename or scene number.
  New pixels need independent review; do not copy metadata from another version.

### Retirement and keepers

Retired scene numbers:
`3, 4, 9, 11, 15, 16, 19, 20, 22, 24, 27, 30, 31, 38`.

Outfit-keeper scenes: `3, 9, 19, 22`. Keeper entries pin exact hashes and paths,
not whatever image later becomes that scene's favorite.

Retirement is a scene-state decision, separate from replacing an image.
Retired favorites retain grades but do not enter active statistics. Body 1
and face 6 remain active.

## 3. Folder layout and data ownership

| Location | Purpose / ownership |
|---|---|
| `Claire N` | Active scene folder; one direct favorite, optional nested `Archive`. |
| `Archived\Claire N` | Physically stored retired scene, including its favorite and nested versions. |
| `Incoming` | New images and temporary review inputs; empty after this cleanup. Keep the folder. |
| [Current prompts](claire%20prompts%20-%20S%20Level%20Headshot%20Style.txt) | User-approved forward-looking generation text plus generated lookup/status notes. |
| [Catalog](Style%20Analysis/Claire%20Catalog.json) | Durable authority for current image records, IDs, paths, grades, hashes and classifications. |
| [Intake state](Style%20Analysis/Claire%20Intake%20State.json) | Hash-keyed observations, completed-favorite eligibility, crops, regional metadata, reference hashes and history. |
| [Scene state](Style%20Analysis/Claire%20Scene%20State.json) | Retirement numbers, body/face role numbers and frozen outfit-keeper assets. |
| [Gallery](Style%20Analysis/Claire%20Style%20Gallery.html) | Local HTML/CSS/JavaScript template with published JSON embedded inside it. |
| [Classification CSV](Style%20Analysis/Claire%20Style%20Classification.csv) | Generated export of the catalog, including correct CSV quoting. |
| [Analysis report](Style%20Analysis/Claire%20Style%20Analysis.md) | Generated current active table plus preserved dated historical analysis. |
| [Intake guide](Style%20Analysis/Claire%20Intake%20Guide.txt) | Detailed operator reference. |
| `Style Analysis\Intake History\<transaction ID>` | Transaction journal, prompt snapshot and retained document backups. |
| [Helper source](Style%20Analysis/Intake/ClaireIntake.cs) | C# command dispatch, validation, reconciliation, rendering, transactions and recovery. |
| [Test source](Style%20Analysis/Intake/ClaireIntake.Tests.cs) | Isolated synthetic-fixture regression tests. |
| [Build script](Style%20Analysis/Intake/build.cmd) | Windows .NET Framework compiler invocation and optional test run. |
| `Style Analysis\Intake\ClaireIntake.exe` | Ready-to-run native helper; keep it. |

There are three different kinds of history: older **image versions** in
`Archive`, retired **scenes** in `Archived`, and document **transactions** in
`Intake History`. Do not treat them interchangeably.

`RelativePath` is the live image path; `ImageUrl` is its URL-encoded link from
the gallery's location. `OriginalRelativePath` and old journal move paths are
provenance and can legitimately refer to a former Incoming filename.
Their absence is not evidence that a live image is missing.

Favorite IDs look like `F06`; archive IDs like `A02-04`; root references use
reference IDs. Preserve surviving archive IDs and numbering. Gaps and older
nonstandard names are allowed. Do not renumber them to make a neat sequence.

The intake state's `Reviews` retains all 23 observations for previously
reviewed pixels. Non-favorite catalog rows deliberately mask makeup, footwear
and nail detail columns as favorites-only scope. That projection is not lost
review data. `FavoriteReviewHashes` tracks eligibility for favorite promotion.

The catalog, state and gallery's embedded data are not three interchangeable
copies to delete. Each has a different role. Do not manually replace the
catalog with the CSV or edit giant embedded JSON lines as a routine workflow.

## 4. How publication works

1. `App.Run` validates command options and acquires
   `Style Analysis\.intake.lock`. Every collection command, including `prepare`,
   `scan` and `verify`, uses the same lock. Run commands serially.
2. `Load` reads the seven managed documents and their hashes. An unfinished
   `Prepared` transaction blocks normal operations.
3. `Inventory` discovers scene media. Known archives reuse their stored
   identities; favorites and root references are read for current hashes.
4. `Reconcile` checks reviews, grades, exactly one favorite per scene,
   protected references, missing records, archive IDs and keeper assets.
5. `Render` produces catalog/state/CSV, replaces gallery data blocks, updates
   the report's current active table and refreshes prompt lookup/status notes.
   Standalone prompt bodies and dated report analysis are preserved.
6. `Commit` checks for concurrent changes, journals a transaction as `Prepared`,
   stores the prompt and changed-document before/after copies, performs planned
   media moves and atomically publishes changed documents. Unchanged documents
   are not rewritten. Successful journals become `Committed`.
7. Ordinary failures roll back helper-owned moves and documents. Interrupted
   transactions use explicit recovery, with conflict checks.

The gallery template is reused, not regenerated from an independent source
template. Keep its CSS, scripts and exact embedded-data script identifiers:
`image-data`, `face-crop-data`, `region-review-data`.
New scene titles are manually added to `sceneTitles` before first intake.

This system is not an image generator, watcher, automatic grader or facial
likeness scorer. It does not upload images or install external dependencies.

## 5. Normal maintenance commands

Run these in PowerShell, starting from the Claire folder:

```powershell
Set-Location 'C:\Users\srp41467\Downloads\Claire'
$intake = '.\Style Analysis\Intake\ClaireIntake.exe'
& $intake help
& $intake scan
& $intake verify
```

`scan` reports incoming images, changed paths, review needs, missing assets
and ambiguous favorites. It does not generate visual observations.

### Ingest a favorite

```powershell
& $intake prepare --scene 28 --file 'Incoming\lantern.png' --grade 'S+'
# View the pixels and complete the returned draft before continuing.
& $intake ingest --review 'Incoming\<returned filename>.review.json'
& $intake verify
```

Examples use illustrative filenames; confirm the real paths first.
Check the exit code/error before running a dependent command.

`prepare` does not move images. A draft captures source SHA256, dimensions,
proposed scene/grade, catalog digest and scene-prompt digest. Complete all 23
annotations and set `Reviewed: true` only after actually reviewing the image.
Use `Unclear` or `Not visible` rather than guessing hidden details.

Valid classification values:

- `StyleCode`: `3D`, `HY`, `REAL`, `POV`, `MIXED`.
- `TargetCode`: `MATCH`, `BORDERLINE`, `OFF`, `UNKNOWN`.
- `Confidence`: `High`, `Medium`, `Low`.
- `LightingGroup`: `Warm`, `Cool`, `Neutral`, `Mixed`.
- `UNREVIEWED` is reserved for explicitly authorized mechanical archive
  registration, not a completed visual review.

The 23 fields are:

```text
StyleCode, Confidence, TargetCode, TargetNotes,
HairStyle, HairFamily, Outfit, WardrobeFamily, Palette, Expression,
LightingGroup, LightingDescription, Scene, Composition, VisualEvidence,
Makeup, MakeupFamily, Footwear, FootwearFamily,
FingernailColor, FingernailFamily, ToenailColor, ToenailFamily
```

For a batch, prepare every member serially against the same catalog before
committing any of them:

```powershell
& $intake ingest --reviews 'Incoming\one.review.json;Incoming\two.review.json'
# Optional reviewed alternative in the same transaction:
& $intake ingest --reviews 'Incoming\one.review.json;Incoming\two.review.json' --archives 'Incoming\alternate.review.json'
# Only with explicit approval for a new facial authority:
& $intake ingest --review 'Incoming\face.review.json' --approve-reference 6
```

Body approval uses `--approve-reference 1`. Each batch may replace a scene only
once. An invalid or stale member blocks the batch. Reprepare stale drafts;
never alter a digest or source hash to bypass validation.

### Other approved changes

```powershell
& $intake regrade --scene 28 --grade 'S'
& $intake refresh
& $intake refresh --reviews 'Incoming\review1.review.json;Incoming\review2.review.json'
& $intake refresh --region-reviews 'Incoming\region-reviews.json'
& $intake archive-retired
```

- Grade-only changes do not create an archive version.
- After intentional manual file moves/renames, scan and refresh. Unexpected
  missing files or multiple direct images block publication.
- For prompt-only changes, edit approved prompt bodies, refresh once, verify.
  Do not scan or rebuild the helper when only prompt text changed.
- Before a new scene's first intake, add its standalone numbered prompt and
  short gallery title, update active/retired prompt totals, and get its grade.
  Do not generate a fake favorite for an unrendered prompt.
- Update retirement/keeper state only with approval; refresh and verify.
  `archive-retired` moves entire retired scene folders atomically.
- To reactivate a scene, move its stored folder back to the root, remove its
  retirement entry with approval, refresh and verify. Never leave both locations.
- Archive restoration uses a fresh `prepare` for the selected Archive source,
  followed by reviewed `ingest`. It copies the source; the archive survives.
- PNG, JPEG and BMP inputs are supported. Export unsupported WebP to PNG first.
- `--root '<complete Claire folder>'` selects another collection. The helper
  otherwise derives its root from its own `Style Analysis\Intake` location.
- `init` is a one-time bootstrap that has already been completed here.

Saved prompts are approximate evidence of generation language, not certified
generation inputs. The user has said they are about 95% accurate. Report what
the image actually shows separately from what a future prompt requests.
For example, the saved piano image uses Mary Janes; the later flute/flat draft
does not change that observation. Generation refusals have no verified single
cause; do not attribute them confidently to an outfit or reference choice.

## 6. Regions, clothing metadata and the gallery

Regional inputs are JSON objects keyed by exact SHA256, with `Reviewed`,
`Regions`, `ClothingColors`, optional `TopOutfit`/`BottomOutfit`, and `Notes`.
See the [guide's complete schema](Style%20Analysis/Claire%20Intake%20Guide.txt).

- `Face`, `Eyes`, `Torso` and `Legs` each have one rectangle/null slot.
- `Hands` and `Feet` each have exactly two slots, source-left to source-right.
- Rectangles use original-pixel integer `X`, `Y`, `Width`, `Height`; dimensions
  are positive and the rectangle must fit within the original image.
- Null means reviewed but unavailable. An absent region or hash means not yet
  reviewed. Legacy five-region reviews may omit `Legs`.
- Legs is one combined crop from waist/hips through visible shoes/legwear,
  not two separate limbs. Feet include the full visible shoes.
- Crops must be visually checked for cut-off hands, eyes, heels and soles.
  Do not infer occluded anatomy or retouch sources to fill missing regions.
- Clothing colors exclude shoes, accessories/props, background and another
  character's clothing. Use the supported families in the guide.
- Top/bottom descriptions are observations tied to the hash, not prompt text.
- Region-only publication does not complete appearance fields, change grades
  or authorize favorite promotion.
- Legacy square `FaceCrops` remain a fallback where applicable; preserve them.

For mirrors, keep detail regions consistent with the selected representation
of Claire. Current 43's detail rectangles use the front reflection; Whole
Image retains both physical back and reflected front. Current 41's Face/Eyes
come from the rear-view mirror; hidden seated anatomy remains disclosed.

### What the controls count

**Detail** always counts all active favorites, independently of gallery filters.
**Pivot** counts filtered active favorites only; clicking a cell drills down.
Measures are count, S/A percentage and median grade using the explicit rank
order. Multicolor membership can overlap, but totals count unique images.

**Show archive** means show the selected favorite from each retired scene.
It does not browse every nested Archive version or add those versions to
filter options. Retired favorites do not enter Detail or pivot statistics.
Expected unfiltered card counts are 31 normally and 45 with retired favorites.

Choose one of Whole Image, Face, Eyes, Torso, Legs, Hands or Feet.
Face/Eyes add current 6 and the original headshot as comparison anchors,
excluded from classifications. Paired missing slots keep their spacing.
View-specific descriptions use the corresponding observed metadata.
"Show descriptions and badges" affects presentation only, not counts.

The gallery uses embedded JSON and local image URLs, with no external scripts,
fonts, analytics or uploads. Whole images are contained; SVG regions display
original-pixel rectangles without stretching or modifying the files. Clicking
a crop opens its original image. There is no runtime crop-cache folder to keep.

## 7. Verification, builds and recovery

```powershell
# Routine: current favorites/references hashed; known archives checked by path.
& $intake verify
# Full: hash every image, including immutable archives.
& $intake verify --full true
# Rebuild production helper only after source changes.
& '.\Style Analysis\Intake\build.cmd'
# Compile and run isolated synthetic-fixture tests.
& '.\Style Analysis\Intake\build.cmd' test
```

`verify` checks catalog/CSV/gallery equality, regional publication, live image
paths, image URLs, relevant hashes and prompt parsing. Routine archive checks
do not detect edits to pixels inside a known archive; request a full audit
when that is required. Browser control/layout and documentation-link checks
are additional checks, not implied by a native PASS.

Builds use the installed Windows .NET Framework 64-bit `csc.exe`, with
`System.Web.Extensions.dll` and `System.Drawing.dll`. No .NET SDK, NuGet,
Python, Node, server or PowerShell execution-policy change is required.
This is a custom executable test suite, not `dotnet test`.
All **102 tests passed** during this cleanup. Fixtures use isolated temporary
synthetic collections and clean themselves up.

Completion verification also checked all 172 retained image hashes and every
retained catalog field, preserved all prior observations/regions/reference
hashes, and confirmed the complete 46-scene prompt file and scene state were
byte-identical. All 153 local links in this handoff and the analysis report
resolved. Browser checks used actual 1280x900 and 390x844 iframe viewports:
all seven views, source-rectangle geometry, paired spacing, identity anchors,
31/45 card counts, S++ filtering, pivot drilldown/clear and description toggling
passed. Original-image URLs were checked in-browser; the full native audit
separately verified their source pixels.

`build.cmd test` recreates `ClaireIntake.Tests.exe`; the generated test binary
was removed during cleanup because it is not a runtime dependency.
Keep the production executable, build script and both source files.

For an unfinished transaction:

```powershell
& $intake recover --transaction '<reported transaction ID>'
& $intake verify
```

Only `Prepared` transactions can be recovered. Recovery checks conflicting
documents/media and refuses unsafe overwrites. Close a locking application or
resolve the conflict; do not force success by clearing state or changing hashes.
Never delete a lock owned by a live process. Committed transactions are not
automatic undo operations.

For stale drafts, prepare again. For unknown pixels, obtain a real review.
For broken image paths, restore the proper file and reconcile the intentional
move. For unexpected gallery errors, read its visible error banner and run
native verify before editing scripts or embedded data.

### Portable backup

Copy the **entire Claire folder**, including image versions, both root reference
files, current prompts, all seven managed documents, helper source/build/runtime
and retained history, to an approved backup destination. Keep the relative
layout intact. Do this while no helper command is running.

On the restored copy, run `verify --full true` with `--root` pointing to it.
Do not run `init` over an existing catalog/state. Relative image links make the
collection portable; the latest transaction alone is not an image/code backup.
No `.copilot` session folder, temporary browser profile or proof-sheet location
is a runtime dependency.

## 8. Cleanup record and future cleanup rules

The user explicitly chose deletion of exact archive duplicates and the obsolete
original prompt file, and retention of only the newest complete transaction's
document backups with older journals/prompt snapshots preserved.

Removed **495 obsolete files, representing 108.96 MiB of existing content**:

| Removed category | Files |
|---|---:|
| Byte-identical archive copies | 3 |
| Already published stale appearance-review drafts | 57 |
| Already published crop/region JSON inputs | 2 |
| Obsolete original `claire prompts.txt` | 1 |
| Regenerable test executable | 1 |
| Older terminal transaction document backups | 431 |

No distinct image hash, selected favorite, user grade, protected reference,
hash-keyed observation or regional review was lost.

| Removed archive ID / old file | Retained identical archive |
|---|---|
| `A02-06`: `Claire 2\Archive\Claire 2 - Archive 6.png` | [A02-04](Claire%202/Archive/Claire%202%20-%20Archive%204.png) |
| `A03-04`: `Archived\Claire 3\Archive\Claire 3 - Level A.png.png` | [A03-06](Archived/Claire%203/Archive/Claire%203%20-%20Archive%206.png) |
| `A15-03`: `Archived\Claire 15\Archive\Claire 15 - Archive 3.png` | [A15-02](Archived/Claire%2015/Archive/Claire%2015%20-%20Archive%202.png) |

The synchronized cleanup transaction is
`20261130T142156373-1c30a8d5`. It retains its changed-document before/after
copies. All 51 transaction journals and their exact prompt snapshot sources
remain. Twenty-one older transactions predate dedicated `prompt-at-intake.txt`
files and retain their `before-...prompt...txt` file as the legacy snapshot.
Other older before/after documents are intentionally unavailable.

The latest transaction covers only changed managed documents, not all media,
code or this handoff. New transactions still create normal backups; there is
no automatic pruner. Future retention changes need approval, and a `Prepared`
transaction must never be pruned.

Historical report counts such as 175, 166 or 43 prompts are dated snapshots,
not stale current data. Use the current active table, catalog and gallery.
Transaction backup copies are deliberate history, not accidental duplicates.

### Exceptional duplicate repair

Ordinary refresh still rejects lost archive IDs. The added opt-in repair is:

```powershell
& $intake refresh --removed-duplicate-archives 'Claire 7\Archive\duplicate.png'
```

This illustrative path is not a current file. Do not replay the completed
three-file cleanup. For an approved future case:

1. Hash both copies and confirm identical bytes, same scene and Archive roles.
2. Keep the chosen existing archive ID. Stage only the unwanted copy outside
   Claire, retaining it until publication and full verification succeed.
3. Supply its old cataloged path; quote a semicolon-separated batch.
4. Run `verify --full true` and check historical links.
5. Only after success, permanently remove the staged unwanted copies.

The helper does not delete files itself. It requires a missing, previously
cataloged Archive path and physically hashes a surviving identical Archive in
the same scene. A favorite, root reference, unique archive, cross-scene-only
copy, existing source file or unrelated missing asset is not exempted.
The flag cannot be combined with other refresh options.

Publication removes only the named duplicate IDs, redirects their historical
links and records removed/retained IDs, paths and hashes in
`History[].RemovedArchiveDuplicates`. Surviving IDs and metadata remain intact.
Deleted archive numbers stay reserved: both filename allocation and catalog
sequence allocation consult the removal history, preventing identity reuse.
New audit records also store scene/sequence numbers; the initial five-field
records from this cleanup remain supported by their canonical archive IDs.
If publication fails, its documents roll back; the operator must restore
externally staged files before ordinary operations. Do not delete staged
recovery copies while an error or unfinished transaction remains.

For routine future cleanup, obsolete review inputs may be removed only after
confirming their observations/crops are durably published and no draft is still
needed. Never remove unique images, current documents, sources or authorities
because their names look old or because another format contains similar data.
