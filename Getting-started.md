# Getting started

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux.*

## 1. Install

There is no official signed download yet, so you build Sigil from its source. (When a signed release is published, [verify the download](Verify-a-download) before you run it.)

You need the Rust tools from [rustup.rs](https://rustup.rs) (one command on Linux and macOS). Then, in a terminal:

```
git clone https://github.com/Dastille/Sigil-protocol.git
cd Sigil-protocol
cargo install --path crate/sigil
```

This puts the `sigil` program in your personal program folder (`~/.cargo/bin`). Check that the folder is on your `PATH`, then:

```
$ sigil --version
sigil 1.0.0 (commit 1a2b3c4)
```

The part in brackets is the exact source commit this copy was built from. A `-dirty` suffix means the checkout had uncommitted changes; `unknown` means it was built without git (for example from a source archive).

`cargo build --release` also works; the program is then `target/release/sigil`.

Sigil is not an apt package, so `sudo apt-get update` will not update it. On Linux it is built and tested regularly. It is written in Rust and is expected to build on Windows and macOS, but those systems are not part of the regular checks.

## 2. Wrap a file (seal)

Here a 2.2 MB file, `photo.bin` (2,270,725 bytes), is wrapped into `photo.sg1`:

```
$ sigil seal -o photo.sg1 photo.bin
inscribed 2270725 bytes → photo.sg1
```

“Inscribed” is Sigil’s word for “wrapped”. The same command is also called `inscribe` (`sigil inscribe` is an alias of `sigil seal`). The Sigil is about a third bigger than the original (3,031,077 bytes). That extra third is the repair data. This default setting is called **Reflection**: the file is split into 16 pieces and any 12 of them are enough to rebuild it, so about a quarter of the file can be lost. Other levels are explained in [Reflection and Seal](Reflection-and-Seal).

## 3. Check it (scry)

```
$ sigil scry photo.sg1
ok  v2  live=16/16 need=12 merkle=closed keystone=intact orig=2270725 entropy=8000 name=photo.bin
attestation: none (no .sig beside this file)
```

How to read it:

- `ok` — the file is healthy.
- `live=16/16 need=12` — all 16 pieces are intact, and 12 are needed.
- `merkle=closed` — the overall fingerprint of the pieces matches.
- `keystone=intact` — the spare copies of the file’s header (its label) are fine.
- `attestation: none` — nobody has signed this Sigil (signing is optional).

`sigil verify photo.sg1` does the same kind of check. Neither needs a passphrase, and neither changes anything. If a later check looks bad, see [Scry and Mend](Scry-and-Mend) before you give up on the copy.

## 4. Get the original back (unseal)

```
$ sigil unseal -o photo-back.bin photo.sg1
de-scribed 2270725 bytes → photo-back.bin

$ cmp photo.bin photo-back.bin && echo same bytes
same bytes
```

“De-scribed” means “unwrapped”. The `cmp` line shows the copy is identical to the original, byte for byte. `unseal` also accepts the aliases `de-scribe` and `describe`.

Folders work the same way: `sigil seal -o tree.sg1 myfolder` and `sigil unseal -o restored tree.sg1`. More detail is in [Inscribe and open a Sigil](Inscribe-and-open-a-Sigil).

To lock a file so only you can read it, see [Ward](Ward). To keep a way back next to an archive (the program and a short instruction file), see [Recovery folder](Recovery-folder).
