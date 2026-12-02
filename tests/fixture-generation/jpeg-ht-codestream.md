# HTJ2K codestream detection fixtures

Generate a lossless 2×2 grayscale HTJ2K codestream with OpenJPH. The near miss
keeps the extended-capabilities flag in SIZ but switches the CAP marker from
Part 15 to Part 10. It ends after CAP and is not a decodable image. The existing
`balloon.j2c` fixture covers an ordinary, decodable JPEG 2000 codestream.
The RGB fixture uses OpenJPH's usual `.j2c` suffix and has a longer SIZ segment.
Its name and combined lookups keep the generic type; its data lookup finds HTJ2K.
The magic searches the first 256 bytes for CAP rather than parsing marker
lengths. A later CAP leaves content detection at the generic `image/j2c` type.

```sh
printf 'P5\n2 2\n255\n\000\000\000\000' > pixel.pgm
printf 'P6\n2 2\n255\n' > pixel.ppm
dd if=/dev/zero bs=12 count=1 status=none >> pixel.ppm
ojph_compress -i pixel.pgm -o registered-pixel.jhc -num_decomps 0 -reversible true
ojph_compress -i pixel.ppm -o registered-rgb-ht.j2c -num_decomps 0 -reversible true
python3 - <<'PY'
from pathlib import Path

stream = Path('registered-pixel.jhc').read_bytes()
cap_offset = 4 + int.from_bytes(stream[4:6], 'big')
assert stream[cap_offset:cap_offset + 8] == bytes.fromhex('ff50 0008 00020000')
header = bytearray(stream[:cap_offset + 10])
header[cap_offset + 4:cap_offset + 8] = (1 << (32 - 10)).to_bytes(4, 'big')
Path('registered-non-ht-cap.bin').write_bytes(header)
PY
```

- [IANA: image/jphc](https://www.iana.org/assignments/media-types/image/jphc)
- [ITU-T T.814, Annex A.2–A.3](https://www.itu.int/rec/T-REC-T.814)
- [OpenJPH usage examples](https://github.com/aous72/OpenJPH/blob/master/docs/usage_examples.md)
