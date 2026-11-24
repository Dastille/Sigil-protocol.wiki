# Recovery folder

*Version 1.0, 24 November 2026. Output captured from the script in Sigil 1.0.0 (the main build of 24 November 2026) on Linux, using that same `sigil` program as the included binary.*

A `.sg1` file is not self-extracting: opening or repairing it needs the `sigil` program (or the web lab). A **recovery folder** is a small companion directory you keep next to an archive so that, years later, you still have the program, a checksum list, the format specification, and a plain-English instruction file.

It is made by the script `scripts/make-recovery-kit.sh` in the Sigil source repository. The script’s filename still says “kit”; the folder it writes is called `sigil-recovery/`. In everyday use, call that folder the recovery folder.

## What it contains

On this run, for a single archive `photo.sg1`:

```
sigil-recovery/
  RECOVER.txt
  SHA256SUMS
  ARCHIVES.sha256
  SIGNING-KEY.pub
  spec/sigil-v1.txt
  bin/sigil
```

- `bin/sigil` — a copy of the program (you can add more with `--bin`, for example a Windows or macOS build).
- `spec/sigil-v1.txt` — the format specification.
- `RECOVER.txt` — step-by-step instructions for checking, opening, and repairing.
- `SHA256SUMS` — checksums of the files *inside this folder* (the program, the instructions, the key, the spec). This only catches accidental damage to the folder itself.
- `ARCHIVES.sha256` — checksums of the archives as they were when the folder was made. The archives are **not** copied into the folder; they stay where they are and are hashed in place.
- `SIGNING-KEY.pub` — a copy of the project’s official [release public key](Verify-a-download) (id `6AA9D817CBAC87FA`). Compare it with the README, with `keys/sigil-release.pub` in the source, and with a paper copy you already have. A swapped folder can also swap its own copy of the key, so do not trust only the copy in this folder.

The folder holds no passphrases and no secret keys.

## Make one

From a checkout of the source, with `sigil` on your `PATH` (or set `SIGIL` to the program you want included):

```
mkdir -p /path/to/dest
scripts/make-recovery-kit.sh --dest /path/to/dest --check photo.sg1
```

`--dest` is the parent directory; the script creates `DEST/sigil-recovery/`. The destination folder must already exist. `--check` first runs `sigil scry` on each `.sg1` (or `sigil log verify` on a log folder) with the program that will be stored, and refuses to write the folder if an archive is damaged or unreadable. No keys are used for that check.

A captured run (paths shortened):

```
$ scripts/make-recovery-kit.sh --dest recovery-dest --bin /path/to/sigil --dry-run photo.sg1
would write recovery-dest/sigil-recovery/
  RECOVER.txt
  SHA256SUMS
  ARCHIVES.sha256
  SIGNING-KEY.pub
  spec/sigil-v1.txt
  bin/sigil
  (hash only) photo.sg1

$ scripts/make-recovery-kit.sh --dest recovery-dest --bin /path/to/sigil --check photo.sg1
checked: photo.sg1
recovery kit: recovery-dest/sigil-recovery (1 binary, spec, SIGNING-KEY.pub, RECOVER.txt, SHA256SUMS, ARCHIVES.sha256)
copy it next to the archives; check with: (cd recovery-dest/sigil-recovery && sha256sum -c SHA256SUMS)
compare SIGNING-KEY.pub with the README and a paper copy before trusting it
```

(The script’s status line still says “recovery kit”. The directory name is `sigil-recovery`.)

Useful options, from the script’s own help:

- `--bin FILE` — include another `sigil` program (repeatable), for example a build for another operating system. The default is `$SIGIL` or `sigil` on your `PATH`.
- `--spec FILE` — the format specification to include (default: `docs/sigil-v1.txt` in the source).
- `--minisig FILE` — copy an official release signature (`SHA256SUMS.minisig`) into the folder when you have one. This is the signature of the *release* checksum list, not of this folder’s own `SHA256SUMS`. No official release has been signed yet; see [Verify a download](Verify-a-download).
- `--dry-run` — list what would be written; write nothing.
- `--force` — replace an existing recovery folder.

The script refuses passphrases and secret keys: it will not take `.sgk`, `.key`, `.pem`, or a minisign private key (a file whose first line is `untrusted comment: minisign encrypted secret key`). It always copies the project public key as `SIGNING-KEY.pub`. Exit 0 means the folder was written (or planned); 2 is bad input; 3 means it could not write.

## Use it later

Follow `RECOVER.txt` in the folder. In short:

1. Check the folder: `sha256sum -c SHA256SUMS` (macOS: `shasum -a 256 -c SHA256SUMS`).
2. Compare `SIGNING-KEY.pub` with a copy of the public key you already trust.
3. Run `bin/sigil scry ARCHIVE.sg1` (on Linux or macOS, `chmod +x bin/sigil` first if needed).
4. If the archive is healthy, `bin/sigil unseal ARCHIVE.sg1 -o restored`. If it is damaged, repair a copy first with `bin/sigil mend` (no passphrase needed), then unseal the repaired copy. Locked archives still need your passphrase or key file, which is not in this folder.

The program copy in `bin/` is a fingerprint-checked extra copy of the tool, not a second copy of your archive. Keep spare copies of the archives themselves on more than one drive.
