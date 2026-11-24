# Verify a download

*Version 1.0, 24 November 2026. The public key matches `keys/sigil-release.pub` on main (checked 24 November 2026). No official release has been signed yet.*

When a GitHub release is published, it includes a `SHA256SUMS` file listing a checksum of every file in the release. Checking those checksums catches accidental damage. It does **not** catch a swapped file, because whoever can replace a program can also rewrite the checksum list.

Official releases are signed with [minisign](https://jedisct1.github.io/minisign/). The public key (id `6AA9D817CBAC87FA`) lives in [`keys/sigil-release.pub`](https://github.com/Dastille/Sigil-protocol/blob/main/keys/sigil-release.pub) in the source repository. The file is these two lines:

```
untrusted comment: minisign public key 6AA9D817CBAC87FA
RWT6h6zLF9ipahFYaGkWD1OdEeGyIVK4SDRi+0XIJmirk/4cSsdOqUNi
```

The first line is only a label. minisign itself calls it “untrusted” because anyone could edit it. The second line is the actual key. When you check a download, you use that second line (or the whole file).

Compare that key in more than one place before you trust a download: this wiki page, the [README](https://github.com/Dastille/Sigil-protocol/blob/main/README.md), [docs/START.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/START.md), the [white paper](https://github.com/Dastille/Sigil-protocol/blob/main/docs/WHITEPAPER.md), `keys/sigil-release.pub`, the `SIGNING-KEY.pub` file in a [recovery folder](Recovery-folder), and a paper copy you already have. A page that was swapped can also swap the key printed next to it.

## When a release includes a signature

When a release includes `SHA256SUMS.minisig` (**none has been signed yet**), check the signature first, then the checksums:

```
minisign -Vm SHA256SUMS -P RWT6h6zLF9ipahFYaGkWD1OdEeGyIVK4SDRi+0XIJmirk/4cSsdOqUNi
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS, use `shasum -a 256 -c SHA256SUMS --ignore-missing` in place of `sha256sum`. (`minisign -Vm SHA256SUMS -p keys/sigil-release.pub` is the same check with the key file.)

Until a release includes `SHA256SUMS.minisig`, a `SHA256SUMS` file alone still only catches accidental damage, not a swapped file. The current way to get the program is to [build it from source](Getting-started).

The signing design is in [docs/RELEASE-SIGNING-DESIGN.md](https://github.com/Dastille/Sigil-protocol/blob/main/docs/RELEASE-SIGNING-DESIGN.md).
