# Vault

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux. Sigil prints full paths; they are shortened here.*

A **vault** keeps versions of a file or folder you still edit. Each version is its own Sigil. Editing never rewrites an old version. When you commit, Sigil makes a new version and points the “tip” at it. The older copies stay as they were. `vault` also has the alias `backup`.

## Start tracking, then commit changes

```
$ sigil vault track ./live-notes.txt
vault track → live-notes.txt.sigil  v1  23 bytes  digest=a5a36ae182c6

$ sigil vault status ./live-notes.txt
vault live-notes.txt  tip=v1  drift=match  live=live-notes.txt  tip_digest=a5a36ae182c6  live_digest=a5a36ae182c6

$ sigil vault versions ./live-notes.txt
vault live-notes.txt  tip=v1  versions=1  retention=full
  v1  v1.sg1  23 bytes  digest=a5a36ae182c6 *
```

`track` (alias: `init`) works on a regular file or a folder. A folder vault stores each version as a folder Sigil. In this run, `track` created a tidy container named `live-notes.txt.sigil` next to the live file. Older layouts used a sidecar folder ending in `.sgv`; `sigil tidy` can move that layout into `name.sigil/`.

Edit the live file, then check and commit:

```
$ sigil vault status ./live-notes.txt
vault live-notes.txt  tip=v1  drift=changed  live=live-notes.txt  tip_digest=a5a36ae182c6  live_digest=133d3f1756c2

$ sigil vault commit ./live-notes.txt
vault commit → v2  30 bytes  digest=133d3f1756c2

$ sigil vault versions ./live-notes.txt
vault live-notes.txt  tip=v2  versions=2  retention=full
  v1  v1.sg1  23 bytes  digest=a5a36ae182c6
  v2  v2.sg1  30 bytes  digest=133d3f1756c2 *
```

`status` reports whether the live bytes still match the tip: `match`, `changed`, `missing-seal`, or `missing-live` (and, in the design notes, `missing-vault` when the chart itself is gone). A commit is skipped when the live file already matches the tip, unless you pass `--force`.

The short `digest=` values are fingerprints, shortened in the status line. You do not need to type them.

## Restore an older version

`sigil vault restore ./live-notes.txt` writes the tip back over the live path, and mends a torn seal if needed. `sigil vault restore --version N ./live-notes.txt` restores version N. On a folder vault, `--force` is required if the live folder has uncommitted edits.

## Edit through an export folder

You can also export the current tip, edit that copy, and commit it as a new tip. The sealed versions stay untouched. This uses [Mount](Mount):

```
$ sigil mount ./live-notes.txt ./view --vault --export-dir ./dirty --writable
exported 1 file(s) → dirty  (writable dirty tree; seal intact)
re-seal: sigil vault commit --from-export ./dirty
source live-notes.txt.sigil/versions/v2.sg1
```

The export contains the live file and a `.sigil-dirty` marker. After you edit files under `dirty`:

```
$ sigil vault commit --from-export ./dirty
vault commit → v3  42 bytes  digest=b552a088b572
```

`--writable` only works with `--export-dir`. A FUSE mount stays read-only.

## Optional locks and history

`track` and `commit` accept `--mode seal`, `--pass-file`, and `--to` (see [Ward](Ward) and [Reflection and Seal](Reflection-and-Seal)). `sigil vault recipients` shows or sets remembered encrypt-to public keys; a later `commit` reuses them when you do not pass `--to`.

`sigil vault retention` shows or sets whether history is kept in full or only the newest N versions are kept “hot”. `sigil vault prune` drops old version seals and always keeps the tip. `sigil vault remove` (alias: `rm`) removes one named old version, never the tip. Light retention may need a cold copy or `--force-drop`. The deeper rules are in [docs/VAULT-RETENTION.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/VAULT-RETENTION.md).
