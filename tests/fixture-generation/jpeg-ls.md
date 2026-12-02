# JPEG-LS detection fixture

Run these commands in an empty directory. The JPEG-LS image is a black 2×2
grayscale image with SOF55 immediately after SOI. The SPIFF examples use the
same header structure but advertise different compression types (5 for JPEG,
6 for JPEG-LS). The `.bin` name exercises content detection without a glob.
Other leading JPEG marker segments may still require the `.jls` suffix: MIME
magic does not walk the marker chain to find SOF55.

```sh
printf 'P5\n2 2\n255\n\000\000\000\000' > pixel.pgm
ffmpeg -nostdin -hide_banner -loglevel error -f lavfi -i color=black:s=2x2 \
    -vf format=gray -frames:v 1 -c:v jpegls -threads 1 registered-pixel.jls
python3 - <<'PY'
from pathlib import Path
from struct import pack

from PIL import Image

Image.open('pixel.pgm').save('pixel.jpg')

for source, output, compression in [
    ('pixel.jpg', 'registered-spiff-jpeg.jpg', 5),
    ('registered-pixel.jls', 'registered-spiff-jls.bin', 6),
]:
    # SOI + APP8 header, SPIFF v2.0, grayscale, 2×2, 8 bits/sample.
    header = bytes.fromhex('ffd8 ffe8 0020') + b'SPIFF\0'
    header += pack('>BBBBIIBBBBII', 2, 0, 0, 1, 2, 2, 8, 8, compression, 0, 1, 1)
    # The end-of-directory entry includes the SOI of the embedded stream.
    directory_end = bytes.fromhex('ffe8 0008 00000001')
    Path(output).write_bytes(header + directory_end + Path(source).read_bytes())
PY
```

- [IANA: image/jls](https://www.iana.org/assignments/media-types/image/jls)
- [ITU-T T.87](https://www.itu.int/rec/T-REC-T.87)
- [ITU-T T.86, Annex B.5](https://www.itu.int/rec/T-REC-T.86), SPIFF compression type 6
