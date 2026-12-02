# High-Throughput JPEG 2000 detection fixtures

These are synthetic boxes for the `jph ` major brand, not a decodable HTJ2K
image. The negative fixture keeps the `ftyp` tag and major brand at the same
offsets but omits the JP2 signature. The existing `balloon.jp2` fixture checks
that the shared signature on its own is insufficient.

```sh
python3 - <<'PY'
from pathlib import Path

signature = bytes.fromhex('0000000c 6a502020 0d0a870a')
file_type = bytes.fromhex('00000014 66747970 6a706820 00000000 6a706820')
Path('registered-header.jph').write_bytes(signature + file_type)
Path('registered-not-jph.bin').write_bytes(bytes(16) + file_type[4:12])
PY
```

- [IANA: image/jph](https://www.iana.org/assignments/media-types/image/jph)
- [ITU-T T.814, Annex D.3](https://www.itu.int/rec/T-REC-T.814)
