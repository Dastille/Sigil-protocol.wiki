# Scry and Mend

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux.
The damaged files below were made on purpose from `photo.sg1` (the 2.2 MB example in [Getting started](Getting-started)), by overwriting part of it or flipping random bits.*

## The short version

```
sigil mend --scan damaged.sg1     # look first; writes nothing
sigil mend damaged.sg1            # repair into damaged.mended.sg1
sigil verify damaged.mended.sg1   # double-check the repaired copy
```

- `mend` never writes over the damaged file, and without `-o` it never writes over a file that already exists.
- It keeps the repaired copy only if it passes the full check. Otherwise it writes nothing.
- It needs no passphrase, even for a locked (encrypted) Sigil.
- Plain `mend` tries the **quick repair** first (rebuild from whole pieces that still check out), then the **deeper repair** for bit rot. `--hard-only` skips the deeper repair. `--soft` forces the deeper path and is kept for scripts; plain `mend` already does this when the quick repair fails.

`scry` (alias: `gaze`) and `verify` check a file without writing anything. If `scry` says `NOT recoverable`, do not give up yet: that check only counts pieces that are entirely intact. Run `sigil mend --scan FILE` before you abandon a copy.

## Example 1: a damaged stretch

Here 200,000 bytes in the middle of the file were overwritten with zeros, as a failing disk might do.

```
$ sigil scry torn.sg1
ok  v2  live=13/16 need=12 merkle=open keystone=intact orig=2270725 entropy=8000 name=photo.bin
attestation: none (no .sig beside this file)
needs repair: 13/16 shards intact (need 12) (run: sigil mend torn.sg1)
```

Three of the 16 pieces are damaged. 12 are needed and 13 are fine, so it can be repaired. `merkle=open` means the overall fingerprint no longer matches until it is repaired. The command still exited 0, because the file is repairable.

Look before repairing (optional):

```
$ sigil mend --scan torn.sg1
Scan: one damaged stretch (a wiped or unreadable area). Shards: 13 good, 3 damaged, 0 missing.
Repair: the quick repair should be enough.
Estimated time: under 10 seconds on a computer like the one this was measured on (a rough guess, padded high).
Nothing was written. To repair it: sigil mend torn.sg1
```

Repair:

```
$ sigil mend torn.sg1
mended torn.sg1 → torn.mended.sg1 (live 16/16, need 12, merkle ok)
Your repaired copy is torn.mended.sg1 (no -o given, so Sigil picked a new name next to the original). The damaged file was left as it is.
To double-check the repaired copy: sigil verify torn.mended.sg1

$ sigil verify torn.mended.sg1
ok  v2  live=16/16 need=12 merkle=closed keystone=intact orig=2270725 entropy=8000 name=photo.bin
attestation: none (no .sig beside this file)
```

The unwrapped repaired file matched the original, byte for byte. Run `mend` again and Sigil picks the next free name rather than overwrite anything:

```
$ sigil mend torn.sg1
mended torn.sg1 → torn.mended-2.sg1 (live 16/16, need 12, merkle ok)
```

To choose the name yourself, add `-o fixed.sg1`. If that file already exists, an explicit `-o` replaces it, but only after the repair has passed its check.

## Example 2: bit rot everywhere

Here 2,000 single bits were flipped at random across the whole file. Every piece now fails its own small checksum, so the simple check gives up:

```
$ sigil scry rot.sg1
NOT recoverable  v2  live=0/16 need=12 merkle=open keystone=intact orig=2270725 entropy=8000 name=photo.bin
attestation: none (no .sig beside this file)
NOT recoverable (live=0/16 need=12): too damaged to restore from this copy; find another copy or more pieces (sigil gather), then try again
```

This command exited with code 2. **Do not give up on the copy yet.** `scry` only counts pieces that are entirely intact. The scan looks closer:

```
$ sigil mend --scan rot.sg1
Scan: scattered small errors (bit rot). Shards: 0 good, 16 damaged, 0 missing.
Repair: needs the deeper repair, and the damage is heavy: it may take longer and may not succeed.
Estimated time: under 10 seconds on a computer like the one this was measured on (a rough guess, padded high).
Nothing was written. To repair it: sigil mend rot.sg1
```

And the deeper repair succeeded:

```
$ sigil mend rot.sg1
mended rot.sg1 → rot.mended.sg1 (live 16/16, need 12, merkle ok, soft salvage)
The quick repair was not enough, so Sigil used the deeper repair for bit rot. The result passed the full check (Merkle root and true name).
Your repaired copy is rot.mended.sg1 (no -o given, so Sigil picked a new name next to the original). The damaged file was left as it is.
To double-check the repaired copy: sigil verify rot.mended.sg1
```

The unwrapped repaired file matched the original, byte for byte.

## Several damaged copies

If you have more than one damaged copy of the same Sigil, you can pool the good pieces:

```
sigil mend copy1.sg1 copy2.sg1 -o fixed.sg1
```

Copies of different Sigils are refused. When several copies are given, the deeper repair is not used (one copy at a time).

## Long repairs

- On a terminal, after 5 seconds a one-line progress note shows the time so far and a rough time left. Short repairs stay quiet.
- On a terminal, if the estimate is over about 2 minutes, `mend` asks first. Only `y` starts; Enter or anything else writes nothing and exits with code 4. `--yes` (`-y`) skips the question.
- With nobody to ask (no terminal, or `--json`) and no `--max-secs`, a repair estimated over 15 minutes is skipped (code 4, nothing written); `--yes` runs it anyway.
- `--max-secs SECS` is for scheduled jobs: if the padded estimate is longer than `SECS`, nothing is written and the command exits 4.
- Ctrl-C once stops a running repair at the next safe point: nothing is written, the original is unchanged, exit 130. Ctrl-C twice quits at once.

The time estimate is a rough, padded guess from a model measured on one 8-core computer. On other machines it may be off. The scan itself is a hint, not a verdict: `mend` still makes the final call and still keeps a result only if it passes the full check.

The question, the unattended skip, and the pre-repair scan apply to a single Sigil. A large-file pack is not scanned by plain `mend` (so it is not asked about or skipped unless you pass `--max-secs`). Folder packs, atlas bags, and several copies at once are not scanned first.

On Windows, Ctrl-C ends a repair the default way, rather than stopping at a safe point. Still, nothing is written before the final check. This Windows behaviour is recorded in the project README and has not been re-verified.

## Result codes

Programs and scripts see a number when Sigil finishes (`echo $?` shows it in a terminal). These codes are also listed in `sigil --help`:

| Code | Meaning |
|---:|---|
| 0 | Done (repaired, or the scan ran; or a check was healthy / repairable) |
| 1 | Some other error (for example a file that is not a Sigil, or a missing key when one is required) |
| 2 | Too damaged (nothing written), or a usage error such as a refused `--pass VALUE` |
| 3 | Nothing could be checked |
| 4 | Repair skipped: too long, or you said no; nothing was written |
| 130 | Stopped with Ctrl-C: nothing was written |

`unseal` and `frost mend` with too few pieces exit 1, not 2. Scripts should treat any non-zero code as “not restored”.

## Limits

- Damage past the repair budget is refused. Keep a second copy somewhere else.
- A second Ctrl-C during the last instant of writing can leave a `*.mend-part` temporary file (never the finished output name).
- Locked Sigils made before 17 November 2026 keep only one copy of the small block that unlocks them. One damaged byte there can make the file unopenable even when the rest is intact, and `mend` refuses it. New locked Sigils store that block twice; seal older locked files again to get the second copy. This limit is documented in the README.
