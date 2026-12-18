# TODO.md

## Guiding principles
- Accuracy first
- Clear, explainable behavior
- User remains in control
- No “magic” destructive action
- Prefer reversible workflows
- Canonical file is protected in viewer
- Optimize performance later, not before correctness and trust

---

## Overall product vision
- [ ] Build a Python-based cross-platform desktop application
- [ ] Reuse the same Python core for:
  - [ ] CLI workflows
  - [ ] desktop app workflows
- [ ] Main app screens:
  - [ ] dashboard / summary
  - [ ] scan setup
  - [ ] scan progress / status
  - [ ] duplicate review
  - [ ] optional copy-to-library workflow
- [ ] Allow input as either:
  - [ ] one or more source directories to scan
  - [ ] an existing DB path / previously scanned result set
- [ ] Allow optional organized output destination
- [ ] Use HTML-based review UI and plug it into desktop shell later
- [ ] Keep scanner/reviewer/copy logic modular so UI can be swapped later if needed

---

## Current focus
- [ ] Finish scan/testing on current dataset
- [ ] Validate DB correctness on duplicate groups
- [ ] Build HTML-based duplicate viewer (V1)
- [ ] Keep V1 mostly read-only except lightweight review/status updates
- [ ] Design UI so future delete/copy actions fit naturally

---

## V1 duplicate viewer

### Core pages
- [ ] Dashboard page
- [ ] Duplicate groups listing page
- [ ] Group detail page
- [ ] Side-by-side compare page
- [ ] Marked-for-deletion listing page

### Dashboard
- [ ] Show top-level stats:
  - [ ] total files
  - [ ] duplicate groups
  - [ ] new groups
  - [ ] viewed groups
  - [ ] reviewed groups
  - [ ] marked-for-deletion files
- [ ] Add entry points:
  - [ ] browse duplicate groups
  - [ ] needs review
  - [ ] reviewed
  - [ ] marked for deletion

### Duplicate groups page
- [ ] Show one stack/card per duplicate group
- [ ] Use canonical `file_id` as group key
- [ ] Visual stack style:
  - [ ] canonical on top
  - [ ] subtle cards behind to indicate duplicates
  - [ ] duplicate count badge
- [ ] Show:
  - [ ] canonical thumbnail
  - [ ] canonical filename
  - [ ] media type
  - [ ] score
  - [ ] status badge: new / viewed / reviewed
- [ ] Filters:
  - [ ] all
  - [ ] new
  - [ ] viewed
  - [ ] reviewed
  - [ ] photos
  - [ ] videos
  - [ ] docs
- [ ] Sorting:
  - [ ] duplicate count
  - [ ] score
  - [ ] newest scanned / id
  - [ ] size later

### Group detail page
- [ ] Clicking a stack opens flattened group detail view
- [ ] Show canonical clearly marked
- [ ] Show duplicates as flat cards
- [ ] Sort duplicates high-to-low quality
- [ ] Show compact metadata on each card
- [ ] Expandable metadata/details section on each card
- [ ] Buttons:
  - [ ] Open Compare
  - [ ] Mark Reviewed
  - [ ] Keep All
  - [ ] Keep One
  - [ ] Delete Duplicates
  - [ ] Copy Canonical to Library later
- [ ] In V1, non-status actions can be placeholder popups

### Compare page
- [ ] Show canonical fixed and clearly labeled
- [ ] Show duplicates in grid/wrap layout
- [ ] Show preview + compact metadata + expandable details
- [ ] Canonical card has no delete action
- [ ] Future duplicate-card actions remain placeholders in V1

### Marked-for-deletion page
- [ ] Show duplicate files marked for deletion
- [ ] Marking is per duplicate file, not per group
- [ ] V1 can be read-only / empty-state friendly
- [ ] Add placeholder action area for future apply/delete flow

---

## Workflow state / review tracking

### Group-level state
- [ ] Add duplicate group review table
- [ ] Track:
  - [ ] new
  - [ ] viewed
  - [ ] reviewed
- [ ] Auto-mark group as viewed when opened
- [ ] Allow manual mark reviewed
- [ ] Store viewed_at timestamp
- [ ] Store reviewed_at timestamp
- [ ] Optional notes field

### File-level state
- [ ] Add per-duplicate file workflow state
- [ ] Track marked_for_deletion
- [ ] Store marked_at timestamp
- [ ] Optional note/reason field
- [ ] Ensure canonical files cannot be marked for deletion in viewer

---

## Copy to organized output library

### Goal
- [ ] Add a component to copy selected files from one or more input storage locations into an organized output/library directory
- [ ] Preserve original files in source locations
- [ ] Make copy behavior explicit, reviewable, and deterministic
- [ ] Support initiating copy from UI later and from CLI as well

### Core behavior
- [ ] Copy canonical files into organized library structure
- [ ] Optionally copy selected duplicates if user chooses
- [ ] Never move/delete source files as part of copy flow
- [ ] Preserve original file timestamps during copy
- [ ] Preserve filename extension
- [ ] Verify copied file integrity after copy
- [ ] Skip or clearly report missing source files
- [ ] Handle existing target file collisions safely

### Organized output structure
- [ ] Define output root directory
- [ ] Define category-based subdirectories:
  - [ ] photos
  - [ ] videos
  - [ ] music
  - [ ] docs
  - [ ] pdfs
  - [ ] presentations
  - [ ] others
- [ ] Define date-based organization rules where applicable
- [ ] Define canonical naming/path rules
- [ ] Keep structure understandable to user

### Copy decision rules
- [ ] Copy canonical only by default
- [ ] Allow optional copy of user-selected duplicates
- [ ] Allow per-group decision: copy / skip
- [ ] Allow batch copy of reviewed groups
- [ ] Show why a particular file is being copied

### Collision handling
- [ ] If target exists, detect whether it is same content
- [ ] If same content, skip with clear log entry
- [ ] If different content, create safe alternate filename or require review
- [ ] Never silently overwrite without explicit policy
- [ ] Log all collision decisions

### Verification and audit
- [ ] Verify file size after copy
- [ ] Verify hash after copy for high-confidence mode
- [ ] Record copy timestamp
- [ ] Record copy status: pending / copied / failed / skipped
- [ ] Keep audit log of all copy actions
- [ ] Generate copy summary report

### UI integration
- [ ] Add "Copy to library" button on duplicate group/detail page
- [ ] Add "Copy canonical to library" action
- [ ] Add future option to copy selected duplicate too
- [ ] Show destination preview before copy
- [ ] Show confirmation explaining exact action
- [ ] Show copy status in viewer

### CLI integration
- [ ] Add CLI command to copy canonical files to organized output
- [ ] Add CLI dry-run mode
- [ ] Add CLI filter options:
  - [ ] reviewed only
  - [ ] canonical only
  - [ ] by media type
  - [ ] by source path/device
- [ ] Add CLI resume option
- [ ] Add CLI report output

---

## Safety and trust features
- [ ] Canonical file never deletable from viewer
- [ ] All destructive actions deferred until later phase
- [ ] Placeholder dialogs explain future actions clearly
- [ ] Show exactly why a file is canonical
- [ ] Show duplicate grouping basis clearly
- [ ] Keep action history/audit trail later
- [ ] Prefer soft delete/quarantine over permanent delete
- [ ] Add dry-run/preview before future mutation

---

## Canonical-selection transparency
- [ ] Show canonical score on UI
- [ ] Show why canonical was chosen
- [ ] Display score components if available
- [ ] Show file size, dimensions, metadata richness
- [ ] Show timestamp fields used
- [ ] Show camera/GPS fields if present
- [ ] Flag suspicious cases for manual review
- [ ] Handle ties explicitly
- [ ] Store canonical decision reason in DB later

---

## Metadata presentation
- [ ] Compact metadata summary on every media card
- [ ] Expandable details section like photo apps
- [ ] Include:
  - [ ] source path
  - [ ] file size
  - [ ] dimensions
  - [ ] capture time
  - [ ] media type
  - [ ] extension
  - [ ] make/model
  - [ ] lens model
  - [ ] GPS
  - [ ] sha256 / short sha
  - [ ] mtime / ctime
- [ ] Optional raw EXIF JSON section
- [ ] Keep default UI clean; hide verbose metadata behind expand toggle

---

## Scan/import robustness
- [ ] Skip blank lines in manifest
- [ ] Skip comment lines in manifest
- [ ] Continue on per-file error
- [ ] Print full traceback on error
- [ ] Record scan errors in log/report
- [ ] Handle empty files cleanly
- [ ] Ensure sha256 nullable for empty files
- [ ] Ensure exact-scan lookup works for NULL sha256
- [ ] Re-scan should be idempotent
- [ ] Handle transient file-not-found cases gracefully
- [ ] Handle USB/mount hiccups
- [ ] Handle exiftool failures
- [ ] Handle unsupported file types

---

## Exact duplicate detection quality
- [ ] Use strong hash + size for exact duplicate identification
- [ ] Verify empty-file behavior
- [ ] Verify duplicate grouping logic
- [ ] Verify canonical/duplicate linkage consistency
- [ ] Verify duplicate_of_file_id correctness
- [ ] Verify duplicate_of_path correctness
- [ ] Verify duplicate_of_library_filename correctness
- [ ] Add DB checks for inconsistent groups
- [ ] Add reports for suspicious records

---

## Viewer usability improvements
- [ ] Thumbnail generation/caching
- [ ] Pagination
- [ ] Lazy loading
- [ ] Keyboard navigation
- [ ] Copy path button
- [ ] Open file in system viewer later
- [ ] Zoom for images
- [ ] Basic video preview support
- [ ] Nice empty states
- [ ] Responsive layout for laptop/desktop screens

---

## Future action workflow

### Keep all
- [ ] Leave all files untouched
- [ ] Optionally mark group reviewed/resolved

### Keep one
- [ ] UI to select which duplicate to keep
- [ ] Confirmation dialog
- [ ] Preview exact files affected
- [ ] Log action
- [ ] Move removed files to quarantine first

### Delete duplicates
- [ ] Mark duplicates for deletion
- [ ] Review queue before apply
- [ ] Quarantine instead of permanent delete
- [ ] Restore flow
- [ ] Final purge only as separate action

---

## DB/schema improvements
- [ ] Add duplicate_group_review table
- [ ] Add duplicate_file_action table or equivalent
- [ ] Add action log table
- [ ] Add created_at / updated_at timestamps
- [ ] Add indexes for duplicate-group queries
- [ ] Add indexes for status filters
- [ ] Add schema migration strategy
- [ ] Add integrity checks
- [ ] Backup DB before mutation features

---

## Explainability / no-magic design
- [ ] Show scan stages clearly
- [ ] Show grouping logic in human terms
- [ ] Show why canonical was chosen
- [ ] Show what each button will do
- [ ] Add confirmation dialogs later
- [ ] Add help/tooltips in UI
- [ ] Add audit logs
- [ ] Add “why is this duplicate?” explanation if possible

---

## Match best-in-class dedup tool capabilities later

### Safety
- [ ] Dry-run mode
- [ ] Preview before delete
- [ ] Quarantine/trash
- [ ] Restore flow
- [ ] Verification before destructive action
- [ ] Action logs

### Detection/reporting
- [ ] Export CSV/JSON reports
- [ ] Space savings report
- [ ] Duplicate directory detection
- [ ] Ignore patterns
- [ ] Exclude directories
- [ ] Minimum file size threshold
- [ ] Extension/type filters

### Advanced actions
- [ ] Hardlink/reflink options only if ever needed
- [ ] Shell script export for reviewable actions
- [ ] Batch actions with confirmation

---

## Performance later
- [ ] Size-first grouping before hashing
- [ ] Partial hash stage
- [ ] Full hash only when necessary
- [ ] Parallel hashing
- [ ] Batched EXIF extraction
- [ ] Thumbnail cache
- [ ] Incremental rescan
- [ ] Resume interrupted scans
- [ ] Query/index optimization
- [ ] Background task queue if needed

---

## Suggested implementation order

### Phase 1
- [ ] Dashboard
- [ ] Duplicate groups list with stack cards
- [ ] Group detail page
- [ ] Group status tracking
- [ ] Metadata expansion
- [ ] Placeholder action buttons only

### Phase 2
- [ ] Compare page
- [ ] Per-file marked-for-deletion state
- [ ] Marked-for-deletion page
- [ ] Basic action logging
- [ ] Canonical decision explanation improvements

### Phase 3
- [ ] Copy-to-library flow
- [ ] Soft delete/quarantine
- [ ] Restore flow
- [ ] Apply/delete workflow
- [ ] Review notes/history
- [ ] Better reports

### Phase 4
- [ ] Performance optimization
- [ ] Advanced dedup/reporting features
- [ ] More media/document support
- [ ] Desktop app shell integration
