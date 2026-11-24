# Glossary

*Version 1.0, 24 November 2026. Sigil’s own names first, then the general terms they rest on.*

| Word | Meaning |
|---|---|
| **Sigil** | One `.sg1` file: your file or folder plus its repair data and fingerprints. |
| **Inscribe / seal** | Make a Sigil from a file or folder (`sigil seal`; alias `inscribe`). |
| **De-scribe / unseal** | Get the original back from a Sigil (`sigil unseal`; aliases `de-scribe`, `describe`). |
| **Scry / verify** | Check a Sigil’s health without changing it. `scry` has the alias `gaze`. |
| **Mend** | Repair a damaged Sigil into a new copy (`sigil mend`; alias `repair`). |
| **Quick repair** | Rebuilds the file from the pieces that are still entirely intact. |
| **Deeper repair** | Fixes small errors inside each piece, byte by byte; used automatically when the quick repair is not enough. Also called soft repair. |
| **Scan** | A look before repairing: kind of damage, which repair, rough time (`mend --scan`). |
| **Reflection** | The default mode: about 1.3 times the size; any 12 of 16 pieces rebuild it. |
| **Seal (mode)** | The stronger mode: about 2 times the size; any 8 of 16 pieces rebuild it. |
| **Glyph** | A mode with no repair data (any damage is fatal). |
| **Shard / piece** | One of the (usually 16) parts a Sigil is split into. A shard saved as its own file has the extension `.sgp`. |
| **Keystone / Ember** | Spare copies of a Sigil’s header (its label), so damage at the front of the file does not lose it. |
| **Ward** | The lock on a Sigil (a passphrase or key). There is no `ward` command; you pass `--pass-file`, `--pass -`, or `--to` when you inscribe or open the file. |
| **Encrypt-to** | Locking a Sigil so that only the holder of a certain key file can open it (`--to`). |
| **Identity (`.sgk`)** | Your secret key file; its public half ends in `.pub`. |
| **Key wrap** | The small block inside a locked Sigil that unlocks it with your passphrase or key. Stored twice since 17 November 2026. |
| **Private label** | For locked Sigils, the file name and size are kept inside the lock. |
| **Frost Rune** | Cold storage: one Sigil spread over several unplugged drives (`sigil frost`). |
| **Fire Rune** | Reserved name for future hot (always-online) storage; does nothing yet. |
| **Channel / mana** | A way to send a Sigil as many small packets (`.mana` files) over an unreliable link; any large enough set rebuilds it (`sigil deluge --channel`, then `sigil gather`). The older name “fountain” still works as a flag. |
| **Scatter / gather** | Split a Sigil into piece files, and rebuild it from enough of them. |
| **Segment log** | An append-only archive: each backed-up file is a Sigil (“segment”) listed in the INDEX (`sigil log`). |
| **INDEX / root** | The log’s list of entries, and the single fingerprint of the whole list at one moment. |
| **Signed** | A key you hold vouches for each change to a log, so tampering is detectable. |
| **Vault** | Versions of one live file or folder (`sigil vault`; alias `backup`). |
| **Mount** | Browse a Sigil, vault tip, or log as ordinary files, without rewriting the seal (`sigil mount`; alias `fuse`). |
| **Recovery folder** | A `sigil-recovery/` directory kept next to an archive, holding the program, checksums, the spec, and `RECOVER.txt`. |
| **Checksum (CRC-32)** | A small check number per piece that shows whether that piece changed. |
| **Hash / fingerprint (SHA-256)** | A 32-byte value computed from data; any change to the data changes it. Shown as a long string of digits and letters. |
| **True name** | The SHA-256 fingerprint of the original file. |
| **Merkle tree / hash tree** | Fingerprints of all the pieces combined into one value, so one check covers every piece. |
| **Reed–Solomon** | The well-established mathematics (1960) that lets missing or wrong pieces be rebuilt from spare ones. |
| **AES-256-GCM** | The standard encryption method used for locked Sigils; it also detects any change to the locked data. |
| **Argon2id** | A method that turns a passphrase into a key slowly, so guessing passphrases is expensive. |
| **Bit rot** | Slow, scattered damage to stored data, often single flipped bits. |
| **Hexadecimal (hex)** | Writing numbers with 0–9 and a–f; Sigil shows keys and fingerprints this way. You never need to type them. |
| **Result code (exit code)** | The number a command leaves for scripts: 0 done, 1 error, 2 too damaged or a usage error, 3 nothing checked, 4 skipped, 130 stopped. |
| **minisign public key** | The official release-signing key (id `6AA9D817CBAC87FA`). See [Verify a download](Verify-a-download). |
