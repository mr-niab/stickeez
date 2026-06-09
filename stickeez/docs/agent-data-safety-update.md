# Stickeez data safety and deletion hardening brief

## Goal
Update Stickeez so that:
- no user data is lost through normal app behaviour, parsing errors, or accidental destructive actions
- only the authenticated owner can permanently delete data
- all sticky-related data can be restored after accidental deletion
- the app remains simple, single-user, and maintainable

## Current problems to fix
1. **Unsafe corruption handling**
   - The current load flow removes the saved app state if parsing fails.
   - This must stop immediately.
   - A read failure must never destroy the only stored copy.

2. **Split persistence model**
   - Notes, arrows, and sections are stored separately.
   - This increases the risk of partial saves, mismatched restores, and inconsistent board state.

3. **Immediate destructive deletion**
   - Notes are removed from active state immediately and only protected by a short undo window.
   - Arrows and sections also support removal flows.
   - This is not sufficient for a “no data is lost” requirement.

4. **No real ownership enforcement**
   - The app currently behaves like a local single-user app, but there is no authentication or server-side permission layer.
   - Anyone with access to the same browser profile can trigger deletions.

## Required outcome
Implement a safer architecture with:
- authenticated single-user ownership
- soft delete instead of immediate hard delete
- durable recovery paths
- last-known-good backups
- import/export capability
- explicit permanent deletion rules

## Architecture recommendation
Use **Supabase** for auth, database, and row-level security.

### Why
- fastest path to production-safe single-user ownership
- simple email/password or magic link auth
- row-level security can enforce that only the owner can update or delete rows
- good fit for a lightweight app moving from browser-only storage to durable sync

## Data model
Use a normalized model with ownership and soft-delete fields.

### tables

#### profiles
- `id uuid primary key` — same as auth user id
- `email text`
- `created_at timestamptz`

#### boards
- `id uuid primary key`
- `owner_id uuid not null`
- `title text not null default 'Paper Space'`
- `pan_x numeric not null default 0`
- `pan_y numeric not null default 0`
- `zoom numeric not null default 1`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`
- `deleted_at timestamptz null`

#### notes
- `id uuid primary key`
- `board_id uuid not null`
- `owner_id uuid not null`
- `title text not null default 'Untitled'`
- `body text not null default ''`
- `raw_ink jsonb not null default '[]'::jsonb`
- `color text not null default 'yellow'`
- `label text not null default 'Idea'`
- `x numeric not null default 80`
- `y numeric not null default 130`
- `width numeric not null default 220`
- `height numeric not null default 0`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`
- `deleted_at timestamptz null`

#### arrows
- `id uuid primary key`
- `board_id uuid not null`
- `owner_id uuid not null`
- `from_note_id uuid not null`
- `to_note_id uuid not null`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`
- `deleted_at timestamptz null`

#### sections
- `id uuid primary key`
- `board_id uuid not null`
- `owner_id uuid not null`
- `title text not null default 'Section'`
- `x numeric not null`
- `y numeric not null`
- `width numeric not null`
- `height numeric not null`
- `created_at timestamptz not null default now()`
- `updated_at timestamptz not null default now()`
- `deleted_at timestamptz null`

#### snapshots
- `id uuid primary key`
- `board_id uuid not null`
- `owner_id uuid not null`
- `reason text not null` — e.g. `autosave`, `before_import`, `before_restore`, `manual_export`
- `payload jsonb not null`
- `created_at timestamptz not null default now()`

## Row-level security
Create policies so only the authenticated owner can read, insert, update, soft delete, restore, or permanently delete their own rows.

### policy rules
- select: `owner_id = auth.uid()`
- insert: `owner_id = auth.uid()`
- update: `owner_id = auth.uid()`
- delete: `owner_id = auth.uid()`

Never trust the client alone to protect deletion.
Permanent delete must be enforced server-side.

## Persistence rules

### 1. Stop destructive parse recovery
Replace the current load behaviour.

#### Do not
- never delete stored data because JSON parsing failed
- never overwrite existing persisted state with empty fallback state after a failed read

#### Do instead
- attempt to load the current persisted state
- if load fails, attempt to load `lastKnownGood`
- if that fails, attempt the most recent snapshot
- surface a non-destructive recovery message in the UI
- preserve the corrupted payload for diagnostics instead of deleting it

### 2. Version all persisted state
All exported or locally cached app state must use a single versioned payload shape:

```json
{
  "version": 3,
  "board": { "id": "...", "title": "Paper Space", "panX": 0, "panY": 0, "zoom": 1 },
  "notes": [],
  "arrows": [],
  "sections": [],
  "meta": {
    "savedAt": "ISO_DATE",
    "source": "local-cache | supabase | import",
    "schemaVersion": 3
  }
}
```

### 3. Keep last-known-good backups
Maintain these local recovery layers even after moving to Supabase:
- `stickeez:current`
- `stickeez:lastKnownGood`
- `stickeez:recovery:<timestamp>` rolling snapshots, capped to a sensible number like 10

Write order:
1. validate next state
2. write `current`
3. verify read-back if practical
4. promote to `lastKnownGood`
5. periodically append a rolling recovery snapshot

### 4. Save atomically from one source of truth
The in-memory state should be a single canonical object containing:
- board
- notes
- arrows
- sections
- version metadata

Do not save notes, arrows, and sections independently once the refactor is complete.

## Deletion model

### Soft delete only in main UI
For notes, arrows, sections, and boards:
- delete in the main UI must set `deleted_at`
- default queries must filter to `deleted_at is null`
- restore must clear `deleted_at`
- permanent delete must be a separate action inside Trash

### Trash behaviour
Implement a Trash view.

#### User flow
1. user deletes an item
2. item disappears from active board
3. toast confirms move to Trash and offers Undo
4. item remains recoverable from Trash until permanently deleted
5. permanent delete requires explicit confirmation

#### Trash screen states
- loading state: skeleton or spinner while fetching trashed items
- empty state: “Trash is empty”
- success state: restore or permanent delete confirmation toast
- error state: failed restore/delete message with retry

### Permanent delete rules
Permanent deletion should require:
- authenticated owner session
- item already in Trash
- confirmation modal with clear destructive copy
- server-side delete authorization

Optional: require typing `DELETE` for permanent board deletion.

## Auth requirements
Implement single-user auth with Supabase Auth.

### Recommended auth flow
- magic link or email/password
- on first successful login, create profile row
- all writes attach `owner_id = auth.user.id`
- all reads filter by authenticated owner
- unauthenticated users can see only a login screen

### App states
- loading session
- unauthenticated login screen
- authenticated board screen
- expired session prompt
- auth error state

## Import/export and backups

### Export
Provide manual export as JSON.
Export must include:
- board
- notes
- arrows
- sections
- schema version
- export timestamp

### Import
Import must:
- validate schema version
- validate required fields
- create a snapshot before import
- reject invalid payloads without altering current data
- show import success or error state clearly

### Automatic snapshots
Create snapshots:
- before import
- before restore operations
- before destructive bulk actions
- periodically during editing, throttled to avoid excessive writes

## Validation and safety rules

### Client validation
Validate before save or sync:
- required ids present
- numeric coordinates are finite
- width/height within sane bounds
- title/body are strings
- references such as arrow note ids exist

### Conflict handling
Because this is a single-user app, keep conflict logic simple:
- latest successful write wins
- keep `updated_at`
- preserve a snapshot before applying risky merges or imports

## UI work required

### Screens/components
- login screen
- main board screen
- trash screen
- import/export controls
- recovery modal or recovery banner
- destructive confirmation modal
- autosave status indicator

### Existing interactions to update
- note delete button
- section delete button
- arrow delete interaction
- any bulk delete or clear-board behaviour

### UX states to support
- loading
- empty
- success
- error
- offline
- restoring
- syncing

## Implementation plan

### Phase 1 — immediate hardening in current app
Do this first, even before backend migration:
1. remove any code path that deletes persisted state on parse/load failure
2. introduce a single versioned state object for board, notes, arrows, and sections
3. add `lastKnownGood` and rolling recovery snapshots in local storage
4. replace immediate hard delete with soft delete in local state
5. add Trash UI and restore flow
6. add JSON export/import with validation

### Phase 2 — backend ownership and durable storage
1. add Supabase project
2. add auth flow
3. create tables and RLS policies
4. migrate local state to backend for authenticated owner
5. keep local cache for offline recovery and quick startup
6. sync soft delete and restore with backend

### Phase 3 — cleanup and confidence
1. add migration logic from legacy local-only state
2. add telemetry/logging for load and recovery failures if appropriate
3. add tests for parse failure, restore, import rejection, and permanent delete confirmation
4. add manual recovery instructions in docs

## Testing checklist

### Data safety
- corrupted local cache does not erase last-known-good state
- invalid import cannot overwrite live data
- refresh after autosave preserves notes, arrows, and sections
- browser offline mode still preserves local edits until sync resumes

### Deletion safety
- delete sends items to Trash only
- Undo restores item correctly
- Trash restore works after reload
- permanent delete removes only the selected trashed item
- only authenticated owner can delete or restore data

### Edge cases
- deleting a note with connected arrows also handles arrow state safely
- restoring a note restores dependent relationships correctly or explains conflicts
- deleting a board with content requires stronger confirmation
- legacy local storage migrates without data loss

## Non-negotiables
- never delete persisted data because parsing failed
- never permanently delete from the main board UI
- never allow unauthenticated deletion
- never rely only on client-side checks for ownership
- never import over live data without creating a snapshot first

## Deliverables
Produce:
1. updated storage module
2. Supabase schema and RLS policies
3. auth flow integration
4. Trash UI
5. import/export flow
6. recovery and backup logic
7. migration path from current local storage format
8. tests covering corruption, restore, import, and delete permissions

## Definition of done
This work is complete when:
- data is recoverable after accidental deletion
- corrupted persisted state does not wipe user content
- all destructive actions are reversible until explicitly permanently deleted
- only the authenticated owner can permanently delete data
- legacy local data migrates safely into the new model
