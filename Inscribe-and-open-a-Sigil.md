# Inscribe and open a Sigil

*Version 1.0, 24 November 2026. Commands checked against Sigil 1.0.0 (the main build of 24 November 2026). The examples were captured on Linux with that build.*

**Inscribe** means “make a Sigil”. The command is `sigil seal` (alias: `inscribe`). **De-scribe** means “get the original back”. The command is `sigil unseal` (aliases: `de-scribe`, `describe`).

## Make a Sigil

```
$ sigil seal -o photo.sg1 photo.bin
inscribed 2270725 bytes → photo.sg1
```

`-o` (or `--output`) is required: it is the new `.sg1` file. The input can be a file, a folder, or `-` to read data from a pipe. With a pipe, `--stdin-name NAME` sets the name stored inside (the default is `stdin`).

The default repair level is **Reflection**. For heavier damage, use Seal mode:

```
$ sigil seal --mode seal -o photo-strong.sg1 photo.bin
inscribed 2270725 bytes → photo-strong.sg1
```

`--mode` accepts `reflection` (the default), `seal`, or `glyph`. See [Reflection and Seal](Reflection-and-Seal).

To lock the file while you wrap it, add `--pass -` (type the passphrase when asked), `--pass-file PATH` (first line of a file only you can read), or `--to someone.pub` (only the matching key can open it). Details are in [Ward](Ward). Do not put the passphrase itself on the command line: `--pass VALUE` is refused.

## Get the original back

```
$ sigil unseal -o photo-back.bin photo.sg1
de-scribed 2270725 bytes → photo-back.bin
```

If the Sigil is locked, add `--pass-file PATH`, `--pass -`, or `--identity me.sgk` (and `--identity-pass-file` if that key file has its own passphrase).

Unsealing is all-or-nothing. The program writes to a temporary name next to your chosen output and renames it only after the whole file checks out. If it cannot restore the whole file, it leaves any existing output alone and exits with a non-zero code. For a folder, if any file in it cannot be restored, none are written.

`-o -` streams one file’s bytes to the terminal’s output (stdout). `--only PATH` pulls only those paths out of a folder wrap (repeatable).

If a Sigil will not open because of scattered bit flips, `unseal --repair` can try the same deeper repair that `mend` uses, in memory, and then open the result. It writes no separate repaired Sigil, and it writes the output only on success. This option is for a plain `.sg1` only. For a lasting repaired copy, use [Scry and Mend](Scry-and-Mend).

## Open in the usual app

`sigil open FILE.sg1` unwraps the file to a temporary folder, opens it in the usual application for that type of file, and deletes the temporary copy when you press Enter. `--keep` leaves the temporary copy in place. Locked files take the same `--pass-file` / `--identity` options as `unseal`.

`sigil open` needs a desktop session and a press of Enter. The flags above come from `sigil open --help`.

## Folders

```
$ sigil seal -o tree.sg1 Photos
folder 2 files, 30 bytes → tree.sg1

$ sigil unseal -o restored tree.sg1
```

`sigil path tree.sg1` (aliases: `walk`, `ls`) lists what is inside a folder Sigil without unpacking it. A captured listing of a two-file folder:

```
$ sigil path tree.sg1
trail  tree.sg1
kind   folder
files  2
file  notes.txt  11 bytes
file  sunset.txt  19 bytes
```

A locked folder pack needs its key to show names (`--pass-file`, `--pass -`, or `--identity`). Without the key, the command refuses and shows no names.

To browse a Sigil as a folder on disk, see [Mount](Mount).
