# CLAUDE.md — ⚠️ Generated mirror, DO NOT EDIT HERE

**This repository is the published GitHub-wiki mirror. It is generated. Do not
edit these files by hand — the next sync overwrites them and your changes are
lost.**

## Where to edit instead

The source of truth is `unheaded/wiki/` in the main repo:

```
unheaded/wiki/            ← EDIT HERE (source of truth, versioned with the code)
      │   scripts/sync-wiki.sh   (rsync)
      ▼
unheaded-wiki/  (this repo) → git push → GitHub wiki + wiki on :20002
```

## To publish a change

From the main `unheaded` repo (NOT here):

```bash
scripts/sync-wiki.sh --push        # sync source → this mirror, then push to GitHub
# add --prune to also delete pages that no longer exist in the source
```

If you find content here that is missing from `unheaded/wiki/`, migrate it into
the source (don't just edit it here) — otherwise the next sync's orphan report
will flag it, and a `--prune` would delete it.

## Notes

- `CLAUDE.md` (this file) is the mirror's own guard — the sync script preserves
  it and never treats it as a stray page or overwrites it from the source.
- Full process + naming conventions: `unheaded/wiki/CLAUDE.md`.
