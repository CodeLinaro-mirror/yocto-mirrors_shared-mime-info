# Python pickle

Run with CPython 3.14.10 in an empty directory:

```sh
python3 - <<'PY'
import pickle
from collections import OrderedDict

for p in range(6):
    suffix = 'pickle' if p < 2 else 'pkl'
    with open(f'protocol{p}.{suffix}', 'wb') as f:
        pickle.dump([1, 2] if p == 3 else {'a': 1}, f, protocol=p)

with open("protocol2-ordered-dict.pkl", "wb") as f:
    pickle.dump(OrderedDict(a=1), f, protocol=2)
with open("protocol3-tuple.pkl", "wb") as f:
    pickle.dump((1, 2, 3, 4), f, protocol=3)

with open('pickle-header-only', 'wb') as f:
    f.write(b'\x80\x02\x00\x00')
with open('pickle-high-size', 'wb') as f:
    f.write(b'\x80\x05\x95' + (2**32 + 10).to_bytes(8, 'little'))
with open('config.pkl', 'wb') as f:
    f.write(b'name = "example"\n')
PY
```

`protocol0.pickle` and `protocol1.pickle` lack a protocol header and test
the filename fallback. `protocol2.pkl` and `protocol3.pkl` start with a
dictionary and a list respectively, followed by BINPUT zero. `protocol4.pkl`
and `protocol5.pkl` start with a frame after the protocol header.

`protocol2-ordered-dict.pkl` starts with GLOBAL (`c`) after the header,
while `protocol3-tuple.pkl` uses MARK (`(`) for a four-item tuple.

`pickle-header-only` has no matching container opcode. `pickle-high-size`
has a nonzero high word in the frame length, outside the sniffed range.
`config.pkl` is Pkl configuration text, not a serialized Python object.
