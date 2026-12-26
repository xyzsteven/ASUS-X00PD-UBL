# Credits & Licensing

## X00RD / ZA550KL offline-unlock tool

The entire contents of
[`third_party/ASUS_X00RD_ubl_tool/`](third_party/ASUS_X00RD_ubl_tool) are a
**verbatim mirror** of the upstream project created by
**[@ekosetiawan55](https://github.com/ekosetiawan55)**:

- Upstream: <https://github.com/ekosetiawan55/ASUS_X00RD_ubl_tool>
- Vendored at commit: `e98bd26e49d1195dec5082ab4de0195a69386138`
- License: **MIT** — see
  [`third_party/ASUS_X00RD_ubl_tool/LICENSE`](third_party/ASUS_X00RD_ubl_tool/LICENSE)

All credit for that offline-unlock research, code, and the Android app goes to
the upstream author. This repository merely vendors it for reference and as a
fallback method, and does not claim authorship of it.

### Integrity of the included binary

The upstream prebuilt APK is included as part of the complete mirror. Its
SHA-256 was verified against upstream's own `SHA256SUMS.txt`:

```
5a63095856d59da418d16ae99491fcf3299378ba44d1d2f667f38b91e6241886  offline-unlock.apk
```

It is provided **as-is**. Building from source
(`third_party/ASUS_X00RD_ubl_tool/offline-unlock/`) is recommended over trusting
a prebuilt binary.

### What was excluded from the mirror

- macOS `.DS_Store` junk files.
- Nothing else — the source tree and the hash-verified prebuilt APK are
  included in full.

## This repository's own documentation

The original documentation written for this repository (`README.md`,
`docs/`, `CREDITS.md`) is licensed **MIT** — see [`LICENSE`](LICENSE).

## Not included / not redistributed

- **ASUS proprietary firmware** (`UL-ASUS_X00P-*.zip`), the official unlock
  app, and the proprietary `libunlock.so` are **not** part of this repository
  and are not relicensed by it. Obtain firmware that matches your device from
  ASUS or a trusted mirror.
