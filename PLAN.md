# Plan: Harden the Novel-to-Firestore Sync Pipeline

## Context

The GitHub Actions workflow in the novel repo (`psychic-petals-novel/.github/workflows/sync-to-db.yml`) triggers on pushes to `main` and runs `sync-novel.js` from the platform backend to push changed markdown chapters into Firestore. This plan addresses security, correctness, and robustness issues found in that pipeline.

---

## Fix 1 — Remove case-insensitive flag from path regex

**Files:** `psychic-petals-platform/backend/scripts/sync-novel.js`

Line 52 uses the `i` flag on the chapter path regex. On Linux (case-sensitive filesystem), a path like `MAIN/EPISODE-01/01-HELLO.MD` would match the regex but fail at `readFile`. Git paths on Linux are always case-sensitive, so the flag is incorrect.

- [x] Remove `i` flag from regex in `parseChapterPath` (line 52)
- [x] Verify existing tests still pass (they use lowercase paths)

---

## Fix 2 — Add file size limit on readFile

**Files:** `psychic-petals-platform/backend/scripts/sync-novel.js`

`readFile` has no size guard. A maliciously large `.md` file could cause OOM in CI.

- [x] Import `stat` from `node:fs/promises`
- [x] Add a `MAX_FILE_SIZE` constant (512 KB)
- [x] Check file size before `readFile` in `readChangedChapters` — skip and warn if oversized

---

## Fix 3 — Defense-in-depth path traversal check

**Files:** `psychic-petals-platform/backend/scripts/sync-novel.js`

`path.resolve(novelDir, filePath)` is called without verifying the resolved path stays inside `novelDir`. The regex implicitly prevents traversal, but if the regex is ever relaxed, this becomes a vulnerability.

- [x] After `path.resolve(novelDir, filePath)`, verify the result starts with `path.resolve(novelDir) + path.sep`
- [x] Skip and warn if the resolved path escapes the novel directory

---

## Fix 4 — Firestore batch chunking (≤500 operations)

**Files:** `psychic-petals-platform/backend/scripts/sync-novel.js`

Firestore batches cap at 500 operations. Each chapter `set()` is one operation. If >500 chapters are changed in a single push, the batch fails silently.

- [x] Add a `chunk(array, size)` helper function
- [x] Refactor the episode chapter loop to process chapters in chunks of 500
- [x] Each chunk gets its own `db.batch()` + `commit()`

---

## Fix 5 — Consolidate `buildNovelDocument` into shared util

**Files:** `psychic-petals-platform/backend/utils/novelUtils.js`, `psychic-petals-platform/backend/scripts/sync-novel.js`, `psychic-petals-platform/backend/routes/novels.js`

Two different `buildNovelDocument` functions exist with different signatures and timestamp strategies. This is a maintenance trap.

Shared function signature:

```javascript
/**
 * @param {object} opts
 * @param {object} [opts.currentData] - Existing Firestore doc (sync script)
 * @param {object} [opts.body] - Request body (API routes)
 * @param {string|FieldValue} opts.timestamp - ISO string or FieldValue.serverTimestamp()
 * @param {boolean} [opts.includeId=false] - Include _id field (sync script only)
 */
export function buildNovelDocument({ currentData, body, timestamp, includeId = false })
```

- [x] Write shared `buildNovelDocument` in `novelUtils.js`
- [x] Update `sync-novel.js` to import and use it (`includeId: true`)
- [x] Update `routes/novels.js` to import and use it (pass `FieldValue.serverTimestamp()`)
- [x] Remove old implementations from both files
- [x] Update `sync-novel.test.js` — adjust imports and expectations for `_id` handling
- [x] Add tests covering both `currentData` and `body` paths

---

## Fix 6 — Hard-delete removed chapters from Firestore

**Files:** `psychic-petals-novel/.github/workflows/sync-to-db.yml`, `psychic-petals-platform/backend/scripts/sync-novel.js`

Deleted chapters are never removed from Firestore. The workflow filters with `--diff-filter=ACMR` (excludes `D`). There is no delete logic.

### Script changes

- [x] Add `--deleted` arg parsing in `parseArguments` (returns `deletedFiles` array)
- [x] Add `deleteChapters(deletedFiles)` function:
  1. Parse each path with `parseChapterPath`
  2. Delete Firestore doc at `novels/{id}/episodes/{ep}/chapters/{ch}`
- [x] Call `deleteChapters` before upserts in `main()`
- [x] After deletion, recalculate affected episode `totalWords` (reuse existing logic)

### Workflow changes

- [x] Add a `Find deleted chapter files` step:
  ```yaml
  - name: Find deleted chapter files
    id: deleted
    working-directory: novel
    env:
      BEFORE: ${{ github.event.before }}
      SHA: ${{ github.sha }}
    run: |
      if [ "$BEFORE" = '0000000000000000000000000000000000000000' ] || ! git cat-file -e "$BEFORE^{commit}" 2>/dev/null; then
        DELETED=""
      else
        DELETED=$(git diff --diff-filter=D --name-only "$BEFORE" "$SHA" -- 'main/**/*.md')
      fi
      DELETED=$(printf '%s' "$DELETED" | paste -sd, -)
      echo "files=$DELETED" >> "$GITHUB_OUTPUT"
  ```
- [x] Add `DELETED_FILES: ${{ steps.deleted.outputs.files }}` env to the sync step
- [x] Pass `--deleted "$DELETED_FILES"` to the sync script invocation

---

## Fix 7 — Add tests for new and changed logic

**Files:** `psychic-petals-platform/backend/scripts/sync-novel.test.js`

- [x] Add tests for `deleteChapters` — mock Firestore, verify correct doc deletion
- [x] Add test for batch chunking — verify >500 items are split correctly
- [x] Add test for path traversal rejection — `../` paths are skipped
- [x] Add tests for shared `buildNovelDocument` covering both call patterns
- [x] Add test for oversized file rejection

---

## Fix 8 — Pin platform repo checkout to commit SHA

**Files:** `psychic-petals-novel/.github/workflows/sync-to-db.yml`

The workflow checks out the platform repo at its default branch. A malicious push to platform `main` would run with the Firebase service account key.

- [ ] Add `ref:` to the platform checkout step with a pinned SHA
- [ ] Add a comment with date and reason: `# Pinned YYYY-MM-DD — update after platform changes`
- [ ] Pin to the final SHA after all other fixes in this plan are committed to the platform repo

---

## Execution Order

```
Fix 1 (regex)      — standalone, 1 line
Fix 2 (file size)  — standalone
Fix 3 (path guard) — standalone
Fix 4 (batch)      — standalone
/ Fix 5 (consolidate)— do before Fix 6 to avoid import conflicts
/ Fix 6 (delete)     — depends on Fix 5
Fix 7 (tests)      — after Fixes 1-6
Fix 8 (pin SHA)    — last, after all platform changes are committed
```
