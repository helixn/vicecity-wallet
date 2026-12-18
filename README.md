# Vice City (VC) wallet

Desktop wallet for the Vice City (VC) coin — a currency of the Octet chain,
mined with the OctetHash proof-of-work algorithm.

This repository holds release artifacts only: ready-to-run wallet installers
for Windows, Linux and macOS, and a release manifest with checksums. No
sources or tests are published here. The wallet is built from the Octet
repository (link below), which is private for now; source is available on
request.

## Install

1. Download the installer for your platform from the [`wallet/`](wallet/)
   directory:
   - Windows: `ViceCity-<version>-windows-x86_64.exe` — portable executable,
     run it directly;
   - Linux: `ViceCity-<version>-linux-x86_64.tar.gz` — unpack and run the
     `ViceCity` executable inside (`chmod +x ViceCity`);
   - macOS: `ViceCity-<version>-macos-arm64.zip` — unpack and move
     `ViceCity.app` to `/Applications` (builds are not code-signed yet).
2. Verify the download against the published checksums in
   [`wallet/manifest.json`](wallet/manifest.json):

   ```
   # Linux / macOS
   sha256sum <downloaded file>

   # Windows (PowerShell)
   Get-FileHash -Algorithm SHA256 <downloaded file>
   ```

   The hash must match the `sha256` field of the corresponding entry in
   `manifest.json`.

## Repository layout

```
wallet/manifest.json   release index: version, file names, sha256, size, url
wallet/ViceCity-*      wallet installers, one per platform
LICENSE                MIT license
```

Each release is committed under the `wallet/` directory. The `url` field in
`manifest.json` points at the raw file on the default branch, so a fresh
download and the manifest always agree.

## Links

- Coin and chain repository: <https://github.com/helixn/octet> — private at
  the moment, source available on request.

## License

MIT — see [LICENSE](LICENSE).
