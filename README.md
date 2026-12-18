# bearssl-mh2lm-mirror

Pinned mirror of the portable BearSSL subset used by [UniXNU-mh2lm](https://github.com/shenli99/UniXNU-mh2lm) and [ios-mh2lm](https://github.com/shenli99/ios-mh2lm) to provide freestanding constant-time AES (`aes_ct`), MD5, SHA-1, and SHA-384/512 inside the monolithic `xnu-8796.141.3` kernel for LG G8X ThinQ (`mh2lm`, Qualcomm SM8150).

## Provenance

- **Upstream project**: [BearSSL](https://www.bearssl.org/) by Thomas Pornin
- **Upstream Git commit**: `7bea48e5e850ab4cafbe68d3765cdaba13a86d6f`
- **Why this mirror exists**: Upstream `www.bearssl.org` returned intermittent HTTP 502 errors during CI builds. Maintaining a pinned mirror keeps `UniXNU-mh2lm` reproducible without copying third-party BearSSL source files directly into the device repository.
- **Included subset (30 files)**: `LICENSE.txt`, `inc/bearssl*.h`, `src/config.h`, `src/inner.h`, `src/codec/{dec,enc}{32,64}{be,le}.c`, `src/hash/{md5,sha1,sha2big}.c`, `src/symcipher/aes_ct*.c`.
- **Kernel adaptation**: `src/inner.h` includes `<machine/limits.h>` when `KERNEL` is defined so BearSSL builds cleanly under `-nostdinc` inside XNU. All other files are unmodified upstream BearSSL files.
- **Content fingerprint** (sorted relative paths of the 30 BearSSL files, each `path\0bytes`, SHA-256):
  `acb7defd7dffba7db5516894c58bf7371f3e95d63bb20eddf27c000cd55ceb49`

## Verification

```sh
python3 - <<'PY'
import hashlib
from pathlib import Path
root = Path('.')
h = hashlib.sha256()
for p in sorted(p for p in root.rglob('*') if p.is_file() and '.git' not in p.parts and p.name not in ('README.md', '.gitattributes')):
    h.update(str(p).encode() + b'\0' + p.read_bytes())
print(h.hexdigest())
PY
```

## License

BearSSL is licensed under the **MIT License**. See [LICENSE.txt](LICENSE.txt) for full terms and copyright notice.
