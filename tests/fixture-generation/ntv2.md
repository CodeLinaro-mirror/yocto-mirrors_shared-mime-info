# NTv2 grid detection fixtures

`ntv2-le.gsb` and `ntv2-be.gsb` are unmodified binary NTv2 test grids from
[GDAL autotest](https://github.com/OSGeo/gdal/tree/a94ec9668753a49e61fb38aaca8e3f7d8cdeadc1/autotest/gdrivers/data/ntv2),
renamed from `test_ntv2_le.gsb` and `test_ntv2_be.gsb`, respectively. Both are
complete 2 × 2 grids in the 16-byte-record layout. Their source and derivatives
are under GDAL's [MIT-style license](https://github.com/OSGeo/gdal/blob/a94ec9668753a49e61fb38aaca8e3f7d8cdeadc1/LICENSE.TXT)
(see below). The SHA-256 sums of the two source grids are:

```text
77e992d5c44c35b14c221cf197e79ac9bb1dd3fd20dde2e218ee421bc51f44e9  ntv2-le.gsb
576b2510cb488067af4d4f9f43db7741a073e2f274f3922ee381c956d25b666b  ntv2-be.gsb
```

To regenerate the derived fixtures, copy both originals into an empty
directory under the names above and run:

```python
from pathlib import Path

le = Path("ntv2-le.gsb").read_bytes()
be = Path("ntv2-be.gsb").read_bytes()
assert len(le) == len(be) == 27 * 16  # 22 headers, four samples and END
assert le[416:424] == be[416:424] == b"END     "


def pad_records(data):
    return b"".join(data[i:i + 16] + bytes(8) for i in range(0, len(data), 16))


padded_le = pad_records(le)
padded_be = pad_records(be)
assert padded_le[256:264] == bytes(8)  # Padding after MINOR_T.
map_cookie = bytes.fromhex("b2 57 87 02")
legacy = b"".join(
    le[i:i + (12 if i in (0, 16, 32, 336) else 16)]
    for i in range(0, len(le), 16)
)
for name, data in {
    "ntv2-legacy-unpadded": legacy,
    "ntv2-extended-le.gvb": padded_le,
    "ntv2-extended-be.gvb": padded_be,
    "ntv2-extended-map-cookie.gvb": padded_le[:256] + map_cookie + padded_le[260:],
    "ntv2-header-only": le[:32],
    "ntv2-short-sub-name": le[:183],
    "ntv2-invalid-overview-count": le[:8] + bytes(4) + le[12:],
    "ntv2-invalid-subgrid-count": le[:24] + b"\x08" + le[25:],
    "ntv2-mixed-endian.gvb": padded_be[:32] + padded_le[32:36] + padded_be[36:],
    "ntv2-not-grid.gsb": b'<?xml version="1.0"?>\n<Grisbi/>\n',
    "ntv2-not-grid.gvb": b"Ordinary plain text\n",
}.items():
    Path(name).write_bytes(data)
```

The 24-byte fixtures model the layout read by GDAL by adding eight zero bytes
per record. They are **not** Natural Resources Canada velocity grids; no
original `NAD83v70VG.gvb` has been verified here.

`ntv2-extended-map-cookie.gvb` puts the MapInfo MAP cookie at byte offset 256,
in the padding after the `MINOR_T` value. GDAL 3.13.4 reads it as the same
2 × 2 NTv2 grid as `ntv2-extended-le.gvb`, with all six band checksums unchanged
(`gdalinfo -checksum` on both files). NTv2 uses priority 51 so its record checks
take precedence over the MapInfo cookie at priority 50.

The extensionless legacy fixture drops only the four-byte integer padding from
each affected record, as described for older Australian and New Zealand files
by the Esri reader.

The magic checks both fixed counts in the same byte order and the placements
of `NUM_SREC`, `NUM_FILE` and the first `SUB_NAME`. It does not validate the
variable number of subgrids or their data. The truncated, bad-count and
mixed-endian fixtures keep the relevant markers present where possible.
The unrelated `.gsb` and `.gvb` files demonstrate that neither suffix implies
an NTv2 grid; `.gsa` (ASCII NTv2) is not part of this binary detector.

- [Esri format documentation and reader](https://github.com/Esri/ntv2-file-routines/tree/df26081e0048807bba1d07ea75cd53cebc3186ed)
- [GDAL reader, including the 24-byte layout](https://github.com/OSGeo/gdal/blob/a94ec9668753a49e61fb38aaca8e3f7d8cdeadc1/frmts/raw/ntv2dataset.cpp)

## GDAL license for the source fixtures

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
