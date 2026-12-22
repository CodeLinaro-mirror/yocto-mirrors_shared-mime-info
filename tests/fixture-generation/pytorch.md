# Legacy PyTorch serialization

Run with CPython 3.14.10 in an empty directory. This reproduces the five
consecutive pickles written by PyTorch 2.6.0's
[`_legacy_save`](https://github.com/pytorch/pytorch/blob/v2.6.0/torch/serialization.py#L1089-L1111)
for `torch.save(None, f, _use_new_zipfile_serialization=False)` on a
little-endian system. There are no tensor storages or companion files.

`pytorch-0.pt` and `pytorch-1.pt` share a decimal magic number but encode
the version differently. `pytorch-2.pt` (the PyTorch default protocol) and
`pytorch-3.pt` use binary integers; `pytorch-4.pt` and `pytorch-5.pth` add
frames. `pytorch-wrong-version.pt` changes just the version after the magic.
`pytorch-archive.pt` is a synthetic ZIP control with the member names of a
modern checkpoint, not a legacy stream.

```python
import pickle
from zipfile import ZipFile, ZipInfo

info = dict(protocol_version=1001, little_endian=True,
            type_sizes=dict(short=2, int=4, long=4))
for protocol in range(6):
    suffix = 'pth' if protocol == 5 else 'pt'
    with open(f'pytorch-{protocol}.{suffix}', 'wb') as stream:
        for value in (0x1950A86A20F9469CFC6C, 1001, info, None, []):
            pickle.dump(value, stream, protocol)

with open('pytorch-2.pt', 'rb') as source, open('pytorch-wrong-version.pt', 'wb') as out:
    out.write(source.read().replace(b'M\xe9\x03', b'M\xe8\x03', 1))

with ZipFile('pytorch-archive.pt', 'w') as archive:
    archive.writestr(ZipInfo('archive/data.pkl'), pickle.dumps(None, 2))
    archive.writestr(ZipInfo('archive/byteorder'), b'little')
    archive.writestr(ZipInfo('archive/version'), b'3\n')
```
