# The Settlers archive headers

Run with Bash `printf` from `tests/mime-detection/`. These are synthetic
little-endian header prefixes, not playable maps. The version byte after
`BAF` identifies the archive family, not the contents. Identical prefixes
exercise archive detection by data and map detection by each filename.
Version 3 is a control for an unrecognised revision.

```bash
printf 'BAF\x02\x54\x72\x02\x00BAH\x02\x08\x00\x00\x00' > settlers5.bba
cp settlers5.bba test.s5x
printf 'BAF\x04\x05\x00\x00\x00\x40\x00\x00\x00\xc5\x8d\xd5\x29' > settlers6.bba
cp settlers6.bba test.s6map
cp settlers6.bba test.s6xmap
printf 'BAF\x03\x05\x00\x00\x00\x40\x00\x00\x00\xc5\x8d\xd5\x29' > settlers-unknown.bba
```

Header layouts:

- https://github.com/mcb5637/bbaToolS5/blob/HEAD/bbaLib/BbaHeader.cs
- https://github.com/SettlersDev/bba6tool/blob/HEAD/bbaTool/s6data.h
