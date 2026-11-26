# MobilyChecker license registry

This repository is public because the desktop client retrieves the signed registry over anonymous HTTPS.

## Contents

The production registry will be published as `license.json` after the issuer signing key is initialized. It is a signed JSON envelope:
- `payload`: UTF-8 JSON text containing the schema version, product ID, and license map.
- `signature`: Base64 Ed25519 signature over the exact UTF-8 payload bytes.

Each license-map key is the SHA-256 hash of a normalized activation code. Each record contains only:
- `customer`: public-safe alias such as `Company-001`; never a legal name or confidential identifier.
- `active`: whether the license is enabled.
- `expires`: inclusive expiry date in `YYYY-MM-DD`.

## Security rules

- Never commit raw activation codes, private signing keys, DPAPI files, encrypted key backups, credentials, customer data, or legal company names.
- Never edit `license.json` by hand. Generate and sign it with the issuer-only MobilyChecker license administration tool.
- The Ed25519 private key stays outside this repository and all customer devices.
- Public registry contents (hashes, aliases, active flags, and expiry dates) are visible to anyone.
