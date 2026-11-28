# ferro-calibration

Signed calibration data for Ferro Glass navigation (how to read Google Maps replies). Data only, nothing executable.

- `calibration.json`: endpoints (google.com only), request templates, response index paths, word tables, browser identity, tuning numbers, `version`.
- `calibration.json.sig`: base64 of the DER ECDSA P-256 / SHA-256 signature over the exact bytes of `calibration.json`.

The app pins the public key, fetches both files at launch and about every 12 hours, and adopts a bundle only when the signature
verifies, every host is allowed and the version is higher. Otherwise it keeps the last good copy, then the compiled default, then
open map data. Published automatically by a daily health check on the maintainer's PC.
