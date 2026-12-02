# JPEG XS detection fixtures

These are synthetic headers, not decodable images. The box-based image and
raw codestream have distinct signatures. The same codestream header has two
names to check both the registered `.jxsc` suffix and the `.jxs` suffix used
by FFmpeg for raw streams. The negative fixtures each change one signature
byte.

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
