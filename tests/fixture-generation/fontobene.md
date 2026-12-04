# FontoBene detection fixtures

`newstroke.bene` is an excerpt of the [CC0-1.0 NewStroke Bene font](https://github.com/fontobene/fontobene-fonts/blob/f197bc5157bec6770af06601894ee4d40d93796a/newstroke.bene).
It preserves the original license notice, complete header, body separator and
one self-contained glyph (U+0041). The filename identifies the font; the
INI-style header is not a reliable data-only signature.

`fontobene-misplaced-section.ini` is a synthetic non-font configuration with
an exact copy of the `[format]` section marker and `format` line. The marker
is not the first section and the file has no font metadata or glyphs. It must
remain plain text even though it contains the same adjacent lines.

`fontobene-lookalike.txt` is a synthetic near miss with a longer value for
`format`, not the required `FontoBene` value.

From an empty directory:

```sh
curl -fsSL 'https://raw.githubusercontent.com/fontobene/fontobene-fonts/f197bc5157bec6770af06601894ee4d40d93796a/newstroke.bene' -o source.bene
python3 - <<'PY'
from pathlib import Path

header, body = Path('source.bene').read_bytes().split(b'\n---\n\n', 1)
a = next(block for block in body.split(b'\n\n') if block.startswith(b'[0041] '))
Path('newstroke.bene').write_bytes(header + b'\n---\n\n' + a + b'\n')
PY
cat >fontobene-misplaced-section.ini <<'INI'
[editor]
engine = plain

[format]
format = FontoBene

[display]
zoom = 1
INI
cat >fontobene-lookalike.txt <<'TXT'
[format]
format = FontoBene Example
TXT
```
