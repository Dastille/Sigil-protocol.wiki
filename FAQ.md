# Frequently asked questions

*Version 1.0, 24 November 2026. Answers are from Sigil 1.0.0 (the main build of 24 November 2026) and the checks described on the other wiki pages, unless marked otherwise.*

**How do I install Sigil?**
Build it from source; there is no official signed download yet. See [Getting started](Getting-started). It is not an apt package, so `apt-get update` will not update it.

**How much bigger does Sigil make my files?**
About a third bigger in the default Reflection mode (a 2,270,725-byte file became 3,031,077 bytes) and about twice as big in Seal mode (4,544,885 bytes). Glyph mode adds only a little labelling overhead and has no repair data. See [Reflection and Seal](Reflection-and-Seal).

**How much damage can it survive?**
Reflection: any 4 of its 16 pieces can be lost or ruined; Seal: any 8 of 16. Scattered bit rot inside the pieces can often be repaired past that, because the deeper repair fixes small errors inside each piece instead of throwing the piece away. In a test on that same 2.2 MB file, 2,000 flipped bits spread over every piece were repaired exactly. Heavy damage is refused, never guessed. See [Scry and Mend](Scry-and-Mend).

**Can a repair ever give me a wrong file?**
Sigil keeps a repaired file only if it matches the fingerprints stored when the Sigil was made (a hash tree over the pieces, and for an unlocked Sigil a SHA-256 fingerprint of the original). If it does not match, nothing is written.

**`scry` says NOT recoverable. Is my file gone?**
Not always. `scry` counts only pieces that are completely intact. If bit rot touched every piece, run `sigil mend --scan FILE`; if it says “deeper repair”, try `sigil mend FILE`. See [Scry and Mend](Scry-and-Mend).

**Will `mend` overwrite my damaged file?**
No. Without `-o` it writes `name.mended.sg1` next to it (or `-2`, `-3` if that name is taken). If you name an output with `-o` and that file exists, it is replaced, but only after the repair has passed its check.

**Do I need my passphrase to repair a locked Sigil?**
No. Checking and repairing work without it. Opening the repaired file still needs the passphrase or key. See [Ward](Ward).

**I forgot my passphrase. Can it be reset?**
No. Nobody can open a locked Sigil without its passphrase or key file. See [Ward](Ward).

**Is Sigil a backup program?**
No. It makes each copy far more resistant to damage and can prove an archive was not altered, but you still need copies in more than one place. [Frost Rune](Frost-Rune) helps spread one Sigil over several drives. [Log and backups](Log-and-backups) grows an archive of a folder over time. [Vault](Vault) keeps versions of a file you still edit.

**A repair is taking long. Can I stop it?**
Yes. Press Ctrl-C once. Sigil stops at the next safe point, writes nothing, and leaves your file unchanged. Pressing Ctrl-C twice quits immediately. See [Scry and Mend](Scry-and-Mend).

**Can I run repairs from a scheduled job?**
Yes. With nobody at the screen, repairs estimated at over 15 minutes are skipped (result code 4) so a job never runs for hours unnoticed. `--max-secs SECS` sets your own limit and `--yes` runs it regardless.

**Can older versions of Sigil open new files?**
Not always. Locked Sigils made since 17 November 2026 (which keep two copies of their key wrap) are refused by older builds; nothing wrong is written. Upgrade Sigil to open them. When in doubt, open a file with a build at least as new as the one that made it.

**Does Sigil work on Windows and macOS?**
It is built and tested on Linux. It is written in Rust and is expected to build elsewhere, but those systems are not part of the regular checks. On Windows, Ctrl-C ends a repair at once instead of stopping at a safe point (still nothing is written before the final check); that Windows behaviour is recorded in the README and has not been re-verified.

**How do I check that a download is official?**
Use the minisign public key (id `6AA9D817CBAC87FA`). No official release has been signed yet. See [Verify a download](Verify-a-download).

**What should I keep next to an archive so I can open it years later?**
A [recovery folder](Recovery-folder): a copy of the program, checksums, the format specification, and a plain-English `RECOVER.txt`. It does not include passphrases or secret keys.

**Can I browse a Sigil like a folder?**
Yes. `sigil mount … --export-dir DIR` writes a folder you can browse, and does not need FUSE. On Linux, `sigil mount FILE MOUNTPOINT` can also use FUSE (read-only). See [Mount](Mount).

**What is a Ward?**
The lock on a Sigil: a passphrase or a key. See [Ward](Ward).

**What is channel / mana?**
A way to send a Sigil as many small packets (`.mana` files) over an unreliable link; any large enough set rebuilds it. The command is `sigil deluge --channel` (the older flag `--fountain` still works), and `sigil gather` rebuilds from the packets. The flags are from `sigil deluge --help` and the README.

**Current limits worth knowing**

- There is no self-extracting archive and no official signed release yet.
- Time estimates for repair were measured on one 8-core computer and may be off elsewhere.
- `sigil doctor --scrub` does not check Frost Rune `.sgp` pieces; use `frost mend` and `verify`.
- A segment-log batch is sealed and read in memory, so batches larger than available memory do not work; keep huge files as separate Sigils.
- Encrypted folder packs still reveal how many files they hold and their total encrypted size (not names or per-file sizes).
- The web lab still writes the older one-copy key-wrap layout for locked files. Prefer the command-line program for new locked archives.
