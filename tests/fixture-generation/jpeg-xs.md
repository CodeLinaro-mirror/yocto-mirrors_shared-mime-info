# JPEG XS detection fixtures

The JPEG XS fixtures below are synthetic headers, not decodable images. The
box-based image and raw codestream have distinct signatures. The same
codestream header has two names to check both the registered `.jxsc` suffix
and the `.jxs` suffix used by FFmpeg for raw streams. The negative headers
each change one signature byte.

```sh
python3 - <<'PY'
from pathlib import Path

signature = bytes.fromhex('0000000c 4a585320 0d0a870a')
file_type = bytes.fromhex('00000014 66747970 6a787320 00000000 6a787320')
Path('registered-header.jxs').write_bytes(signature + file_type)
Path('registered-not-jxs.bin').write_bytes(signature[:-1] + b'\x0b')

# SOC followed by a CAP segment with two zero capability bytes.
codestream = bytes.fromhex('ff10 ff50 0004 0000')
Path('registered-codestream.jxsc').write_bytes(codestream)
Path('registered-codestream.jxs').write_bytes(codestream)
Path('registered-not-jxsc.bin').write_bytes(bytes.fromhex('ff10 ff51 0004 0000'))
PY
```

- [IANA: image/jxs](https://www.iana.org/assignments/media-types/image/jxs)
- [IANA: image/jxsc](https://www.iana.org/assignments/media-types/image/jxsc)
- [FFmpeg image extensions](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/img2.c)

Both JPEG XS representations share the `.jxs` glob. In xdgmime, name-only
lookup returns `image/jxs`, but codestream magic selects `image/jxsc` when
the contents are available. The `.jxsc` suffix identifies a codestream by
name alone. For the unrelated JPEG and text controls, data alone identifies
the original type, while combined lookup falls back to `image/jxs`.

To reproduce the same-suffix controls in a scratch directory, set
`MIME_DETECTION_DIR` to the absolute path to `tests/mime-detection`:

```sh
cp "$MIME_DETECTION_DIR/test.jpg" ordinary-jpeg.jxs
printf 'Hello world!\n' > ordinary-text.jxs
```

The HEIF fixtures are synthetic file-type boxes with the JPEG XS major
brands registered by MP4RA. The negative uses the generic `mif1` brand.
These fixtures have no image data.

```sh
python3 - <<'PY'
from pathlib import Path
from struct import pack

for filename, brand, base_brand in (
    ('registered-header.jxsi', b'jxsi', b'mif1'),
    ('registered-header.jxss', b'jxss', b'msf1'),
    ('registered-not-jxs-heif.bin', b'mif1', b'mif1'),
):
    Path(filename).write_bytes(pack('>I4s4sI4s4s', 24, b'ftyp', brand, 0, brand, base_brand))
PY
```

- [IANA: image/jxsi](https://www.iana.org/assignments/media-types/image/jxsi)
- [IANA: image/jxss](https://www.iana.org/assignments/media-types/image/jxss)
- [MP4 Registration Authority: brands](https://mp4ra.org/registered-types/brands)
