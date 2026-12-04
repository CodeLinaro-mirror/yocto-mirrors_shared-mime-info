# Surfer grid detection fixtures

Generate the fixtures in an empty directory with GDAL 3.13.3 and Python 3.
The source raster is a synthetic 2 × 2 constant grid. No third-party
dataset is included.

```sh
export LC_ALL=C GDAL_PAM_ENABLED=NO
gdal_create -of GTiff -ot Float32 -outsize 2 2 -burn -4 -a_ullr 30 55 32 53 sample.tif
gdal_translate -q -of GSAG sample.tif surfer-ascii-crlf.grd
gdal_translate -q -of GSBG sample.tif surfer-binary.grd
gdal_translate -q -of GS7BG sample.tif surfer7.grd
```

```python
from pathlib import Path
from struct import pack

ascii_grid = Path("surfer-ascii-crlf.grd").read_bytes()
assert ascii_grid.startswith(b"DSAA\r\n2 2\r\n")
# Keep the writer's CRLF and trim the row-end whitespace and blank padding.
ascii_grid = b"\r\n".join(line.rstrip() for line in ascii_grid.splitlines()).rstrip() + b"\r\n"
binary_grid = Path("surfer-binary.grd").read_bytes()
assert len(binary_grid) == 56 + 4 * 4
surfer7 = Path("surfer7.grd").read_bytes()
assert surfer7[:16] == b"DSRB" + pack("<II", 4, 1) + b"GRID"

for name, data in {
    "surfer-ascii-crlf.grd": ascii_grid,
    "surfer-ascii": ascii_grid.replace(b"\r\n", b"\n"),
    "surfer-ascii-cr.grd": ascii_grid.replace(b"\r\n", b"\r"),
    "surfer7-version2.grd": surfer7[:8] + pack("<I", 2) + surfer7[12:],
    "surfer7-extra-section.grd": surfer7[:12] + b"TEST" + pack("<I", 4) + b"TEXT" + surfer7[12:],
    "surfer-not-ascii.grd": b"DSAA\nThis is not a raster\n",
    "surfer-not-binary.grd": b"DSBB is not a raster\n",
    "surfer-not-v7.grd": b"DSRB is not a raster\n",
    "surfer-binary-header-only.grd": binary_grid[:56],
    "surfer-binary-negative-width.grd": binary_grid[:4] + pack("<h", -1) + binary_grid[6:],
    "surfer7-bad-size.grd": surfer7[:4] + pack("<I", 8) + surfer7[8:],
    "surfer7-bad-version.grd": surfer7[:8] + pack("<I", 3) + surfer7[12:],
    "arcinfo-ascii.grd": b"ncols 2\nnrows 2\nxllcorner 0\nyllcorner 0\ncellsize 1\n1 2\n3 4\n",
}.items():
    Path(name).write_bytes(data)
```

The TIFF is only a generation input. Keep the fixture line endings as
generated: the `.grd` with CRLF is GDAL writer output apart from whitespace
cleanup; the extensionless LF and the CR-only grids are line-ending variants.
When staging these fixtures, disable automatic CRLF conversion for this step.
The version 2 and extra-section files vary the version 1 output independently;
GDAL skips the unknown section before `GRID`. The text beginning with `DSAA`,
`DSBB` or `DSRB` is not a grid. The ArcInfo ASCII grid is unrelated and shares
the `.grd` suffix.

Detection checks the start of the first ASCII dimension, the binary dimension
sign bits and minimum sample length, or the versioned Surfer 7 header. This is
not a parser: it does not count cells or validate all dimensions or sections.
The ASCII check expects a digit immediately after the line break, as emitted
by GDAL; it does not cover an indented or signed first dimension.

- [Surfer 6 text grid](https://surferhelp.goldensoftware.com/topics/ascii_grid_file_format.htm)
- [Surfer 6 binary grid](https://surferhelp.goldensoftware.com/topics/surfer_6_grid_file_format.htm)
- [Surfer 7 binary grid](https://surferhelp.goldensoftware.com/topics/surfer_7_grid_file_format.htm)
- [GDAL readers and writers](https://github.com/OSGeo/gdal/tree/v3.13.3/frmts/gsg)
