# snomed-rust APT repository

Signed Debian and Ubuntu APT repository for the `snomed` command-line tool
(crate `snomed-cli`, built from [`snomed-rust/snomed-rust`](https://github.com/snomed-rust/snomed-rust)).
Provides static musl binaries for `amd64` and `arm64` in a single `stable` suite.

## Install

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://snomed-rust.github.io/apt/snomed-rust-archive-keyring.gpg \
  | sudo tee /etc/apt/keyrings/snomed-rust-archive-keyring.gpg >/dev/null
sudo chmod 0644 /etc/apt/keyrings/snomed-rust-archive-keyring.gpg
gpg --show-keys --with-fingerprint /etc/apt/keyrings/snomed-rust-archive-keyring.gpg
```

Confirm the fingerprint is `82BF111F447042D14B08AF68D2724C1A0E3153FD`, then add the repository and install:

```sh
curl -fsSL https://snomed-rust.github.io/apt/snomed-rust.sources \
  | sudo tee /etc/apt/sources.list.d/snomed-rust.sources >/dev/null
sudo apt update
sudo apt install snomed
```

## License and trademarks

Code: `MIT OR Apache-2.0 OR BSD-3-Clause OR GPL-2.0-only OR GPL-3.0-only OR OGL-UK-3.0 OR CC-BY-SA-4.0`.

This repository ships no SNOMED CT content.

SNOMED®, SNOMED CT®, and IHTSDO® are registered trademarks of International
Health Terminology Standards Development Organisation (IHTSDO). Use of the
trademarks does not constitute endorsement of this product by IHTSDO.
