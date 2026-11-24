# Reflection and Seal

*Version 1.0, 24 November 2026. Sizes captured from Sigil 1.0.0 (the main build of 24 November 2026) on Linux, wrapping the same 2,270,725-byte file (`photo.bin`).*

When you inscribe a file, you choose how much repair data to carry. More repair data means a larger Sigil and a better chance of surviving heavier damage. The choice is `--mode`, which accepts `reflection`, `seal`, or `glyph`. The default is `reflection`.

| Mode | Command | Size of this 2.2 MB file | Pieces needed | About how much loss it can take |
|---|---|---:|---|---|
| **Reflection** (default) | `sigil seal -o out.sg1 file` | 3,031,077 bytes (about 1.3×) | any 12 of 16 | about a quarter |
| **Seal** | `sigil seal --mode seal -o out.sg1 file` | 4,544,885 bytes (about 2×) | any 8 of 16 | about half |
| **Glyph** | `sigil seal --mode glyph -o out.sg1 file` | 2,274,165 bytes (almost the original size) | all 16 of 16 | none: any damage is fatal |

The “about how much loss” column is for whole missing or ruined pieces, which the **quick repair** uses. Scattered bit rot inside pieces can often be fixed past that by the **deeper repair**; see [Scry and Mend](Scry-and-Mend). Heavy damage is still refused, never guessed. A result is kept only if it matches the fingerprints stored when the Sigil was made.

Captured sizes:

```
$ sigil seal -o photo.sg1 photo.bin
inscribed 2270725 bytes → photo.sg1

$ sigil seal --mode seal -o photo-strong.sg1 photo.bin
inscribed 2270725 bytes → photo-strong.sg1

$ sigil seal --mode glyph -o photo-glyph.sg1 photo.bin
inscribed 2270725 bytes → photo-glyph.sg1

$ stat -c '%s bytes  %n' photo.bin photo.sg1 photo-strong.sg1 photo-glyph.sg1
2270725 bytes  photo.bin
3031077 bytes  photo.sg1
4544885 bytes  photo-strong.sg1
2274165 bytes  photo-glyph.sg1
```

(`stat -c` is the Linux form. On macOS, `stat -f '%z bytes  %N'` is the usual equivalent; this form has not been verified.)

## Which to use

- Use **Reflection** for everyday copies. It is the default.
- Use **Seal** when the copy might take heavier damage, and when you [spread a Sigil across several drives](Frost-Rune).
- Use **Glyph** only when you want no repair data. It still carries a little labelling overhead, as the size above shows, but a damaged Glyph cannot be mended from its own pieces.

The numbers of pieces above (16, with 12 or 8 needed) are the default. Advanced options such as `--shards` can change the count; everyday use does not need them.

`--mode` is documented by `sigil seal --help` (`[default: reflection] [possible values: glyph, reflection, seal]`). The piece counts come from the format description in [docs/sigil-v1.txt](https://github.com/Dastille/Sigil-protocol/blob/main/docs/sigil-v1.txt) and were visible in `sigil scry` as `live=16/16 need=12` (Reflection) and `need=8` (Seal, on a locked Seal used with Frost Rune).
