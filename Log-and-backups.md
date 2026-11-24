# Log and backups

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux. Sigil prints full paths; they are shortened here.*

A **segment log** is an archive that only grows. Each time you back up a folder, Sigil wraps every new or changed file as its own Sigil (a **segment**) and adds a line to the log’s list (the **INDEX**). Old entries are never rewritten. If the log is **signed**, a key you hold vouches for every addition, so you can later prove the archive was not altered. The log lives in a folder named `NAME.sigil/`.

This page covers the everyday commands: `init`, `add`, `ls`, `verify`, and `restore`. Other `sigil log` subcommands (proofs, compacting, private INDEX tools, and the like) are listed in `sigil log --help` and in [docs/SEGMENT-LOG.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/SEGMENT-LOG.md).

## Make a signing key and a log

```
$ sigil keygen -o me.sgk --pass-file my-pass.txt
identity → me.sgk  (passphrase-protected)  x25519 0eda9747995142f9d235f8fc52f7381291377c013e9a2fc676a6de5b7a3c690e
public → me.sgk.pub  (encrypt-to: --to me.sgk.pub)
attest seed is inside .sgk; sign with --key me.sgk
keep the passphrase safe: without it this identity cannot be opened (there is no reset)

$ sigil log init backup --identity me.sgk --identity-pass-file my-pass.txt
log backup.sigil  created (signed; signer db7be54268d5dff82fb60b4e117c1c9d5a6cf3621a58a04fd2b823b56c47b461)
public INDEX: no --pass / --to given, so file names, sizes and SHA-256s are stored in the clear (create the log with --pass or --to to seal them)
```

The long strings are key fingerprints in hexadecimal (digits 0–9 and letters a–f). You do not need to type them. The second line warns that this log keeps its list of file names readable. To keep names private, create the log with `--pass-file` or `--to`. Then `log ls` needs the same key to show names and sizes; verify, mend, and similar checks still work without it.

## Back up a folder

```
$ sigil log add backup Photos --identity me.sgk --identity-pass-file my-pass.txt
  + notes.txt  11 bytes  new → segment 1
  + sunset.txt  19 bytes  new → segment 2
log add backup.sigil from Photos: added 2, changed 0, unchanged 0, missing 0, skipped-special 0  root 6541bbce0e2ed359… (signed)
```

Run the same command again later; only new or changed files are added (it compares size and SHA-256, and needs no key for that comparison):

```
$ sigil log add backup Photos --identity me.sgk --identity-pass-file my-pass.txt
log add backup.sigil from Photos: added 0, changed 0, unchanged 2, missing 0, skipped-special 0  (nothing to do: log unchanged)
```

A file deleted from `Photos` stays in the log. Sigil reports it as missing and never removes it from the archive on its own. A changed file becomes a new version; the old one stays. Symlinks and special files are skipped and listed.

To leave something out, put one pattern per line in a `.sigilignore` file at the top of the folder (`#` starts a comment), or pass `--exclude 'PATTERN'` (repeatable). A skipped folder is skipped with everything inside it. `--dry-run` lists what would happen and writes nothing. Files already in the log are never removed by this.

You can also set the repair level and a lock on each added file, for example `--mode seal --to me.pub`. `sigil log append` seals one file (or stdin) as the next segment, if you are not backing up a whole folder.

## See what is in it

`--pretty` is the archivist view (colour on a terminal unless `NO_COLOR` is set; `SIGIL_ASCII=1` uses plain rules):

```
$ sigil log ls backup --pretty
  ──────────────────────────────────────────────────────────────────────────
  LOG       backup.sigil
  FORMAT    segment log, format 1
  SIGNED    yes, by key db7be54268d5dff8
  STATUS    healthy
            fast check: chain, HEAD, 2 segments present
            deep check NOT run (add --deep, or sigil log verify)
  FILES     2 live files · 0 tombstoned
  SIZE      30 B
  SEGMENTS  2 entries
  ──────────────────────────────────────────────────────────────────────────
  notes.txt                                                             11 B
  sunset.txt                                                            19 B
  ──────────────────────────────────────────────────────────────────────────
  ROOT      6541bbce0e2ed3597c92c8ccff46e45ecb195914a7c422904bacf8fee757135d
```

`ROOT` is one fingerprint of the whole archive at this moment. Write it down somewhere else if you want an independent pin. `--deep` with `--pretty` runs the full check (`sigil log verify`) instead of the fast one. A private INDEX needs `--pass-file` or `--identity` to show names, sizes, and fingerprints.

## Check and restore

```
$ sigil log verify backup
log verify backup.sigil (log, container, 2 segment(s), signed format 1)
verified 2 member(s)
result: healthy
```

`verify` needs no keys for the health check; with `--pass` / `--identity` it also unseals each segment. Exit 0 is healthy, 1 is warnings, 2 is problems.

Get a file or a folder back with `sigil log restore`. Every file is checked against the INDEX before anything is written. It never overwrites, and it refuses a file that has been marked deleted.

```
sigil log restore backup notes.txt -o notes-back.txt
sigil log restore backup . -o restored
```

`.` means everything, and it needs `-o`. `--at TIME` or `--seq N` selects an older version (`--at` accepts a date such as `2026-11-24`, which means the end of that day). `sigil log read` writes segment bytes to stdout or `-o` (default: all, in order).

You can also [mount](Mount) a log as one file per live segment (deleted entries omitted).

## What this is not

A log is not a substitute for a second copy in another place. It makes a growing, checkable archive of one tree. For a file you still edit in place, see [Vault](Vault). For spreading one Sigil across unplugged drives, see [Frost Rune](Frost-Rune).
