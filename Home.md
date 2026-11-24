Welcome to the Sigil-protocol wiki!

# Sigil wiki

*Plain-English guide. Version 1.0, 24 November 2026.
Commands and output on these pages were checked against Sigil 1.0.0 (the main build of 24 November 2026) on Linux, unless a page says otherwise.*

Sigil wraps a file or folder into one `.sg1` file (called a **Sigil**) that carries its own spare repair data. If part of that copy is damaged later — a failing disk, a cut-off download, or slow “bit rot” over the years — Sigil can often rebuild the original exactly, and it tells you plainly when it cannot. It can also lock a file with a passphrase or a key.

It is a file format plus a command-line program. It is not a sync tool, a network, or a key server.

## Start here

| Page | What you will learn |
|---|---|
| [Getting started](Getting-started) | Install Sigil, wrap a file, check it, and get it back |
| [Inscribe and open a Sigil](Inscribe-and-open-a-Sigil) | Make a Sigil (`seal` / `inscribe`), unwrap it (`unseal`), or open it in the usual app |
| [Reflection and Seal](Reflection-and-Seal) | The repair levels: how much larger the file gets, and how much damage it can take |
| [Scry and Mend](Scry-and-Mend) | Check a Sigil, look at damage without writing anything, and repair it into a new copy |
| [Vault](Vault) | Keep versions of a file or folder you still edit |
| [Mount](Mount) | Browse a Sigil like a folder, with or without FUSE |
| [Ward](Ward) | Lock a Sigil with a passphrase or a key file |
| [Log and backups](Log-and-backups) | Back up a folder over time into a log that can prove nothing was changed |
| [Frost Rune](Frost-Rune) | Spread one Sigil across several unplugged drives |
| [Recovery folder](Recovery-folder) | Keep a copy of the program and instructions next to an archive |
| [Verify a download](Verify-a-download) | Check that a release is official, using the public key (id `6AA9D817CBAC87FA`) |
| [FAQ](FAQ) | Short answers and current limits |
| [Glossary](Glossary) | What each Sigil word means |

## Three things to remember

1. **Sigil never writes over your damaged file.** A repair makes a new copy next to it.
2. **A result is kept only if it checks out.** Sigil compares the rebuilt file against fingerprints stored when it was made. If they do not match, nothing is written.
3. **Sigil is not a backup schedule.** It makes one copy much harder to lose, but you still need a second copy somewhere else.

## More detail

Everyday recipes also live in [START.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/START.md) in the source repository. For the design, the threat model and measured results, see the [white paper](https://github.com/Dastille/Sigil-protocol/blob/main/docs/WHITEPAPER.md) ([PDF](https://github.com/Dastille/Sigil-protocol/blob/main/docs/WHITEPAPER.pdf)). The program and format are at [Dastille/Sigil-protocol](https://github.com/Dastille/Sigil-protocol).
