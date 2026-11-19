# JPEG-LS detection fixture

Run the command below from `tests/mime-detection/`.

Synthetic 2x2 grayscale image encoded with FFmpeg JPEG-LS. Content magic covers SOF55 immediately after SOI; optional preceding marker segments rely on the .jls extension. It must outrank the existing generic JPEG prefix. Preserve the IANA deprecated alias image/x.jls.

Reproduce with:
ffmpeg -nostdin -hide_banner -loglevel error -f lavfi -i color=black:s=2x2 -vf format=gray -frames:v 1 -c:v jpegls -threads 1 registered-pixel.jls

References:
https://www.iana.org/assignments/media-types/image/jls
https://www.itu.int/rec/T-REC-T.87
