```md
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
- [ ] Define category-based subdirectories
  - [ ] photos
  - [ ] videos
  - [ ] music
  - [ ] docs
  - [ ] pdfs
  - [ ] presentations
  - [ ] others
- [ ] Define date-based organization rules where applicable
- [ ] Define canonical naming/path rules
- [ ] Keep structure understandable to user, not opaque

### Copy decision rules
- [ ] Copy canonical only by default
- [ ] Allow optional copy of user-selected duplicates
- [ ] Allow per-group decision: copy / skip
- [ ] Allow batch copy of reviewed groups
- [ ] Ensure canonical chosen for copy is visible and understandable
- [ ] Show why a particular file is being copied

### Timestamp and metadata preservation
- [ ] Preserve mtime/atime as needed
- [ ] Keep EXIF/embedded metadata intact
- [ ] Preserve filesystem timestamps as far as practical
- [ ] Record original source path in DB/log
- [ ] Record copied-to destination path in DB/log

### Collision handling
- [ ] If target path already exists, detect whether it is same content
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
- [ ] Show popup/confirmation explaining exact action
- [ ] Show copy status in viewer

### CLI integration
- [ ] Add CLI command to copy canonical files to organized output
- [ ] Add CLI dry-run mode
- [ ] Add CLI filter options
  - [ ] reviewed only
  - [ ] canonical only
  - [ ] by media type
  - [ ] by source path/device
- [ ] Add CLI option to resume interrupted copy runs
- [ ] Add CLI report output

### Safety and workflow
- [ ] Make copy a separate step from scan/dedup
- [ ] Make copy a separate step from delete
- [ ] Allow review before copy
- [ ] Allow copy only after group is reviewed, if desired
- [ ] Keep copy idempotent where possible
- [ ] Ensure rerun does not produce confusing duplicates in output library

### Later improvements
- [ ] Support sidecar file copy if needed
- [ ] Support live progress view in UI
- [ ] Support batch copy queue
- [ ] Support re-copy verification job
- [ ] Support export of copy manifest
```
