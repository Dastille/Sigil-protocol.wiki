# Mount

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux. The FUSE example was also run on that same machine, which has `/dev/fuse` and `fusermount3`. Sigil prints full paths; they are shortened here.*

`sigil mount` lets you browse a Sigil, a folder pack, a [vault](Vault) tip, or a [segment log](Log-and-backups) as ordinary files. The sealed copy is never rewritten. Alias: `fuse`.

There are two ways to do it:

- **Export a folder** (`--export-dir DIR`). This works without FUSE. It writes a cleartext tree under `DIR`. The seal stays intact.
- **FUSE** (Linux). Files appear under a mount point and are decoded as you read them. The mount is read-only. You need FUSE on that computer (typically `/dev/fuse` and `fusermount3`).

FUSE mounting is checked on Linux only. macOS has not been verified.

## Export a folder (no FUSE)

```
$ sigil mount notes.sg1 ./view --export-dir ./export-tree
exported 1 file(s) → export-tree  (seal intact, read-only view)
source notes.sg1
```

The mount-point argument (`./view` here) is ignored when `--export-dir` is used, but it is still part of the command’s usage line. The exported tree in this run held `export-tree/notes.txt`, the original 23-byte file.

A folder Sigil exports every member:

```
$ sigil mount tree.sg1 ./view --export-dir ./export-folder
exported 2 file(s) → export-folder  (seal intact, read-only view)
source tree.sg1
```

That tree held `notes.txt` and `sunset.txt`. If the Sigil is locked, pass `--pass-file`, `--pass -`, or `--identity`, just as with `unseal`.

A read-only export has no `.sigil-dirty` marker and cannot be committed back. To edit and make a new vault version, see below.

## FUSE (read-only)

```
$ mkdir -p ./fuse-mnt
$ sigil mount notes.sg1 ./fuse-mnt
mounting notes.sg1 → fuse-mnt (read-only FUSE; Ctrl-C or `sigil umount` to leave)
```

The command keeps running until you unmount it. In another terminal (or after you are done reading):

```
$ ls fuse-mnt
notes.txt

$ sigil umount ./fuse-mnt
unmounted fuse-mnt
```

`umount` has the alias `unmount` and runs `fusermount3 -u`. For a vault tip, add `--vault`:

```
sigil mount ./live-notes.txt ./view --vault
```

`--writable` without `--export-dir` is refused: FUSE stays read-only.

## Edit a vault through a writable export

```
$ sigil mount ./live-notes.txt ./view --vault --export-dir ./dirty --writable
exported 1 file(s) → dirty  (writable dirty tree; seal intact)
re-seal: sigil vault commit --from-export ./dirty
```

The tree includes the file and a `.sigil-dirty` sidecar. Edit the files under `dirty`, then run `sigil vault commit --from-export ./dirty` to seal a **new** tip. Old versions stay untouched. Details are in [Vault](Vault).
