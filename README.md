# tgr_client

Public distribution repository for the formal client release flow of
`JiepengTan/tg_client`.

This repository does not store source code. It stores mirrored GitHub Release
assets from the source repository and validates the mirrored release contract.

Expected assets per tag:

- `client-any-any.zip`
- `manifest.json`
- `SHA256SUMS.txt`

Expected manifest contract:

- `mode` is `release`
- `component` is `client`
- `sourceRepo` is `JiepengTan/tg_client`
- `bundles` contains exactly one entry
- the bundle entry is `client-any-any.zip` with `os=any` and `arch=any`
- the bundle validation requires `client/README.md` to exist after unzip
