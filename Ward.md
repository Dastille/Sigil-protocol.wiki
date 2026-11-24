# Ward

*Version 1.0, 24 November 2026. Output captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux.*

A plain Sigil protects a file from **damage**, not from **reading**: anyone who has the file can open it. A **Ward** is the lock that keeps it private. There is no `ward` command. You add the lock when you inscribe the file, and you use the same lock when you open it.

| Way | You keep | Good for |
|---|---|---|
| Passphrase | a long phrase you remember | your own files |
| Key file (“encrypt-to”) | a key file (`.sgk`) and its public half (`.pub`) | files for yourself on other machines, or for someone else |

Both use AES-256-GCM, a standard, widely reviewed method of encryption. A passphrase is stretched with Argon2id, a method designed to make guessing slow.

## Lock with a passphrase

Sigil does not accept the passphrase typed straight into the command, because other programs on the computer could see it. Either type it when asked (`--pass -`), or put it on the first line of a file that only you can read (`chmod 600 my-pass.txt`):

```
$ sigil seal --pass-file my-pass.txt -o secret.sg1 photo.bin
inscribed 2270725 bytes → secret.sg1

$ sigil scry secret.sg1
ok  v3  live=16/16 need=12 merkle=closed keystone=intact label=private (name, size and fingerprint inside the lock)
attestation: none (no .sig beside this file)
```

Without the key, even the file name and size stay hidden (`label=private`). Opening it:

```
$ sigil unseal -o secret-out.bin secret.sg1
passphrase or --identity required

$ sigil unseal --pass-file wrong-pass.txt -o secret-out.bin secret.sg1
could not unwrap CEK — need matching --identity or passphrase

$ sigil unseal --pass-file my-pass.txt -o secret-out.bin secret.sg1
de-scribed 2270725 bytes → secret-out.bin
```

(The first command was run with no keyboard attached; at a terminal it asks for the passphrase. “CEK” is the content key, the random key that actually locks the file.)

Typing the passphrase into the command is refused:

```
$ sigil seal --pass 'correct horse battery staple' -o x.sg1 photo.bin
error: --pass <PASS>: a passphrase given as --pass VALUE is refused: it is visible to other programs on this computer (process list) and may be saved in your shell history. Use --pass-file PATH (a file only you can read, e.g. --pass-file <(pass show sigil)) or --pass - (type it, hidden)
```

That command exited with code 2 and wrote nothing. The same rule applies to `--seal-pass VALUE` and to `--ward PATH=PASSWORD` written on the command line: they are refused. For a per-file password inside a folder wrap, use `--ward-file` (see below).

## Lock to a key file (encrypt-to)

Make a key pair once. The secret half (`me.sgk`) is itself locked with a passphrase:

```
$ sigil keygen -o me.sgk --pass-file my-pass.txt
identity → me.sgk  (passphrase-protected)  x25519 0eda9747995142f9d235f8fc52f7381291377c013e9a2fc676a6de5b7a3c690e
public → me.sgk.pub  (encrypt-to: --to me.sgk.pub)
attest seed is inside .sgk; sign with --key me.sgk
keep the passphrase safe: without it this identity cannot be opened (there is no reset)
```

The long string of letters and digits is the public key written in hexadecimal (digits 0–9 and letters a–f). You never need to type it. A new keygen produces a different string; the one above is from this run.

Anyone with `me.sgk.pub` can lock a file that only `me.sgk` opens:

```
$ sigil seal --to me.sgk.pub -o for-me.sg1 photo.bin
inscribed 2270725 bytes → for-me.sg1 (encrypt-to 1 recipient)

$ sigil unseal --identity me.sgk --identity-pass-file my-pass.txt -o for-me-out.bin for-me.sg1
de-scribed 2270725 bytes → for-me-out.bin

$ sigil unseal --identity me.sgk --identity-pass-file wrong-pass.txt -o for-me-out2.bin for-me.sg1
me.sgk: wrong passphrase, or the identity file was changed or damaged (SGKP check failed); nothing was unlocked
```

`--to` can be repeated, and it accepts a `.pub` file, a `.sgk` file, or an OpenPGP Curve25519 public key. You can import an existing OpenPGP key with `sigil import-pgp` (see [docs/PGP-IMPORT.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/PGP-IMPORT.md)). A hardware passkey can protect an identity if you build Sigil with `--features passkey` ([docs/PASSKEY.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/PASSKEY.md)); this has not been verified on the wiki.

`sigil keygen -o me.sgk` with no `--pass` / `--pass-file` / `--passkey` still writes an unprotected secret key and prints a warning. Prefer `--pass -` or `--pass-file`.

## Repair works without the key

A locked Sigil can be checked and repaired without the passphrase, so a helper can fix it without being able to read it:

```
$ sigil mend secret-torn.sg1
mended secret-torn.sg1 → secret-torn.mended.sg1 (live 16/16, need 12, merkle ok)
Your repaired copy is secret-torn.mended.sg1 (no -o given, so Sigil picked a new name next to the original). The damaged file was left as it is.
To double-check the repaired copy: sigil verify secret-torn.mended.sg1

$ sigil unseal --pass-file my-pass.txt -o secret-back.bin secret-torn.mended.sg1
de-scribed 2270725 bytes → secret-back.bin
```

Since 17 November 2026, locked Sigils keep two copies of the small block that unlocks them (the “key wrap”), one at the front and one at the end, so damage in one place no longer makes the file unopenable. Locked Sigils made before that date keep one copy; seal them again to get the second. Builds from before that date cannot open the new locked files (they refuse them; nothing wrong is written).

## A lost key cannot be reset

There is no “forgot my password” for Sigil. Nobody, including the people who wrote Sigil, can open a locked Sigil without its passphrase or key file. Before you lock anything important:

- write the passphrase down and keep it somewhere safe and separate;
- keep a copy of `me.sgk` (it is useless without its passphrase) on another drive;
- test that you can open the file before you delete the original.

## What a lock does not hide

Without the key, someone can still see that a file is a Sigil, that it is locked, roughly how big it is, and its name on disk. Give locked files plain names (`2026-a.sg1`, not `medical-records.sg1`). Encrypted files still reveal their ciphertext length unless you also pass `--pad bucket` or `--pad max` (this needs encryption, and is for single-file seals only for now). Details: [docs/PRIVATE-LABEL.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/PRIVATE-LABEL.md).

## Per-file passwords in a folder wrap

`--ward` can lock individual files inside a folder Sigil (`--ward photos/cat.jpg=secret`), but it also needs `--pass` or `--to` so the file names stay hidden. Putting the password on the command line is refused; use `--ward-file photos/cat.jpg=PWFILE` instead (first line of an owner-only file). `--ward-names-visible` is an opt-in, less safe switch that lets `--ward` work without a pack-level lock: names and sizes are then readable without any key. The flags are from `sigil seal --help`.
