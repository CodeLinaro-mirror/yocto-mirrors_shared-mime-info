# Flutter project metadata

The [Flutter 1.22.6 template](https://github.com/flutter/flutter/blob/1.22.6/packages/flutter_tools/templates/app/.metadata.tmpl)
and [3.29.0 writer](https://github.com/flutter/flutter/blob/3.29.0/packages/flutter_tools/lib/src/flutter_project_metadata.dart#L248)
use the same preamble. The synthetic `.metadata` uses LF; `flutter-metadata-crlf`
uses CRLF and reverses the two keys within `version`. The reader uses a map,
so their order does not matter. Edited headers can fall back to plain text.
The name alone is ambiguous: [PyTorch checkpoints](https://github.com/pytorch/pytorch/blob/main/torch/distributed/checkpoint/filesystem.py#L69)
also use `.metadata`.

`flutter-metadata-script` keeps the comments but has Python code instead of
YAML. `flutter-metadata-embedded` puts the same `version` block at the same
byte offset inside a Python string, replacing the third comment with the
opening quotes and removing two bytes from the next line. Neither should match.

Run in an empty directory with a POSIX shell and GNU sed:

```sh
cat >.metadata <<'YAML'
# This file tracks properties of this Flutter project.
# Used by Flutter tool to assess capabilities and perform upgrades etc.
#
# This file should be version controlled and should not be manually edited.

version:
  revision: abc123
  channel: stable

project_type: app
YAML
sed '7{h;d;};8G' .metadata | sed 's/$/\r/' >flutter-metadata-crlf
{ head -n 5 .metadata; echo 'print("hello")'; } >flutter-metadata-script
sed '3s/#/"""/;4s/^# //;$a"""' .metadata >flutter-metadata-embedded
```
