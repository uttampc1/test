```md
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

## Current focus

- [ ] Finish scan/testing on current dataset
- [ ] Validate DB correctness on duplicate groups
- [ ] Build browser-based duplicate viewer (V1)
- [ ] Keep V1 read-only except lightweight review/status updates
- [ ] Design UI so future delete/keep actions fit naturally

---

## V1 duplicate viewer

### Core pages
- [ ] Duplicate groups listing page
- [ ] Group detail page
- [ ] Side-by-side compare page
- [ ] "Marked for deletion" listing page
- [ ] Basic home/dashboard page

### Group listing features
- [ ] Show one row/card per duplicate group
- [ ] Show canonical thumbnail/preview
- [ ] Show duplicate count
- [ ] Show canonical filename/path summary
- [ ] Show media type
- [ ] Show canonical score
- [ ] Show status badge: new / viewed / reviewed
- [ ] Filter: duplicates only
- [ ] Filter: new / viewed / reviewed
- [ ] Filter: photos / videos / docs
- [ ] Sort by duplicate count
- [ ] Sort by score
- [ ] Sort by most recent scan or id

### Group detail page
- [ ] Show canonical card clearly marked
- [ ] Show duplicates sorted high-to-low quality
- [ ] Show compact metadata on each card
- [ ] Expandable metadata/details section on each card
- [ ] Buttons present for future workflow:
  - [ ] Open
  - [ ] Keep all
  - [ ] Keep one
  - [ ] Delete duplicates
- [ ] For V1, action buttons show placeholder popup only
- [ ] Button to mark group reviewed

### Compare page
- [ ] Show canonical fixed and clearly labeled
- [ ] Show duplicates beside/in grid
- [ ] Support 1 canonical + N duplicates
- [ ] Each duplicate card has future action button placeholders
- [ ] Expandable metadata/details per card
- [ ] Canonical card has no delete action
- [ ] Make layout usable for 2, 3, 4+ duplicates

### Marked-for-deletion page
- [ ] Show files marked for deletion
- [ ] Marking is per duplicate file, not per group
- [ ] V1 can be read-only / empty-state friendly
- [ ] Add placeholder action buttons for future delete/apply flow

---

## Workflow state / review tracking

### Group-level state
- [ ] Add duplicate group review table
- [ ] Track status:
  - [ ] new
  - [ ] viewed
  - [ ] reviewed
- [ ] Auto-mark group as viewed when opened
- [ ] Allow manual "mark reviewed"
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

## Safety and trust features

- [ ] Canonical file never deletable from viewer
- [ ] All destructive actions deferred until later phase
- [ ] Placeholder dialogs explain future actions clearly
- [ ] Show exactly why a file is canonical
- [ ] Show duplicate grouping basis clearly
- [ ] Keep action history/audit trail later
- [ ] Prefer soft delete/quarantine over permanent delete
- [ ] Add dry-run/preview before any future mutation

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
Meaning:
- keep canonical
- keep one selected duplicate
- delete all other duplicates

Future tasks:
- [ ] UI to select which duplicate to keep
- [ ] Confirmation dialog
- [ ] Preview exact files affected
- [ ] Log action
- [ ] Move removed files to quarantine first

### Delete duplicates
Meaning:
- keep canonical
- delete all duplicates

Future tasks:
- [ ] Mark duplicates for deletion
- [ ] Review queue before apply
- [ ] Quarantine instead of permanent delete
- [ ] Restore flow
- [ ] Final purge only as separate action

---

## Marked-for-deletion workflow

- [ ] Add mark/unmark per duplicate file
- [ ] Dedicated marked-for-deletion page
- [ ] Show grouped by canonical
- [ ] Show total reclaimable size
- [ ] Allow review before applying
- [ ] Add apply action later
- [ ] Add restore/unmark later
- [ ] Ensure stale/missing files handled safely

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

## Possible implementation order

### Phase 1
- [ ] Duplicate groups list
- [ ] Group detail page
- [ ] Compare page
- [ ] Group status tracking
- [ ] Metadata expansion
- [ ] Placeholder buttons only

### Phase 2
- [ ] Per-file marked-for-deletion state
- [ ] Marked-for-deletion page
- [ ] Basic action logging
- [ ] Canonical decision explanation improvements

### Phase 3
- [ ] Soft delete/quarantine
- [ ] Restore flow
- [ ] Apply/delete workflow
- [ ] Review notes/history
- [ ] Better reports

### Phase 4
- [ ] Performance optimization
- [ ] Advanced dedup/reporting features
- [ ] More media/document support
- [ ] Optional external/network access later

---

## Notes

- SHA-256 is sufficient for exact duplicate detection in practice
- Our differentiator is not just finding duplicates, but:
  - picking canonical intelligently
  - making decisions explainable
  - allowing human review
  - preserving user control
- Trust > speed
- Correctness > automation
- Reviewable workflow > hidden behavior
```
